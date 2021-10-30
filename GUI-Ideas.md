Aesthetics
- Dark theme
- Logo

Camera Streaming
- Thicc rectangle taking up most of the screen
- Support multiple streams
- Different layouts - One big stream, multiple small streams
- Simulate camera streams - Allow user to select video files
- Keyboard shortcuts for switching camera streams
- Icon for camera connectivity

Timer
- For tracking how much time we have left

Recording
- Record button for recording the camera stream
- And screenshot button for instagram photos

Warnings box
- At the bottom to tell you YOUR CODE IS BROKE BRO

Other Widgets
- Gyro yaw and attitude indicator like QGroundControl?
- Depth readout?

Testing
- Debug mode activated by command line argument
- Open up a folder of images, be able to apply some function, test to all images and visualize output

Architecture

class VideoThread
- video sources list
- signal: sends a frame object

class Frame
- image: cv image
- camera index (0, 1, etc.)

class VideoWidget
- camera index

class VideoArea<br>
- `@pyqtslot` <br>
`def set_image_func()`

- `@ GUI_filter  # adds to a dropdown menu` <br>
`def processing(image)`

Load video file button
