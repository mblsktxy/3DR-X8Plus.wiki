## 2017-1-18
### Pixhawk initial setup, mandatory hardware configuration
I teared down X8+, connected the most basic component to Pixhawk, and did the initial setup and configuration as in the video. I tried doing the Pixhawk setups several times down in the basement of GGBrown building, but I failed everytime. Most of times, I got stuck in the Compass Calibration step, Onboard Mag Calibration never works, Sometimes even Accel Calibration failed. I finally went outside near the old GGBrown Building, and set the fitness of Onboard Mag Calibration to Relaxed and it magically worked out. GPS worked fine and showed my location.

Official website for mandatory hardware configuration:
http://ardupilot.org/copter/docs/configuring-hardware.html

Good video about Pixhawk initial setup:
https://www.youtube.com/watch?v=uH2iCRA9G7k&t=1124s

![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/X8_Tear_Down.JPG)
![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/Pixhawk_Fight_Controller.JPG)
![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/Misson_Planner_Initial_Flight_Data.PNG)

## 2017-2-9
### Preparation for the first flight
I did the Compass Calibration again, it never passed the Default fitness. So I stick with Relaxed fitness.

## 2017-2-15
### Tear down X8+, and check out the inside wire connections
I completely teared down X8+ except the motors. Now I had a clearer understanding about the electrical components and the connections between them. Surprised to see that my X8+ is equipped with the FPV tool-set.

Pixhawk Wiring:
http://ardupilot.org/copter/docs/common-pixhawk-wiring-and-quick-start.html

Ardupilot FPV:
http://ardupilot.org/copter/docs/common-fpv-first-person-view.html 

Minim OSD:
http://ardupilot.org/copter/docs/common-minim-osd-quick-installation-guide.html

![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/Tear_Down_1.JPG)
![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/Tear_Down_2.JPG)
![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/Tear_Down_3.JPG)

## 2017-2-21:
### Assemble X8+ back
I cleaned the dust inside X8+ and put it back. It actually took me the whole morning to assemble it back. Now it looks cleaner. Hope it is ready for the first flight.

Gimbal installation:
https://github.com/mblsktxy/3DR-X8Plus/blob/master/Manual/Gimbal-User-Guide-vA.pdf

Motor rotations and propeller installation:
http://ardupilot.org/copter/docs/connect-escs-and-motors.html

![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/Assemble_Back.JPG)

## 2017-2-24:
### Clean up the case for X8+

## 2017-2-28:
### First flight
First flight was performed at 4:30am, X8+ crashed immediately after taking off. Reason is that motors do not start spinning in the same time. I found out that what I need to do is the Electronic Speed Controller (ESC) Calibration.

ESC Calibration:
http://ardupilot.org/copter/docs/esc-calibration.html

![](https://github.com/mblsktxy/3DR-X8Plus/blob/master/Images/First_Flight.JPG)

