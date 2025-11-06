In real I²C systems, each slave must have a unique address. But during simulation or FPGA prototyping, you may need one physical I²C device to act like multiple logical slaves.
This project solves that by intercepting, remapping, and retransmitting I²C transactions—e.g., turning a write to 0x50 into a write to 0x60.

This is a protocol translator—not a physical I²C bus fix. It’s meant for digital simulation and FPGA logic, not direct connection to real I²C peripherals with electrical conflicts. 
