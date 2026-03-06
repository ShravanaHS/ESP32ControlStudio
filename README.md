# ESP32ControlStudio Arduino Library

This is the official Arduino C++ library for **ESP32 Control Studio**, a high-performance Flutter app used to seamlessly control DIY hardware and robotics.

It completely abstracts away all WiFi UDP sockets, bit-shifting, checksum parsing, and connection timeouts into a single clean class.

## Installation
You can install this directly via the **Arduino IDE Library Manager**:

1. Open Arduino IDE.
2. Go to **Sketch** -> **Include Library** -> **Manage Libraries...**.
3. Search for `ESP32ControlStudio`.
4. Click **Install**.

## Basic Usage

```cpp
#include <ESP32ControlStudio.h>

ESP32ControlStudio controlApp;

void setup() {
  Serial.begin(115200);

  // Connect to WiFi and Listen on default port 8888
  controlApp.begin("YOUR_WIFI_SSID", "YOUR_WIFI_PASS");
  
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  // Call update() as fast as possible to process incoming UDP packets
  controlApp.update();

  // Safety Feature: Only act if the connection is live
  if (controlApp.isConnected()) {
    
    // Example: Map Toggle Switch 1 to onboard LED
    digitalWrite(LED_BUILTIN, controlApp.sw1 ? HIGH : LOW);
    
  }
}
```

## Global Variables Inside `controlApp`

Once connected, simply read these variables to execute logic:

- Joysticks: `leftX`, `leftY`, `rightX`, `rightY` *(Ranges 0 to 255, 128 is center dead-zone)*
- Buttons: `btn1` through `btn8` *(True when physically pressed down in the app)*
- Toggle Switches: `sw1` through `sw4` *(True when flipped ON in the app)*

## Examples Included

The library comes with built-in examples that demonstrate usage in real scenarios. Check out **File -> Examples -> ESP32ControlStudio**:
1. `BasicControl`
2. `MotorControl`

## Compatibility
- Works on **ESP32** and **ESP8266** cores.
