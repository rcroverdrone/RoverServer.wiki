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
2. Follow instructions from [here](https://github.com/nebrius/raspi-io/wiki/Getting-a-Raspberry-Pi-ready-for-NodeBots#installing-nodejs) to install node.  
3. Then run the following line within the RoverServer directory to install supporting packages. This may take a while.
<pre> npm install </pre>
4. Set up static ip for your Raspberry Pi either on your DHCP server or on the Pi itself.  
_Note: currently assumed ip address is 192.168.15.149_
5. Run the Node.js files move.js and main.js
<pre> node move.js </pre>
And on another terminal,
<pre> node main.js </pre>
6. Connect to the server through port 3000