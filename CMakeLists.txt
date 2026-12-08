cmake_minimum_required(VERSION 3.24)
project(KeyState LANGUAGES CXX)

if(NOT WIN32)
  message(FATAL_ERROR "KeyState only supports Windows.")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)

FetchContent_Declare(
  imgui
  URL https://github.com/ocornut/imgui/archive/refs/tags/v1.91.9b.tar.gz
  DOWNLOAD_EXTRACT_TIMESTAMP TRUE
  TLS_VERIFY TRUE
)

FetchContent_MakeAvailable(imgui)

set(IMGUI_DIR "${imgui_SOURCE_DIR}")

add_executable(KeyState WIN32
  src/main.cpp
  src/config.cpp
  src/keyboard.cpp
  src/renderer.cpp
  src/display_ui.cpp
  src/chart_ui.cpp
  src/settings_ui.cpp
  src/theme_editor.cpp
  src/lang.cpp
  src/imgui_setup.cpp
  "${IMGUI_DIR}/imgui.cpp"
  "${IMGUI_DIR}/imgui_draw.cpp"
  "${IMGUI_DIR}/imgui_tables.cpp"
  "${IMGUI_DIR}/imgui_widgets.cpp"
  "${IMGUI_DIR}/backends/imgui_impl_win32.cpp"
  "${IMGUI_DIR}/backends/imgui_impl_dx9.cpp"
)

target_include_directories(KeyState PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/src"
  "${IMGUI_DIR}"
  "${IMGUI_DIR}/backends"
)

if(MSVC)
  target_compile_options(KeyState PRIVATE /utf-8 /W3)
endif()

target_link_libraries(KeyState PRIVATE
  gdiplus
  d3d9
  imm32
  winmm
  shell32
  ole32
  comdlg32
)

set_target_properties(KeyState PROPERTIES
  RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
  OUTPUT_NAME "KeyState"
)