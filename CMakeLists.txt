cmake_minimum_required(VERSION 3.10)
project(Proj)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# --- Найти зависимости ---
find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)
find_package(GLEW REQUIRED)
find_package(glm REQUIRED)

# --- Собрать исходники ---
# Только .cpp и .h, без GLSL!
file(GLOB_RECURSE SOURCES
    "src/*.cpp"
    "src/*.h"
)

# --- Добавить исполняемый файл ---
add_executable(${PROJECT_NAME} ${SOURCES})

# --- Линковка библиотек ---
target_link_libraries(${PROJECT_NAME}
    PRIVATE
        OpenGL::GL
        glfw
        GLEW::GLEW
        glm::glm
)

# --- Шейдеры как ресурсы (не компилируются, но видны в IDE) ---
file(GLOB_RECURSE SHADERS
    "src/shaderlist/*.vert"
    "src/shaderlist/*.frag"
    "src/shaderlist/*.glsl"
)
source_group("Shaders" FILES ${SHADERS})

# --- Добавим папку с шейдерами как define для кода ---
target_compile_definitions(${PROJECT_NAME}
    PRIVATE SHADER_DIR="${CMAKE_SOURCE_DIR}/src/shaderlist"
)

# --- Включим заголовочные пути ---
target_include_directories(${PROJECT_NAME}
    PRIVATE
        ${CMAKE_SOURCE_DIR}/src
)

# --- Настройки для Windows (если нужно) ---
if (WIN32)
    set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT ${PROJECT_NAME})
endif()
