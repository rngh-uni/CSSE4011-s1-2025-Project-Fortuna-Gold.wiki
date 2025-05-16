``# Project Description
The project idea centers on developing a mobile environmental monitoring system, initially envisioned as an RC car but scalable to aerial drones. The Unmanned Ground Vehicle (UGV), will be equipped with a mobile node (Thingy52) that will collect critical environmental data via the onboard sensors (CO2, TVOC, humidity and temperature). The mobile node will transmit sensor data via bluetooth to a base node (nrf52840 dk) where it's processed and visualized via the viewer (M5 Core2). The base node will forward this data over to the server (PC) via serial communication. To ensure data integrity and trustworthiness, particularly for regulatory and scientific purposes, the server will record the sensor data on an IoT blockchain, which will be viewable via a web dashboard. In practical scaled applications long-range communication methods such as radio telemetry or cellular, would need to be implemented as an alternative to bluetooth communication and additional environmental sensors (PM2.5/ozone/NO2/SO2) could be connected to the mobile node to increase the exhaustiveness of the data collected.

This approach enables efficient data collection in diverse and challenging environments, offering a cost-effective alternative to traditional monitoring stations. For instance, government agencies can use such a system for nationwide air quality monitoring, as demonstrated by programs like those of TERN, which employs drones for detailed ecosystem mapping and monitoring (https://www.tern.org.au/ecosystem-mapping-with-drone-remote-sensing/). The integration of blockchain technology enhances the reliability and transparency of the collected data, making it suitable for applications in regulatory compliance and scientific research. In a scaled application, this project would see an array of UGV’s or aerial drones being deployed each with their own base node, this approach would take advantage of the decentralised nature of blockchain data management systems to boost the integrity of the recorded data.

Finally, the Mobile node will have 2 configurable modes of operation: Discrete and Continuous. In the discrete mode, the mobile node will wait to receive a signal from the base node before collecting and transmitting sensor data. In the Continuous mode, the mobile node will continuously collect and transmit the sensor data to the base node.
# System Overview

# DIKW Pyramid

![dikw_diagram](https://github.com/user-attachments/assets/003d3dcc-44cd-4198-9252-87f5bd45e78a)

# Sensor Integration
This project will utilise two sensors that are both onboard the Thingy52:
* HTS221
* CCS811

These sensors will collect the following measurements:

  HTS221
* Temperature (°C)
* Humidity (%)

  CCS811

* C02 (ppm)
* TVOC (ppb) 
Both of the sensors can be accessed via the internal I2C bus (I2C_0). The following devices are attached to the bus:

<img width="200" alt="Screenshot 2025-05-16 122544" src="https://github.com/user-attachments/assets/8478cc98-5d1f-40b2-bd44-3da01ef83f06" />

In addition to the raw sensor measurements, each sensor reading will be allocated an ID and a timestamp by the base node. 
# Wireless Network Communications

# Deliverables & Key Performance Indicators (KPI)