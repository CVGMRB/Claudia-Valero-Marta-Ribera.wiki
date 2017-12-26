This diagram shows in a simple way what would be the necessary assembly to make this project work.

![](https://github.com/CVGMRB/Claudia-Valero-Marta-Ribera/blob/foto/Captura%20de%20pantalla%202017-12-26%20a%20las%200.10.58.png?raw=true)

First of all we will set the code for the Arduino nº1 which will control the press buttons, we want to know if the two hands are holding a climbing hold, if thats true, the user is not looking for any other hold so our system will do nothing. But when one hand ( left or right) is not grabbing any hold ( one of the buttons is not pressed), the Arduino will send this information to processing.
This is the code we use to do so with Arduino nº1 where we'll also install the two press buttons that the user is going to wear in the gloves.

```javascript
int but1 = 13; // Declare button1 in pin number 13
int but2 = 11; // Declare button2 in pin number 11
int buttonState1 = 0;// declare the state of the button on 0 to start
int buttonState2 = 0;// declare the state of the button on 0 to start

void setup() {

  Serial.begin(9600); // to make posible the comunication with processing
  pinMode(but1, INPUT); // declare buttons as an input
  pinMode(but2, INPUT);
}

void loop() {
// update buttonStates reading the inputs of the buttons
  buttonState1 = digitalRead(but1); 
  buttonState2 = digitalRead(but2);
  
  delay (100);// to not saturate the processing with all the data we are sending 
  
  if (buttonState1 == HIGH && buttonState2 == HIGH) { //condition if the user is
  //not moving
  // 2 hands holds
    Serial.println("twoholds");
  }
  if (buttonState2 == LOW && buttonState1 == HIGH) { //condition if the user is 
  //looking for a new climbing hold to keep going up the wall
  // 1 hand hold
    Serial.println("right");
  }

  if (buttonState1 == LOW && buttonState2 == HIGH) {//condition if the user is 
  //looking for a new climbing hold to keep going up the wall
  // 1 hand hold
    Serial.println("left");
  }

  if (buttonState1 == LOW && buttonState2 == LOW) {//condition if the user is 
  //not climbing 
    Serial.println("d");
  }
}

```
And this is the circuit we made for this part of the code.

![](https://github.com/CVGMRB/Claudia-Valero-Marta-Ribera/blob/foto/Claudia1.png)

Next we will set the code in Arduino nº2 to make the buzzers beep when the hand of the user is near.


```javascript
#include "pitches.h" //if you want the buzzers to sound diferent
  //useful to check if everything is going as you want first

int val; // initialize variable val
void setup() {
  Serial.begin(9600); //Processing-Arduino comunication
}

void loop() {
  // buzzers attached to a climbing hold 
  if (Serial.available()) {
    val = Serial.read(); // depending on the value it read,one 
  //different buzzer would beep
    if (val == 'A') { // using A which equals 65 in UTF-8, we 
  // use it to prevent data overlap and make comunication better
      tone(4, 2500); // buzzer in the pin 4
      noTone(5);
      noTone(6);
      noTone(7);
    }
    if (val == 'F') { // processing use some letter by it self, sometimes
  // it can gave error, change the letter solve the problem
      tone(5, 2500); // buzzer in the pin 4
      noTone(4);
      noTone(6);
      noTone(7);
    }
    if (val == 'C') {
      tone (6, 2500); // buzzer in the pin 4
      noTone(5);
      noTone(4);
      noTone(7);
    }
    if (val == 'D') {
      tone(7, 2500); // buzzer in the pin 4
      noTone(5);
      noTone(6);
      noTone(4);
    }
    if (val == 'E') { //condition to stop beeping
      noTone(4); // any buzzer beep
      noTone(5);
      noTone(6);
      noTone(7);
    }
  }
}
````
And this is the circuit we made with Arduino for this code.

![](https://github.com/CVGMRB/Claudia-Valero-Marta-Ribera/blob/foto/C4.png)

Then, we program all the code in processing for reading the information from de Arduino nº1 and to send all the information necessary to make the components instaled in the Arduino nº2 work.

```javascript
import processing.video.*; //library needed for video function
import processing.serial.*; //library needed for comunication Arduino-Processing-Arduino 
import java.util.Arrays;    //librery needed for array

Capture video; // Variable for capture device
Serial myPort; // Declare the ports we are going to need
Serial myPort2;
// A variable for the color we are searching for.
color trackColor; 
String val;
float r1;
float r2;
float b1;
float b2;
float g1;
float g2;
float[][] holds = {{0, 0}, {320, 0}, {320, 240}, {0, 240}}; //array with positions
  // (x,y) of the climbing holds to test that all is working we used the
  // coordenates of the screen corners
float[] distances = {1000, 1000, 1000, 1000}; //distance in it will work

void setup() {
  size(320, 240); //size of the window we will use for color tracking
  String portName = Serial.list()[0]; //to know what ports are available
  print(portName); 
  myPort = new Serial(this, "/dev/cu.usbmodem1411", 9600); //assign a port to an Arduino
  myPort2 = new Serial(this, "/dev/cu.usbmodem1421", 9600); //assign a port to an Arduino
  video = new Capture(this, width, height); // starts capturing video function
  video.start();
  // Start off tracking for red to check if its working the color tracking
  //trackColor = color(255, 0, 0);
}

void captureEvent(Capture video) {
  // Read image from the camera 
  video.read();
}

void draw() {

  if ( (val = myPort.readStringUntil(ENTER)) == null )  return; //to avoid an
  // infinite String and overlap 
  else  val = trim(val);
  //println(val); // to check what are we recibing
  if (val.equals("left")) { // if this condition run, means that right hand is
  //looking for a new climbing hold so star tracking blue (right hand globe color)
    trackColor = color(139, 30, 39); // rgb values that you can find in this code
  }
  if (val.equals("right")) { // if this condition run, means that left hand is
  //looking for a new climbing hold so star tracking red (left hand globe color)
    trackColor = color(51, 99, 124);
  } 
  if (val.equals("twoholds")) {
    trackColor = color(0, 255, 0); // we don't want it to track anything so we 
  // told it to look for pure green which is difficult to find
    myPort2.write(71); // and to no make beep which correspond with this nº
  }
  if (val.equals("d")) {
    trackColor = color(0, 255, 0);

    myPort2.write(71);
  } 


  video.loadPixels();
  image(video, 0, 0);

  // Before we begin searching, the "world record" for closest color is 
  //set to a high number that is easy for the first pixel to beat.
  float worldRecord = 500; 

  // XY coordinate of closest color
  int closestX = 0;
  int closestY = 0;

  // Begin loop to walk through every pixel
  for (int x = 0; x < video.width; x ++ ) {
    for (int y = 0; y < video.height; y ++ ) {
      int loc = x + y*video.width;
      // What is current color
      color currentColor = video.pixels[loc];
      r1 = red(currentColor);
      g1 = green(currentColor);
      b1 = blue(currentColor);
      r2 = red(trackColor);
      g2 = green(trackColor);
      b2 = blue(trackColor);

      // Using euclidean distance to compare colors
      float d = dist(r1, g1, b1, r2, g2, b2); // We are using the dist( )
   // function to compare the current color with the color we are tracking
  // if current color is more similar to tracked color than closest color,
  //save current location and current difference.
      if (d < worldRecord) {
        worldRecord = d;
        closestX = x;
        closestY = y;
      }
    }
  }

  // We only consider the color found if its color distance is less than 10. 
  // This threshold of 10 is arbitrary and you can adjust this number
  // depending on how accurate you require the tracking to be.
  if (worldRecord < 20) { 
  // Draw a circle at the tracked pixel useful to know if its working
  //and what is exactly tracking 
    fill(trackColor);
    strokeWeight(4.0);
    stroke(0);
    ellipse(closestX, closestY, 16, 16);


    float minDist = 10000; //loop to find best hold continuously
   //running to check which is the nearest climbing hold to the 
  // hand that is been tracked
    int bestHold = 0;
    for (int i=0; i<4; i++) {
      distances[i] = dist(holds[i][0], holds[i][1], closestX, closestY);
      if (distances[i]<minDist) {
        minDist = distances[i];
        bestHold = i;
      }
    }
    
    line(closestX, closestY, holds[bestHold][0], holds[bestHold][1]);
 //to know at all times which its taking as best hold to check it's ok


    if (val.equals("right")||val.equals("left")) { //condition to make 
  //the buzzers beep when a hand is looking for a hold.
      println (bestHold);
      if (bestHold==0) { // depending of the value of bestHold in the array
  // it would send a number to Arduino and make the correct buzzer beep
        myPort2.write(65);
      }
      if (bestHold==1) {
        myPort2.write(70);
      }
      if (bestHold==2) {
        myPort2.write(67);
      }
      if (bestHold==3) {
        myPort2.write(68);
      }
    }
  }
}

```

Finally, let's assemble the circuit and check that it works!







