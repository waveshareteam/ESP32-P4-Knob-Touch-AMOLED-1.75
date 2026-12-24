idf_component_register()

# Validate the tables selected by bmgr without overriding application defaults
# (the factory uses different PSRAM and UART settings).
if(NOT CMAKE_BUILD_EARLY_EXPANSION)
    if(NOT CONFIG_ESP_BOARD_ESP32_P4_KNOB_TOUCH_AMOLED_1_75)
        message(FATAL_ERROR "Run idf.py bmgr -b esp32_p4_knob_touch_amoled_1_75 in the project directory")
    endif()

    set(board_defaults "${CMAKE_SOURCE_DIR}/components/gen_bmgr_codes/board_manager.defaults")
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${board_defaults}")
    file(STRINGS "${board_defaults}" board_support REGEX "^CONFIG_ESP_BOARD_(PERIPH|DEV)_[A-Z0-9_]+_SUPPORT=y$")
    foreach(setting IN LISTS board_support)
        string(REPLACE "=y" "" symbol "${setting}")
        if(NOT ${symbol})
            message(FATAL_ERROR "Selected board requires ${setting} in sdkconfig.defaults")
        endif()
    endforeach()
endif()
