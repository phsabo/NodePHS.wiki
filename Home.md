# NodePHS

Simples nó sensor para aplicações em IoT e WSN, testes de protocolos e usos educacionais.
- Utiliza Arduino nano, Raspberry Pi e módulo de rádio nRF24l01+
- Para as ligações siga as orientações da tabela:

| PIN | nRF24L01+ | Arduino UNO/NANO | RPI | RPi 3 model B pinout |
| :---: | -------- | ----------- | --- | :----------------: |
|1 | GND | GND | rpi-gnd | (25) |
|2 | VCC | 3.3V | rpi-3v3 | (17) |
|3 | CE | digital 7 | rpi-gpio22 | (15) |
|4 | CSN | digital 8 | rpi-gpio8 | (24) |
|5 | SCK | digital 13 | rpi-sckl | (23) |
|6 | MOSI | digital 11 | rpi-mosi | (19) |
|7 | MISO | digital 12 | rpi-miso | (21) |
|8 | IRQ | - | - | - |

Caso utilize alimentação de 3,3v do arduino Nano, devido à baixa corrente, coloque um capacitor na alimentação do nRF24, utilize 250kbps de velocidade e potência mínima de transmissão.

PCB single layer pronto para uso do Nó. Para potências e taxas de transmissão maiores que o mínimo é necessário regulador de tensão de 3,3v (ams1117 3.3)
Shield no link
https://easyeda.com/phsabo/nano-nrf24

<img src='https://lh3.googleusercontent.com/YoQYsfEZjHcZI0qzd356ibmy-FBftSWUSOdWD8dlK3fyz8mNV8fCMi3tEeVfpafUJCQOpwAqzzVXwoCJjCBq_g4-t4p8GjbhQzkPf9kUY5-q6qkJOFLuoAFZBfS5SaExdtLbcXaRuQ=w2400' width="250"><img src='https://lh3.googleusercontent.com/_hWFqgI6pMc91vwMz5_Bi7aPwStaCp3isTfhcXw98yaTBR2UAoDydXmXtzbUMBNKslaTAoeRqp2r4EAwximDQ9oOHlV1DBJk2o0Rt2tZnrKWd49H2DGuNU0sXAmGgcEGFQdUT8wZVw=w2400' width="250">

PCB

<img src='https://lh3.googleusercontent.com/q5X3u5aKVPCRGmnR8Am3STUc0p-VLp4Jw_zQ3FwtSXdz4cmcrnVQIWNXsebQF1o0iSh2zVnUrXfKebH8sFRAlDXHKEv7d7M94hlsm-3Tk16fZo1Cm5c-kfXP3N0nbVJCywSqstOU-Q=w2400' width="400">

PCB

<img src='https://lh3.googleusercontent.com/FFzgV5a4S_VZNw8kA_4Y3r5mCcMhD5vGZ0nwVNK-s52XhjFqVHzugIOib02sNPCMT1iootj8MaxVusE8mUyZXwM5F2xR-GuThok4SQPQ5DJvRj2slLizRNNQLcRg4NQvcFIzwzMZlA=w2400' width="250" >

Nó montado

<img src='https://lh3.googleusercontent.com/-PWDcfUNX18hjcV2NHcgeyk7OdF6xI_Im6QH9TYWuxghEezylQ_gXIykoNJb2gBpn-Bpa8qKpiCTQZyq9op7q67SPEAsuzqGyw6Pxc1te013IRwLYP3deE2osvDOo66kl_iyL3_JEg=w2400' width="250" >

Nó montado

Biblioteca para comunicação:

https://github.com/nRF24/RF24