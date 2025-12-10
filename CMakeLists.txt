cmake_minimum_required(VERSION 3.15)
project(ImGuiDemo LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

# Подключение зависимостей через vcpkg
find_package(glfw3 CONFIG REQUIRED)
find_package(imgui CONFIG REQUIRED)  # Включает бэкенды благодаря флагам установки
find_package(OpenGL REQUIRED)

add_executable(ImGuiDemo src/main.cpp)

# Подключение библиотек
target_link_libraries(ImGuiDemo PRIVATE
    glfw
    imgui::imgui              # Ядро + бэкенды (glfw, opengl3)
    OpenGL::GL
)

# Только основной путь к imgui.h
target_include_directories(ImGuiDemo PRIVATE
    ${imgui_INCLUDE_DIRS}
)

# Определение для ImGui
target_compile_definitions(ImGuiDemo PRIVATE
    IMGUI_IMPL_OPENGL_LOADER_GL
)
