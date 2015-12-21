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

## REST Interface

The thermostat runs a REST service at port 10,000.

To successfully communicate with the thermostat, the connecting device needs authorization first. 

### Request Authorization

The user has to grant authorization to a device that wants to connect. When the authorization request is send, the user has to physically push the "Okay" button at the thermostat.

**URL** 

    http://<host>:10000/pair_message

**Method**

    POST

**Data**

Model
``` Text
{
	"pair_message": {
		"seqnr": [number],
		"accounts": {
			"entries": [
				{
					"user_account": [string],
					"mac_address": [alphanumeric],
					"device_name": [string],
					"account_type": [number]
				}
			]
		}
	}
}
```

Example
``` JSON
{
	"pair_message": {
		"seqnr": 1,
		"accounts": {
			"entries": [
				{
					"user_account": "",
					"mac_address": "61:42:08:B7:E4:90",
					"device_name": "RaspberryPI",
					"account_type": 0
				}
			]
		}
	}
}
```

**Success Response**

The pair reply `acc_status` field contains the result of the authorization request.

When access granted:
``` JSON
{
	"pair_reply": {
		"seqnr": 1,
		"acc_status": 2
	}
}
```

When access pending; the user has not granted and not denied the authorization request:
``` JSON
{
	"pair_reply": {
		"seqnr": 1,
		"acc_status": 1
	}
}
```

When access denied; the user has denied the authorization request:
``` JSON
{
	"pair_reply": {
		"seqnr": 1,
		"acc_status": 3
	}
}
```


JSON documentation is loosely based on template https://bocoup.com/weblog/documenting-your-api