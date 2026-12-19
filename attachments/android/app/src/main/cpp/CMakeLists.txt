cmake_minimum_required(VERSION 3.28)

project(vulkan_tutorial_android)

# Set the path to the main CMakeLists.txt relative to this file
set(MAIN_CMAKE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../CMakeLists.txt")

# Add the parent project's cmake folder to the module path
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../attachments/CMake")

# Choose how the chapter uses Vulkan-Hpp: OFF includes the headers, ON imports the C++20 module (`import vulkan;`)
option(ENABLE_CPP20_MODULE "Import the Vulkan-Hpp C++20 module instead of including the headers" OFF)

# Vulkan-Headers builds its module only when the chapter imports it
set(VULKAN_HEADERS_ENABLE_MODULE ${ENABLE_CPP20_MODULE} CACHE BOOL "Build the Vulkan-Hpp C++ named modules" FORCE)
if(NOT ENABLE_CPP20_MODULE)
    # Without the module, build no C++ modules at all. CMake can otherwise find the build machine's standard
    # library module instead of the NDK's, and try to build `import std;` from it for every target.
    set(CMAKE_CXX_SCAN_FOR_MODULES OFF)
endif()

# Vulkan-Headers provides the Vulkan and Vulkan-Hpp headers as Vulkan::Headers. When CMAKE_CXX_STDLIB_MODULES_JSON
# is set, so that CMake can build `import std;`, Vulkan-Headers also provides the Vulkan-Hpp C++20 module as
# Vulkan::HppModule. The NDK doesn't provide libc++'s module metadata for Android yet
# (https://github.com/android/ndk/issues/2174), so build.gradle passes it from -PstdlibModulesJson.
# Fetched before find_package(Vulkan), so that the NDK's older headers don't provide Vulkan::Headers instead.
include(FetchContent)
FetchContent_Declare(vulkan-headers
    GIT_REPOSITORY https://github.com/KhronosGroup/Vulkan-Headers.git
    GIT_TAG v1.4.372
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(vulkan-headers)

# Find the Vulkan package, for the NDK's Vulkan library
find_package(Vulkan REQUIRED)

# Find the Vulkan-Hpp package, for the vulkan_profiles.hpp stub in VulkanProfiles_INCLUDE_DIR
find_package(VulkanHpp REQUIRED)

# Find the tinyobjloader package
find_package(tinyobjloader REQUIRED)

# Find the glm package
find_package(glm REQUIRED)

# Find the tinygltf package (needed for 35_gltf_ktx)
find_package(tinygltf REQUIRED)

# Find the KTX package (needed for 35_gltf_ktx)
find_package(KTX REQUIRED)

# Find the stb library (for stb_image.h)
find_package(stb REQUIRED)
set(STB_INCLUDEDIR ${stb_INCLUDE_DIRS})

# Set up shader compilation tools
add_executable(glslang::validator IMPORTED)
find_program(GLSLANG_VALIDATOR "glslangValidator" HINTS $ENV{VULKAN_SDK}/bin REQUIRED)
set_property(TARGET glslang::validator PROPERTY IMPORTED_LOCATION "${GLSLANG_VALIDATOR}")

# Define shader building function
function(add_shaders_target TARGET)
  cmake_parse_arguments("SHADER" "" "CHAPTER_NAME" "SOURCES" ${ARGN})
  set(SHADERS_DIR ${SHADER_CHAPTER_NAME}/shaders)
  add_custom_command(
    OUTPUT ${SHADERS_DIR}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${SHADERS_DIR}
  )
  add_custom_command(
    OUTPUT ${SHADERS_DIR}/frag.spv ${SHADERS_DIR}/vert.spv
    COMMAND glslang::validator
    ARGS --target-env vulkan1.0 ${SHADER_SOURCES} --quiet
    WORKING_DIRECTORY ${SHADERS_DIR}
    DEPENDS ${SHADERS_DIR} ${SHADER_SOURCES}
    COMMENT "Compiling Shaders"
    VERBATIM
  )
  add_custom_target(${TARGET} DEPENDS ${SHADERS_DIR}/frag.spv ${SHADERS_DIR}/vert.spv)
endfunction()

# Include the game-activity library
find_package(game-activity REQUIRED CONFIG)
include_directories(${ANDROID_NDK}/sources/android/game-activity/include)

# Set C++ standard to match the main project
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Vulkan-Hpp configuration macros. With ENABLE_CPP20_MODULE=ON they are set on the module target,
# which is compiled once with them.
set(VULKAN_HPP_DEFINITIONS
  VULKAN_HPP_DISPATCH_LOADER_DYNAMIC=1
  VULKAN_HPP_NO_STRUCT_CONSTRUCTORS=1
  VULKAN_HPP_HANDLE_ERROR_OUT_OF_DATE_AS_SUCCESS
)

if(ENABLE_CPP20_MODULE)
  if(NOT TARGET Vulkan::HppModule)
    # Requested, but not available: fail rather than silently use the headers
    message(FATAL_ERROR "ENABLE_CPP20_MODULE is ON, but this toolchain cannot build `import std;`. "
      "Configure with -DENABLE_CPP20_MODULE=OFF to use the headers instead.")
  endif()
  # PUBLIC so that these are propagated to the chapter's code
  target_compile_definitions(Vulkan-HppModule PUBLIC ${VULKAN_HPP_DEFINITIONS})
endif()

# Set up shader compilation for all chapters
set(SHADER_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../attachments")
set(SHADER_OUTPUT_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../assets")
file(MAKE_DIRECTORY ${SHADER_OUTPUT_DIR})

# Copy shader source files to the assets directory
configure_file(
    "${SHADER_SOURCE_DIR}/27_shader_depth.frag"
    "${SHADER_OUTPUT_DIR}/27_shader_depth.frag"
    COPYONLY
)
configure_file(
    "${SHADER_SOURCE_DIR}/27_shader_depth.vert"
    "${SHADER_OUTPUT_DIR}/27_shader_depth.vert"
    COPYONLY
)

# Compile shaders
set(SHADER_SOURCES "${SHADER_OUTPUT_DIR}/27_shader_depth.frag" "${SHADER_OUTPUT_DIR}/27_shader_depth.vert")
add_shaders_target(vulkan_tutorial_shaders CHAPTER_NAME "${SHADER_OUTPUT_DIR}" SOURCES ${SHADER_SOURCES})

# Set default chapter if not provided
if(NOT DEFINED CHAPTER)
    set(CHAPTER "34_android")
endif()

# Define the list of supported chapters
set(SUPPORTED_CHAPTERS
    "34_android"
    "35_gltf_ktx"
    "36_multiple_objects"
)

# Validate the chapter
list(FIND SUPPORTED_CHAPTERS ${CHAPTER} CHAPTER_INDEX)
if(CHAPTER_INDEX EQUAL -1)
    message(FATAL_ERROR "Invalid chapter: ${CHAPTER}. Supported chapters are: ${SUPPORTED_CHAPTERS}")
endif()

message(STATUS "Building chapter: ${CHAPTER}")

# Add the main native library
add_library(vulkan_tutorial_android SHARED
    ${CMAKE_CURRENT_SOURCE_DIR}/../../../../../../attachments/${CHAPTER}.cpp
    game_activity_bridge.cpp
)

# Add dependency on shader compilation
add_dependencies(vulkan_tutorial_android vulkan_tutorial_shaders)

# Set include directories. The Vulkan headers come from Vulkan::Headers, not the NDK's Vulkan_INCLUDE_DIR,
# whose older vulkan_core.h would otherwise be found before the one that matches Vulkan-Hpp.
target_include_directories(vulkan_tutorial_android PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${ANDROID_NDK}/sources/android/game-activity/include
    ${STB_INCLUDEDIR}
    ${VulkanProfiles_INCLUDE_DIR}
)

# Link against libraries
target_link_libraries(vulkan_tutorial_android
    game-activity::game-activity
    android
    log
    ${Vulkan_LIBRARIES}
    glm::glm
)

if(ENABLE_CPP20_MODULE)
    # Link the module, and make the chapter's source `import vulkan;` instead of including the headers
    target_link_libraries(vulkan_tutorial_android Vulkan::HppModule)
    set_target_properties(vulkan_tutorial_android PROPERTIES CXX_SCAN_FOR_MODULES ON)
    target_compile_definitions(vulkan_tutorial_android PRIVATE USE_CPP20_MODULES=1)
else()
    target_link_libraries(vulkan_tutorial_android Vulkan::Headers)
    target_compile_definitions(vulkan_tutorial_android PRIVATE ${VULKAN_HPP_DEFINITIONS})
endif()

# Add chapter-specific libraries and definitions
if(CHAPTER STREQUAL "34_android")
    target_link_libraries(vulkan_tutorial_android
        tinyobjloader::tinyobjloader
    )
elseif(CHAPTER STREQUAL "35_gltf_ktx" OR CHAPTER STREQUAL "36_multiple_objects")
    target_link_libraries(vulkan_tutorial_android
        tinygltf::tinygltf
        KTX::ktx
    )

    # Add necessary definitions for tinygltf and KTX
    target_compile_definitions(vulkan_tutorial_android PRIVATE
        TINYGLTF_IMPLEMENTATION
        TINYGLTF_NO_EXTERNAL_IMAGE
        TINYGLTF_NO_STB_IMAGE
        TINYGLTF_NO_STB_IMAGE_WRITE
        KTX_FEATURE_KTX1
        KTX_FEATURE_KTX2
        KTX_FEATURE_WRITE
    )
endif()
