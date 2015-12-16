Todo: Needs more documentation

# Discovery

For discovery, it uses UDP. Every 10 seconds it broadcasts an UDP message to port 11000.

The contents of the message is the word "ONE" followed by a space and the Device ID.

# Control

The device has a REST interface at port 10000.