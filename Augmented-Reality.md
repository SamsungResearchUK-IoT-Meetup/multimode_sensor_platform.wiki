# Welcome To The Augmented Reality (AR) Setup
This page explains the parts that control the AR on the microWebSrv. The AR page basically renders a 3D image in a browser that shows data from the sensors of the device. The idea is to use the mobile device as a way to interact with small embedded systems in an easy manner. 

You can imagine a case where a system has limited capacity to render or show an interface, or explain to a new user how it works. Unlike systems that have large screens or keyboards, embedded systems tend to be small, limited key input and no way to quickly explain easily how it works to a user. (e.g. An air conditioning unit on a wall may have a keypad with limited keys and screen)
An IoT device with a '**marker**' will allow the phone to track and render some object on it's browser to enhance date from the device and even control it. The '**marker**' is usually an area of contrasting color that your mobile camera can identify where the 3D object should be rendered.

## System Requirements
This demo requires the microWebSrv to serve an A-Frame HTML page via a HTTPS session. The basic version of the demo only exposes a web serve running HTTP, if you are following the basic setup you will need to run NGINX on your local machine to act as a HTTPS proxy. 