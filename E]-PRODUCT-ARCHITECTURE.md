## OBJECTIVES:

  *     Compatible.	
  *     Easy to use.	
  *     Hygienic. 	
  *     Affordable
  *     Labour Saving.




### INTERACTION BETWEEN SYSTEM AND USER

>SWITCHING ON THE SYSTEM

|USER ACTION|SYSTEM ACTION|
|-----------|-------------|
|Connect the Keypad to the arduino	||
|Switch on the system|	Machine starts|
||Gives signal to add the mixing components|

>MIXING

|USER ACTION|SYSTEM ACTION|
|-----------|-------------|
|User adds the unmixed snack|Sensing the maximum weight|
|User sets the ratio of spices|	Analysis the input|
||Mixes the spices as the command given|
||Separates the unmixed spices|

>OUT-TAKE PROCESS

|USER ACTION|SYSTEM ACTION|
|-----------|-------------|
||Gives signal after mixing|
||Mixed snacks comes out|
|Collects the snack||	
|Shuts down the machine	|Machine gets off|
|Cleans the machine||

## ASSIGNING WEIGHTS FOR THE OBJECTIVES:

|SL no|Objectives|Weightage|
|--|--|--|
|1|Compatible|6|
|2|Easy to use|9|
|3|Hygienic|8|
|4|Affordable|5|
|5|Labour saving|4|

## PUGH Chart:

|Objectives|Weightage|Design 1|Design 2|Design 3|Design 4|
|--|--|--|--|--|--|
|Compatible|6|-|+|+|Datum|
|Easy to use|9|-|+|+|Datum|
|Hygienic|8|+|--|-|Datum|
|Affordable|5|-|++|+|Datum|
|Labour saving|4|+|-|-|Datum|
|+ score||12|25|20|0|
|- score||-20|-20|-12|0|
|Total score||-8|5|8|0|

![](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/WhatsApp%20Image%202019-10-03%20at%2023.48.48.jpeg?raw=true)

## The best idea selected is  DESIGN 3

## # JUSTIFICATION:

# Design idea 1
|Objectives|Score given|Justification|
|--|--|--|
|Compatible|-6|dispencing of snacks and masalas are through different containers but its too complicated|
|Easy to use|-9|every container should be opened manually so it not easy to use|
|Hygienic|+8|the machine is automatic in terms of mixing part hence it is more hygienic|
|Affordable|-5|it is highly equiped hence it is not affordable|
|Labour saving|+4|since the machine is automatic labour savings is more|

# Design idea 2
|Objectives|Score given|Justification|
|--|--|--|
|Compatible|+6|This design consists of two separate containers which is compatible|
|Easy to use|+9|Its complete structure makes it more easy to use|
|Hygienic|-16|The machine will be hygienic because it contains separate containers|
|Affordable|+10|The sensors and controllers are chosen to minimal its cost.|
|Labour saving|-4|This design reduces labour hard work|

# Design idea 3
|Objectives|Score given|Justification|
|--|--|--|
|Compatible|+6|it has separate chambers for dispencing of snacks and masalas,it is compatible with which both work together without problems.|
|Easy to use|+9|it has switches to work which is easy to handle and easily satisfy the user.|
|Hygienic|-8|the user hands is used which may reduce the hygienity of snacks.|
|Affordable|5|it can be afforded since the materials used are of low rate (dc motors,switches..etc..,).|
|Labour saving|-4|the user cannot depend on machine for entire process of mixing,it requires some person to serve and dispence.|
 
# Design idea 4
|Objectives|Score given|Justification|
|--|--|--|
|Compatible|0|Datum.|
|Easy to use|0|Datum.|
|Hygienic|0|Datum.|
|Affordable|0|Datum.|
|Labour saving|0|Datum.|

### CLUSTERING OF SUBSYSTEMS

![](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/sfffffff11112222.png?raw=true)

### IDENTIFIED LIST OF SUBSYSTEMS:


1.Storage unit(STORAGE UNIT)

2.User choice unit (INPUT UNIT)

3.Dispencing of snacks and masala.(DISPENCING UNIT)

3.Addition and masala mixing unit.(MIXING UNIT)

4.Notification unit.(NOTIFICATION UNIT)

## SYSTEM INTERACTION DETAILS TABLE:

Interaction details:

Material interactions: Solids, Liquids and gases that flow from one subsystem to next.

Energy interactions: Energies that must be transmitted or shielded between subsystems.

Data interactions: Signals (tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to the next.

Spatial interactions: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems.

1.STORING UNIT

||Input unit|Dispensing unit|Mixing unit|Notification|
|--|--|--|--|--|
|Energy|No|No|No|No|
|Material|No|No|No|No|
|Data|yes|No|No|No|
|Spatial|No|Yes|No|Yes|


2. INPUT UNIT :

||Storing unit|Dispensing unit|Mixing unit|Notification|
|--|--|--|--|--|
|Energy|Yes|Yes|No|No|
|Material|Yes|No|No|No|
|Data|No|Yes|No|No|
|Spatial|No|No|No|No|

3. DISPENSING UNIT:

||Input unit|Storing unit|Mixing unit|Notification|
|--|--|--|--|--|
|Energy|Yes|Yes|No|No|
|Material|No|No|Yes|No|
|Data|Yes|No|No|Yes|
|Spatial|No|No|Yes|No|

4. MIXING UNIT:

||Input unit|Storing unit|Dispensing unit|Notification|
|--|--|--|--|--|
|Energy|No|Yes|No|No|
|Material|No|Yes|Yes|No|
|Data|No|No|No|Yes|
|Spatial|No|Yes|Yes|No|

5. NOTIFICATION:

||Input unit|Mixing unit|Storing unit|Dispensing unit|
|--|--|--|--|--|
|Energy|No|Yes|Yes|No|
|Material|No|No|Yes|No|
|Data|No|Yes|No|No|
|Spatial|No|No|No|No|
