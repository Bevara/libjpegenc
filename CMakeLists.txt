cmake_minimum_required(VERSION 3.7)
project(Filters)

include(filters.cmake)

add_definitions(-fpic)

set(CMAKE_BUILD_TYPE Release)
set(CMAKE_CXX_FLAGS "-O3 -Wall -Wextra")
set(CMAKE_C_FLAGS "-O3 -Wall -Wextra")

SET(JPEGENC_SRC
        ${CMAKE_CURRENT_SOURCE_DIR}/enc_jpg.c
)

SET(JPEGENC_LIB
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/libjpeg.a
)

SET(JPEGENC_INC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

add_filter(libjpegenc
        "${JPEGENC_SRC}"
        "${JPEGENC_LIB}"
        []
        GPAC_HAS_JPEG
        "${JPEGENC_INC}"
        ""
        "1")
