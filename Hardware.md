## MPU6050

```python
import mpu6050

# default: accel_fs = 2G, gyro_fs = 500DPS
imu = mpu6050.MPU6050()

# 3-tuple of X, Y, Z axis acceleration values in m/s^2 as floats
acc = imu.acceleration

# 3-tuple of X, Y, Z radians per second as floats.
gyro = imu.gyro

# 3-tuple of yaw, pitch, roll as floats.
ypr = imu.ypr
```

## SD

```python
import uos

uos.sdconfig(uos.SDMODE_SPI,clk=18,mosi=23,miso=19,cs =4)
uos.mountsd()
```

## Speak

```python
from m5stack import speak

# freq: 20 ~ 20000(hz)
# duration: 0 ~ 2000(ms)
# volume: 0 ~ 100
speak.tone(freq,duration,volume)

# freq: 20 ~ 20000(hz)
# beat: number of beat, 1 beat is 500ms
speak.sing(freq, beat)

# volume: 0 ~ 100
speak.setVolume(volume)
```

## RGB Bar

```python
from m5stack import rgb

# pos: 1 ~ 10
# color: 0x000000 ~ 0xffffff rgb888
rgb.setColor(pos, color)

# 0 < posBegin < posEnd < 10
# color: 0x000000 ~ 0xffffff rgb888
rgb.setColor(posBegin, posEnd, color)

# color: 0x000000 ~ 0xffffff rgb888
rgb.setColorAll(color)

# brightness: 0~255
rgb.setBrightness(brightness)
```
## Power

```python
from m5stack import *
# Return true if is battery charge full
power.isChargeFull()

# Return true if is charging
power.isCharging()

# Return battery level
power.getBatteryLevel()

```