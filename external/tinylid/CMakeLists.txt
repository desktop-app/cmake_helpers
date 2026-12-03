# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

add_library(external_tinylid INTERFACE IMPORTED GLOBAL)
add_library(desktop-app::external_tinylid ALIAS external_tinylid)

if (DESKTOP_APP_USE_PACKAGED OR LINUX)
    if (NOT TARGET desktop-app::external_tdesktop_rust)
        find_library(DESKTOP_APP_TINYLID_LIBRARY tinylid REQUIRED)
        target_link_libraries(external_tinylid INTERFACE "${DESKTOP_APP_TINYLID_LIBRARY}")
    endif()
    find_path(DESKTOP_APP_TINYLID_INCLUDE_DIR tinylid.h PATH_SUFFIXES tinylid REQUIRED)
    set(tinylid_include "${DESKTOP_APP_TINYLID_INCLUDE_DIR}")
elseif (WIN32)
    set(tinylid_include ${libs_loc}/tdesktop_rust/out/include/tinylid)
elseif (APPLE)
    # Not SYSTEM: clang's -MMD must track speech header changes.
    set_target_properties(external_tinylid PROPERTIES SYSTEM OFF)
    set(tinylid_include ${libs_loc}/local/include/tinylid)
endif()

target_include_directories(external_tinylid
INTERFACE
    ${tinylid_include}
)

target_link_libraries(external_tinylid
INTERFACE
    $<TARGET_NAME_IF_EXISTS:desktop-app::external_tdesktop_rust>
)
