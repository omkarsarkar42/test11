# Final Update

This is my final GSoC 2026 update for the ArduPilot Log Analysis project.

My midterm update covered the log extractor, flight-duration handling, data-quality validation, and the first subsystem quality models. Since then work has been done on, analysis modules which can use the vehicle configuration and configuration step information already available in AMC.

## Quality checks with Analysis

The quality layer determines whether a subsystem has enough usable data for analysis. Four subsystems now go beyond the quality check into detailed analysis:

- **Battery:** capacity usage, voltage extremes, power efficiency, failsafe threshold ordering, and validation of battery parameters against `vehicle_components`.
- **ESC:** `MOT_SPIN_MIN` and `MOT_SPIN_ARM` margin, effective DShot rate, zero-RPM detection during armed periods, and per-output current imbalance.
- **IMU:** temperature calibration state, calibration prerequisites, temperature range and calibration coverage.
- **Vibration:** vibration levels on all three axes and accelerometer clipping.

The quality layer runs first and determines whether the corresponding analysis can be performed.

The analysis models use the existing AMC configuration steps and vehicle component data for  vehicle specific information.

## IMU temperature calibration experiment

I also tested the IMU temperature analysis using a deliberately poor temperature log.

The log contained valid IMU data, so the quality check passed:

IMU data present and good for analysis

The analysis then examined the actual temperature range recorded during calibration.

For IMU 1, the coldest recorded temperature was 33.3°C, with a total calibration spread of only 14.5°C:

For IMU 2, the coldest recorded temperature was 32.9°C, with a spread of 14.8°C:

The frontend then presents these findings under the IMU section.

![IMU temperature calibration graph|690x261]()
<img width="1277" height="485" alt="Screenshot 2026-08-24 at 8 19 51 PM" src="https://github.com/user-attachments/assets/b454013b-b3f1-4e57-a0f4-58e3f765416b" />

![Analysis result for the IMU Temp flight|690x367]()
<img width="2048" height="1091" alt="image" src="https://github.com/user-attachments/assets/311ed17f-7a6f-4ee3-9690-01faf786a12f" />



## Structured results and frontend

Analysis results are now combined into a single JSON report against a defined schema.

The report contains:

* Flight information
* Vehicle components
* Data-quality results
* Analysis results
* Pending analyses
* Related configuration steps
* Related parameters

The report also uses existing AMC metadata to provide useful context around a finding.

A `step_info` section can provide information and links from the corresponding configuration step, while `param_info` can provide the parameter name, documentation, range and units from `apm.pdef.xml`.

The AMC frontend can browse the results by subsystem. Selecting a subsystem shows its documentation links, hardware and connection information, quality result and analysis findings.

***A separate tuning graph reads `tuning_report.csv` and displays parameter changes across configuration steps.***

## Local LLM

A local **Qwen2.5-3B-Instruct** model with Q4_K_M quantization is being tested through `llama-cpp-python`.

The model receives the structured analysis report rather than the raw `.bin` log.

The purpose of this layer is to explain existing deterministic analysis results and connect them with the relevant vehicle configuration and documentation.

During testing, the model showed limitations when given a large report together with a growing conversation history. We also can't trust the AI response now as it only has info for a few systems only, as the number of subsystem increases the LLM response confidence will also increase.

*The deterministic analysis therefore remains responsible for detecting and measuring conditions, while the LLM acts as an explanation layer.*

(The LLM feature is not yet available to use in the latest AMC version, but it will come out soon
but here is a snippet 
![image|617x500]()
<img width="1810" height="1466" alt="image" src="https://github.com/user-attachments/assets/a9950865-af0f-4a09-b18e-b611c370cac5" />
.)

## What remains

The current framework also contains quality checks for:

* GPS
* FFT
* Errors
* Performance Monitor
* Arming
* Flight Mode

These currently have quality checks but do not yet have detailed analysis modules.

Severity classification for individual findings also remains to be implemented properly.

The tuning graph and LLM work are being developed separately from the core analysis modules so that the underlying analysis can be reviewed independently.

## What's Still Left

My original proposal focused more on the complete diagnostic system. A large part of this work instead went into building the foundation required for that system: the extractor, quality layer, reusable analysis models, structured results, vehicle context and AMC integration.

The current system provides a complete path from a flight log to a structured, subsystem-specific result.

The remaining work is to expand the analysis coverage, improve the analysis and test the system with real.

I also built a 5 inch quad during GSoC to provide controlled flight logs for this work.

![image|666x500]()
<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/bf87cbf4-adfe-424d-816a-b728be92dcd6" />


Its configuration, calibration history, tuning parameters, and tuning results are maintained using ArduPilot Methodic Configurator in a separate repository: https://github.com/OmkarSarkar204/AMC_Drone_Mark5

I will continue working on these after GSoC.

*I would like to thank @amilcarlucas and @NDev for their guidance throughout the project. Their feedbacks were particularly important in improving the correctness of the checks.*

*A Huge thanks again to Patrick Hinchley, for providing the logs and the whole ArduPilot Community. Thank You!!*

## Project

Development repository:

[ArduPilot Log Analysis](https://github.com/OmkarSarkar204/Ardupilot_Log_Analysis)

The work is being integrated into:

[ArduPilot Methodic Configurator](https://github.com/ArduPilot/MethodicConfigurator)
