# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

add_library(external_tinylid INTERFACE IMPORTED GLOBAL)
add_library(desktop-app::external_tinylid ALIAS external_tinylid)

if (TARGET tdesktop_rust_build)
    if (APPLE)
        # Not SYSTEM: clang's -MMD must track speech header changes.
        set_target_properties(external_tinylid PROPERTIES SYSTEM OFF)
    endif()
    set(tinylid_include ${third_party_loc}/tinylid/include)
else()
    if (NOT TARGET desktop-app::external_tdesktop_rust)
        find_library(DESKTOP_APP_TINYLID_LIBRARY tinylid REQUIRED)
        target_link_libraries(external_tinylid INTERFACE "${DESKTOP_APP_TINYLID_LIBRARY}")
    endif()
    find_path(DESKTOP_APP_TINYLID_INCLUDE_DIR tinylid.h PATH_SUFFIXES tinylid REQUIRED)
    set(tinylid_include "${DESKTOP_APP_TINYLID_INCLUDE_DIR}")
endif()

target_include_directories(external_tinylid
INTERFACE
    ${tinylid_include}
)

target_link_libraries(external_tinylid
INTERFACE
    $<TARGET_NAME_IF_EXISTS:desktop-app::external_tdesktop_rust>
)
