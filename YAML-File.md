### Configuration

In your computer's home directory: `${home}`, create a directory called: `.vetlog-spring-boot` then inside create a file called `application-development.yml` with this content:

```yml
spring:
  datasource:
    url:  jdbc:mysql://localhost:3306/vetlog_spring_boot
    username:  username
    password:  password
    driverClassName: com.mysql.jdbc.Driver
    maxActive:  50
    maxIdle: 5
    minIdle: 25
    initialSize: 10
    validationQuery: SELECT 1
    testOnBorrow: true
    testOnReturn: false
    testWhileIdle: true
    timeBetweenEvictionRunsMillis: 5000
    minEvictableIdleTimeMillis: 60000
    maxWait: 10000
    template:
    cache: false
  jpa:
    generateDdl: true
    hibernate:
      DdlAuto: create-drop
emailer:
  url: http://localhost:8081/emailer/
  path: message
serverName: http://localhost:8080/
  template:
  register: register.ftl
```