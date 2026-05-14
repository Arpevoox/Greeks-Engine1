cmake_minimum_required(VERSION 3.18)
project(GreeksEngine VERSION 1.0.0 LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)

option(ENABLE_CUDA "Enable CUDA GPU acceleration" ON)
option(ENABLE_QUANTLIB "Enable QuantLib benchmark" OFF)
option(ENABLE_TESTS "Build test executables" ON)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

include_directories(${CMAKE_SOURCE_DIR}/include)

find_package(CUDAToolkit QUIET)
if(CUDAToolkit_FOUND)
    message(STATUS "CUDA Toolkit found: ${CUDAToolkit_VERSION}")
    enable_language(CUDA)
else()
    message(WARNING "CUDA Toolkit not found, GPU acceleration will be disabled")
    set(ENABLE_CUDA OFF)
endif()

find_package(QuantLib QUIET)
if(QuantLib_FOUND)
    message(STATUS "QuantLib found: ${QuantLib_VERSION}")
    set(QUANTLIB_AVAILABLE 1)
else()
    message(WARNING "QuantLib not found, benchmark will use internal implementation")
    set(QUANTLIB_AVAILABLE 0)
endif()

set(GREEKS_SOURCES
    src/models/black_scholes.cpp
    src/models/monte_carlo.cpp
    src/models/greeks.cpp
    src/models/volatility_surface.cpp
)

set(GREEKS_HEADERS
    include/pricing/option.hpp
    include/models/black_scholes.hpp
    include/models/monte_carlo.hpp
    include/models/greeks.hpp
    include/models/volatility_surface.hpp
)

add_library(greeks_core STATIC ${GREEKS_SOURCES} ${GREEKS_HEADERS})
target_include_directories(greeks_core PUBLIC ${CMAKE_SOURCE_DIR}/include)

if(CUDAToolkit_FOUND AND ENABLE_CUDA)
    set(CUDA_SOURCES
        src/cuda/monte_carlo_gpu.cu
        src/cuda/monte_carlo_gpu.cpp
    )

    set(CUDA_SOURCES ${CUDA_SOURCES} PARENT_SCOPE)

    add_library(greeks_cuda STATIC
        src/cuda/monte_carlo_gpu.cu
        src/cuda/monte_carlo_gpu.cpp
        include/cuda/kernel.cuh
    )

    target_compile_options(greeks_cuda PRIVATE
        $<$<COMPILE_LANGUAGE:CUDA>:
            --expt-relaxed-constexpr
            -use_fast_math
        >
    )

    target_link_libraries(greeks_cuda PUBLIC
        greeks_core
        CUDA::curand
        CUDA::thrust
    )

    target_include_directories(greeks_cuda PUBLIC ${CMAKE_SOURCE_DIR}/include)

    add_executable(gpu_benchmark
        tests/test_gpu_benchmark.cpp
        ${CMAKE_SOURCE_DIR}/include/pricing/option.hpp
    )

    target_link_libraries(gpu_benchmark PRIVATE greeks_cuda greeks_core)
endif()

if(ENABLE_TESTS)
    add_executable(test_black_scholes
        tests/test_black_scholes.cpp
    )
    target_link_libraries(test_black_scholes PRIVATE greeks_core)

    add_executable(test_monte_carlo
        tests/test_monte_carlo.cpp
    )
    target_link_libraries(test_monte_carlo PRIVATE greeks_core)

    add_executable(test_greeks
        tests/test_greeks.cpp
    )
    target_link_libraries(test_greeks PRIVATE greeks_core)

    add_executable(test_all
        tests/test_all.cpp
    )
    target_link_libraries(test_all PRIVATE greeks_core)
endif()

enable_testing()

if(ENABLE_TESTS)
    add_test(NAME BlackScholesTests COMMAND test_black_scholes)
    add_test(NAME MonteCarloTests COMMAND test_monte_carlo)
    add_test(NAME GreeksTests COMMAND test_greeks)

    if(ENABLE_CUDA AND CUDAToolKIT_FOUND)
        add_test(NAME GPUTests COMMAND gpu_benchmark)
    endif()
endif()

configure_file(
    ${CMAKE_SOURCE_DIR}/include/config.h.in
    ${CMAKE_BINARY_DIR}/include/config.h
)

target_compile_definitions(greeks_core PRIVATE
    QUANTLIB_AVAILABLE=$<BOOL:${QUANTLIB_AVAILABLE}>
)