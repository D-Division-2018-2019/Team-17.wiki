# Problem Definition:

  Design a bug bot which shows a few features of an ant. The bot should be used for learning purpose.
  It should be primarily user-friendly, portable by hand, and durable enough. It should be around 20 cm long, 10 cm wide,
  and 5 cm wide, should weigh between 700 and 900 g, the battery should last for 3 hours, and should cost not more than
  Rs.5000. It should be powered by an external battery and should be operated externally from a maximum distance of 20 m,
  and should be ready within 3 months. It should follow the path through by sensing the black color. Detect sugar cubes & 
  catch it. Drop it at the destination of the ant & come back to the original position.

# List of inputs and outputs: 

|_Sl.no_|Interaction|__Inputs__|__Outputs__|
|-------|-----------|----------|-----------|
|1|Energy|Chemical|Mechanical, Heat|
|2|Material|-|-|
|3|Data|Command|-|

# Black Box:

    
 

![github56](https://user-images.githubusercontent.com/42636006/45302767-d1a3d480-b531-11e8-9542-054aa61a4936.png)



# USE CASE DIAGRAM
![github57](https://user-images.githubusercontent.com/42636006/45304921-d3bc6200-b536-11e8-9e2e-9b7c80bc742d.png)



# List of tasks performed by the user, which are associated with each function:

1. Switch on/off:


|__User action__|__System action__|
|--------------|------------------|
|Switch on|Accept signal|
|_ _|Indicate on|
|Switch off|Accept signal|
|_ _|Indicate off|

2. User Authentication:


|__User action__|__System action__|
|--------------|------------------|
|Connect using any one mean|Accept connection|   
|Authentication by user|Verify authentication|
|_ _|Secure the connection if correct, disconnect if wrong|

3. Control Unit:


|__User action__|__System action__|
|--------------|------------------|
|Enter command|Accept command|
|_ _|Identify command|
|_ _|Move or grab object based on command|
   
4. Detecting black objects:


|__User action__|__System action__|
|--------------|------------------|
|Place black colored object in front of the bot|Detect the object|
|_ _|Move towards the object or follow the moving object|
|_ _|Stop moving after reaching the object| 

# Morphological Chart
|__sl.no__|__Function__|__Mean 1__|__Mean 2__|__Mean 3__|__Mean 4__|
|---------|------------|----------|----------|----------|----------|
|1|Controlling|Wi-Fi|Bluetooth|IR|
|2|Sensors|IR Sensors|PIR Sensors|Proximity Sensors|
|3|Security|Pattern|Bio metric|PIN|_ _|
|4|Walking|Plantigrade Mechanism|Klann Linkage|Strandbeest|_ _|
|5|Operating mode|Mobile|Keyboard|Joystick|Mouse|
|6|Battery|Voltaic Cell|Primary Batteries|Lithium cells|
|7|Lifting|Joint Mechanism|Elevator mechanism|Rotating Mechanism|
|8|Grabbing|Rack and Pinion|Mechanical gripper mechanism|

## concepts

![github5](https://user-images.githubusercontent.com/42636006/45250308-c3955e80-b34d-11e8-9d0f-b8fa3505224c.jpg)

                                   fig.1[Ant bot]

![github6](https://user-images.githubusercontent.com/42547968/45250321-31418a80-b34e-11e8-9fe9-e44e4938c0a7.jpg)

                                   fig.2[spider bot]

![github7](https://user-images.githubusercontent.com/42547968/45250335-89788c80-b34e-11e8-8b7d-26a34501210f.jpg)

                                   fig.3[Ant bot]



           

