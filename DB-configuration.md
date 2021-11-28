The application is using FlyWay to migrate the database.
When you start the application for the first time, it is assumed that you must already have a `DBINT `database and a user `staffapp `(password `staffapp`).
In application.properties only for the first time set next props:
` spring.jpa.hibernate.ddl-auto=create-drop`
` spring.flyway.enabled=false`
run application.

After that and all other the time:
` spring.jpa.hibernate.ddl-auto=validate`
` spring.flyway.enabled=true`

DB migration files are located:
classpath/resources/db/migration



