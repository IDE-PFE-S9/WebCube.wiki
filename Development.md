## Code Structure Overview
There are two main folders in the project :
- api
- web-app

### API
Written in Java 11, it uses Maven + Spring Boot 2.7.
It's the RESTful API

You will also need to have a MySQL/MariaDB server running. 
You can change the url/username/password for development inside 
`api/src/main/resources/application-dev.properties`

To run it for development purposes:
```bash
cd api
mvn spring-boot:run
```

### Web-app
Mainly written using the Svelte framework, this represents the client-side application.

To run it for development purposes: 
```bash
cd web-app
npm install
npm run dev
```
--> Runs at http://localhost:5173

## Server-side code compilation 

This project allows to compile code on server, using a workers system based on rabbitMQ.
So, to use compilations features, you need to have a rabbitMQ server running locally. 
The project uses the base port for rabbitMQ, which is `15672`

1. **Tools and IDEs:** VsCode
2. **Dependencies:** 
   ```bash
   [Commands to install necessary dependencies]

## Coding Standards

We adhere to specific coding standards to maintain code quality and readability:

    Style Guide: [Link to or description of your style guide]
    Best Practices: [List of best coding practices]
    Code Review Process: [Description of the code review process]

## Testing

A robust testing strategy ensures the reliability of our code:

    Unit Testing: [Details about unit testing approach and tools]
    Integration Testing: [Details about integration testing approach and tools]
    How to Run Tests:

    bash

    [Commands to run the tests]

## Troubleshooting Common Issues

To assist in resolving common issues, we provide a troubleshooting guide:

    Issue 1: [Description and solution]
    Issue 2: [Description and solution]
    [Additional common issues and solutions]