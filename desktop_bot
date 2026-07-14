/*
  DeskBuddy - tinkrwave Channel Edition v5
  ESP32-C3 + 0.96" yellow/blue SSD1306 OLED + TTP223 touch sensor
  + MPU6050 accelerometer + passive piezo buzzer

  Display zones (standard yellow/blue 128x64 panel):
    y 0-15   -> yellow strip  (labels/taglines)
    y 16-63  -> blue body     (main content)

  Touch cycles through screens:
    LOGO -> TIME -> WEATHER -> 5 face expressions -> SUB COUNT -> SUBSCRIBE -> loop

  No touch/motion for SLEEP_TIMEOUT -> screen dims and shows a sleeping face.
  Touch OR a strong tilt/shake wakes it back up with an eyes-opening animation.

  Animations:
    - boot sequence   : eyes open + wordmark slides in (once, on power-up)
    - wake sequence   : eyes open + "HELLO THERE!" (on waking from sleep)
    - screen wipe     : curtain-style transition every time you touch to change screens
    - idle blink      : natural random blinking on every expression screen
    - idle glance     : occasional quick side-glance so idle screens don't feel frozen
    - tilt drift      : pupils follow the accelerometer's tilt reading
    - motion reactions: quick tilt/flip -> Surprised; shake -> Dizzy (spiral eyes)

  Sound (passive piezo on SPEAKER_PIN):
    - boot chime, per-screen sound on every touch (happy/wink/surprised/love/
      subscribe fanfare all differ, everything else gets a short blip),
      sleep/wake tones, dizzy siren on shake, beep on sudden tilt

  Libraries needed (Library Manager):
    - Adafruit GFX Library
    - Adafruit SSD1306
    - ArduinoJson (by Benoit Blanchon)
    - Adafruit MPU6050 (pulls in Adafruit Unified Sensor + BusIO automatically)

  Wiring:
    OLED    SDA -> GPIO8      TOUCH OUT   -> GPIO3
    OLED    SCL -> GPIO9      MPU6050 SDA -> GPIO8 (shared bus)
    VCC -> 3.3V, GND -> GND (all modules) MPU6050 SCL -> GPIO9 (shared bus)
    MPU6050 AD0 -> leave unconnected (address 0x68, no clash with OLED's 0x3C)
    Piezo buzzer + -> GPIO4   Piezo buzzer - -> GND

  ---- FILL THESE IN BEFORE FLASHING ----
*/

const char* WIFI_SSID     = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIIF_PASSWORD";
const char* OWM_API_KEY   = "OPEN_WEATHER_API";
const char* CITY_NAME     = "YOUR_CITY_NAME";
const char* COUNTRY_CODE  = "YOUR_COUNTRY_CODE(eg: for Nepal NP)";

// Optional: live subscriber counter (YouTube Data API v3)
// Leave YOUTUBE_API_KEY blank ("") to skip this screen entirely.
const char* YOUTUBE_API_KEY    = "";
const char* YOUTUBE_CHANNEL_ID = "";
/* ---------------------------------------- */

#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <time.h>

#define SDA_PIN     8
#define SCL_PIN     9
#define TOUCH_PIN   20
#define SPEAKER_PIN 4

#define SCREEN_W    128
#define SCREEN_H    64
#define OLED_ADDR   0x3C
#define YELLOW_ZONE_H 16   // top strip height on yellow/blue panels

Adafruit_SSD1306 display(SCREEN_W, SCREEN_H, &Wire, -1);
Adafruit_MPU6050 mpu;
bool mpuReady = false;

