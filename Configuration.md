MagiqMQ needs only one JSON configuration file :
<code json>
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
					"Value": "100Mo" // a number and a unit, by default, no limitation
				},
				{
					"Name": "MaxRamItemSize",
					"Value": "10Mo" // a number and a unit, by default, 10Mo
				}
			]
		},
		{
			"Name": "urgent-topic",
			"Type": "SIMPLE"
		},
		{
			"Name": "topic",
			"Type": "VIRTUAL",
			"Topics": [
				"urgent-topic",
				"normal-topic"
			],
			"Strategy": "ORDERED"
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
</code>
