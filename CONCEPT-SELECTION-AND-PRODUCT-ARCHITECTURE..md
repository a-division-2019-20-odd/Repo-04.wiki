# LIST OF PRIORITISED OBJECTIVES:      
1.Twist Wrapping.       
2.Safety.       
3.Semi-automatic.          
4.Eco-friendly.          
5.Use of standard parts.          
6.Rugged.             
7.Portable.            

# WEIGHTAGE ASSIGNED TO THE OBJECTIVES:

|OBEJECTIVES|WEIGHTAGE|
|-----------|---------|
|SAFETY|9|
|TWIST WRAPPING|8|
|SEMI-AUTOMATIC|7|
|ECO-FRIENDLY|6|
|USE OF STANDARD PARTS|4|
|RUGGED|5|
|PORTABLE|1|

# PUGH CHART:

|OBJECTIVES|DESIGN 1|DESIGN 2|DESIGN 3|DESIGN 4|
|----------|--------|--------|--------|--------|
|SAFETY|-|DATUM|+|++|
|TWIST-WRAPPING|+|DATUM|+|+|
|SEMI-AUTOMATIC|+|DATUM|+|+|
|ECO-FRIENDLY|+|DATUM|+|+|
|RUGGED|-|DATUM|+|-|
|USE OD STANDARD PARTS|--|DATUM|-|++|
|PORTABLE|-|DATUM|-|-|
|+ SCORE|21|0|35|47|
|- SCORE|23|0|5|6|
|TOTAL|2|0|30|41|

After comparing the pugh chart for all the respective designs,** design 4** has been selected.
Thus the BEST CONCEPT SELECTED IS _DESIGN 4_.

# JUSTIFICATION


|DESIGN NO|OBJECTIVE|SCORE GIVEN|JUSTIFICATION|
|---------|---------|-----------|-------------|
|1|SAFTEY|-9| Design one is not properly covered, thus there is a risk of chocolates falling from the wrapping mechanism also the machine uses heat sealers incase the temperature is not controlled the wrappers might burn.|
||TWIST-WRAPPING|8|The machine performs chocolate wrapping by the use of a chocoflap.|
||SEMI-AUTOMATIC|7|The loading happens manually by human effort|
||ECO-FREINDLY|6|The machine uses biodegradable plastic for wrapping the chocolate|
||RUGGED|-5|The machine is not rugged because it uses sensitive components like a chocoflap and heat sealers.|
||USE OF STANDARD PARTS|-16|The machine uses a chocoflap which isnt easily available in the market incase of any problems the machine wont function over a long period of time|
||PORTABLE|-1|The machine is to sensible to be moved around|
|2|||DATUM|
|3|SAFETY|9|The machine is covered during the entire process, the machine uses dc motor to wrap the chocolate and requires manual sealing|
||TWIST WRAPPING|8|The machine performs the wrapping using dc motors|
||SEMI AUTOMACTIC|7|The machine requirers manual sealing, loading and unloading|
||ECO-FRIENDLY|6|The machine uses biodegradable plastic to perform the wrapping|
||RUGGED|5|The machine is rugged because it uses good quality parts, doesnt have any prolonged extensions|
||USE OF STANDARD PARTS|-4|The machine uses rollers to provide wrapping material, it has sensors to cut the wrappers which makes it difficult incase something goes wronng|
||PORTABLE|-1|The machine is rugged but its table top fixed|
|4|SAFETY|18|The machine keeps the chocolates covered the entire process from the loading to the unloading it only involves manual intervention to seal the chocolates|
||TWIST WRAPPING|8|The machine performs chocolate wrapping using dc motors|
||SEMI AUTOMATIC|7|The chocolates need to be sealed manually|
||ECO-FRIENDLY|6|The machine uses biodegradable plastic to perform the wrapping|
||RUGGED|-5|The machine uses a C channel to mobilise the chocolate from the loading area to the conveyor belt which is an extrusion making the machine less rugged|
||USE OF STANDARD PARTS|8|The machine all standard parts basic sensors, and dc motors to perform wrapping|
||PORTABLE|-1|The machine is not portable because it has extrusions which makes it difficult to transfer from one place to another|

# FUNCTION TREE:

![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/function%20tree2.jpeg)

# GLASS BOX:
![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/glass%20box%202.jpeg)
![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/glass%20box%203.jpeg)


# LIST OF FUNCTIONS AND SUB SYSTEMS:

1. _TURN ON:_
PANEL OF LIGHT TURNS ON
THE MACHINE ASKS FOR INPUTS.

2 . _DISPENSING A:   _ 
DISPENSING COCOLATE FROM THE STORAGE AREA INTO HOOPER.  
HOOPER TO THE SPINNING DISC.     
DISC TO THE CONVEYOR BELT.      

3 . _SENSING A:_
THE CHOCOLATES ARE SENSED USING THE IR SENSORS.    
INITIALISING THE PRE-CUT WRAPPING MATERIAL.       


4 . _WRAPPING OF CHOCOLATES:_
ACCEPTING THE WRAPPING MATERIAL.   
PLACING OF MATERIAL FOR THE CHOCOLATE
TWIST WRAPPING IS DONE BY THE DC MOTORS.

5 . _SENSING B:   _   
THE IR SENSOR DETECTS THE CHOCOLATES
IT DISPLAYS THE UNITS PRODUCES ON THE LED SCREEN.

6 . _DISPENSING B:_
LIGHT TO INDICATE PROCESS COMPLETION TURNS ON.     
SEALING OF WRAPPED CHOCOLATE HAPPENS MANUALLY.     
STORING OF WRAPPED CHOCOLATE.       
DISPENSING INTO UNLOADING AREA.          

# FUNCTIONAL TREE VS COMPONENT HIERARCHY:  
![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/comp%201.jpeg?raw=true)
![](https://github.com/a-division-2019-20-odd/Repo-04/blob/master/comp%202.jpeg?raw=true)
It is mandatory that the standard assembling parts like fasteners, screws etc are required in the list to assemble all the components mentioned in the list . also micro controllers, sensors, wires to make connections of electrical components. Body building material like acrylic sheets, aluminium sheet are required.

# SYSTEM INTERACTION TABLE:

|S.NO|USER INTERACTION|SYSTEM BEHAVIOR|
|----|----------------|---------------|
|1|Switching on the machine|Light turns on, waits for input|
|2|Gives input using keyboard|Accepts the input|
|3|-----------------|Dispenses the chocolate from the storage area into the hooper|
|4|------------------|Accepts the chocolate one by one using the help of the spinning wheel|
|5|------------------|sensing of chocolate using ir sensors|
|6|Adds the pre-cut wrapping material|accepts the pre cut wrapping material, places it properly for the chocolates and wrapping is done by the dc motors|
|7|----------------------------------|Indicates the process completion with help of light, displays the units produced on the led screen with help of sensor|
|8|----------------------------------|Chocolates are sealed manually and stored the wrapped chocolates|
|9|----------------------------------|Dispenses the chocolate into the unloading area.|
|10| Collects the chocolate|-----------------|
