Monolith application is divided into several microservices:

- ads - main application that is responsible for publishing ads
- auth - service that is responsible for users authentication
- geocoder - service that is responsible for calculating coordinates

# Communication between services implemented through different such as:

- HTTP
- RPC
- AMPQ

# Databases:

- Postgres database for User
- Postgres database for Ads

# General architecture diagram:
![architecture diagram](https://github.com/proveeder/ruby-microservices-code-sample/blob/main/readme-images/architecture-diagram.png)