// ---- tinkrwave robot icon (36x36), generated from channel logo ----
#define LOGO_ICON_WIDTH  36
#define LOGO_ICON_HEIGHT 36
const unsigned char PROGMEM logoIcon[] = {
0x7F, 0xFF, 0xFF, 0xFF, 0xE0, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0xC0, 0x00,
  0x60, 0x00, 0x30, 0xC0, 0x00, 0x60, 0x00, 0x30, 0xC0, 0x00, 0x60, 0x00,
  0x30, 0xC0, 0x00, 0x60, 0x00, 0x30, 0xC0, 0x1E, 0x60, 0x00, 0x30, 0xC0,
  0x33, 0xC0, 0x00, 0x30, 0xC0, 0x21, 0xC0, 0x00, 0x30, 0xC0, 0x20, 0x00,
  0x00, 0x30, 0xC0, 0x20, 0x80, 0xF8, 0x30, 0xC0, 0x33, 0xC1, 0x88, 0x30,
  0xC0, 0x1E, 0x61, 0x0C, 0x30, 0xC0, 0x00, 0x61, 0x04, 0x30, 0xC0, 0x00,
  0x61, 0x8C, 0x30, 0xC0, 0x00, 0x60, 0x98, 0x30, 0xC0, 0x00, 0x60, 0xD8,
  0x30, 0xFE, 0x0F, 0xFF, 0x9F, 0xF0, 0xFF, 0x3F, 0xFF, 0x0F, 0xF0, 0xC1,
  0xB0, 0x60, 0x00, 0x30, 0xC1, 0xB0, 0x60, 0x00, 0x30, 0xC3, 0x18, 0x60,
  0x00, 0x30, 0xC2, 0x08, 0x60, 0x00, 0x30, 0xC2, 0x18, 0x67, 0x80, 0x30,
  0xC3, 0x18, 0x7D, 0xC0, 0x30, 0xC1, 0xF0, 0x38, 0x40, 0x30, 0xC0, 0x00,
  0x00, 0x40, 0x30, 0xC0, 0x00, 0x30, 0x40, 0x30, 0xC0, 0x00, 0x7C, 0xC0,
  0x30, 0xC0, 0x00, 0x67, 0x80, 0x30, 0xC0, 0x00, 0x60, 0x00, 0x30, 0xC0,
  0x00, 0x60, 0x00, 0x30, 0xC0, 0x00, 0x60, 0x00, 0x30, 0xC0, 0x00, 0x60,
  0x00, 0x30, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0x7F, 0xFF, 0xFF, 0xFF, 0xE0,
};

// ---- QR code linking to the channel (PLACEHOLDER URL - confirm and regenerate if different) ----
// Encodes: https://youtube.com/@tinkrwave
#define QR_WIDTH  44
#define QR_HEIGHT 44
const unsigned char PROGMEM qrCode[] = {
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x3F, 0xF9, 0x38, 0xC1, 0xFF, 0xC0, 0x20, 0x18, 0x36, 0x09, 0x80, 0x40,
  0x20, 0x18, 0x36, 0x09, 0x80, 0x40, 0x27, 0xD8, 0xFF, 0xC9, 0xBE, 0x40,
  0x27, 0xD8, 0xFF, 0xC9, 0xBE, 0x40, 0x27, 0xD8, 0xC1, 0x09, 0xBE, 0x40,
  0x27, 0xD8, 0xC1, 0xC9, 0xBE, 0x40, 0x27, 0xD8, 0xC1, 0xC9, 0xBE, 0x40,
  0x20, 0x18, 0x38, 0xC9, 0x80, 0x40, 0x3F, 0xF9, 0x36, 0xC9, 0xFF, 0xC0,
  0x3F, 0xF9, 0x36, 0xC9, 0xFF, 0xC0, 0x00, 0x01, 0x3F, 0x38, 0x00, 0x00,
  0x00, 0x01, 0x3F, 0x38, 0x00, 0x00, 0x39, 0xD8, 0x0E, 0x09, 0x80, 0x40,
  0x3E, 0xE0, 0x39, 0xF8, 0x7F, 0x80, 0x3E, 0xE0, 0x39, 0xF8, 0x7F, 0x80,
  0x19, 0x39, 0x09, 0x38, 0x78, 0x40, 0x19, 0x39, 0x09, 0x38, 0x78, 0x40,
  0x06, 0x27, 0x3E, 0xC0, 0x3F, 0xC0, 0x26, 0x19, 0xFF, 0x39, 0x80, 0x40,
  0x26, 0x19, 0xFF, 0x39, 0x80, 0x40, 0x21, 0xE1, 0x09, 0xFE, 0x31, 0x80,
  0x38, 0x3E, 0x01, 0x3F, 0xBF, 0xC0, 0x38, 0x3E, 0x01, 0x3F, 0xBF, 0xC0,
  0x20, 0xC6, 0x30, 0xFF, 0xCE, 0x40, 0x20, 0xC6, 0x30, 0xFF, 0xCE, 0x40,
  0x27, 0xFE, 0x36, 0x3F, 0xF7, 0x80, 0x00, 0x01, 0x39, 0x08, 0x37, 0x80,
  0x00, 0x01, 0x39, 0x08, 0x37, 0x80, 0x3F, 0xF8, 0x39, 0x09, 0xB0, 0x40,
  0x3F, 0xF8, 0x39, 0x09, 0xB0, 0x40, 0x20, 0x18, 0x07, 0x38, 0x30, 0x40,
  0x27, 0xD9, 0xCE, 0xFF, 0xF0, 0x40, 0x27, 0xD9, 0xCE, 0xFF, 0xF0, 0x40,
  0x27, 0xD9, 0x39, 0xFF, 0x80, 0x00, 0x27, 0xD8, 0xFE, 0xC0, 0x3F, 0xC0,
  0x27, 0xD8, 0xFE, 0xC0, 0x3F, 0xC0, 0x20, 0x19, 0xF0, 0xF1, 0xF7, 0xC0,
  0x20, 0x19, 0xF0, 0xF1, 0xF7, 0xC0, 0x3F, 0xF9, 0xC6, 0x0F, 0x88, 0x40,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
};
enum Screen {
  SCR_LOGO, SCR_TIME, SCR_WEATHER,
  SCR_EXPR_NEUTRAL, SCR_EXPR_HAPPY, SCR_EXPR_WINK, SCR_EXPR_SURPRISED, SCR_EXPR_LOVE,
  SCR_SUBCOUNT, SCR_SUBSCRIBE
};
const Screen screenOrder[] = {
  SCR_LOGO, SCR_TIME, SCR_WEATHER,
  SCR_EXPR_NEUTRAL, SCR_EXPR_HAPPY, SCR_EXPR_WINK, SCR_EXPR_SURPRISED, SCR_EXPR_LOVE,
  SCR_SUBCOUNT, SCR_SUBSCRIBE
};
const int NUM_SCREENS = sizeof(screenOrder) / sizeof(screenOrder[0]);
int screenIndex = 0;
Screen currentScreen = SCR_LOGO;

