cmake_minimum_required(VERSION 3.20)
project(fibonacci LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(fibonacci INTERFACE)
add_library(fibonacci::fibonacci ALIAS fibonacci)

target_include_directories(fibonacci INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)

if (MSVC)
  target_compile_options(fibonacci INTERFACE /W4 /permissive-)
else()
  target_compile_options(fibonacci INTERFACE -Wall -Wextra -Wpedantic)
endif()

include(CTest)
enable_testing()

add_executable(fibonacci_basic_test tests/test_basic.cpp)
target_link_libraries(fibonacci_basic_test PRIVATE fibonacci::fibonacci)
add_test(NAME fibonacci.basic COMMAND fibonacci_basic_test)
