# This module is included by the Bok root build.
set(sources
    phy/Layout.cpp
    phy/Script.cpp
    phy/Tech.cpp
)
add_library(bok_phy STATIC ${sources})
target_include_directories(bok_phy PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_phy PUBLIC bok_common)
target_include_directories(bok_phy PRIVATE ${Python3_INCLUDE_DIRS})
target_link_libraries(bok_phy PUBLIC gdstk::gdstk PRIVATE ${CMAKE_DL_LIBS})

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_phy_test ${test_sources})
        target_include_directories(bok_phy_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_phy_test PRIVATE bok_phy bok_common GTest::gtest_main)
        add_test(NAME phy COMMAND bok_phy_test)
    endif()
endif()
