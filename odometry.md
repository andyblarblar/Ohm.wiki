### File
`helper_nodes/src/odometry.cpp`

## Summary

Integrates GPS, IMU, and raw encoder data into a combined odom message and transform broadcast. This node is the final integration point for all nav data except for SLAM.

## Topics 

### Publishes
- `pose`: The standard pose topic. *TODO edit this to explain what pose and odom are*
- `odom`: The standard odom topic.

####  Subscribes
- `navsat`: The GPS data.
- `imu`: IMU data. *TODO find what node sends this data*
- Encoderdata? This node clearly intends to subscribe to encoder counts but it never actually does it. Not sure if this is a bug or an oversight by me TODO.

## Services
- `coordinate_convert`: Converts `ohm_igvc_msgs/Target` GPS data long lat and heading to `geometry_msgs/Pose` x, y, orientation. 

## Params 

*TODO document these params. I dont know enough yet to be sure*

- "K_NS"
- "origin_latitude"
- "origin_longitude"
- "world_frame"
- "map_frame"
- "odom_frame"
- "base_frame"
- "ticks_per_rev"
- "diameter"
- "baseline"

## Potential Improvements

- This code needs *way* more inline docs. I have no idea what half of the variables even do. doc comments `/*** */` would go miles towrds solving this. For verbose math, giving a refrence for what is going on would help new members a lot.

- A feild is named `t` lol. We shoudld avoid hungarion notation when not obvious like this, or at least document it thoughouly.

- was [this](https://github.com/iscumd/Ohm/blob/fad08757dee6e03ad4647fd4bfc0772c263f8b90/helper_nodes/src/odometry.cpp#L115) fixed? Lol

- this [member feild 'encoder_sub'](https://github.com/iscumd/Ohm/blob/fad08757dee6e03ad4647fd4bfc0772c263f8b90/helper_nodes/src/odometry.cpp#L41) is entirely unused. We should remove it.

- this [function](https://github.com/iscumd/Ohm/blob/fad08757dee6e03ad4647fd4bfc0772c263f8b90/helper_nodes/src/odometry.cpp#L135) is also unused. Perhaps im missing something as the two appear related. 

# Launch 

File `helper_nodes/launch/odometry.launch`

## Args 
- `lat-origin`: TODO
- `lon_origin`: TODO

