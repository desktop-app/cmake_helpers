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

if (TARGET tdesktop_rust_build)
    set(tmath_replay ${third_party_loc}/tmath/replay)
    set(tmath_include ${third_party_loc}/tmath/include ${tmath_replay})
else()
    if (NOT TARGET desktop-app::external_tdesktop_rust)
        find_library(DESKTOP_APP_TMATH_LIBRARY tmath_c REQUIRED)
        target_link_libraries(external_tmath PUBLIC "${DESKTOP_APP_TMATH_LIBRARY}")
    endif()
    find_path(DESKTOP_APP_TMATH_INCLUDE_DIR tmath.h PATH_SUFFIXES tmath REQUIRED)
    set(tmath_replay "${DESKTOP_APP_TMATH_INCLUDE_DIR}")
    set(tmath_include "${DESKTOP_APP_TMATH_INCLUDE_DIR}")
endif()

target_sources(external_tmath
PRIVATE
    ${tmath_replay}/tmath_replay.cpp
)

# Consumers call Q_INIT_RESOURCE(tmath_fonts), as the linker may drop the
# resource unit of a static library, or register external_tmath.rcc on macOS.
target_sources(external_tmath PRIVATE ${tmath_replay}/tmath_fonts.qrc)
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
