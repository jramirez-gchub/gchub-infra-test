# gchub-infra-test

Basic Node.js HTTP server packaged with Docker.

## Run locally

```bash
npm start            # http://localhost:3000
```

## Run with Docker

```bash
docker compose up --build
# or
docker build -t gchub-infra-test .
docker run -p 3000:3000 gchub-infra-test
```

## Endpoints

- `GET /` – hello message
- `GET /health` – health check


## Backlog

-   Documentacion
    - codigo proyecto
    - git acctions
    - docker / docker compose
    - kubernetes
    - yaml

- create pipeline github - azure devops
- create pipeline aks
