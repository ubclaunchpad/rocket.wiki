## Introduction

Rocket runs in a Docker container on a Google Cloud server running Debian. The database also runs in a Docker container on the same host.

## Docker Setup

_This section is for reference or for when moving Rocket to a new server. On the current Google Cloud server, Docker is already setup._

Rocket requires [Docker](https://docs.docker.com/install/) and [docker-compose](https://docs.docker.com/compose/install/) be installed on the server it is deployed to.
Once these requirements are installed and the configuration files have been updated, we can start up Rocket and the Postgres database with

```shell
$ docker-compose up -d
```

## Deployment

Before deploying you will have to create two config files using the templates provided in `.app.env.example` and `.db.env.exmaple`. Copy these files and add the relevant values to them. Here are the recommended settings with passwords an security tokens omitted:

### App Environment Variables

`ROCKET_HOST`: should essentially always be `0.0.0.0` (bind on all interfaces)
`ROCKET_PORT`: can be any unreserved port, as long as it is mapped from the container to the host properly in your `docker-compose.yml` under `ports` for the `rocket` service (it's assumed to be port 80 in `docker-compose.yml`)
`ROCKET_SLACKTOKEN`: get this from Slack
`ROCKET_GITHUBTOKEN`: get this from Github
`ROCKET_POSTGRESUSER`: can be anything, but `rocket` is the most sensical choice.
`ROCKET_POSTGRESPASS`: pick a secure password and make sure it matches `POSTGRES_PASSWORD` in the DB env file
`ROCKET_POSTGRESDATABASE`: the name of the database to create - it can be anything, but again `rocket` is the most sensical choice

### DB Environment Variables

```
POSTGRES_USER=rocket
POSTGRES_PASSWORD=yourpassword
POSTGRES_DB=rocket
```

`POSTGRES_USER`: username for the Postgres DB, make sure this matches `ROCKET_POSTGRESUSER`
`POSTGRES_PASSWORD`: anything secure, make sure this matches `ROCKET_POSTGRESPASS`
`POSTGRES_DB`: the name of the DB to create, but `rocket` is the most sensical choice - make sure this matches `ROCKET_POSTGRESDATABASE`

These variables are propagated to their respective Docker containers when you do `docker-compose up` via the `env_file` property, so make sure `env_file` for the `rocket` service points to your app environment variables file, and `env_file` for the `postgres` service points to your DB environment variables file. Our `docker-compose.yml` points to `.app.env.example` and `.db.env.example` by default. Note that data is mounted into the Postgres container from a directory called `pgdata` in the `rocket` directory. The first time you do `docker-compose up` this directory will be created for you, the rest of the time it will be re-used. This was if the DB container goes down your data is still on the host machine in the `pgdata` directory.