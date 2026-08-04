# Automated-Virtual-VRU-Verification-and-Validation

Author: Saikiran Arakeri, HAN University of Applied Sciences<br />
E-mail: saikiranarakeri99@gmail.com<br />
Date: 10/01/2026<br />

Master's thesis project (HAN UAS, CORDS-VTS): Reproducible, open-source workflow for Vulnerable Road Users (VRU) safety Verification & Validation (V&V) in autonomous systems using CARLA 10.0 + ScenarioRunner. AEB tests are performed in outdoor and indoor scenarios via parameterized OpenSCENARIO files, KPIs are validated and fault injection is performed.

Acronyms<br />
VRU - Vulnerable Road User<br />
V&V - Verification & Validation <br />
ADS - Automated Driving Systems<br />
AEB - Automatic Emergency Braking<br />
KPI - Key Performance Indicator<br />
ODD - Operational Design Domain.<br />

<h3>Overview</h3>
This repository contains the implementation developed for the the verification and validation of autonomous driving systems using CARLA-UE5.

The project focuses on creating an automated framework for scenario based testing of VRU interactions. The framework enables researchers to generate driving scenarios, execute simulations, collect vehicle and sensor data, and evaluate safety using predefined KPIs.

The objective is to reduce manual scenario creation while providing a repeatable and scalable workflow for validating autonomous vehicle behaviour in both indoor and outdoor environments.


<h3>Objectives</h3>
- Develop an automated workflow for scenario based verification & validation.<br />
- Generate parameterized OpenSCENARIO test cases.<br />
- Execute scenarios automatically in CARLA using ScenarioRunner.<br />
- Log simulation data during execution, and evaluate vehicle behaviour against pre-defined KPIs.
- Demonstrate indoor and outdoor validation workflows.


<h3>Key Outcomes:</h3>
- **Outdoor:** Tests pass for speed <5.5 m/s (TTC>1s, no collision);<br />
- **Indoor:** Radar model limitations on skeletal VRUs hinder the tests.<br />
- Automation: Python generation file -> execute -> simulate -> log data -> KPI validation

<h3>Pre-Requisites</h3>
1. CARLA UE5, version 0.10: https://carla-ue5.readthedocs.io/en/latest/<br />
2. ScenarioRunner, version 0.9.16: https://github.com/carla-simulator/scenario_runner<br />
3. OpenSCENARIO, version 1.0: https://www.asam.net/standards/detail/openscenario-xml/<br />

<h3>Workflow</h3>
1. Create a base OpenSCENARIO template.<br />
2. Parameterize scenario variables (vehicle speed, pedestrian speed, spawn positions, etc.).<br />
3. Automatically generate new .xosc file. <br />
4. Execute the generated scenario using ScenarioRunner. <br />
5. Log vehicle state  during simulation.<br />
6. Compute safety KPIs.<br />
7. Store results for analysis.<br />
8. Evaluate Pass/Fail criteria.
9. Grow the database of simulated scenarios.<br />

<h3>Scenario Types:</h3>

**Outdoor Scenarios** <br />
- Single VRU crossing<br />
- Multiple VRU interactions<br />
- Occluded VRU scenarios<br />
- Speed variation scenarios<br />

**Indoor Scenarios**<br />
- Warehouse  environment<br />
- Static obstacle detection<br />
- Occluded VRU  detection<br />

<h3>Research Contributions</h3><br />
- An automated V&V workflow for CARLA UE5.<br />
- Automated OpenSCENARIO parameterization and scenario execution.<br />
- Automated Data logging and KPI evaluation.<br />
- Indoor VRU validation scenarios.<br />
- A reusable open-source framework for future development and research.<br />

<h3>Current Limitations</h3><br />
- Undesirable vehicle braking profile.<br />
- Focus on AEB only.<br />
- Limited weather variation.<br />
- Dependence on ODD.<br />
