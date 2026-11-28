set(SRC
  AnimComboBox.cpp
  AnimComboBox.h
  BonePicker.cpp
  BonePicker.h
  ChildFrm.cpp
  ChildFrm.h
  ChoosedColorButton.cpp
  ChoosedColorButton.h
  ColoredButton.cpp
  ColoredButton.h
  CtrlEditBoolean.cpp
  CtrlEditBoolean.h
  DlgAutoMipModeling.cpp
  DlgAutoMipModeling.h
  DlgChooseAnim.cpp
  DlgChooseAnim.h
  DlgCreateReflectionTexture.cpp
  DlgCreateReflectionTexture.h
  DlgCreateSpecularTexture.cpp
  DlgCreateSpecularTexture.h
  DlgExportForSkinning.cpp
  DlgExportForSkinning.h
  DlgInfoFrame.cpp
  DlgInfoFrame.h
  DlgInfoPgAnim.cpp
  DlgInfoPgAnim.h
  DlgInfoPgGlobal.cpp
  dlginfopgglobal.h
  DlgInfoPgMip.cpp
  DlgInfoPgMip.h
  DlgInfoPgNone.cpp
  DlgInfoPgNone.h
  DlgInfoPgPos.cpp
  DlgInfoPgPos.h
  DlgInfoPgRendering.cpp
  DlgInfoPgRendering.h
  DlgInfoSheet.cpp
  DlgInfoSheet.h
  DlgMarkLinkedSurfaces.cpp
  DlgMarkLinkedSurfaces.h
  DlgMultiplyMapping.cpp
  DlgMultiplyMapping.h
  DlgNewProgress.cpp
  DlgNewProgress.h
  DlgNumericAlpha.cpp
  DlgNumericAlpha.h
  DlgPgCollision.cpp
  DlgPgCollision.h
  DlgPgInfoAttachingPlacement.cpp
  DlgPgInfoAttachingPlacement.h
  DlgPgInfoAttachingSound.cpp
  DlgPgInfoAttachingSound.h
  DlgPleaseWait.cpp
  DlgPleaseWait.h
  DlgPreferences.cpp
  DlgPreferences.h
  EditModel.cpp
  EditModel.h
  LinkedSurfaceList.cpp
  LinkedSurfaceList.h
  MainFrm.cpp
  MainFrm.h
  MipMaker.cpp
  MipMaker.h
  Modeler.cpp
  Modeler.h
  ModelerDoc.cpp
  ModelerDoc.h
  ModelerView.cpp
  ModelerView.h
  PaletteButton.cpp
  PaletteButton.h
  PaletteDialog.cpp
  PaletteDialog.h
  PatchPalette.cpp
  PatchPalette.h
  PatchPaletteButton.cpp
  PatchPaletteButton.h
  resource.h
  Script/AnglePicker.cpp
  Script/AnglePicker.h
  Script/ModelConfigurationEditor.cpp
  Script/ModelConfigurationEditor.h
  Script/Script.h
  Script/ScriptIO.cpp
  Script/ScriptIO.h
  SkyFloat.cpp
  SkyFloat.h
  StainsComboBox.cpp
  StainsComboBox.h
  StdAfx.cpp
  StdAfx.h
  TextureComboBox.cpp
  TextureComboBox.h
  Modeler.rc
  BonePicker.ui
  Script/AnglePicker.ui
  Script/ModelConfigurationEditor.ui
  Script/ScriptIcons.qrc
)

add_executable(SeriousModelerEX WIN32 ${SRC})

# MFC apps enter through WinMain; Qt's qtEntryPoint shim expects main and must not link.
set_property(TARGET SeriousModelerEX PROPERTY qt_no_entrypoint TRUE)

source_group(TREE "${CMAKE_CURRENT_SOURCE_DIR}" FILES ${SRC})
set_property(TARGET SeriousModelerEX PROPERTY FOLDER "SeriousModelerEX")

target_precompile_headers(SeriousModelerEX PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/StdAfx.h")

set(CMAKE_MFC_FLAG 2)

target_include_directories(SeriousModelerEX PRIVATE
  "${CMAKE_SOURCE_DIR}"
  "${CMAKE_CURRENT_SOURCE_DIR}"
  "${CMAKE_BINARY_DIR}"
  "${CMAKE_SOURCE_DIR}/qtsolutions/qtwinmigrate/src"
  "${CRASHRPT_ROOT_DIR}/include")

target_compile_definitions(SeriousModelerEX PRIVATE
  _AFXDLL UNICODE _UNICODE
  QT_QTWINMIGRATE_IMPORT)

target_link_options(SeriousModelerEX PRIVATE
  /DEBUG "/MAP:${CMAKE_BINARY_DIR}/pdb/$<CONFIG>/SeriousModelerEX.map")

target_link_libraries(SeriousModelerEX PRIVATE
  EngineEX
  SeriousEngineCAPI::SeriousEngineCAPI
  qtwinmigrate
  Qt6::Core Qt6::Gui Qt6::Widgets
  htmlhelp)

set_target_properties(SeriousModelerEX PROPERTIES
  AUTOMOC ON
  AUTOUIC ON
  AUTORCC ON
  CXX_STANDARD 20
  CXX_STANDARD_REQUIRED ON
  CXX_EXTENSIONS OFF
  DEBUG_POSTFIX "D"
  RUNTIME_OUTPUT_DIRECTORY_RELEASE "${CMAKE_SOURCE_DIR}/../Bin"
  RUNTIME_OUTPUT_DIRECTORY_DEBUG "${CMAKE_SOURCE_DIR}/../Bin/Debug"
  PDB_OUTPUT_DIRECTORY_RELEASE "${CMAKE_BINARY_DIR}/pdb/Release"
  PDB_OUTPUT_DIRECTORY_DEBUG "${CMAKE_BINARY_DIR}/pdb/Debug")

add_custom_command(TARGET SeriousModelerEX POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
    $<TARGET_FILE:qtwinmigrate>
    "$<TARGET_FILE_DIR:SeriousModelerEX>"
  COMMAND "${SERIOUS_ENGINE_WINDEPLOYQT}"
    --no-translations --no-system-d3d-compiler --no-system-dxc-compiler --no-opengl-sw
    --skip-plugin-types generic,tls,networkinformation,sqldrivers
    $<TARGET_FILE:SeriousModelerEX>
  COMMAND "${SERIOUS_ENGINE_WINDEPLOYQT}"
    --no-translations --no-system-d3d-compiler --no-system-dxc-compiler --no-opengl-sw
    --skip-plugin-types generic,tls,networkinformation,sqldrivers
    "$<TARGET_FILE_DIR:SeriousModelerEX>/qtwinmigrate.dll"
  VERBATIM)
