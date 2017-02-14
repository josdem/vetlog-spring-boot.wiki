In order to generate the master change log type this command:

```bash
liquibase --driver=com.mysql.jdbc.Driver --classpath=/${CONNECTOR_PATH}/mysql-connector-java-5.1.34.jar --changeLogFile=${PROJECT_PATH}/src/main/resources/db/changelog/db.changelog-master.yaml --url=jdbc:mysql://localhost:3306/db_name --username=username --password=password generateChangeLog
```

To run a migration

```bash
liquibase --driver=com.mysql.jdbc.Driver --classpath=/${CONNECTOR_PATH}/mysql-connector-java-5.1.34.jar;/${SNAKEYAML_PATH}/snakeyaml-1.11.jar; --changeLogFile=${PROJECT_PATH}/src/main/resources/db/changelog/insert_user.yaml --url=jdbc:mysql://localhost:3306/db_name --username=username --password=password update
```