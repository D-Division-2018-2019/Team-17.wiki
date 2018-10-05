# Problem Definition:

Design a bug bot which shows a few features of an ant. It should be primarily user-friendly, and portable by hand. It should be used for learning purpose and hence should be slightly entertaining. It should not be more than 15 cm long, 5 cm wide, and 7 cm tall, should weigh between 700 and 1000 g, the battery should last for 3 hours, and should not cost more than Rs.5000. It should be capable of controlling from a maximum distance of 20 m and should be completed within 3 months. It should be controlled wirelessly. It should be able detect and follow black coloured objects, and also grab and drag small objects

# List of inputs and outputs: 

|_Sl.no_|Interaction|__Inputs__|__Outputs__|
|-------|-----------|----------|-----------|
|1|Energy|Chemical|Mechanical, Heat|
|2|Material|Charged Battery|Discharged Battery|
|3|Data|Command|-|

# Black Box:

    
 

![black box](https://user-images.githubusercontent.com/42516584/45895542-17dd1b80-bdef-11e8-8dbe-0ad40762e290.jpg)




# USE CASE DIAGRAM
![github11](https://user-images.githubusercontent.com/42636006/46134146-d66dc580-c25f-11e8-862c-c08390e8a741.png)


## Glass Box
![glass house](https://user-images.githubusercontent.com/42636006/46522329-19531d00-c8a0-11e8-947c-09c2814b2665.png)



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
![github10](https://user-images.githubusercontent.com/42636006/45582369-1fbb2e00-b8cc-11e8-8c8c-7383bc1ec14b.png)


## concepts



                                   fig.1[Ant bot]
Major Components and mechanisms used are:
1)Klann mechanism for walking
2)Rack and pinion for grabbing 
3)3-DC motors for above two actuations
4)2 IR sensors for path guidance
5)1 Proximity sensor for aiding while grabbing 


![github6](![vk2](https://user-images.githubusercontent.com/42547968/45368964-71309800-b602-11e8-8efc-d4b5718d3fcf.jpg)

                                   fig.2[Ant bot]
1)Six legged mechanism

2)step up motor

3)Cam actuated gripper

4)color sensor


![github7](![img_20180911_202143 1](https://user-images.githubusercontent.com/42488592/45369075-b359d980-b602-11e8-9713-2d128071796d.jpg))

                                   fig.3[Ant bot]
1) Plantigrade mechanism

2)daniel cell

3)laser sesnsor

4)Linkage actuator

![github8](![vk3](https://user-images.githubusercontent.com/42547968/45369298-32e7a880-b603-11e8-830a-386d9c96767c.jpg)

                                   fig.4[Ant bot]
1)Janses mechanism

2)Screw actuation gripper

3)DC motor

4)IR sensor


           

