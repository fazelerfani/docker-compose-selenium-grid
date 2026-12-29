# Docker Compose Selenium Grid & Web Testing Lab

A local multi-container browser automation environment powered by Docker Compose. This repository spins up a Selenium Grid 4 cluster (Hub with Chrome and Firefox nodes) alongside an Nginx web server to validate end-to-end testing workflows.

## Architecture

- **`selenium-hub`**: Central orchestration point receiving WebDriver commands (`http://localhost:4444`).
- **`chrome-node`**: Headless/containerized Chrome worker connected via internal event bus.
- **`firefox-node`**: Headless/containerized Firefox worker connected via internal event bus.
- **`nginx-server`**: Lightweight static web server running on `http://localhost:8081` used as a test target.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2 or `docker-compose` v1.29+

## Quickstart

1. Prepare the static site directory:
```bash
   mkdir -p nginx/html
   echo "<h1>Selenium Grid Lab Ready</h1>" > nginx/html/index.html
```
2. Start the stack:
```bash
   docker compose up -d
```
3. verify services:
        Selenium Console: http://localhost:4444
        Nginx Test Page: http://localhost:8081

4. Tear down:
```bash
   docker compose down
```
