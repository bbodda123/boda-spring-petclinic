# Task: Build the Docker Infrastructure for Spring PetClinic

## 1. Project Context

I am building a DevOps portfolio project based on the official Spring PetClinic application.

Repository:
https://github.com/spring-projects/spring-petclinic

The application is based on:
- Spring Boot
- Java 17 or newer
- Maven
- MySQL database support
- Default application port: 8080

The application supports multiple Spring profiles. The MySQL profile must be activated using:

`SPRING_PROFILES_ACTIVE=mysql`

Refer to the project's README and existing application configuration to understand how the application works.

## 2. Main Objective

Build the initial Docker infrastructure from scratch.

The final result must allow me to start Spring PetClinic and MySQL together using Docker Compose, with successful database connectivity and persistent database storage.

Do not use the existing Docker Compose configuration or existing containerization instructions from the repository. Build our own infrastructure.

## 3. Scope of Work

### Step 1: Inspect the Application

Before making changes:

1. Inspect `pom.xml`.
2. Identify the Java version.
3. Identify the Maven build process.
4. Inspect `application.properties`.
5. Inspect the MySQL Spring profile configuration.
6. Inspect the MySQL database initialization scripts.
7. Understand how Spring PetClinic initializes its database.
8. Identify the required database environment variables.
9. Identify any incompatibilities or missing configurations.

Do not assume the application uses a particular MySQL configuration without inspecting the source files.

### Step 2: Create a Production-Style Dockerfile

Create a custom multi-stage Dockerfile.

Requirements:

- Use an appropriate Java 17+ build image.
- Build the application using the Maven wrapper.
- Use a lightweight Java runtime image.
- Copy only the required application artifact into the runtime stage.
- Run the application as a non-root user.
- Expose application port 8080.
- Support external environment variables.
- Activate the MySQL Spring profile through environment configuration.
- Follow Docker image optimization practices.

Do not use the Spring Boot build-image command as a replacement for our custom Dockerfile.

### Step 3: Configure MySQL

Create a MySQL container configuration.

Requirements:

- Use an appropriate official MySQL image version.
- Configure database name, username, and password through environment variables.
- Configure a persistent Docker volume.
- Configure a health check.
- Ensure the application does not attempt database connections before MySQL is ready.
- Do not hardcode database credentials in the Dockerfile.

### Step 4: Environment Configuration

Create separate environment configuration files.

Required environments:

- Development
- Staging
- Production

Suggested structure:

```text
env/
├── .env.development
├── .env.staging
├── .env.production
└── .env.example
```

Each environment should have its own:

- Spring profile.
- Database name.
- Database username.
- Database password.
- Database connection configuration.
- Application configuration where necessary.

Requirements:

1. Keep environment-specific configuration outside the Dockerfile.
2. Use Docker Compose environment variable substitution or env files.
3. Ensure Spring Boot receives the correct database configuration.
4. Make it possible to select an environment when starting Docker Compose.
5. Never commit actual passwords or secrets to Git.
6. Add environment files to `.gitignore`.
7. Provide an example file with placeholder values.

Important: Distinguish between Compose interpolation files and variables passed into the application container. Ensure the correct variables reach the Spring Boot application.

### Step 5: Create Docker Compose

Create our own `compose.yaml`.

Required services:

- `app`
- `mysql`

Requirements:

- Build the application using our Dockerfile.
- Configure MySQL.
- Connect both services through a dedicated Docker network.
- Use Docker service DNS names for database connectivity.
- Configure persistent MySQL storage.
- Configure service dependencies and health checks.
- Configure appropriate restart policies.
- Avoid unnecessary exposed ports.
- Make the application accessible on localhost port 8080.

Do not expose the MySQL port publicly.

### Step 6: Add Docker Configuration Files

Create:

- `.dockerignore`
- `.gitignore` updates where necessary.
- `compose.yaml`
- `Dockerfile`
- Environment files.
- Any required MySQL initialization configuration.

Keep the project organized and maintainable.

### Step 7: Execution and Verification

Provide the commands required to:

1. Build the application image.
2. Start the complete environment.
3. Inspect running containers.
4. Inspect application logs.
5. Inspect MySQL logs.
6. Verify MySQL connectivity.
7. Access Spring PetClinic through the browser.
8. Stop the environment.
9. Restart the environment.
10. Verify database persistence.

Application URL:

`http://localhost:8080`

Verify that the application can create and retrieve data from MySQL.

## 4. Important Architectural Constraints

- Do not install Jenkins yet.
- Do not configure Nginx yet.
- Do not configure a domain.
- Do not configure SSL.
- Do not configure Prometheus or Grafana.
- Do not configure Loki.
- Do not configure Kubernetes.
- Do not configure cloud infrastructure.
- Do not introduce unnecessary tools or services.
- Do not modify the application's business logic unnecessarily.

We are currently building only the application and database infrastructure.

## 5. Expected Deliverables

At the end, provide:

1. Complete Dockerfile.
2. Complete Docker Compose configuration.
3. Development environment configuration.
4. Staging environment configuration.
5. Production environment configuration.
6. Example environment file.
7. Updated `.gitignore`.
8. Updated `.dockerignore`.
9. Required MySQL initialization configuration.
10. Commands for building, starting, stopping, and inspecting the environment.
11. Explanation of how application-to-database communication works.
12. Explanation of how environment selection works.

## 6. Implementation Rules

- Inspect before implementing.
- Do not invent configuration properties.
- Reuse existing application configuration wherever possible.
- Follow Docker best practices.
- Keep secrets outside Git.
- Avoid unnecessary complexity.
- Do not claim something works without verifying it.
- If a configuration change is necessary, explain why.
- If something fails, investigate the root cause instead of applying random fixes.

## Definition of Done

The task is complete when:

- Docker images build successfully.
- MySQL starts and becomes healthy.
- Spring PetClinic starts successfully.
- Spring PetClinic connects to MySQL.
- The application is accessible through localhost:8080.
- Database operations work.
- Database data survives container recreation.
- Environment-specific configuration can be selected successfully.
- No secrets are committed to Git.

Stop after completing this phase. Do not implement future DevOps phases.