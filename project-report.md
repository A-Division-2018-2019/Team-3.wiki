##  Sprint 1
##  Cad modelling and construction of outer body

 # ![](https://user-images.githubusercontent.com/42412468/49449032-0ad1a500-f800-11e8-831c-d08c958dfcd8.png)
## Images of actual model
#  ![](https://user-images.githubusercontent.com/42412468/49449042-0efdc280-f800-11e8-97fa-7da1a8915a95.jpg)
## sprint 2 
## programming and connections


### #include <Servo.h>
### Servo Leftservo;
### Servo kservo;

### int pos = 0;    
### void setup() {
###   Leftservo.attach(8);
###   kservo.attach(9); 
###  Serial.begin(9600);
###  
### }

### void loop()
### {
###    char a=Serial.read();

###    if(a=='1')
###     {
###       for (pos = 0; pos <= 55;pos += 1) { // goes from 0 degrees to 180 degrees
###     // in steps of 1 degree
###     Leftservo.write(pos);              // tell servo to go to position in variable 'pos'
###     delay(7
###     );                       // waits 15ms for the servo to reach the position
###   }
###   for (pos = 55; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
###     Leftservo.write(pos);              // tell servo to go to position in variable 'pos'
###     delay(7);                       // waits 15ms for the servo to reach the position
###   }             
###   }
### else if(a=='2')
###   {
###     for (pos = 0; pos <= 55;pos += 1) { // goes from 0 degrees to 180 degrees
###     // in steps of 1 degree
###     kservo.write(pos);              // tell servo to go to position in variable 'pos'
###     delay(7);                       // waits 15ms for the servo to reach the position
###   }
###   for (pos = 55; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
###     kservo.write(pos);              // tell servo to go to position in variable 'pos'
###     delay(7);                       // waits 15ms for the servo to reach the position
###   }            
###     }
### }
###   

# circuit diagram
![](https://user-images.githubusercontent.com/42412468/49496128-2635c200-f88b-11e8-8f4a-c1c492a9fb32.jpg)
 ![]( https://user-images.githubusercontent.com/42412468/49455831-d6fd7c00-f80d-11e8-8fe4-aff7004fec87.jpg)
## Sprint 3 
## Installation of mechanism and testing of product

![](https://user-images.githubusercontent.com/42412468/49456171-92261500-f80e-11e8-8017-1ca4813bb3d9.JPG)
![](https://user-images.githubusercontent.com/42412468/49456987-07deb080-f810-11e8-936e-484e00981550.JPG)
# mechanism used
![](https://user-images.githubusercontent.com/42412468/49456570-5a6b9d00-f80f-11e8-89c4-03fb0ada14e7.JPG)