bool isSleeping = false;
unsigned long lastActivity = 0;
const unsigned long SLEEP_TIMEOUT = 25000; // 25s idle -> sleep

// touch debounce
bool lastTouchReading = LOW;
unsigned long lastDebounce = 0;
const unsigned long DEBOUNCE_MS = 50;

// blink animation (shared by expression screens)
unsigned long lastBlink = 0;
unsigned long blinkInterval = 3000;
bool eyesClosed = false;
unsigned long blinkCloseTime = 0;

// idle glance animation (small extra life during expression screens)
unsigned long nextGlanceTime = 0;
bool glancing = false;
unsigned long glanceStart = 0;
int glanceTargetX = 0;
int glanceOffsetX = 0;

// weather cache
unsigned long lastWeatherFetch = 0;
const unsigned long WEATHER_REFRESH_MS = 10UL * 60UL * 1000UL;
float cachedTemp = 0;
String cachedDesc = "...";
bool weatherValid = false;

// subscriber count cache
unsigned long lastSubFetch = 0;
long cachedSubCount = -1;
bool subCountValid = false;

// ---- motion (MPU6050) ----
unsigned long lastMotionSample = 0;
const unsigned long MOTION_SAMPLE_MS = 80;   // sample tilt/shake every 80ms
float smoothRoll = 0, smoothPitch = 0;
float lastRawRoll = 0;
float lastAccelMag = 9.8;
int tiltOffsetX = 0, tiltOffsetY = 0;         // applied to pupils on every open-eye screen

unsigned long shakeWindowStart = 0;
int shakeCount = 0;
const float SHAKE_JERK_THRESHOLD = 6.0;       // m/s^2 change between samples - tune after testing
const float TILT_JUMP_THRESHOLD = 30.0;       // degrees change between samples - tune after testing

enum ReactionType { REACT_NONE, REACT_SURPRISED, REACT_DIZZY };
ReactionType activeReaction = REACT_NONE;
unsigned long reactionStart = 0;
const unsigned long REACTION_DURATION = 1800;

void setup() {
  Serial.begin(115200);
      WiFi.mode(WIFI_STA);
    delay(100);
  pinMode(TOUCH_PIN, INPUT);
  pinMode(SPEAKER_PIN, OUTPUT);

  Wire.begin(SDA_PIN, SCL_PIN);
  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {
    Serial.println("OLED init failed");
    while (true) delay(1000);
  }
  display.clearDisplay();
  display.display();

  playBootAnimation();
  connectWiFi();
  configTime(5 * 3600 + 45 * 60, 0, "pool.ntp.org", "time.nist.gov"); // Nepal UTC+5:45

  if (mpu.begin()) {
    mpu.setAccelerometerRange(MPU6050_RANGE_8_G);
    mpu.setGyroRange(MPU6050_RANGE_500_DEG);
    mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);
    mpuReady = true;
    Serial.println("MPU6050 ready");
  } else {
    Serial.println("MPU6050 not found - tilt/shake reactions disabled");
  }

  fetchWeather();
  if (strlen(YOUTUBE_API_KEY) > 0) fetchSubCount();

  randomSeed(analogRead(0));
  lastActivity = millis();
  blinkInterval = random(2000, 4500);
}

