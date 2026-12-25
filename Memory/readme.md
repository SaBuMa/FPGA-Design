# Memories

[← All circuits](../README.md) · [Board guide](../FPGA_PrjImg/Readme.md)

Three ways to store data, from the simplest to the most complete. All of them are described in VHDL and Verilog and simulated in Questa.

| Memory | Default size | How data is found | Status |
|---|:---:|---|---|
| [Single-port RAM](SinglePortRAM/readme.md) | 4 × 8 bits | One address, shared by writing and reading | Working |
| [Dual-port RAM](DualPortRAM/readme.md) | 4 × 8 bits | One address to write and another to read | Working |
| [FIFO buffer](FIFO_Buffer/readme.md) | 8 × 4 bits | No address: data comes out in the order it went in | [Known issues](FIFO_Buffer/readme.md#known-issues) |

| Single-port RAM | Dual-port RAM |
|:---:|:---:|
| [<img src="SinglePortRAM/SinglePortRAM_Img/SPRAM_Block.svg" alt="Single-port RAM" width="380"/>](SinglePortRAM/readme.md) | [<img src="DualPortRAM/DualPortRAM_Img/DPRAM_Block.svg" alt="Dual-port RAM" width="380"/>](DualPortRAM/readme.md) |

<p align="center">
  <a href="FIFO_Buffer/readme.md"><img src="FIFO_Buffer/FIFO_Img/FIFO_Block.svg" alt="FIFO buffer" width="560"/></a>
</p>
<p align="center"><b>FIFO buffer</b></p>
