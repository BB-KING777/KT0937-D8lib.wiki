# Installation

## Requirements

### Hardware Requirements
- KT0937-D8 radio receiver chip
- I2C interface capable microcontroller 
- Appropriate antenna setup:
 - FM/SW antenna
 - MW ferrite antenna (360μH-620μH)
- Basic passive components as shown in the datasheet

### Software Requirements
- Arduino IDE or compatible development environment
- Wire library (I2C communication)
- C++ compiler with C++11 support

## Installation Steps

1. **Download the Library**
  - Clone the repository or download ZIP:
  ```bash
  git clone https://github.com/yourusername/KT0937-D8-Library.git
  ```
  - Or download directly from the releases page

2. **Manual Installation**
  - Copy the ,h file and .cpp file to your Arduino libraries directory:

     - Windows: Documents/Arduino/*your .ino file*/
     - Linux: ~/Arduino/*your .ino file*/
     - macOS: ~/Documents/Arduino/*your .ino file*/

3. **Hardware Connection**
   ```cpp
   // Default I2C Connections
   SDA -> KT0937-D8 Pin 9
   SCL -> KT0937-D8 Pin 10
   VDD -> 3.3V (2.1V-3.6V supported)
   GND -> GND
   ```

4. Paste this Sample code to ino file
```cpp
// KT0937-D8 Radio Receiver Sample Code
// Demonstrates basic functionality including FM/AM reception, seek, and audio control

#include "KT0937_D8.h"

// Pin definitions
#define SDA_PIN 21  // I2C Data pin
#define SCL_PIN 22  // I2C Clock pin
#define VOLUME_PIN 34  // Analog input for volume control
#define MODE_BUTTON_PIN 35  // Digital input for mode switching
#define SEEK_BUTTON_PIN 36  // Digital input for seek function

// FM frequency range (in kHz)
#define FM_FREQ_MIN 76000
#define FM_FREQ_MAX 108000
#define FM_FREQ_STEP 100

// AM frequency range (in kHz)
#define AM_FREQ_MIN 522
#define AM_FREQ_MAX 1710
#define AM_FREQ_STEP 9

// Global variables
uint32_t current_frequency;
KT0937_D8_Mode current_mode = KT0937_D8_Mode::FM;
uint8_t current_volume = 20;
bool is_muted = false;

// Function prototypes
void printStatus(void);
void handleSeek(void);
void handleModeChange(void);
void updateVolume(void);
void debugPrint(const char* message);

void setup() {
    Serial.begin(115200);
    Serial.println("KT0937-D8 Radio Receiver Demo");

    // Initialize GPIO
    pinMode(MODE_BUTTON_PIN, INPUT_PULLUP);
    pinMode(SEEK_BUTTON_PIN, INPUT_PULLUP);

    // Initialize KT0937-D8
    KT0937_D8_Error err = kt0937_init(SDA_PIN, SCL_PIN);
    if (err != KT0937_D8_Error::OK) {
        Serial.print("Init failed: ");
        Serial.println(kt0937_errorToString(err));
        while (1) { delay(100); }
    }

    // Initial configuration
    kt0937_setMode(KT0937_D8_Mode::FM);
    kt0937_setFMSpace(KT0937_D8_FMSpace::SPACE_100KHZ);
    kt0937_setVolume(current_volume);
    kt0937_setFrequency(FM_FREQ_MIN);
    current_frequency = FM_FREQ_MIN;

    // Configure audio quality
    AudioQualityConfig audio_config = {
        .stereoBlendStart = 40,  // Start stereo blend at 40dB signal strength
        .stereoBlendStop = 50,   // Full stereo at 50dB
        .softmuteStartRSSI = 20, // Start soft mute below 20dB
        .softmuteStartSNR = 10,  // Start soft mute below 10dB SNR
        .softmuteSlopeRSSI = 2,  // Moderate RSSI slope
        .softmuteSlopeSNR = 2,   // Moderate SNR slope
        .bassBoost = 1,          // Mild bass boost
        .audioGain = 4           // Medium gain
    };
    kt0937_setAudioQuality(audio_config);

    Serial.println("Initialization complete");
    printStatus();
}

void loop() {
    // Handle mode button
    static bool last_mode_button = true;
    bool mode_button = digitalRead(MODE_BUTTON_PIN);
    if (mode_button == LOW && last_mode_button == HIGH) {
        handleModeChange();
        delay(200); // Debounce
    }
    last_mode_button = mode_button;

    // Handle seek button
    static bool last_seek_button = true;
    bool seek_button = digitalRead(SEEK_BUTTON_PIN);
    if (seek_button == LOW && last_seek_button == HIGH) {
        handleSeek();
        delay(200); // Debounce
    }
    last_seek_button = seek_button;

    // Update volume based on potentiometer
    static unsigned long last_volume_update = 0;
    if (millis() - last_volume_update > 100) {
        updateVolume();
        last_volume_update = millis();
    }

    // Periodically update status
    static unsigned long last_status_update = 0;
    if (millis() - last_status_update > 1000) {
        printStatus();
        last_status_update = millis();
    }
}

void handleModeChange() {
    current_mode = (current_mode == KT0937_D8_Mode::FM) ? 
                   KT0937_D8_Mode::MW : KT0937_D8_Mode::FM;
    
    kt0937_setMode(current_mode);
    
    // Set appropriate frequency for new mode
    if (current_mode == KT0937_D8_Mode::FM) {
        current_frequency = FM_FREQ_MIN;
        kt0937_setFMSpace(KT0937_D8_FMSpace::SPACE_100KHZ);
    } else {
        current_frequency = AM_FREQ_MIN;
        kt0937_setAMSpace(KT0937_D8_AMSpace::SPACE_9KHZ);
    }
    
    kt0937_setFrequency(current_frequency);
    Serial.print("Mode changed to: ");
    Serial.println(current_mode == KT0937_D8_Mode::FM ? "FM" : "AM");
}

void handleSeek() {
    Serial.println("Starting seek...");
    
    // Configure seek parameters
    AutoTuneConfig config = {
        .minRSSI = -85,        // Minimum signal strength
        .minSNR = 10,         // Minimum SNR
        .channelSpacing = current_mode == KT0937_D8_Mode::FM ? FM_FREQ_STEP : AM_FREQ_STEP,
        .startFreq = current_frequency,
        .endFreq = current_mode == KT0937_D8_Mode::FM ? FM_FREQ_MAX : AM_FREQ_MAX,
        .seekUp = true,
        .wrapAround = true
    };

    // Start seek
    AutoTuneResult result;
    uint8_t numFound;
    KT0937_D8_Error err = kt0937_autoTune(config, &result, 1, &numFound);
    
    if (err == KT0937_D8_Error::OK && numFound > 0) {
        current_frequency = result.frequency;
        Serial.print("Found station at: ");
        Serial.print(current_frequency);
        Serial.println(current_mode == KT0937_D8_Mode::FM ? " kHz" : " kHz");
    } else {
        Serial.println("No stations found");
    }
}

void updateVolume() {
    // Read analog value and map to volume range (0-31)
    int raw_value = analogRead(VOLUME_PIN);
    uint8_t new_volume = map(raw_value, 0, 4095, 0, 31);
    
    if (abs(new_volume - current_volume) > 1) {
        current_volume = new_volume;
        kt0937_setVolume(current_volume);
    }
}

void printStatus() {
    char buffer[100];
    int8_t rssi;
    uint8_t snr;
    bool is_stereo;
    
    kt0937_getRSSI(&rssi);
    kt0937_getSNR(&snr);
    kt0937_isStereo(&is_stereo);
    
    // Get protection status
    ProtectionStatus prot_status;
    kt0937_getProtectionStatus(&prot_status);

    // Format and print status
    Serial.println("\n=== Radio Status ===");
    sprintf(buffer, "Frequency: %d %s", 
            current_frequency, 
            current_mode == KT0937_D8_Mode::FM ? "kHz" : "kHz");
    Serial.println(buffer);
    
    sprintf(buffer, "Signal: %ddBm, SNR: %ddB, %s", 
            rssi, snr, 
            current_mode == KT0937_D8_Mode::FM ? (is_stereo ? "Stereo" : "Mono") : "AM");
    Serial.println(buffer);
    
    sprintf(buffer, "Volume: %d, Temperature: %dC, Voltage: %dmV", 
            current_volume, prot_status.temperature, prot_status.voltage);
    Serial.println(buffer);

    if (prot_status.voltageLow || prot_status.temperatureHigh || prot_status.antennaError) {
        Serial.println("WARNING:");
        if (prot_status.voltageLow) Serial.println("- Low voltage");
        if (prot_status.temperatureHigh) Serial.println("- High temperature");
        if (prot_status.antennaError) Serial.println("- Antenna problem");
    }
    Serial.println("==================\n");
}

void debugPrint(const char* message) {
    Serial.println(message);
}
```