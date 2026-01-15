# Environment Variables
This page aims to help setting up environment variables. 

## Mandatory for the database
To setup the postgres container you need the following variables set and least given to the postgres service. Also providing it to the app makes setup easier but is not required, as you can fill out the `config.json` with the same data.

| Name | Explanation |
| --- | --- |
| POSTGRES_HOST | Host for the database to be located at |
| POSTGRES_PORT | The port where the database listens |
| POSTGRES_USER | The name of the user which the database uses |
| POSTGERS_PASSWORD | The password of above user |
| POSTGRES_DB | The name of the database |

## Using ENV-Variables instead of a configuration file

It is possible to use env variables instead of setting up the configuration file. Just add `KUMMERKASTEN_` to any non-database configuration.

An example: instead of filling out `admin.mail` in the configuration file, set `KUMMERKASTEN_ADMIN_MAIL`.