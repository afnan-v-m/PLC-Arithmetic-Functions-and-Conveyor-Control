# PLC-Arithmetic-Functions-and-Conveyor-Control
Practical PLC programming exercises covering arithmetic functions, counter-based calculations, comparison logic, proximity sensor-based box counting, conveyor motor control and automatic buzzer activation using OpenPLC and Ladder Logic.


## Objective

To understand and implement arithmetic functions in PLC
programming and apply counters, comparison functions,
and sensor-based logic to practical industrial automation
applications using Ladder Logic.

## Topics Covered

- Arithmetic Functions
- ADD – Addition
- SUB – Subtraction
- MUL – Multiplication
- DIV – Division
- MOD – Modulo (Remainder)
- GT – Greater Than Comparison
- CTU – Count Up Counter
- Rising Edge Detection
- Proximity Sensor-Based Counting
- Conveyor Motor Control
- Automatic Buzzer Activation

## Practical Experiments

### Experiment 1: Arithmetic Functions

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Arithmetic-Functions-and-Conveyor-Control/blob/main/Screenshot%202026-12-27%20192103.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Arithmetic-Functions-and-Conveyor-Control/blob/main/Screenshot%202026-12-27%20192119.png)

Implemented arithmetic functions using counter values
and numerical inputs to perform mathematical operations
in PLC Ladder Logic.

Functions practiced:

| Function | Operation | Example | Result |
|----------|-----------|---------|--------|
| ADD | Addition | 3 + 5 | 8 |
| SUB | Subtraction | 200 - 3 | 197 |
| MUL | Multiplication | 200 × 3 | 600 |
| DIV | Integer Division | 200 / 3 | 66 |
| MOD | Remainder | 200 % 3 | 2 |

Key concepts:

- Using counter current values as arithmetic inputs.
- Performing real-time numerical calculations.
- Understanding integer division and remainder values.
- Using comparison functions to enable arithmetic operations.
- Understanding the importance of preventing division by zero.
- Monitoring numerical values through the PLC debugger.

### Experiment 2: Conveyor Belt Box Counting System

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Arithmetic-Functions-and-Conveyor-Control/blob/main/Screenshot%202026-12-27%20192203.png)

![SCREENSHOT](https://github.com/afnan-v-m/PLC-Arithmetic-Functions-and-Conveyor-Control/blob/main/Screenshot%202026-12-27%20192248.png)


Developed a PLC-based conveyor control system using a
proximity sensor, counter, comparison function, motor,
and buzzer.

#### System Requirements

- Activate the conveyor motor using a normally open input.
- Detect boxes passing through the proximity sensor.
- Increment the counter for each detected box.
- Monitor the total number of boxes.
- Activate the buzzer when the count reaches 30.
- Stop the conveyor motor when the target count is reached.
- Reset the counter for the next operation.

#### Working Principle

1. The start input enables the counting operation.
2. The proximity sensor detects each passing box.
3. Rising edge detection generates a counting event.
4. The CTU counter stores the total number of boxes.
5. A comparison function monitors the counter value.
6. The buzzer activates when the comparison condition is met.
7. The normally closed buzzer contact disables the motor.
8. The reset input clears the counter value.

#### Function Blocks Used

| Function Block | Purpose |
|----------------|---------|
| CTU | Counts detected boxes |
| GT | Compares the count against the target |
| Rising Edge | Detects individual sensor events |
| NO Contact | Enables counting operation |
| NC Contact | Provides motor interlocking |
| Output Coil | Controls motor and buzzer |

## Simulation and Observations

- Observed arithmetic calculation results using the debugger.
- Practiced counter-based numerical operations.
- Implemented comparison-based conditional execution.
- Simulated proximity sensor inputs and box counting.
- Observed conveyor motor control logic.

## Program Improvements

- Replace GT with GE to activate the buzzer exactly
  when the counter reaches 30 instead of 31.
- Include the start input in the motor control rung
  to prevent unintended motor operation.
- Include appropriate reset and restart conditions.

## Skills Learned

- PLC Ladder Logic Programming
- Arithmetic Function Implementation
- Counter-Based Calculations
- Numerical Data Handling
- Comparison-Based Control Logic
- Sensor-Based Automation
- Conveyor Belt Automation
- Motor and Buzzer Interlocking
- PLC Simulation and Debugging
- Industrial Problem-Solving

## Industrial Applications

- Conveyor Belt Systems
- Production Line Monitoring
- Automated Packaging Systems
- Product Counting Systems
- Batch Processing
- Material Handling Systems
- Manufacturing Automation
- Quantity-Based Alarm Systems

## Tools Used

- OpenPLC Editor
- Ladder Diagram (LD)
- PLC Simulator
- PLC Debugger
- IEC 61131-3 Standard Functions

## Conclusion

This practical session strengthened my understanding of
PLC arithmetic functions, numerical data processing,
counter-based calculations, and comparison logic.

The conveyor belt experiment helped me understand how
multiple PLC programming concepts can be combined to
develop practical industrial automation solutions.

Continuously improving my PLC programming skills through
hands-on experiments, simulation, and industrial
application-based learning.
