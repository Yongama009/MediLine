# Backend

This folder contains the backend application scaffold.

## Run locally

1. Start MySQL locally and ensure a database named `mediline` exists.
   - If MySQL is installed as a local service, start it with:

```bash
sudo service mysql start
```

   - Create the database if needed:

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS mediline;"
```

2. Set the database environment variables before starting the app:

```bash
export DB_URL='jdbc:mysql://localhost:3306/mediline?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC'
export DB_USERNAME=mediline
export DB_PASSWORD=mediline
```

3. Open a terminal in the `backend` folder.
4. Build and start the Spring Boot application:

```bash
mvn clean install
mvn spring-boot:run
```

The backend will start on `http://localhost:8080` by default.

> If port `8080` is already in use, run with an alternate port:

```bash
mvn spring-boot:run -Dspring-boot.run.arguments="--server.port=8081"
```

### Database migrations

Flyway migrations from `database/migrations/` are packaged into the application JAR and run automatically on startup. This lets the same migrations run locally and in Azure without relying on files outside the JAR.

### API endpoints

- `POST /api/patients` for patient registration
- `GET /api/patients` to list patients
- `GET /api/patients/{id}` to fetch one patient
- `PUT /api/patients/{id}` to update a patient
- `DELETE /api/patients/{id}` to remove a patient
