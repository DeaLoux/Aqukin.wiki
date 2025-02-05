# Environment
Nodejs: 19.* or later

# Setup
### Environment Variables
- Create .env file from the example template

```bash
cp .env.example .env
```

### Fields
- BOT_TOKEN=your bot token
- PUBLIC_KEY=your bot public key
- APP_ID=your application ID

- GUILD_ID=main server ID
- OWNER_ID=your discord ID
- INVITE_LINK=your bot invite link

- REDIS_URL=URL to your redis cache `redis://localhost:6379`

## Commands
1. Development

```bash
npm run dev
```

2. Production
```bash
npm run build
```

```bash
npm run serve
```
