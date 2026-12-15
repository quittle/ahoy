# Copyright (c) 2026 Dustin Toff
# Licensed under Apache License v2.0

cmake_minimum_required(VERSION 3.21)

project(ahoy VERSION 2.0.0 LANGUAGES CXX)

add_library(ahoy
    src/internal/assign.cc
    src/internal/formal_parameter.cc
    src/internal/type.cc
    src/parameter.cc
    src/parser.cc
)
add_library(ahoy::ahoy ALIAS ahoy)

include(GNUInstallDirs)
target_include_directories(ahoy PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)
target_compile_features(ahoy PUBLIC cxx_std_14)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    set(AHOY_WARNING_CANDIDATES
        -Wall
        -Werror
        -Wextra
        -Weffc++
        -Woverloaded-virtual
        -Wpedantic
        -Wsequence-point
        -Wunused
        -Wunused-function
        -Wunused-parameter
        -pedantic-errors
    )
    include(CheckCXXCompilerFlag)
    foreach(flag IN LISTS AHOY_WARNING_CANDIDATES)
        string(MAKE_C_IDENTIFIER "AHOY_HAS${flag}" flag_var)
        check_cxx_compiler_flag(${flag} ${flag_var})
        if(${flag_var})
            list(APPEND AHOY_WARNINGS ${flag})
        endif()
    endforeach()
endif()
target_compile_options(ahoy PRIVATE ${AHOY_WARNINGS})

install(TARGETS ahoy EXPORT ahoyTargets
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(EXPORT ahoyTargets
    FILE ahoyTargets.cmake
    NAMESPACE ahoy::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ahoy
)

include(CMakePackageConfigHelpers)
configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/ahoyConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/ahoyConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ahoy
)
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/ahoyConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/ahoyConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/ahoyConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ahoy
)

option(AHOY_BUILD_EXAMPLES "Build the ahoy examples" ${PROJECT_IS_TOP_LEVEL})
if(AHOY_BUILD_EXAMPLES)
    add_executable(sample examples/sample_main.cc)
    target_link_libraries(sample PRIVATE ahoy::ahoy)
    target_compile_options(sample PRIVATE ${AHOY_WARNINGS})
endif()

include(CTest)
if(BUILD_TESTING AND PROJECT_IS_TOP_LEVEL)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG v1.14.0
    )
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)

    add_executable(unit_tests
        tst/internal/assign_ut.cc
        tst/internal/formal_parameter_ut.cc
        tst/internal/static_assert_helper_ut.cc
        tst/internal/type_ut.cc
        tst/parameter_ut.cc
        tst/parser_manual_ut.cc
        tst/parser_ut.cc
    )
    target_link_libraries(unit_tests PRIVATE ahoy::ahoy GTest::gtest_main GTest::gmock)
    target_compile_options(unit_tests PRIVATE ${AHOY_WARNINGS})

    include(GoogleTest)
    gtest_discover_tests(unit_tests)
endif()
