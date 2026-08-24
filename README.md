# Final Update

This is my final GSoC 2026 update for the ArduPilot Log Analysis project.

My midterm update covered the log extractor, flight-duration handling, data-quality validation, and the first subsystem quality models. Since then, the project moved from that foundation into real analysis modules, integrated fully into ArduPilot Methodic Configurator, using the vehicle configuration and configuration step information that already exists there.

![Workflow|587x499]()<img width="5705" height="4857" alt="Flight Controller Telemetry-2026-08-24-152213" src="https://github.com/user-attachments/assets/e6981bca-5879-4edd-aed0-e87f4836057f" />



### Quality checks with Analysis

The quality layer determines whether a subsystem has enough usable data for analysis. Four subsystems now go beyond the quality check into analysis:

1.  **Battery:** capacity usage, voltage extremes, power efficiency, failsafe threshold ordering, and validation of battery parameters against `vehicle_components`, including the distinction between manually set values and values later replaced by actual measurements. 
Voltage is flagged if it spikes to 20% above `MOT_BAT_VOLT_MAX` or sags to 20% below `MOT_BAT_VOLT_MIN`, and capacity retention is flagged if consumption exceeds 100% of `BATT_CAPACITY`, since either points at a misconfigured value rather than the battery itself. For example, `MOT_BAT_VOLT_MAX` is initially set as a first approximation based on the battery manufacturer's specifications.
 Later, in step 24, it is replaced by an actual measurement taken from the vehicle after a flight. The analysis therefore does not treat the difference as a configuration error or recommend reverting to the earlier theoretical value.

2. **ESC:** `MOT_SPIN_MIN` and `MOT_SPIN_ARM` margin, effective DShot rate, zero-RPM detection during armed periods, and per-output current imbalance. `MOT_SPIN_MIN` is required to be at least 0.03 above `MOT_SPIN_ARM`, and the effective DShot output rate, `SCHED_LOOP_RATE` times the `SERVO_DSHOT_RATE` multiplier, is flagged at or below 1000Hz. 
The current imbalance check sorts the per-output average currents and checks whether the largest gap is significantly larger than the others, allowing it to adapt to the vehicle. 
A distinction is a vehicle's ESCs as "functioning well" while also saying ESC telemetry needed reconfiguring, for a flight where ESC telemetry had simply never been logged at all. The vehicle's notch filter was set to track ESC telemetry RPM, so with no telemetry it could not track motor noise, and that noise reached the controller unfiltered.

3. **IMU:** temperature calibration state, the accelerometer and gyroscope calibration prerequisite, temperature range, and calibration coverage. A calibration spread below 10°C fails and is flagged as needing recalibration, a spread between 10°C and 25°C meets the minimum but is flagged as below the recommended range, and a coldest recorded point above 0°C is flagged with a recommendation to cool the flight controller down to around -10°C before starting.
 One check specifically guards against a calibration that looks complete but is not trustworthy. `INS_TCALn_ENABLE` can report a calibrated state even when the underlying accelerometer and gyroscope calibration was never actually performed.

4. **Vibration:** A peak at or above 60 m/s/s is reported as a level where position or altitude hold problems are nearly always present, while a peak between 30 and 60 m/s/s is reported as a level that may cause those problems.

The quality layer runs first for every subsystem and determines whether the corresponding analysis can be performed. The analysis models use the existing AMC configuration steps and vehicle component data for vehicle-specific information instead of maintaining a separate description of the vehicle.

### Analysis to configuration

The analysis is also connected back to the corresponding AMC configuration step. When a finding is associated with a configuration step, the frontend provides a **Go to step** button. Selecting it takes the user directly to the relevant step in the Methodic Configurator, where the associated parameters can be reviewed and changed.

![image|690x370]<img width="1432" height="769" alt="Screenshot 2026-08-24 at 11 32 50 PM" src="https://github.com/user-attachments/assets/a17db90a-0fb0-4f13-a503-19bfc4ae1413" />




This connects the analysis result to the existing AMC configuration workflow instead of only reporting a problem. The analysis identifies the condition, provides the relevant parameter and configuration-step information, and AMC provides the place where the user can act on it.

## Demonstration
[grid]
![Analysis Button|690x367]()<img width="1437" height="765" alt="Screenshot 2026-08-25 at 12 13 54 AM" src="https://github.com/user-attachments/assets/ea7455d7-9f4b-47b3-a32d-fdbe435a17e9" />

![Hardware Report|690x366]()<img width="2880" height="1531" alt="image" src="https://github.com/user-attachments/assets/5bd95967-1e6e-49c6-a941-02f5794ec889" />

[/grid]

Also tested the analysis starting from a completely unconfigured vehicle.
Analysis result of a default log.

[grid]
![default2|690x368]()<img width="1437" height="767" alt="Screenshot 2026-08-24 at 11 32 08 PM" src="https://github.com/user-attachments/assets/65130648-4d9b-42d4-83f8-c93590d72a33" />

![default3|690x368]()<img width="1436" height="766" alt="Screenshot 2026-08-24 at 11 32 35 PM" src="https://github.com/user-attachments/assets/30c23c38-c8ad-4df6-8dc6-9ab83207d813" />
[/grid]


