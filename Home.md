Welcome to the ChessPlayingRobot wiki!

In this wiki you will read how this project is build up, what has been done in this project so far and go more in depth of the readme.md text. 

# Introduction
The chess playing robot is a project from the Western University of Applied Sciences (HVL) that was given to me as a summerjob. The goal was to make the robot play chess on a DGT board versus a human. I were given a DGT-chessboard and a UR5e robotarm to work with, all conveniently located within the university's well-equipped lab. In addition to working on the robotic arm's control and maneuverability, I was also tasked with designing a suitable gripper specifically tailored to handle chess pieces efficiently. This gripper is intended to be versatile enough to pick up any chess piece, regardless of its size or height, ensuring smooth and seamless gameplay during matches.

This wiki will cover the nessesary components to give a understandable picture on how to create a project like this. 

## Getting started
This project will take place in a linux computer. ROS only works with linux and its much better when you are going to work with robotarms and such things. The programming language is Python, VScode. 


## DGT board
Get the DGT-board : https://digitalgametechnology.com/products/home-use-e-boards. 
To get the communication between Python and the dgt chess board you can check out :https://github.com/niklasf/python-asyncdgt/blob/master/README.rst

For VScode, there is some requirements you have to install through the python terminal: pip install pyee==0.1.0, pyserial==2.7 and wheel==0.24.0




To start with, you need






