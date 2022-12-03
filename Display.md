# **display** Module
> NOTE: base https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/display

## Class **TFT**

Some [TFT examples](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/components/micropython/esp32/modules_examples/tft) are available.


## Create the TFT class instance

Before using the display, the **display** module must be imported and the instance of the TFT class has to be created:

```python
from m5stack import lcd
tft = lcd
```

## Colors

**Color** values are given as 24 bit integer numbers, 8-bit per color.

For example: **0xFF0000** represents the RED color. Only upper 6 bits of the color component value is used.

The following color constants are defined and can be used as color arguments: 

`BLACK`, `NAVY`, `DARKGREEN`, `DARKCYAN`, `MAROON`, `PURPLE`<br>
`OLIVE`, `LIGHTGREY`, `DARKGREY`, `BLUE`, `GREEN`, `CYAN`, `RED`<br>
`MAGENTA`, `YELLOW`, `WHITE`, `ORANGE`, `GREENYELLOW`, `PINK`

## Drawing

All **drawings** coordinates are **relative** to the **display window**.

Initialy, the display window is set to full screen, and there are methods to set the window to the part of the full screen.

## Fonts

9 bit-mapped fornts and one vector 7-segment font are included.
Unlimited number of fonts from file can also be used.

The following font constants are defined and can be used as font arguments: 

`FONT_Default`, `FONT_DefaultSmall`, `FONT_DejaVu18`, `FONT_Dejavu24`<br>
`FONT_Ubuntu`, `FONT_Comic`, `FONT_Minya`, `FONT_Tooney`, `FONT_Small`<br>
`FONT_7seg`

## Touch panel

Touch panels based on **XPT2066** and **STMPE610** controllers are supported at the moment.

---

## Methods

### `tft.init( type, mosi=pinnum, miso=pinnum, clk=pinnum, cs=pinnum [, opt_args] )`

Initialize the SPI interface and set the warious operational modes.

All arguments, except for **type** are **KW** arguments and must be entered as `arg=value`.<br>
_**Pins** have to be given as_ **pin numbers**, _**not** the machine.Pin objects_<br>
`opt_args` are optional, see the table bellow.

