# the minimum version of CMake.
cmake_minimum_required(VERSION 3.5.0)
project(deskflow_ohospoc)

set(NATIVERENDER_ROOT_PATH ${CMAKE_CURRENT_SOURCE_DIR})

if(DEFINED PACKAGE_FIND_FILE)
    include(${PACKAGE_FIND_FILE})
endif()

include_directories(${NATIVERENDER_ROOT_PATH}
                    ${NATIVERENDER_ROOT_PATH}/include)

add_library(entry SHARED napi_init.cpp
            protocol/proto_util.cpp
            protocol/socket_stream.cpp
            protocol/deskflow_client.cpp)
target_link_libraries(entry PUBLIC libace_napi.z.so libohinput.so libhilog_ndk.z.so)
# C++17: structured bindings / std::map iteration used in the protocol layer.
target_compile_features(entry PRIVATE cxx_std_17)
# Suppress SDK toolchain noise: the HMS BiSheng --gcc-toolchain argument is
# injected by the SDK's ohos cmake toolchain file but unused by clang++,
# producing an -Wunused-command-line-argument warning on every build.
target_compile_options(entry PRIVATE -Wno-unused-command-line-argument)