cmake_minimum_required(VERSION 3.22)
project(ABDRMC303 VERSION 0.1.0 LANGUAGES C CXX)
if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

if(DEFINED ENV{ABDSHARED_CODE_DIR} AND NOT DEFINED ABDSHARED_CODE_DIR)
    set(ABDSHARED_CODE_DIR "$ENV{ABDSHARED_CODE_DIR}")
endif()
if(NOT DEFINED ABDSHARED_CODE_DIR OR "${ABDSHARED_CODE_DIR}" STREQUAL "")
    set(ABDSHARED_CODE_DIR "${CMAKE_CURRENT_LIST_DIR}/../../ABDShared/Code")
endif()
include("${ABDSHARED_CODE_DIR}/PluginWrapper/ABDRSynthTemplate.cmake")

set(MC303_ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
include("${MC303_ROOT}/DspSources.cmake")

abd_synth_template_dry(
    TARGET ABDRMC303
    ROOT_DIR "${MC303_ROOT}"
    ENGINE_LIB abdrmc303_engine
    SOURCES ${ABDRMC303_ADAPTER_SOURCES}
    COMPILE_DEFS ABDRMC303_HAS_WORKSPACE_SEEDER=1
    LINK_LIBS ABDShared::Mc303Synth ABDShared::SynthEngines ABDShared::SynthCore ABDShared::DiagnosticProbe ABDShared::PluginWrapper
    GOLDEN_FILE "${MC303_ROOT}/Tests/fixtures/golden_audio.json"
)

set(MC303_ROM_BANK_SIDECAR "${MC303_ROOT}/roland_mc303.abdbank")
set(MC303_VA_BANK_SIDECAR "${MC303_ROOT}/../ABDFactoryBanks/light/ABDRMC303/mc303_va_synthetic.abdbank")
foreach(_tgt IN ITEMS ABDRMC303_Standalone ABDRMC303_VST3 ABDRMC303_CLAP)
    if(TARGET ${_tgt})
        if(EXISTS "${MC303_ROM_BANK_SIDECAR}")
            add_custom_command(TARGET ${_tgt} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:${_tgt}>/FactoryBanks/ABDRMC303"
                COMMAND ${CMAKE_COMMAND} -E copy_if_different "${MC303_ROM_BANK_SIDECAR}" "$<TARGET_FILE_DIR:${_tgt}>/FactoryBanks/ABDRMC303/roland_mc303.abdbank"
            )
        endif()
        if(EXISTS "${MC303_VA_BANK_SIDECAR}")
            add_custom_command(TARGET ${_tgt} POST_BUILD
                COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:${_tgt}>/FactoryBanks/ABDRMC303"
                COMMAND ${CMAKE_COMMAND} -E copy_if_different "${MC303_VA_BANK_SIDECAR}" "$<TARGET_FILE_DIR:${_tgt}>/FactoryBanks/ABDRMC303/mc303_va_synthetic.abdbank"
            )
        endif()
    endif()
endforeach()

add_executable(ABDRMC303_DrySmoke "${MC303_ROOT}/Tests/Mc303DrySmoke.cpp")
target_link_libraries(ABDRMC303_DrySmoke PRIVATE abdrmc303_engine)

enable_testing()
add_test(NAME ABDRMC303_DrySmoke COMMAND ABDRMC303_DrySmoke)
