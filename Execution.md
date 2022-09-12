### To Run

In order to run this project you need to execute this Gradle command:

```bash
gradle bootRun -Dspring.config.location=$HOME/.vetlog-spring-boot/application-development.yml -Dflyway.user=username -Dflyway.password=password
```

#### To run tests

```bash
gradle test
```

#### To run a specific test

```bash
gradle test --tests ${testName}
```

where:
- `${testName}` is test name you want to run

