cmake_minimum_required(VERSION 3.20)
project(moondnb C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

option(MNB_BUILD_TESTS "Build unit tests" ON)
option(MNB_BUILD_TOOLS "Build offline render and verification tools" ON)
option(MNB_ENABLE_SANITIZERS "Enable ASan + UBSan (Linux GCC/Clang)" OFF)
option(MNB_BUILD_WEB "Build Emscripten WebAssembly module" OFF)

if (CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    add_compile_options(-Wall -Wextra -Werror)
    if (MNB_ENABLE_SANITIZERS)
        add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
        add_link_options(-fsanitize=address,undefined)
    endif()
endif()

file(GLOB_RECURSE MNB_CORE_SOURCES
    "${CMAKE_CURRENT_SOURCE_DIR}/core/*.c"
)

add_library(mnb_core STATIC ${MNB_CORE_SOURCES})
target_include_directories(mnb_core PUBLIC
    "${CMAKE_CURRENT_SOURCE_DIR}/core/include"
)
if (UNIX AND NOT EMSCRIPTEN)
    target_link_libraries(mnb_core PUBLIC m)
endif()

if (MNB_BUILD_TESTS AND NOT EMSCRIPTEN)
    enable_testing()
    add_library(mnb_hal_test STATIC
        "${CMAKE_CURRENT_SOURCE_DIR}/platform/test/mnb_hal_test.c"
    )
    target_include_directories(mnb_hal_test PUBLIC
        "${CMAKE_CURRENT_SOURCE_DIR}/hal"
        "${CMAKE_CURRENT_SOURCE_DIR}/core/include"
    )

    function(mnb_add_test name src)
        add_executable(${name} "${CMAKE_CURRENT_SOURCE_DIR}/${src}")
        target_include_directories(${name} PRIVATE
            "${CMAKE_CURRENT_SOURCE_DIR}/third_party/mnb_test"
            "${CMAKE_CURRENT_SOURCE_DIR}/hal"
        )
        target_link_libraries(${name} PRIVATE mnb_core mnb_hal_test)
        if (UNIX AND NOT APPLE)
            target_link_libraries(${name} PRIVATE m)
        endif()
        add_test(NAME ${name} COMMAND ${name})
    endfunction()

    mnb_add_test(test_moondnb_core tests/unit/test_moondnb_core.c)
endif()

if (MNB_BUILD_TOOLS AND NOT EMSCRIPTEN)
    add_executable(mnb_verify "${CMAKE_CURRENT_SOURCE_DIR}/tools/verify_suite/mnb_verify.c")
    target_link_libraries(mnb_verify PRIVATE mnb_core)
    if (UNIX AND NOT APPLE)
        target_link_libraries(mnb_verify PRIVATE m)
    endif()
    set_target_properties(mnb_verify PROPERTIES RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/tools")
endif()

if (EMSCRIPTEN OR MNB_BUILD_WEB)
    add_executable(moondnb_web "${CMAKE_CURRENT_SOURCE_DIR}/platform/web/main_web.c")
    target_include_directories(moondnb_web PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/hal")
    target_link_libraries(moondnb_web PRIVATE mnb_core)
    set_target_properties(moondnb_web PROPERTIES OUTPUT_NAME "moondnb" SUFFIX ".js")
    target_link_options(moondnb_web PRIVATE
        "-sMODULARIZE=1"
        "-sEXPORT_NAME=MoonDnBModule"
        "-sALLOW_MEMORY_GROWTH=1"
        "-sEXPORTED_FUNCTIONS=['_malloc','_free','_mnb_web_init','_mnb_web_process','_mnb_web_service','_mnb_web_render','_mnb_web_fb_rgba','_mnb_web_button','_mnb_web_key','_mnb_web_encoder','_mnb_web_btn_led','_mnb_web_key_led']"
        "-sEXPORTED_RUNTIME_METHODS=['HEAPF32','HEAPU8']"
    )
endif()
