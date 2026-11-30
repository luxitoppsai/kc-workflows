# kc-workflows

Workflows reutilizables del **Knowledge Center de Analytics**
([analytics-knowledge-center](https://github.com/luxitoppsai/analytics-knowledge-center), RFC-001).

## publish-docs

Publica `README.md` y `docs/` del repo `coaa-*` que lo llama en el Volume
`kc_raw/<repo>/<sha>/` y deja la señal `_inbox/<repo>__<sha>.json`, que dispara el job
`kc-indexer`.

Cada repo `coaa-*` agrega `.github/workflows/publish-docs.yml`:

```yaml
name: publish-docs
on:
  push:
    branches: [main]
    paths: ['docs/**', 'README.md']
  workflow_dispatch:
jobs:
  publish:
    uses: luxitoppsai/kc-workflows/.github/workflows/publish-docs.yml@v1
    with:
      volume_root: /Volumes/<catalog>/<schema>/kc_raw
    secrets: inherit
```

Solo corre con push a `main`, nunca con pull requests, para que código no revisado no use las
credenciales.

Lo que necesita cada repo:

- **Secrets:** `DATABRICKS_CLIENT_ID` y `DATABRICKS_CLIENT_SECRET`, del service principal publicador
  con OAuth M2M.
- **Variable:** `DATABRICKS_HOST`.

En el banco, la autenticación pasa a la acción `databricks-auth` (Vault → SP → PAT corto) y
`runs_on` apunta al runner self-hosted.

Versiones: los cambios compatibles mueven el tag `v1`. Un cambio incompatible crea `v2`.
