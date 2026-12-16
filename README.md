# Tron-board

<img width="1920" height="1080" alt="BetterFinalRenderSplitKeyboard" src="https://github.com/user-attachments/assets/1bdfa7d0-0e99-4a18-b29f-7305d1449e38" />

This is a 42-Key SplitKeyboard powered by a XIAO-nRF52840-SMD. It has 42 Kailh Choc V1 tactile clicky switches, 42 Neopixel SK6812 MINI-E RGB lights, a removable LiPO battery (3.7V 301230) and uses ZMK firmware.

The name and color theme was inspired by the latest Tron movie : Tron Ares
The layout is the Corne 42 Key ergonomic keyboard

This is my very first keyboard project I made for the Half-Life YSWS by HackClub!

## Features:
- Custom programmable keys
- 42 RGB lights to look and feel like a streamer!
- 42 Tactile Clicky switches again to look and feel like a streamer!
- A physical power switch to conserve battery while travelling
- A custom case to conceal the raw PCB

## CAD MODEL:

So the 2 keyboards fit inside their own case held together by 4 M2 2.2mm screws each
Each half has 2 pieces, 1 tray and 1 cover. The tray has a holder for the LiPO battery and stores the PCB inside of it, and the cover just covers the PCB so the keyboard looks nice and polished!

<img width="1741" height="992" alt="image" src="https://github.com/user-attachments/assets/e936eafa-e858-4c62-a0b4-631f0d973a06" />

Originally made in Autodesk Fusion, however due to performance reasons with my device, I switched to Onshape. It worked just as fine. Final render was made in Blender.

If you want to see the project in Onshape,  here is the [link](https://cad.onshape.com/documents/870f6e3904e1644e4eaace78/w/99e31ba0c7ff4060f19f18c1/e/a80d9c7debd575203fc2e7bb?renderMode=0&uiState=6b21fa664ed7dc97d6013ab7)

# PCB:

Schematics and PCB were made in KiCad 10.0

<img width="1581" height="648" alt="image" src="https://github.com/user-attachments/assets/8f028cca-8647-4da7-a953-8d5eddcd0593" />

**Left Side**

<img width="1248" height="861" alt="image" src="https://github.com/user-attachments/assets/cbf15c86-6f47-4a62-a74d-5ccc05be682a" />

**Right Side**

<img width="1255" height="865" alt="image" src="https://github.com/user-attachments/assets/96e1c1b5-43d1-45e4-a28a-26d8d7a30366" />

# Firmware Overview

The firmware I will use is ZMK firmware. I installed the Cli and adjusted the default code to adjust to my pin layout. One small mishap I realised was that in the schematics I used a 5x4 button layout but in the PCB design process I wanted it to be a Corne themed keyboard, so I unknowingly changed it without realising the repercussions in the future. In the end, it wasn't that big of a deal, just remapped the layout and key functionality.

# BOM:







