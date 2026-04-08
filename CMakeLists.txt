cmake_minimum_required(VERSION 3.15)
project(steam_leaderboards LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Determine the Steam SDK paths relative to this CMakeLists.txt
set(STEAM_SDK_DIR "${CMAKE_CURRENT_SOURCE_DIR}/sdk")
set(STEAM_INCLUDE_DIR "${STEAM_SDK_DIR}/public")

# Platform-specific library paths
if(WIN32)
    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
        # 64-bit Windows
        set(STEAM_LIB_DIR "${STEAM_SDK_DIR}/redistributable_bin/win64")
        set(STEAM_LIB_NAME "steam_api64")
        set(STEAM_DLL "steam_api64.dll")
    else()
        # 32-bit Windows
        set(STEAM_LIB_DIR "${STEAM_SDK_DIR}/redistributable_bin")
        set(STEAM_LIB_NAME "steam_api")
        set(STEAM_DLL "steam_api.dll")
    endif()
elseif(APPLE)
    set(STEAM_LIB_DIR "${STEAM_SDK_DIR}/redistributable_bin/osx")
    set(STEAM_LIB_NAME "steam_api")
    set(STEAM_SO "libsteam_api.dylib")
elseif(UNIX)
    if(CMAKE_SIZEOF_VOID_P EQUAL 8)
        set(STEAM_LIB_DIR "${STEAM_SDK_DIR}/redistributable_bin/linux64")
    else()
        set(STEAM_LIB_DIR "${STEAM_SDK_DIR}/redistributable_bin/linux32")
    endif()
    set(STEAM_LIB_NAME "steam_api")
    set(STEAM_SO "libsteam_api.so")
endif()

# Build the executable
add_executable(steam_leaderboards main.cpp)

target_include_directories(steam_leaderboards PRIVATE "${STEAM_INCLUDE_DIR}")
target_link_directories(steam_leaderboards PRIVATE "${STEAM_LIB_DIR}")
target_link_libraries(steam_leaderboards PRIVATE ${STEAM_LIB_NAME})

# Platform-specific settings
if(WIN32)
    target_compile_definitions(steam_leaderboards PRIVATE _CRT_SECURE_NO_WARNINGS)
    
    # Copy DLL to output directory
    add_custom_command(TARGET steam_leaderboards POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${STEAM_LIB_DIR}/${STEAM_DLL}"
            "$<TARGET_FILE_DIR:steam_leaderboards>/${STEAM_DLL}"
        COMMENT "Copying ${STEAM_DLL} to output directory"
    )
elseif(UNIX AND NOT APPLE)
    # Set RPATH so the binary finds libsteam_api.so next to it
    set_target_properties(steam_leaderboards PROPERTIES
        BUILD_RPATH "$ORIGIN"
        INSTALL_RPATH "$ORIGIN"
    )

    # Copy .so to output directory
    add_custom_command(TARGET steam_leaderboards POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${STEAM_LIB_DIR}/${STEAM_SO}"
            "$<TARGET_FILE_DIR:steam_leaderboards>/${STEAM_SO}"
        COMMENT "Copying ${STEAM_SO} to output directory"
    )
elseif(APPLE)
    set_target_properties(steam_leaderboards PROPERTIES
        BUILD_RPATH "@executable_path"
        INSTALL_RPATH "@executable_path"
    )

    add_custom_command(TARGET steam_leaderboards POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${STEAM_LIB_DIR}/${STEAM_SO}"
            "$<TARGET_FILE_DIR:steam_leaderboards>/${STEAM_SO}"
        COMMENT "Copying ${STEAM_SO} to output directory"
    )
endif()
