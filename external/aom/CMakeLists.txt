# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

if (DESKTOP_APP_USE_PACKAGED)
    add_library(external_aom INTERFACE IMPORTED GLOBAL)
    add_library(desktop-app::external_aom ALIAS external_aom)

    find_package(PkgConfig REQUIRED)
    pkg_check_modules(DESKTOP_APP_AOM REQUIRED IMPORTED_TARGET aom>=3.10.0)

    target_link_libraries(external_aom INTERFACE PkgConfig::DESKTOP_APP_AOM)
    return()
endif()

add_library(external_aom STATIC IMPORTED GLOBAL)
add_library(desktop-app::external_aom ALIAS external_aom)

if (WIN32)
    target_include_directories(external_aom SYSTEM
    INTERFACE
        ${libs_loc}/local/include
    )
    set_target_properties(external_aom PROPERTIES
        IMPORTED_LOCATION "${libs_loc}/libaom/out/Release/aom.lib"
        IMPORTED_LOCATION_DEBUG "${libs_loc}/libaom/out/Debug/aom.lib"
    )
elseif (APPLE)
    target_include_directories(external_aom SYSTEM
    INTERFACE
        ${libs_loc}/local/include
    )
    set_target_properties(external_aom PROPERTIES
        IMPORTED_LOCATION ${libs_loc}/local/lib/libaom.a
    )
else()
    find_library(DESKTOP_APP_AOM_LIBRARIES libaom.a REQUIRED)
    set_target_properties(external_aom PROPERTIES
        IMPORTED_LOCATION "${DESKTOP_APP_AOM_LIBRARIES}"
    )
endif()
