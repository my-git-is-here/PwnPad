# Challenge 4
## Connections

- [ ] Connect Jumpers to PWNPAD for Challenge 4
- [ ] Connect GND from PWNPAD to GND for Logic Analyzer
- [ ] Connect SCL from PWNPAD to a channel on Logic Analyzer
- [ ] Connect SDA from PWNPAD to a channel on Logic Analyzer
# SPOILERS
<summary>Click "Details for More: WARNING!! Spoilers ahead</summary>

<details>
  
![Screenshot of connections for I2C](/docs/img/challenge3_connection.jpg)

- [ ] Set Speed in logic Analyzer to 16Mhz
- [ ] Set Samples to 20M
- [ ] Set I2C decoder and map to channels. Refer to last challenge for details
- [ ] Run capture

![Screenshot of address capture](/docs/img/challenge4_address.png)

We have found only that it is writing to an address but nothing else.  We see that the write is not ACK'd.  What happens if we ACK that address and listen
for incoming data?

- [ ] Connect GND from PWNPAD to Arduino GND
- [ ] Connect SCL from PWNPAD to Arduino SCL
- [ ] Connect SDA from PWNPAD to Arduino SDA
### Example Code
<summary>Click "Deatils" for More: WARNING!! Spoilers Ahead</summary>

<details>
  
- [ ] Modify sketch with address you found
- [ ] Upload sketch to Arduino (make sure that the GND and RESET PIN are NOT bridged)
```c++
#include <Wire.h>

byte RxByte;

void I2C_RxHandler(int numBytes)
{
  while(Wire.available()) {  // Read Any Received Data
    RxByte = Wire.read();
    Serial.write(RxByte);
  }
  Serial.println();
}

void setup() {
  Serial.begin(9600);
  Wire.begin(0x00); // Initialize I2C (Slave Mode: address found in analyzer )
  Wire.onReceive(I2C_RxHandler);
}

void loop() {
  // Nothing To Be Done Here
}
```
</details>

- [ ] Connect to Arduino over serial like you did in challenge 1 and 2 and get your flag
</details>

## End
- [ ] Submit Flag
