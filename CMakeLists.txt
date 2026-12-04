cmake_minimum_required(VERSION 3.21)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug") # "Debug" or "Release"
endif()

project(opengl-triangle-qt6-clang-desktop-vscode LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(WIN32)
    set(QT_PATH "C:/Qt/6.12.1_static_clang")
else()
    set(QT_PATH "$ENV{HOME}/libs/qt-6.12.1-static-clang")
endif()

list(APPEND CMAKE_PREFIX_PATH "${QT_PATH}")

find_package(Qt6 REQUIRED COMPONENTS Widgets OpenGLWidgets)
if(UNIX AND NOT APPLE)
    find_package(Qt6 QUIET COMPONENTS WaylandClient)
endif()

set(APP_TARGET app)

set(PROJECT_SOURCES
    src/main.cpp
    src/mainwindow.h
    src/mainwindow.cpp
)

qt_add_executable(${APP_TARGET} ${PROJECT_SOURCES})

set_target_properties(${APP_TARGET} PROPERTIES
    AUTOMOC ON
)

target_include_directories(${APP_TARGET} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_link_libraries(${APP_TARGET} PRIVATE
    Qt6::Widgets
    Qt6::OpenGLWidgets
)

if(UNIX AND NOT APPLE)
    if(TARGET Qt6::WaylandClient)
        target_link_libraries(${APP_TARGET} PRIVATE Qt6::WaylandClient)
    endif()
    if(TARGET Qt6::QWaylandIntegrationPlugin)
        qt_import_plugins(${APP_TARGET} INCLUDE Qt6::QWaylandIntegrationPlugin)
    endif()
endif()

if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_link_options(${APP_TARGET} PRIVATE -fuse-ld=lld)
endif()

if(WIN32)
    target_link_libraries(${APP_TARGET} PRIVATE opengl32)
    target_link_options(${APP_TARGET} PRIVATE -static -static-libgcc -static-libstdc++)
    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        target_link_options(${APP_TARGET} PRIVATE -mconsole)
    else()
        target_link_options(${APP_TARGET} PRIVATE -mwindows)
    endif()
else()
    target_link_options(${APP_TARGET} PRIVATE -static-libgcc -static-libstdc++)
endif()

if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(${APP_TARGET} PRIVATE -Os)
    target_link_options(${APP_TARGET} PRIVATE -s)
endif()