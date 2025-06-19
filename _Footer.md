 ###  TEAM16 - Motor-Based Functions for Electronic Flower

| Serial No. | Functions from User Perspective                      | Functions from Designer Perspective                                  |
|------------|------------------------------------------------------|----------------------------------------------------------------------|
| 1          | Petals open automatically                            | Use a DC motor with push button to rotate and open petals           |
| 2          | Petals close when I press a button                   | Reverse DC motor using H-Bridge to close petals                     |
| 3          | I can control petal speed                            | Use PWM to vary DC motor speed                                      |
| 4          | Petals stop moving when fully open/closed            | Add limit switches or programmed stop conditions                    |
| 5          | Petals rotate smoothly and slowly                    | Control speed with PWM or gear reduction                            |
| 6          | Petals rotate only at a specific angle               | Use Servo motor for angle-based petal motion                        |
| 7          | I can rotate the petals using a remote               | Connect DC/Servo motors to Bluetooth/WiFi module                    |
| 8          | I want petal movement to sync with sound             | Add a sound sensor that triggers DC/servo motor motion              |
| 9          | Flower should move like it’s dancing                 | Program servo motors with rhythmic angles                           |
| 10         | Petals open/close when I wave my hand                | Integrate gesture sensor to activate motors                         |
| 11         | I want to manually control motor direction           | Add physical toggle switch for forward/reverse (DC motor)           |
| 12         | Motors shouldn’t waste power when idle               | Auto-cut power after task using relay or motor driver sleep         |
| 13         | I want petals to stay still after movement           | Use servo motors that hold angle position                           |
| 14         | I need quiet operation                               | Choose low-noise motors or add vibration dampers                    |
| 15         | Flower petals open when it gets dark                 | Add LDR sensor and activate motor when light falls below threshold  |
| 16         | Petals move with mobile app                          | Control DC/Servo using microcontroller + Bluetooth                  |
| 17         | All petals move together in sync                     | Connect multiple motors to move simultaneously                      |
| 18         | The movement looks natural and plant-like            | Use servo motor with slow, smooth transitions                       |
| 19         | I can easily replace or upgrade motor types          | Use modular mounting for both DC and Servo motors                   |



###  Morphological Chart (Electronic Flower)

| Serial No. | Subfunctions        | Means 1              | Means 2              | Means 3              | Means 4              |
|------------|---------------------|-----------------------|-----------------------|-----------------------|-----------------------|
| 1          | Power Source         | Solar Panels          | Battery Powered       | Wireless Charging     | USB Charging          |
| 2          | Activation Method    | Motion Sensor         | Touch Sensor          | Sound Activation      | Mobile App            |
| 3          | Petal Movement       | Servo Motor           | Pneumatic System      | Shape Memory Alloy    | Magnetic Actuation    |
| 4          | Lighting             | Wi-Fi Controlled LEDs | Single-Color LEDs     | Glow in the Dark      | OLED Display          |
| 5          | Connectivity         | Bluetooth             | RGB Control           | IoT Connectivity      | Smart Sync            |
| 6          | Additional Features  | Temperature Sensor    | Air Quality Sensor    | Haptic Feedback       | Adaptive Petals       |
| 7          | Stem Movement        | Flexible Material     | Servo Motor           | Shape Memory Alloy    | Hydraulic System      |



### 🧩 Extended Morphological Chart – Electronic Flower

