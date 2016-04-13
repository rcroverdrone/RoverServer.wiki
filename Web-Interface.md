The Web Interface of the Rover Server is designed to be the interface that is deployed with the final product. 

**This interface needs to be able to:**
* Control the Rover with the keyboard
* Display a live feed of the camera
* Take Pictures
* Move the Camera
* Display the Status of the Rover

**In addition, the Web Interface should be able to:**
* Download images and videos taken by the Rover's Camera
* Adjust the Camera's settings
* Enable/Disable the Rover
* Drive with Joystick
* Mobile Version

**Setup:**

1. Clone the code into the Raspberry Pi.
<pre>git clone https://github.com/erwang01/RoverServer.git
git checkout node </pre>
2. Install Node.js and supporting libraries  
Follow instructions from [here](https://github.com/nebrius/raspi-io/wiki/Getting-a-Raspberry-Pi-ready-for-NodeBots#installing-nodejs) to install node.  
Then run the following lines within the RoverServer directory.
<pre> npm install </pre>
3. Run the Node.js files move.js and main.js
<pre> node move.js </pre>
And on another terminal,
<pre> node main.js </pre>
4. Connect to the server through port 3000