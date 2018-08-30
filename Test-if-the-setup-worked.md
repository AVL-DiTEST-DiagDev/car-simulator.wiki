To see if the previous steps worked we use the Car Sim Control CLI. 
You can download the sourcecode frome [here](https://github.com/AVL-DiTEST-DiagDev/car-simulator-control).
After downlaoding the source, you have to build it via maven.

Before running the jar you have to connect your computer to the Raspberry Pi with an Ethernet cable.
After that, you can run the finally jar with the following arguemnts.

```
java -jar .\carsimCLI.jar discover
```

If everything was successful the CLI should now print out a message that it found a Car Simulator in the network and give you information about its IP Address.
