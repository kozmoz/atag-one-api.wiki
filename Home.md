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

**Payload**

Data model of REST JSON body payload.  
*All fields are required.*

Name                    | Type   | Description
:-----------------------|:-------|:----------------------------------------------------
/pair_message           | -   | 
.seqnr                  | Int    | Set to 1
/pair_message/accounts  | -   | 
.entries[].user_account | String | Email address of Atag Portal account. May be empty
.entries[].mac_address  | String | Unique identification of connecting device
.entries[].device_name  | String | Name to show on thermostat display
.entries[].account_type | Int    | Type of account. 0 = user, 1 = service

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

Name                  | Type   | Description
:---------------------|:-------|:------------------------------------------------------
pair_reply.seqnr      | Int    | Same as request
pair_reply.acc_status | Int    | Result of auth request. 1=*pending*, 2=*granted*, 3=*denied*

When access status is *pending*, the user has not yet granted or denied the authorization request.

Example

``` JSON
{
	"pair_reply": {
		"seqnr": 1,
		"acc_status": 1
	}
}
```




### Retrieve Info

Retrieve schedules, configuration, reports, status and info about wifi networks.

**URL** 

    http://<host>:10000/retrieve

**Method**

    POST

**Payload**

Data model of REST JSON body payload.  
*All fields are required.*

Name                       | Type   | Description
:--------------------------|:-------|:----------------------------------------------------
/retrieve_message          | -      | 
.seqnr                     | Int    | Set to 1
.account_auth.user_account | String | Y | Email address of Atag Portal account. May be empty
.account_auth.mac_address  | String | Y | Unique identification of connecting device (See Authorization)
.info                      | Int    | Type of information request

The types of information requests:
- 01 = Control
- 02 = Schedules
- 04 = Configuration
- 08 = Report
- 16 = Status
- 32 = Wifi scan

To receive more than one type of message at the same time, the message types can be added up. 
To request e.g. both *schedules* and *status*, the type of information request is 02 + 16 = *18*. 

Example

``` JSON
{
	"retrieve_message": {
		"seqnr": 0,
        "account_auth": {
            "user_account": "email@gmail.com",
            "mac_address": "A1:12:18:B6:E2:99",
        },
		"info": 18
	}
}
```

**Success Response**

Data model of full JSON response.  
All temperatures are degrees celsius, round by one decimal.

Name                      | Type   | Description
:-------------------------|:-------|:------------------------------------------------------
/retrieve_reply           | -      | 
.seqnr                    | Int    | Same as request
.acc_status               | Int    | Result of auth request. 1=*pending*, 2=*granted*, 3=*denied*
                          | -      | 
.status.device_id         | String | Unique identification of connecting device
.status.device_status     | Int    | _todo_
.status.connection_status | Int    | _todo_
.status.date_time         | Int    | Current time in seconds sinds 2000
                          | -      | 
.report.report_time       | Int   | Report time in seconds sinds 2000
.report.burning_hours     | Int    | Total operating hours
.report.device_errors     | String | Device error message
.report.boiler_errors     | String | Boiler error message
.report.room_temp         | Number | Current room temperature 
.report.outside_temp      | Number | Current outside temperature
.report.dbg_outside_temp  | Number | _todo_
.report.pcb_temp          | Number | Printed Circuit Board temperature? 
.report.ch_setpoint       | Number | Central Heating setpoint temperature
.report.dhw_water_temp    | Number | Domestic Hot Water temperature
.report.ch_water_temp     | Number | Central Heating Water temperature 
.report.dhw_water_pres    | Number | Domestic Hot Water pressure 
.report.ch_water_pres     | Number | Central Heating water pressure
.report.ch_return_temp    | Number | Central Heating return temperature 
.report.boiler_status     | Int    | _todo_
.report.boiler_config     | Int    | _todo_
.report.ch_time_to_temp   | Int    | Central Heating time to temperature?
.report.shown_set_temp    | Number | Central Heating Target temperature 
.report.power_cons        | Int    | Power consumption?
.report.rssi              | Int    | Received signal strength indication?
.report.current           | Int    | _todo_
.report.voltage           | Int    | _todo_
.report.resets            | Int    | _todo_
.report.memory_allocation | Int    | _todo_
                          | -      | 
