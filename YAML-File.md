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
message: Hello Vetlog!
emailer:
  url: http://localhost:8081/emailer/
  path: message
server: http://localhost:8080/
template:
  register:
    name: register.ftl
    path: recovery/activate/
  forgot:
    name: forgotPassword.ftl
    path: recovery/forgot/
  adoption:
    name: adoption.ftl
breedsByTypeUrl: http://localhost:8080/pet/list
bucketDestination: bucket-name
awsImageUrl: https://s3-us-west-1.amazonaws.com/bucket_path
defaultImage: vetlog.png
aws:
  key: key
  secret: secret
token: token
```

If you are using `application.properties` instead you should use this structure:

```properties
spring.messages.basename=i18n/messages

spring.datasource.url=jdbc:mysql://localhost:3306/vetlog_spring_boot
spring.datasource.username=username
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.jdbc.Driver

spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.profiles.include=development

emailer.url=http://localhost:8081/emailer/
emailer.path=message
template.register.name=register.ftl
template.register.path=recovery/activate/
template.forgot.name=forgotPassword.ftl
template.forgot.path=recovery/forgot/
server=http://localhost:8080/
breedsByTypeUrl=http://localhost:8080/pet/list
```