# Z80 Control Panel

The Z80 Control panel allows you to control the execution of Z80
programs as emulated by the Z80 gate.  The Z80 control panel is accessed
by double clicking on the Z80 gate that you wish to control.

<img src="Z80Popup.bmp" style="width: 358px;
                height: 686px;
                float: left;
                float: left;
                border-left-style: Solid;
                border-top-style: Solid;
                border-right-style: Solid;
                border-bottom-style: Solid;
                border-left-width: 1px;
                border-top-width: 1px;
                border-right-width: 1px;
                border-bottom-width: 1px;" data-x-maintain-ratio="TRUE"
data-align="left" data-border="1" width="358" height="686" />

<table data-x-use-null-cells="" style="x-cell-content-align: top;
                border-spacing: 0px;
                left: 364px;
                top: 85px;
                width: 511px;
                border-spacing: 0px;" data-cellspacing="0" width="511">
<colgroup>
<col style="width: 9%" />
<col style="width: 84%" />
</colgroup>
<tbody>
<tr class="hcp1" data-valign="top">
<td
style="width: 9.305%; border-left-width: 1px; border-left-color: #000000; border-left-style: Solid; border-top-style: Solid; border-top-color: #000000; border-top-width: 1px; border-right-width: 1px; border-right-color: #000000; border-right-style: Solid; border-bottom-style: Solid; border-bottom-color: #000000; border-bottom-width: 1px; padding-right: 10px; padding-left: 10px"
width="9.305%"><p><span class="hcp2">#</span></p></td>
<td
style="width: 84.54%; border-top-style: Solid; border-top-color: #000000; border-top-width: 1px; border-right-width: 1px; border-right-color: #000000; border-right-style: Solid; border-bottom-style: Solid; border-bottom-color: #000000; border-bottom-width: 1px; padding-right: 10px; padding-left: 10px"
width="84.54%"><p>Description</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>1</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>Displays the
primary registers and Interrupt mode.  The PC stands for program
counter, and the SP stands for stack pointer.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>2</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>Displays the
alternate registers.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>3</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>Provides three
levels of executing code to debug programs:<span class="hcp2"><br />
Continuous</span>: will run your program without stopping.</p>
<p><span class="hcp2">Instruction</span>: will run one compleat
instruction and then break.</p>
<p><span class="hcp2">T-State</span>: will run until the next rising or
falling edge of the click and then will break.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>4</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>This keypad
 emulates the keys on the ZAD trainer board.  The are only accessible
from code when the ZAD mode is on or in smart mode. See section 6.  A
key press is obtained by calling the ZAD operating system call KBRD at
0x0FEB or the ZAD system call SCAN at 0x0FEE.</p>
<p>See ZAD System calls.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>5</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>This window
will display the currently executing instruction.  It also displays a
description of that instruction.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>6</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>This selects
the currently running ZAD mode.<span class="hcp2"><br />
off</span>: disables any ZAD operating system commands.</p>
<p><span class="hcp2">on</span>: forces ZAD operating system emulation
despite memory conditions.</p>
<p><span class="hcp2">smart</span>: only emulates the ZAD operating
system if the targeted memory address contains a NOP.  This is
default.</p>
<p>See ZAD System calls.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>7</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>Emulates the
ZAD trainer board's hexadecimal display.  This is used by calling HEXTO7
at 0x0FF1 followed by calling KBRD or SCAN.</p>
<p>See ZAD System calls.</p></td>
</tr>
<tr class="hcp1" data-valign="top">
<td class="hcp3" style="width: 9.305%" width="9.305%"><p>8</p></td>
<td class="hcp5" style="width: 84.54%" width="84.54%"><p>This shows a
pop-up which allows direct manipulation of the Z-80 registers.</p></td>
</tr>
</tbody>
</table>

 

 

 
