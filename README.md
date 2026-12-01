# kc-workflows

Workflow reutilizable **opcional** del Knowledge Center de Analytics.

El Knowledge Center lee la documentación (`README.md` y `docs/`) de los repos `coaa-*`
directamente desde GitHub, con una corrida programada en el repo central
`analytics-knowledge-center`. Un repo no necesita nada para aparecer en el Knowledge Center.

Si un equipo quiere que sus cambios se vean apenas hace push, sin esperar la corrida programada,
agrega este aviso.

## notify

Manda un `repository_dispatch` de tipo `kc-docs` al repo central, que vuelve a armar el índice y
despliega la App en pocos minutos.

`.github/workflows/kc-notify.yml` en el repo `coaa-*`:

```yaml
name: kc-notify
on:
  push:
    branches: [main]
    paths: ['docs/**', 'README.md']
jobs:
  notify:
    uses: <org>/kc-workflows/.github/workflows/notify.yml@v2
    with:
      kc_repo: <org>/analytics-knowledge-center
      # runs_on: <etiqueta-del-runner>   # opcional; por defecto ubuntu-latest
    secrets: inherit
```

| Tipo | Nombre | Contenido |
| --- | --- | --- |
| Secret (del repo u organización) | `KC_DISPATCH_TOKEN` | Token que puede disparar workflows en el repo central (fine-grained PAT con *Contents: write* sobre ese repo, o el que entregue Vault) |

No usa credenciales de Databricks: solo avisa.

**Versiones.** Los cambios compatibles mueven el tag `v2`; un cambio incompatible crea `v3`.
`v1` (publicación al Volume de Unity Catalog) queda solo como referencia histórica.
