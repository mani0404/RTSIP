cmake_minimum_required(VERSION 3.12)
project(RTSIP VERSION 1.0.0 LANGUAGES CXX)

# Force the compiler to use C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Add compiler warnings
if(MSVC)
    add_compile_options(/W4)
else()
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 1. Load the subproject directories
add_subdirectory(common)
add_subdirectory(interpulse)

# 2. Define the main executable
add_executable(rtsip_node 
    src/main.cpp
)

# 3. Link the main executable to our subprojects
target_link_libraries(rtsip_node PRIVATE common interpulse)
