# Table of content
- [buzzer](#buzzer)
  - [buzzer_on_off](#buzzer_on_off)
  - [play_melody](#play_melody)

# buzzer
## buzzer_on_off
`cd output/buzzer/buzzer_on_off`

Test the buzzer my making "blink" it.

## play_melody

`cd output/buzzer/play_melody`

Play the melody you want by specifying the note (from the constants in `musical-notes.h`) and the length.
Assuming that:
1. the base time of 4/4
2. `4'000 ms = 4 seconds = 1 second * 4 musical measures = 60 BMP` (Beats per Minutes)

Then, the notes' length are:

<table>
<tr>
<th>type</th>
<th>computations</th>
<th>length</th>
</tr>

<tr>
<td>whole note</td>
<td> <code> 4000 * 1 = 4000 / 1 </code> </td>
<td> <code> 4000 </code> </td>
</tr>

<tr>
<td>half note</td>
<td> <code> 4000 * (1/2) = 4000 / 2 </code> </td>
<td> <code> 2000 </code> </td>
</tr>

<tr>
<td>quarter note</td>
<td> <code> 4000 * (1/4) = 4000 / 4 </code> </td>
<td> <code> 1000 </code> </td>
</tr>

<tr>
<td>eighth note</td>
<td> <code> 4000 * (1/8) = 4000 / 8 </code> </td>
<td> <code> 500 </code> </td>
</tr>

<tr>
<td>sixteenth note</td>
<td> <code> 4000 * (1/16) = 4000 / 16 </code> </td>
<td> <code> 250 </code> </td>
</tr>

<tr>
<td>thirty-two note</td>
<td> <code> 4000 * (1/32) = 4000 / 32 </code> </td>
<td> <code> 125 </code> </td>
</tr>

<tr>
<td>sixty-four note</td>
<td> <code> 4000 * (1/64) = 4000 / 64 </code> </td>
<td> <code> 62.5 </code> </td>
</tr>

</table>

Notes with dot:
<table>
<tr>
<th>type</th>
<th>computations</th>
<th>length</th>
</tr>

<tr>
<td>dotted whole note</td>
<td> <code> 1000 * 3/2 = 1000 / (2/3) = (1000 / 1) + (1000 / 2) </code> </td>
<td> <code> 1500 </code> </td>
</tr>

<tr>
<td>dotted half note</td>
<td> <code> 1000 * 3/4 = 1000 / (4/3) = (1000 / 2) + (1000 / 4) </code> </td>
<td> <code> 750 </code> </td>
</tr>

<tr>
<td>dotted quarter note</td>
<td> <code> 1000 * 3/8 = 1000 / (8/3) = (1000 / 4) + (1000 / 8) </code> </td>
<td> <code> 375 </code> </td>
</tr>

<tr>
<td>dotted eighth note</td>
<td> <code> 1000 * 3/16 = 1000 / (16/3) = (1000 / 8) + (1000 / 16) </code> </td>
<td> <code> 187.50 </code> </td>
</tr>

<tr>
<td>dotted sixteenth note</td>
<td> <code> 1000 * 3/32 = 100 / (32/3) = (1000 / 16) + (1000 / 32) </code> </td>
<td> <code> 93.75 </code> </td>
</tr>

<tr>
<td>dotted thirty-two note</td>
<td> <code> 1000 * 3/64 = 1000 / (64/3) = (1000 / 32) + (1000 / 64) </code> </td>
<td> <code> 46.875 </code> </td>
</tr>
</table>
