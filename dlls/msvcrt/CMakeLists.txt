cmake_minimum_required(VERSION 3.22)

set(MSVCRT_GENERATED_STUBS ${CMAKE_CURRENT_BINARY_DIR}/generated_stubs.c)
set(MSVCRT_DEF ${CMAKE_CURRENT_BINARY_DIR}/msvcrt.def)

# Generate stub implementations from spec
add_custom_command(
    OUTPUT ${MSVCRT_GENERATED_STUBS}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_STUBS_TOOL}
        --arch i386
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt.spec
        ${MSVCRT_GENERATED_STUBS}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt.spec
        ${GENERATE_STUBS_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcrt stubs"
    VERBATIM
)

# Generate .def file from spec
add_custom_command(
    OUTPUT ${MSVCRT_DEF}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_DEF_TOOL}
        --arch i386
        --no-stdcall-suffix
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt.spec
        ${MSVCRT_DEF}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt.spec
        ${GENERATE_DEF_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcrt.def"
    VERBATIM
)

# Generate an import library so other DLLs (e.g. msvcirt) can import msvcrt.
set(MSVCRT_IMPORT_DEF ${CMAKE_CURRENT_BINARY_DIR}/msvcrt_import.def)
set(MSVCRT_IMPORT_LIB ${CMAKE_CURRENT_BINARY_DIR}/msvcrt.lib)

add_custom_command(
    OUTPUT ${MSVCRT_IMPORT_DEF}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_DEF_TOOL}
        --arch i386
        --imports-only
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt.spec
        ${MSVCRT_IMPORT_DEF}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt.spec
        ${GENERATE_DEF_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcrt import def"
    VERBATIM
)

add_custom_command(
    OUTPUT ${MSVCRT_IMPORT_LIB}
    COMMAND llvm-dlltool -m i386 -k -d ${MSVCRT_IMPORT_DEF} -l ${MSVCRT_IMPORT_LIB}
    DEPENDS ${MSVCRT_IMPORT_DEF}
    COMMENT "Generating msvcrt import library"
    VERBATIM
)

add_custom_target(msvcrt_import ALL DEPENDS ${MSVCRT_IMPORT_LIB})

add_library(msvcrt_import_lib STATIC IMPORTED GLOBAL)
set_target_properties(msvcrt_import_lib PROPERTIES
    IMPORTED_LOCATION ${MSVCRT_IMPORT_LIB}
)

add_dependencies(msvcrt_import_lib msvcrt_import)

add_library(msvcrt SHARED
    concurrency.c
    console.c
    cpp.c
    # crt_gccmain.c
    # crt_main.c
    # crt_winmain.c
    # crt_wmain.c
    # crt_wwinmain.c
    ctype.c
    data.c
    dir.c
    environ.c
    errno.c
    except.c
    except_i386.c
    exception_ptr.c
    exit.c
    file.c
    handler4.c
    heap.c
    # iob.c
    locale.c
    lock.c
    main.c
    math.c
    mathf.c
    mbcs.c
    misc.c
    # onexit.c
    process.c
    scanf.c
    sincos.c
    string.c
    thread.c
    time.c
    undname.c
    wcs.c
    ${MSVCRT_GENERATED_STUBS}
    ../winecrt0/crt_dllmain.c
    ../winecrt0/setjmp.c
    ../winecrt0/exception.c
    ${MSVCRT_DEF}
)

set(CMAKE_SHARED_LIBRARY_PREFIX "")
set_target_properties(msvcrt PROPERTIES OUTPUT_NAME msvcrt)

target_compile_definitions(msvcrt
    PRIVATE
        _CRTIMP=
        _MSVCR_VER=0
        _NTSYSTEM_
        __WINE_PE_BUILD
)

target_compile_options(msvcrt
    PRIVATE
        -fno-builtin
        -fno-strict-aliasing
        -fno-omit-frame-pointer
        -Wno-deprecated-declarations
        -Wno-unused-parameter
        -Wno-missing-braces
        -Wno-ignored-qualifiers
)

target_link_options(msvcrt
    PRIVATE
        -Wl,--enable-stdcall-fixup
)

target_include_directories(msvcrt
    PRIVATE
        ${PROJECT_SOURCE_DIR}/dlls/msvcrt
        ${PROJECT_SOURCE_DIR}/include
        ${PROJECT_SOURCE_DIR}/include/msvcrt
        ${PROJECT_SOURCE_DIR}/include/wine
)

target_link_libraries(msvcrt
    PRIVATE
        musl
        advapi32_import_lib
        kernel32_import_lib
        kernelbase_import_lib
        ntdll_import_lib
        user32_import_lib
)

if (CMAKE_C_COMPILER_ID MATCHES "Clang")
    target_link_libraries(msvcrt
        PRIVATE
            ${CMAKE_SOURCE_DIR}/vendor/libclang_rt.builtins-i386.a
    )
endif()
