This guide will help you understand about Kibana

**Start and link Kibana to elastic search:**

docker run -d -p 5601:5601 -h kibana --name kibana1 --link elasticsearch1:elasticsearch1 kibana:6.8.1


**Start elastic search**



**Start logstash**
We can customize default port of logstash

*Command to start logstash with below configuration as logstash.conf*

```
./logstash -f /path-to-directory/logstash.conf
To Validate:
sudo ./logstash --config.test_and_exit -f /path/logstash_country.conf
```



Below is the logstash sample config file

```
input {
    file {
        path => "path-to-folder-location/console*.log"
    }
}
output {
    file {
        path => "path-to-folder/output.log"
    }
    elasticsearch {
        hosts => ["localhost:9200"]
    }
}
```


**ELK** Configuration

1. ./kibana
2. ./heartbeat
3. ./metricbeat
4. ./logstash -f /Users/svalapi/Documes/ELK/samples/logstash.conf
5. ./elasticsearch
6. ./auditbeat setup -> next ./audiobeat -e
7. ./metricbeat

Profile name ELK in iTerm