.control.ch_status          | Int    | _todo_
.control.ch_control_mode    | Int    | _todo_
.control.ch_mode            | Int    | _todo_
.control.ch_mode_duration   | Int    | _todo_
.control.ch_mode_temp       | Number | Central Heating target temperature
.control.dhw_temp_setp      | Number | DHW temperature setpoint
.control.dhw_status         | Int    | _todo_
.control.dhw_mode           | Int    | _todo_
.control.dhw_mode_temp      | Int    | DHW taregt temperature
.control.weather_temp       | Number | Current outside temperature
.control.weather_status     | Int    | _todo_
.control.vacation_duration  | Int    | _todo_
.control.extend_duration    | Int    | _todo_
.control.fireplace_duration | Int    | _todo_
                          | -        | 
/schedules                | -        | 
.ch_schedule.base_temp    | Number   | Central Heating schedule base temperature 
.ch_schedule.entries      | Number[] | _todo_
.dhw_schedule.base_temp   | Number   | DHW schedule base temperature
.dhw_schedule.entries     | Number[] | _todo_
                          | -        | 
.configuration.report_url           | String | URL of location the thermostat reports to (SSL/https)
.configuration.download_url         | String | URL for firmware updates (http)  
.configuration.boiler_id            | String | Boiler ID  
.configuration.boiler_det_type      | Int    | _todo_  
.configuration.language             | Int    | _todo_  
.configuration.pressure_unit        | Int    | _todo_  
.configuration.temp_unit            | Int    | _todo_  
.configuration.time_format          | Int    | _todo_  
.configuration.time_zone            | Int    | _todo_  
.configuration.summer_eco_mode      | Int    | _todo_  
.configuration.summer_eco_temp      | Number | _todo_  
.configuration.shower_time_mode     | Int    | _todo_  
.configuration.comfort_settings     | Int    | _todo_  
.configuration.room_temp_offs       | Number | _todo_  
.configuration.outs_temp_offs       | Number | _todo_  
.configuration.ch_temp_max          | Number | _todo_  
.configuration.ch_vacation_temp     | Number | _todo_  
.configuration.start_vacation       | Int    | _todo_  
.configuration.wd_k_factor          | Number | _todo_  
.configuration.wd_exponent          | Number | _todo_  
.configuration.wd_control_temp      | Number | _todo_  
.configuration.climate_zone         | Number | _todo_  
.configuration.wd_temp_offs         | Number | _todo_  
.configuration.dhw_legion_day       | Int    | _todo_  
.configuration.dhw_legion_time      | Int    | _todo_  
.configuration.dhw_boiler_cap       | Int    | _todo_  
.configuration.ch_building_size     | Int    | _todo_  
.configuration.ch_heating_type      | Int    | _todo_  
.configuration.ch_isolation         | Int    | _todo_  
.configuration.installer_id         | String | Identification of support company  
.configuration.disp_brightness      | Int    | Display brightness  
.configuration.ch_mode_vacation     | Int    | _todo_  
.configuration.ch_mode_extend       | Int    | _todo_  
.configuration.support_contact      | String | Description of support company  
.configuration.privacy_mode         | Int    | _todo_  
.configuration.ch_max_set           | Number | Absolute max temperature central heating  
.configuration.ch_min_set           | Number | Absolute min temperature central heating  
.configuration.dhw_max_set          | Number | _todo_  
.configuration.dhw_min_set          | Number | _todo_  
.configuration.mu                   | Number | _todo_  
.configuration.dhw_legion_enabled   | Int    | _todo_  
.configuration.frost_prot_enabled   | Int    | _todo_  
.configuration.frost_prot_temp_outs | Number | _todo_  
.configuration.frost_prot_temp_room | Number | _todo_  
.configuration.wdr_temps_influence  | Int    | _todo_  
.configuration.max_preheat          | Int    | _todo_  
                                    | -      | 
