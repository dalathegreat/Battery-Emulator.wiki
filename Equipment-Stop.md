### What is Equipment Stop?

### How (hardware)
Equipment stop can be added via a Normally Closed (NC) latching switch. This is how most equipment/emergency stop buttons work.

#### LilyGo board
Connect the Equipment stop button to the GPIO pins on the LilyGo

- GPIO Pin35 - Switch NC
- Any VDD pin - Switch NC

> [!NOTE]  
> There are not many free GPIO pins on the LilyGo board. The Pin35 might already be in use if you use some other optional functionality. If a collision happens, you can check the `Battery-Emulator/Software/src/devboard/hal/hw_lilygo.h` for free pins and remap

### How (software)

### Why