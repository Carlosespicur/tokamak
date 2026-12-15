cmake_minimum_required(VERSION 3.25)

project(tokamak 
    VERSION 1.0.5
    DESCRIPTION "Tokamak is a C++ real time physics library for games"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED True)

add_library(${PROJECT_NAME}
    ${CMAKE_CURRENT_SOURCE_DIR}/src/boxcylinder.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/collision.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/collisionbody.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/constraint.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/cylinder.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/dcd.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/lines.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/ne_interface.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/perflinux.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/perfwin32.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/region.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/restcontact.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/rigidbody.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/rigidbodybase.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/scenery.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/simulator.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/solver.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/sphere.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/stack.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/test.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/tricollision.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/src/useopcode.cpp
)

target_include_directories(${PROJECT_NAME} PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

if(MSVC)
    # Options from the original tokamak.vcproj
    # TODO: check if they are necessary or not
    target_compile_definitions(${PROJECT_NAME} PRIVATE _CRT_SECURE_NO_DEPRECATE)
    target_compile_options(${PROJECT_NAME} PRIVATE /W3 /GS- /GR- /EHs-c-)
endif()
