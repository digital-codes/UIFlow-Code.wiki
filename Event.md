## Button

```python
from m5stack import * 
# Determine if the  button is pressed,buttonA_wasPressed is callback function.
btnA.wasPressed(buttonA_wasPressed)
# Define button callback function
def buttonA_wasPressed():
  # global params
  pass

# Determine if the  button is released，buttonA_wasReleased is callback function.
btnA.wasReleased(buttonA_wasReleased)
# Define button callback function
def buttonA_wasReleased():
  # global params
  pass

# Decide button long press，time is pressed interval，buttonA_pressFor is callback function.
btnA.pressFor(time, buttonA_pressFor)
# Define button callback function
def buttonA_pressFor():
  # global params
  pass

# Determine if the button is double clicked,buttonA_wasDoublePress is callback function.
btnA.wasDoublePress(buttonA_wasDoublePress)
# Define button callback function
def buttonA_wasDoublePress():
  # global params
  pass

# Obtain the button was pressed, it's happend at once
btnA.wasPressed()

# Obtain the button was released, it's happend at once
btnA.wasReleased()

# Obtain the button was longpressed, it's happend at once, interval default value is 0.8
btnA.pressFor(interval = 0.8)

# Decide both buttons are pressed at the same time，btnA and btnB are button name, callback multiBtnCb_AB.
btn.multiBtnCb(btnA, btnB, multiBtnCb_AB)
# Define button callback function
def multiBtnCb_AB():
  # global params
  pass

# Decide the button is pressed，Continuous capture of state
btnA.isPressed()

# Decide the button is relsased，Continuous capture of state
btnA.isReleased()

```

## Time

```python
from m5stack import *
# Define a timer as name "timer1"
@timerSch.event(timer)
# Callback function which you want timer1 to run 
def ttimer1():
  # global params
  pass

# Start the timer  
Timer is timer name, interval is Running time interval, There are two mode "0X00" as Loop execution,or "0x01" as One time.
timerSch.run(timer, interval, mode)

# If you want to change your timer setting in your programming, you can use this.
timerSch.setTimer(timer, interval, mode)

# Stop timer
timerSch.stop(timer)

```