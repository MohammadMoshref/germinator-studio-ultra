# Experiment records

![Live status and periodic record paths](../assets/recording.png)

The ESP32 stores records in LittleFS even when the browser and Windows client are closed. The operator chooses a logging interval between 1 and 1,000 minutes. At the five-minute default, a continuous 24-hour run has 288 scheduled sample intervals.

| Record fields | Interpretation |
| --- | --- |
| Date and time | Device timestamp using the real-time clock and network time synchronization. |
| Temperature and humidity | Chamber measurements, in degrees Celsius and percent relative humidity. |
| Active stage and setpoints | Program context for interpreting each measurement. |
| Light and light target | Lighting configuration expressed as a percentage. The record does not establish measured illuminance. |
| Elapsed time and cycle count | Position within the experiment when the sample was recorded. |

## Reviewing a transition

When a target changes, identify the first row in the new stage, then follow the measured values in subsequent rows. The interval limits what the exported data can resolve. A short excursion between scheduled samples may be visible to a live observer yet absent from the CSV.

The operator can retrieve records as CSV data in a ZIP export. Current test details carry experiment metadata separately from the time series.

[System architecture](architecture.md) · [Project overview](../README.md)
