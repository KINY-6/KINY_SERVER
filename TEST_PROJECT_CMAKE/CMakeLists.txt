# Указываем минимальную версию
cmake_minimum_required(VERSION 4.0)

# Имя проекта
project(TEST_CMAKE)

#для выода exe
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/release)

#для exe
add_executable(MAIN_EXE 
	src/main.cpp)

#для lib
add_library(START_LIB 
	src/str_library/h_start.h
	src/str_library/lib_start.cpp)

#подключение к exe .h
target_include_directories(START_LIB
	PUBLIC ${CMAKE_SOURCE_DIR}/src/str_library
)

#подключение к exe библиотеку
target_link_libraries(MAIN_EXE 
	PRIVATE START_LIB)



