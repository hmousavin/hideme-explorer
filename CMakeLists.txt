cmake_minimum_required(VERSION 3.15)

if (POLICY CMP0141)
    cmake_policy(SET CMP0141 NEW)
    set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT ProgramDatabase)
endif()

project(MyInjectionDemo)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Tell CMake where to look for vcpkg packages if toolchain isn't set
if (NOT CMAKE_TOOLCHAIN_FILE)
    set(CMAKE_PREFIX_PATH "${CMAKE_SOURCE_DIR}/vcpkg_installed/x64-windows")
endif()

# Find Detours installed via vcpkg
find_path(DETOURS_INCLUDE_DIRS "detours/detours.h")
find_library(DETOURS_LIBRARY detours REQUIRED)

# Payload DLL
add_library(Payload SHARED
    Payload/DllMain.cpp
)

target_include_directories(Payload PRIVATE ${DETOURS_INCLUDE_DIRS})
target_link_libraries(Payload PRIVATE ${DETOURS_LIBRARY} user32)

# Injector exe
add_executable(Injector Injector/main.cpp)
target_link_libraries(Injector PRIVATE user32)
