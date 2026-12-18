# This file is part of Desktop App Toolkit,
# a set of libraries for developing nice desktop applications.
#
# For license and copyright information please follow this link:
# https://github.com/desktop-app/legal/blob/master/LEGAL

# Every Rust dependency is built into this one archive. A Rust staticlib
# carries its own copy of the standard library, so two of them define the
# runtime symbols that must stay global twice and the linker refuses the
# binary. Building them as one crate leaves a single runtime, and a single
# allocator, panic hook and backtrace machinery at run time.

# A packaged build takes that archive from the system, or else the libraries
# one by one when all of them are there. Otherwise it is built from the
# submodules, as in every other build.
if (DESKTOP_APP_USE_PACKAGED OR LINUX)
    find_library(DESKTOP_APP_TDESKTOP_RUST_LIBRARY tdesktop_rust)
    if (NOT DESKTOP_APP_TDESKTOP_RUST_LIBRARY)
        find_library(DESKTOP_APP_LOOM_ENGINE_LIBRARY loom_engine)
        find_library(DESKTOP_APP_TINYASR_LIBRARY tinyasr)
        find_library(DESKTOP_APP_TINYLID_LIBRARY tinylid)
        find_library(DESKTOP_APP_TLOTTIE_LIBRARY tlottie)
        find_library(DESKTOP_APP_TMARKDOWN_LIBRARY tmarkdown_c)
        find_library(DESKTOP_APP_TMATH_LIBRARY tmath_c)
        find_library(DESKTOP_APP_WALLET_ENGINE_LIBRARY wallet_engine)
        if (DESKTOP_APP_LOOM_ENGINE_LIBRARY
            AND DESKTOP_APP_TINYASR_LIBRARY
            AND DESKTOP_APP_TINYLID_LIBRARY
            AND DESKTOP_APP_TLOTTIE_LIBRARY
            AND DESKTOP_APP_TMARKDOWN_LIBRARY
            AND DESKTOP_APP_TMATH_LIBRARY
            AND DESKTOP_APP_WALLET_ENGINE_LIBRARY)
            return()
        endif()
    endif()
endif()

if (NOT DESKTOP_APP_TDESKTOP_RUST_LIBRARY)
    add_subdirectory(${submodules_loc}/tdesktop_rust ${CMAKE_BINARY_DIR}/tdesktop_rust)
    return()
endif()

add_library(external_tdesktop_rust_native STATIC IMPORTED GLOBAL)
add_library(external_tdesktop_rust INTERFACE IMPORTED GLOBAL)
add_library(desktop-app::external_tdesktop_rust ALIAS external_tdesktop_rust)

set_target_properties(external_tdesktop_rust_native PROPERTIES
    IMPORTED_LOCATION "${DESKTOP_APP_TDESKTOP_RUST_LIBRARY}"
)

target_link_libraries(external_tdesktop_rust
INTERFACE
    external_tdesktop_rust_native
)
