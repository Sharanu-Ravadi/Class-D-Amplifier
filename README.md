
Class-D Audio Amplifier Project (Using LTspice)
--Objective

The objective of this project is to design and simulate a Class-D audio amplifier using only simple components such as op-amps, comparators, and passive elements, without using any dedicated amplifier IC. The amplifier converts a low-frequency audio input signal into a Pulse Width Modulated (PWM) signal, amplifies it using a switching stage, and then reconstructs the original sine wave using an LC filter.

--Project Summary

This amplifier uses the principle of PWM modulation. The input audio signal is compared with a high-frequency triangle waveform to generate a PWM signal whose duty cycle corresponds to the input amplitude. A half-bridge switching stage then amplifies this PWM signal. Finally, an LC filter removes the high-frequency components to recover the original audio waveform.

The circuit was built and tested virtually using LTspice. The simulation successfully demonstrates how a Class-D amplifier can be implemented without specialized driver ICs.

--Software and Setup

Simulation Software: LTspice
Supply Voltage: 12 V DC
Input Signal: 1 kHz sine wave
Carrier Frequency: Approximately 200 kHz
Load: 100 Ω (represents speaker or resistive load)

--Circuit Description

1)Audio Input and Biasing

 a) The input is a 1 kHz sine wave which is AC-coupled using a 1 µF capacitor.

 b) Two resistors of 10 kΩ each are used as a voltage divider to create a 6 V mid-supply bias point.

 c) This bias ensures the comparator works correctly with a single 12 V supply.

2)Triangle Wave Generator

 a) A PULSE voltage source is used to generate a sawtooth-like waveform from 0 to 10 V.

 b) The waveform acts as the carrier signal for PWM generation.

3)Comparator Stage (LT1721)

 a) The LT1721 comparator compares the biased input signal with the triangle waveform.

 b) The output is a PWM signal that varies in duty cycle based on the amplitude of the input sine wave.

 c) A 100 kΩ resistor connects the output to ground to prevent floating node errors in simulation.

4)Logic Generation (B1 and B2)

 a) Two behavioral voltage sources are used to create complementary signals for the high-side and low-side switches.

 b) B1 produces a 0–10 V signal for the high-side.

 c) B2 produces the inverted signal for the low-side.

 d) These signals simulate gate drivers for the switching stage.

5)Switching Network

 a) Two ideal voltage-controlled switches (S1 and S2) act as the half-bridge output stage.

 b) When one switch is ON, the other is OFF, producing a PWM voltage at the output node.

 c) The switches are modeled using:
    .model SW SW(Ron=0.05 Roff=1e9 Vt=5 Vh=0)

6) LC Output Filter

 a) The LC filter consists of a 220 µH inductor and 1 µF capacitor in parallel with a 100 µF smoothing capacitor.

 b) It removes the high-frequency switching ripple, leaving the amplified sine wave at the output.

 c) A 100 Ω resistor is used as the load (representing a speaker).

--Simulation Results

  The simulation shows the following:

1) The comparator output is a PWM waveform varying between 0 and 12 V.

2) The high-side and low-side logic signals are complementary.

3) The half-bridge output node switches between 0 and 12 V as expected.

4) The LC filter output shows a clean 1 kHz sine wave with small ripple and startup ringing (normal for filters).

5) The output waveform successfully follows the input waveform, proving correct Class-D operation.

Component Selection and Purpose

- C1 (1 µF): AC coupling to remove DC offset from the input.

- R1, R2 (10 kΩ each): Creates 6 V bias for comparator.

- V1 (Pulse Source): Generates high-frequency triangle wave.

- LT1721 Comparator: Converts analog input into PWM.

- R4 (100 kΩ): Prevents comparator output from floating.

- B1, B2: Generates complementary logic signals for switches.

- S1, S2: Ideal switches representing MOSFETs.

- L1 (220 µH), C2 (1 µF), C3 (100 µF): LC filter for output reconstruction.

- R3 (100 Ω): Load resistor (speaker equivalent).

- Vsup (12 V): Power supply for the entire circuit.

PCB Documentation Plan

A physical PCB is not simulated in LTspice, but the layout can be planned for future implementation.

- Board Size: 50 mm × 60 mm

- Layers: 2-layer PCB (Top for signal, Bottom for ground)

- Trace Widths: 1.5 mm for power lines, 0.3 mm for signal lines

- Grounding: Solid ground plane on bottom layer to reduce EMI

- Placement:

     a) Comparator and bias network away from switching components

     b) LC filter and MOSFETs near the output connector

- Decoupling: 100 nF and 10 µF capacitors near supply pins

- Connectors: Audio input, 12 V supply, and speaker output

This design approach ensures signal integrity, efficient switching, and low noise.

-- Key Learnings

- A Class-D amplifier can be implemented with basic discrete components.

- PWM generation and reconstruction principles are easily visualized in LTspice.

- Proper LC filtering and biasing are crucial for clean output.

- Simulation helps validate design before hardware implementation.

- PCB layout planning is important for minimizing noise and achieving real-world performance.

-- Project Summary

This project successfully demonstrates the operation of a Class-D amplifier using only fundamental components.
The PWM modulation, switching stage, and LC filter all function as expected in the simulation.
With careful PCB layout and suitable MOSFET selection, this design can be converted into a working hardware prototype.

Author

Name: Sharanu Ravadi
Project Title: Class-D Audio Amplifier
Software Used: LTspice XVII
Date: November 2025
