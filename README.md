
# EXP-5-DFF-TFF

## EXPERIMENT 5
### DESIGN AND VERIFICATION OF D FLIP-FLOP AND T FLIP-FLOP

## Aim

To implement D and T Flip-Flops using Verilog HDL and examine their sequential behaviour through simulation and waveform analysis.

## Theory / Overview

A D Flip-Flop is a sequential logic circuit that stores a single bit of information. At every active rising edge of the clock, the value applied at input D is transferred to output Q. The stored value remains unchanged until the next active clock edge.

A T Flip-Flop is a sequential circuit that changes its output state whenever the toggle input T is HIGH during the active clock edge. When T is LOW, the previous output is retained. This circuit is commonly used in digital counters and frequency division applications.

Both circuits in this experiment include an active-HIGH asynchronous reset. When reset is activated, the output is immediately cleared to zero without waiting for a clock transition.

## Characteristic Equations

### D Flip-Flop

Q(next) = D

### T Flip-Flop

Q(next) = T ⊕ Q

- When T = 0, the output retains its previous value.
- When T = 1, the output changes to its complement.

## Files Used

| File Name | Description |
|---|---|
| dff_tff.v | Contains the D and T Flip-Flop designs |
| tb.v | Testbench for applying inputs and checking outputs |
| dff_tff.vcd | Stores the generated waveform data |

## Design / RTL Program

## Testbench Program

## Truth Table

The truth table represents the output conditions of the D and T Flip-Flops, including their respective input and reset conditions.

<img width="349" height="264" alt="Truth Table" src="https://github.com/user-attachments/assets/d05e6f9d-ff68-466e-9eb8-52e22fa1b961" />

## Simulation Procedure

### STEP 1 – Open Terminal

Launch the Linux terminal and navigate to the directory containing the experiment files.

### STEP 2 – Initialize Synopsys Environment

Load the Synopsys tools by executing:

```bash
source /synopsys/start.sh
```

### STEP 3 – Compile the Verilog Files

Enter the following command:

```bash
vcs dff_tff.v tb.v -full64
```

Once compilation is completed successfully, VCS creates the simulation executable named `simv`.

### STEP 4 – Run the Simulation

Execute the compiled program:

```bash
./simv
```

The terminal displays the clock, reset, input and output values during simulation.

The waveform information is saved in the file:

`dff_tff.vcd`

### STEP 5 – Launch DVE

Open the waveform analysis tool using:

```bash
dve -full64 &
```

The DVE graphical interface will appear.

## DVE Waveform Verification

Perform the following operations in DVE:

1. Expand the testbench hierarchy.
2. Identify the signals clk, rst, D, Qd, T and Qt.
3. Add the required signals to the waveform window.
4. Run the simulation and examine the signal transitions.
5. Check whether Qd receives the value of D at every rising clock edge when reset is inactive.
6. Verify that Qt changes its state whenever T is HIGH at a rising clock edge.
7. Confirm that Qt maintains its previous state when T is LOW.
8. Activate the reset and check that both outputs become zero immediately, regardless of the clock state.

Compare the observed waveforms with the expected flip-flop behaviour.

## Expected Result

The D and T Flip-Flops are implemented using Verilog HDL with the following characteristic equations:

- D Flip-Flop: Q(next) = D
- T Flip-Flop: Q(next) = T ⊕ Q

Both circuits are expected to operate correctly with rising-edge clock triggering and active-HIGH asynchronous reset. Their functionality is verified using Synopsys VCS and DVE.

## OUTPUT

## Viva-Voce Questions

1. What is the basic function of a sequential circuit?
2. What is meant by an edge-triggered device?
3. How many stable states can a flip-flop have?
4. What is the significance of the clock signal in sequential circuits?
5. What happens to the stored data when the clock is inactive?
6. What is meant by the toggle operation?
7. Which flip-flop is commonly used for storing binary information?
8. What is the role of the reset input in a flip-flop?
9. What is the difference between positive-edge and negative-edge triggering?
10. What is meant by the present state of a flip-flop?
11. What is the next-state output in sequential logic?
12. Why are flip-flops essential in register design?
13. What is the relationship between clock frequency and the operation of a T Flip-Flop?
14. What is the difference between combinational and sequential circuits?

## Result

Thus, the D Flip-Flop and T Flip-Flop were successfully designed and implemented using Verilog HDL. Their sequential operations were simulated using Synopsys VCS and verified through waveform analysis in Synopsys DVE.
