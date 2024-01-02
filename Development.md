## Introduction

Welcome to the dev part of the project, here you will find all the informations that will help you understand how the code works and how to develop new features. 

## Getting started
### Requirements
- Node.js 
- Java 11
- Maven 2.7
- MySQL or MariaDB
- RabbitMQ

### Installation
To be able to develop WebCube, you will need to: 
1. Clone the repository : `git clone https://github.com/IDE-PFE-S9/WebCube.git`
2. go inside the web-app directory and install the librairies: `cd web-app & npm install`
3. Start the front-end application: `npm run dev` (runs on localhost:5173)
4. Go to the api directory: `cd ../api`
5. Start a MySQL/MariaDB database and set the url and credentials of it inside the `api/src/main/resources/application-dev.properties` file
6. Start the back-end application: `mvn spring-boot:run` (runs on localhost:4444)
7. Start your RabbitMQ server (see RabbitMQ documentation https://www.rabbitmq.com/#getstarted)
8. Run a Java Worker from here: https://github.com/theolurat/java-workers-docker

## How it works?

WebCube is a web-based IDE focused on Java development. It aims to allow ESEO students to learn Java without having to install it.
The Java code is compiled and jar-ified on server, using RabbitMQ to dispatch the jobs to dedicated workers. The jar files are then sent to the web application, where there are run using CheerpJ, a JVM developed in WASM. 

// ADD SCHEMA FOR THE COMPILATION PROCESS

### UML generation
To generate UML from the Java code, we use ANTLR4, a powerful parsing tool which comes out of the box with a Javascript lexer and a parser for Java. This allow us to handle the whole process on the client side, thus avoiding API calls. The diagrams are made with Mermaid.js, which is a library that provides a descriptive language to create multiple sorts of diagrams. 
The passage from ANTLR4 to Mermaid is handled directly by us inside the svelte files, retriving for each Java file the classes, methods, fields, interfaces and modificators. 

## TP structure
The TPs are handled with the ESEO GitLab. In the database, for each TP there is a git url, allowing the server to clone the repository of the TP. 

Once the TP is opened on the client, the user can modify it. When saving, a new branch is created on the git, with the uuid of the student as name. 

A TP must have a specific structure to be well handled by the client
```
<TP-name>
├── <notice-name>.md
├── descriptor.xml
├── lib
└── src
    ├── main
    └── test
```
Inside the `lib` folder, just put the `.jar` files needed.
Multiple notices can be in the structure, they will be opened inside a markdown viewer inside WebCube.

// ADD SCHEMA FOR THE TP OPENING PROCESS

### WebCube archives
To prevent any bug related to server crashes that could appear during the use of the application, we have added an archive functionality. It allows the user to directly download all of the sources files currently opened in it's browser, under a .WC format. This archive is cyphered using AES-128 with akey specific to the user. This prevents students from sharing code. 

### Testing 
The tests are handled in the same way as the executable code. The Java code is compiled and jar-ified on server, using RabbitMQ to dispatch the jobs to dedicated workers. The jar files are then sent to the web application, where there are run using CheerpJ, a JVM developed in WASM. The only twist is that the manifest of the jar file is specifying another main class, which discovers and runs the tests. 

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

// ADD DATABASE SCHEME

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

### Server-side code compilation 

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
This project is tested using playwright. You can run the tests by calling `npm run test`. There are no unit tests, because the functionalities are too complex (involving multiple containers and file compression processes). So we choose to focus on end-to-end tests. 
All the tests are located insinde the `web-app/tests` folder.  

## Troubleshooting Common Issues

To assist in resolving common issues, we provide a troubleshooting guide:

    Issue 1: [Description and solution]
    Issue 2: [Description and solution]
    [Additional common issues and solutions]