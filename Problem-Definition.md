## 1. Designers: Vijeth Angadi, Aniket.A.J, Vinod Kolar, Vijay Kalyani, Shreepad B K.
## 2. Clients:Ms.Neha
## 3. Users:

### Questioning the client:
|_Sl,no_|__Questions such as__|__This question helps the designer to set his/her__|__Client's answers__|
|-------|---------------------|----------------------------------|---------------------|
|1.| Which insect should the bot represent?| objective| Ant|
|2.| What should be the capacity of the battery?| constraints|It should last for 3 hours|
|3.| Whether the battery should be built internally or externally?| function| externally|
|4.| What should be the maximum cost of the model?| constraint| Rs.5000|
|5.| What should be its approximate size?| constraint|20 cm long, 10 cm in height, 5 cm in width|
|6.| Should the model have sensors?| function| Yes, it should be able to detect black color and follow the color |
|7.| How should the bot be controlled?| function| wireless |
|8.| Should it be able to drag lightweight objects?| function| yes|
|9.| What should be the range of the bot?| function| 20 m radius|
|10.| What features the bot should have?| function| Mandibles, 6 legs, Head, Gaster|
|11.| What is the deadline of the project?| constraint| within 3 months|

### Literature survey:  
|__Sl.no__|__Observation and from Lit.Survey__|__Requirements__|
|---------|-----------------------------------|----------------|
|1| Duration of battery|3 hours|
|2| Weight of bot|It should not exceed 700-900 g|
|3| Preferred dimensions of bot| 20 cm long, 10 cm in height, 5 cm in width|
|4| Motor Sizing|__ __|__ __|
|5|Battery sizing|__ __|__ __|


### PCC
|__Objectives__|__Durabilty__|__User-friendliness__|__Portability__|__Score__|
|--------------|-------------|---------------------|---------------|---------|
| Durability|*|0|0|0|
| User-friendliness|1|*|1|2|
| Portability|1|0|*|1|

### Ranking the objectives in order of decreasing value of importance.
 1. User-Friendliness
 2. Portability
 3. Durability


# Problem definition version 1.1
  Design a bug bot which shows a few features of an ant. The bot should be used for learning purpose.
  It should be primarily user-friendly, portable by hand, and durable enough.

## Constraints
   1. Dimensions- (20 by 10 by 5) cm
   2. Weight- 700-900 g
   3. Battery capacity- Should last for 3 hours
   4. Cost- Less than Rs.3000
   5. Radius of control- 20 m
   6. Deadline - 3 months

 # Problem definition version 1.2
  Design a bug bot which shows a few features of an ant. The bot should be used for learning purpose.
  It should be primarily user-friendly, portable by hand, and durable enough. It should be around 20 cm long, 10 cm wide,
  and 5 cm wide, should weigh between 700 and 900 g, the battery should last for 3 hours, and should cost no more than
  Rs.5000.It should be capable of being controlled from a maximum distance of 20 m and should be ready within 3 months.

## Establishing Functions
  1. Mode of control- External
  2. Features- 4 or 6 Legs, Head, Mandibles, Gaster 
  3. Detect black color
  4. Follow black color
  5. Grab objects


# Problem definition version 1.3
  Design a bug bot which shows a few features of an ant. The bot should be used for learning purpose.
  It should be primarily user-friendly, portable by hand, and durable enough. It should be around 20 cm long, 10 cm wide,
  and 5 cm wide, should weigh between 700 and 900 g, the battery should last for 3 hours, and should cost no more than
  Rs.5000. It should be powered by an external battery and should be operated externally from a maximum distance of 20 m,
  and should be ready within 3 months. It should follow the path through by sensing the black color. Grab objects kept in 
  front of it. Drop it at the destination of the ant & come back to the original position.
