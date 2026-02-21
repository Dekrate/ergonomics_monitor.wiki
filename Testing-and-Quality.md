# Testing and Quality

## Tests
- Unit and integration tests use JUnit and Reactor Test.
- Database integration tests use Testcontainers with PostgreSQL and R2DBC.

Run tests:

```bash
mvn test
```

## SonarQube
A helper script is provided for local analysis (Windows):

```bat
sonar-analyze.bat
```

SonarQube default URL: `http://localhost:9000`.
