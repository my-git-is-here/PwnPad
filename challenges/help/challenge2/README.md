# Challenge 2

## Connections 

- [ ] Use a jumper wire to connect the RESET and GROUND Pins on the Arduino Uno.
- [ ] Find the UART header on the PWNPAD.
    1. Connect RX from PWNPAD to channel 0 on analyzer
    2. Connect TX from PWNPAD to channel 1 on analyzer
    3. Connect GND from PWNPAD to GND on analyzer
- [ ] Connect Analyzer to computer with USB cable
- [ ] Set Jumpers for challenge 2
- [ ] Power on PWNPAD
- [ ] Open PulseView and determine width of one bit of traffic.
- [ ] Find BAUD Rate
<summary>Click "Details" for More: Warning!! Spoilers Ahead</summary>

<details>
### Using PulseView
1. Select a sample rate of 2MHZ
2. Select 10M samples
3. Click Run

4. Zoom in on burst of data
5. Measure smallest bit/wave of data and use this formula ```BAUDRATE = 1/T```(T = decimal of time in seconds you get from above)
   
   ![Screenshot of Timing](/docs/img/challenge2_rate.png)
   
#### Decode flag using PulseView
1. Add UART Decoder and assign RX to the channel that has data
2. input the BAUD rate from your calculations
3. Add a binary decoder from under session
   ![Screenshot of Decode steps](/docs/img/challenge2_decode.png)
   
#### Decode flag using Screen/Putty
1. Repeat steps to connect Arduino as a serial bridge from Challenge 1, but choose the baud rate you calcuated.
2. You should see the flag printed over and over
    
    </details>

- [ ] Read and submit flag

