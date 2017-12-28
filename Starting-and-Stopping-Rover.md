### Starting the rover(to move)
In-order for the rover to start moving after launching and setting waypoints, the publishing data for the topic `<robot-name>/start_sim` should be `true`.  
**Note**: \<robot-name> should be the name that was set during the section [Namespace setup](Namespace-setup)

```bash
rostopic pub /<robot-name>/start_sim std_msgs/Bool "data: true"
```
(or) simply run the bash_script `start_sim.sh` as follows
```bash
start_sim.sh
```
### Stopping the rover
Similarly to stop the rover simply publish the data as `false` to the topic `<robot-name>/start_sim` as follows,
```bash
rostopic pub /<robot-name>/start_sim std_msgs/Bool "data: false"
```
(or) simply run the bash_script `stop_sim.sh` as follows
```bash
stop_sim.sh
```

**[\<\<PrevPage](Setting-Waypoint-Locations)**  |  **[NextPage\>\>](Changing-Controller-Gains)**