void loop() {
  unsigned long now = millis();
  bool touched = readTouch(now);

  if (touched) {
    lastActivity = now;
    if (isSleeping) {
      wakeUp();
    } else {
      advanceScreen(now);
    }
  }

  if (mpuReady) updateMotion(now);

  if (!isSleeping && now - lastActivity > SLEEP_TIMEOUT) {
    enterSleep();
  }

  if (now - lastWeatherFetch > WEATHER_REFRESH_MS) fetchWeather();
  if (strlen(YOUTUBE_API_KEY) > 0 && now - lastSubFetch > WEATHER_REFRESH_MS) fetchSubCount();

  updateBlink(now);
  updateGlance(now);
  render(now);
}

// ---------- WiFi / networking ----------
void connectWiFi() {
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
     WiFi.setTxPower(WIFI_POWER_8_5dBm);
  Serial.print("Connecting to WiFi");
  unsigned long start = millis();
  int dots = 0;
  while (WiFi.status() != WL_CONNECTED && millis() - start < 15000) {
    display.clearDisplay();
    yellowLabel("STARTING UP");
    display.setTextSize(1);
    display.setTextColor(SSD1306_WHITE);
    display.setCursor(20, 30);
    display.print("Connecting to WiFi");
    display.setCursor(20, 44);
    for (int i = 0; i < (dots % 4); i++) display.print(".");
    display.display();
    dots++;
    delay(300);
    Serial.print(".");
  }
  Serial.println();
  Serial.println(WiFi.status() == WL_CONNECTED ? "WiFi connected" : "WiFi connect failed");
}

// ---------- Sound (passive piezo buzzer on SPEAKER_PIN) ----------
void playTone(int freq, int dur) {
  tone(SPEAKER_PIN, freq, dur);
  delay(dur);
}

void playBootChime()      { playTone(523, 80); playTone(659, 80); playTone(784, 130); noTone(SPEAKER_PIN); }
void playTouchBlip()      { playTone(1000, 25); noTone(SPEAKER_PIN); }
void playHappyChime()     { playTone(659, 60); playTone(784, 60); playTone(988, 100); noTone(SPEAKER_PIN); }
void playWinkBoop()       { playTone(880, 50); playTone(660, 60); noTone(SPEAKER_PIN); }
void playSurprisedBeep()  { playTone(1500, 130); noTone(SPEAKER_PIN); }
void playLoveChime()      { playTone(880, 80); playTone(740, 140); noTone(SPEAKER_PIN); }
void playSubscribeFanfare(){ playTone(659, 70); playTone(784, 70); playTone(988, 70); playTone(1318, 160); noTone(SPEAKER_PIN); }
void playSleepTone()      { playTone(600, 100); playTone(400, 160); noTone(SPEAKER_PIN); }
void playWakeTone()       { playTone(400, 80); playTone(600, 130); noTone(SPEAKER_PIN); }

void playDizzySiren() {
  for (int f = 300; f <= 900; f += 60) { tone(SPEAKER_PIN, f, 20); delay(20); }
  for (int f = 900; f >= 300; f -= 60) { tone(SPEAKER_PIN, f, 20); delay(20); }
  noTone(SPEAKER_PIN);
}

// ---- Boot animation: eyes open from a sliver, MiniMakrLab wordmark settles in ----
void playBootAnimation() {
  playBootChime();
  for (int step = 0; step <= 6; step++) {
    display.clearDisplay();
    int ry = map(step, 0, 6, 1, 11);
    drawEye(44, 37, 14, ry, 0, 0, false);
    drawEye(84, 37, 14, ry, 0, 0, false);
    display.display();
    delay(70);
  }
  delay(250);

  for (int step = 0; step <= 5; step++) {
    display.clearDisplay();
    drawEye(44, 37, 14, 11, 0, 0, false);
    drawEye(84, 37, 14, 11, 0, 0, false);
    display.setTextSize(1);
    display.setTextColor(SSD1306_WHITE);
    const char* msg = "tinkrwave";
    int slideX = map(step, 0, 5, -60, (SCREEN_W - (int)strlen(msg) * 6) / 2);
    display.setCursor(slideX, 4);
    display.print(msg);
    display.display();
    delay(70);
  }
  delay(400);
}

void fetchWeather() {
  lastWeatherFetch = millis();
  if (WiFi.status() != WL_CONNECTED) return;

  HTTPClient http;
  String url = "http://api.openweathermap.org/data/2.5/weather?q=" +
               String(CITY_NAME) + "," + String(COUNTRY_CODE) +
               "&units=metric&appid=" + String(OWM_API_KEY);
  http.begin(url);
  int code = http.GET();
  if (code == 200) {
    StaticJsonDocument<1024> doc;
    if (!deserializeJson(doc, http.getString())) {
      cachedTemp = doc["main"]["temp"].as<float>();
      cachedDesc = doc["weather"][0]["main"].as<String>();
      weatherValid = true;
    }
  } else {
    Serial.print("Weather fetch failed: "); Serial.println(code);
  }
  http.end();
}

