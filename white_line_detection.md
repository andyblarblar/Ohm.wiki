# File
`/white_line_detection/src/white_line_detection.cpp`

## Summary

This node allows Ohm to avoid the bounding white lines by consuming images published on the `image_raw` topic and publishing found white lines as point clouds. This is currently achived using OpenCv, and a small algortithm. The node operates in a pull fashion, only computing when an image is published. When an image is published, the node converts the image to an OpenCv Umat, then perspective shifting the image, then filtering out 'non-white' pixels, and finally determining where the remaining pixels are in relation to the robot, and publishing that point as a pointcloud/PC2 to both 'camera_cloud' and 'camera_cloud2'. Ohm will then see these points as a wall, preventing it from crossing.

## Topics 

### Publishes
- `camera_cloud` - Ohm spesific pointcloud topic.
- `camera_cloud1` - Ohm spesific pointcloud2d topic.

###  Subscribes
- `image_raw` - The raw image (not-debayerd) from the camera node/gazebo. 
- `camera_info` - The standard camera info topic, used to find things like resolution.

## Params 

- "calibration_constants/A" - "calibration_constants/D" - Magic calibration points that determine the offsets of the white pixels from Ohm. TODO we should really find out what each does.
- "sample_nth_pixel" - Determines how many pixels should be sampled for the pointcloud, acting as a filter to prevent spam. Because our lines are quite large, missing a pixel or few does little to hamper nav. example: 5 would sample every 5th pixel of the final image matrix.
- "kernel_size" - Size of the erosion kernel used to filter non-white pixels. Another resolution vs speed param.
- "lower_bound_white" - The lower bound of what is considered white, a value from 0-255, with white being considered param-255.
- "enable_imshow" - Enables the OpenCv gui visualisation.

## Potential Improvements

- Code needs testing, Andy rewrote but hasnt been tested in gazebo yet.

- Some of the math can use comments explaining what's going on.

- The A - D calibration constants need to be decifered and documented.

- It looks like this node has no launch file, we should do that lol.

# Launch 

None, as far as I can tell

## Args 
N/A

