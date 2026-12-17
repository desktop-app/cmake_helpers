# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

add_library(external_tinyasr INTERFACE IMPORTED GLOBAL)
add_library(desktop-app::external_tinyasr ALIAS external_tinyasr)

if (TARGET tdesktop_rust_build)
    if (APPLE)
        # Not SYSTEM: clang's -MMD must track speech header changes.
        set_target_properties(external_tinyasr PROPERTIES SYSTEM OFF)
    endif()
    set(tinyasr_include ${third_party_loc}/tinyasr/include)
else()
    if (NOT TARGET desktop-app::external_tdesktop_rust)
        find_library(DESKTOP_APP_TINYASR_LIBRARY tinyasr REQUIRED)
        target_link_libraries(external_tinyasr INTERFACE "${DESKTOP_APP_TINYASR_LIBRARY}")
    endif()
    find_path(DESKTOP_APP_TINYASR_INCLUDE_DIR tinyasr.h PATH_SUFFIXES tinyasr REQUIRED)
    set(tinyasr_include "${DESKTOP_APP_TINYASR_INCLUDE_DIR}")
endif()

target_include_directories(external_tinyasr
INTERFACE
    ${tinyasr_include}
)

target_link_libraries(external_tinyasr
INTERFACE
    $<TARGET_NAME_IF_EXISTS:desktop-app::external_tdesktop_rust>
)