| Argument | Description |
| - | - |
| type | _**required**_, sets the display controler type, use one of the constants: `ST7789`, `ILI9341`, `ILI9488`, `ST7735`, `ST7735B`, `ST7735R`, `M5STACK`, `GENERIC`<br>If `GENERIC` type is set, the display will not be initialized<br>Python initialization function must be provided and used to initialize the display. |
| mosi | _**required**_, SPI MOSI pin number |
| miso | _**required**_, SPI MISO pin number |
| clk | _**required**_, SPI CLK pin number |
| cs | _**required**_, SPI CS pin number |
| spihost | _optional_, default=`HSPI_HOST`, select ESP32 spi host, use constants: `HSPI_HOST` or `VSPI_HOST` |
| width | _optional_, default=240, display phisical width in pixels (display's **smaller** dimension). |
| height | _optional_, default=320, display phisical height in pixels (display's **larger** dimension). |
| speed | _optional_, default=10000000, SPI speed for display comunication in Hz. Maximal usable speed depends on display type and the wiring length |
| tcs | optional, Touch panel CS pin number if used |
| rst_pin | _optional_, default=not used, pin to drive the RESET input on Display module, if not set the **software** reset will be used |
| backl_pin | _optional_, default=not used, pin to drive the backlight input on Display module, **do not use if the display module does not have some kind of backlight driver**, the display's backlight usualy needs more current than gpio can provide. |
| backl_on | _optional_, default=0, polarity of *backl_pin* for backlight ON, 0 or 1 |
| hastouch | _optional_, default=`TOUCH_NONE`, set to `TOUCH_XPT` or `TOUCH_STMPE` if touch panel is used |
| invrot | _optional_, default=auto, configure special display rotation options<br>If not set default value for display type is used.<br>If you get some kind of mirrored display or you can's set correct orientation mode, try to use different values for `invrot`: 0, 1, 2 or 3 |
| bgr | _optional_, default=False, set to True if the display panel has BGR matrix.<br>If you get inverted *RED* and *BLUE* colors, try to change this argument |
| color_bits | _optional_, default=`COLOR_BITS24`; Set color mode to 24 or 16 bits.<br>Use constants `COLOR_BITS16` or `COLOR_BITS24`<br>Some display controllers, like ILI9488, does not support 16-bit colors. |
| rot | optional, default=`PORTRAIT`; Set the initial display orientation |
| splash | _optional_, default=True; If set to False do not display "MicroPython" string in RGB colors atfter initialization |

### `tft.deinit()`

De initialize the used spi device(s), free all used resources.


### `tft.pixel(x, y [,color])`

Draw the pixel at position (x,y).<br>
If *color* is not given, current foreground color is used.


### `tft.readPixel(x, y)`

Get the pixel color value at position (x,y).


### `tft.readScreen(x, y, width, height [, buff])`

Read the content of the rectangular screen area into buffer.<br>
If the buffer object `buff` is not given, the new string object with the screen data wil be returned.<br>
3 bytes per pixel are returned (R, G, B).


### `tft.line(x, y, x1, y1 [,color])`

Draw the line from point (x,y) to point (x1,y1)<br>
If *color* is not given, current foreground color is used.


### `tft.lineByAngle(x, y, start, length, angle [,color])`

Draw the line from point (x,y) with length *lenght* starting st distance *start* from center.<br>
If *color* is not given, current foreground color is used.<br>
The angle is given in degrees (0~359).


### `tft.triangle(x, y, x1, y1, x2, y2 [,color, fillcolor])`

Draw the triangel between points (x,y), (x1,y1) and (x2,y2).<br>
If *color* is not given, current foreground color is used.<br>
If *fillcolor* is given, filled triangle will be drawn.


### `tft.circle(x, y, r [,color, fillcolor])`

Draw the circle with center at (x,y) and radius r.<br>
If *color* is not given, current foreground color is used.<br>
If *fillcolor* is given, filled circle will be drawn.


### `tft.ellipse(x, y, rx, ry [opt, color, fillcolor])`

Draw the circle with center at (x,y) and radius r.<br>
If *color* is not given, current foreground color is used.<br>
**opt* argument defines the ellipse segment to be drawn, default id 15, all ellipse segments.

Multiple segments can drawn, combine (logical or) the values.
* 1 - upper left segment
* 2 - upper right segment
* 4 - lower left segment
* 8 - lower right segment

If *fillcolor* is given, filled elipse will be drawn.


### `tft.arc(x, y, r, thick, start, end [color, fillcolor])`

Draw the arc with center at (x,y) and radius *r*, starting at angle *start* and ending at angle *end*<br>
The thicknes of the arc outline is set by the *thick* argument<br>
If *fillcolor* is given, filled arc will be drawn.


### `tft.poly(x, y, r, sides, thick, [color, fillcolor, rotate])`

Draw the polygon with center at (x,y) and radius *r*, with number of sides *sides*<br>
The thicknes of the polygon outline is set by the *thick* argument<br>
If *fillcolor* is given, filled polygon will be drawn.<br>
If *rotate* is given, the polygon is rotated by the given angle (0~359)


### `tft.rect(x, y, width, height, [color, fillcolor])`

Draw the rectangle from the upper left point at (x,y) and width *width* and height *height*<br>
If *fillcolor* is given, filled rectangle will be drawn.


### `tft.roundrect(x, y, width, height, r [color, fillcolor])`

Draw the rectangle with rounded corners from the upper left point at **(x,y)** and width **width** and height **height**<br>
Corner radius is given by **r** argument.<br>
If **fillcolor** is given, filled rectangle will be drawn.


### `tft.clear([color])`

Clear the screen with default background color or specific color if given.


### `tft.clearWin([color])`

Clear the current display window with default background color or specific color if given.


### `tft.orient(orient)`

Set the display orientation.<br>
Use one of predifined constants:<br>**tft.PORTRAIT**, **tft.LANDSCAPE**, **tft.PORTRAIT_FLIP**, **tft.LANDSCAPE_FLIP**


### `tft.font(font [,rotate, transparent, fixedwidth, dist, width, outline, color])`

Set the active font and its characteristics.

| Argument | Description |
| - | - |
| font | required, use font name constant or font file name |
| rotate | optional, set font rotation angle (0~360) |
| transparent | only draw font's foreground pixels |
| fixedwidth | draw proportional font with fixed character width, max character width from the font is used |
| dist | only for 7-seg font, the distance between bars |
| width | only for 7-seg font, the width of the bar |
| outline | only for 7-seg font, draw the outline |
| color | font color, if not given the current foreground color is used |


### `tft.attrib7seg(dist, width, outline, color)`

Set characteristics of the 7-segment font

| Argument | Description |
| - | - |
| dist | the distance between bars |
| width | the width of the bar |
| outline | outline color |
| color | fill color |


### `tft.fontSize()`

Return width and height of the active font


### `tft.text(x, y, text [, color])`

Display the string `text` at possition (`x`,`y`).<br>
If `color` is not given, current foreground color is used.

* **`x`**: horizontal position of the upper left point in pixels, special values can be given:
  * `CENTER`, centers the text
  * `RIGHT`, right justifies the text
  * `LASTX`, continues from last X position; offset can be used: `LASTX+n`
* **`y`**: vertical position of the upper left point in pixels, special values can be given:
  * `CENTER`, centers the text
  * `BOTTOM`, bottom justifies the text
  * `LASTY`, continues from last Y position; offset can be used: `LASTY+n`
* **`text`**: string to be displayed. Two special characters are allowed in strings:
  * `\r` CR (0x0D), clears the display to EOL
  * `\n` LF (ox0A), continues to the new line, x=0

 
### `tft.textWidth(text)`

Return the width of the string *text* using the active font fontSize


### `tft.textClear(x, y, text [, color])`

Clear the the screen area used by string *text* at possition (x,y) using the bacckground color *color*.<br>
If *color* is not given, current background color is used.


### `tft.image(x, y, file [,scale, type])`

Display the image from the file *file* on position (x,y)
* **JPG** images are supported.<br>
_Baseline only. Progressive and Lossless JPEG format are not supported.<br>_
_Image size: Up to 65520 x 65520 pixels<br>_
_Color space: YCbCr three components only. Gray scale image is not supported.<br>_
_Sampling factor: 4:4:4, 4:2:2 or 4:2:0._
* **BMP** images are supported.<br>
_Only uncompressed RGB 24-bit with no color space information BMP images can be displayed._
* Constants **tft.CENTER**, **tft.BOTTOM**, **tft.RIGHT** can be used for x&y
* **x** and **y** values can be negative

**scale** (jpg): image scale factor: 0 to 3; if scale>0, image is scaled by factor 1/(2^scale) (1/2, 1/4 or 1/8)<br>
**scale** (bmp): image scale factor: 0 to 7; if scale>0, image is scaled by factor 1/(scale+1)<br>
**type**: optional, set the image type, constants *tft.JPG* or *tft.BMP* can be used. If not set, file extension and/or file content will be used to determine the image type.

> _WARNING_: Displaying images from SDCard connected in **SPI mode** will be very slow. In such a case, it is recommended to copy the image files to the internal file system.

### `tft.setwin(x, y, x1, y1)`

Set active display window to screen rectangle (x,y) - (x1,y1)


### `tft.resetwin()`

Reset active display window to full screen size.


### `tft.savewin()`

Save active display window dimensions.


### `tft.restorewin()`

Restore active display window dimensions previously saved wint savewin().


### `tft.screensize()`

Return the display size, (width, height)


### `tft.winsize()`

Return the active display window size, (width, height)


### `tft.hsb2rgb(hue, saturation, brightness)`

Converts the components of a color, as specified by the HSB model, to an equivalent set of values for the default RGB model.<br>
Returns 24-bit integer value suitable to be used as color argiment

Arguments
* **hue**: float: any number, the floor of this number is subtracted from it to create a fraction between 0 and 1. This fractional number is then multiplied by 360 to produce the hue angle in the HSB color model.
* **saturation**: float; 0 ~ 1.0
* **brightness**: float; 0 ~ 1.0


### `tft.get_bg()`

Get the default background color<br>

### `tft.get_fg()`

Get the default foreground color<br>

### `tft.set_bg(color)`

Set the default background color<br>

### `tft.set_fg(color)`

Set the default foreground color<br>

## Low level display functions

### `tft.tft_setspeed(speed)`

Set display SPI speed<br>
Returns tuple with the actual SPI speed set for writting and reading `(write_speed, read_speed)`

### `tft.tft_select()`

Activate display CS

### `tft.tft_deselect()`

Deactivate display CS

### `tft.tft_writecmd(cmd)`

Write `cmd` byte to the display controller

### `tft.tft_writecmddata(cmd, data)`

Write `cmd` byte followed by `data` (bytearray) to the display controller

### `tft.tft_readcmd(cmd, len)`

Write `cmd` byte to the display controller and read `len` bytes of the command response
_bytearray_ of read bytes is returned