This is useful for testing how the quality and pending analyses behave when configuration and logging prerequisites have not yet been set up.


## Demonstration: IMU temperature calibration

I tested the IMU temperature analysis using a deliberately poor temperature-calibration log from my own vehicle.

I ran the calibration without cooling the flight controller down first.

For IMU 1, the coldest recorded temperature was **33.3°C**, with a total calibration spread of **14.5°C**.

For IMU 2, the coldest recorded temperature was **32.9°C**, with a spread of **14.8°C**.

Both spreads meet the 10°C minimum required for the calibration but are below the 25°C recommended range. The coldest temperatures are also above freezing.

The analysis detected these conditions and reported them with the actual values from the log.

![IMU temperature calibration graph|690x261]()<img width="1277" height="485" alt="Screenshot 2026-08-24 at 8 19 51 PM" src="https://github.com/user-attachments/assets/1232246c-07e9-4f9d-ba0e-b0cf6feeda88" />



![Analysis result for the IMU Temp flight|690x367]()<img width="2850" height="1520" alt="image" src="https://github.com/user-attachments/assets/f5128638-0fa7-415c-a871-c82dcbe0aaa2" />


## Structured results and frontend

Analysis results are combined into a single JSON report validated against a defined schema.

The report contains:

* Flight information
* Vehicle components
* Data-quality results
* Analysis results
* Pending analyses with their reasons
* Related configuration steps
* Related parameters

Every finding embeds its own documentation instead of only returning a parameter name or step filename.

A `step_info` section provides information and links from the corresponding configuration step, while `param_info` provides the parameter name, documentation, range and units from `apm.pdef.xml`.

This information is not hardcoded into the analysis modules. It is taken from the existing AMC configuration data, so changes to that data are reflected in the report.

The AMC frontend can browse the results by subsystem. Selecting a subsystem shows its documentation links, hardware and connection information, quality result and analysis findings.

A separate tuning graph reads `tuning_report.csv` and displays parameter changes trend across configuration steps.

![tuning_report_graph|690x366]()<img width="1810" height="1466" alt="image" src="https://github.com/user-attachments/assets/7b5101fd-a1f6-4037-9e15-ec9f73dfd07a" />




## Local LLM

A local **Qwen2.5-3B-Instruct Q4_K_M** model is being tested through `llama-cpp-python`.

The model receives the structured analysis report and not  the raw `.bin` log. Its purpose is to explain findings that have already been produced by the deterministic analysis and connect them with the relevant configuration steps and documentation.

During testing, the model initially had problems with pending results. If a subsystem only had a quality result, the model could sometimes interpret it as a successful analysis. Adding a real reason to every pending result and explicitly treating pending as "not analysed" fixed most of this problem.

I also found that a growing conversation history combined with a large JSON report caused the 3B model to sometimes contradict itself. Making each question an independent call and sending only the report sections relevant to that question worked better.

Only four subsystems currently have detailed analysis behind them. Results for the other subsystems are based on quality checks, so the LLM should not be treated as having detailed diagnostic information for them yet.

The deterministic analysis remains responsible for detecting and measuring conditions. The LLM is an explanation layer on top of those results.

The LLM feature is not yet available in the current AMC release. It is being developed separately from the core analysis modules. Here is a snippet:

![LLM_Snippet|617x500]()<img width="2048" height="1129" alt="image" src="https://github.com/user-attachments/assets/d5e50efb-2cec-4480-855a-bd9c388be28b" />



## What remains

The current framework also contains quality checks, without detailed analysis yet, for:

* GPS
* FFT
* Errors
* Performance Monitor
* Arming
* Flight Mode

Severity classification for individual findings also remains to be implemented properly rather than using the static legend currently shown in the frontend.

The remaining work is to expand the analysis coverage, improve the existing analysis, and test the system with more real data.

## The vehicle behind the logs

I also built a 5-inch quad during GSoC to provide controlled flight logs for this work.

Its configuration, calibration history, tuning parameters and tuning results are maintained using ArduPilot Methodic Configurator in a separate repository:

[AMC_Drone_Mark5](https://github.com/OmkarSarkar204/AMC_Drone_Mark5)

![image|666x500]()<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/d92bc322-bc2e-489c-881f-963360ed459f" />



## Closing

My original proposal focused more on the complete diagnostic system. A large part of the work during GSoC instead went into building the foundation required for that system: the extractor, quality layer, reusable analysis models, structured results, vehicle context and AMC integration.

The current system provides a path from a flight log to a structured, subsystem-specific result and then to an explanation of that result.

I will continue expanding the analysis coverage, improving the existing checks and testing them with more real flight data after GSoC.

***I would like to thank @amilcarlucas and @NDev for their guidance throughout the project. Their feedback, code review, were very important in improving the correctness of the checks.***

***A huge thanks to Patrick Hinchley for providing real flight logs, and to the whole ArduPilot community.***

## Project

Development repo:

[ArduPilot Log Analysis](https://github.com/OmkarSarkar204/Ardupilot_Log_Analysis)

The work is being integrated into:

[ArduPilot Methodic Configurator](https://github.com/ArduPilot/MethodicConfigurator)
