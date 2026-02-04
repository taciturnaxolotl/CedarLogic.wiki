# Shift Register

<img src="image34.gif" style="width: 476px;
                                height: 385px;
                                border-left-width: 1px;
                                border-left-style: Solid;
                                border-top-width: 1px;
                                border-top-style: Solid;
                                border-right-width: 1px;
                                border-right-style: Solid;
                                border-bottom-width: 1px;
                                border-bottom-style: Solid;"
data-border="1" width="476" height="385" />

|  |  |
|----|----|
| Pin(s) | Function |
| Output | Shows the result of the last shift operation. |
| Input | Bus which provides the number that may be loaded into the register. |
| SO (Shift Out) | Outputs the current value of the MSB. |
| SI (Shift IN) | Inputs a value to put into the LSB of the Shift. |
| R (Reset) | When high, resets the value in the register to 0. When low, does nothing. |
| L (Load) | When high, the input is loaded into the shift register. |
| \<- | If shift is enabled, when high, the shift register will shift left. If shift is enabled, when low, the shift register will shift right. |
| S (Shift Enable) | When high, the shift register will perform a shift on the rising edge of the clock. When low, the shift register just holds its current value. |

<span class="hcp9">Note: Load and Reset can be asynchronous or
synchronous by double clicking on the gate</span> <span class="hcp9">and
choosing the appropriate dialog.</span>

<span class="hcp9">S</span>hift Register Function Table:

|     |     |     |     |             |
|-----|-----|-----|-----|-------------|
| R   | L   | S   | \<- | Command     |
| 1   | X   | X   | X   | Reset       |
| 0   | 1   | X   | X   | Load        |
| 0   | 0   | 1   | 0   | Right Shift |
| 0   | 0   | 1   | 1   | Left Shift  |
| 0   | 0   | 0   | X   | Hold        |
