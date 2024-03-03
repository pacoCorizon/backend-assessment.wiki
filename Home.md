# Goals

The goal of this wiki is to document and explain the different areas related to Backend Assessment app.

Basically, we would like to take a flexible and scalable approach which is independ of the concrete implementation. This strategy will make the project feasible and progressively will increase the complexity and enhance the functionalities.

We propose to put in place a hexagonal architeture in order to have capabilities to connect or disconnect different method of calculations based on rule management. Addicionally, will help integration testing.

We also would like to propose new requirements which may fit in this architecture and the business market of the potentional customer like data analysis and monitoring. 

![hexagonal-architecture-backend-assessment drawio](https://github.com/pacoCorizon/backend-assessment/assets/161894842/b551f5dd-5019-409b-a97e-c2136f9b12ef)

# Build and Run
from a script run-server.sh

from command line 

`mvn clean install && java  -Dspring.profiles.active=rest-adapter,customer-calculator-adapter -jar core/ta`
`rget/backend-assessment-core-1.0.0-SNAPSHOT.jar`


# Sanity check
Using actuator:
http://localhost:8080/actuator

# Testing 

Using Swagger:
http://localhost:8080/swagger-ui/index.html


Reference

https://apiumhub.com/es/tech-blog-barcelona/arquitectura-hexagonal
https://www.drools.org/download/download.html
