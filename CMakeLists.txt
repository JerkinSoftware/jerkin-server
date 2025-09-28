cmake_minimum_required(VERSION 4.0)
project(jerkin_server)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

set(CMAKE_PREFIX_PATH "~/Qt/6.9.2/macos")

find_package(Qt6 COMPONENTS
        Core
        Gui
        Widgets
        REQUIRED)

add_executable(jerkin_server main.cpp)
target_link_libraries(jerkin_server
        Qt::Core
        Qt::Gui
        Qt::Widgets
)

