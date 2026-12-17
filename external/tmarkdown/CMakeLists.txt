# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

# tmarkdown parses Markdown as cmark-gfm does, in tdesktop_rust.
add_library(external_tmarkdown INTERFACE IMPORTED GLOBAL)
add_library(desktop-app::external_tmarkdown ALIAS external_tmarkdown)

if (TARGET tdesktop_rust_build)
    set(tmarkdown_include ${third_party_loc}/tmarkdown/include)
else()
    if (NOT TARGET desktop-app::external_tdesktop_rust)
        find_library(DESKTOP_APP_TMARKDOWN_LIBRARY tmarkdown_c REQUIRED)
        target_link_libraries(external_tmarkdown INTERFACE "${DESKTOP_APP_TMARKDOWN_LIBRARY}")
    endif()
    find_path(DESKTOP_APP_TMARKDOWN_INCLUDE_DIR tmarkdown.h PATH_SUFFIXES tmarkdown REQUIRED)
    set(tmarkdown_include "${DESKTOP_APP_TMARKDOWN_INCLUDE_DIR}")
endif()

# Not SYSTEM, as for wallet_engine: clang's -MMD must track header changes.
target_include_directories(external_tmarkdown
INTERFACE
    ${tmarkdown_include}
)

target_link_libraries(external_tmarkdown
INTERFACE
    $<TARGET_NAME_IF_EXISTS:desktop-app::external_tdesktop_rust>
)
