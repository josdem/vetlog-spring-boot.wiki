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
      DdlAuto: update
  profiles:
    include: development
  messages:
    basename: i18n/messages
  http:
    multipart:
      max-file-size: 10Mb
      max-request-size: 10Mb
  cloud:
    gcp:
      projectId: vetlog-357216
      core:
        enabled: true
      credentials:
        location: classpath:vetlog.json
message: Hello Vetlog!
jmailer:
  url: https://jmailer.josdem.io/emailer/
  path: message
baseUrl: http://localhost:8080/
template:
  register:
    name: register.ftl
    path: recovery/activate/
  forgot:
    name: forgotPassword.ftl
    path: recovery/forgot/
  adoption:
    name: adoption.ftl
breedsByTypeUrl: http://localhost:8080/breed/list
bucket: vetlog-bucket
gcpImageUrl: https://storage.googleapis.com/vetlog-bucket/
defaultImage: vetlog.png
token: jmailer-user-token
management:
  context-path: /actuator
```