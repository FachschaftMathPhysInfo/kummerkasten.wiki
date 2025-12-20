# Getting Started
If you just want a super quick guide to setting up the software, you are on the correct page. A more detailed page will be added later!
## Prerequisites
Deploying the software only needs:
- Docker
- Some kind of webserver

Please not that we do not provide a dockerized reverse proxy such as nginx.

## Writing the `docker-compose`
We provide an example `docker-compose.yml` [here](https://github.com/FachschaftMathPhysInfo/kummerkasten/blob/main/docs/docker-compose.example.yml).

It can be deployed as-is, but you will most likely have to change the external port.

## Configuring your .env
The project provides the empty `.env` [here](github.com/FachschaftMathPhysInfo/kummerkasten/blob/main/.env)

The following is an example **DO NOT USE THE SAME CREDENTIALS**

```
POSTGRES_USER=kummer
POSTGRES_PASSWORD=WeakPassword123
PEPPER="PepperAndSalt"
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=kummerkasten
ADMIN_MAIL=admin@kummer.kasten
ADMIN_PASSWORD=WeakPassword123
ENV=PROD
PUBLIC_DOMAIN=kummerkasten.domain.example
```

As you can see most of the variables are quite obvious to setup, but there are some things of note:
- `POSTGRES_HOST` will most likely be the container name given in the `compose.yml`
- `PUBLIC_DOMAIN` is only the domain, do not add e.g. `https`
- `ENV` should **ALWAYS** be `PROD`, if deployed. Using `DEV` will seed admin users with public credentials

## Starting the software
To start the software just run `sudo docker compose up -d`, the image should then be pulled and the container built.