void fetchSubCount() {
  lastSubFetch = millis();
  if (WiFi.status() != WL_CONNECTED) return;

  HTTPClient http;
  String url = "https://www.googleapis.com/youtube/v3/channels?part=statistics&id=" +
               String(YOUTUBE_CHANNEL_ID) + "&key=" + String(YOUTUBE_API_KEY);
  http.begin(url);
  int code = http.GET();
  if (code == 200) {
    StaticJsonDocument<1024> doc;
    if (!deserializeJson(doc, http.getString())) {
      cachedSubCount = doc["items"][0]["statistics"]["subscriberCount"].as<long>();
      subCountValid = true;
    }
  } else {
    Serial.print("Sub count fetch failed: "); Serial.println(code);
  }
  http.end();
}

// ---------- Motion (MPU6050) ----------
void updateMotion(unsigned long now) {
  if (now - lastMotionSample < MOTION_SAMPLE_MS) return;
  lastMotionSample = now;

  sensors_event_t a, g, temp;
  mpu.getEvent(&a, &g, &temp);
  float ax = a.acceleration.x, ay = a.acceleration.y, az = a.acceleration.z;

  float mag = sqrt(ax * ax + ay * ay + az * az);
  float roll  = atan2(ay, az) * 180.0 / PI;
  float pitch = atan2(-ax, sqrt(ay * ay + az * az)) * 180.0 / PI;

  // low-pass filter so pupils drift smoothly instead of jittering
  smoothRoll  = smoothRoll * 0.85 + roll * 0.15;
  smoothPitch = smoothPitch * 0.85 + pitch * 0.15;
  tiltOffsetX = constrain((int)(smoothRoll / 6), -4, 4);
  tiltOffsetY = constrain((int)(smoothPitch / 6), -3, 3);

  bool motionEvent = false;

  // shake: several sharp jerks within a short rolling window
  float jerk = fabs(mag - lastAccelMag);
  lastAccelMag = mag;
  if (jerk > SHAKE_JERK_THRESHOLD) {
    if (now - shakeWindowStart > 900) { shakeWindowStart = now; shakeCount = 0; }
    shakeCount++;
    if (shakeCount >= 4 && activeReaction == REACT_NONE) {
      activeReaction = REACT_DIZZY;
      reactionStart = now;
      shakeCount = 0;
      motionEvent = true;
      playDizzySiren();
    }
  }

  // quick tilt/flip
  float rollDelta = fabs(roll - lastRawRoll);
  lastRawRoll = roll;
  if (rollDelta > TILT_JUMP_THRESHOLD && activeReaction == REACT_NONE) {
    activeReaction = REACT_SURPRISED;
    reactionStart = now;
    motionEvent = true;
    playSurprisedBeep();
  }

  if (activeReaction != REACT_NONE && now - reactionStart > REACTION_DURATION) {
    activeReaction = REACT_NONE;
  }

  if (motionEvent) {
    lastActivity = now;
    if (isSleeping) wakeUp();
  }
}

// ---------- Touch / state ----------
bool readTouch(unsigned long now) {
  bool reading = digitalRead(TOUCH_PIN);
  static bool stableState = LOW;
  static bool triggered = false;

  if (reading != lastTouchReading) lastDebounce = now;
  if (now - lastDebounce > DEBOUNCE_MS) {
    if (reading != stableState) {
      stableState = reading;
      if (stableState == HIGH) triggered = true;
    }
  }
  lastTouchReading = reading;

  if (triggered) { triggered = false; return true; }
  return false;
}

void advanceScreen(unsigned long now) {
  screenIndex = (screenIndex + 1) % NUM_SCREENS;
  currentScreen = screenOrder[screenIndex];
  playScreenTransition();

  switch (currentScreen) {
    case SCR_EXPR_HAPPY:    playHappyChime();      break;
    case SCR_EXPR_WINK:     playWinkBoop();         break;
    case SCR_EXPR_SURPRISED:playSurprisedBeep();    break;
    case SCR_EXPR_LOVE:     playLoveChime();        break;
    case SCR_SUBSCRIBE:     playSubscribeFanfare(); break;
    default:                playTouchBlip();        break;
  }
}

void enterSleep() {
  isSleeping = true;
  playSleepTone();
  display.dim(true);
}

