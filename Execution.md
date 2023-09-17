### To Run

Make sure you have nodeJS dependencies:

```bash
cd ${PROJECT_HOME}/src/main/resources/static/assets/servizi-dog-theme
npm install
```

Then to run this project you need to execute this Gradle command:

```bash
gradle -Dspring.config.location=$HOME/.vetlog/application-development.yml -Dflyway.user=${username} -Dflyway.password=${password} bootRun
```

where:
- `${username}` is you MySQL vetlog database user
- `${password}` is you MySQL vetlog database password


**Note:** If it will be the very first time you will create the database make sure to run this command first

```bash
gradle -Dflyway.user=${username} -Dflyway.password=${password} -Dflyway.baselineOnMigrate=true flywayMigrate -i` 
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

