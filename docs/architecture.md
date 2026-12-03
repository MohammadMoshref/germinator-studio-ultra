# System architecture

![Chamber architecture](../assets/architecture.png)

## The control boundary

The sensor board measures air temperature and relative humidity. The STM32H743 runs the four-stage program, compares readings with the active targets and coordinates heating, cooling, humidification and lighting. The 7-inch, 800 × 480 capacitive touchscreen gives the operator local access to chamber settings and status.

![TouchGFX home-screen design reference](../assets/instrument-hmi.png)

## Crossing the network boundary

UART carries settings and operating status between the controller and ESP32. The gateway offers a local web interface through its access point or the site network. Remote supervision uses an MQTT broker over TLS. The Windows application synchronizes current settings after connecting.

## A clock issue found during integration

When the workstation clock differed from the device clock, a desktop freshness check could discard valid status updates. The documented desktop revision separated elapsed-time checks from the timestamp attached to an experiment record. The project handoff recorded source-level checks and left runtime acceptance of that revision open.

[Experiment records](experiment-records.md) · [Project overview](../README.md)
