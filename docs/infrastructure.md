# Infrastructure

> **Template skeleton** — replace `{...}` with the project's real runtime
> details. No student data; document *how* things are deployed, not whose data.

## Where it runs

- **Cluster / namespace:** {e.g., `k8s csed-lab` → namespace `{project}`}
- **Environment:** {dev / staging / prod}

## Data

- **Database:** {e.g., PostgreSQL via Central MongoDB? No — Postgres in cluster}
- **Secrets:** {mechanism, e.g., Kubernetes secrets, GH Actions secrets — never commit secrets}

## Ingress & DNS

- **URL:** <https://{project}.{domain}> / docs: <https://csed-ucm.github.io/{project}/>
- **TLS:** {how certs are issued/renewed}

## CI/CD

- **CI:** `.github/workflows/ci.yaml` — lint + test placeholder
- **Docs:** `.github/workflows/docs.yaml` — builds the Zensical site to GitHub Pages

## Monitoring

- {logs, metrics, alerts — e.g., cluster dashboards, uptime checks}
