# Final Update

This is my final GSoC 2026 update for the ArduPilot Log Analysis project.

My midterm update covered the log extractor, flight-duration handling, data-quality validation, and the first subsystem quality models. Since then, the project moved from that foundation into real analysis modules, integrated fully into ArduPilot Methodic Configurator, using the vehicle configuration and configuration step information that already exists there.

![Workflow|587x499](upload://jby8CHzPt9qwxqhR4oEI0iFFBw6.jpeg)


## Quality checks with Analysis

The quality layer determines whether a subsystem has enough usable data for analysis. Four subsystems now go beyond the quality check into analysis:

* **Battery:** capacity usage, voltage extremes, power efficiency, failsafe threshold ordering, and validation of battery parameters against `vehicle_components`, including the distinction between manually set values and values later replaced by actual measurements. For example, `MOT_BAT_VOLT_MAX` is initially set as a first approximation based on the battery manufacturer's specifications. Later, in step 24, it is replaced by an actual measurement taken from the vehicle after a flight. The analysis therefore does not treat the difference as a configuration error or recommend reverting to the earlier theoretical value.

* **ESC:** `MOT_SPIN_MIN` and `MOT_SPIN_ARM` margin, effective DShot rate, zero-RPM detection during armed periods, and per-output current imbalance. The current imbalance check has no fixed amp threshold. It sorts the per-output average currents and checks whether the largest gap is significantly larger than the others, allowing it to adapt to the vehicle.

* **IMU:** temperature calibration state, the accelerometer and gyroscope calibration prerequisite, temperature range, and calibration coverage.

* **Vibration:** vibration levels on all three axes, checked against thresholds from ArduPilot's guide on diagnosing common log problems, and accelerometer clipping.

The quality layer runs first for every subsystem and determines whether the corresponding analysis can be performed. The analysis models use the existing AMC configuration steps and vehicle component data for vehicle-specific information instead of maintaining a separate description of the vehicle.


## Demonstration
[grid]
![Analysis Button|690x367](upload://wwBxXHBAJu9rG0ylX1mH46NZHzk.jpeg)
![Hardware Report|690x366](upload://iY5sIJ8TJ9K3oYQYcSzu1lV3779.jpeg)
[/grid]

Also tested the analysis starting from a completely unconfigured vehicle.
Analysis result of a default log.

[grid]
![default1|690x370](upload://y5y7n3iLFl9PgKIhgVW8yZ48xel.jpeg)
![default2|690x368](upload://jRo3kkW7aHfVsx2Pr9Qwy4kJIoI.jpeg)
![default3|690x368](upload://pqceS3GKICt1ktJX3t7teGK3tDZ.jpeg)
[/grid]


This is useful for testing how the quality and pending analyses behave when configuration and logging prerequisites have not yet been set up.


## Demonstration: IMU temperature calibration

I tested the IMU temperature analysis using a deliberately poor temperature-calibration log from my own vehicle.

I ran the calibration without cooling the flight controller down first.

For IMU 1, the coldest recorded temperature was **33.3°C**, with a total calibration spread of **14.5°C**.

For IMU 2, the coldest recorded temperature was **32.9°C**, with a spread of **14.8°C**.

Both spreads meet the 10°C minimum required for the calibration but are below the 25°C recommended range. The coldest temperatures are also above freezing.

The analysis detected these conditions and reported them with the actual values from the log.

![IMU temperature calibration graph|690x261](upload://s9AO6QOhK7acHSc5QAIlVsXTw0p.jpeg)


![Analysis result for the IMU Temp flight|690x367](upload://3W8SC7PBUww3tRKBv82chwaCFRS.jpeg)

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

![tuning_report_graph|690x366](upload://5BY48pKNYZM8Re4cUpDJI23Abk4.jpeg)



## Local LLM

A local **Qwen2.5-3B-Instruct Q4_K_M** model is being tested through `llama-cpp-python`.

The model receives the structured analysis report and not  the raw `.bin` log. Its purpose is to explain findings that have already been produced by the deterministic analysis and connect them with the relevant configuration steps and documentation.

During testing, the model initially had problems with pending results. If a subsystem only had a quality result, the model could sometimes interpret it as a successful analysis. Adding a real reason to every pending result and explicitly treating pending as "not analysed" fixed most of this problem.

I also found that a growing conversation history combined with a large JSON report caused the 3B model to sometimes contradict itself. Making each question an independent call and sending only the report sections relevant to that question worked better.

Only four subsystems currently have detailed analysis behind them. Results for the other subsystems are based on quality checks, so the LLM should not be treated as having detailed diagnostic information for them yet.

The deterministic analysis remains responsible for detecting and measuring conditions. The LLM is an explanation layer on top of those results.

The LLM feature is not yet available in the current AMC release. It is being developed separately from the core analysis modules. Here is a snippet:

![LLM_Snippet|617x500](upload://xw3uLP6LD6KY2DaHtBPK44vt2zb.jpeg)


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

![image|666x500](upload://caopjyVRWOgKQoYg9XFSrmoq3sv.jpeg)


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
