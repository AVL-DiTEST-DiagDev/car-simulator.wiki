To see if the previous steps worked we use the Car Sim Control CLI. 
You can download the sourcecode frome [here](https://github.com/AVL-DiTEST-DiagDev/car-simulator-control).
After downlaoding the source, you have to build it via maven.

Before running the jar you have to connect your computer to the Raspberry Pi with an Ethernet cable.
After that, you can run the finally jar with the following arguemnts.

```
java -jar .\carsimCLI.jar discover
```

If everything was successful the CLI should now print out a message that it found a Car Simulator in the network and give you information about its IP Address.

Congratulations! You just set up your Car Simulator. Since the example LUA, with which our simualtor image is equipped, is not very powerful you may want to add some features to it. 
To do so please follow this guide on [how to write lua scripts](https://github.com/AVL-DiTEST-DiagDev/car-simulator/wiki/Set-Up-The-CarSim).