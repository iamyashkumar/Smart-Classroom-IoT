#include <WiFi.h>
#include <DHT.h>
#include <Wire.h>
#include "MAX30105.h"
#include "heartRate.h"

// ---------------- WIFI ----------------
const char* ssid = "One Plus 6T";
const char* password = "12345678";


#define PIR_PIN 13
#define RELAY_PIN 26
#define BUZZER_PIN 25
#define LED_GREEN 33
#define LED_RED 32
#define DHT_PIN 4


#define DHTTYPE DHT11
DHT dht(DHT_PIN, DHTTYPE);


MAX30105 particleSensor;

long lastBeat = 0;
float beatsPerMinute;
int beatAvg;

bool motionDetected = false;

void setup() {
  Serial.begin(115200);

  pinMode(PIR_PIN, INPUT);
  pinMode(RELAY_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(LED_GREEN, OUTPUT);
  pinMode(LED_RED, OUTPUT);

  digitalWrite(RELAY_PIN, LOW);

  dht.begin();


  WiFi.begin(ssid, password);
  Serial.print("Connecting WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConnected!");

  // -------- MAX30102 Setup --------
  if (!particleSensor.begin(Wire, I2C_SPEED_FAST)) {
    Serial.println("MAX30102 not found!");
    while (1);
  }

  particleSensor.setup();
  particleSensor.setPulseAmplitudeRed(0x0A);
  particleSensor.setPulseAmplitudeGreen(0);
}

void loop() {

  // ---------- PIR SENSOR ----------
  motionDetected = digitalRead(PIR_PIN);

  if (motionDetected) {
    Serial.println("Motion Detected!");
    digitalWrite(RELAY_PIN, HIGH);   // Turn ON light/fan
    digitalWrite(LED_GREEN, HIGH);
  } else {
    Serial.println("No Motion");
    digitalWrite(RELAY_PIN, LOW);    // Turn OFF
    digitalWrite(LED_GREEN, LOW);
  }

  // ---------- DHT SENSOR ----------
  float temp = dht.readTemperature();
  float hum = dht.readHumidity();

  Serial.print("Temp: ");
  Serial.print(temp);
  Serial.print(" °C  Humidity: ");
  Serial.println(hum);

  // ---------- HEART RATE ----------
  long irValue = particleSensor.getIR();

  if (checkForBeat(irValue) == true) {
    long delta = millis() - lastBeat;
    lastBeat = millis();

    beatsPerMinute = 60 / (delta / 1000.0);
    beatAvg = (beatAvg + beatsPerMinute) / 2;

    Serial.print("BPM: ");
    Serial.println(beatsPerMinute);
  }

  // ---------- HEALTH ALERT ----------
  if (beatsPerMinute > 110 || temp > 35) {
    Serial.println("⚠️ ALERT: High Stress / Temp!");
    digitalWrite(BUZZER_PIN, HIGH);
    digitalWrite(LED_RED, HIGH);
  } else {
    digitalWrite(BUZZER_PIN, LOW);
    digitalWrite(LED_RED, LOW);
  }

  if (!motionDetected && temp < 30) {
    digitalWrite(RELAY_PIN, LOW); 
  }

  Serial.println("Sending Data to Cloud...");
  Serial.print("Motion: ");
  Serial.println(motionDetected);
  Serial.print("BPM Avg: ");
  Serial.println(beatAvg);

  Serial.println("------------------------");

  delay(2000);
}