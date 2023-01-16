For monitoring, all of the microservices - Grafana is being used. It allows to check the status of application responses, crashes, throughput, etc. as well as a health check of the machine application works on.

Gem for gathering all information from the microservices:

```shell
prometheus-client ~> 2.1.0
```

# Examples of charts you can easily configure in Grafana:

- ### Response time and Requests rate of Auth microservice
![auth monitoring diagram](https://github.com/proveeder/ruby-microservices-code-sample/blob/main/readme-images/auth-response-monitoring.jpeg)

- ### Disk I/O status
![disc i/o status monitoring](https://github.com/proveeder/ruby-microservices-code-sample/blob/main/readme-images/system-disk-io-monitoring.jpeg)