add_library(interpulse STATIC
    src/analyzer.cpp
)

# Expose the include/ directory for interpulse
target_include_directories(interpulse PUBLIC include)

# Link to common so interpulse can use the shared Pulse types
target_link_libraries(interpulse PRIVATE common)
