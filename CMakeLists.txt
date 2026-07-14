cmake_minimum_required(VERSION 3.16)
project(KernewekEngine)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(glfw3 REQUIRED)
find_package(glm REQUIRED)
find_package(glad REQUIRED)
find_package(OpenGL REQUIRED)

add_executable(KernewekEngine 
  src/main.cpp
)

target_link_libraries(KernewekEngine PRIVATE 
  glfw 
  glm::glm 
  glad::glad 
  OpenGL::GL)

if (APPLE)
  target_link_libraries(KernewekEngine PRIVATE 
  "-framework Cocoa" 
  "-framework OpenGL" 
  "-framework IOKit" 
  "-framework CoreVideo")
endif()

file(COPY ${CMAKE_SOURCE_DIR}/shaders DESTINATION ${CMAKE_BINARY_DIR})
