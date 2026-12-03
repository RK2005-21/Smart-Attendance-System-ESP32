
#include <SPI.h>
#include <MFRC522.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <WiFi.h>
#include <time.h>

#define SS_PIN 5
#define RST_PIN 27
#define BUZZER_PIN 25

MFRC522 rfid(SS_PIN, RST_PIN);
LiquidCrystal_I2C lcd(0x27, 16, 2);

bool meenatchiPresent = false;
bool karthikaPresent = false;

const char* NTP_SERVER = "pool.ntp.org";
const long GMT_OFFSET_SEC = 19800;  // India: UTC +5:30
const int DAYLIGHT_OFFSET_SEC = 0;

void showMessage(String line1, String line2) {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print(line1);
  lcd.setCursor(0, 1);
  lcd.print(line2);
}

void beep(int duration) {
  tone(BUZZER_PIN, 1000);
  delay(duration);
  noTone(BUZZER_PIN);
}

bool getAttendanceTime(struct tm &timeinfo) {
  return getLocalTime(&timeinfo, 5000);
}

void printAttendanceTime() {
  struct tm timeinfo;

  if (getAttendanceTime(timeinfo)) {
    Serial.printf("Date: %02d-%02d-%04d\n",
                  timeinfo.tm_mday,
                  timeinfo.tm_mon + 1,
                  timeinfo.tm_year + 1900);

    Serial.printf("Time: %02d:%02d:%02d\n",
                  timeinfo.tm_hour,
                  timeinfo.tm_min,
                  timeinfo.tm_sec);
  } else {
    Serial.println("Date/Time unavailable");
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW);

  SPI.begin(18, 19, 23, SS_PIN);
  rfid.PCD_Init();

  Wire.begin(21, 22);
  lcd.init();
  lcd.backlight();

  showMessage("Connecting WiFi", "Please wait...");

  WiFi.begin("Wokwi-GUEST", "", 6);

  Serial.print("Connecting to WiFi");

  unsigned long startAttempt = millis();

  while (WiFi.status() != WL_CONNECTED &&
         millis() - startAttempt < 15000) {
    delay(250);
    Serial.print(".");
  }

  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("WiFi connected");

    configTime(GMT_OFFSET_SEC, DAYLIGHT_OFFSET_SEC,
               NTP_SERVER);

    showMessage("WiFi Connected", "Syncing time...");

    struct tm timeinfo;
    if (getLocalTime(&timeinfo, 10000)) {
      Serial.println("Time synchronized");
    } else {
      Serial.println("Time sync pending");
    }
  } else {
    Serial.println("WiFi connection failed");
  }

  showMessage("Smart Attendance", "Scan Your Card");

  Serial.println("SMART ATTENDANCE SYSTEM");
  Serial.println("Scan your RFID card...");
}

void loop() {
  if (!rfid.PICC_IsNewCardPresent()) return;
  if (!rfid.PICC_ReadCardSerial()) return;

  String uid = "";

  for (byte i = 0; i < rfid.uid.size; i++) {
    if (rfid.uid.uidByte[i] < 0x10) {
      uid += "0";
    }

    uid += String(rfid.uid.uidByte[i], HEX);

    if (i < rfid.uid.size - 1) {
      uid += " ";
    }
  }

  uid.toUpperCase();

  Serial.print("\nCard UID: ");
  Serial.println(uid);

  bool markedNow = false;
  String studentName = "";

  if (uid == "01 02 03 04") {
    studentName = "Meenatchi";

    if (!meenatchiPresent) {
      meenatchiPresent = true;
      markedNow = true;
    }
  }
  else if (uid == "11 22 33 44") {
    studentName = "Karthika";

    if (!karthikaPresent) {
      karthikaPresent = true;
      markedNow = true;
    }
  }

  if (studentName != "") {
    Serial.print("Student: ");
    Serial.println(studentName);

    if (markedNow) {
      Serial.println("Attendance Marked!");

      printAttendanceTime();

      showMessage(studentName, "Attendance Done");
      beep(200);
    } else {
      Serial.println("Already Marked!");

      showMessage(studentName, "Already Marked");
      beep(500);
    }
  } else {
    Serial.println("Unknown Student!");
    Serial.println("Invalid Card!");

    showMessage("Invalid Card", "Access Denied");
    beep(800);
  }

  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();

  delay(1500);
  showMessage("Smart Attendance", "Scan Your Card");
}
