Since logs are already in JSON format, importing existing logs to Elastic and Logstash is straightforward. 
For the old format of Syrup (pre-0.4.0) the following script is used:
```
input { 
	file {
		path => "/path/to/activity.log"
		start_position => "beginning"
		codec => "json"
	} 
}

filter {
	dissect {
		mapping => {
			"srcIP" => "%{ip}:%{port}"
		}
    }
	geoip {
		source => "ip"
	}
	date {
		match => [ "time" , "ISO8601" ]
	}
}

output {
	stdout { }
	elasticsearch { hosts => ["localhost:9200"] }
}
```
The config script will:
- Read in `/path/to/activity.log` from the beginning of the file
- Split `srcIP` into `ip` and `port`
- Geotag field `ip`
- Read the field `time` as time understandable by Logstash/Elastic