.wifi_scan.ssid_list[]          | []     | List of Wifi network SSID's found  
.wifi_scan.ssid_list[].SSID     | String | Wifi SSID  
.wifi_scan.ssid_list[].RSSI     | Int    | Wifi signal strength  
.wifi_scan.ssid_list[].SECURITY | Int    | Type of security (2=WPA)  

Glossary:

Abbreviation | Description
:------------|:--------------------------------------------------------------------------------------
  CH         | Central Heating (CH)
  DHW        | Water heated for uses other than space heating is also called domestic hot water (DHW)


Example of full JSON response.

``` JSON
{
  "retrieve_reply": {
    "seqnr": 0,
    "status": {
      "device_id": "6808-1401-3109_15-30-001-123",
      "device_status": 16385,
      "connection_status": 23,
      "date_time": 504130530
    },
    "report": {
      "report_time": 504130530,
      "burning_hours": 331.65,
      "device_errors": "",
      "boiler_errors": "",
      "room_temp": 20.0,
      "outside_temp": 12.3,
      "dbg_outside_temp": 22.8,
      "pcb_temp": 26.4,
      "ch_setpoint": 24.6,
      "dhw_water_temp": 45.0,
      "ch_water_temp": 20.0,
      "dhw_water_pres": 0.0,
      "ch_water_pres": 1.2,
      "ch_return_temp": 20.0,
      "boiler_status": 516,
      "boiler_config": 772,
      "ch_time_to_temp": 0,
      "shown_set_temp": 20.0,
      "power_cons": 1716,
      "rssi": 24,
      "current": -12,
      "voltage": 3872,
      "resets": 8,
      "memory_allocation": 2800
    },
    "control": {
      "ch_status": 9,
      "ch_control_mode": 0,
      "ch_mode": 1,
      "ch_mode_duration": 0,
      "ch_mode_temp": 20.0,
      "dhw_temp_setp": 60.0,
      "dhw_status": 5,
      "dhw_mode": 1,
      "dhw_mode_temp": 60.0,
      "weather_temp": 12.3,
      "weather_status": 5,
      "vacation_duration": 0,
      "extend_duration": 0,
      "fireplace_duration": 10800
    },
    "schedules": {
      "ch_schedule": {
        "base_temp": 15.0,
        "entries": [
          [
            [
              420,
              540,
              20.0
            ],
            [
              1020,
              1380,
              20.0
            ]
          ],
          [
            [
              420,
              540,
              20.0
            ],
            [
              1020,
              1380,
              20.0
            ]
          ],
          [
            [
              420,
              540,
              20.0
            ],
            [
              1020,
              1380,
              20.0
            ]
          ],
          [
            [
              420,
              540,
              20.0
            ],
            [
              1020,
              1380,
              20.0
            ]
          ],
          [
            [
              420,
              540,
              20.0
            ],
            [
              1020,
              1380,
              20.0
            ]
          ],
          [
            [
              420,
              1380,
              20.0
            ]
          ],
          [
            [
              420,
              1380,
              20.0
            ]
          ]
        ]
      },
      "dhw_schedule": {
        "base_temp": 60.0,
        "entries": [
          [],
          [],
          [],
          [],
          [],
          [],
          []
        ]
      }
    },
    "configuration": {
      "report_url": "https://reportprd.atag-one.com:443/api/message",
      "download_url": "http://firmware.atag-one.com:80/R42",
      "boiler_id": "P154230065",
      "boiler_det_type": 1,
      "language": 0,
      "pressure_unit": 0,
      "temp_unit": 0,
      "time_format": 1,
      "time_zone": 0,
      "summer_eco_mode": 0,
      "summer_eco_temp": 10.0,
      "shower_time_mode": 0,
      "comfort_settings": 0,
      "room_temp_offs": 0.0,
      "outs_temp_offs": 0.0,
      "ch_temp_max": 55.0,
      "ch_vacation_temp": 12.0,
      "start_vacation": 0,
      "wd_k_factor": 2.0,
      "wd_exponent": 1.4,
      "wd_control_temp": 0.0,
      "climate_zone": -12.0,
      "wd_temp_offs": 0.0,
      "dhw_legion_day": 3,
      "dhw_legion_time": 3,
      "dhw_boiler_cap": 0,
      "ch_building_size": 2,
      "ch_heating_type": 3,
      "ch_isolation": 1,
      "installer_id": "102749",
      "disp_brightness": 75,
      "ch_mode_vacation": 604800,
      "ch_mode_extend": 3600,
      "support_contact": "Installatiebedrijf\r\nTijhaar-Vilsteren BV\r\n\r\n0529458288",
      "privacy_mode": 0,
      "ch_max_set": 85.0,
      "ch_min_set": 20.0,
      "dhw_max_set": 10.0,
      "dhw_min_set": 10.0,
      "mu": 0.00,
      "dhw_legion_enabled": 1,
      "frost_prot_enabled": 0,
      "frost_prot_temp_outs": 0.0,
      "frost_prot_temp_room": 4.0,
      "wdr_temps_influence": 0,
      "max_preheat": 1440
    },
    "acc_status": 2,
    "wifi_scan": {
      "ssid_list": [
        {
          "SSID": "Ziggo06432",
          "RSSI": 7,
          "SECURITY": 2
        },
        {
          "SSID": "Ziggo",
          "RSSI": 6,
          "SECURITY": 2
        },
        {
          "SSID": "devolo-bcf2af9f1c0d",
          "RSSI": 2,
          "SECURITY": 2
        }
      ]
    }
  }
}
```

