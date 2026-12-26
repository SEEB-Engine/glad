cmake_minimum_required(VERSION 3.16)

project(glad)

add_library(glad STATIC)
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    message(STATUS "Using debug version of GLAD")
    target_sources(glad PRIVATE
        debug/include/glad/gl.h
        debug/include/KHR/khrplatform.h
        debug/src/gl.c
    )
    target_include_directories(glad PUBLIC
        debug/include
    )
else()
    message(STATUS "Using release version of GLAD")
    target_sources(glad PRIVATE
        release/include/glad/gl.h
        release/include/KHR/khrplatform.h
        release/src/gl.c
    )
    target_include_directories(glad PUBLIC
        release/include
    )
endif()