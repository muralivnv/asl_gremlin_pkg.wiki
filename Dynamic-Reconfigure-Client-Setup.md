### Reconfigure Clients:
Three types of dynamic reconfigure servers and clients were used in packages `trajectory_generation`, `controller`, `state_feedback`.

## Client-node-setup in `trajectory_generation` pkg:
File `asl_gremlin_pkg/trajectory_generation/src/waypointSet_client.cpp` is the client for setting up the waypoints or changing the waypoints on-the-fly, without shutting down the whole ros system. 
At line[#24](https://github.com/muralivnv/asl_gremlin_pkg/blob/528ad2a8b8d1a69070cd7880d9113acb50a0fc3d/trajectory_generation/src/waypointSet_client.cpp#L24), the **robot_name** that's being used need to be specified.

## Client-node-setup in `controller` pkg:
File `asl_gremlin_pkg/controller/src/controllerGainSet_client.cpp` is the client for changing the gains or tuning the gains while the robot is  moving, without shutting down->changing the gains->compiling the node->then restart the process.
At line[#25](https://github.com/muralivnv/asl_gremlin_pkg/blob/528ad2a8b8d1a69070cd7880d9113acb50a0fc3d/controller/src/controllerGainSet_client.cpp#L25), the **robot_name** that's being used need to be specified.

## Client-node-setup in `state_feedback` pkg:
File `asl_gremlin_pkg/state_feedback/src/feedbackSelect_client.cpp` is the client for changing the feedback(encoder/Compass or GPS/Compass or GPS) that needs to be used, for the controller to generate the control commands.
At line[#19](https://github.com/muralivnv/asl_gremlin_pkg/blob/528ad2a8b8d1a69070cd7880d9113acb50a0fc3d/state_feedback/src/feedbackSelect_client.cpp#L19), the **robot_name** that's being used need to be specified.
