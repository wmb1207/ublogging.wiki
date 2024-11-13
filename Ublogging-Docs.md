Welcome to the ublogging wiki!

## Architectural Design

### Architecture Diagram
![image](https://github.com/user-attachments/assets/91c0ab6d-1d1f-428f-b66d-26c3422a261e)


### Description
ECS: Easy container service - All docker containers will be ran using ECS with Fargate Achieving a simple and serverless approach to containers.  

All the tasks will be configured to auto scale horizontally (Create new instances) once the memory or cpu reach the threshold (60%)

ALB: The load balancer should be configured to distribute the load between all the available containers as well as registering any new instance once the autoscaling get's triggered. 

VCP: A Private VPC where the Containers will be running. Only accessible through the API_GTW


### Project Structure:

The project is written following an Hexagonal Architecture.
```
.
├── Dockerfile
├── Makefile
├── README.md
├── adapters
│   ├── database
│   │   └── mongo
│   │       ├── mongo.go
│   │       ├── mongo_test.go
│   │       ├── post.go
│   │       ├── post_test.go
│   │       └── user.go
│   └── http
│       ├── handler
│       │   ├── post.go
│       │   ├── user.go
│       │   └── user_middleware.go
│       └── router.go
├── cmd
│   └── ublogging
│       ├── __debug_bin3494110053
│       └── main.go
├── conf
├── config
│   ├── config.go
├── docker-compose.dev.yml
├── docker-compose.test.yml
├── go.mod
├── go.sum
├── internal
│   ├── models
│   │   ├── feed.go
│   │   ├── post.go
│   │   ├── post_test.go
│   │   └── user.go
│   ├── repository
│   │   ├── post_repository.go
│   │   ├── user_repository.go
│   └── service
│       ├── base_test.go
│       ├── post_service.go
│       ├── post_service_test.go
│       ├── user_service.go
│       └── user_service_test.go
```