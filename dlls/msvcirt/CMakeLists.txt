cmake_minimum_required(VERSION 3.22)

set(MSVCIRT_GENERATED_STUBS ${CMAKE_CURRENT_BINARY_DIR}/generated_stubs.c)
set(MSVCIRT_DEF ${CMAKE_CURRENT_BINARY_DIR}/msvcirt.def)

# Generate stub implementations from spec
add_custom_command(
    OUTPUT ${MSVCIRT_GENERATED_STUBS}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_STUBS_TOOL}
        --arch i386
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcirt.spec
        ${MSVCIRT_GENERATED_STUBS}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcirt.spec
        ${GENERATE_STUBS_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcirt stubs"
    VERBATIM
)

# Generate .def file from spec
add_custom_command(
    OUTPUT ${MSVCIRT_DEF}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_DEF_TOOL}
        --arch i386
        --no-stdcall-suffix
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcirt.spec
        ${MSVCIRT_DEF}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcirt.spec
        ${GENERATE_DEF_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcirt.def"
    VERBATIM
)

# msvcirt is built from its own iostream implementation plus the shared
# C++ exception support that lives in msvcp90 (PARENTSRC in Wine).
add_library(msvcirt SHARED
    msvcirt.c
    ../msvcp90/exception.c
    # __acrt_iob_func shim. In Wine this lives in msvcrt's import library
    # (iob.c, "#pragma makedep implib"); our import library is generated from
    # the spec only, so compile the shim in here to resolve stdin/stdout/stderr
    # against msvcrt's exported __iob_func.
    ../msvcrt/iob.c
    ${MSVCIRT_GENERATED_STUBS}
    ../winecrt0/crt_dllmain.c
    ../winecrt0/setjmp.c
    ../winecrt0/exception.c
    ${MSVCIRT_DEF}
)

set_target_properties(msvcirt PROPERTIES
    PREFIX ""
    OUTPUT_NAME msvcirt
)

target_compile_definitions(msvcirt
    PRIVATE
        _CRTIMP=
        _MSVCR_VER=0
        _MSVCIRT
        _NTSYSTEM_
        __WINE_PE_BUILD
)

target_compile_options(msvcirt
    PRIVATE
        -fno-builtin
        -fno-strict-aliasing
        -fno-omit-frame-pointer
        -Wno-deprecated-declarations
        -Wno-unused-parameter
        -Wno-missing-braces
        -Wno-ignored-qualifiers
)

target_link_options(msvcirt
    PRIVATE
        -Wl,--enable-stdcall-fixup
)

target_include_directories(msvcirt
    PRIVATE
        ${PROJECT_SOURCE_DIR}/dlls/msvcirt
        ${PROJECT_SOURCE_DIR}/dlls/msvcp90
        ${PROJECT_SOURCE_DIR}/dlls/msvcrt
        ${PROJECT_SOURCE_DIR}/include
        ${PROJECT_SOURCE_DIR}/include/msvcrt
        ${PROJECT_SOURCE_DIR}/include/wine
)

target_link_libraries(msvcirt
    PRIVATE
        msvcrt_import_lib
        kernel32_import_lib
        ntdll_import_lib
)

if (CMAKE_C_COMPILER_ID MATCHES "Clang")
    target_link_libraries(msvcirt
        PRIVATE
            ${CMAKE_SOURCE_DIR}/vendor/libclang_rt.builtins-i386.a
    )
endif()
