# Environment
Nodejs: 19.* or later

# Setup
## .env
### Description
- This file should be created locally in your environment with the following fields
### Fields
- GUILD_ID=<main server ID>
- OWNER_ID=<your discord ID>
- INVITE_LINK=<your bot invite link>
- BOT_TOKEN=<your bot token>
- PUBLIC_KEY=<your bot public key>
- APP_ID=<your application ID>

- DB_DOMAIN=<URL to your database, e.g. `localhost`>
- DB_PORT=<port to your database>
- DB_NAME=<name of the database>
- DB_USERNAME=<username for Aqukin to connect to the database>
- DB_PASSWORD=<password for Aqukin to connect to the database>

## Commands
- build: compile typescript into javascript
- serve: run compiled using javascript code, should be used when deploying, required build
- dev: run via typescript without compiling, on error log and continue running, recommended while testing code
