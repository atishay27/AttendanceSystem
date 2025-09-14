# AttendanceSystem

## Overview

AttendanceSystem is a basic RESTful API built using the **Dropwizard** framework. It's designed to manage and track attendance records. This project demonstrates a simple Dropwizard setup, including API development, configuration management, and integration of Swagger for interactive API documentation.

## Prerequisites

To build and run this project, you need to have the following installed:

* **Java Development Kit (JDK) 17**
* **Apache Maven 3.6.0 or higher**

---

## Getting Started

Follow these steps to set up and run the application on your local machine.

### 1. Build the Project

Use Maven to build a "fat" JAR file, which includes all the project's dependencies.

```bash
mvn clean package
```

### 2. Run the Project

Execute the application using the generated JAR and the config.yml file.

```bash
java -jar target/AttendanceSystem-1.0-SNAPSHOT.jar server config.yml
``` 

The application will start, and you will see output in your terminal indicating that the server is running on two ports:

* Application Port: **8080**
* Admin Port: **8081**
* Swagger UI: **http://localhost:8080/swagger**