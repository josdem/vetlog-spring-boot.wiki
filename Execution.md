### To Run

In order to run this project you need to execute this Gradle command:

```bash
gradle bootRun -Dspring.config.location=$HOME/.vetlog-spring-boot/application-development.yml -Dflyway.user=username -Dflyway.password=password
```

If you are using Windows

```bash
gradle bootRun "-Dspring.config.location=$HOME/.vetlog-spring-boot/application-development.yml" "-Dflyway.user=username" "-Dflyway.password=password"
```