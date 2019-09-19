# PROBLEM DEFINITION: 
   
Design a twist chocolate wrapping which is safe,with a minimum life of 5 years for a small enterprise. The machine should be made with in a budget Rs.10,000 and has to delivered with in 4 months. The machine should be semi-automatic, user friendly(the inputs can be given by a common man), and eco-friendly( by the usage of biodegradable plastic and non toxic wrapping materials). The machine should have a storage and dispensing feature before the wrapping begins. It has to equipped with a keyboard to read inputs, it should be equipped with sensors to detect the presence of the chocolate and draw the pre-cut materials and, an alerting system in the form of an alarm to notify when the production is over and the packaging material is about to get over. The machine should have a unit counter to check the number of units it has produced. The heaviest pallet should be of 75 gm, the size of a chocolate is a sphere of 35mm. The machine should has to run on regular power supply of 220V, 50Hz. The size of the machine should not exceed 2ftx3ftx1ft,it should have a production rate of 200 units per hour. The twist wrapping material thickness which is biodegradable plastic and aluminum should be 12 micro mm . The machine can be portable and it has be rugged with an aesthetic look.

# BLACK BOX MODEL:   

|S.NO|INPUT|OUTPUT|     
|----|-----|------|
|1|Electrical energy|Sound and Light energy|
|2|Packaging material and chocolate|Wrapped chocolate|
|3|User inputs|Number of units produced|

![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/blackbox.jpeg)

# LIST OF FUNCTIONS:

1.Chocolate storage in a box before wrapping.     
2.Dispensing chocolate from the storage box through input    
3.Placing on the moving belt.         
4.Machine sensing the presence of chocolate, with help of sensors.      
5.Machine should draw the pre-cut wrapping material and perform the wrapping   
6.Wrapping Process to be performed by the machine using motors etc.   
7.Machine has to run on regular power supply of 220V, 50Hz input.        
8.Alerting system when the production process is complete.      
9.Alerting system to notify people is the packaging materials are about to run out.    
10.Keypad to give inputs to the machine.        
11.Unit counter.       

### INTERACTION BETWEEN MACHINE AND THE USER:

|S.NO|USER INTERACTION|SYSTEM BEHAVIOR|
|----|----------------|---------------|
|1|Switching on the machine|Light turns on, waits for input|
|2|Gives input using keyboard|Accepts the input|
|3|-----------------|Dispenses the chocolate from the storage area|
|4|------------------|Accepts the chocolate one by one|
|5|Adds the pre-cut wrapping material|Wraps the chocolate using packaging material|
|6|----------------------------------|Indicates the process completion|
|7|----------------------------------|Stores the wrapped chocolates|
|8|----------------------------------|Dispenses the chocolate|
|9| Collects the chocolate|-----------------|

# FUNCTION TREE:

![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/WhatsApp%20Image%202019-09-19%20at%2011.22.42%20AM.jpeg)


# GLASS BOX MODEL:

![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/WhatsApp%20Image%202019-09-19%20at%2011.22.43%20AM.jpeg)


# MORPHOLOGICAL CHART:

|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|---------|------|------|------|------|
|Dispensing chocolate from storage area|Gravity|Manual Labor|Spinning tray|-----|
|Sensing chocolates|IR sensor|photoelectric sensor|--------|---------|
|Movement of chocolate|Crank|Conveyor Belt|Gear Train|-----|
|Wrapping Method|Chocoflip| Robotic arm|Dc motor placed horizontally|Dc motors facing each other|
|Indication for process completion| Alarm| light |-----|-----|
|Unloading|Manual Labor| Tilt| Spinning Tray|Trapdoor|


The four models have been designed by using the different means on the morphological chart, and in the form of a hard copy with each of the respective team members.

# Thank You!!!!
