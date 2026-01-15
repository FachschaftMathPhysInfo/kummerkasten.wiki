# Getting Started
If you just want a super quick guide to setting up the software, you are on the correct page. A more detailed page will be added later!
## Prerequisites
Deploying the software only needs:
- Docker
- Some kind of webserver

Please not that we do not provide a dockerized reverse proxy such as nginx.

## Configuration
### Writing the `docker-compose`
We provide an example `docker-compose.yml` [here](https://github.com/FachschaftMathPhysInfo/kummerkasten/blob/main/docs/docker-compose.example.yml).

It can be deployed as-is, but you will most likely have to change the external port.

### Configuring your .env
The project provides the empty `.env` [here](github.com/FachschaftMathPhysInfo/kummerkasten/blob/main/.env)

The following is an example **DO NOT USE THE SAME CREDENTIALS**

```
POSTGRES_USER=kummer
POSTGRES_PASSWORD=WeakPassword123
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=kummerkasten
```

As you can see most of the variables are quite obvious to setup, but there are some things of note:
- `POSTGRES_HOST` will most likely be the container name given in the `compose.yml`


### Writing the config
Just as with the `.env` we provide the `config.json` for you [here](https://github.com/FachschaftMathPhysInfo/kummerkasten/blob/main/docs/config.example.json). For the quick start ignore the database section and fill out the remaining values. An example may look the following:

```
{
  "admin": {
    "mail" : "admin@kummer.kasten",
    "password": "WeakPassword123"
  },
  "system": {
    "domain": "kummerkasten.example.de",
    "mode": "PROD",
    "pepper": "PfefferUndSalz"
  }
}
```

Note that the domain must only be the domain, do not add e.g. `http://`

## Starting the software
To start the software just run `docker compose up -d`, the image should then be pulled and the container built.
