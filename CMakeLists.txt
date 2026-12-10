cmake_minimum_required(VERSION 3.21)
project(AutoDecoPro VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Geode SDK
if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "GEODE_SDK environment variable not set!")
endif()

include($ENV{GEODE_SDK}/cmake/GeodeSDK.cmake)

# Добавляем мод
setup_geode_mod(${PROJECT_NAME})

target_sources(${PROJECT_NAME} PRIVATE
    src/main.cpp
)

# Настройки компиляции
target_compile_definitions(${PROJECT_NAME} PRIVATE
    GEODE_USE_PRECOMPILED_HEADERS=1
)
