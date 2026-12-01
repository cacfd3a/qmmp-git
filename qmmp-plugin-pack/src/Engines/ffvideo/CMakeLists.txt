project(libffvideo)

# fixes ffmpeg defines
add_definitions(-D__STDC_CONSTANT_MACROS)

# minimal supported version
# ffmpeg-4.4: libavcodec-58.134.100, libavformat-58.76.100, libavutil-56.70.100, libswscale-5.9.100, libswresample-3.9.100
pkg_check_modules(FFMPEG libavcodec>=58.134.0 libavformat>=58.76.0 libavutil>=56.70.0 libswscale>=5.9 libswresample>=3.9 IMPORTED_TARGET)

SET(libffvideo_SRCS
  audiothread.cpp
  ffmpegengine.cpp
  ffvideodecoder.cpp
  ffvideofactory.cpp
  ffvideometadatamodel.cpp
  packetbuffer.cpp
  videothread.cpp
  videowindow.cpp
  translations/translations.qrc
)

add_compile_options(-Wno-missing-field-initializers)

if(FFMPEG_FOUND)
    ADD_LIBRARY(ffvideo MODULE ${libffvideo_SRCS} ${libffvideo_RCC_SRCS} ${libffvideo_HDRS})
    target_link_libraries(ffvideo PRIVATE Qt6::Widgets PkgConfig::QMMP PkgConfig::FFMPEG)
    install(TARGETS ffvideo DESTINATION ${PLUGIN_DIR}/Engines)
endif(FFMPEG_FOUND)
