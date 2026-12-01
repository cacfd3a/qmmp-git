project(libffmpeg)

# fixes ffmpeg defines
add_definitions(-D__STDC_CONSTANT_MACROS)

# minimal supported versions
# ffmpeg-4.4: libavcodec-58.134.100, libavformat-58.76.100, libavutil-56.70.100
pkg_check_modules(FFMPEG libavcodec>=58.134.0 libavformat>=58.76.0 libavutil>=56.70.0 IMPORTED_TARGET)

SET(libffmpeg_SRCS
  decoder_ffmpeg.cpp
  decoder_ffmpegcue.cpp
  decoder_ffmpegm4b.cpp
  decoderffmpegfactory.cpp
  ffmpegmetadatamodel.cpp
  ffmpegsettingsdialog.cpp
  replaygainreader.cpp
  ffmpegsettingsdialog.ui
  translations/translations.qrc
)

if(FFMPEG_FOUND)
    add_library(ffmpeg MODULE ${libffmpeg_SRCS})
    target_link_libraries(ffmpeg PRIVATE Qt6::Widgets libqmmp PkgConfig::FFMPEG PkgConfig::TAGLIB)
    install(TARGETS ffmpeg DESTINATION ${PLUGIN_DIR}/Input)
endif(FFMPEG_FOUND)
