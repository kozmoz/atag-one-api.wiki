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

The user has to grant authorization to a device that wants to connect. When the authorization request is send, the user has to physically push the "Yes" button at the thermostat when is asks for permission.

**URL** 

    http://<host>:10000/pair_message

**Method**

    POST

**Data**

Data model of REST JSON body payload.

Name                                         | Type   | Required |                 Description
:--------------------------------------------|:-------|:--:|:--------------------------------------------------
pair_message.seqnr                           | Int    | Y | Set to 1
pair_message.accounts.entries[].user_account | String | Y | Email address of Atag Portal account. May be empty
pair_message.accounts.entries[].mac_address  | String | Y | Unique identification of connection device
pair_message.accounts.entries[].device_name  | String | Y | Name to show on thermostat display
pair_message.accounts.entries[].account_type | Int    | Y | Type of account. 0 = user, 1 = service

Example

``` JSON
{
	"pair_message": {
		"seqnr": 1,
		"accounts": {
			"entries": [
				{
					"user_account": "",
					"mac_address": "A1:12:18:B6:E2:99",
					"device_name": "RaspberryPI",
					"account_type": 0
				}
			]
		}
	}
}
```

**Success Response**

Data model of JSON response.

Name                  | Type   | Required |                 Description
:---------------------|:-------|:--------:|:--------------------------------------------------
pair_reply.seqnr      | Int    |    Y     | Set to 1
pair_reply.acc_status | Int    |    Y     | Result of auth request. 1 = pending, 2 = granted, 3 = denied

When access status is *pending*, the user has yet not granted or not denied the authorization request.

Example of successful granted response

``` JSON
{
	"pair_reply": {
		"seqnr": 1,
		"acc_status": 2
	}
}
```


---
JSON documentation is loosely based on template https://bocoup.com/weblog/documenting-your-api