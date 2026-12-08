# Synchronous FIFO (8 x 8) using Verilog HDL

8-deep x 8-bit synchronous FIFO in Verilog HDL with read/write pointers, wrap-around bit full/empty detection and a self-running testbench, verified by waveform simulation in Xilinx Vivado.

## Overview
This project implements a synchronous FIFO (First-In-First-Out) buffer in Verilog HDL. Data is written and read using the same clock. The FIFO stores 8 words of 8 bits each and reports `full` and `empty` status so that data is never overwritten when full or read when empty.

## Specifications
| Parameter | Value |
|---|---|
| Data width | 8 bits |
| Depth | 8 locations |
| Clock | Single clock (synchronous read and write) |
| Reset | Active-high synchronous reset |
| Pointers | 4-bit read and write pointers (3 address bits + 1 wrap-around bit) |

## Ports
| Port | Direction | Description |
|---|---|---|
| `clk` | input | Clock |
| `rst` | input | Reset, clears pointers and output |
| `w` | input | Write enable |
| `r` | input | Read enable |
| `din[7:0]` | input | Data to write |
| `dout[7:0]` | output | Data read from the FIFO |
| `full` | output | High when the FIFO has no free location |
| `empty` | output | High when the FIFO has no data |

## How It Works
- **Memory:** an array of 8 locations, each 8 bits wide.
- **Write:** when `w` is high and the FIFO is not full, `din` is stored at the write pointer location and the write pointer increments.
- **Read:** when `r` is high and the FIFO is not empty, the data at the read pointer location is sent to `dout` and the read pointer increments.
- **Full / empty detection:** the pointers have one extra bit. The FIFO is **empty** when both pointers are equal. It is **full** when the lower 3 bits are equal but the extra (MSB) bits are different, meaning the write pointer has wrapped around one more time than the read pointer.

## Repository Structure
```
SYNCHRONOUS-FIFO-RTL-DESIGN/
├── RTL-CODE/                          # FIFO design
├── TEST_BECH/                         # FIFO testbench
├── SYNCHRONOUS-FIFO-WAVE FORMS.png    # Simulation waveform
└── README.md
```

## Verification
The testbench generates a clock (10 ns period), applies reset, writes 8 random data values, then reads all 8 values back.

**Result:** In the waveform, `empty` goes low after the first write and `full` goes high after the 8th write. During reading, `dout` returns the data in the same order it was written (24, 81, 09, 63, 0d, 8d, 65, 12), confirming correct first-in-first-out behavior, and `empty` goes high again after the last read.

![Synchronous FIFO Waveform](SYNCHRONOUS-FIFO-WAVE%20FORMS.png)

## Tools
- Verilog HDL
- Xilinx Vivado (simulation)

## Future Improvements
- Add a self-checking testbench with automatic pass/fail comparison
- Test simultaneous read and write
- Add overflow and underflow flags
- Parameterize data width and depth

## Author
**Doradla Venkata Kedaar Kumar**
B.Tech in Electronics and Communication Engineering
RTL Design and Verification
[LinkedIn](https://www.linkedin.com/in/doradla-venkata-kedaar-kumar)
