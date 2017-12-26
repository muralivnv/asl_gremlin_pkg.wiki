After launching the package as mentioned in **[launching-package](https://github.com/muralivnv/asl_gremlin_pkg/wiki/Additional-Configuration-and-Package-Launching#launching-package)** section waypoints that the rover need to go reach can be setup by using the dynamic-reconfigure-client provided.  
The **dynamic-reconfigure-server** for the waypoints will be running inside the **trajectory-generator-node** and a client node located at `/asl_gremlin_pkg/src/trajectory_generator/src/waypointSet_client.cpp` is written to interface with the server. The following command line flags(any one) was expected by the client to set the waypoints

### waypointSet_client Flags
```
-nx : to set a new stack of x-component of waypoints. This flag will overwrite the x-data that will be there before
-ny : to set a new stack of y-component of waypoints. This flag will overwrite the y-data that will be there before

-ax : to append the current provided x-component of waypoints to already existing x-component of waypoints
-ay : to append the current provided y-component of waypoints to already existing y-component of waypoints
``` 
The above flags can thought of as `n` is for `new` and `a` is for `add/append`

### Syntax
` rosrun trajectory_generator waypointSet_client <X-Flag> "<X-data>" <Y-Flag> "<Y-data>"`  

**Note**: The \<X-data> and \<Y-data> should be a comma separated values insides double quotes

### Usage Examples
* For setting the waypoints to **X: [10,20,30], Y:[40,50,60]**
     ```
     rosrun trajectory_generation waypointSet_client -nx "10,20,30" -ny "40,50,60"
     ```
     (OR) by running the same command twice with individual flags  
     ```
     rosrun trajectory_generation waypointSet_client -nx "10,20,30" 
     ```  
     ```
     rosrun trajectory_generation waypointSet_client -ny "40,50,60"  
     ```
* Now let's say we need to add **X: [80,90] and Y: [20,30]** to the existing Waypoints
     ```
     rosrun trajectory_generation waypointSet_client -ax "80, 90" -ay "20, 30"
     ```
     (OR) by running the same command twice with individual flags  
     ```
     rosrun trajectory_generation waypointSet_client -ax "80,90"
     ```  
     ```
     rosrun trajectory_generation waypointSet_client -ay "20,30" 

**Note**: Space after comma is fine. These flags can be used with any combination like

` rosrun trajectory_generation waypointSet_client -ay "20,30" -nx "2,15,30" `

### Mathematical Expression as Waypoints
\<X-data> and \<Y-data> can be provided by giving a mathematical expression directly.

```
rosrun trajectory_generation waypointSet_client -nx "atan2(15,2),  10*cos(25*pi/180), sqrt( 2^2 + 10^2)"
```  
to parse the expression a **Recursive Descent Algorithm** from [codeplea/tinyexpr](https://github.com/codeplea/tinyexpr) is used.

### Extending functionality


