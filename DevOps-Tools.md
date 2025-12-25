# DevOps Tools

## Dockerfile Generator
Quickly bootstrap a `Dockerfile` for your applications.

*   **Base Image**: Specify the node/python/go image (e.g., `node:18-alpine`).
*   **Port**: The port your app listens on (e.g., `3000`).
*   **Generate**: Creates a standard, production-ready Dockerfile structure including `WORKDIR`, `COPY`, `RUN npm install`, and `CMD`.