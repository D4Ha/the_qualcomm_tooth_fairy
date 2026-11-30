# The Tooth Fairy - Dissecting Qualcomm's Bluetooth Controller

**Hardwear.io 2026**

This research explores the internals of Qualcomm **WCN3990** and **WCN7880** Bluetooth controllers. It covers Android HAL reverse engineering, firmware patches, controller crash dumps, undocumented memory read/write commands, and notes on ARM and RISC-V firmware from the both chips.

## Presentation and Demo

- [Conference slides (PDF)](presentation_slides.pdf)
- [Demo (MP4)](demo.mp4)


## Tools

Both research tools are available in the [bt_edl repository](https://github.com/d4ha/bt_edl):

- **[bt_edl_tool](https://github.com/d4ha/bt_edl)**: Communicate with Qualcomm Bluetooth controllers through EDL commands, including memory read/write and memory extraction.
- **[wcn_parser](https://github.com/d4ha/bt_edl)**: Parse, inspect, and modify Qualcomm TLV, MBN, and NVM files.

## bt_edl demo

https://github.com/user-attachments/assets/90b6d34a-8831-411a-b8f6-6d835d32ddea


## Scope

Research focuses on understanding controller firmware architecture and interfaces to support further Bluetooth security analysis.
