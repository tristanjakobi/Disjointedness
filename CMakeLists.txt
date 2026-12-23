cmake_minimum_required(VERSION 3.20)

project(Disjointedness LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(renderer src/main.cpp)

target_compile_options(renderer PRIVATE
    -Wall -Wextra -Wpedantic
)