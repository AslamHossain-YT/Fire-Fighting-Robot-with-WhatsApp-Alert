# Fire-Fighting-Robot-with-WhatsApp-Alert

ESP32 fire fighting robot that detects fire with flame sensors, drives toward it, sprays water with a pump and servo, and sends a WhatsApp alert.

Video: https://www.youtube.com/watch?v=G9ymN5WgMB4

## Folders
- `Fire_Fighter_WhatsApp_Alert/` – main robot code
- `Motor_Test_Code/` – test the motors and wiring first

## Before uploading
Open `Fire_Fighter_WhatsApp_Alert.ino` and fill in:
- `ssid` and `password` – your WiFi name and password
- `phoneNumber` – your WhatsApp number with country code
- `apiKey` – your CallMeBot API key (get it from https://www.callmebot.com/blog/free-api-whatsapp-messages/)
