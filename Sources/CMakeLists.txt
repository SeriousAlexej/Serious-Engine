cmake_minimum_required(VERSION 3.16)

project(SeriousEngineEX LANGUAGES CXX)

set_property(GLOBAL PROPERTY USE_FOLDERS ON)

if(NOT MSVC)
  message(FATAL_ERROR "This project requires Visual Studio 2022 (because of prebuilt Qt6).")
endif()
if(NOT CMAKE_SIZEOF_VOID_P EQUAL 4)
  message(FATAL_ERROR "This project is Win32 only; configure with '-A Win32'.")
endif()

set(BUILD_SHARED_LIBS OFF)

list(APPEND CMAKE_PREFIX_PATH "${CMAKE_CURRENT_LIST_DIR}/Qt6")
find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets)

set(SERIOUS_ENGINE_VERSION "dev" CACHE STRING
  "Version string baked into the about dialog (AppVeyor build version on CI).")
configure_file("SeriousEngineVersion.h.in" "${CMAKE_BINARY_DIR}/SeriousEngineVersion.h" @ONLY)

get_target_property(QT6_QMAKE_EXECUTABLE Qt6::qmake IMPORTED_LOCATION)
get_filename_component(QT6_TOOLS_DIR "${QT6_QMAKE_EXECUTABLE}" DIRECTORY)
find_program(WINDEPLOYQT_EXECUTABLE windeployqt HINTS "${QT6_TOOLS_DIR}" REQUIRED)

set(ASSIMP_BUILD_AMF_IMPORTER OFF CACHE INTERNAL "")
set(ASSIMP_INSTALL OFF CACHE INTERNAL "")
set(ASSIMP_NO_EXPORT ON CACHE INTERNAL "")
set(ASSIMP_BUILD_ASSIMP_TOOLS OFF CACHE INTERNAL "")
set(ASSIMP_BUILD_TESTS OFF CACHE INTERNAL "")
add_subdirectory(assimp)

add_subdirectory(qtsolutions/qtwinmigrate)

add_subdirectory(SeriousEngineCppAPI)

add_library(SeriousEngineCAPI STATIC IMPORTED)
set_target_properties(SeriousEngineCAPI PROPERTIES
  IMPORTED_LOCATION "${CMAKE_CURRENT_LIST_DIR}/SeriousEngineCAPI/Release/SeriousEngineCAPI.lib")
add_library(SeriousEngineCAPI::SeriousEngineCAPI ALIAS SeriousEngineCAPI)

set(CRASHRPT_BUILD_EXTRAS OFF CACHE INTERNAL "")
add_subdirectory(CrashRpt)

add_subdirectory(EngineGui)
add_subdirectory(WorldEditor)
add_subdirectory(Modeler)

# Third-party runtimes consumed by the installed tools. Neither qtwinmigrate nor CrashRpt
# ships install() rules, so declaring them here cannot double-install.
install(TARGETS qtwinmigrate CrashRpt CrashSender RUNTIME DESTINATION .)
install(FILES "${CMAKE_CURRENT_LIST_DIR}/CrashRpt/lang_files/crashrpt_lang_EN.ini"
  DESTINATION . RENAME crashrpt_lang.ini)
