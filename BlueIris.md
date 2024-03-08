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
* Payload - `{ "type": "&TYPE", "trigger": "ON" }`
* for On reset do the same with payload: `{ "type": "&TYPE", "trigger": "OFF" }`

The alert should be sent for the profile you would like it to trigger.

![bi-motion-alerts](https://github.com/e1z0/AnotherRTSP/assets/7213361/b8f9df4c-e987-466d-b909-0fdc55cd0f89)

![bi-alerts-list](https://github.com/e1z0/AnotherRTSP/assets/7213361/9fc250e7-c1bc-4aac-87dc-ad024febc51c)

![Screenshot_8](https://github.com/e1z0/AnotherRTSP/assets/7213361/9b9bf9ae-8cb7-4852-93b4-919937a96ba1)

## Watchdog (Connectivity)

Camera settings -> Watchdog
in the action's section click on On loss of signal,
then in the popup window, create new (or modify) alert for MQTT with the following settings:

* Topic - `BlueIris/CameraName/Conn`
* Payload - `{ "type": "Connectivity", "trigger": "OFF" }`
* for On signal restoration do the same with payload: `{ "type": "Connectivity", "trigger": "ON" }`

The alert should be sent for the profile you would like it to trigger

![bi-watchdog-alerts](https://github.com/e1z0/AnotherRTSP/assets/7213361/3b9c5561-6f0e-44a2-a12e-c2d4ca5bda28)

# AnotherRTSP Setup

Right click on any of active cameras on the AnotherRTSP program, select menu settings > MQTT > edit alerts, press new and put the data on

![Screenshot_10](https://github.com/e1z0/AnotherRTSP/assets/7213361/0be3b4e1-505a-4470-a90b-eee7f7a1855d)

You can set any behavior you want. As of writing, only 'LED' and 'Log message' behaviors are working. Others are in the works..
