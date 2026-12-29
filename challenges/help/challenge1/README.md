# Challenge 1

## Connections 

- [ ] Use a jumper wire to connect the RESET and GROUND Pins on the Arduino Uno.
- [ ] Find the UART header on the PWNPAD.
    1. Connect RX from PWNPAD to the RX on Arduino
    2. Connect TX from PWNPAD to the RX on Arduino
    3. Connect GND from PWNPAD to GND on Arduino
- [ ] Connect Arduino to Computer
- [ ] Set Jumpers for challenge 1
- [ ] Power on PWNPAD
       
![Arduino Wiring for Serial Bridge](/docs/img/Arduino_UART_Bridge.png)

- [ ] Open Putty/screen and connect to Arduino (COMx on windows or /dev/ttyUSBx on linux) Use the default BAUD rate.
### Linux
1. ```ls -tr1 /dev/tty* | tail -n 1``` right after plugging in your device (usually /dev/ttyUSB0 or /dev/ttyACM0)
2. ```screen /dev/USB0```

### Windows
1. Find com port board is connected to using Device Manager
![Putty Connection Settings](/docs/img/Putty_connection_settings.png)

- [ ] Read and submit flag

