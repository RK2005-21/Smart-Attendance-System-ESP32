
# Smart Attendance System using RFID and ESP32

## Project Overview
A Smart Attendance System developed using ESP32
and RFID technology to identify registered users
and record their attendance.

## Components Used
- ESP32 Development Board
- MFRC522 RFID Reader
- I2C LCD Display (16x2)
- Buzzer
- RFID Cards

## Technologies
- Embedded C / Arduino Programming
- ESP32
- SPI Communication
- I2C Communication
- Wokwi Simulation

## Features
- RFID-based user identification
- Automatic attendance marking
- Date and time recording
- Duplicate attendance prevention
- LCD-based user feedback
- Buzzer notification

## Working Principle
1. The RFID reader detects an RFID card.
2. ESP32 reads the card UID.
3. The UID is compared with registered users.
4. Attendance is recorded for recognized users.
5. Date and time are included in the attendance record.
6. The system prevents duplicate attendance entries.

## Simulation
https://wokwi.com/projects/478592210806587393

## Project Status
Simulation and functional testing completed.
## Project Circuit Diagram

![Smart Attendance System Circuit](circuit-diagram.png)
