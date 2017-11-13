**Service Registery**


url for the service registry should be http://localhost:8761/



**Talking to the Registry**


application.yml

 
```
  eureka:
    instance:
      Appname:${yourAppName} 
    client:
      serviceUrl:
        defaultZone: http://localhost:8761/eureka/
```