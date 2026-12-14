# Implementation notes and status

## Work steps

### 1. Inspect the application and database settings

- `pom.xml` sets Java 17 and the repository includes the Maven wrapper.
- `application.properties` uses H2 by default and loads schema and seed SQL
  from the active database resource folder.
- `application-mysql.properties` selects the MySQL SQL resources and reads
  connection values from `MYSQL_URL`, `MYSQL_USER`, and `MYSQL_PASS`.
- The MySQL schema and seed data are already in
  `src/main/resources/db/mysql/`; Spring initializes them for the MySQL profile.
- No custom MySQL initialization script is needed for this project.

### 2. Build a custom application image

`Dockerfile` has a Maven/Java 17 build stage and a Java 17 runtime stage. It
packages the executable application jar, copies that artifact into the runtime
image, and runs the process as a non-root `spring` user. Port 8080 is exposed
for the application.

`.dockerignore` keeps build output, Git metadata, and local environment files
out of the build context while retaining the example environment templates.

### 3. Configure MySQL and Compose

`compose.yaml` defines the `app` and `mysql` services. Compose starts
MySQL first and waits for its health check before starting the app. Both
services use a dedicated bridge network. MySQL has no host port mapping, and
the application is published only at `127.0.0.1:8080`.

MySQL uses the official `mysql:8.4` image, receives its database and credentials
from the selected environment file, and stores its data in the `mysql-data`
named volume. Compose restart policies are set to `unless-stopped`.

### 4. Separate environment configuration and secrets

The `env/` folder contains example templates for development, staging,
production, and a generic setup. Each selects the MySQL Spring profile and
provides a distinct database name, user, password placeholders, and JDBC URL.
Ignored local `.env.development`, `.env.staging`, and `.env.production` files
are present in this workspace with placeholders. On a fresh clone, copy the
desired template to the corresponding filename and set local values there.
Actual environment files are ignored by Git and Docker.

Compose's `--env-file` loads values for interpolation in `compose.yaml`.
The Compose service configuration then explicitly passes the database values
to each container and maps `MYSQL_PASSWORD` to Spring's expected `MYSQL_PASS`.
Within the private Docker network the app uses `mysql` as the database host.

### 5. Document startup, inspection, and persistence commands

[RUN.md](RUN.md) explains how to prepare an environment file, build and start
the stack, inspect status and logs, check MySQL, select another environment,
stop/restart, and verify persistence after recreating containers.

## Plan boundaries

This phase does not add Jenkins, Nginx, a domain, TLS, Prometheus/Grafana, Loki,
Kubernetes, cloud infrastructure, or application business-logic changes.

## Verification status

`docker compose config --quiet` passes with the development environment values. The
container build and runtime checks still need to be run in a Docker-enabled
environment; the sandbox could not access the Docker daemon, and elevated
access was declined. See [RUN.md](RUN.md) for the verification commands. The
MySQL `8.4` tag is an official image tag and belongs to MySQL's LTS release
series. [MySQL Docker Official Image tags](https://hub.docker.com/_/mysql/tags?name=8.4),
[MySQL release series guidance](https://dev.mysql.com/doc/refman/8.4/en/which-version.html).
