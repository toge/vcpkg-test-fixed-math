cmake_minimum_required(VERSION 3.25)
project(test_fixed_math LANGUAGES CXX)

find_package(fixed_math CONFIG REQUIRED)

add_executable(test01 test01.cpp)
target_link_libraries(test01 PRIVATE
    fixed_math::fixed_math
)

target_compile_features(test01 PRIVATE cxx_std_23)
