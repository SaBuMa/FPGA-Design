# Board Guide: Terasic DE10-Lite

[← All circuits](../README.md)

How to open, test and simulate the circuits of this repository. All of them were made for the **DE10-Lite** board, which has a **MAX 10** FPGA.

<p align="center">
  <img src="FPGA1.JPG" alt="DE10-Lite box" width="330"/>
  <img src="FPGA2.JPG" alt="DE10-Lite board" width="330"/>
</p>

## Switches and LEDs

The circuits use the slide switches as inputs and the red LEDs as outputs. A switch in the **up** position is a `1`, and an LED turns **on** with a `1`. All these pins use the 3.3-V LVTTL standard.

| Number | Switch | FPGA pin | LED | FPGA pin |
|:---:|:---:|:---:|:---:|:---:|
| 0 | SW0 | PIN_C10 | LEDR0 | PIN_A8 |
| 1 | SW1 | PIN_C11 | LEDR1 | PIN_A9 |
| 2 | SW2 | PIN_D12 | LEDR2 | PIN_A10 |
| 3 | SW3 | PIN_C12 | LEDR3 | PIN_B10 |
| 4 | SW4 | PIN_A12 | LEDR4 | PIN_D13 |
| 5 | SW5 | PIN_B12 | LEDR5 | PIN_C13 |
| 6 | SW6 | PIN_A13 | LEDR6 | PIN_E14 |
| 7 | SW7 | PIN_A14 | LEDR7 | PIN_D14 |
| 8 | SW8 | PIN_B14 | LEDR8 | PIN_A11 |
| 9 | SW9 | PIN_F15 | LEDR9 | PIN_B11 |

Source: DE10-Lite User Manual, [switches](Switches_pag27.png) and [LEDs](LEDs_pag28.png). Close-up photos: [switches](Switches.png) · [LEDs](LEDs.png).

## Testing a Circuit on the Board

1. **Create a project** in Quartus Prime for the MAX 10 device `10M50DAF484C7G`. Add the files of the `VHDL_Files` or `Verilog_Files` folder and set the top-level entity named in the project's README.
2. **Compile** it. To see the generated circuit, open *Tools → Netlist Viewers → RTL Viewer*.
3. **Assign the pins** in *Assignments → Pin Planner*, using the table in the project's README. Then run *I/O Assignment Analysis* to check them.
4. **Compile again**, so the pins are included.
5. **Program the board** in *Tools → Programmer* with the `.sof` file that Quartus created.

> The `.qpf` project files are included, but not the `.qsf` settings files, so the device, the source files and the pins have to be set as described above.

## Simulating a Circuit

The counters, the memories and the FIFO have testbenches. In **Questa**:

1. Compile the design files and the testbench, which ends in `_tb`. For VHDL, choose the **2008** version.
2. Start the simulation with the testbench as the top level.
3. Add the signals to the Wave window and run.

The clock is 50 MHz, so each cycle takes 20 ns. The Verilog RAMs read their initial content from a `.mif` file, which must be in the folder where the simulation runs.
