---
title: "my_keeb_v2"
author: "Hakan"
description: "It will be a split keyboard"
created_at: "2026-10-12"
---
# October 12: Designed the PCB layout, and also put into place most of the things

I spend some hours designing the layout. I also finished the schematics, and the I put everyting into place. 

here are some photos: ![alt text](images/image.png) ![alt text](images/image-1.png)

I tracked everything with lapse, it was my first time using lapse, and it is nice to see eveything you did.
I also had some problem with kicad. I use kicad before but I recently swtiched to ARCH, and had some problem, but I ended up fixing it with the help of claude code. And then I imported the config from my old system.
**Total time spent: Almost 3.5 hours**

# October 25: I Finished wiring everything and also made the PCB outline

I have spent around 3 hours wiring everything. I also changed the battery footprint for a battery connector since I thought that a conector would be much better than soldering the battery cell to the PCB directly. 
Here are some photos of the process: ![alt text](images/image-2.png) ![alt text](images/image-3.png)
**Total time spent: 3 hours**

# October 30: I made some general progress. 

I changed some things on the PCB, added a receiver for the wireless connection. And I started the case design in freecad. But I have never used freecad before, and it was really had for me to get used to it. I have spent around 2 hours trying to figure out how to use freecad, and I still couldnt. I thought about switching to fusion but I ended up continuing with freecad. Since I wanted to end up learning it since there is no fusion in linux. 
Here are some photos of the process: ![alt text](images/image-4.png) ![alt text](images/image-5.png) ![alt text](images/image-6.png)
**Total time spent: 1 hour and 45 minutes**

# November 1: I starting getting used to freecad.

I have made some progress. But more importantly I got used to freecad what made me be much faster in the following sessions.
Here are some photos of the process: ![alt text](images/image-7.png) ![alt text](images/image-8.png) ![alt text](images/image-9.png) ![alt text](images/image-10.png)
**Total time spent: 1 hour and 30 minutes**

# November 2: I have made major progress in the case design.

It is near begin complete. But there where some important design changes. I made the keyboard compatible with both V1 and V2 choc switches using a custom footprint. I had to reroute some wires in the pcb to make it compatible with both switches. I also decided to add a nice!view screen. I have investigated a bit and they fit really well what I need. They are fast and they dont are similar to e-ink displays. I have added the display to the schematics and the PCB. The PCB is fully routed, I added some more mountholes for having something to cover the screen and microcontroller.

Here are some photos of the process: 
![alt text](images/image-11.png) 
![alt text](images/image-12.png) 
![alt text](images/image-13.png) 
![alt text](images/image-14.png)
**Total time spent: 4 hours**

# November 7: I have made some changes on the design

I have decided to add knobs to the design since they are usefull and they are cool. I have changed the battery possitions to be able to fit it and, and also updated the model in freecad. 

Here are some photos: 
![alt text](images/image-15.png) 
![alt text](images/image-16.png)
**Total time spent: 2 hours**
# November 8: I had to change a lot of things

While I was designing the case I noticed that my layout was wrong. And that I had not followed my original layout in the PCB, so I had to change that, I basically moved eveything and rerouted all the things that had conflicts. Now the PCB matches the actual layout. I have also decided to move the battery connector to the backside of the PCB, because I noticed that I wouldnt be able to connect the battery connector in the previous spot because of the rotory encoder. After that I updated my design in freecad with the new PCB

Here are some photos of the process: 
![alt text](images/image-17.png)
**Total time spent: 2 hours**

# November 9: I have made some progress

I added 3D models to the kicad PCB, so I could see how the final keyboar will look like. And I kept designing the case. 

Here are some photos of the process:
![alt text](images/image-18.png)
**Total time spent: 1.5 hours**
# November 11: I have made a lot of progress

I have made a lot of progress, I have added a plate for both halves. added rounded corners to it. I have also added a cover for the microcontoller and the knob. The case if finally complete.

Here are some photos:
![alt text](images/image-19.png) 
![alt text](images/image-20.png)
**Total time spent: 5 hours**
# November 20: I have started and finished the case of the dongle.

I spend the day designing the case of the dongle. And finished it. 

Here are some photos: 
![alt text](images/image-21.png) 
![alt text](images/image-22.png) 
![alt text](images/image-23.png)
**Total time spent: 3.5 hours**

# November 21,22,23 I have decided to change some stuff

I decided to change some stuff in the design of the case because it didnt felt quite right. And I have spend the following days changing it. I forgot to make screenshots in the process, but here is the final result ![alt text](images/image-24.png) 
I have also decided to get a shorter rotory encoder.
**Total time spent: 6.5 hours**

# December 5: I have finished the BOM and started the code 

I have spend countless hours trying to find the components that I needed for a reasonable price. Most of them had customs, and hack club doenst pay for those so I had to search a lot more. But I ended up finding everything for a reasonable price.
I starting setting up hackatime on this pc. And accidentally uploaded around 780 claude sessions to hackatime. Besides that. I decided to use ZMK since it is well known for split keyboards and it suited we well. ![alt text](images/image-25.png) I started reading the documentation since I neither coded a keyboard nor used ZMK before. ![alt text](images/image-26.png). I ended up coding some of the layout while reading the docs.
**Total time spent: 4 hours**

# December 6: I kept writing the code.

I have finished the layout and started the config. I have been searching for different layouts online but ended up creating my own since none of them suited me. ![alt text](images/image-27.png)![alt text](images/image-28.png)
**Total time spent: 4 hours**

# December 10: I have finished everything

I have finished the code of the keyboard. I have added the export files. I made a README.md and filled it with the information about the keyboard. ![alt text](images/image-29.png)
I have also cleaned up the BOM. ![alt text](images/image-30.png). I have basically finished everything and it is ready to be submitted. 
**Total time spent: 1.5 hours**