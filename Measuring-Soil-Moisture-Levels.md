# Measuring Soil Moisture with Arduino and other microcontrollers

In this guide we are going to discuss how to take analog readings from a capacitive soil moisture sensor with your Arduino or other Arduino IDE compatible microcontroller platform. 

## What is a Soil Moisture sensor 
Most low cost soil sensors are **resistive style**, where there's two prongs and the sensor measures the conductivity between the two. These work OK at first, but eventually start to oxidize because of the exposed metal. 

**Capacitive measurements** use only one probe, don't have any exposed metal, and don't introduce DC currents into your plants. It uses the built in capacitive touch measurement system built into the chip and exploits the dielectric properties of water in soil.

## How to read a Soil Moisture sensor
To read a capacitive soil moisture sensor is as easy as reading any Analog sensor using the function `analogRead()`. 

This example code should help get acquainted with your sensor: 

> // First we declare what Analog input pin the sensor is connected to by creating a variable to store it <br>
> const int analogInPin = A0; <br>
> // Then we create a variable to store the value we read from the sensor <br>
> int sensorValue = 0;<br><br>
> void setup() {<br>
>  // In the setup() we initialize serial communications at 9600 bps:<br>
>  Serial.begin(9600);<br>
> }<br><br>
> void loop() {<br>
>  // In the loop we continuously read the analog in value:<br>
>  sensorValue = analogRead(analogInPin);<br><br>
>  // print the results to the Serial Monitor:<br>
>  Serial.print("sensor = ");<br>
>  Serial.println(sensorValue);<br><br>
>  // wait 20 milliseconds before the next loop for the analog-to-digital<br>
>  // converter to settle after the last reading:<br>
>  delay(20);<br>
> }<br><br>



