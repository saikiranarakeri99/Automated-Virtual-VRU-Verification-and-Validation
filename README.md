# Automated-Virtual-VRU-Verification-and-Validation

Author: Saikiran Arakeri, HAN University of Applied Sciences
E-mail: saikiranarakeri99@gmail.com

Master's thesis project (HAN UAS, CORDS-VTS): Reproducible, open-source workflow for Vulnerable Road Users (VRU) safety Verification & Validation (V&V) in autonomous systems using CARLA 10.0 + ScenarioRunner. AEB tests are performed in outdoor and indoor scenarios via parameterized OpenSCENARIO files, KPIs are validated and fault injection is perfomed.



**Key Outcomes:**
-**Outdoor:** Tests pass for speed <5.5 m/s (TTC>1s, no collision);
-**Indoor:** Radar model limitations on skeletal VRUs hinder the tests.
-Automation: Python generation file -> execute -> simulate -> log data -> KPI validation

##Pre-Requisites##
1. CARLA UE5, version 0.10: https://carla-ue5.readthedocs.io/en/latest/
2. ScenarioRunner, version 0.9.16: https://github.com/carla-simulator/scenario_runner
3. OpenSCENARIO, version 1.0: https://www.asam.net/standards/detail/openscenario-xml/ 
