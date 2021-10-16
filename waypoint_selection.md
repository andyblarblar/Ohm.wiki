# File

`helper_nodes/src/waypoint_selection.cpp`

## Summary

Node that reads static gps waypoint coordinates from a file in the data/targets directory, whos name is set by the "navagation_file" node param. These waypoints are then rebrodcast on the "waypoint" service for other nodes to request.

## Service

Service uses type `ohm_igvc_srvs::waypoint`.

The waypoint service responds with the waypoint at the index `ID`, which is simply the (n-1)th coordinate in the nativation_file. The service will safely fail if the ID is OOB.

## Potential improvements

- Remove ``` using namespace std; ```
- Convert node to a class to allow for unit testing as it currently uses a global variable.

# Launch

File `waypoint.launch`.

### Args
- `nav_file`: The name of the text file that contains the gps coordinates, without paths. The format of these files is a first line of either `decimal` or `dms` depending on the coordinate format, and then n lines of coordinates.
