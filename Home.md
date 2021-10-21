![ISC logo](https://github.com/iscumd/Ohm/blob/fad08757dee6e03ad4647fd4bfc0772c263f8b90/wiki-resources/ISC_Logo_black_resized.png)

Welcome to the Ohm wiki!

WIP for addition to the main repo

To find a page that needs edits, clarifications, or removal, search for "TODO" in this wiki.

# TODO Overview

We should give an overview of ohm and the ivgc, including things like all the hardware we interface with in the repo.

# Unimplimented features

- There is currently no connection to the encoders. `odometry` contains logic for integrating encoder data into the odom frames, but does not actually listen to an encoder topic. We need to either create a node to publish the encoder data from some electronic connection, or find if the robotq node is already collecting encoder data. It looks like the robotq is assumed to be, as we remap one of it's topic, yet that node doesn't seem to publish any encoder topics.

- The vn300 contains our IMU, but this IMU is not currently used. This is because we wrote our own drivers for the vn300, so we must manually parse the imu data from each vn300 frame. Like the encoder, already have the odom integration done, we just need to publish the IMU data on `ohm/imu`,

- There is currently no Gazebo support. This is being actively worked on.

# TODO contribution guidelines

Go over the format of each wiki page here to keep documentation consistent and clean