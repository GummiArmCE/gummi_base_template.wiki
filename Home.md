# Welcome to the gummi_base_template wiki!

In this page we are going through the steps into creating custom base and end-effector definitions so that all the files necessary are created in their appropriate places. This can be convoluted at first and currently involves creating a lot of whole arm definitions and then splitting them into 2 pieces, one for the base - that contains most of the code - and another one for the end effector. 

This may seem like and unnecessary complicated procedure, but it was planned to solve a current problem which is related to code management. Its aim is to make the development of end-effectors more flexible and for the improvements in general "base" code, more easily sharable between different versions of the GummiArm. This is an attempt to solve this problem and should not be seen as definitive, but as a work in progress. 

## Basic structure:

| Directories: | description |
|-|------------|
| config | calibration, simulation and parameter setting .yaml files to joint level. This also defines the controllers, i. e., joints moved simultaneously by 2 different motors and the PID parameters for them and range and initial angles for joint positions on joint level. |
| dynamixel  |contains the .yaml for the descriptions of each dynamixel motor and what they move, as well as specify the range of motion for each dynamixel motor and their offset but on the actuator level. |
| launch | combined ROS launch files for both base and end effector (ee) and launch files for base. Contains the manager.launch, necessary to locate the USB2Dynamixel dongles and what their labels are. Also has the controllers.launch file necessary to load the ROS nodes for each dynamixel motor and to which dongle define to which dongle they are connected. |
| meshes | mesh files to display arm model in rviz|
| scripts | scripts to set-up ROS_GUMMI_* environment variables, update devel/setup.bash, generate combined urdf, (srdf and yaml - not yet implemented) while catkin_making the build |
| urdf | contains the urdf file generated from the xacro macro for both the base and the end effector combined|
| xacro | xacro macros to generate urdf (and srdf - under implementation) files. They are automatically generated each time catkin_make is run |

## Files that need to be generated

This list is not up-to-date and the most code should always be checked. 
|
