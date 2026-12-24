# Smart Classroom Automation System Using ESP32

## 1. Project Overview

The Smart Classroom Automation System is an IoT-based project designed to automate classroom lighting and fan control. It uses an ESP32 microcontroller along with different sensors to detect human presence, light intensity, temperature and humidity.

The system automatically controls classroom lights and fans based on environmental conditions. It also displays sensor information on an LCD and provides a web dashboard for monitoring and manual control.

## 2. Objectives

- Automate classroom lighting based on human presence and light intensity.
- Control the fan based on room temperature.
- Monitor classroom environmental conditions.
- Display sensor readings using an LCD.
- Provide automatic and manual control through a web dashboard.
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
| Buzzer | Audible indication |

## 4. Software and Technologies Used

- Arduino IDE
- Embedded C / Arduino Programming
- ESP32
- Internet of Things (IoT)
- Web Dashboard
- Wokwi Simulation

## 5. Working Principle

1. The LDR sensor detects the surrounding light intensity.
2. PIR and IR sensors help detect human presence.
3. When the classroom is dark and a person is detected, the lights turn ON.
4. The temperature sensor measures temperature and humidity.
5. When the temperature exceeds the programmed threshold, the fan turns ON.
6. The LCD displays temperature and system status.
7. The web dashboard allows users to monitor sensor readings and control lights and fans manually or automatically.

## 6. System Architecture

The ESP32 acts as the main controller. It receives information from sensors, processes the readings and controls the connected output devices.

## 7. Project Results and Output

The following images show the actual dashboard, simulation results and hardware prototype of the Smart Classroom Automation System.

### 7.1 Automatic Mode – Dashboard Output

The dashboard displays sensor readings, room conditions and output status. In automatic mode, the system controls the lights and fan based on sensor inputs.

![Automatic Mode Dashboard](images/dashboard_automatic.png)

### 7.2 Manual Mode – Dashboard Output

Manual mode allows users to control classroom lighting and fan operation through dashboard buttons.

![Manual Mode Dashboard](images/dashboard_manual.png)

### 7.3 Cool Temperature Simulation

In the cool temperature condition, the sensor records 12.9°C temperature and 43.0% humidity. The LCD displays COOL and the fan remains OFF.

![Cool Temperature Simulation](images/cool_temperature_simulation.png)

### 7.4 High Temperature Simulation

When the temperature reaches 46.9°C, the system detects a high-temperature condition and activates the fan.

![High Temperature Simulation](images/high_temperature_simulation.png)

### 7.5 High Temperature Output

The LCD displays the HOT condition and Fan ON status. The Serial Monitor also reports the high-temperature alert.

![High Temperature Output](images/high_temperature_output.png)

### 7.6 PIR Motion Detection Simulation

When the PIR sensor detects motion, the system reports motion detection and starts the programmed occupancy time window. The LCD displays the OCCUPIED status.

![PIR Motion Detection](images/pir_motion_simulation.png)

### 7.7 Hardware Prototype

The actual hardware prototype integrates the ESP32, sensors, relay modules, LCD and other connected components.

![Hardware Prototype](images/hardware_prototype.png)

### 7.8 LCD Display Output

The LCD displays the temperature and the operating status of the classroom system.

![LCD Output](images/lcd_output.png)

## 8. Testing and Validation

The system was tested under different operating conditions to verify its functionality.

| Test | Input Condition | Observed Result |
|---|---|---|
| Temperature Test 1 | 12.9°C | COOL, Fan OFF |
| Temperature Test 2 | 46.9°C | HOT, Fan ON |
| PIR Test | Motion detected | Occupied status displayed |
| LCD Test | Sensor readings | Information displayed |
| Dashboard Test | Automatic mode | Sensor-based control |
| Dashboard Test | Manual mode | Manual control through buttons |

## 9. Advantages

- Automatic sensor-based control.
- Manual control through the web dashboard.
- Reduces unnecessary electricity consumption.
- Remote monitoring of classroom conditions.
- Real-time LCD monitoring.
- Easy simulation and testing.

## 10. Applications

- Smart classrooms.
- Educational institutions.
- Smart offices.
- Energy-efficient buildings.
- Motion-based lighting systems.
- Temperature-based cooling automation.

## 11. Limitations

- Temperature monitoring depends on sensor accuracy.
- PIR sensors may not detect a stationary person.
- Sensor readings may vary with environmental conditions.
- Dashboard operation depends on network connectivity.
- The system requires a continuous power supply.

## 12. Conclusion

The Smart Classroom Automation System using ESP32 provides an automated and energy-efficient solution for classroom management.

By integrating sensors, an LCD, relay modules and IoT technology, the system helps control classroom appliances and monitor environmental conditions.

The simulation and hardware results demonstrate temperature-based fan control, motion detection, LCD output and dashboard operation.

## 13. Project Documentation

This project is organized into four tasks:

- Task 1 – Project Study and Company Analysis.
- Task 2 – Conceptual Design.
- Task 3 – Detailed Design.
- Task 4 – Prototype Implementation and Testing.
