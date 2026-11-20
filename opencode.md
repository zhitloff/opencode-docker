# OpenCode - AI агент

https://opencode.ai/v2/docs/

## Посмотреть последние версии

https://github.com/anomalyco/opencode/pkgs/container/opencode

### Запуск контейнера
```shell
docker compose up -d
```
### Посмотреть в логах контейнера пароль для входа в UI
```shell
docker compose logs opencode
```

### Остановка и удаление контейнера
```shell
docker compose down -v
```

### Рестарт после изменения конфигурации opencode.json
```shell
docker compose restart opencode
```

### OpenCode UI
http://localhost:4096/

### Check web search MCP
```shell
docker exec -it opencode-2 wget -S --spider https://search.parallel.ai/mcp 2>&1 | head -20
```
```shell
docker exec -it opencode-2 wget -S --spider https://api.exa.ai 2>&1 | head -20
```