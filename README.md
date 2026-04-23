# embedded
object detection
#include <Servo.h>

const int trig = 12;
const int echo = 11;
const int leftFrwrd = 7;
const int leftBack = 6;
const int rightFrwrd = 5;
const int rightBack = 4;
const int buzzer = 9;
const int servoPin = 3;
const int pirPin = A0;  // IR/PIR sensor connected

Servo scanServo;

int duration = 0;
int distance = 0;
int motionDetected = 0;

void setup() {
  pinMode(trig , OUTPUT);
  pinMode(echo , INPUT);
  pinMode(leftFrwrd , OUTPUT);
  pinMode(leftBack , OUTPUT);
  pinMode(rightFrwrd , OUTPUT);
  pinMode(rightBack , OUTPUT);
  pinMode(buzzer , OUTPUT);
  pinMode(pirPin, INPUT);

  scanServo.attach(servoPin);
  Serial.begin(9600);
}

int getDistance() {
  digitalWrite(trig, LOW);
  delayMicroseconds(2);
  digitalWrite(trig, HIGH);
  delayMicroseconds(10);
  digitalWrite(trig, LOW);
  
  duration = pulseIn(echo, HIGH);
  return (duration * 0.034 / 2);
}

void moveForward() {
  digitalWrite(leftFrwrd, HIGH);
  digitalWrite(leftBack, LOW);
  digitalWrite(rightFrwrd, HIGH);
  digitalWrite(rightBack, LOW);
}

void turnAround() {
  digitalWrite(leftFrwrd, LOW);
  digitalWrite(leftBack, HIGH);
  digitalWrite(rightFrwrd, HIGH);
  digitalWrite(rightBack, LOW);
}

void stopMotors() {
  digitalWrite(leftFrwrd, LOW);
  digitalWrite(leftBack, LOW);
  digitalWrite(rightFrwrd, LOW);
  digitalWrite(rightBack, LOW);
}

void loop() {
  int minDistance = 1000;
  int pirAt90 = 0;

  // Scan surroundings
  for (int angle = 60; angle <= 120; angle += 15) {
    scanServo.write(angle);
    delay(300);
    int d = getDistance();

    Serial.print("Angle ");
    Serial.print(angle);
    Serial.print(" = ");
    Serial.print(d);
    Serial.println(" cm");

    // Store minimum distance
    if (d < minDistance) {
      minDistance = d;
    }

    // At 90 degrees, check PIR
    if (angle == 90) {
      pirAt90 = digitalRead(pirPin);
    }
  }

  // Handle buzzer logic
  if (minDistance < 50 || pirAt90 == HIGH) {
    digitalWrite(buzzer, HIGH);
  } else {
    digitalWrite(buzzer, LOW);
  }

  // Obstacle avoidance
  if (minDistance < 20) {
    Serial.println("Obstacle too close! Turning around...");
    turnAround();
    delay(500);
    stopMotors();
    delay(300);
  } else {
    moveForward();
  }

  delay(200);
}
