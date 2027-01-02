
# DIGITAL CONTROLLER
### VLSI Design Internship – Task 01: Specify Logic

## Project Overview

The Digital Controller is a basic digital logic design project developed as part of the SWYNEX VLSI Design Internship. The project focuses on defining the logic behaviour of a controller using four inputs (Reset, Enable, Input A and Input B) and one output (Y).

The logic is specified using a Boolean expression and a complete truth table. Input validation is also considered to identify missing and invalid input values.

## Project Objective

- To analyse the supplied project data.
- To identify the input and output signals.
- To determine the Boolean expression.
- To construct the complete truth table.
- To validate normal and invalid input conditions.
- To document the design assumptions and limitations.

## Implementation Steps

1. Analysed the supplied CSV files and project requirements.
2. Identified four inputs: R, E, A and B, and one output Y.
3. Inferred the Boolean expression from the supplied practice data.
4. Generated all 16 possible binary input combinations.
5. Calculated and compared the expected and calculated outputs.
6. Prepared validation cases for normal, missing and invalid inputs.
7. Recorded validation results and supporting evidence.
8. Documented the assumptions and limitations.

## Assumptions

- All input signals are assumed to be binary (0 or 1).
- Reset is assumed to be active HIGH based on the inferred expression.
- The output follows the inferred Boolean logic.
- The current specification represents combinational logic.
- The exact clock and reset implementation requirements are not provided.
- The inferred logic is subject to mentor confirmation.

## Limitations

- Clock behaviour is not defined in the supplied data.
- Synchronous or asynchronous reset behaviour is not confirmed.
- Timing analysis is not included in this stage.
- Verilog HDL implementation and simulation are not part of Task 01.
- Physical hardware testing has not been performed.
- The Boolean expression is inferred from practice examples rather than an independently confirmed formal specification.

## Validation

The following cases are used to check the input conditions.

| Test ID | Test condition | Expected result |
|---|---|---|
| T01 | Normal binary input | Y=1 |
| T02 | Missing input (A is blank) | Invalid input |
| T03 | Non-binary input (B=2) | Invalid input |

Validation records include the expected result, observed result, status and supporting evidence.

**Note:** These are input-data validation checks, not HDL simulation results.

## Expected Outcome

- A documented digital controller logic specification.
- A complete truth table containing 16 input combinations.
- A documented Boolean expression.
- Recorded validation results.
- Clearly identified assumptions and limitations.

## Conclusion

This project establishes the initial logic specification of a Digital Controller through input analysis, Boolean expression development, truth table generation and input validation.

The completed specification provides a foundation for the next stages of VLSI design and Verilog HDL development.

## Author

Jeyakumar 
