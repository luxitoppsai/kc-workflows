# kc-workflows

Workflows reutilizables del **Knowledge Center de Analytics**.

## publish-docs

Publica `README.md` y `docs/` del repo `coaa-*` que lo llama:
- copia todo al Volume, en `kc_raw/<repo>/<sha>/`;
- al final deja la señal `_inbox/<repo>__<sha>.json`, que dispara el job de indexado `kc-indexer`.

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
    uses: <org>/kc-workflows/.github/workflows/publish-docs.yml@v1
    with:
      volume_root: /Volumes/<catalog>/<schema>/kc_raw
      # runs_on: <etiqueta-del-runner>   # opcional; por defecto ubuntu-latest
    secrets: inherit
```

Solo corre con push a `main`, nunca con pull requests, para que código no revisado no use las
credenciales.

Lo que necesita cada repo (o la organización):

| Tipo | Nombre | Contenido |
| --- | --- | --- |
| Secret | `DATABRICKS_CLIENT_ID` | Application ID del service principal publicador (OAuth M2M) |
| Secret | `DATABRICKS_CLIENT_SECRET` | Secreto OAuth de ese service principal |
| Variable | `DATABRICKS_HOST` | URL del workspace de Databricks |

El service principal solo necesita `USE CATALOG`, `USE SCHEMA`, `READ VOLUME` y `WRITE VOLUME`
sobre `kc_raw`.

Si las credenciales vienen de un gestor de secretos (por ejemplo Vault), se reemplaza el bloque
`env` del job por un paso que obtenga un token de vida corta y lo exporte como `DATABRICKS_TOKEN`.

**Versiones.** Los cambios compatibles mueven el tag `v1`; un cambio incompatible crea `v2`. Las
acciones de terceros van fijadas por SHA.
