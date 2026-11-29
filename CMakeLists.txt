cmake_minimum_required(VERSION 3.21)

project(vhs-deshaker VERSION 2.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(OpenCV REQUIRED COMPONENTS core imgproc videoio highgui)
#find_package(cxxopts CONFIG REQUIRED)

add_subdirectory(src)
