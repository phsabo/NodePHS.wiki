# NodePHS

Pinagem

The table below shows how to connect the the pins of the NRF24L01(+) to different boards. CE and CSN are configurable.

<tr>
<th>PIN </th><th>NRF24L01 </th><th>Arduino UNO </th><th>ATtiny25/45/85 [0] </th><th>ATtiny44/84 [1] </th><th>LittleWire [2] </th><th>RPI </th><th>RPi -P1 Connector  </th></tr>
<tr>
<td>1 </td><td>GND </td><td>GND </td><td>pin 4 </td><td>pin 14 </td><td>GND </td><td>rpi-gnd </td><td>(25) </td></tr>
<tr>
<td>2 </td><td>VCC </td><td>3.3V </td><td>pin 8 </td><td>pin 1 </td><td>regulator 3.3V required </td><td>rpi-3v3 </td><td>(17) </td></tr>
<tr>
<td>3 </td><td>CE </td><td>digIO 7 </td><td>pin 2 </td><td>pin 12 </td><td>pin to 3.3V </td><td>rpi-gpio22 </td><td>(15) </td></tr>
<tr>
<td>4 </td><td>CSN </td><td>digIO 8 </td><td>pin 3 </td><td>pin 11 </td><td>RESET </td><td>rpi-gpio8 </td><td>(24) </td></tr>
<tr>
<td>5 </td><td>SCK </td><td>digIO 13 </td><td>pin 7 </td><td>pin 9 </td><td>SCK </td><td>rpi-sckl </td><td>(23) </td></tr>
<tr>
<td>6 </td><td>MOSI </td><td>digIO 11 </td><td>pin 6 </td><td>pin 7 </td><td>MOSI </td><td>rpi-mosi </td><td>(19) </td></tr>
<tr>
<td>7 </td><td>MISO </td><td>digIO 12 </td><td>pin 5 </td><td>pin 8 </td><td>MISO </td><td>rpi-miso </td><td>(21) </td></tr>
<tr>
<td>8 </td><td>IRQ </td><td>- </td><td>- </td><td>- </td><td>- </td><td>- </td><td>- </td></tr>
</table>
<ul>


Simples nó sensor para aplicações em IoT e WSN, testes de protocolos e usos educacionais.
- Utiliza Arduino nano e módulo de rádio nRF24l01+

<img src='https://lh3.googleusercontent.com/YoQYsfEZjHcZI0qzd356ibmy-FBftSWUSOdWD8dlK3fyz8mNV8fCMi3tEeVfpafUJCQOpwAqzzVXwoCJjCBq_g4-t4p8GjbhQzkPf9kUY5-q6qkJOFLuoAFZBfS5SaExdtLbcXaRuQ=w2400' width="250"><img src='https://lh3.googleusercontent.com/_hWFqgI6pMc91vwMz5_Bi7aPwStaCp3isTfhcXw98yaTBR2UAoDydXmXtzbUMBNKslaTAoeRqp2r4EAwximDQ9oOHlV1DBJk2o0Rt2tZnrKWd49H2DGuNU0sXAmGgcEGFQdUT8wZVw=w2400' width="250">

Shield no link
https://easyeda.com/phsabo/nano-nrf24

<img src='https://lh3.googleusercontent.com/FFzgV5a4S_VZNw8kA_4Y3r5mCcMhD5vGZ0nwVNK-s52XhjFqVHzugIOib02sNPCMT1iootj8MaxVusE8mUyZXwM5F2xR-GuThok4SQPQ5DJvRj2slLizRNNQLcRg4NQvcFIzwzMZlA=w2400' width="250" >

https://photos.app.goo.gl/pFragDmK7kdGGmZm8


