# Germinator Studio ULTRA

**Pars Azma Co. · Connected seed-germination chamber**

A seed trial can run for days after the operator closes the dashboard. This instrument keeps environmental control on the chamber controller and records the experiment on an embedded gateway. A touchscreen, a local web interface and a native Windows application give the operator three ways to work with the same run.

[Engineering portfolio (PDF)](docs/engineering-portfolio.pdf) · [System architecture](docs/architecture.md) · [Experiment records](docs/experiment-records.md)

![Pars Azma germination chamber, front and side view](assets/chamber.jpg)

## Inside the instrument

| Subsystem | Engineering responsibility |
| --- | --- |
| STM32F030 sensor board | Acquires chamber temperature and relative humidity from a digital sensor. |
| STM32H743 controller | Runs the stage program and environmental control under FreeRTOS. Drives chamber outputs and the 7-inch TouchGFX interface. |
| ESP32 gateway | Exchanges status and settings over UART, hosts the local web interface, records timed samples and connects to the MQTT broker over TLS. |
| Germinator Studio ULTRA for Windows | Uses C++17, Qt 6 and QML for monitoring, stage setup, alarms, history and report export. Supports English and Persian. |

![Chamber control, gateway and operator interfaces](assets/architecture.png)

## From setup to a recorded trial

1. Configure up to four stages with temperature, humidity, light and cycle settings.
2. Start the program and compare live temperature and humidity with the active targets.
3. Close the desktop or web client. The gateway continues recording at the configured interval.
4. Reconnect and retrieve timestamped records for analysis alongside stage and cycle information.

![Germinator Studio ULTRA home workspace in its disconnected state](assets/windows-workspace.png)

*Windows home-screen design reference. The empty readings show the disconnected state.*

## Engineering decisions

**Two time scales.** The controller supplies telemetry during a run. The logger samples independently at an interval of 1–1,000 minutes, with a five-minute default. A chart update and a stored observation therefore represent different events.

**Local operation.** The chamber controller runs the environmental program. The ESP32 provides direct Wi-Fi access for the local web interface when a site router is unavailable.

**Interpretable records.** Each row carries the active stage and its targets. This lets a reviewer distinguish a programmed transition from a change in measured conditions. Light is reported as a setting.

## Engineering enquiries

Enquiries about embedded instrumentation, electronics R&D and connected laboratory equipment are welcome.

[Contact Mohammad Moshref on LinkedIn](https://www.linkedin.com/in/mohammad-moshref-a86b62247/) for project discussions or engineering consultations.
