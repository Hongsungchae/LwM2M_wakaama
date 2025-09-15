cmake_minimum_required(VERSION 3.21)

project(wakaama C)

# 실행파일은 src/ 밑에 생성되도록 설정
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/src)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/build/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/build/lib)

include(wakaama.cmake)

option(WAKAAMA_UNIT_TESTS "Enable build of Unit Tests" ON)

if(WAKAAMA_UNIT_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
