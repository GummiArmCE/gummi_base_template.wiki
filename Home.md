# Welcome to the gummi_base_template wiki!

In this page we are going through the steps into creating custom base and end-effector definitions so that all the files necessary are created in their appropriate places. This can be convoluted at first and currently involves creating a lot of whole arm definitions and then splitting them into 2 pieces, one for the base - that contains most of the code - and another one for the end effector. 

This may seem like and unnecessary complicated procedure, but it was planned to solve a current problem which is related to code management. Its aim is to make the development of end-effectors more flexible and for the improvements in general "base" code, more easily sharable between different versions of the GummiArm. This is an attempt to solve this problem and should not be seen as definitive, but as a work in progress. 

## Basic structure:

| Directories: | description |
|-|------------|
| dynamixel  |contains the .yaml for the descriptions of each dynamixel motor and what they move |

(...to be continued)
