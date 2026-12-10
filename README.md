

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

**Conclusion**

# OUTPUT

## 1. Project Title and Problem Statement

**Project Title:** Automated Solar-Powered Drip Irrigation System for Small Farms

**Problem Statement:**  
Small farms often waste water or lose crops when irrigation relies on manual guesswork or fixed timers. Soil moisture changes with heat, wind, and crop stage, and grid power is not always reliable in rural areas.

An Automated Solar-Powered Drip Irrigation System solves this by reading soil moisture and temperature sensors, running on a solar panel with a battery, and opening drip valves only when crops need water.

**Objectives:**
* Save water using soil moisture readings instead of fixed schedules.
* Keep soil moisture in a healthy range for the crop.
* Run off-grid using solar power and battery backup.
* Avoid watering during rain or strong wind.
* Log sensor readings and valve actions for easy checking.

---

## 2. Selected Engineering Scenario

**Scenario:** A small farm plot has two drip irrigation zones powered by a solar panel and a 12V battery. Around 2:00 PM on a warm, partly cloudy day, Zone A shows soil moisture at 23% (target range is 35% to 45%), ambient temperature is 34C, rain forecast is 10%, and battery voltage is 11.4V (low-voltage cutoff is 11.2V). The system must decide how to handle watering safely without wasting water or draining the battery.

---

## 3. Base Prompt

**Prompt:**
> Design an automated drip irrigation system using sensors and solar power to save water.

**AI-Generated Output:**
> You can build an automated drip irrigation system using soil moisture sensors, a microcontroller like Arduino or ESP32, a solar panel, a battery, and a water valve. When the soil moisture sensor detects dry soil, the microcontroller turns on the valve to water the plants and turns it off once the soil becomes wet enough. The solar panel charges the battery so the system can run outdoors without regular electricity.

---

## 4. Improved Prompts Using Different Techniques and AI-Generated Outputs

### Technique 1: Straightforward Prompting

**Prompt:**
> Design an automated solar-powered drip irrigation system for small farms. Explain how soil moisture sensors, a microcontroller, a solar panel, and drip valves work together to save water and protect crops.

**AI-Generated Output:**
> 1. Soil moisture sensors measure dryness near the plant roots and send readings to the microcontroller.
> 2. The microcontroller compares the readings against set moisture limits and opens or closes the drip valve.
> 3. A solar panel and charge controller keep the battery charged so the controller and valve stay powered off-grid.
> 4. Drip lines deliver water slowly right to the root zone, reducing runoff and evaporation.

---

### Technique 2: Persona Pattern

**Prompt:**
> Act as an agricultural embedded systems engineer. For Zone A at 2:00 PM (soil moisture 23%, target 35% to 45%, temperature 34C, rain forecast 10%, battery 11.4V, cutoff 11.2V), list the hardware parts, power budget checks, control logic, and field maintenance points.

**AI-Generated Output:**
> * **Hardware:** Capacitive soil moisture probe, DHT22 or DS18B20 temperature sensor, ESP32 controller, MOSFET or relay driver, 12V latching solenoid valve, MPPT/PWM solar charge controller, solar panel, and LiFePO4 battery.
> * **Power Check:** Battery at 11.4V is only 0.2V above the 11.2V cutoff, so avoid long pump/valve runs if solar input is weak.
> * **Control Logic:** Require moisture below 35% to trigger watering, stop at 45%, and skip or shorten watering during peak heat if battery voltage is low.
> * **Maintenance:** Wipe dust off the solar panel, check moisture probe calibration, and flush drip lines to prevent clogging.

---

### Technique 3: Few-Shot Prompting

**Prompt:**
> Follow these examples to output a single-line irrigation decision:
> Input: Moisture=48%, Temp=27C, Rain=75%, Battery=12.8V -> Action: SKIP_WATERING (soil moist and rain likely)
> Input: Moisture=22%, Temp=25C, Rain=5%, Battery=12.9V -> Action: WATER_ZONE_A_15MIN (dry soil, mild heat, healthy battery)
> Input: Moisture=24%, Temp=35C, Rain=0%, Battery=11.1V -> Action: HOLD_LOW_BATTERY (battery below 11.2V cutoff)
> Now output the action for: Moisture=23%, Temp=34C, Rain=10%, Battery=11.4V.

**AI-Generated Output:**
> Action: SHORT_WATER_ZONE_A_8MIN_EVENING_CHECK (dry soil and high heat, but battery at 11.4V is near cutoff so keep run short)

---

### Technique 4: Chain of Thought Prompting

