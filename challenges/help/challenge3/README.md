# Challenge 3
## Connections
- [ ] Put Jumpers in correct position for challenge 3
- [ ] Connect the GND from I2C port to Logic Analyzer GND
- [ ] Connect the SCL from I2C port to channel 0 on Logic Analyzer
- [ ] Connect the SDA from I2C port to channel 1 on Logic Analyzer
- [ ] Open PulseView and turn PWNPAD on
## SPOILERS
<summary>Click "Details" for More: Warning!! Spoilers Ahead</summary>
<details>
![Screenshot of connections on PWNPAD to Logic Analyzer](/docs/img/challenge3_connection.jpg)

- [ ] Setup PulseView
      
      1. Set Speed to 16Mhz
      2. Set sample size to 20M
      3. Add I2C Decoder and map the appropriate SCL and SDA ports to the channels you connected them to
      4. Run capture
      5. Ensure you have binary decoder on under session
      6. Flip the dropdown in the Binary Decoder frame to "Address Write"

![Screenshot of PulseView config for this challenge](/docs/img/challenge3_decode.png)


The code here is writing different addresses to try to get a response, none of the addresses were ack'd, which you can see in your analyzer results.
In this case it spelled out the flag, but in real scenarios it may be expecting an ACK to send further data/instructions.
</details>

# End
- [ ] Submit Flag
