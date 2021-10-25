# File
`helper_nodes/src/odometry.cpp`

## Summary

Integrates GPS, IMU, and raw encoder data into a combined odom message and transform broadcast. This node is the final integration point for all nav data except for SLAM. Currently, we only use GPS, so our odom is quite poor. 

## Topics 

### Publishes
- `pose`: The standard pose topic. This is our position on the map.
- `odom`: The standard odom topic. Acceleration, velocity, trends ect.

###  Subscribes
- `navsat`: The GPS data. Currently working, and the only thing determining our position.
- `imu`: IMU data. Currently nothing publishes this topic, but the vn300 can in the future.
- Encoder data: The encoder data handling functions are written, but no encoder topic is currenty defined. Whenever we add an encoder topic through another node, we can subscribe to it in this one.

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

- Sub to encoder topics. The mdc repo does publish these, the hdc does not. We should add these to the hdc if we can to just use that repo as it is getting develupment attention for yeti.

- Implement vn300 IMU decoding in that node to allow for IMU data to be used here.

- we really need to test the encoder and IMU code as it has litterally never been run before.

# Launch 

File `helper_nodes/launch/odometry.launch`

## Args 
- `lat-origin`: TODO
- `lon_origin`: TODO

