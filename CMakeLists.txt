cmake_minimum_required(VERSION 3.21)

project(
    fooyin_drmeter
    VERSION 0.4.0
    DESCRIPTION "Offline Dynamic Range (TT DR14) meter plugin for fooyin"
    LANGUAGES CXX
)

set(FOOYIN_MIN_VERSION "0.16.0")

option(DRMETER_BUILD_PLUGIN "Build Fooyin plugin targets" ON)
option(DRMETER_PACKAGE_BUNDLE "Add package_plugin target for .fyplugin bundle" OFF)
option(BUILD_TESTING "Build unit and integration tests" OFF)

include(CTest)

function(drmeter_apply_target_options target)
    if(MSVC)
        target_compile_options(${target} PRIVATE /utf-8 /Zc:__cplusplus /W4)
    elseif(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
        target_compile_options(${target} PRIVATE -Wall -Wextra -Wpedantic)
    endif()

    if(WIN32)
        target_compile_definitions(${target} PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN)
    endif()
endfunction()

if(DRMETER_BUILD_PLUGIN)
    find_package(Fooyin ${FOOYIN_MIN_VERSION} REQUIRED)
endif()

configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/src/core/drversion.h.in"
    "${CMAKE_CURRENT_BINARY_DIR}/generated/core/drversion.h"
    @ONLY
)

add_library(
    drmeter_core
    STATIC
        src/core/dranalyzer.cpp
        src/core/dranalyzer.h
        src/core/drlogformatter.cpp
        src/core/drlogformatter.h
        src/core/drtypes.h
)

target_compile_features(drmeter_core PUBLIC cxx_std_23)
target_include_directories(
    drmeter_core
    PUBLIC
        "${CMAKE_CURRENT_SOURCE_DIR}/src"
        "${CMAKE_CURRENT_BINARY_DIR}/generated"
)
set_target_properties(
    drmeter_core
    PROPERTIES
        CXX_EXTENSIONS OFF
        POSITION_INDEPENDENT_CODE ON
)

drmeter_apply_target_options(drmeter_core)

if(DRMETER_BUILD_PLUGIN)
    add_library(
        drmeter_plugin_logic
        STATIC
            src/plugin/dralbumgrouper.cpp
            src/plugin/dralbumgrouper.h
            src/plugin/drlogexporter.cpp
            src/plugin/drlogexporter.h
            src/plugin/drresultsmodel.cpp
            src/plugin/drresultsmodel.h
            src/plugin/drscanner.cpp
            src/plugin/drscanner.h
            src/plugin/drsettings.cpp
            src/plugin/drsettings.h
            src/plugin/drtagwriter.cpp
            src/plugin/drtagwriter.h
    )

    target_compile_features(drmeter_plugin_logic PUBLIC cxx_std_23)
    target_include_directories(drmeter_plugin_logic PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/src")
    target_compile_definitions(
        drmeter_plugin_logic
        PUBLIC
            QT_USE_QSTRINGBUILDER
        PRIVATE
            FOOYIN_SDK_VERSION="${Fooyin_VERSION}"
    )
    target_link_libraries(
        drmeter_plugin_logic
        PUBLIC
            drmeter_core
            Fooyin::Core
            Fooyin::Utils
    )
    set_target_properties(
        drmeter_plugin_logic
        PROPERTIES
            AUTOMOC ON
            CXX_EXTENSIONS OFF
            POSITION_INDEPENDENT_CODE ON
    )

    drmeter_apply_target_options(drmeter_plugin_logic)

    create_fooyin_plugin(
        drmeter
        NO_INSTALL
        JSON_IN src/plugin/drmeter.json.in
        DEPENDS
            drmeter_plugin_logic
            Fooyin::Core
            Fooyin::Gui
            Fooyin::Utils
        SOURCES
            src/plugin/drmeterplugin.cpp
            src/plugin/drmeterplugin.h
            src/plugin/drprogressdialog.cpp
            src/plugin/drprogressdialog.h
            src/plugin/drresultsdialog.cpp
            src/plugin/drresultsdialog.h
    )

    target_compile_features(drmeter PRIVATE cxx_std_23)
    set_target_properties(
        drmeter
        PROPERTIES
            CXX_EXTENSIONS OFF
            LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}"
            RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}"
    )

    drmeter_apply_target_options(drmeter)

    set(DRMETER_PLUGIN_INSTALL_DIR
        "${FOOYIN_PLUGIN_INSTALL_DIR}"
        CACHE STRING
        "Plugin install directory relative to CMAKE_INSTALL_PREFIX"
    )

    if(NOT CMAKE_SKIP_INSTALL_RULES)
        install(
            TARGETS drmeter
            RUNTIME DESTINATION "${DRMETER_PLUGIN_INSTALL_DIR}"
            LIBRARY DESTINATION "${DRMETER_PLUGIN_INSTALL_DIR}"
        )
    endif()

    if(DRMETER_PACKAGE_BUNDLE)
        create_fooyin_plugin_bundle(
            drmeter
            NAME fooyin-drmeter
            FILES README.md
            LICENSE_FILES LICENSE
        )
    endif()
endif()

if(BUILD_TESTING)
    find_package(GTest QUIET)
    if(NOT GTest_FOUND)
        include(FetchContent)
        set(BUILD_GMOCK OFF CACHE BOOL "" FORCE)
        set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
        if(MSVC)
            set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
        endif()
        FetchContent_Declare(
            googletest
            GIT_REPOSITORY https://github.com/google/googletest.git
            GIT_TAG v1.16.0
            GIT_SHALLOW TRUE
        )
        FetchContent_MakeAvailable(googletest)
    endif()
    include(GoogleTest)

    add_executable(
        drmeter_core_tests
        tests/dranalyzer_test.cpp
        tests/drlogformatter_test.cpp
        tests/smoke_test.cpp
    )
    target_link_libraries(drmeter_core_tests PRIVATE drmeter_core GTest::gtest_main)
    target_compile_features(drmeter_core_tests PRIVATE cxx_std_23)
    set_target_properties(drmeter_core_tests PROPERTIES CXX_EXTENSIONS OFF)

    drmeter_apply_target_options(drmeter_core_tests)

    gtest_discover_tests(drmeter_core_tests DISCOVERY_MODE PRE_TEST)

    if(DRMETER_BUILD_PLUGIN)
        add_executable(
            drmeter_integration_tests
            tests/integration_scanner_test.cpp
            tests/ui_model_export_test.cpp
        )
        target_link_libraries(drmeter_integration_tests PRIVATE drmeter_plugin_logic GTest::gtest)
        target_compile_features(drmeter_integration_tests PRIVATE cxx_std_23)
        set_target_properties(drmeter_integration_tests PROPERTIES AUTOMOC ON CXX_EXTENSIONS OFF)

        drmeter_apply_target_options(drmeter_integration_tests)

        gtest_discover_tests(drmeter_integration_tests DISCOVERY_MODE PRE_TEST)
    endif()
endif()
