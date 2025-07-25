# Overview

Write a proposal for a RESTful web service to manage a list of employees, using Java Spring Boot and GreenLake Cloud Platform.

The specific requirements for this service include the following:

It should support the GET, POST, DELETE, and UPDATE commands. The GET command should return the full list of employees, while the POST, DELETE, and UPDATE commands should affect individual entries.
Each entry should have the following fields: first_name, last_name, employee_id, email, and title.
This data should be stored on a private cloud server.

Java Spring Boot = tool that makes developing web apps and microservices with Java spring easier - gives ability to create standalone applications, autoconfig and opinionated approach to config

1. Autoconfig
- Initializes app with pre set dependencies

2. Opinionated approach
- Adds dependencies and decides on default values based on project needs

3. Standalone applications
- Has an embedded server allowing for easy deploy - you can start your app by just "hitting run"

Java Spring =  Java framework

Spring Framework benefits:

1. Dependency injection 
2. Data binding, type conversions, validation, exception handling, resource/ event management, testing capabilities
3. Integrates with Java EE technologies - RMI, AMQP, Java Web Services


REST Architecture

- Representational State Transfer
- Structural design approach of APIs
- High Level Design principles
- Provides client with resources (represented by URIs/Global IDs)
- In REST architecture, resources are represented as JSON, text, XML formats etc.
- Makes use of HTTP application layer protocol and it s methods: GET, POST, DELETE, PUT

GET - retrieves read-only access resources; 
POST - creates new resource;
PUT - updates existing resource or creates new resource;
DELETE - removes existing resource;

Web services = a type of API, apps that interconnect other web applications, language transparent


Types of Web Services

# SOAP web services

XML- based protocol, usees SOAP Web Service for security
SOAP offers a wrapper for sending web based messages

# REST web services 

- Style architecture for software
- Resources are accessed via URIs
- Depends on the application layer protocol

# REST resource

- Either an OOP object or a database entity 
- REST treats all content as a resource
- All resource identified by URI
- Format: XML, text based, JSON (doesn t impose any specific format)

# REST methods

Usually based on HTTP : connectionless protocol, stateless (both client and server keep track of last request), type-independent

# Hypermedia as the Engine of Application State

Approach to use hypermedia links so that your client will navigate to all suitable resources at runtime

More easily construct added calls to REST API


# Richardson Maturity Model

Helps you figure out how strongly you adhere to REST architecture

4 levels

Level 0 - Only one URI, one HTTP method

Level 1 - Different URIs for different resources, one HTTP method

Level 2 - POST, GET, DELETE must be implemented for each resource type

Level 3 - HATEOAS, API response must include links to resources that your API is having

# REST Security 

- Make the API straighforward
- More than one criteria for getting resource access
- Security should not make any resource hard to access
- Open design - no secret or confidential info exposed
- Don t introduce too many authorization criteria
- Don t use cached authorization matrices

More specifically:

- use HTTPS
- use hashed passwords
- considering Oauth
- validating input parameter

