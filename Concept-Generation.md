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


## Glass Box
![githubgithub](https://user-images.githubusercontent.com/42636006/45572697-a699e780-b887-11e8-8a9a-f8fb79a85d8e.png)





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
|1|Controlling|Radio signal|Bluetooth|IR|Laser|
|2|Sensors|Radio reciever|Bluetooth sensor|Laser Sensors|
|4|Walking|6-legged Mechanism|Klann Linkage|Jansen Mechanism|Plantigrade Mechanism|
|5|Operating mode|Mobile|Keyboard|Joystick|Mouse|
|6|Battery|Daniel cell|Primary Batteries|Lithium ion cells|
|7|Grabbing|Rack and Pinion|Mechanical gripper mechanism|Screw actuator|Linkage actuator| 

## concepts

![github5](![vk](https://user-images.githubusercontent.com/42547968/45368731-ec457e80-b601-11e8-8df1-3d04dd059f1f.jpg)

                                   fig.1[Ant bot]

![github6](![vk2](https://user-images.githubusercontent.com/42547968/45368964-71309800-b602-11e8-8efc-d4b5718d3fcf.jpg)

                                   fig.2[Ant bot]

![github7](![img_20180911_202143 1](https://user-images.githubusercontent.com/42488592/45369075-b359d980-b602-11e8-9713-2d128071796d.jpg))

                                   fig.3[Ant bot]
![github8](![vk3](https://user-images.githubusercontent.com/42547968/45369298-32e7a880-b603-11e8-830a-386d9c96767c.jpg)

                                   fig.4[Ant bot]


           

