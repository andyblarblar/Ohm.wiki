![ISC logo](https://github.com/iscumd/Ohm/blob/fad08757dee6e03ad4647fd4bfc0772c263f8b90/wiki-resources/ISC_Logo_black_resized.png)

Welcome to the Ohm wiki!

WIP for addition to the main repo

To find a page that needs edits, clarifications, or removal, search for "TODO" in this wiki.

# TODO Overview

We should give an overview of ohm and the ivgc, including things like all the hardware we interface with in the repo.

# Unimplimented features

- There is currently no connection to the encoders. `odometry` contains logic for integrating encoder data into the odom frames, but does not actually listen to an encoder topic. The roboteq mdc repo does publish encoder counts, and should be used currently, but is not getting develupment as the hdc used in Yeti is getting that attention. We should attempt to share as much code with the hdc as possible to reduce code duplication.

- The vn300 contains our IMU, but this IMU is not currently used. This is because we wrote our own drivers for the vn300, so we must manually parse the imu data from each vn300 frame. Like the encoder, already have the odom integration done, we just need to publish the IMU data on `ohm/imu`,

- There is currently no Gazebo support. This is being actively worked on.

# TODO contribution guidelines

Go over the format of each wiki page here to keep documentation consistent and clean