Kummerkasten uses several environment variables to determine what to do when starting the container.

## Mandatory Variables
| Variable Name | Description | Default |
| --- | --- | --- |
|`POSTGRES_USER` | determines the username in the postgres container| - |
|`POSTGRES_PASSWORD`| the password of above user| - |
|`POSTGRES_HOST`| hostname used in the database connection string. Most likely the name of the postgres service| - |
|`POSTGRES_PORT`| you guessed it! The database port.| - |
|`POSTGRES_DB`| the name of the database created in the postgres service| - |
|`ENV`: either `DEV` or `PROD`. If you do not develop, you most likely want to use the later| - |
|`PUBLIC_DOMAIN`: Domain under which the service is reachable, important for cookie security| - |

## Optional Variables
| Variable Name | Description | Default |
| --- | --- | --- |
| `ADMIN_MAIL`| The mail used for the first user created by the system | admin@kummer.kasten |
| `ADMIN_PASSWORD`| The password used for the first user created by the system | `DEV`: `admin`. In `PROD`: randomly generated |
| `PEPPER`| Used to pepper all passwords, adds security against rainbow table attacks | - |

## Details
### `DEV` Mode
Seeds your database with test-data. Part of this data are admin users with public credentials. So be warned.

### `PUBLIC_DOMAIN`
This needs to be the domain only, so use `domain.example` and not e.g. `https://domain.example`

### `PEPPER`
As we use bcrypt for hashing, this does not have to be long. It only serves to `randomize` the hash.

> Changing the pepper if users already are created inevitably leads to authentication not working anymore. This can either be fixed by
> - Change back the pepper and restart the container
> - Login as the admin user (their password will be rehashed correctly) and manually change passwords


### `ADMIN_PASSWORD`
If the instance is in `DEV` mode, the default password will just be `admin`. If you start the instance in `PROD` mode, the admin password will be a randomly generated string, printed into the logs. 
The logs can be observed using e.g. `docker compose logs -f` after launching the container.
