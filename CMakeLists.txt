cmake_minimum_required(VERSION 3.20)
project(ForzaHorizonTrainer LANGUAGES CXX)

if(NOT WIN32)
    message(FATAL_ERROR "Windows is required.")
endif()

add_executable(ForzaHorizonTrainer WIN32
    src/main.cpp
    src/app.cpp
)

target_compile_features(ForzaHorizonTrainer PRIVATE cxx_std_17)
target_compile_definitions(ForzaHorizonTrainer PRIVATE UNICODE _UNICODE)
target_link_libraries(ForzaHorizonTrainer PRIVATE comctl32)
