option(SHAPES_VENDORED "Use vendored libraries" OFF)

if(SHAPES_VENDORED)
    add_subdirectory(vendored/SDL EXCLUDE_FROM_ALL)
else()
    find_package(SDL3 REQUIRED CONFIG COMPONENTS SDL3-shared)
endif()

add_executable(shapes main.cpp)

target_link_libraries(shapes PRIVATE SDL3::SDL3)
