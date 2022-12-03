# Micropython API - faces

## Calculator

I2C Device ( *[detail](https://docs.m5stack.com/#/en/core/face_kit)* )

Chip: **ATmega328P**

Addr: ***0x08***

```python
import face
calc = face.get(face.CALC)
```

```python
# press key will be save to str, return str
calc.readStr()
# return press key ascii int value
calc.readKey()
# clear read str to ''
calc.clearStr()
# delete str last byte
calc.deleteStrLast()
# if key press turn True
calc.isNewKeyPress()
```

## Encode

I2C Device ( *[detail](https://docs.m5stack.com/#/en/core/face_kit)* )

Chip: **ATmega328P**

Addr: ***0x5e***

```python
import face
encode = face.get(face.ENCODE)
```

```python
# pos: 0 ~ 11
# color: 0x000000 ~ 0xffffff (rgb888)
encode.setLed(pos, color)
# return encode value
encode.getValue()
# set encode value to zero
encode.clearValue()
# get encoder dir
# return: 0->Clockwise, 1->Counterclockwise
encode.getDir()
# get encode press status
# return: 1->not press. 0->press
encode.getPress()
```

## Finger

Uart Device  ( *[detail](https://docs.m5stack.com/#/en/unit/finger)* )

Chip: **FPC1020A**

```python
finger = face.get(face.FINGER)
# Method
# will change if finger state change
finger.state

# user_id: 0 ~ 255
# access: 1, 2, 3
# note: if call this fun, finger.state -> 'Wait add finger'
# finish: finger.state -> 'Wait add finger'
# fail: finger.state -> 'Add user fail'
finger.addUser(user_id, access)

# if read know finger, will callback fingerCb with 2 formal parameter 
def fingerCb(user_id, access):
    if user_id == 1 and access == 2:
        pass
finger.readFingerCb(callback=fingerCb)

# if get unknown finger, callback
def fingerCb1():
    pass
finger.getUnknownCb(callback=fingerCb1)

# user_id: 0~255
# finish: finger.state -> 'Delete user finish'
# fail: finger.state -> 'Delete user fail'
finger.removeUser(user_id)

# remove all user data
finger.removeAllUser()
```

## Gameboy

I2C Device ( *[detail](https://docs.m5stack.com/#/en/core/face_kit)* )

Chip: **ATmega328P**

Addr: ***0x08***

```python
import face
boy = face.get(face.GAMEBOY)
```

```python
# note: ↑->0, ↓->1, ←->2,  →->3, A->4, B->5, START->6, SELECT->7
# num: 0~7
# if press return False else return True
boy.getStatus(num)
# if pressed return True else return False
boy.getPressed(num)
# if Released return True else return False
boy.getReleased(num)
```

## Joystick

I2C Device ( *[detail](https://docs.m5stack.com/#/en/unit/joystick)* )

Chip: **ATmega328P**

Addr: ***0x5e***

```python
import face
joystick = face.get(face.JOYSTICK)
```

```python
# X direction value, 0 ~ 1024
x = joystick.X
#  X invert direction value, 0 ~ 1024
x = joystick.InvertX
# Y direction value, 0 ~ 1024
y = joystick.Y
# Y invert direction value, 0 ~ 1024
y = joystick.InvertY
# if press, return 1, else 0
press = joystick.Press
# num: 0 ~ 3, color: 0x000000 ~ 0xffffff(rgb888)
joystick.setLed(num, color)
```

## Keyboard

I2C Device ( *[detail](https://docs.m5stack.com/#/en/core/face_kit)* )

Chip: **ATmega328P**

Addr: ***0x08***

```python
import face
keyboard = face.get(face.KEYBOARD)
```

```python
# press key will be save to str, return str
keyboard.readStr()
# return press key ascii int value
keyboard.readKey()
# clear read str to ''
keyboard.clearStr()
# delete str last byte
keyboard.deleteStrLast()
# if key press turn True
keyboard.isNewKeyPress()
```

## RFID

I2C Device ( *[detail](https://docs.m5stack.com/#/en/unit/rfid)* )

Chip: **MFRC522**

Addr: ***0x28***

```python
rfid = unit.get(face.RFID)
# if card near return True, else return False
state = rfid.isCardOn()
# return card Uid (string), like '73f66c1bf2'
# if read fail, return ''
uid = rfid.readUid()
# block: must (block + 1) % 4 != 0
# data: string, int, float, will convert to string
rfid.writeBlock(block, data)
# return block data (string)
dataStr = rfid.readBlockStr(block)
```
