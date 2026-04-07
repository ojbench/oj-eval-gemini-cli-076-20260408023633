cmake_minimum_required(VERSION 3.10)
project(MyList)

set(CMAKE_CXX_STANDARD 14)

file(GLOB SOURCES "*.cpp")
if(SOURCES)
    add_executable(code ${SOURCES})
else()
    # If no cpp files are found, create a dummy one so cmake doesn't fail immediately,
    # though it shouldn't happen if OJ provides a main.cpp
    file(WRITE dummy.cpp "int main() { return 0; }")
    add_executable(code dummy.cpp)
endif()
