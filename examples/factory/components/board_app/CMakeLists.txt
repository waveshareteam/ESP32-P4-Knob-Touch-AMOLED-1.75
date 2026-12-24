idf_component_register(
    SRCS "board_app.c" "board_audio.c"
    INCLUDE_DIRS "include"
    REQUIRES esp_board_manager esp_codec_dev esp_lcd esp_lcd_touch esp_lvgl_adapter
             esp_driver_i2c esp_driver_i2s
    PRIV_REQUIRES gen_bmgr_codes spiffs)
