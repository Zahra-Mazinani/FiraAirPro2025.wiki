To communicate with the Tello drone, we use the [djitellopy](https://github.com/damiafuentes/DJITelloPy) library – a simple Python interface that allows control and video streaming from the drone.

Here are some of the key functions we’ve used:

## 1. connect Tello

Establishes a connection between your computer and the Tello drone via Wi-Fi.
```sh
tello.connect()
```
You should call this at the beginning of your program.

It also prints the battery level as confirmation.

## 2. 🎮 send_rc_control(left_right, forward_backward, up_down, yaw)
This function allows for manual-like control by sending velocity commands (range: -100 to 100) in four directions:
```sh
tello.send_rc_control(0, 30, 0, 0)
```
- left_right: move left/right
- forward_backward: move forward/backward
- up_down: move up/down
- yaw: rotate clockwise/counter-clockwise

## 3. ⬆️⬇️ move_up(distance_cm) , move_down(distance_cm)
Ideal for task-based movement (e.g., adjusting height before crossing a gate).
Range is limited by Tello’s max height (typically ~2.5 meters).
```sh
tello.move_up(50)
tello.move_down(30)
```
## 4.📷 get_frame_read()
Starts a video stream from the drone’s forward-facing camera.
```sh
frame_read = tello.get_frame_read()
frame = frame_read.frame
```
Returns a FrameRead object that updates continuously.
Use frame_read.frame to get the latest image frame for processing (e.g., with OpenCV).
- Resolution: 960 x 720 pixels
- Aspect Ratio: 4:3
- Frame Rate: ~30 FPS (can vary depending on connection quality)

## 5. 📏 get_height()
Returns the current height of the drone in centimeters, relative to the takeoff point.
```sh
height = tello.get_height()
print("Current Height:", height, "cm")
```
## 6. 🔋 get_battery()
Returns the battery level as a percentage.
```sh
battery = tello.get_battery()
print("Battery Level:", battery, "%")
```
It's recommended to check this before takeoff.
A value below 20% may trigger auto-landing or unstable behavior.

