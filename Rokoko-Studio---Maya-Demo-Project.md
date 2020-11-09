<h2 align="center"> Rokoko Studio - Maya Demo Project</h1>

[Rokoko Studio](https://www.rokoko.com/en/products/studio) is a powerful and intuitive software for recording, visualizing and exporting motion capture.

This Demo project let's you start up a scene with a character already set up for Rokoko Studio live streaming for you to test out and learn how the Rokoko Studio Live works. 

---

## Requirements
- Maya 2020 or higher
- Rokoko Studio 1.18.0b

## Featured in this demo project
- A charecter set up for body, finger and face data streaming from Rokoko Studio
- Virtual camera setup
- Props ready to add to your tracker inside Rokoko Studio

If you want to learn more about the basics of setting up your own character for streaming from Rokoko Studio to Motion Builder, take a look at the **Rokoko Studio Live Plugin for Unity documentation**: https://github.com/Rokoko/rokoko-studio-live-maya/wiki/Rokoko-Studio-Live-Plugin-for-Maya
 
---

Demo scene:
- Mime character with mapped face shapes and proxy HIK character, mapped to `Ryan` actor.
- A single camera nested in an empty group, mapped to `Camera-1` prop.

![](https://github.com/Rokoko/Maya-Demo-Project/raw/main/readmeImages/DemoSceneRec.gif)
![](https://github.com/Rokoko/Maya-Demo-Project/raw/main/readmeImages/DemoSceneRecProps.gif)

Gloves scene:
- Character with only hands geometry and proxy HIK character, mapped to `Ryan` actor.

---
> NOTE: Proxy character is the one which receives live stream.

# Steps to live stream gloves

## Step 1. Prepare gloves mesh

Gloves is normal character with valid skeleton. Which needs to have HIK characterization.

![](https://github.com/Rokoko/Maya-Demo-Project/raw/main/readmeImages/prepareHandsHIK.png)

Including fingers

![](https://github.com/Rokoko/Maya-Demo-Project/raw/main/readmeImages/characterizationFingers.png)

## Step 2. Follow normal hik pipeline

* Start receiver and create HIK for actor
* Map actor to newly created HIK
* Set newly created HIK as source for Gloves HIK

![](https://github.com/Rokoko/Maya-Demo-Project/raw/main/readmeImages/streamGloves.gif)

# Links
Here you can find a requirements for default T-Pose

https://help.autodesk.com/view/HUMANIK/2016/ENU/?guid=__files_GUID_85AEC0B3_AA98_4BEE_9D59_B1D5AE2782EA_htm
