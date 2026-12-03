# Christmas at the Bell 2026

## Project MiniSkidi

This is largely based upon the MiniSkidi project by Professor Boots, and it is the only one of his designs that fits in the Christmas boxes I had.

## Links

- **Project home:** <https://professorboots.com/>
- **3D print files (master, plus many mods and upgrades):** <https://www.printables.com/model/721244-3d-printed-rc-skidsteer-v30>
- **Original author's code:** <https://github.com/ProfBoots/MiniSkidi-V3.0>
- **Code used in this build:** <https://github.com/chrisdbrown3839/Miniskidi/tree/main/Miniskidi-Code>

## Batteries

The batteries are rechargeable and use a micro USB 2.0 cable.

## Warnings

> [!WARNING]
> **This means you Tony!!!!!** When you power on the unit, the servos on the bucket will open and go to their startup position... **rapidly!!!!**

> [!WARNING]
> There are **no limit switches** in this design, so use the controller in very short bursts or the plastic gears will get shredded. This is why I have included a bag of spares.

## Operating Instructions

1. Open the cab (rotate it up) and slide the switch over.
2. Each of the Skidis has a personalised Access Point with **no password**, so beware of Dave!!! Look for your name and connect.
3. Browse to **<http://192.168.4.1>**
4. You will get a driving GUI. Again, be gentle - small movements.

## PS3 Controller Mod

If you have an old PS3 controller, there is a mod you can make to the Arduino code on the author's site: <https://github.com/ProfBoots/MiniSkidi-V3.0>. The code is good, but you may need to link some more recent libraries.

## Arduino Setup

The ESP32 microcontrollers need the **Arduino ESP32 Boards** package adding via the Arduino Board Manager.

Make sure you have installed these libraries (or newer versions):

| Library | Version |
| --- | --- |
| ESP32Servo | 3.2.1 |
| ESP Async WebServer | 3.12.1 |
| FS | 3.3.11 |
| Async TCP | 3.5.0 |
| WiFi | 3.3.11 |
| Networking | 3.3.11 |
| Hash | 3.3.11 |

The web based controller uses **192.168.4.1**.

## Code

The code used is here: <https://github.com/chrisdbrown3839/Miniskidi/tree/main/Miniskidi-Code>

Scan to open:

<img src="miniskidi-code-qr.png" alt="QR code linking to the Miniskidi-Code folder on GitHub" width="200">

## Problems?

Any problems, email me: [chris.brown@colnside.com](mailto:chris.brown@colnside.com)
