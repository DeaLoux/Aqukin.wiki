# Environment
Nodejs: 19.* or later

# Setup
## .env
### Description
- This file should be created locally in your environment with the following fields

### Fields
- BOT_TOKEN=your bot token
- PUBLIC_KEY=your bot public key
- APP_ID=your application ID

- GUILD_ID=main server ID
- OWNER_ID=your discord ID
- INVITE_LINK=your bot invite link

- REDIS_URL=URL to your redis cache `redis://localhost:6379`

## Commands
- build: compile typescript into javascript
- serve: run compiled using javascript code, should be used when deploying, required build
- dev: run via typescript without compiling, on error log and continue running, recommended while testing code
