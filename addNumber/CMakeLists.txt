cmake_minimum_required(VERSION 3.14)
project(MyCalculator LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(main
    src/main.cpp
    src/add.cpp
)

target_include_directories(main PRIVATE include)