| Serial No. | Subfunctions           | Concept 1             | Concept 2                 | Concept 3               | Concept 4               | Concept 5               |
|------------|------------------------|------------------------|----------------------------|--------------------------|--------------------------|--------------------------|
| 1          | Power Source           | Battery                | Solar Panel                | Wireless Charging        | USB Plug                 | Solar Panel              |
| 2          | Stem Material          | Plastic                | Metal (Aluminium)          | Carbon Fibre             | Wood                     | Plastic                  |
| 3          | Opening Mechanism      | Servo Motors           | Pneumatic Actuators/DC Motor | Magnetic System       | Magnetic System          |                          |
| 4          | Motion Response        | Touch Sensor           | Sound Sensor               | Light Sensor             | Gesture Control          | Light Sensor             |
| 5          | Power Efficiency       | Auto Sleep Mode        | Solar Recharging           | Low Energy Circuit       | AI Optimized Usage       | Solar Recharging         |
| 6          | Connectivity           | Bluetooth              | WiFi Smart Home            | Standalone Operation     | Voice Command            | Standalone Operation     |
| 7          | Purpose                | Decorative             | Interactive Toy            | Educational Model        | Mood Indication          | Interactive Toy          |
| 8          | Light Control Mode     | Manual Switch          | Auto via LDR               | Mobile App               | Voice Activated          | Timer-Based              |
| 9          | Interaction Feedback   | LED Blinking Pattern   | Sound Beep                 | Vibration Motor          | Petal Motion             | Color Flash              |
| 10         | Display Info           | OLED Display           | LED Matrix                 | E-Paper Display          | 7-Segment Display        | No Display               |
| 11         | Sound Output           | Buzzer                 | Speaker (voice)            | Melodic Tone Generator   | Voice Response Module    | Nature Sound Generator   |
| 12         | Mood Detection         | Temperature Sensor     | Heart Rate Sensor          | Emotion Sensor (Facial)  | Manual Input Button      | Mobile App Survey        |
| 13         | Petal Texture/Effect   | Fabric Covered         | Transparent Acrylic        | Glow-In-Dark Paint       | Thermochromic Film       | Silicone Finish          |
| 14         | AI Integration         | No AI                  | Basic Logic (if-else)      | ML Model for Sensing     | Neural Network Feedback  | AI-Powered Light Pattern |



| Serial No. | Subfunctions           | Concept 1             | Concept 2           | Concept 3              | Concept 4               | Concept 5               |
|------------|------------------------|------------------------|----------------------|-------------------------|--------------------------|--------------------------|
| 1          | Light Control Mode     | Manual Switch         | Auto via LDR        | Mobile App              | Voice Activated          | Timer-Based              |
| 2          | Interaction Feedback   | LED Blinking Pattern  | Sound Beep          | Vibration Motor         | Petal Motion             | Color Flash              |
| 3          | Display Info           | OLED Display          | LED Matrix          | E-Paper Display         | 7-Segment Display        | No Display               |
| 4          | Sound Output           | Buzzer                | Speaker (voice)     | Melodic Tone Generator  | Voice Response Module    | Nature Sound Generator   |
| 5          | Mood Detection         | Temperature Sensor    | Heart Rate Sensor   | Emotion Sensor (Facial) | Manual Input Button      | Mobile App Survey        |
| 6          | Petal Texture/Effect   | Fabric Covered        | Transparent Acrylic | Glow-In-Dark Paint      | Thermochromic Film       | Silicone Finish           |
| 7          | AI Integration         | No AI                 | Basic Logic (if-else)| ML Model for Sensing    | Neural Network Feedback  | AI-Powered Light Pattern |



  Function Tree – Electronic Flower Mechanism (DC + Servo Motor Based)

**Main Function:**
→ Animate Petal Movement

---

**1. Opening & Closing Mechanism (DC Motor)**  
├── Sense User Action  
│   ├── Touch Sensor  
│   ├── Push Button  
│   └── Light Sensor (LDR – for automatic night opening)  
│  
├── Process Control Signal  
│   └── Microcontroller (Arduino/ESP32)  
│  
├── Drive DC Motor  
│   ├── H-Bridge Motor Driver (L298N / L293D)  
│   └── Power Supply (Battery / USB / Solar)  
│  
├── Control Motor Direction  
│   ├── Forward Rotation → Petals Open  
│   └── Reverse Rotation → Petals Close  
│  
├── Limit Motion  
│   ├── Limit Switches at full-open/full-close  
│   └── Time-controlled motor cut-off  
│  
├── Safety & Power Management  
│   ├── Auto Sleep Mode after task  
│   └── Low Voltage Operation (5V–12V)

---

**2. Rotational Petal Movement (Servo Motor)**  
├── Trigger Condition  
│   ├── Timed Interval  
│   └── Gesture or Button Press  
│  
├── Process Signal  
│   └── PWM Output from Microcontroller  
│  
├── Drive Servo Motor  
│   ├── Angular Rotation (0°–180°)  
│   ├── Smooth, Gradual Motion  
│   └── Controlled via precise angle settings  
│  
├── Synchronized Rotation (if multiple petals)  
│   ├── Simultaneous angle update  
│   └── Symmetrical animation effect  
│  
├── Feedback / Adjustment  
│   └── Add sensors for position or motion tuning

---

**Optional Enhancements:**  
├── LED Feedback (e.g., glow when moving)  
├── Sound Output (buzzer/speaker while petals move)  
└── Mobile App Control (Bluetooth/Wi-Fi)