### Update Info

Update schedules, configuration and control.

**URL** 

    http://<host>:10000/update

**Method**

    POST

**Payload**

Data model of REST JSON body payload.  
*All fields are required.*

Name               | Type   | Required | Description
:------------------|:-------|:--------:|:----------------------------------------------------
/update_message    | -      |          |
.seqnr             | Int    |    Y     | Set to 0
.account_auth.user_account | String | Y | Email address of Atag Portal account. May be empty
.account_auth.mac_address  | String | Y | Unique identification of connecting device (See Authorization)
.device            | Object |    N     | _todo_
.status            | Object |    N     | _todo_
.report            | Object |    N     | _todo_
.configuration     | Object |    N     | Configuration object to save
.schedules         | Object |    N     | Schedule to save
.control           | Object |    N     | Control value to set, e.g. target temperature

Example of setting the target temperature to 18 degrees celsius:

``` JSON
{
  "update_message": {
    "seqnr": 0,
    "account_auth": {
      "user_account": "email@gmail.com",
      "mac_address": "A1:12:18:B6:E2:99"
    },
    "device": null,
    "status": null,
    "report": null,
    "configuration": null,
    "schedules": null,
    "control": {
      "ch_mode_temp": 17
    }
  }
}
```

**Success Response**

Data model of example JSON response.  

Name                      | Type   | Description
:-------------------------|:-------|:------------------------------------------------------
/update_reply             | -      | 
.seqnr                    | Int    | Same as request
.acc_status               | Int    | Result of auth request. 1=*pending*, 2=*granted*, 3=*denied*
                          | -      | 
.status.device_id         | String | Unique identification of thermostat
.status.device_status     | Int    | _todo_
.status.connection_status | Int    | _todo_
.status.date_time         | Int    | Current time in seconds sinds 2000

Example of full JSON response.

``` JSON
{
  "update_reply": {
    "seqnr": 0,
    "status": {
      "device_id": "6808-1401-3109_15-30-001-123",
      "device_status": 16385,
      "connection_status": 23,
      "date_time": 504142115
    },
    "acc_status": 2
  }
}
```
---
JSON documentation is loosely based on template https://bocoup.com/weblog/documenting-your-api
