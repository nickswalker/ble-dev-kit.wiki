No | Name | Description | CC2540 Pin Name (# - Description)
---|------|-------------|------------
1  | UART_TX | UART Interface | P1_6 
2  | UART_RX | UART Interface | P1_7
3  | UART_CTS | UART Interface | P1_4
4  | UART_RTS | UART Interface P1_5
5  | NC | No connection
6  | NC | No connection
7  | NC | No connection | P2_2
8  | NC | No connection | P2_1
9  | NC | No connection | P2_0
10  | NC | No connection
11  | RESETB | Reset if low longer than 100ms | RESET_N
12  | VCC | 3.3v
13  | GND | Ground
14  | GND | Ground
15  | USB_D- | USB interface | 2
16  | NC | No connection
17  | NC | No connection
18  | NC | No connection
19  | NC | No connection
20  | USB_D+ | USB Interface
21  | GND | Ground
22  | GND | Ground
23  | PIO0 | System key | P1_3
24  | PIO1 | System LED | P1_2
25  | PIO2 | Programmable input/output line | P1_1
26  | PIO3 | Programmable input/output line | P1_0
27  | PIO4 | Programmable input/output line | P0_7
28  | PIO5 | Programmable input/output line | P0_6
29  | PIO6 | Programmable input/output line | P0_5
30  | PIO7 | Programmable input/output line | P0_4
31  | PIO8 | Programmable input/output line | P0_3
32  | PIO9 | Programmable input/output line | P0_2
33  | PI10 | Programmable input/output line | P0_1
34  | PI11 | Programmable input/output line | P0_0

Pulled from the [HM-10 datasheet](http://www.jnhuamao.cn/bluetooth40_en.rar) and referenced with the [CC2540 datasheet](http://wiki.microduino.net/images/1/1b/Cc2540_datasheet.pdf).
[Other sources](http://smart-prototyping.com/Bluetooth-4.0-BLE-Module.html) claim that some of the unconnected pins are PCM audio pins, but this is likely a mistake; the CC2540 does not have audio capabilities. It's possible the site simply typed in the pins from another TI CC2xxx chip that does.