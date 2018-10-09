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


## Glass Box
![glass house3](https://user-images.githubusercontent.com/42636006/46578406-129de480-ca1d-11e8-8ef4-fbbfa91a19b7.png)



# List of tasks performed by the user, which are associated with each function:

1. Switch on/off:


|__User action__|__System action__|
|--------------|------------------|
|Switch on|Accept signal|
|_ _|Indicate on|
|Switch off|Accept signal|
|_ _|Indicate off|


2. Placing object:


|__User action__|__System action__|
|--------------|------------------|
|Place object|Sense object|
|_ _|Grab object|
|_ _|Walk with object|


# Morphological Chart




## concepts

![img-20181009-wa0009](https://user-images.githubusercontent.com/42636006/46668823-357df380-cbeb-11e8-9ee7-42fe400af25d.jpg)




                                   fig.1[Ant bot]
Major Components and mechanisms used are:

1)Klann mechanism for walking

2)Rack and pinion mechanism for grabbing 

3)3-DC motors for above two actuations

4)2 IR sensors for path guidance

5)1 Proximity sensor for aiding while grabbing 

![antcam](https://user-images.githubusercontent.com/42636006/46668062-0ebebd80-cbe9-11e8-95da-e160cdad9457.jpg)


                                   fig.2[Ant bot]
1)Jansen mechanism for walking

2)Cam actuation mechanism for grabbing

3)3-DC motors for above two actuations

4)2 IR sensors for path guidance

5)1 Proximity sensor for aiding while grabbing 


![antplantigrade](https://user-images.githubusercontent.com/42636006/46668505-3b270980-cbea-11e8-8201-991f8a87889c.jpg)
 

                                   fig.3[Ant bot]
1)Plantigrade mechanism for walking

2)Screw actuation for grabbing

3)3-DC motors for above two actuations

4)2 IR sensors for path guidance

5)1 Proximity sensor for aiding while grabbing 

![img-20181009-wa0006](https://user-images.githubusercontent.com/42636006/46668876-64946500-cbeb-11e8-8d8c-f1ee5c762800.jpg)


                                   fig.4[Ant bot]
1)6-legged mechanism for walking

2)Direct motor actuation for grabbing

3)3-DC motors for above two actuations

4)2 IR sensors for path guidance

5)1 Proximity sensor for aiding while grabbing 
           

