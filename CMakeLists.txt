# 最简单的CMake示例
# 1. 设置项目名和C++标准
cmake_minimum_required(VERSION 3.10)
project(HelloCMake)
set(CMAKE_CXX_STANDARD 17)

include_directories(include)
file(GLOB SRC_FILES src/*.cpp)
add_executable(hello ${SRC_FILES})
