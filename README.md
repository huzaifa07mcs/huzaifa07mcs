<img src="https://raw.githubusercontent.com/huzaifa07mcs/huzaifa07mcs/main/uart.svg" width="100%" alt="Huzaifa · Electrical Engineering at NUST · Digital design, FPGA and RTL verification. The UART trace spells H.">

I'm Huzaifa, an electrical engineering student at **NUST**. I design processors and peripherals in Verilog and SystemVerilog. My favorite part of a design is writing a test that can catch a mistake I didn't think to look for.

**[UART verification](https://github.com/huzaifa07mcs/Uart-IP-Core)** · **[RISC-V processor](https://github.com/huzaifa07mcs/RISCV-32I-5-Stage-Pipelined-Processor)** · **[Folio](https://github.com/huzaifa07mcs/Folio-AI-Detector)** · **[Lilt](https://github.com/huzaifa07mcs/Lilt)**

## A bug that passed all 30 checks

In my [UART IP core](https://github.com/huzaifa07mcs/Uart-IP-Core), I deliberately swapped even and odd parity in the transmitter to see if my testbench would notice. **All 30 bytes came back correctly.** A loopback test alone would have passed.

A second monitor decoded the signal at the transmit pin and checked each frame independently. It caught all **22** frames with parity enabled and accepted the eight with parity disabled. [See the experiment and simulation results →](https://github.com/huzaifa07mcs/Uart-IP-Core#mutation-test)

## Digital design

| Project | What I built |
| --- | --- |
| [Five-stage RISC-V processor](https://github.com/huzaifa07mcs/RISCV-32I-5-Stage-Pipelined-Processor) | Took an RV32I subset from a single-cycle core to a pipeline with forwarding, load-use stalls and branch flushing. |
| [UART IP core](https://github.com/huzaifa07mcs/Uart-IP-Core) | Added 16-entry transmit and receive FIFOs, configurable parity and a self-checking SystemVerilog testbench. |
| [Parameterized ALU](https://github.com/huzaifa07mcs/parameterized-alu-verilog) | Built a variable-width arithmetic and logic unit with shifts and status flags, then verified it in Vivado. |
| [FPGA UART transceiver](https://github.com/huzaifa07mcs/FPGA-UART-Transceiver) | Implemented independent transmit and receive state machines with configurable baud timing. |
| [Elevator controller](https://github.com/huzaifa07mcs/Elevator-Controller-FSM) | Designed a four-floor Moore state machine for requests, motion and door control. |

## Software

**[Folio](https://github.com/huzaifa07mcs/Folio-AI-Detector) · Python, scikit-learn, FastAPI**  
An experimental English writing detector that runs locally. I published the [training and evaluation notes](https://github.com/huzaifa07mcs/Folio-AI-Detector/blob/main/docs/MODEL_CARD.md) so readers can see where the model misses generated writing, especially in academic abstracts.

**[Lilt](https://github.com/huzaifa07mcs/Lilt) · C#, WPF, .NET**  
A Windows desktop widget that follows Spotify lyrics in real time. Click a line to replay it, or read Hindi lyrics in Roman Urdu with the original timing. [Windows releases →](https://github.com/huzaifa07mcs/Lilt/releases)

## Open source

I contributed [instructions for reproducing RV32I verification runs](https://github.com/seemabayoub/rv32i-rtl-verification/pull/2) to a separate hardware project. I also keep a [fork of OmniRoute](https://github.com/huzaifa07mcs/OmniRoute) for exploring AI routing.

I'm interested in **FPGA design, processor architecture and VLSI**. If you're working on UART verification, I'd especially like to compare ways to test a full transmit FIFO and inject framing errors. [Start a conversation →](https://github.com/huzaifa07mcs/Uart-IP-Core/issues)
