# INSANE KINETIC CLOCK
## COURSE PROJECT DATA
![KINETIC CLOCK](https://blog.arduino.cc/wp-content/uploads/2022/02/2275361644832565025-1-1536x889.jpg)

### WORKING:
AKUROBATTO consists of a skateboard deck-shaped platform and a motorized robot. The robot acts like the hands of an analog clock, with two arms joined by a pivot joint. One can tell the time by judging the relative angular positions of the two arms. That sounds straightforward, but it gets more interesting when you realize that the pivot point between the two arms is not hard-mounted. So to change the angle between the arms, the robot must lock itself into place on the platform and then flip around.

![KINETIC CLOCK 2](https://blog.arduino.cc/wp-content/uploads/2022/02/770121644990325271-1536x864.jpg)

It achieves that movement using two geared stepper motors and two clever servo-driven locking mechanisms. The latter let the robot latch onto the platform in one of two locations. Two Arduino Mini boards control the movement and monitor the angle through an AS5600 rotary encoder sensor. The Arduinos communicate with each other using a pair of nRF24L01 radio transceivers.

VIDEO:-https://www.youtube.com/watch?v=l666slze6Uc&t=6s