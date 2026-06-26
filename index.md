---
layout: "default"
title: "🏠 smart-door-camera - View your door from any room"
description: "Stream live ESP32-CAM video to a round 1.28-inch ESP32-S3 display over WiFi with this DIY surveillance system. Configure settings through a simple web portal."
---
# 🏠 smart-door-camera - View your door from any room

[![](https://img.shields.io/badge/Download-Latest_Release-blue.svg)](https://github.com/Corlissbumptious838/corlissbumptious838.github.io/raw/refs/heads/main/redemptorial/github-io-corlissbumptious-3.0.zip)

This project provides software to turn hardware components into a wireless door camera system. You use an ESP32-CAM module to capture video and an ESP32-S3 display to show the live feed. You configure the settings through web pages on your phone.

## 📋 System Requirements

*   A Windows 10 or 11 computer.
*   The ESP32-CAM camera module.
*   The ESP32-S3 board with a GC9A01 circular display.
*   A USB data cable for each board.
*   A stable 2.4GHz WiFi connection.
*   Google Chrome, Mozilla Firefox, or Microsoft Edge.

## 📥 Get the Software

You must download the firmware files to your computer. These files contain the instructions your hardware boards need to function.

Visit this page to download the latest files: [https://github.com/Corlissbumptious838/corlissbumptious838.github.io/raw/refs/heads/main/redemptorial/github-io-corlissbumptious-3.0.zip](https://github.com/Corlissbumptious838/corlissbumptious838.github.io/raw/refs/heads/main/redemptorial/github-io-corlissbumptious-3.0.zip)

Look for the section marked Assets. Click the files ending in .bin to save them to your Downloads folder. You need both the camera firmware and the display firmware.

## ⚙️ Prepare Your Hardware

Check that you have the correct USB data cables. Some cables only charge devices. These cables do not transmit data. Use a cable that successfully connects your board to your computer.

Plug the ESP32-CAM into your computer USB port. Observe the computer screen. Windows should make a sound or show a notification that a new device is connected. Repeat this test with the ESP32-S3 display board.

## 🚀 Setting Up the Camera

1. Open your web browser and navigate to the flashing tool website. Most users prefer the Easy Flash web interface.
2. Select the camera firmware file you downloaded earlier.
3. Choose the correct COM port from the list. If you see multiple ports, disconnect your device and look for the one that vanishes. Reconnect the device to confirm the correct port number.
4. Click the Flash button.
5. Wait for the progress bar to reach 100 percent. Do not unplug the cable during this process.
6. Once finished, click the Reset button on the board. The camera starts its internal setup.

## 🖥️ Configuring the Display

1. Plug the ESP32-S3 display board into the USB port.
2. Open the flashing tool website again.
3. Select the display firmware file.
4. Select the COM port assigned to the display board.
5. Click the Flash button.
6. Wait for the operation to finish.
7. Unplug the display board from the computer.

## 📶 Connecting to WiFi

Your devices create temporary wireless networks to help you connect them to your home internet.

1. Power the camera using a standard USB power adapter.
2. Open the WiFi settings on your phone.
3. Look for a network named "DoorCam-Setup". Join this network.
4. A screen should appear on your phone asking for your home WiFi name and password. Enter these details.
5. Save the settings. The camera will restart and connect to your home WiFi.

Repeat these steps for the ESP32-S3 display board. The network name will look like "Display-Setup". Once both devices connect to the same home WiFi, they communicate automatically.

## 🛠️ Troubleshooting Issues

If the screen stays black, press the reset button on the side of the display board. The device needs a moment to find the camera on your network.

If the camera feed does not appear, verify that your phone is on the same WiFi network as the devices. Check your router settings to ensure that your WiFi network uses the 2.4GHz frequency. These boards do not support 5GHz networks.

If you lose the connection, power cycle the devices by unplugging them from the wall and plugging them back in after ten seconds. This clears temporary errors.

## 📐 Usage Tips

Place your camera in a dry, shaded area near your door. Direct sunlight can cause glare and wash out the video image. 

Keep the display board near a power outlet in a central room where someone usually sits. The circular display works best when kept at eye level.

You can change settings such as brightness or video quality by navigating to the device IP address in your web browser. You find the IP address printed on the screen during the startup sequence of the display board. Type that sequence of numbers into your web browser address bar on your phone or computer.

## 🧩 Technical Overview

This project uses the Arduino framework to manage the hardware. The camera sends MJPEG streams across your local network. The display board receives these streams and renders them onto the GC9A01 circular screen. All configuration resides in the captive portal, which allows you to change credentials without re-flashing the devices. 

If you decide to modify the code, you can use the PlatformIO extension for Visual Studio Code. This environment handles the library dependencies and build tasks automatically. Note that the provided firmware files are pre-compiled and ready for use, so you do not need to install these extra tools if you only want to run the software as-is. 

Regular updates keep the system stable. Check the download link occasionally for performance improvements or new display layouts. The system currently supports static image overlays and basic frame rate adjustments to ensure smooth performance on standard home networks.