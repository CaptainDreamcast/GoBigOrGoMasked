cmake_minimum_required(VERSION 3.25) 
project(GoBigOrGoMasked CXX)               
set(CMAKE_CXX_STANDARD 17)            
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

include("${CMAKE_SOURCE_DIR}/../../addons/prism/cmake/prism.cmake" REQUIRED)

# Add source/header files to project
file(GLOB_RECURSE SOURCES ../*.cpp SOURCES ../*.h SOURCES ../*.rc)
list(FILTER SOURCES EXCLUDE REGEX ".*web.*")
list(FILTER SOURCES EXCLUDE REGEX ".*/build/.*")

add_link_options(/NODEFAULTLIB:libcmt.lib)
add_link_options(/IGNORE:4099,4286,4098)
add_link_options(/OPT:REF)
add_link_options(/OPT:ICF)

# Define exe
add_executable(GoBigOrGoMasked ${SOURCES})

# Link with libraries
target_link_libraries(GoBigOrGoMasked prism)
target_link_libraries(GoBigOrGoMasked SDL2)
target_link_libraries(GoBigOrGoMasked SDL2main)
target_link_libraries(GoBigOrGoMasked SDL2_image)
target_link_libraries(GoBigOrGoMasked SDL2_mixer)
target_link_libraries(GoBigOrGoMasked SDL2_ttf)
target_link_libraries(GoBigOrGoMasked enet)
target_link_libraries(GoBigOrGoMasked freetype)
target_link_libraries(GoBigOrGoMasked glew)
target_link_libraries(GoBigOrGoMasked curl)
target_link_libraries(GoBigOrGoMasked libjpeg)
target_link_libraries(GoBigOrGoMasked libpng)
target_link_libraries(GoBigOrGoMasked libwebp)
target_link_libraries(GoBigOrGoMasked zstd)
target_link_libraries(GoBigOrGoMasked zlib)
target_link_libraries(GoBigOrGoMasked crypt32)
target_link_libraries(GoBigOrGoMasked wldap32)
target_link_libraries(GoBigOrGoMasked ws2_32)
target_link_libraries(GoBigOrGoMasked winmm)
target_link_libraries(GoBigOrGoMasked OpenGL32)
target_link_libraries(GoBigOrGoMasked version)

# Define preprocessor definitions
target_compile_definitions(GoBigOrGoMasked PUBLIC UNICODE)
target_compile_definitions(GoBigOrGoMasked PUBLIC _UNICODE)

set_property(TARGET GoBigOrGoMasked PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE)
target_compile_options(GoBigOrGoMasked PRIVATE /Gy)

set_target_properties(GoBigOrGoMasked PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/../assets)
set_target_properties(GoBigOrGoMasked PROPERTIES RUNTIME_OUTPUT_DIRECTORY_DEBUG ${CMAKE_SOURCE_DIR}/../assets)

# Copy over DLLs
file(GLOB DLLS "${CMAKE_SOURCE_DIR}/../../addons/prism/windows/vs17/DLL/*.dll")
foreach(DLL ${DLLS})
  add_custom_command(TARGET GoBigOrGoMasked POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    ${DLL}
    $<TARGET_FILE_DIR:GoBigOrGoMasked>)
endforeach()

# Optimize for release build
if(CMAKE_BUILD_TYPE STREQUAL "Release")
  target_compile_options(GoBigOrGoMasked PRIVATE /O2)
endif()
