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

set(ASSIMP_BUILD_AMF_IMPORTER OFF CACHE INTERNAL "")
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

include(ExternalProject)

# CrashRpt's own CMakeLists force-adds its demos/tests/processing tree, so it stays out of the
# shared target model; the tools only consume the two deployed binaries.
ExternalProject_Add(CrashRptEP
  SOURCE_DIR "${CMAKE_CURRENT_LIST_DIR}/CrashRpt"
  BINARY_DIR "${CMAKE_BINARY_DIR}/CrashRptBuild"
  CMAKE_ARGS -G "${CMAKE_GENERATOR}" -A Win32
  BUILD_COMMAND
    ${CMAKE_COMMAND} --build "<BINARY_DIR>" --config $<CONFIG> --target CrashRpt CrashSender
  INSTALL_COMMAND ""
  UPDATE_DISCONNECTED ON
  BUILD_BYPRODUCTS
    "${CMAKE_BINARY_DIR}/CrashRptBuild/bin/CrashRpt1403.dll"
    "${CMAKE_BINARY_DIR}/CrashRptBuild/bin/CrashSender1403.exe")
add_library(CrashRptEP::CrashRpt1403 UNKNOWN IMPORTED GLOBAL)
add_dependencies(CrashRptEP::CrashRpt1403 CrashRptEP)

add_subdirectory(EngineGui)
