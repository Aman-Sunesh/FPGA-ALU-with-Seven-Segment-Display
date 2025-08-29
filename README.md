# FPGA ALU with Seven-Segment Display

An **Arithmetic Logic Unit (ALU)** implemented in VHDL and demonstrated on an FPGA board using a **seven-segment display**.  
This project showcases hierarchical design in VHDL with component instantiation and display driving logic.

---

## Project Contents

- **ALU.vhd**
  - Implements arithmetic and logic operations.

- **ALU_display.vhd**
  - Top-level module integrating the ALU with seven-segment display drivers.

- **single_number.vhd**
  - Seven-segment display driver for showing numbers.

- **display.ucf**
  - Constraint file mapping FPGA pins to switches, LEDs, and seven-segment display.

- **Report.pdf**
  - Documentation with design details, simulation results, and FPGA demonstration.

- **Project Files (.xise, .sym, .ncd, etc.)**
  - Xilinx ISE project configuration and schematic symbols.

---

## Tools & Environment

- **Language:** VHDL  
- **FPGA Board:** Xilinx Basys2  
- **Software:** Xilinx ISE Design Suite  

---

## How to Run

1. Clone this repository:  
   ```bash
   git clone https://github.com/Aman-Sunesh/FPGA-ALU-with-Seven-Segment-Display.git
   cd FPGA-ALU-with-Seven-Segment-Display
   ```

2. Open `Lab3.xise` in Xilinx ISE.

3. Add the provided `.vhd` files to your project.

4. Run simulation to verify ALU operations.

5. Synthesize, implement design, and generate bitstream.

6. Program the Basys2 FPGA board and observe ALU outputs on the seven-segment display.

---

## ALU Features

- Supports basic arithmetic and logic operations (e.g., addition, subtraction, AND, OR).  
- Results displayed on seven-segment LEDs.  
- Hierarchical design structure separates ALU core from display driver.  

---

## Demonstration

- Simulation results included in `Report.pdf`.  
- FPGA verification shows ALU output displayed on seven-segment display.  

---

## License

This repository is shared under the **MIT License**.  
Feel free to use and adapt for personal learning or projects.

---

## Contact

Developed by **Aman Sunesh**  
- [LinkedIn](https://www.linkedin.com/in/aman-sunesh/)  
- Email: as18181@nyu.edu  

---
