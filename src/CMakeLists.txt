add_executable(vhs-deshaker
               main.cpp
               correct_frame.cpp
               process_single_threaded.cpp
               ConditionalOStream.cpp
               StdoutVideoWriter.cpp
)

target_include_directories(vhs-deshaker
    PRIVATE
        "${PROJECT_SOURCE_DIR}/include"
)

target_link_libraries(vhs-deshaker
    PRIVATE
        opencv_core
        opencv_imgproc
        opencv_videoio
        cxxopts::cxxopts
)

install(TARGETS vhs-deshaker RUNTIME DESTINATION bin)

if(WIN32)
    install(CODE [[
        if(POLICY CMP0207)
            cmake_policy(SET CMP0207 NEW)
        endif()

        file(TO_CMAKE_PATH "$ENV{CONDA_PREFIX}" CONDA_ROOT_DIR)

        file(GLOB EXTRA_RUNTIME_DLLS
            "${CONDA_ROOT_DIR}/Library/bin/*openblas*.dll"
            "${CONDA_ROOT_DIR}/Library/bin/opencv_videoio_ffmpeg*.dll"
        )
        if(EXTRA_RUNTIME_DLLS)
            file(INSTALL
                DESTINATION "${CMAKE_INSTALL_PREFIX}/bin"
                TYPE SHARED_LIBRARY
                FOLLOW_SYMLINK_CHAIN
                FILES ${EXTRA_RUNTIME_DLLS}
            )
        endif()

        file(GLOB INSTALLED_PLUGINS "${CMAKE_INSTALL_PREFIX}/bin/*.dll")

        file(GET_RUNTIME_DEPENDENCIES
            EXECUTABLES "${CMAKE_INSTALL_PREFIX}/bin/vhs-deshaker.exe"
            LIBRARIES ${INSTALLED_PLUGINS}
            RESOLVED_DEPENDENCIES_VAR RESOLVED_DEPS
            UNRESOLVED_DEPENDENCIES_VAR UNRESOLVED_DEPS
            DIRECTORIES
                "${CONDA_ROOT_DIR}/Library/bin"
                "${CONDA_ROOT_DIR}/Library/mingw-w64/bin"
                "${CONDA_ROOT_DIR}/bin"
                "${CONDA_ROOT_DIR}"
            PRE_EXCLUDE_REGEXES
                "api-ms-.*"
                "ext-ms-.*"
                "vcruntime.*"
                "msvcp.*"
                "ucrtbase.*"
            POST_EXCLUDE_REGEXES
                ".*[Ww][Ii][Nn][Dd][Oo][Ww][Ss]/[Ss][Yy][Ss][Tt][Ee][Mm]32/.*"
        )

        foreach(DEP ${RESOLVED_DEPS})
            file(INSTALL
                DESTINATION "${CMAKE_INSTALL_PREFIX}/bin"
                TYPE SHARED_LIBRARY
                FOLLOW_SYMLINK_CHAIN
                FILES "${DEP}"
            )
        endforeach()
    ]])
endif()
