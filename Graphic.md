## LCD

```python
from m5stack import * 
# Clear the screen with default background color or specific color if given
lcd.clear([color])

# Same as clear screen 
lcd.fill([color])

# Print text on screen, x and y is beginning cursor , use  current foreground  color is not given
lcd.print(text, x, y, [,color])

# Load font file
# 9 bit-mapped fornts and one vector 7-segment font are included. Unlimited number of fonts from file can also
# be used.
# The following font constants are defined and can be used as font arguments:
FONT_Default, FONT_DefaultSmall, FONT_DejaVu18, FONT_Dejavu24
FONT_Ubuntu, FONT_Comic, FONT_Minya, FONT_Tooney, FONT_Small
FONT_7seg

# font : required, use font name constant or font file name 
# rotate : optional, set font rotation angle (0~360) 
# transparent : only draw font's foreground pixels 
# fixedwidth : draw proportional font with fixed character width, max character width from the font is used 
# dist : only for 7-seg font, the distance between bars 
# width : only for 7-seg font, the width of the bar 
# outline : only for 7-seg font, draw the outline 
# color : font color, if not given the current foreground color is used 
lcd.font(font [,rotate, transparent, fixedwidth, dist, width, outline, color])


# Draw a pixel on Specified location，if color is not given, current foreground color is used.
lcd.pixel(x, y, [,color])

# Draw a line on (x1, y1) and end on(x2, y2),if color is not given ,use current foreground color.
lcd.line(x1, y1, x2, y2, [,color])

# Draw a rectangle rom the upper left point at (x,y) and width width and height height, color or fillcolor is # # option, if it is not given ,use current setting 
lcd.rect(x, y, width, height [,color, fillcolor])

# Draw a triangle with three point at(x1, y1), (x2, y2), (x3, y3), if color is not given ,it use current setting
lcd.triangle(x1, y1, x2, y2, x3, y3, [,color, fillcolor])

# Draw the circle with center at (x,y) and radius r.
lcd.circle(x, y, r, [,color, fillcolor])

# Draw the circle with center at (x,y)，the Center of mind is (rx, ry). If color is not given, current 
# foreground color is used.
# *opt argument defines the ellipse segment to be drawn, default id 15, all ellipse segments
# Multiple segments can drawn, combine (logical or) the values.

# * 1 - upper left segment
# * 2 - upper right segment
# * 4 - lower left segment
# * 8 - lower right segment

lcd.ellipse(x, y, rx, ry [opt,color, fillcolor])

# Draw the arc with center at (x,y) and radius r, starting at angle start and ending at angle end
# The thicknes of the arc outline is set by the thick argument
# If fillcolor is given, filled arc will be drawn.
lcd.arc(x, y, r, thick, strat, end [,color, fillcolor])

# Draw the polygon with center at (x,y) and radius r, with number of sides .The thicknes of the polygon outline # is set by the thick argument.
# If fillcolor is given, filled polygon will be drawn.
# If rotate is given, the polygon is rotated by the given angle (0~359)
lcd.polygon(x, y, r, sides, thick [,color, fillcolor, rotate])

# Return font size with width and height
lcd.fontSize()

# Distance the line from point (x,y) start pixels with offset angle to draw then move length distance pixel.
# If color is not given, current foreground color is used.
# The angle is given in degrees (0~359).
lcd.lineByAngle(x, y, start, length, angle [,color])

# Draw the rectangle with rounded corners from the upper left point at (x,y) and width width and height height
# Corner radius is given by r argument.
# If fillcolor is given, filled rectangle will be drawn.
lcd.roundrect(x, y, width, height, r [color, fillcolor])

# Return the width of the string text using the active font fontSize
lcd.textWidth(text)

# Clear the the screen area used by string width of text at possition (x,y) using the bacckground color color.
# If color is not given, current background color is used.
lcd.textClear(x, y, text [, color])

# Display the image from the file file on position (x,y)
lcd.image(x, y, file [,scale, type])
# JPG images are supported.
# Baseline only. Progressive and Lossless JPEG format are not supported.
# Image size: Up to 65520 x 65520 pixels
# Color space: YCbCr three components only. Gray scale image is not supported.
# Sampling factor: 4:4:4, 4:2:2 or 4:2:0.
# BMP images are supported.
# Only uncompressed RGB 24-bit with no color space information BMP images can be displayed.
# Constants tft.CENTER, tft.BOTTOM, tft.RIGHT can be used for x&y
# x and y values can be negative
# scale (jpg): image scale factor: 0 to 3; if scale>0, image is scaled by factor 1/(2^scale) (1/2, 1/4 or 1/8)
# scale (bmp): image scale factor: 0 to 7; if scale>0, image is scaled by factor 1/(scale+1)
# type: optional, set the image type, constants tft.JPG or tft.BMP can be used. If not set, file extension 
# and/or #file content will be used to determine the image type.image(0, 0, "res/default.jpg" )

# Set active display window to screen rectangle (x,y) - (x1,y1)
lcd.setwin(x, y, x1, y1)

# Clear the current display window with default background color or specific color if given
lcd.clearWin([color])

# Set the display rotation by angle.
lcd.setRotation(angle)

# Set screen brightness (0 - 100)
lcd.setBrightness(brightness)

# Return screensize of width and height
lcd.screensize()

# Save active display window dimensions.
lcd.savewin()

# Restore active display window dimensions previously saved wint savewin()
lcd.restorewin()

# Set the default background color
lcd.set_bg(color)

# Get the default background color
lcd.get_bg()

# Set the default foreground color
lcd.set_fg(color)

# Get the default foreground color
lcd.get_fg()

```