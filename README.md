
# n8n Automation Project

## Environment
- OS: Windows 11
- Runtime: Docker Desktop
- n8n: 3.7.6
- Database internal: SQLite
- Task Runner: External
- Timezone: Asia/Jakarta

## Services
- n8n
- n8n-runners

## Start
```cmd
docker compose up -d
```

## Stop
```cmd
docker compose stop
```

## Check status
```cmd
docker compose ps
```

## View logs
```cmd
docker compose logs --tail=80 n8n
```

## Local URL
http://localhost:5678

## Security
- Never commit .env.
- Never commit API keys or passwords.
- Never commit runtime database files.
- Keep backups outside the Git repository.
