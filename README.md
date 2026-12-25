# FPGA Design: Digital Circuits in VHDL and Verilog

![VHDL](https://img.shields.io/badge/VHDL-2008-6E4C9F)
![Verilog](https://img.shields.io/badge/Verilog-6E4C9F)
![Quartus Prime](https://img.shields.io/badge/Quartus%20Prime-0071C5?logo=intel&logoColor=white)
![Questa](https://img.shields.io/badge/Questa-simulation-2E7D32)
![Board](https://img.shields.io/badge/Board-DE10--Lite%20(MAX%2010)-0071C5)

A collection of digital circuits, from a one-bit adder to a FIFO buffer. Each one is described in **both VHDL and Verilog**, so the two languages can be compared side by side. The RTL that Quartus generates is shown for every circuit, together with a video of it running on the board or its simulation in Questa.

<p align="center">
  <img src="FPGA_PrjImg/FPGA2.JPG" alt="Terasic DE10-Lite board with a MAX 10 FPGA" width="420"/>
</p>

## Circuits

| Circuit | Main idea | Checked with | Status |
|---|---|---|---|
| [Full adder, 1 bit](FullAdderOneBit/readme.md) | Logic gates and a compact version | Board | Working |
| [Full adder, N bits](FullAdderNBits/readme.md) | Connecting blocks: instantiation and `generate` | Board | Working |
| [Comparator, 1 bit](ComparatorOneBit/readme.md) | Logic gates and a compact version | Board | Working |
| [Comparator, N bits](ComparatorNBits/readme.md) | Reusing the 1-bit block with `generate` | Board | [Known issue](ComparatorNBits/readme.md#known-issue) |
| [Synchronous counters](SynchronousBinaryCounter/readme.md) | Flip-flops, enable, reset, up/down and load | Simulation | Working |
| [Single-port RAM](Memory/SinglePortRAM/readme.md) | Synchronous memory with one address | Simulation | Working |
| [Dual-port RAM](Memory/DualPortRAM/readme.md) | Separate write and read addresses | Simulation | Working |
| [FIFO buffer](Memory/FIFO_Buffer/readme.md) | Control logic, pointers, full and empty flags | Simulation | [Known issues](Memory/FIFO_Buffer/readme.md#known-issues) |

**Next circuits:** finite state machine (FSM) and arithmetic logic unit (ALU).

## Gallery

Click a diagram to open its project.

| | |
|:---:|:---:|
| [<img src="FullAdderOneBit/FAOB_Img/FullAdderOneBit.svg" alt="Full adder, 1 bit" width="380"/>](FullAdderOneBit/readme.md)<br>**Full adder, 1 bit** | [<img src="FullAdderNBits/FANB_Img/FullAdderNBits.svg" alt="Full adder, 4 bits" width="380"/>](FullAdderNBits/readme.md)<br>**Full adder, N bits** |
| [<img src="ComparatorOneBit/COB_Img/COB_Block.svg" alt="Comparator, 1 bit" width="380"/>](ComparatorOneBit/readme.md)<br>**Comparator, 1 bit** | [<img src="ComparatorNBits/CNB_Img/CNB_Block.svg" alt="Comparator, 4 bits" width="380"/>](ComparatorNBits/readme.md)<br>**Comparator, N bits** |
| [<img src="SynchronousBinaryCounter/SynchBinCount_Img/SynchBinCountUpDwnLo_Block.svg" alt="Up/down/load counter" width="380"/>](SynchronousBinaryCounter/readme.md)<br>**Synchronous counters** | [<img src="Memory/SinglePortRAM/SinglePortRAM_Img/SPRAM_Block.svg" alt="Single-port RAM" width="300"/>](Memory/SinglePortRAM/readme.md)<br>**Single-port RAM** |
| [<img src="Memory/DualPortRAM/DualPortRAM_Img/DPRAM_Block.svg" alt="Dual-port RAM" width="300"/>](Memory/DualPortRAM/readme.md)<br>**Dual-port RAM** | [<img src="Memory/FIFO_Buffer/FIFO_Img/FIFO_Block.svg" alt="FIFO buffer" width="380"/>](Memory/FIFO_Buffer/readme.md)<br>**FIFO buffer** |

## How Each Project Is Built

```
block diagram ──► VHDL and Verilog ──► RTL view in Quartus ──► simulation in Questa
                                                          └──► pins and test on the DE10-Lite
```

Most circuits are described in more than one way, for example with logic gates, with connected blocks and in a compact form. Comparing the RTL of each version shows what the synthesis tool really builds.

## Repository Structure

```
FPGA-Design/
├── FullAdderOneBit/
├── FullAdderNBits/
├── ComparatorOneBit/
├── ComparatorNBits/
├── SynchronousBinaryCounter/
├── Memory/
│   ├── SinglePortRAM/
│   ├── DualPortRAM/
│   └── FIFO_Buffer/
└── FPGA_PrjImg/              # board photos, pin tables and workflow
```

Each project has a `VHDL_Files` folder, a `Verilog_Files` folder and a folder with its images. The FIFO's code is in its README.

To try a circuit, follow the **[board guide](FPGA_PrjImg/Readme.md)**: opening the design, assigning pins, programming the board and simulating.

## Tools

| Tool | Used for |
|---|---|
| **Quartus Prime** | Design, synthesis, RTL viewer, pin assignment and programming |
| **Questa** | Simulation with testbenches |
| **Terasic DE10-Lite** (MAX 10) | Testing on hardware |

## Author

**Santiago Burgos**, Electronics Engineer.

[![GitHub](https://img.shields.io/badge/GitHub-SaBuMa-181717?logo=github)](https://github.com/SaBuMa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-santiagoburgosm-0A66C2?logo=linkedin)](https://www.linkedin.com/in/santiagoburgosm)
