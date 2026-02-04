# Register

<img src="image27.gif" style="width: 339px;
                                height: 429px;
                                border-left-style: Solid;
                                border-top-style: Solid;
                                border-right-style: Solid;
                                border-bottom-style: Solid;
                                border-left-width: 1px;
                                border-top-width: 1px;
                                border-right-width: 1px;
                                border-bottom-width: 1px;"
data-border="1" width="339" height="429" />

<table class="hcp2" data-x-use-null-cells="" style="width:100%;"
data-cellspacing="0" width="100%">
<colgroup>
<col style="width: 33%" />
<col style="width: 66%" />
</colgroup>
<tbody>
<tr class="hcp3" style="height:20px;" data-valign="top">
<td class="hcp4" style="width: 33.333%"
width="33.333%"><p>Pin(s)</p></td>
<td class="hcp6" style="width: 66.667%"
width="66.667%"><p>Function</p></td>
</tr>
<tr class="hcp3" style="height:35px;" data-valign="top">
<td class="hcp7" style="width: 33.333%"
width="33.333%"><p>Output</p></td>
<td class="hcp8" style="width: 66.667%" width="66.667%"><p>Supplies the
output data from the current operation of the RAM</p></td>
</tr>
<tr class="hcp3" style="height:19px;" data-valign="top">
<td class="hcp7" style="width: 33.333%" width="33.333%"><p>R
(Reset)</p></td>
<td class="hcp8" style="width: 66.667%" width="66.667%"><p>When high,
the register will be cleared.</p></td>
</tr>
<tr class="hcp3" style="height:19px;" data-valign="top">
<td class="hcp7" style="width: 33.333%" width="33.333%"><p>L
(Load)</p></td>
<td class="hcp8" style="width: 66.667%" width="66.667%"><p>When high,
load value from input.</p></td>
</tr>
<tr class="hcp3" style="height:67px;" data-valign="top">
<td class="hcp7" style="width: 33.333%" width="33.333%"><p>U (Count
Up/Down)</p>
<p> </p></td>
<td class="hcp8" style="width: 66.667%" width="66.667%"><p>When high,
causes the register to count up on a rising clock edge when count is
enabled. When low, causes the register to count down on a rising clock
edge when count is enabled.</p></td>
</tr>
<tr class="hcp3" style="height:67px;" data-valign="top">
<td class="hcp7" style="width: 33.333%" width="33.333%"><p>C (Count
Enable)</p></td>
<td class="hcp8" style="width: 66.667%" width="66.667%"><p>When high,
the register will count on a rising clock edge, When low, register will
hold present state on a rising clock edge.</p></td>
</tr>
<tr class="hcp3" style="height:67px;" data-valign="top">
<td class="hcp7" style="width: 33.333%" width="33.333%"><p>C0 (Carry
Out) (Output)</p>
<p> </p></td>
<td class="hcp8" style="width: 66.667%" width="66.667%"><p>When high,
causes the register to count up on a rising clock edge when count is
enabled. When low, causes the register to count down on a rising clock
edge when count is enabled.</p></td>
</tr>
</tbody>
</table>

Note that load and reset can be made asynchronous or synchronous by
double clicking on the register and selecting the appropriate option.

Register Function Table:

|     |     |     |     |             |
|-----|-----|-----|-----|-------------|
| R   | L   | C   | U   | Command     |
| 1   | X   | X   | X   | Reset       |
| 0   | 1   | X   | X   | Load        |
| 0   | 0   | 1   | 0   | Counts Down |
| 0   | 0   | 1   | 1   | Counts Up   |
| 0   | 0   | 0   | X   | Hold        |
