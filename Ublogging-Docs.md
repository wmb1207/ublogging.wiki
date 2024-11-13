Welcome to the ublogging wiki!

## Architectural Design

### Architecture Diagram
![image](https://github.com/user-attachments/assets/91c0ab6d-1d1f-428f-b66d-26c3422a261e)


### Description
ECS: Easy container service - All docker containers will be ran using ECS with Fargate Achieving a simple and server-less approach to containers.  

All the tasks will be configured to auto scale horizontally (Create new instances) once the memory or cpu reach the threshold (60%)

ALB: The load balancer should be configured to distribute the load between all the available containers as well as registering any new instance once the auto scaling gets triggered. 

S3Bucket: A bucket must be created to store all static files like pictures and videos. Then on the post it only gets stored the link to the object on the bucket.

MongoDB: Mongo was chosen to store all the data due to the fact that each post could have text content, pictures or videos getting into a dynamic document design. The lose of performance during updates is not a problem since this application depends mostly on reads.

API_GTW: The entry point to the main application.

VCP: A Private VPC where the Containers will be running. Only accessible through the API_GTW

Secrets Manager: Used to store all the env configs for the ECS Tasks


#### IAC

All the Infrastructure will be written using Terraform with an s3bucket + dynamodb table use as support to centralize the terraform states and prevent simultaneous reads and writes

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