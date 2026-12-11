# Hybrid IoT–EPANET Approach for Real-Time Anomaly Detection in Underground Water Pipelines

**Release: v1.0.0**

## Overview

This project presents a simulation-based approach for detecting anomalies and potential leaks in underground water distribution pipelines using pressure and flow measurements.

The proposed architecture integrates hydraulic network modelling using EPANET, an Arduino-based sensor unit simulated in Proteus, and extended hydraulic evaluation using WNTR.

The sensor unit uses:

- Arduino Uno
- MPX4115 pressure sensor
- YF-S201 flow sensor

Pressure and flow thresholds are derived from normal and leak operating conditions in EPANET and manually transferred into the Arduino decision logic.

The system identifies normal conditions, low-pressure conditions, high-flow conditions, and combined anomalies.

The study also evaluates statistical and machine-learning-based detection techniques under varying water demand and sensor noise conditions.

## Key Techniques

- **Hydraulic Network Modelling:** EPANET is used to model water distribution networks, junction demands, pipe characteristics, and leak conditions.
- **Leak Simulation:** Leak discharge is modelled using the emitter relationship:

  Q = C × P^0.5

  where C = 2 in the reported leak scenarios.
- **Threshold-Based Detection:** Normal and leak measurements are used to calculate fixed detection thresholds.
- **Embedded Decision Logic:** Arduino compares incoming sensor values against predefined thresholds.
- **Circuit Simulation:** Proteus is used to simulate the Arduino and connected sensor inputs.
- **Extended Hydraulic Simulation:** WNTR is used to evaluate demand variations, sensor noise, and different leak magnitudes.
- **Machine Learning:** Random Forest and Isolation Forest are evaluated alongside threshold-based methods.
- **Sensor Contribution Analysis:** Pressure-only, flow-only, and combined measurements are compared.

## Technologies Used

| Technology | Purpose |
|---|---|
| EPANET 2.0 | Water distribution network simulation |
| WNTR | Extended hydraulic modelling |
| Arduino Uno | Embedded sensor and detection logic |
| Proteus | Circuit simulation |
| Python | Data analysis and model evaluation |
| scikit-learn | Random Forest and Isolation Forest |
| MPX4115 | Pressure measurement |
| YF-S201 | Flow measurement |

### References

- [EPANET - US EPA](https://www.epa.gov/water-research/epanet)
- [WNTR Documentation](https://wntr.readthedocs.io/)
- [WNTR GitHub Repository](https://github.com/USEPA/WNTR)
- [Arduino Documentation](https://docs.arduino.cc/)
- [Arduino Uno Rev3](https://docs.arduino.cc/hardware/uno-rev3/)
- [Proteus Design Suite](https://www.labcenter.com/)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Python Documentation](https://docs.python.org/3/)

## System Architecture

The project consists of three major components.

### 1. Hydraulic Network Simulation

- Four water distribution networks are modelled using EPANET.
- Normal operating conditions are simulated.
- Leak conditions are introduced at selected junctions.
- Pressure and flow measurements are extracted.
- Threshold values are calculated from normal and leak conditions.

### 2. Embedded Sensor Unit

The Arduino Uno receives simulated sensor readings from:

- MPX4115 pressure sensor.
- YF-S201 flow sensor.

The readings are compared against predefined thresholds.

The system classifies conditions into:

- NORMAL
- LEAK DETECTED - LOW PRESSURE
- LEAK DETECTED - HIGH FLOW
- Combined high-flow and low-pressure condition

The detection output is displayed through the serial monitor or LCD.

### 3. Extended Analysis and Dashboard

WNTR is used to reconstruct hydraulic scenarios under:

- Diurnal demand variation.
- Random demand variation.
- Sensor measurement noise.
- Different leak magnitudes.

A prototype web dashboard is also described for visualizing network topology, infrastructure statistics, sensor readings, and risk states.

The dashboard is not integrated with live sensor data.

## Reported Results

At a leak magnitude of 4 L/s, the detailed report presents the following detection rates:

| Detection Method | Detection Rate |
|---|---:|
| Midpoint Threshold | 10% |
| Fixed Band | 47% |
| Isolation Forest | 54% |
| Random Forest | 91% |
| Hour-of-Day Band | 99% |

The hour-of-day statistical band performs best in the reported comparison.

The analysis also indicates that flow measurements carry most of the detection information, while pressure measurements provide a comparatively smaller improvement when inlet-flow measurements are available.

**Note:** The report's abstract and detailed results contain differing false-alarm-rate figures. These should be checked against the final experimental results before publishing a definitive value.
## Limitations

- The study is simulation-based.
- Physical sensor deployment and field validation have not been performed.
- Pressure and flow thresholds are manually transferred from EPANET to the Arduino program.
- The MPX4115 sensor may not be suitable for direct deployment in large water pipelines without appropriate pressure-interface design.
- The dashboard is not connected to live sensor data.
- Small leaks and real-world demand variations require further investigation.

## Release Notes

### v1.0.0
- Initial documentation release.
- Documented EPANET modelling, Arduino-based detection, Proteus simulation, WNTR evaluation, and machine-learning comparisons.
