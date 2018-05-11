## Dependancies

### Rosbridge
[ROS Wiki](http://wiki.ros.org/rosbridge_suite)

**Installation**:
> `sudo apt-get install ros-\<rosdistro\>-rosbridge-server`

### Bebop Autonomy
[Installation](https://bebop-autonomy.readthedocs.io/en/latest/installation.html)

### Web Video Server
[ROS Wiki](http://wiki.ros.org/web_video_server)

_OpenCV3 needs to be installed in the system_

**Installation**:
> `sudo apt-get install ros-\<rosdistro\>-web-video-server`

### Sphinx
[Installation](https://developer.parrot.com/docs/sphinx/installation.html)

[How to use](https://developer.parrot.com/docs/sphinx/firststep.html)

## How to start
1. Move to the root directory of the repository
> `cd <repo>`
2. Start the simulator
> `sphinx backend/simulation/empty.world backend/simulation/bebop2.drone`

_The firmwared should be running._

_The default name of the network interface is_ `eth0`_. To know more, look [here](https://developer.parrot.com/docs/sphinx/firststep.html)._

3. Start the Rosbridge
> `roslaunch rosbridge_server rosbridge_websocket.launch`

4. Start the Web Video Server
> `rosrun web_video_server web_video_server`

5. Start the Bebop Autonomy driver
> `roslaunch bebop_driver bebop_node.launch`

6. Start the application
> `roslaunch drone_app drone_app.launch`
