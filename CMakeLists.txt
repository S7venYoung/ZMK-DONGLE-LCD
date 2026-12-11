# ZMK-DONGLE-LCD
#
# The dongle's battery/connection RGB indicator is built into this module
# (src/battery_rgb.c). Do not add tokyo2006/zmk-battery-rgb as well: both
# would define CONFIG_ZMK_BATTERY_RGB.

if(CONFIG_ZMK_DONGLE_LCD_WALLE_PORTRAIT)
  target_include_directories(app PRIVATE
    ${ZEPHYR_PROSPECTOR_ZMK_MODULE_MODULE_DIR}/include)
  target_sources(app PRIVATE
    themes/walle-portrait/theme.c
    themes/walle-portrait/orientation.c
    themes/walle-portrait/impact_16.c
    themes/walle-portrait/impact_20.c
    themes/walle-portrait/impact_56.c)
  zephyr_link_libraries(-Wl,--wrap=zmk_display_status_screen)
endif()

if(CONFIG_ZMK_BATTERY_RGB)
  zephyr_library()
  zephyr_library_sources(src/battery_rgb.c)
endif()
