# EXP-6-b-.-Simulation-of-Optical-Communication-System-ii-Attenuation-limited-fiber-length
## Objective
Download and install OptiPerformer software on your computer and run a sample file.

---

## Overview

Optiwave introduces *OptiPerformer*, a free photonic design automation tool that harnesses the full power of OptiSystem and creates specific dynamic design scenarios for student use.

In this exercise, you will:
- Download and install OptiPerformer on your PC/laptop.
- Use your license to load and run OptiSystem simulations prepared for this course.

The first simulation file (Introduction_OptiPerformer.osp) models a basic fiber optic system consisting of:
- A transmitter
- A fiber
- A receiver

The system includes:
- An optical power meter at the receiver input (fiber output)
- A Bit Error Rate (BER) analyzer

---

## Instructions

1. Download and install OptiPerformer from [optiwave.com](https://optiwave.com).  
2. Copy the Introduction_OptiPerformer.osp file to your PC.  
3. Launch OptiPerformer.  
4. Use the *File* menu or *Open File* button to open the fiber optic system file.  
5. Study the layout:
   - *Transmitter* section includes:
     - Binary source (PRBS generator)
     - Electrical pulse generator
     - Laser diode
     - External modulator  
   - *Receiver* section includes:
     - Photodiode
     - Low-pass filter
     - Decision circuit with BER analyzer  
6. Run the simulation using the *Start* button.  
   - Progress will be displayed.
   - Message “Calculation Finished!” appears upon completion.  
7. Double-click the *optical power meter* and *BER analyzer* windows.  
   - Check “Show Eye Diagram” in the BER window.  
   - Optical power meter shows power in watts and dBm.  
   - BER window displays:
     - Eye diagram
     - Max Q Factor
     - Min BER  
8. The simulation runs 5 iterations with fiber length varying from 50 to 150 km.  
   - Use forward/reverse buttons to step through iterations.  
   - Observe changes in received power, BER, Q factor, and eye diagram.

---
## Diagram 

![WhatsApp Image 2025-11-16 at 16 20 54_2fb37d08](https://github.com/user-attachments/assets/39215f2e-46c0-4bd9-8602-c2af1beab41a)

## Output

![WhatsApp Image 2025-11-16 at 16 21 08_77324054](https://github.com/user-attachments/assets/474b5547-5e65-4252-bc3d-dfda70b7b525)

## Result

Thus theSimulation of Optical Communication System of Attenuation limited fiber length verified sucessfully