void wakeUp() {
  isSleeping = false;
  display.dim(false);
  playWakeTone();

  // eyes-opening wake animation, distinct from the boot sequence
  for (int step = 0; step <= 6; step++) {
    display.clearDisplay();
    int ry = map(step, 0, 6, 1, 11);
    yellowLabel("HELLO THERE!");
    drawEye(44, 37, 14, ry, 0, 0, false);
    drawEye(84, 37, 14, ry, 0, 0, false);
    display.display();
    delay(55);
  }

  screenIndex = 0;
  currentScreen = SCR_LOGO;
}

void updateBlink(unsigned long now) {
  bool blinkableScreen = !isSleeping &&
                         (currentScreen == SCR_EXPR_NEUTRAL || currentScreen == SCR_EXPR_HAPPY ||
                          currentScreen == SCR_EXPR_SURPRISED || currentScreen == SCR_EXPR_LOVE ||
                          currentScreen == SCR_EXPR_WINK);
  if (!blinkableScreen) return;

  if (!eyesClosed && now - lastBlink > blinkInterval) {
    eyesClosed = true;
    blinkCloseTime = now;
  }
  if (eyesClosed && now - blinkCloseTime > 130) {
    eyesClosed = false;
    lastBlink = now;
    blinkInterval = random(2500, 5000);
  }
}

// occasional quick side-glance so idle expression screens don't feel frozen
void updateGlance(unsigned long now) {
  bool blinkableScreen = !isSleeping &&
                         (currentScreen == SCR_EXPR_NEUTRAL || currentScreen == SCR_EXPR_HAPPY ||
                          currentScreen == SCR_EXPR_SURPRISED || currentScreen == SCR_EXPR_LOVE ||
                          currentScreen == SCR_EXPR_WINK);
  if (!blinkableScreen) { glanceOffsetX = 0; glancing = false; return; }

  if (!glancing && now > nextGlanceTime) {
    glancing = true;
    glanceStart = now;
    glanceTargetX = (random(0, 2) == 0) ? -3 : 3;
  }

  if (glancing) {
    unsigned long elapsed = now - glanceStart;
    if (elapsed < 500) {
      glanceOffsetX = glanceTargetX;
    } else if (elapsed < 900) {
      glanceOffsetX = 0; // return to center before releasing
    } else {
      glancing = false;
      glanceOffsetX = 0;
      nextGlanceTime = now + random(4000, 8000);
    }
  }
}

// ---------- Rendering ----------
void drawScreenContent(unsigned long now) {
  switch (currentScreen) {
    case SCR_LOGO:          drawLogo(); break;
    case SCR_TIME:          drawTime(); break;
    case SCR_WEATHER:       drawWeather(); break;
    case SCR_EXPR_NEUTRAL:  drawExprNeutral(); break;
    case SCR_EXPR_HAPPY:    drawExprHappy(); break;
    case SCR_EXPR_WINK:     drawExprWink(); break;
    case SCR_EXPR_SURPRISED:drawExprSurprised(); break;
    case SCR_EXPR_LOVE:     drawExprLove(); break;
    case SCR_SUBCOUNT:      drawSubCount(); break;
    case SCR_SUBSCRIBE:     drawSubscribe(now); break;
  }
}

void render(unsigned long now) {
  display.clearDisplay();

  if (isSleeping) {
    drawSleep(now);
  } else if (activeReaction == REACT_SURPRISED) {
    drawExprSurprised();
  } else if (activeReaction == REACT_DIZZY) {
    drawExprDizzy(now);
  } else {
    drawScreenContent(now);
  }

  display.display();
}

// ---- Curtain-style transition: black bars close over the old screen, then
// open again to reveal the new one. Runs once per touch, ~140ms total. ----
void playScreenTransition() {
  const int steps = 5;
  for (int i = 0; i <= steps; i++) {
    display.clearDisplay();
    drawScreenContent(millis());
    int barH = map(i, 0, steps, SCREEN_H / 2, 0);
    display.fillRect(0, 0, SCREEN_W, barH, SSD1306_BLACK);
    display.fillRect(0, SCREEN_H - barH, SCREEN_W, barH, SSD1306_BLACK);
    display.display();
    delay(16);
  }
}

void yellowLabel(const char* text) {
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  int textWidth = strlen(text) * 6;
  display.setCursor((SCREEN_W - textWidth) / 2, 4);
  display.print(text);
}

