cmake_minimum_required(VERSION 3.10)
project(xopt LANGUAGES C)

add_library(xopt xopt.c)
target_include_directories(xopt PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
