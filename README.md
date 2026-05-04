# abiralsingh-_mini_project2-
this is my second  poject  
Smart Motion Detection and Alert System
📌 Overview

The Smart Motion Detection and Alert System is an IoT-based project designed to detect motion using sensors and alert users in real-time. It uses an ultrasonic sensor to monitor surroundings and triggers alerts like LED blinking and buzzer sound when motion is detected.

This project is ideal for home security, automation, and surveillance systems.

🎯 Features
🔍 Real-time motion detection
🚨 Instant alert using buzzer and LED
⚡ Fast response system
💡 Low-cost and easy to build
🔧 Beginner-friendly Arduino project
🛠️ Components Used
Arduino Uno / ESP32
Ultrasonic Sensor (HC-SR04)
Breadboard
Jumper Wires
LED
Buzzer
Resistors
Servo Motor (optional)
⚙️ Working Principle
The ultrasonic sensor continuously measures distance.
When an object enters a predefined range:
The system detects motion
LED turns ON
Buzzer starts beeping
Optional: Servo motor can rotate to scan area
🔌 Circuit Diagram

(Add your circuit image here if available)

💻 Code
#define trigPin 9
#define echoPin 10
#define led 13
#define buzzer 12

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(led, OUTPUT);
  pinMode(buzzer, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  long duration;
  int distance;

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;

  if(distance < 20) {
    digitalWrite(led, HIGH);
    digitalWrite(buzzer, HIGH);
  } else {
    digitalWrite(led, LOW);
    digitalWrite(buzzer, LOW);
  }

  delay(200);
}
🚀 Applications
🏠 Home Security Systems
🚪 Intruder Detection
🏢 Office Monitoring
🤖 Smart Automation Systems
🔮 Future Scope
📱 Mobile app notification integration
📷 Camera-based monitoring
🌐 IoT cloud connectivity
🔊 Voice alert system
📷 Project Preview



📚 Conclusion

This project demonstrates how simple hardware components can be combined to create an effective motion detection system. It helps beginners understand sensor integration, Arduino programming, and real-world applications of IoT.

👨‍💻 Author

Your Name
B.Tech CSE (AI) Student
📍 India
