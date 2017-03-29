MagiqMQ needs only one JSON configuration file :


    {
	"Version": "0.1", // the version of the configuration file usefull for change of version. It is automatic updated
	"Topics": [ // list of topics managed
		{
			"Name": "normal-topic",
			"Type": "SIMPLE",
			"Parameters": [
				{
					"Name": "Store", // the way the item are stored
					"Value": "FS" // can be FS : allways stored in file system, RAM : allways stored in memory, or SWAP : stored in memory when item size < MaxRamItemSize, in File System when size > MaxRamItemSize. Nb : only FS is restored
				},
				{
					"Name": "MaxItemSize",
					"Value": "100Mo" // a number and a unit (Ko, Mo, Go), by default, no limitation
				},
				{
					"Name": "MaxRamItemSize",
					"Value": "10Mo" // a number and a unit (Ko, Mo, Go), by default, 10Mo
				},
				{
					"Name": "Distributed",
					"Value": "NO" // is the topic distributed ? by default NO, possible values : NO, 2, 3, ..., 10%, 50%, ...%, ALL
				}
			]
		},
		{
			"Name": "urgent-topic",
			"Type": "SIMPLE",
			"Parameters": [
				{
					"Name": "Store", // the way the item are stored
					"Value": "FS" // can be FS : allways stored in file system, RAM : allways stored in memory, or SWAP : stored in memory when item size < MaxRamItemSize, in File System when size > MaxRamItemSize. Nb : only FS is restored
				},
				{
					"Name": "MaxItemSize",
					"Value": "100Mo" // a number and a unit (Ko, Mo, Go), by default, no limitation
				},
				{
					"Name": "MaxRamItemSize",
					"Value": "10Mo" // a number and a unit (Ko, Mo, Go), by default, 10Mo
				},
				{
					"Name": "Distributed",
					"Value": "NO" // is the topic distributed ? by default NO, possible values : NO, 2, 3, ..., 10%, 50%, ...%, ALL
				}
			]
		},
		{
			"Name": "topic",
			"Type": "VIRTUAL",
			"Topics": [
				"urgent-topic",
				"normal-topic"
			],
			"Parameters": [
				{
					"Name": "Strategy", // the strategy to browse the topics
					"Value": "ORDERED" // can be : ORDERED, ROUND-ROBIN
				} // no other parameter supported
			]			
		}
	],
	"Services": [
		{
			"Name": "ADMIN",
			"Comment": "This service opens web administration. It requires REST service. Parameter : 'root' directory containing admin web files. Can be replaced by apache httpd.",
			"Active": true,
			"Parameters": [
				{
					"Name": "root",
					"Value": "web"
				}
			]
		},
		{
			"Name": "REST",
			"Comment": "This service opens REST API. Parameter : 'port' the listening port.",
			"Active": true,
			"Parameters": [
				{
					"Name": "port",
					"Value": "8080"
				}
			]
		}
	]
    }
