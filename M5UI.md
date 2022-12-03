# M5UI

#### Colors

**Color** value are given as 24 bit integer numbers, 8-bit per color.

For example: **0xFF0000** represents the RED color. Only upper 6 bits of the color component value is used.

The following color constants are defined and can be used as color arguments: 

**BLACK, NAVY, DARKGREEN, DARKCYAN, MAROON, PURPLE, OLIVE, LIGHTGREY, DARKGREY, BLUE, GREEN, CYAN, RED, MAGENTA, YELLOW, WHITE, ORANGE, GREENYELLOW, PINK**

```python
from m5stack import *
from m5ui import *
# color example
color = lcd.RED
color = lcd.YELLOW
# color: 0x000000 ~ 0xffffff
# note: used in text, circle, rect, img bg color
setScreenColor(color)
```

## Title

#### Init 
```python
# text: string, len < 50
# color1: 0x000000 ~ 0xffffff
# color2: 0x000000 ~ 0xffffff
title = M5Title(title=text, fgcolor=color1, bgcolor=color2)
```
#### Method
```python
# hide and show title
title.hide()
title.show()
# Text is string, len < 50
title.setTitle(text)
# color: 0x000000 ~ 0xffffff
title.setFgColor(color)
# color: 0x000000 ~ 0xffffff
title.setBgColor(color)
```

## Circle

#### Init
```python
from m5ui import M5Circle
# if borderColor not give: borderColor = fillColor
circle = M5Circle(x, y, r, fillColor, [borderColor])
```
#### Method
```python
circle.setSize(r)
circle.setBgColor(color)
circle.setBorderColor(color)
# change circle x, y pos
circle.setPosition(x=0, y=0)
# change circle x pos, y unchanging
circle.setPosition(x=0)
# change circle y pos, x unchanging
circle.setPosition(y=0)
circle.hide()
circle.show()
```

## Img

#### Init
```python
# init, img support jpg and bmp
# path: string, like "res/default.jpg"
# visibility: True or False
img = M5Img(x, y, path, visibility)
```
#### Method
```python
img.hide()
img.show()
# change img x, y pos
img.setPosition(x=0, y=0)
# change img x pos, y unchanging
img.setPosition(y=0)
# change img y pos, x unchanging
img.setPosition(x=0)
# path: img path. like 'res/default.jpg'
img.changeImg(path)
```

## Rect
#### Init
```python
# init 
rect = M5Rect(x, y, width, height, fillColor, borderColor)
```
#### Method
```python
# change rect width and height
rect.setSize(width=10, height=10)
# only change rect height
rect.setSize(height=10)
# only change rect width
rect.setSize(width=10)
# change rect x pos and y pos
rect.setPosition(x=10, y=10)
# only change rect x pos
rect.setPosition(x=10)
# only change rect y pos
rect.setPosition(y=10)
rect.setBgColor()
rect.setBorderColor()
rect.hide()
rect.show()
```

## TextBox
#### Init
```python
# font: lcd.FONT_DejaVu18, lcd.FONT_DejaVu24, lcd.FONT_DejaVu40, lcd.FONT_DejaVu56
#       lcd.FONT_DejaVu72, lcd.FONT_Ubuntu,   lcd.FONT_Comic     lcd.FONT_Minya
#       lcd.FONT_Tooney
# rotate: 0 ~ 360
label = M5TextBox(x, y, text, font, color, [rotate=0])
```

#### Method
```python
label.setColor(color)
# change rect x pos and y pos
label.setPosition(x=10, y=10)
# only change rect x pos
label.setPosition(x=10)
# only change rect y pos
label.setPosition(y=10)
label.setFont(font)
label.setRotate(rotate)
label.setText(text)
label.hide()
label.show()
```
