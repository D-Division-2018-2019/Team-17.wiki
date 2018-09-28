## Clustering of glass box










## Identifying the Sub-systems:
* Walking system
* Grabbing system
* Sensing system
* Power supply system

## Interaction between the Sub-systems:



|__Unit__|_Interaction_|_Grabbing system_|_Sensing system_|_Power supply_|
|------|-----|----|-----|------|
|_Walking systems_|_Materials_|_0_|_0|_0_|
|_Walking systems_|_Data_|_0_|__1__|___0_|
|_Walking systems_|_Energy_|___0____|__0__|__0__|


|__Unit__|_Interaction_|_Walking system_|_Sensing system_|_Power supply_|
|--------|-----|-----|------|-----|
|_Grabbing system_|_Materials_|____0___|___0___|___0___|
|_Grabbing system_|_Data_|_____0__|____1__|__0____|
|_Grabbing system_|_Energy_|__0_____|____0__|__0____|


|__Unit__|_Interaction_|_Walking system_|_Grabbing system_|_Power supply_|
|---------|-----|----|---|--|
|_Sensing system_|_Materials_|____0___|___0____|___0___|
|_Sensing system_|_Data_|____1___|_____1__|___0___|
|_Sensing system_|_Energy_|____0___|___0____|____0__|


|__Unit__|_Interaction_|_Walking system_|_Grabbing system_|_Sensing system_|
|--|--|--|--|--|
|__Power supply_|_Materials_|0__|0__|_0__|
|__Power supply_|_Data_|_0_|__0|_0__|
|__Power supply_|_Energy_|_0_|_0_|_0__|