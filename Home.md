Building:

```bash
docker compose build
docker tag vuln_django insecureapps/vuln_django:latest
```


Docker compose file:

```bash
# Build the dev stage of the Dockerfile, and run it with local ports.
version: '3.7'

services:
  vuln-django:
    image: insecureapps/vuln_django:latest
    environment:
      - SERVER_PORT=${SERVER_PORT:-8020}
    ports:
      - ${SERVER_PORT:-8020}:${SERVER_PORT:-8020}
    entrypoint:
      - /opt/app/start-server.sh
```
