#HDD S.M.A.R.T format definition
link: http://www.hdsentinel.com/smart/index.php

![result link](https://github.com/ivan0124/my-study/blob/master/image/20161128_SMART_format_1.png)

#HDD S.M.A.R.T Advan JSON format
![result link](https://github.com/ivan0124/my-study/blob/master/image/20161128_SMART_format_2.png)

#HDD S.M.A.R.T Advan JSON format example
topic: /cagent/admin/\<agentID\>/deviceinfo

```json
{
	"susiCommData": {
		"data": {
			"HDDMonitor": {
				"hddInfoList": [
					{
						"e": [
							{
								"n": "hddType",
								"sv": "STDDisk"
							},
							{
								"n": "hddName",
								"sv": "ST9250315AS"
							},
							{
								"n": "hddIndex",
								"v": 0
							},
							{
								"n": "powerOnTime",
								"v": 14243,
								"u": "hour"
							},
							{
								"n": "hddHealthPercent",
								"v": 100,
								"u": "percent"
							},
							{
								"n": "hddTemp",
								"v": 31,
								"u": "celsius"
							}
						],
						"bn": "Disk0-ST9250315AS",
						"ver": 1,
						"asm": "R"
					}
				],
				"hddSmartInfoList": [
					{
						"BaseInfo": {
							"e": [
								{
									"n": "hddType",
									"sv": "STDDisk"
								},
								{
									"n": "hddName",
									"sv": "ST9250315AS"
								},
								{
									"n": "hddIndex",
									"v": 0
								}
							],
							"bn": "BaseInfo",
							"asm": "R"
						},
						"FreeFallProtection": {
							"e": [
								{
									"n": "type",
									"v": 254
								},
								{
									"n": "flags",
									"v": 12800
								},
								{
									"n": "worst",
									"v": 100
								},
								{
									"n": "value",
									"v": 100
								},
								{
									"n": "vendorData",
									"sv": "000000000000"
								}
							],
							"bn": "FreeFallProtection",
							"asm": "R"
						},
						"UltraDMACRCErrorCount": {
							"e": [
								{
									"n": "type",
									"v": 199
								},
								{
									"n": "flags",
									"v": 15872
								},
								{
									"n": "worst",
									"v": 200
								},
								{
									"n": "value",
									"v": 200
								},
								{
									"n": "vendorData",
									"sv": "00000000000C"
								}
							],
							"bn": "UltraDMACRCErrorCount",
							"asm": "R"
						},
						"UncorrectableSectorCount": {
							"e": [
								{
									"n": "type",
									"v": 198
								},
								{
									"n": "flags",
									"v": 4096
								},
								{
									"n": "worst",
									"v": 100
								},
								{
									"n": "value",
									"v": 100
								},
								{
									"n": "vendorData",
									"sv": "000000000000"
								}
							],
							"bn": "UncorrectableSectorCount",
							"asm": "R"
						},
						"CurrentPendingSectorCount": {
							"e": [
								{
									"n": "type",
									"v": 197
								},
								{
									"n": "flags",
									"v": 4608
								},
								{
									"n": "worst",
									"v": 100
								},
								{
									"n": "value",
									"v": 100
								},
								{
									"n": "vendorData",
									"sv": "000000000000"
								}
							],
							"bn": "CurrentPendingSectorCount",
							"asm": "R"
						},
						"HardwareECCRecovered": {
							"e": [
								{
									"n": "type",
									"v": 195
								},
								{
									"n": "flags",
									"v": 6656
								},
								{
									"n": "worst",
									"v": 45
								},
								{
									"n": "value",
									"v": 47
								},
								{
									"n": "vendorData",
									"sv": "0000031AFA64"
								}
							],
							"bn": "HardwareECCRecovered",
							"asm": "R"
						},
						"Temperature": {
							"e": [
								{
									"n": "type",
									"v": 194
								},
								{
									"n": "flags",
									"v": 8704
								},
								{
									"n": "worst",
									"v": 43
								},
								{
									"n": "value",
									"v": 31
								},
								{
									"n": "vendorData",
									"sv": "000D0000001F"
								}
							],
							"bn": "Temperature",
							"asm": "R"
						},
						"LoadCycleCount": {
							"e": [
								{
									"n": "type",
									"v": 193
								},
								{
									"n": "flags",
									"v": 12800
								},
								{
									"n": "worst",
									"v": 1
								},
								{
									"n": "value",
									"v": 1
								},
								{
									"n": "vendorData",
									"sv": "0000000356EC"
								}
							],
							"bn": "LoadCycleCount",
							"asm": "R"
						},
						"PoweroffRetractCount": {
							"e": [
								{
									"n": "type",
									"v": 192
								},
								{
									"n": "flags",
									"v": 12800
								},
								{
									"n": "worst",
									"v": 100
								},
								{
									"n": "value",
									"v": 100
								},
								{
									"n": "vendorData",
									"sv": "000000000001"
								}
							],
							"bn": "PoweroffRetractCount",
							"asm": "R"
						}
					}
				]
			}
		}
	}
}
```

# HDD ML predict result format 
Topic: /ML_HDD/<deviceID>/predict_result
```json
{
    "HDD_data": 
    {
         "HealthStatus" : 0
    },
    SessionID: 12345
}
```