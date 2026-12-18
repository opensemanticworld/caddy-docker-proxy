# Caddy Docker Proxy

Instance of https://github.com/lucaslorentz/caddy-docker-proxy to deploy OSW services

## Usage

```sh
git clone https://github.com/OpenSemanticWorld/caddy-docker-proxy \
&& cd caddy-docker-proxy \
&& docker network create caddy \
&& docker compose up -d
```

## Certificate Key Type

Default is `p256`. Set globally via label `caddy.key_type: p384` (see `docker-compose.example.override.yml`); applies at next renewal.
