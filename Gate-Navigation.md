# 🚀 Gate Navigation Module
This module is responsible for navigating the Tello drone through rectangular gates using vision-based control. It leverages multithreading to independently handle camera processing and movement control.

## 1. 🧠 Structure Overview
The navigation system consists of two main threads:

1. Camera Thread (`stream_camera`):
Captures and processes frames to detect the center of the gate, and calculates the offset (error) from the frame center.

2. Control Thread (`control_loop`):
Reads the latest error value and sends velocity commands to the drone for correction.

A shared variable ```latest_error``` is used for communication between the threads, protected by a thread lock (`error_lock`).

## 2. 📷 Gate Detection (Camera Thread)
```sh
def stream_camera():
    drone.streamon()
    ...
    frame = drone.get_frame_read().frame
    frame = preprocess(frame)
    error, mask, frame = gate_center(frame)
    with error_lock:
        latest_error = error
```
* Activates the video stream.

* Preprocesses the frame (resizing, smoothing).

* Detects the gate's center and computes the error (difference from frame center).

* Stores the error in `latest_error`.

Frames and masks are also visualized using OpenCV (`cv2.imshow`), and the drone will land if the `ESC` key is pressed.

## 3. 🎮 Navigation Control (Control Thread)
```sh
def control(error):
    error_x = error[0] * kp_resize
    error_y = error[1] * -kp_resize
    ...
    drone.send_rc_control(error_x, 10, error_y, 0)
```

* Computes horizontal (error_x) and vertical (error_y) offsets.

* Sends proportional velocity commands to align the drone with the gate.

* If the drone is well-aligned (error_x and error_y below a threshold), it flies forward and slightly upward to pass through the gate.


## 4. 🔄 Main Control Loop
```sh
def control_loop():
    while not stop_flag.is_set():
        with error_lock:
            if latest_error is not None:
                control(latest_error)
```
* Repeatedly checks for the most recent error and calls the control function.
## 5. 🧵 Thread Management
```sh
camera_thread = threading.Thread(target=stream_camera, daemon=True)
control_thread = threading.Thread(target=control_loop, daemon=True)
camera_thread.start()
control_thread.start()
```

The main program waits for a keyboard interrupt or `ESC` key to initiate landing and safely terminate the drone connection.

## 6. 📌 Key Parameters (from config.py)
* `kp_resize`: Scaling factor for velocity commands based on error.

* `threshold_x`, `threshold_y`: Thresholds for acceptable alignment before gate traversal begins.

## 7. 🛑 Safety & Termination
* `stop_flag `is an event flag used for safely terminating both threads.

* Drone lands automatically if `ESC` key is pressed or a KeyboardInterrupt occurs.

## ✅ Summary
This module provides a lightweight, real-time navigation system for gate traversal based purely on vision and proportional control logic. It decouples frame processing and control logic for efficiency and modularity.



