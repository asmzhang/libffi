cmake_minimum_required(VERSION 3.15)
project(libffi C ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# 启用汇编语言支持
enable_language(ASM)

# 检查目标架构
if(CMAKE_SYSTEM_PROCESSOR STREQUAL "AMD64" OR CMAKE_SYSTEM_PROCESSOR STREQUAL "x86_64")
    set(ARCH "x86")
    set(TARGET "X86_64")
elseif(CMAKE_SYSTEM_PROCESSOR STREQUAL "ARM64")
    set(ARCH "aarch64")
    set(TARGET "AARCH64")
else()
    message(FATAL_ERROR "Unsupported architecture: ${CMAKE_SYSTEM_PROCESSOR}")
endif()

# 核心源文件（与Makefile.am保持一致）
set(LIBFFI_SOURCES
    src/prep_cif.c
    src/types.c
    src/raw_api.c
    src/java_raw_api.c
    src/closures.c
    src/tramp.c
    src/dlmalloc.c
)

# 架构特定源文件
if(ARCH STREQUAL "x86")
    list(APPEND LIBFFI_SOURCES
        src/x86/ffi.c
    )
    if(WIN32)
        list(APPEND LIBFFI_SOURCES 
            src/x86/ffiw64.c
            src/x86/win64.S
        )
        # 在Windows上使用Windows 64位汇编实现
        set(LIBFFI_WIN64_DEFINITIONS
            FFI_WIN64
            X86_WIN64
            NO_GETENV
        )
    else()
        list(APPEND LIBFFI_SOURCES 
            src/x86/ffi64.c
            src/x86/unix64.c
            src/x86/unix64.S
        )
        set(LIBFFI_X86_64_DEFINITIONS
            X86_64
        )
    endif()
elseif(ARCH STREQUAL "aarch64")
    list(APPEND LIBFFI_SOURCES src/aarch64/ffi.c)
endif()

# 调试源文件（可选）
option(FFI_DEBUG "Enable debugging mode" OFF)
if(FFI_DEBUG)
    list(APPEND LIBFFI_SOURCES src/debug.c)
    add_definitions(-DFFI_DEBUG)
endif()

# 使用CMake的configure_file命令处理ffi.h.in模板
set(HAVE_LONG_DOUBLE 0)
set(FFI_EXEC_TRAMPOLINE_TABLE 0)

configure_file(include/ffi.h.in ${CMAKE_BINARY_DIR}/include/ffi.h @ONLY)
configure_file(include/fficonfig.h ${CMAKE_BINARY_DIR}/include/fficonfig.h COPYONLY)

# 创建静态库
add_library(ffi STATIC ${LIBFFI_SOURCES})

# 头文件目录 - 目标属性
target_include_directories(ffi
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_BINARY_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src/${ARCH}>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
)

# 编译定义 - 目标属性
target_compile_definitions(ffi
    PRIVATE
        FFI_BUILDING=1
        STDC_HEADERS=1
        $<$<BOOL:${WIN32}>:X86_64>
        $<$<BOOL:${WIN32}>:X86_WIN64>
        $<$<BOOL:${WIN32}>:FFI_EFI64=FFI_WIN64>
        $<$<BOOL:${WIN32}>:FFI_UNIX64=FFI_WIN64>
        $<$<BOOL:${WIN32}>:_WIN32>
)

# 应用架构特定的编译定义
if(ARCH STREQUAL "x86")
    if(WIN32)
        # Windows 平台配置
        target_compile_definitions(ffi PRIVATE 
            X86_WIN64 
            X86_64 
            NO_GETENV
        )
    else()
        # Unix 平台配置
        target_compile_definitions(ffi PRIVATE ${LIBFFI_X86_64_DEFINITIONS})
    endif()
elseif(ARCH STREQUAL "aarch64")
    target_compile_definitions(ffi PRIVATE AARCH64)
endif()

# 编译选项 - 与Makefile.am保持一致
if(MSVC)
    target_compile_options(ffi PRIVATE
        /W3
        /wd4996
        /wd4090
    )
else()
    target_compile_options(ffi PRIVATE
        -Wall
        -Wextra
        -Wno-unused-parameter
        -Wno-unused-variable
        -Wno-missing-field-initializers
    )
endif()

# 链接选项
if(NOT MSVC)
    target_link_libraries(ffi PRIVATE ${CMAKE_DL_LIBS})
endif()



# 导出目标
add_library(LibFFI::LibFFI ALIAS ffi)

# 安装配置
include(GNUInstallDirs)
install(TARGETS ffi
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

# 头文件安装
install(FILES
    include/ffi_cfi.h
    include/ffi_common.h
    include/tramp.h
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

# 安装生成的配置文件
install(FILES 
    ${CMAKE_BINARY_DIR}/include/ffi.h 
    ${CMAKE_BINARY_DIR}/include/fficonfig.h 
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

message(STATUS "libffi configured for ${CMAKE_SYSTEM_PROCESSOR}")