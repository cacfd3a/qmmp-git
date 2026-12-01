project(libmpv)

# fixes ffmpeg defines
add_definitions(-D__STDC_CONSTANT_MACROS)

# minimal supported version
# ffmpeg-4.4: libavcodec-55.134.100, libavformat-58.76.100, libavutil-56.70.100
pkg_check_modules(MPV mpv libavcodec>=58.134.100 libavformat>=58.76.0 libavutil>=56.70.0 IMPORTED_TARGET)

SET(libmpv_SRCS
  mpvengine.cpp
  mpvenginefactory.cpp
  mpvmetadatamodel.cpp
  translations/translations.qrc
)

add_compile_options(-Wno-missing-field-initializers)

if(MPV_FOUND)
    add_library(mpv MODULE ${libmpv_SRCS} ${libmpv_RCC_SRCS} ${libmpv_HDRS})
    target_link_libraries(mpv PRIVATE Qt6::Widgets PkgConfig::QMMP PkgConfig::MPV)
    install(TARGETS mpv DESTINATION ${PLUGIN_DIR}/Engines)
endif(MPV_FOUND)
