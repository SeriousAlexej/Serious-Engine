set(SRC
  BlenderFCurve.cpp
  BlenderFCurve.h
  DlgChooseTextureType.cpp
  DlgChooseTextureType.h
  DlgCreateAnimatedTexture.cpp
  DlgCreateAnimatedTexture.h
  DlgCreateEffectTexture.cpp
  DlgCreateEffectTexture.h
  DlgCreateNormalTexture.cpp
  DlgCreateNormalTexture.h
  DlgSelectMode.cpp
  DlgSelectMode.h
  EngineGUI.cpp
  EngineGUI.h
  FileRequester.cpp
  ImportedMesh.cpp
  ImportedMesh.h
  ImportedSkeletalAnimation.cpp
  ImportedSkeletalAnimation.h
  ImportedSkeleton.cpp
  ImportedSkeleton.h
  Object3D_IO.cpp
  Object3D_IO.h
  StdH.cpp
  StdH.h
  TextureMapping_Utils.cpp
  TextureMapping_Utils.h
  WndDisplayTexture.cpp
  WndDisplayTexture.h
  resource.h
  Graphics.rc
  GroBrowser/GroBrowser.cpp
  GroBrowser/GroBrowser.h
)

set(GRO_BROWSER_MOC "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.h.moc")
set(GRO_BROWSER_UI "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.ui.h")
set(GRO_BROWSER_QRC "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.qrc.h")

add_custom_command(OUTPUT "${GRO_BROWSER_MOC}"
  COMMAND Qt6::moc "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.h" -o "${GRO_BROWSER_MOC}"
  DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.h"
  VERBATIM)
add_custom_command(OUTPUT "${GRO_BROWSER_UI}"
  COMMAND Qt6::uic "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.ui" -o "${GRO_BROWSER_UI}"
  DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.ui"
  VERBATIM)
add_custom_command(OUTPUT "${GRO_BROWSER_QRC}"
  COMMAND Qt6::rcc "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.qrc" -o "${GRO_BROWSER_QRC}"
  DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/GroBrowser/GroBrowser.qrc"
  VERBATIM)
set_source_files_properties(
  "${GRO_BROWSER_MOC}" "${GRO_BROWSER_UI}" "${GRO_BROWSER_QRC}"
  PROPERTIES GENERATED TRUE)

add_library(EngineEX SHARED ${SRC}
  "${GRO_BROWSER_MOC}" "${GRO_BROWSER_UI}" "${GRO_BROWSER_QRC}")

source_group(TREE "${CMAKE_CURRENT_SOURCE_DIR}" FILES ${SRC})
set_property(TARGET EngineEX PROPERTY FOLDER "EngineEX")

target_precompile_headers(EngineEX PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/StdH.h")

set(CMAKE_MFC_FLAG 2)

target_include_directories(EngineEX PRIVATE
  "${CMAKE_SOURCE_DIR}"
  "${CMAKE_CURRENT_SOURCE_DIR}"
  "${CMAKE_SOURCE_DIR}/assimp/include"
  "${CMAKE_BINARY_DIR}/assimp/include"
  "${CMAKE_SOURCE_DIR}/qtsolutions/qtwinmigrate/src")

target_compile_definitions(EngineEX PRIVATE
  WIN32 _WINDOWS _USRDLL _WINDLL ENGINEGUI_EXPORTS
  _AFXDLL UNICODE _UNICODE
  QT_QTWINMIGRATE_IMPORT
  DIRECT3D_VERSION=0x0800)

target_compile_features(EngineEX PRIVATE cxx_std_20)

target_compile_options(EngineEX PRIVATE
  /Zc:__cplusplus /W3 /wd4996 /wd4333
  "$<$<CONFIG:Release>:/O2;/Ob1;/Ot;/Oi;/Oy->")

target_link_options(EngineEX PRIVATE /DEBUG)

target_link_libraries(EngineEX PRIVATE
  SeriousEngineCAPI::SeriousEngineCAPI
  assimp::assimp
  zlibstatic
  qtwinmigrate
  Qt6::Core Qt6::Gui Qt6::Widgets)

set_target_properties(EngineEX PROPERTIES
  DEBUG_POSTFIX "D"
  RUNTIME_OUTPUT_DIRECTORY_RELEASE "${CMAKE_SOURCE_DIR}/../Bin"
  RUNTIME_OUTPUT_DIRECTORY_DEBUG "${CMAKE_SOURCE_DIR}/../Bin/Debug"
  PDB_OUTPUT_DIRECTORY_RELEASE "${CMAKE_BINARY_DIR}/pdb/Release"
  PDB_OUTPUT_DIRECTORY_DEBUG "${CMAKE_BINARY_DIR}/pdb/Debug")

add_custom_command(TARGET EngineEX POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
    "${CMAKE_SOURCE_DIR}/SeriousEngineCAPI/Release/SeriousEngineCAPI.dll"
    "$<TARGET_FILE_DIR:EngineEX>"
  VERBATIM)
