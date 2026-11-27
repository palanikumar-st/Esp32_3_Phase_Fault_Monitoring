# ESP32 Three-Phase Fault Monitoring Prototype

An ESP32-based prototype for monitoring voltage, current, and frequency across three channels labeled R, Y, and B. The ESP32 checks each channel against configurable limits, issues a relay trip command when it detects a fault, and publishes readings and relay status to a web dashboard over Wi-Fi.

## Hardware Prototype

![ESP32 prototype with voltage sensors, current sensors, and relay modules](images/Three_Phase_Monitoring.jpg)

The prototype uses an ESP32, three ACS712 current sensor modules, three ZMPT101B voltage sensor modules, and three relay channels. Each phase has its own sensor inputs and relay output.

## How It Works

The ESP32 samples the analog signals from the current and voltage sensors. The firmware converts those samples into current and voltage readings and estimates frequency using zero-crossing detection. It compares each channel's readings against the configured limits to detect overcurrent, undervoltage, overvoltage, underfrequency, or overfrequency.

When a channel crosses a limit, the firmware commands the corresponding relay to trip and sends the fault reason to the dashboard. The dashboard shows the overall system status along with the readings, relay state, and reported fault for each phase.

## Dashboard

### Normal-operation demo

![Normal-operation dashboard mockup with all three relays off](images/dashboard-normal-demo.png)

This mockup uses sample readings within the configured limits to illustrate the normal dashboard state. All three channels show **RELAY OFF**, meaning the firmware is not commanding a trip.

### Fault view

![Dashboard showing a system fault and tripped relay states](images/Three_Phase_Dashboard.jpg)

The original dashboard capture shows how the interface reports faults. The R and Y cards display **OVERCURRENT**, and the B card displays **OVERVOLTAGE**. All three cards show **RELAY TRIPPED**. These are the readings and states displayed by the dashboard in that capture.

## Configured Limits

| Parameter | Limit |
| --- | --- |
| Maximum current | 10.0 A |
| Minimum voltage | 200 V |
| Maximum voltage | 230 V |
| Minimum frequency | 49 Hz |
| Maximum frequency | 51 Hz |

## Simulation and Documentation

The project report documents the circuit, the per-channel fault logic, and the relay responses observed in Wokwi. This project is an educational monitoring and relay-control prototype. The documented validation covers simulation behavior.

[Read the full project report](docs/3_Phase_Fault_Monitoring_Report.pdf)
