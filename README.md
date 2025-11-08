# IoT-Based Smart Farming System

This project demonstrates a smart farming solution using an ESP32 microcontroller to monitor soil moisture, temperature, and humidity. The system is designed to help farmers in remote areas optimize irrigation and prevent crop loss by providing real-time data.

## Problem Statement

Farmers in remote areas often lack access to sophisticated monitoring systems for their crops. This can lead to inefficient water usage and potential crop loss due to suboptimal environmental conditions.

## Solution

This project uses the following components to create a simulated smart farming environment in Wokwi:

*   **ESP32:** A low-power microcontroller with built-in Wi-Fi and Bluetooth.
*   **DHT22 Sensor:** Measures temperature and humidity.
*   **Soil Moisture Sensor:** Measures the moisture content of the soil.

The ESP32 collects data from the sensors and can be programmed to send this data to a cloud dashboard via MQTT or HTTP. It can also be configured to trigger alerts or activate an irrigation system automatically when predefined thresholds are crossed.

## Learning Outcomes

*   Understanding sensor integration with a microcontroller.
*   Learning about IoT communication protocols like MQTT and HTTP.
*   Implementing edge-based decision-making for automation.

## How to Use

1.  Open this project in Wokwi.
2.  The `assignment2_vishal.ino` file contains the Arduino code for the ESP32.
3.  The `diagram.json` file defines the virtual hardware setup in the Wokwi simulator.
4.  Start the simulation to see the sensor data being read and displayed in the serial monitor.
