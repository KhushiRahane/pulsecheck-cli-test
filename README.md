# PulseCheck CLI

**PulseCheck** is a lightweight internal CLI tool for checking service health, latency, and SSL certificate expiry across RankUno's staging and production endpoints.

## Features

- Parallel HTTP health checks with configurable timeout (`--timeout-ms`)
- SSL certificate expiration warnings (alerts when `< 14` days remain)
- JSON and Markdown summary reports for Slack or CI pipelines

## Quick Start

```bash
pip install pulsecheck-cli
pulsecheck check --env staging
```

## Configuration

Create a `pulsecheck.toml` file in your project root:

```toml
[defaults]
timeout_ms = 3000
retries = 2

[[endpoints]]
name = "1Stop API"
url = "https://1stop.internal/health"
```

## Common Commands

| Command | Description |
| :--- | :--- |
| `pulsecheck check --env prod` | Run health checks against production endpoints |
| `pulsecheck ssl --days 14` | List certificates expiring within 14 days |
| `pulsecheck report --format json` | Output machine-readable status report |
