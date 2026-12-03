# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

add_library(external_microtex INTERFACE IMPORTED GLOBAL)
add_library(desktop-app::external_microtex ALIAS external_microtex)

# Only MicroTeX's Qt graphics and its TeX fonts are built, from the
# desktop-app fork (which carries the Qt setPixelSize fix). tmath lays the
# formulas out and paints them through this code, see external/tmath.
add_library(external_microtex_bundled STATIC)
init_target(external_microtex_bundled "(external)")

set(microtex_loc ${third_party_loc}/MicroTeX)
set(microtex_src ${microtex_loc}/src)

target_sources(external_microtex_bundled
PRIVATE
    ${microtex_src}/platform/qt/graphic_qt.cpp
)

# Not SYSTEM for the producer's own sources or its layout-coupled consumer:
# clang's -MMD leaves system headers out of generated dependency files. Keeping
# both include paths ordinary makes MicroTeX and td_iv objects track header
# changes instead of retaining objects compiled against older class layouts.
target_include_directories(external_microtex_bundled
PRIVATE
    ${microtex_src}
)

# MSVC tracks dependencies with /showIncludes, SYSTEM only silences warnings.
if (MSVC)
    target_include_directories(external_microtex_bundled
    SYSTEM INTERFACE
        ${microtex_src}
    )
else()
    target_include_directories(external_microtex_bundled
    INTERFACE
        ${microtex_src}
    )
endif()

# BUILD_QT selects the Qt graphics backend in MicroTeX's config.h gates.
# Must be PUBLIC because it's checked from public headers (graphic_qt.h).
target_compile_definitions(external_microtex_bundled
PUBLIC
    BUILD_QT
)

target_link_libraries(external_microtex_bundled
PUBLIC
    desktop-app::external_qt
)

# Bundle the TeX fonts into Qt resources under prefix /res. With the
# Font_qt(file, size) ":/" prepend in src/platform/qt/graphic_qt.cpp, font
# files resolve to ":/res/..." without any disk dependency. Consumers must
# call Q_INIT_RESOURCE(bundled) at startup: the resource-init translation
# unit lives inside a static library, and without an explicit reference the
# linker may drop it.
target_sources(external_microtex_bundled PRIVATE ${microtex_loc}/res/bundled.qrc)
target_prepare_qrc(external_microtex_bundled)

# Tame upstream warnings; this is third-party code under MIT and we
# don't want /W4 noise drowning real diagnostics. The flags MUST be
# delivered via an INTERFACE library linked AFTER common_options, so
# their INTERFACE_COMPILE_OPTIONS land last on the compile command line
# (target's own PRIVATE COMPILE_OPTIONS would be ordered BEFORE the
# linked-library INTERFACE_COMPILE_OPTIONS by CMake, letting common_options'
# /W4 /WX silently win).
add_library(external_microtex_warnings_off INTERFACE)
if (MSVC)
    target_compile_options(external_microtex_warnings_off
    INTERFACE
        /W0
        /WX-
    )
else()
    target_compile_options(external_microtex_warnings_off
    INTERFACE
        -w
        -Wno-error
    )
endif()
target_link_libraries(external_microtex_bundled
PRIVATE
    external_microtex_warnings_off
)

target_link_libraries(external_microtex
INTERFACE
    external_microtex_bundled
)
