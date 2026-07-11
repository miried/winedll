cmake_minimum_required(VERSION 3.22)

set(MSVCRT20_GENERATED_STUBS ${CMAKE_CURRENT_BINARY_DIR}/generated_stubs.c)
set(MSVCRT20_DEF ${CMAKE_CURRENT_BINARY_DIR}/msvcrt20.def)

add_custom_command(
    OUTPUT ${MSVCRT20_GENERATED_STUBS}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_STUBS_TOOL}
        --arch i386
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt20.spec
        ${MSVCRT20_GENERATED_STUBS}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt20.spec
        ${GENERATE_STUBS_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcrt20 stubs"
    VERBATIM
)

add_custom_command(
    OUTPUT ${MSVCRT20_DEF}
    COMMAND ${Python3_EXECUTABLE} ${GENERATE_DEF_TOOL}
        --arch i386
        --no-stdcall-suffix
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt20.spec
        ${MSVCRT20_DEF}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/msvcrt20.spec
        ${GENERATE_DEF_TOOL}
        ${SPEC_PARSER_LIB}
    COMMENT "Generating msvcrt20.def"
    VERBATIM
)

add_library(msvcrt20 SHARED
    msvcrt20.c
    ${MSVCRT20_GENERATED_STUBS}
    ../winecrt0/crt_dllmain.c
    ${MSVCRT20_DEF}
)

set_target_properties(msvcrt20 PROPERTIES
    PREFIX ""
    OUTPUT_NAME msvcrt20
)

target_compile_definitions(msvcrt20
    PRIVATE
        _CRTIMP=
        _MSVCR_VER=20
        _NTSYSTEM_
        __WINE_PE_BUILD
)

target_compile_options(msvcrt20
    PRIVATE
        -fno-builtin
        -fno-strict-aliasing
        -fno-omit-frame-pointer
        -Wno-deprecated-declarations
        -Wno-unused-parameter
        -Wno-missing-braces
        -Wno-ignored-qualifiers
)

target_link_options(msvcrt20
    PRIVATE
        -Wl,--enable-stdcall-fixup
)

target_include_directories(msvcrt20
    PRIVATE
        ${PROJECT_SOURCE_DIR}/include
        ${PROJECT_SOURCE_DIR}/include/msvcrt
        ${PROJECT_SOURCE_DIR}/include/wine
)

target_link_libraries(msvcrt20
    PRIVATE
        msvcrt_import_lib
)
