# Smart Classroom Automation System Using ESP32

## 1. Project Overview

The Smart Classroom Automation System is an IoT-based project designed to automate classroom lighting and fan control. It uses an ESP32 microcontroller and different sensors to detect human presence, light intensity, temperature and humidity.

The system automatically controls classroom lights and fans based on environmental conditions. It also displays sensor information on an LCD and supports remote monitoring through a web dashboard.

## 2. Objectives

- Automate classroom lighting based on human presence and light intensity.
- Control the fan based on room temperature.
- Monitor classroom environmental conditions.
- Display sensor readings using an LCD.
- Enable remote monitoring through an IoT dashboard.
- Reduce unnecessary electricity consumption.

## 3. Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| PIR Sensor | Detects human presence |
| IR Sensor | Detects nearby objects |
| LDR Sensor | Measures light intensity |
| DHT11/DHT22 | Measures temperature and humidity |
| 16x2 I2C LCD | Displays sensor information |
| Relay Module | Controls electrical devices |
| LED Lights | Classroom lighting |
| DC Fan | Temperature control |
| Buzzer | Fault indication |

## 4. System Architecture

The ESP32 acts as the main controller. It receives information from sensors and controls the connected output devices.

![System Architecture](images/system_architecture.png)

## 5. Circuit Diagram

The circuit connects the ESP32 with sensors, LCD, relay modules and output devices.

![Circuit Diagram](images/circuit_diagram.png)

## 6. Working Principle

1. The LDR sensor detects surrounding light intensity.
2. PIR and IR sensors help detect human presence.
3. When the classroom is dark and a person is detected, the lights turn ON.
4. The temperature sensor measures temperature and humidity.
5. When the temperature exceeds the set threshold, the fan turns ON.
6. The LCD displays sensor readings and system status.
7. The web dashboard allows monitoring and manual control.

## 7. Simulation and Analysis Outputs

### 7.1 LCD and Circuit Output

The LCD displays the temperature and the operating condition of the fan.

![LCD Output](images/lcd_output.png)

### 7.2 Analysis Output 2 – Testing and Validation

The system was tested under different operating conditions.

![Analysis Output 2](images/analysis_output_2.png)

### 7.3 Analysis Output 3 – Dashboard and Control Results

The dashboard provides sensor monitoring and automatic/manual control options.

![Analysis Output 3](images/analysis_output_3.png)

### 7.4 Expected Versus Measured Results

| Parameter | Expected Result | Observed Result |
|---|---|---|
| Cool temperature | Fan OFF | 12.9°C, Fan OFF |
| High temperature | Fan ON | 46.9°C, Fan ON |
| PIR detection | Motion detected | Motion event detected |
| Occupancy status | Occupied state displayed | Occupied status displayed |

### 7.5 Dashboard Output

The web dashboard displays sensor readings and output status.

![Dashboard Output](images/dashboard_output.png)

## 8. Hardware Prototype

The prototype demonstrates the connections between the ESP32, sensors, LCD, relay module and output devices.

![Hardware Prototype](images/hardware_prototype.jpg)

## 9. Simulation Results

The following conditions were tested:

- Cool temperature condition – Fan OFF.
- High temperature condition – Fan ON.
- PIR motion detection – Occupied status displayed.
- LCD output – Temperature and system status displayed.
- Dashboard operation – Automatic and manual modes.

### Cool Temperature Simulation

![Cool Temperature Output](images/cool_temperature.png)

### High Temperature Simulation

![High Temperature Output](images/high_temperature.png)

### PIR Motion Detection Simulation

![PIR Motion Output](images/pir_motion_output.png)

## 10. Software and Technologies Used

- Arduino IDE
- Embedded C / Arduino Programming
- ESP32
- Internet of Things (IoT)
- Web Dashboard
- Wokwi Simulation

## 11. Source Code

The complete Arduino source code is available in this repository.

[View Smart Classroom Automation Source Code](Smart_Classroom_Automation.ino)

## 12. Applications

- Smart classrooms
- Educational institutions
- Smart offices
- Energy-efficient buildings
- Motion-based lighting systems
- Temperature-based cooling automation

## 13. Advantages

- Automatic sensor-based control.
- Manual control through the dashboard.
- Reduces unnecessary electricity usage.
- Remote monitoring of classroom conditions.
- Real-time LCD monitoring.
- Easy simulation and testing.

## 14. Limitations

- Temperature monitoring depends on sensor accuracy.
- PIR sensors may not detect a stationary person.
- Sensor readings may vary with environmental conditions.
- Dashboard operation depends on network connectivity.

## 15. Conclusion

The Smart Classroom Automation System using ESP32 provides an automated and energy-efficient solution for classroom management. By integrating sensors, an LCD, relay modules and IoT technology, the system helps control classroom appliances and monitor environmental conditions.

The simulation and testing demonstrate temperature-based fan control, motion detection, LCD output and dashboard operation.

