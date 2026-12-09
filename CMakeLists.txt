cmake_minimum_required(VERSION 3.10)
project(geometry_cmake)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_executable(geometry_cmake
    lab.6.3.cpp
    figure.cpp
    triangle.cpp
    rightTriangle.cpp
    IsoscelesTriangle.cpp
    EquilateralTriangle.cpp
    Quadrilateral.cpp
    Rectangley.cpp
    Square.cpp
    Parallelogram.cpp
    Rhombus.cpp
)