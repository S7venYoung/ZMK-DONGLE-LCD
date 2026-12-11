# Portrait WALL-E

240x280 portrait theme, with the wide physical bezel facing down. The black
background, yellow robot eyes, layer name, WPM and stacked peripheral battery
cards replace the adapter status screen through the linker wrapper. Hardware
GPIOs, inverted backlight, disabled I2C and the eyelash_nano board remain the
upstream module configuration.

The adapter initializes landscape orientation at APPLICATION priority 60.
This theme selects normal portrait orientation at priority 61, before the
status screen is created. Board RAM geometry and offsets remain unchanged.

All layout rectangles fit inside a conservative 45-pixel rounded-corner mask.
Header: (24,12), 192x44. Battery cards: (32,164) and (32,218), 176x48.
Physical orientation and panel corner clearance still need hardware checking.

Enable `CONFIG_ZMK_DONGLE_LCD_WALLE_PORTRAIT=y` (the dongle shield default).
Disable it to restore the adapter's original operator screen. The included
build matrix uses Sofle test keymaps; it does not produce a Velvet keymap.

Theme helpers and Impact font sources are ported from S7venYoung/zmk-prospector,
commit f3932124e8c963bf8ede39e5630cd640ee4f008f, themes/walle/src.
The portrait layout originates from zmk-elashvelvet commit 699069e.