**Prompt:**
> Zone A has soil moisture at 23% (target 35% to 45%), temperature at 34C, rain forecast at 10%, and battery voltage at 11.4V (low cutoff 11.2V). Think step-by-step through crop water need, evaporation loss, and battery safety before giving the final action.

**AI-Generated Output:**
> * **Step 1 (Crop need):** Soil moisture is 23%, which is 12 points below the 35% minimum target, so the plants need water.
> * **Step 2 (Heat and rain):** Temperature is 34C with only a 10% chance of rain, so evaporation is high and rain is unlikely to help soon.
> * **Step 3 (Battery margin):** Battery voltage is 11.4V against a 11.2V cutoff, leaving a tight power margin during afternoon operation.
> * **Final Action:** Run a short 8-minute drip cycle on Zone A to ease root stress, log battery voltage, and schedule a follow-up check in the cooler evening hours once solar charging recovers.

---

## 5. Comparison / Evaluation Table

Scoring scale: **5** = Very strong, **4** = Good, **3** = Okay, **2** = Weak, **1** = Poor.

| Prompt / Technique | Quality | Accuracy | Depth | Relevance to Scenario | Total / 15 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Base Prompt** | 3 | 2 | 2 | 2 | 8 |
| **Straightforward Prompting** | 4 | 3 | 3 | 3 | 11 |
| **Persona Pattern** | 4 | 4 | 5 | 5 | 13 |
| **Few-Shot Prompting** | 4 | 5 | 3 | 4 | 12 |
| **Chain of Thought Prompting** | 5 | 5 | 5 | 5 | 15 |

---

## 6. Analysis and Observations

* **Base Prompt:** Gave a general overview of drip irrigation and solar power, but ignored the specific sensor readings, heat loss, and low-voltage battery risk in the scenario.
* **Straightforward Prompting:** Improved clarity by laying out how each component works together, though it still treated the request generally rather than checking the 11.4V battery limit.
* **Persona Pattern:** Added strong engineering detail—naming real parts, sensor checks, and maintenance tasks—making the response practical for hardware design.
* **Few-Shot Prompting:** Kept the output format compact and consistent with the examples, making it easy to parse into automated rules or logs.
* **Chain of Thought Prompting:** Produced the most thorough decision for this scenario by weighing dry soil, high afternoon heat, and near-cutoff battery voltage step-by-step before choosing a safe action.
* **Key Observation:** When a decision involves competing constraints (like dry soil vs. low battery voltage), step-by-step reasoning prevents hasty recommendations and catches power limits early.

---

## 7. Final Selected Prompting Technique

**Selected Technique:** **Chain of Thought Prompting** (combined with a clear engineering role context).

**Reason for Selection:** In this scenario, watering too long can drain the battery close to 11.2V, while waiting too long in 34C heat can stress dry roots. Chain of Thought Prompting evaluates each factor in order and gives a balanced, safe decision that fits the exact numbers.

---

## 8. Refined / Final Prompt

```text
You are an embedded control engineer for a solar-powered drip irrigation system.
Current readings for Zone A:
- Soil moisture: 23% (target range: 35% to 45%)
- Temperature: 34C
- Rain forecast: 10%
- Battery voltage: 11.4V (low-voltage cutoff: 11.2V)

Reason step-by-step through:
1. Soil moisture deficit and expected rain
2. Evaporation risk at current temperature
3. Battery reserve and cutoff safety

Then provide a clear final action with duration (in minutes) and a next-check condition.
9. Engineering ValidationBefore deploying the control rule in the field, validate it using simulated inputs and bench tests:Test CaseSimulated InputsExpected System ResponseValidation MethodTest 1 (Scenario Match)Moisture 23%, Temp 34C, Rain 10%, Battery 11.4VShort watering cycle (e.g., 8 min) + re-check in eveningBench test with simulated ADC values and power supplyTest 2 (Battery Near Cutoff)Moisture 22%, Temp 32C, Rain 0%, Battery 11.25VPause or minimal pulse to stay above 11.2V cutoffTest low-voltage cutoff trigger and recovery hysteresisTest 3 (Rain Expected)Moisture 25%, Temp 26C, Rain 80%, Battery 12.6VSkip watering and re-evaluate after forecast windowVerify weather-skip flag overrides dry-soil triggerTest 4 (Target Reached)Moisture 42%, Temp 29C, Rain 10%, Battery 12.5VKeep valve closed and log normal statusConfirm valve stays off when moisture is in 35% to 45% band

# RESULT: The prompt for the above said problem executed successfully