// ---- Logo screen: icon + channel name on ONE line, tagline up top ----
void drawLogo() {
  yellowLabel("Build Break Learn");

  int bodyMid = YELLOW_ZONE_H + (SCREEN_H - YELLOW_ZONE_H) / 2;
  int iconY = bodyMid - LOGO_ICON_HEIGHT / 2;
  int iconX = 6;
  display.drawBitmap(iconX, iconY, logoIcon, LOGO_ICON_WIDTH, LOGO_ICON_HEIGHT, SSD1306_WHITE);

  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  const char* name = "tinkrwave";
  int textY = bodyMid - 4; // vertically center 8px-tall text
  display.setCursor(iconX + LOGO_ICON_WIDTH + 6, textY);
  display.print(name);
}

void drawTime() {
  yellowLabel("LOCAL TIME");
  struct tm timeinfo;
  display.setTextColor(SSD1306_WHITE);

  if (!getLocalTime(&timeinfo)) {
    display.setTextSize(1);
    display.setCursor(14, 34);
    display.print("Unavailable - check WiFi");
    return;
  }
  char timeStr[9];
  strftime(timeStr, sizeof(timeStr), "%H:%M:%S", &timeinfo);
  char dateStr[16];
  strftime(dateStr, sizeof(dateStr), "%d %b %Y", &timeinfo);

  display.setTextSize(2);
  display.setCursor(14, 26);
  display.print(timeStr);
  display.setTextSize(1);
  display.setCursor(28, 50);
  display.print(dateStr);
}

void drawWeather() {
  char label[24];
  snprintf(label, sizeof(label), "WEATHER - %s", CITY_NAME);
  yellowLabel(label);

  display.setTextColor(SSD1306_WHITE);
  if (!weatherValid) {
    display.setTextSize(1);
    display.setCursor(10, 34);
    display.print("Fetching...");
    return;
  }
  display.setTextSize(2);
  display.setCursor(18, 26);
  display.print(cachedTemp, 1);
  display.print(" C");
  display.setTextSize(1);
  display.setCursor(30, 50);
  display.print(cachedDesc);
}

// ---- Dasai Mochi / RoboEyes style eye: a bold, filled rounded-rectangle "blob".
// Whole eye shifts position for gaze/tilt instead of an inner pupil - this is
// what the RoboEyes library (which Dasai Mochi is built on) actually does. ----
void drawEye(int cx, int cy, int rx, int ry, int shiftX, int shiftY, bool closed) {
  // tiltOffsetX/glanceOffsetX move the eye itself for tilt-follow and idle glance
  int ex = cx + shiftX + tiltOffsetX + glanceOffsetX;
  int ey = cy + shiftY + tiltOffsetY;

  int w = rx * 2;
  int h = closed ? 4 : ry * 2;              // blink = squash to a thin bar
  int radius = min(w, h) / 3;               // bold rounded corners, not sharp

  display.fillRoundRect(ex - w / 2, ey - h / 2, w, h, radius, SSD1306_WHITE);
}

// happy = short, wide blob (a squint) rather than a cut shape - simpler and
// reads clearly at this resolution
void drawHappyEye(int cx, int cy, int shiftX, int shiftY) {
  drawEye(cx, cy, 16, 7, shiftX, shiftY, false);
}

// dizzy = bold X, the universal "stunned" cartoon eye
void drawXEye(int cx, int cy, int r) {
  display.drawLine(cx - r, cy - r, cx + r, cy + r, SSD1306_WHITE);
  display.drawLine(cx - r, cy - r + 1, cx + r, cy + r + 1, SSD1306_WHITE);
  display.drawLine(cx - r, cy + r, cx + r, cy - r, SSD1306_WHITE);
  display.drawLine(cx - r, cy + r - 1, cx + r, cy - r - 1, SSD1306_WHITE);
}

void drawExprNeutral() {
  yellowLabel("HELLO THERE!");
  drawEye(44, 37, 14, 11, 0, 0, eyesClosed);
  drawEye(84, 37, 14, 11, 0, 0, eyesClosed);
  display.drawLine(54, 58, 74, 58, SSD1306_WHITE);
}

void drawExprHappy() {
  yellowLabel("FEELING GOOD");
  drawHappyEye(44, 37, 0, 0);
  drawHappyEye(84, 37, 0, 0);
  display.drawLine(46, 56, 56, 61, SSD1306_WHITE);
  display.drawLine(56, 61, 72, 61, SSD1306_WHITE);
  display.drawLine(72, 61, 82, 56, SSD1306_WHITE);
}

void drawExprWink() {
  yellowLabel("HEY, YOU!");
  drawEye(44, 37, 14, 11, 3, 0, true);
  drawEye(84, 37, 14, 11, 3, 0, eyesClosed);
  display.drawLine(54, 58, 74, 55, SSD1306_WHITE);
}

