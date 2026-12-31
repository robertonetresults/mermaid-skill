# Local rendering backends

All Mermaid source and artifacts must remain on the workstation. Do not replace these backends with a hosted renderer.

## 1. Local Mermaid CLI

The first backend is an existing `mmdc` executable with a working local Chromium/Puppeteer installation. The helper probes it with a built-in diagram before using it.

## 2. Mermaid CLI container

The default image is `minlag/mermaid-cli:latest`. Preload and approve the image outside the skill workflow. The helper never pulls it and runs it with networking disabled.

Use `MERMAID_CLI_IMAGE` to select another approved local image.

```bash
export MERMAID_CLI_IMAGE='registry.corp.example/mermaid-cli@sha256:APPROVED_DIGEST'
```

Set `MERMAID_CONTAINER_RUNTIME=docker` or `podman` to disable automatic Docker-first detection.

The helper runs the container with your user and group IDs and sets `HOME=/tmp` inside the container. This gives Chromium a writable home even when the image has no account for your user ID.

## 3. Local Kroki

Mermaid requires the Kroki gateway and the Mermaid companion. This Compose configuration binds the gateway only to loopback, prevents pulls, and places both services on an internal network.

```yaml
services:
  kroki:
    image: ${KROKI_IMAGE:-yuzutech/kroki:latest}
    pull_policy: never
    depends_on:
      - mermaid
    environment:
      KROKI_MERMAID_HOST: mermaid
    ports:
      - "127.0.0.1:8000:8000"
    networks:
      - kroki-internal

  mermaid:
    image: ${KROKI_MERMAID_IMAGE:-yuzutech/kroki-mermaid:latest}
    pull_policy: never
    expose:
      - "8002"
    networks:
      - kroki-internal

networks:
  kroki-internal:
    internal: true
```

Preload pinned, approved images before running `docker compose up -d`. The helper accepts `KROKI_URL` only over HTTP on `127.0.0.1`, `localhost`, or `[::1]`, without credentials or a path. It defaults to `http://127.0.0.1:8000`.

Kroki renders Mermaid PNG and SVG. It cannot provide the PDF fallback.
