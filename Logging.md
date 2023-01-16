For logging the whole traffic - Filebeat is being used

It's gathering logs from each Docker container and sending to elasticsearch where later it's easy to make any query and find needed logs using Kibana.

# General diagram:

![general logging diagram](https://github.com/proveeder/ruby-microservices-code-sample/blob/main/readme-images/logging-diagram.png)