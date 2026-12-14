# How to run Spring PetClinic with Docker Compose

This project provides a custom application image and a MySQL database. Compose
keeps MySQL on a private network, waits for its health check before starting the
application, and stores database files in a named volume.

## Prerequisites

- Docker Engine and the `docker compose` command
- Git (to clone the project)
- Port 8080 free on your computer

The image build uses Java 17 and the Maven wrapper inside Docker. You do not
need Java or Maven installed on the host to use Compose.

## 1. Prepare environment values

From the repository root, edit `env/.env.development` and replace both
`CHANGE_ME_...` values with locally chosen passwords. This workspace includes
placeholder local files for all three environments; Git and Docker ignore
them.

On a fresh clone, create the development file from its tracked template:

```bash
cp env/.env.development.example env/.env.development
```

The actual environment files are excluded by `.gitignore` and `.dockerignore`.
Do not commit them.

The same setup applies to staging or production templates. Use unique secrets
for each environment and keep those secrets in your deployment secret store.
The production template is a starting point; this Compose setup alone is not a
production deployment or a substitute for managed secret handling.

## 2. Build and start the stack

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development \
  up --build -d
```

The first run downloads the base images and Maven dependencies. Compose builds
the PetClinic image, starts MySQL, waits for MySQL to become healthy, and then
starts the app.

Open <http://localhost:8080/>.

## 3. Check services and logs

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development ps

docker compose --project-name petclinic-development \
  --env-file env/.env.development logs -f app

docker compose --project-name petclinic-development \
  --env-file env/.env.development logs -f mysql
```

Confirm that MySQL answers its health check:

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development exec mysql \
  sh -c 'mysqladmin ping --host=127.0.0.1 --user=root --password="$MYSQL_ROOT_PASSWORD" --silent'
```

Check that PetClinic's MySQL tables were created:

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development exec mysql \
  sh -c 'mysql --user="$MYSQL_USER" --password="$MYSQL_PASSWORD" "$MYSQL_DATABASE" --execute="SHOW TABLES;"'
```

The database variables are passed into the MySQL container from the selected
environment file. Compose maps `MYSQL_PASSWORD` to the `MYSQL_PASS` variable
expected by `application-mysql.properties`. Inside Docker, the app connects to
`mysql:3306` using the MySQL service name; only the app's HTTP port is published
to the host, bound to localhost.

## 4. Select another environment

Create the environment file you need and replace its placeholder passwords:

```bash
cp env/.env.staging.example env/.env.staging
# or
cp env/.env.production.example env/.env.production
```

Start each environment with a distinct Compose project name so it gets a
separate container set and named database volume:

```bash
docker compose --project-name petclinic-staging \
  --env-file env/.env.staging up --build -d

docker compose --project-name petclinic-production \
  --env-file env/.env.production up --build -d
```

Only run one environment at a time with the default host port mapping. To run
multiple environments simultaneously, assign each a different host port in a
local Compose override file.

## 5. Stop, restart, or verify persistence

Stop and remove a stack's containers and network while retaining its named
database volume:

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development down
```

Start it again with the `up -d` command above. To check persistence, create an
owner in the UI, stop the stack with `down`, start it again, and confirm the
owner remains.

To delete the database volume and all data for that environment, use:

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development down --volumes
```

## Build without starting the stack

```bash
docker compose --project-name petclinic-development \
  --env-file env/.env.development build app
```

The project's usual local H2 workflow is still available without Docker:

```bash
./mvnw spring-boot:run
```

See the [implementation notes](IMPLEMENTATION_NOTES.md) for how the
application-to-database configuration is connected.
