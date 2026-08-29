Smart Ration Distribution System

An IoT based automatic ration distribution system made using ESP32, RFID, Telegram bot, LCD display and servo motors.

Project Overview

This project is designed to make the ration distribution process easier and more automated.

The user can use an RFID card to access the system. They can also use a Telegram bot to check their ration balance and request ration items.

The ESP32 processes the request and controls the servo motors to dispense the required amount of ration.

The admin can add new RFID cards and block existing RFID cards when needed.

Features

- ESP32 based system
- RFID based user authentication
- Telegram bot
- Check ration balance
- Request ration items
- 16x2 LCD display
- Automatic ration dispensing
- Servo motor control
- Admin can add new RFID cards
- Admin can block RFID cards
- Digital transaction records

Hardware Used

- ESP32
- RFID reader
- RFID cards
- 16x2 LCD display
- 2 SG90 servo motors
- Push button
- Breadboard
- Connecting wires
- Ration dispensing mechanism

Software Used

- Arduino IDE
- C/C++
- Telegram Bot API
- ESP32 Wi-Fi
- RFID library
- LiquidCrystal library
- Servo library

How It Works

1. The user scans their RFID card.
2. The system checks whether the RFID card is valid.
3. The user can interact with the Telegram bot.
4. The user can check their ration balance.
5. The user can request a ration item.
6. The ESP32 receives the request.
7. The LCD shows the current status.
8. The servo motor dispenses the ration.
9. The user's balance is updated.
10. The transaction is recorded.

Admin Functions

The admin can add new RFID cards to the system.

The admin can also block RFID cards when required. A blocked card cannot be used to access the system.

Security

The current version uses RFID for authentication.

As a future improvement, I plan to add two step verification using OTP.

The planned process will be:

RFID Card → OTP Verification → System Access

Project Status

The current prototype includes:

- RFID authentication
- Telegram bot
- Ration balance checking
- Ration purchase requests
- Automatic ration dispensing
- Admin RFID registration
- Admin RFID blocking

Future Improvements

- OTP based two step verification
- Mobile application
- Cloud database
- Online transaction history
- Support for multiple ration items
- Weight based ration dispensing
- Admin dashboard
- Real time monitoring
- Better security

Objective

The main goal of this project is to make ration distribution easier, faster and more automated.

I am developing this project as a student project and plan to improve it with more features in the future.

Author

Uvais Ashraf

Student Project
