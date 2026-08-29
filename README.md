# Smart Ration Distribution System

An IoT-based automatic ration distribution system designed to make ration distribution faster, more transparent, and easier to manage.

## 🚀 Project Overview

The Smart Ration Distribution System uses an ESP32 microcontroller, RFID authentication, Telegram bot, LCD display, and servo motors to automate ration distribution.

Users can authenticate using an RFID card, check their available ration balance, and request ration items through the Telegram bot. The system processes the request and controls servo motors to dispense the required quantity.

An administrator can register new RFID cards and block existing cards when required.

## ✨ Features

- ESP32-based control system
- RFID-based user authentication
- Telegram bot interface
- User balance checking
- Ration purchase requests
- 16×2 LCD display
- Automatic ration dispensing
- Servo motor control
- Admin-controlled RFID registration
- Admin-controlled RFID card blocking
- Digital transaction handling
- Reduced manual intervention

## 🛠️ Hardware

- ESP32
- RFID reader
- RFID cards/tags
- 16×2 LCD display
- SG90 servo motors ×2
- Push button
- Breadboard
- Connecting wires
- Ration dispensing mechanism

## 💻 Software

- Arduino IDE
- C/C++
- Telegram Bot API
- ESP32 Wi-Fi
- RFID library
- LiquidCrystal library
- Servo motor control

## 🔄 System Workflow

1. User authenticates using an RFID card.
2. The system verifies the RFID card.
3. The user can interact with the Telegram bot.
4. The user checks their available ration balance.
5. The user requests a ration item.
6. The ESP32 receives and processes the request.
7. The LCD displays the system status.
8. Servo motors operate the dispensing mechanism.
9. The user's available balance is updated.
10. The transaction is recorded digitally.

## 👨‍💼 Admin Functions

The administrator can:

- Register new RFID cards
- Manage registered users
- Block RFID cards
- Control access to the system

## 🔐 Security

The current prototype uses RFID-based authentication and administrator-controlled card management.

Blocked RFID cards cannot be used to access the system.

### Planned Security Upgrade

A future version will implement **Two-Step Verification using OTP** to provide an additional layer of authentication.

The planned authentication flow is:

**RFID Card → OTP Verification → System Access**

## 🎯 Objective

The main objective is to create a low-cost automated ration distribution system that can improve efficiency, reduce manual errors, and provide a more transparent distribution process.

The system aims to reduce manual intervention while maintaining controlled and authenticated access to ration distribution.

## 🔮 Future Improvements

- Two-Step Verification using OTP
- Mobile application
- Cloud database
- Online transaction history
- Multiple ration items
- Weight-based dispensing
- Admin dashboard
- Real-time monitoring
- Improved security and authentication
- Remote system monitoring

## 📌 Project Status

**Current Prototype**

The current prototype supports:

- RFID authentication
- Telegram-based interaction
- Ration balance checking
- Ration purchase requests
- Automatic dispensing using servo motors
- Admin RFID registration
- Admin RFID blocking

**Planned:**

- OTP-based Two-Step Verification
- Cloud-based data management
- Mobile application
- Advanced monitoring and analytics

## 👨‍💻 Author

**Uvais Ashraf**

Student Project
