The idea is to create an exact replica of Dtto modules on V-REP which can be run exactly with the same set of commands and new transformations can be easily tested on this before implementing it in the real Dtto. Also, 3D printing can get expensive and some people may have difficulty getting access to it so the 'Virtual Dtto' enables anyone having a decently specced computer to try out the Dtto.

It works by running a python script which connects to the V-REP script using the [remoteApi](http://www.coppeliarobotics.com/helpFiles/en/remoteApiOverview.htm) feature in V-REP. The remoteApi basically establishes a client-server connection between the script(client) and simulation(server). This python script can get commands from the user, serially using Bluetooth (just like a real Dtto), or if your computer doesn't have one, can be modified to accept input directly from the PC console itself. Then you can use the [remoteApi functions in Python](http://www.coppeliarobotics.com/helpFiles/en/apiFunctionListCategory.htm), you can modify the simulation in many ways, like getting object handles and varying joint angles, based on the commands received.

To use the remote API functionality in your Python script, you will need following 3 items:
* vrep.py
* vrepConst.py
* remoteApi.dll (Windows), remoteApi.dylib (Mac) or remoteApi.so (Linux)

Above .py files are located in V-REP's installation directory, under `programming/remoteApiBindings/python`. The other files can be found in `/programming/remoteApiBindings/lib/lib/32Bit` or `/programming/remoteApiBindings/lib/lib/64Bit` **based on your python installation** (If 32bit doesn't work, try the 64bit file). These 3 files must be in the same directory as your script. 

Once you have above elements in the directory, call `import vrep` to load the library. To enable the remote API on the client side, call _[vrep.simxStart](http://www.coppeliarobotics.com/helpFiles/en/remoteApiFunctionsPython.htm#simxStart)_. See the simpleTest.py script in the programming/remoteApiBindings/python directory for an example. Also, an object in the simulation must call _[simExtRemoteApiStart](http://www.coppeliarobotics.com/helpFiles/en/remoteApiServerSide.htm)_ as the simulation runs. This video by [Nikolai K.](https://youtu.be/SQont-mTnfM) follows these steps but is a bit long so just skip along to the important parts.

The files for the Virtual Dtto can be found under `/V-REP Simulations/Virtual Dtto` in this repo. You need to do the following:
* Add the remoteApi.dll or .dylib or .so file in the same directory as the script files.
* Pair with your device on your PC using Bluetooth. 
* See what COM port it generates, edit the COM port in the script as per your device. <br>
  _Note: Usually 2 COM ports would be generated with adjacent numbers. Use the higher numbered port._
* Start the simulation.
* Run the script
* Connect to your PC using a terminal app on your phone/tablet and try out some commands, like `arm`.