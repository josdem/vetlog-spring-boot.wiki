### To Run

In order to run this project you need to execute this Gradle command:

```bash
gradle bootRun -Dspring.config.location=$HOME/.vetlog/application-development.yml
```

#### To run tests

```bash
gradle -Dspring.config.location=$HOME/.vetlog/application-development.yml jacocoTestReport sonarqube test
```

#### To run a specific test

```bash
gradle -Dspring.config.location=$HOME/.vetlog/application-development.yml test --tests ${testName}
```

where:
- `${testName}` is test name you want to run

