# Blue Iris MQTT Based notification on object detection

This article will guide you through MQTT integration and event setup. It will help you set up Blue Iris to use an MQTT server for event notifications on object detection and then set up AnotherRTSP for alert notifications and other behaviors.

# BlueIris 
Assuming you are already using the MQTT server on the network. If not read the page about the [[mqtt server]].

In the Blue Iris Options panel, on the Digital IO and IoT tab under MQTT, select "Configure..." and enter the host and port of the MQTT server, and username/password if needed.

![Screenshot_11](https://github.com/e1z0/AnotherRTSP/assets/7213361/30fc26b7-9c74-42f9-863f-482e769dac79)

## Event triggers

For each camera you wish to monitor, select "Camera properties..." and on the Alerts tab, check "Post to a web address or MQTT server" and then select "Configure...".

Binary sensors for motion, external, DIO, audio and watchdog (connectivity) per camera, In order to configure it in BlueIris you will need to go to:

Motion / External / DIO
Camera settings -> Alerts: Fire when: This camera is triggered

Motion zones must be checked. At least 1 zone must be checked (A-H) with Any selected in the camera's drop-down OR All selected in the camera's drop-down

Action section: Click on On alert, in the popup window, create new (or modify) alert for MQTT with the following settings:

* Topic - `BlueIris/CameraName/Status`
* Payload - `1`
* for On reset do the same with payload: `0`

The alert should be sent for the profile you would like it to trigger.

![bi-motion-alerts](https://github.com/e1z0/AnotherRTSP/assets/7213361/b8f9df4c-e987-466d-b909-0fdc55cd0f89)

![Screenshot_14](https://github.com/e1z0/AnotherRTSP/assets/7213361/b49b3f37-b036-4fb9-a0d5-d7c3d5807afe)

![Screenshot_15](https://github.com/e1z0/AnotherRTSP/assets/7213361/aca287ce-de82-4654-addd-863e3fb53284)

## Watchdog (Connectivity)



Camera settings -> Watchdog
in the action's section click on On loss of signal,
then in the popup window, create new (or modify) alert for MQTT with the following settings:

* Topic - `BlueIris/CameraName/Conn`
* Payload - `0`
* for On signal restoration do the same with payload: `1`

The alert should be sent for the profile you would like it to trigger

![bi-watchdog-alerts](https://github.com/e1z0/AnotherRTSP/assets/7213361/3b9c5561-6f0e-44a2-a12e-c2d4ca5bda28)

# AnotherRTSP Setup

Right click on any of active cameras on the AnotherRTSP program, select menu settings > MQTT > edit alerts, press new and put the data on


![Screenshot_17](https://github.com/e1z0/AnotherRTSP/assets/7213361/287728e1-11fa-4136-80a3-658eda4ba0af)


You can set any behavior you want. As of writing, only 'LED', 'Log message' and Toast behaviors are working. Others are in the works..
