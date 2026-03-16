cmake_minimum_required(VERSION 3.16)
project(ffi C ASM)

# Values for ffi.h.in template (x86_64 Windows MinGW)
set(VERSION                  "3.4.7")
set(TARGET                   "X86_WIN64")
set(HAVE_LONG_DOUBLE         "1")
set(FFI_EXEC_TRAMPOLINE_TABLE "0")

configure_file(include/ffi.h.in "${CMAKE_CURRENT_BINARY_DIR}/include/ffi.h" @ONLY)

set(FFI_SOURCES
    src/prep_cif.c
    src/types.c
    src/raw_api.c
    src/java_raw_api.c
    src/closures.c
    src/tramp.c
    src/x86/ffiw64.c
    src/x86/win64.S
)

add_library(ffi STATIC ${FFI_SOURCES})

target_include_directories(ffi
    PRIVATE
        include
        src/x86
        "${CMAKE_CURRENT_BINARY_DIR}/include"
    PUBLIC
        "${CMAKE_CURRENT_BINARY_DIR}/include")

target_compile_definitions(ffi PRIVATE FFI_BUILDING)

install(TARGETS ffi ARCHIVE DESTINATION lib)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/include/ffi.h"
    include/ffi_cfi.h
    include/ffi_common.h
    include/fficonfig.h
    include/tramp.h
    src/x86/ffitarget.h
    DESTINATION include)
