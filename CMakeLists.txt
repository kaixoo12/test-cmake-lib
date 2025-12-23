cmake_minimum_version(VERSION 3.19)

project(TestLib)

function(declare_lib)
add_library(testlib test.h)
endfunction()

declare_lib()
