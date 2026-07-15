add_library(common INTERFACE)

# Expose the include/ directory to any target that links to 'common'
target_include_directories(common INTERFACE include)
