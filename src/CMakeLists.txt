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
        "${PROJECT_SOURCE_DIR}/dependencies"
)

target_link_libraries(vhs-deshaker
    PRIVATE
        ${OpenCV_LIBS}
)

install(TARGETS vhs-deshaker RUNTIME DESTINATION bin)
