# template_folding_cylindrical: Cylindrical folding: reflection folds, cylinder vaults and carvings, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/folding_cylindrical: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_folding_cylindrical CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_folding_cylindrical: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/cylindrical_folding/...`, the same path as inside wood.
add_library(template_folding_cylindrical STATIC
    src/templates/cylindrical_folding/corner_fan.cpp
    src/templates/cylindrical_folding/curved_folded_beam.cpp
    src/templates/cylindrical_folding/cylinder_carving.cpp
    src/templates/cylindrical_folding/cylinder_vault.cpp
    src/templates/cylindrical_folding/reflection_fold.cpp
)
target_include_directories(template_folding_cylindrical PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_folding_cylindrical PUBLIC $<COMPILE_ONLY:wood_core>)
if(NOT MSVC)
    target_compile_options(template_folding_cylindrical PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_folding_cylindrical REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_FOLDING_CYLINDRICAL_EXAMPLES
    templates_cylindrical_folding_12_octagon_vault
    templates_cylindrical_folding_13_curved_folded_beam
    templates_cylindrical_folding_14_corner_fan
    templates_cylindrical_folding_16_cylinder_carving
    templates_cylindrical_folding_17_cylinder_carving_rings
    templates_cylindrical_folding_1_reflection
    templates_cylindrical_folding_2_curved_folded_plate
    templates_cylindrical_folding_3_mendrisio_pavilion
    templates_cylindrical_folding_5_two_hinged_arch
    templates_cylindrical_folding_7_a_frame
    templates_cylindrical_folding_8_groin_vault
    templates_cylindrical_folding_9_pavilion_vault
)
foreach(example IN LISTS TEMPLATE_FOLDING_CYLINDRICAL_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_folding_cylindrical)
endforeach()
