# Orange Gas Alert System
### Early Gas-Leak and Flame Detection Prototype for Laboratories

## 1. Project Overview
The Orange Gas Alert System is a prototype designed for laboratory safety. It addresses the problem of gas leakage being noticed late. The system uses gas and flame sensing modules connected to an Arduino development board. It provides a visible status through an LCD and LED indicators.

## 2. Problem Statement
Gas leakage in laboratories may go unnoticed until the situation becomes dangerous. Delayed detection can increase the risk to people, equipment and the laboratory environment. A simple monitoring and warning prototype can help indicate abnormal conditions earlier.

## 3. Proposed Solution
The prototype monitors the surrounding environment using an MQ-2 gas sensor and a flame sensor. The Arduino reads the sensor signals and updates the LCD and visual indicators:
- **Normal condition:** LCD displays `SYSTEM NORMAL – AREA IS SAFE`; green indicator is ON.
- **Alert condition:** LCD displays `GAS LEAK DETECTED!`; red indicator is ON.

The exact trigger logic and thresholds are defined in `Arduino_Code.ino`. This repository documentation does not claim certified detection performance.

## 4. Main Components
- Arduino development board (verify the exact board model printed on the board)
- MQ-2 gas/smoke sensor module
- Flame sensor module
- 16×2 LCD display
- Green and red LED indicators
- Breadboard
- Jumper wires
- USB cable / power connection

## 5. Working Principle
1. The MQ-2 sensor monitors the air for gas/smoke-related changes.
2. The flame sensor monitors for flame presence.
3. The Arduino reads the sensor signals and compares them with the programmed conditions.
4. The LCD displays the current status.
5. The LED indicators provide a visual status: green for normal and red for alert.

## 6. Block Diagram
![Block diagram](Block_Diagram.png)

## 7. Prototype Images
### Alert condition
![Gas alert detected](images/gas_alert_detected.jpg)

### Normal condition
![System normal](images/system_normal.jpg)

## 8. Repository Contents
- `Arduino_Code.ino` – add or keep your Arduino source code here.
- `README.md` – project overview and usage notes.
- `Block_Diagram.png` – functional block diagram.
- `Components_List.pdf` – components and their purposes.
- `Project_Report.pdf` – project documentation.
- `images/` – prototype photographs.

## 9. Applications
- Educational laboratory safety demonstrations
- Gas-leak and flame-detection prototype development
- Learning embedded systems and sensor-based monitoring

## 10. Limitations and Safety Note
This is an educational prototype, not a certified gas safety device. Sensor readings depend on calibration, placement, environment and the specific gas. Do not rely on this prototype as the only protection in a real laboratory. Use approved detectors, ventilation, alarms and established laboratory emergency procedures.

## 11. Future Enhancements
- Add calibrated sensor readings and data logging.
- Add remote notification or a monitoring dashboard.
- Improve enclosure design and cable management.
- Test response under controlled, safe conditions and document measured results.
- Validate the design against applicable laboratory safety requirements.

## 12. How to Use
1. Open `Arduino_Code.ino` in the Arduino IDE.
2. Select the correct board and port.
3. Verify the wiring and pin assignments against the code.
4. Upload the program to the board.
5. Power the prototype and observe the LCD and LED status.

## 13. Contributors
Add the names of your hackathon team members here.

---
**Project theme:** Safety, Security and Disaster Management  
**Project title:** Orange Gas Alert System
