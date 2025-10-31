---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* ESP8266 Microcontroller
* L298N Motor Driver
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 4 N20 500RPM or 1000RPM 6V Geared DC Motor with Wheels
* 4 N20 Motor Bracket
* Laser Cut Acrylic
* 3M Nuts, Bolts, Spacers

---

## 🔋 System Diagram
```
BAT 2S (7.4V) ── Main Switch ── Fuse ──+──────────────────────+
                                       |                      |
                                       +─> L298N MOTOR VIN    |─> DC Motors (4 outputs)
                                       |                      |
                                       +─> 5V BUCK (if needed)-+─> (if L298N has onboard 5V, use that for MCU regulator input)
                                       |
                                      GND (common)

ESP8266 (3.3V) ←─ 3.3V regulator ←─ 5V BUCK (or separate buck) ←─ Battery
Signal: ESP8266 GPIO PWM → L298N inputs
Sensors (if any) → ESP8266
```

---

## ⚙️ Power Flow
* Battery: BAT 2S (7.4 V). L298N motor supply accepts ~7–12 V fine.
* Motor driver: Battery → Fuse → L298N VIN → motors. L298N modules sometimes provide a 5V regulator; do not feed the ESP8266 with 5V directly — use a dedicated 3.3V regulator (AMS1117-3.3 or buck) with >500 mA headroom.
* MCU: Battery → buck 5V → 3.3V regulator → ESP8266 (or battery → buck 3.3V direct if available). If L298N has onboard 5V regulator you may use its 5V to feed a 3.3V regulator, but confirm module wiring.
* Grounds: Common GND mandatory.
* Safety: Use good heat dissipation for L298N (it gets hot). Add fuses per motor bank if high current expected.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.