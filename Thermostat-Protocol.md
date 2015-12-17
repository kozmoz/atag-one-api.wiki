# Discovery

## UDP
For discovery, the thermostat uses UDP. With a regular interval of approximately 10 seconds it broadcasts an UDP message to the local network to port 11,000.

The contents of the message is the word "ONE" followed by a space and the Device ID. At UDP protocol level we know the receiver, so we can tell at what IP address to access the thermostat at.

### Discovery Message Format

The total size of the message contents is exactly 37 bytes.

The message starts with the word ONE (3 bytes), a space (1 byte) and the device ID (33 bytes)

   ONE  | [space] |                 Device ID
:------:|:-------:|:----------------------------------------:
3 bytes | 1 byte  | _______________ 33 bytes _______________   
   ONE  |         |        6808-1401-3109_15-30-001-123

# Control

The device has a REST interface at port 10000.