void drawExprSurprised() {
  yellowLabel("OH!");
  drawEye(44, 37, 17, 15, 0, 0, eyesClosed);
  drawEye(84, 37, 17, 15, 0, 0, eyesClosed);
  display.drawCircle(64, 58, 5, SSD1306_WHITE);
}

void drawStar(int x, int y) {
  display.drawLine(x - 3, y, x + 3, y, SSD1306_WHITE);
  display.drawLine(x, y - 3, x, y + 3, SSD1306_WHITE);
  display.drawLine(x - 2, y - 2, x + 2, y + 2, SSD1306_WHITE);
  display.drawLine(x - 2, y + 2, x + 2, y - 2, SSD1306_WHITE);
}

void drawExprDizzy(unsigned long now) {
  yellowLabel("WHOA!");
  drawXEye(44, 37, 13);
  drawXEye(84, 37, 13);
  // wavy dazed mouth
  display.drawLine(50, 58, 56, 54, SSD1306_WHITE);
  display.drawLine(56, 54, 62, 58, SSD1306_WHITE);
  display.drawLine(62, 58, 68, 54, SSD1306_WHITE);
  display.drawLine(68, 54, 74, 58, SSD1306_WHITE);
  // orbiting stars for flair
  drawStar(18, 20);
  drawStar(110, 20);
}

void drawHeart(int cx, int cy, int size) {
  display.fillCircle(cx - size/2, cy, size/2, SSD1306_WHITE);
  display.fillCircle(cx + size/2, cy, size/2, SSD1306_WHITE);
  display.fillTriangle(cx - size, cy, cx + size, cy, cx, cy + size, SSD1306_WHITE);
}

void drawExprLove() {
  yellowLabel("LOVE THIS CHANNEL?");
  drawHeart(44, 38, 8);
  drawHeart(84, 38, 8);
  display.drawLine(54, 58, 74, 61, SSD1306_WHITE);
  display.drawLine(74, 61, 84, 56, SSD1306_WHITE);
}

void drawSubCount() {
  yellowLabel("SUBSCRIBER COUNT");
  display.setTextColor(SSD1306_WHITE);

  if (strlen(YOUTUBE_API_KEY) == 0 || !subCountValid) {
    display.setTextSize(1);
    display.setCursor(4, 34);
    display.print("Add YOUTUBE_API_KEY");
    display.setCursor(4, 46);
    display.print("to enable live count");
    return;
  }
  display.setTextSize(2);
  char buf[16];
  snprintf(buf, sizeof(buf), "%ld", cachedSubCount);
  int textWidth = strlen(buf) * 12;
  display.setCursor((SCREEN_W - textWidth) / 2, 26);
  display.print(buf);

  long milestone = nextMilestone(cachedSubCount);
  char msg[24];
  snprintf(msg, sizeof(msg), "%ld to go to %ld!", milestone - cachedSubCount, milestone);
  display.setTextSize(1);
  display.setCursor((SCREEN_W - (int)strlen(msg) * 6) / 2, 50);
  display.print(msg);
}

long nextMilestone(long count) {
  long step = 100;
  if (count >= 10000) step = 10000;
  else if (count >= 1000) step = 1000;
  long m = ((count / step) + 1) * step;
  return m;
}

void drawSubscribe(unsigned long now) {
  yellowLabel("SUBSCRIBE!");

  // QR code centered in the blue body
  int qrX = (SCREEN_W - QR_WIDTH) / 2;
  int qrY = YELLOW_ZONE_H + ((SCREEN_H - YELLOW_ZONE_H) - QR_HEIGHT) / 2;
  display.drawBitmap(qrX, qrY, qrCode, QR_WIDTH, QR_HEIGHT, SSD1306_WHITE);

  // small blinking accent so the screen still feels alive, without hiding the QR or text
  bool blinkOn = ((now / 400) % 2 == 0);
  if (blinkOn) {
    display.fillCircle(6, SCREEN_H - 6, 2, SSD1306_WHITE);
    display.fillCircle(SCREEN_W - 6, SCREEN_H - 6, 2, SSD1306_WHITE);
  }
}

void drawSleep(unsigned long now) {
  // squashed blob eyes, matching the closed-eye style used everywhere else
  drawEye(44, 37, 14, 11, 0, 0, true);
  drawEye(84, 37, 14, 11, 0, 0, true);
  display.drawCircle(64, 52, 4, SSD1306_WHITE);

  int phase = (now / 600) % 4;
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  if (phase >= 1) { display.setCursor(88, 14); display.print("Z"); }
  if (phase >= 2) { display.setCursor(96, 8);  display.print("z"); }
  if (phase >= 3) { display.setCursor(102, 4); display.print("z"); }
}
