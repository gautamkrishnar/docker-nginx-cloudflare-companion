# Docker Nginx Cloudflare Companion

Automatically creates and removes Cloudflare DNS CNAME records for Docker containers as they start and stop. Monitors Docker events in real-time to keep your DNS records in sync with running containers.

## Features

- Automatically creates Cloudflare CNAME records when containers start
- Automatically deletes Cloudflare DNS records when containers are removed
- Supports multiple domains and zones
- Supports Docker Swarm mode
- Supports both scoped API tokens and global API keys
- Supports Docker Secrets for credentials
- Supports comma-separated multiple hostnames per container

## Quick Start

### Build from Source

```bash
git clone https://github.com/gautamkrishnar/docker-nginx-cloudflare-companion.git
cd docker-nginx-cloudflare-companion
docker build -t nginx-cloudflare-companion .
```

### Docker Compose

See the [examples](examples/) folder for a working `docker-compose.yml`. A minimal setup:

```yaml
services:
  cloudflare-companion:
    build: .
    container_name: cloudflare-companion
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      - CF_TOKEN=your_cloudflare_api_token
      - TARGET_DOMAIN=origin.example.com
      - DOMAIN1=example.com
      - DOMAIN1_ZONE_ID=your_zone_id
      - DOMAIN1_PROXIED=true
    restart: always
```

### Container Labels

Add `VIRTUAL_HOST` or `DNS_NAME` environment variables to your containers to have DNS records created automatically:

```yaml
services:
  my-app:
    image: nginx:alpine
    environment:
      - VIRTUAL_HOST=app.example.com
```

Multiple hostnames can be comma-separated:

```yaml
- VIRTUAL_HOST=app1.example.com,app2.example.com
```

## Configuration

### Volumes

| Path                   | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| `/var/run/docker.sock` | Required. Docker socket to monitor container events     |

### Environment Variables

| Parameter           | Description                                                             | Default                      |
| ------------------- | ----------------------------------------------------------------------- | ---------------------------- |
| `CF_EMAIL`          | Cloudflare account email. Leave blank for scoped API token              |                              |
| `CF_TOKEN`          | Cloudflare API token or global API key                                  |                              |
| `TARGET_DOMAIN`     | Destination host for CNAME records, e.g. `origin.example.com`           |                              |
| `DOMAIN1`           | First domain to manage records for                                      |                              |
| `DOMAIN1_ZONE_ID`   | Cloudflare Zone ID for DOMAIN1                                          |                              |
| `DOMAIN1_PROXIED`   | Enable Cloudflare proxy for DOMAIN1 (`TRUE`/`FALSE`)                    | `FALSE`                      |
| `DOMAIN1_TTL`       | TTL for DOMAIN1 records                                                 | `1` (auto)                   |
| `DOMAIN2`           | Second domain (optional)                                                |                              |
| `DOMAIN2_ZONE_ID`   | Zone ID for DOMAIN2                                                     |                              |
| `DOMAIN2_PROXIED`   | Proxy setting for DOMAIN2                                               |                              |
| `DOMAINn...`        | Additional domains follow the same pattern                              |                              |
| `DEFAULT_TTL`       | Default TTL for all records                                             | `1`                          |
| `REFRESH_ENTRIES`    | Update existing records with new values (`TRUE`/`FALSE`)               | `FALSE`                      |
| `SWARM_MODE`        | Enable Docker Swarm mode (`TRUE`/`FALSE`)                               | `FALSE`                      |
| `DOCKER_HOST`       | Docker host if using TCP, e.g. `tcp://111.222.111.32:2376`              |                              |
| `DOCKER_CERT_PATH`  | TLS certificate path if using TCP                                       |                              |
| `DOCKER_TLS_VERIFY` | Verify TLS when using TCP                                               | `1`                          |
| `CONTAINER_LOG_LEVEL` | Set to `DEBUG` for verbose logging                                    | `INFO`                       |

### Docker Secrets

`CF_EMAIL` and `CF_TOKEN` support Docker Secrets. Name your secrets `CF_EMAIL`/`CF_TOKEN` or `cf_email`/`cf_token`.

## How It Works

1. On startup, scans all running containers for `VIRTUAL_HOST` or `DNS_NAME` environment variables
2. Creates CNAME records in Cloudflare pointing to your `TARGET_DOMAIN`
3. Watches Docker events for container start/destroy and service update/remove
4. When a container is destroyed, the corresponding DNS records are automatically deleted

## Shell Access

```bash
docker exec -it cloudflare-companion bash
```

## License

MIT. See [LICENSE](LICENSE) for more details.

## Credits

Based on [docker-nginx-proxy-cloudflare-companion](https://github.com/tiredofit/docker-nginx-proxy-cloudflare-companion) by [Dave Conroy (tiredofit)](https://github.com/tiredofit).
