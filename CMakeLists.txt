cmake_minimum_required(VERSION 3.16)
project(neural LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# GoogleTest
include(FetchContent)
FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.14.0
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

enable_testing()

# Main application sources
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS "src/*.cpp")
list(FILTER SOURCES EXCLUDE REGEX ".*main\\.cpp$")

# Library with core functionality (handles empty src/ gracefully)
if(SOURCES)
    add_library(neural_core ${SOURCES})
    target_include_directories(neural_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
else()
    add_library(neural_core INTERFACE)
    target_include_directories(neural_core INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/include)
endif()

# Main executable
add_executable(cpp_neural src/main.cpp)
target_link_libraries(cpp_neural PRIVATE neural_core)

# Tests
file(GLOB TEST_SOURCES CONFIGURE_DEPENDS "tests/*.cpp")
if(TEST_SOURCES)
    add_executable(run_tests ${TEST_SOURCES})
    target_link_libraries(run_tests PRIVATE neural_core gtest gtest_main)

    include(GoogleTest)
    gtest_discover_tests(run_tests)
endif()
