# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

# tmath lays formulas out in tdesktop_rust. Its replay paints them with Qt
# and its qrc bundles the TeX fonts, so both ship with the headers and are
# built here.
add_library(external_tmath STATIC)
add_library(desktop-app::external_tmath ALIAS external_tmath)

init_target(external_tmath "(external)")

if (DESKTOP_APP_USE_PACKAGED OR LINUX)
    if (NOT TARGET desktop-app::external_tdesktop_rust)
        find_library(DESKTOP_APP_TMATH_LIBRARY tmath_c REQUIRED)
        target_link_libraries(external_tmath PUBLIC "${DESKTOP_APP_TMATH_LIBRARY}")
    endif()
    find_path(DESKTOP_APP_TMATH_INCLUDE_DIR tmath.h PATH_SUFFIXES tmath REQUIRED)
    set(tmath_include "${DESKTOP_APP_TMATH_INCLUDE_DIR}")
elseif (WIN32)
    set(tmath_include ${libs_loc}/tdesktop_rust/out/include/tmath)
elseif (APPLE)
    set(tmath_include ${libs_loc}/local/include/tmath)
endif()

target_sources(external_tmath
PRIVATE
    ${tmath_include}/tmath_replay.cpp
)

# Consumers call Q_INIT_RESOURCE(tmath_fonts), as the linker may drop the
# resource unit of a static library, or register external_tmath.rcc on macOS.
target_sources(external_tmath PRIVATE ${tmath_include}/tmath_fonts.qrc)
target_prepare_qrc(external_tmath)

# Not SYSTEM, as for wallet_engine: clang's -MMD must track header changes.
target_include_directories(external_tmath
PUBLIC
    ${tmath_include}
)

target_link_libraries(external_tmath
PUBLIC
    desktop-app::external_qt
    $<TARGET_NAME_IF_EXISTS:desktop-app::external_tdesktop_rust>
)
