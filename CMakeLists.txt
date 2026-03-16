cmake_minimum_required(VERSION 3.16)
project(ffi C ASM)

# ---------------------------------------------------------------------------
# Platform detection
# ---------------------------------------------------------------------------
set(FFI_VERSION "3.4.7")
set(VERSION     "${FFI_VERSION}")   # used by ffi.h.in @VERSION@
set(FFI_EXEC_TRAMPOLINE_TABLE 0)   # used by ffi.h.in @FFI_EXEC_TRAMPOLINE_TABLE@

if(WIN32)
    set(TARGET                       "X86_WIN64")
    set(FFI_OS                       "Windows")
    set(HAVE_DLFCN_H                 0)
    set(HAVE_HIDDEN_VISIBILITY_ATTRIBUTE 0)   # .hidden is ELF-only
    set(HAVE_MMAP                    0)
    set(HAVE_SYS_MMAN_H              0)
    set(FFI_SIZEOF_LONG_DOUBLE       16)
    set(HAVE_LONG_DOUBLE             1)
elseif(APPLE)
    set(TARGET                       "X86_64")
    set(FFI_OS                       "Darwin")
    set(HAVE_DLFCN_H                 1)
    set(HAVE_HIDDEN_VISIBILITY_ATTRIBUTE 1)
    set(HAVE_MMAP                    1)
    set(HAVE_SYS_MMAN_H              1)
    set(FFI_SIZEOF_LONG_DOUBLE       16)
    set(HAVE_LONG_DOUBLE             1)
else()
    set(TARGET                       "X86_64")
    set(FFI_OS                       "Linux")
    set(HAVE_DLFCN_H                 1)
    set(HAVE_HIDDEN_VISIBILITY_ATTRIBUTE 1)
    set(HAVE_MMAP                    1)
    set(HAVE_SYS_MMAN_H              1)
    set(FFI_SIZEOF_LONG_DOUBLE       16)
    set(HAVE_LONG_DOUBLE             1)
endif()

if(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|ARM64|arm64")
    set(TARGET "AARCH64")
endif()

set(FFI_ARCH "${CMAKE_SYSTEM_PROCESSOR}")

# ---------------------------------------------------------------------------
# Generate headers
# ---------------------------------------------------------------------------
configure_file(include/ffi.h.in
    "${CMAKE_CURRENT_BINARY_DIR}/include/ffi.h" @ONLY)

# FFI_FFICONFIG_TEMPLATE can be passed from the parent project's cmake/libffi/
# directory so fficonfig.h.in doesn't need to live inside the submodule.
if(NOT FFI_FFICONFIG_TEMPLATE)
    set(FFI_FFICONFIG_TEMPLATE "${CMAKE_CURRENT_SOURCE_DIR}/fficonfig.h.in")
endif()
configure_file("${FFI_FFICONFIG_TEMPLATE}"
    "${CMAKE_CURRENT_BINARY_DIR}/include/fficonfig.h" @ONLY)

# ---------------------------------------------------------------------------
# Sources
# ---------------------------------------------------------------------------
if(WIN32 OR (CMAKE_SYSTEM_NAME STREQUAL "Windows"))
    # win64.S contains raw `.hidden` directives which are ELF-only and
    # cause assembler errors on PE/COFF (llvm-mingw / lld).
    # Strip them out into a patched copy in the binary directory.
    set(_WIN64_S_IN  "${CMAKE_CURRENT_SOURCE_DIR}/src/x86/win64.S")
    set(_WIN64_S_OUT "${CMAKE_CURRENT_BINARY_DIR}/win64_pe.S")
    file(READ "${_WIN64_S_IN}" _win64_content)
    string(REGEX REPLACE "\\.hidden[^\n]*\n" "" _win64_content "${_win64_content}")
    file(WRITE "${_WIN64_S_OUT}" "${_win64_content}")

    set(FFI_SOURCES
        src/prep_cif.c
        src/types.c
        src/raw_api.c
        src/java_raw_api.c
        src/closures.c
        src/tramp.c
        src/x86/ffiw64.c
        "${_WIN64_S_OUT}"
    )
elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|ARM64|arm64")
    set(FFI_SOURCES
        src/prep_cif.c
        src/types.c
        src/raw_api.c
        src/java_raw_api.c
        src/closures.c
        src/tramp.c
        src/aarch64/ffi.c
        src/aarch64/sysv.S
    )
else()
    set(FFI_SOURCES
        src/prep_cif.c
        src/types.c
        src/raw_api.c
        src/java_raw_api.c
        src/closures.c
        src/tramp.c
        src/x86/ffi64.c
        src/x86/ffiw64.c
        src/x86/unix64.S
        src/x86/win64.S
    )
endif()

add_library(ffi STATIC ${FFI_SOURCES})

target_include_directories(ffi
    PRIVATE
        include
        src/x86
        src/aarch64
        "${CMAKE_CURRENT_BINARY_DIR}/include"
    PUBLIC
        "${CMAKE_CURRENT_BINARY_DIR}/include")

target_compile_definitions(ffi PRIVATE FFI_BUILDING)

install(TARGETS ffi ARCHIVE DESTINATION lib)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/include/ffi.h"
    "${CMAKE_CURRENT_BINARY_DIR}/include/fficonfig.h"
    include/ffi_cfi.h
    include/ffi_common.h
    include/tramp.h
    DESTINATION include)

if(WIN32 OR (CMAKE_SYSTEM_NAME STREQUAL "Windows"))
    install(FILES src/x86/ffitarget.h DESTINATION include)
elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|ARM64|arm64")
    install(FILES src/aarch64/ffitarget.h DESTINATION include)
else()
    install(FILES src/x86/ffitarget.h DESTINATION include)
endif()
