# prueba-local

prueba de backstage local

| | |
|---|---|
| **Propietario** | `user:default/daniel130300` |
| **Ciclo de vida** | `experimental` |
| **Repositorio** | [unir-idp-tfm/svc-prueba-local](https://github.com/unir-idp-tfm/svc-prueba-local) |
| **Imagen** | `ghcr.io/unir-idp-tfm/svc-prueba-local` |
| **URL** | <http://prueba-local.idp.local> |

Aplicación web en **Next.js** (App Router y TypeScript) generada desde el
*golden path* del portal. Incluye desde el primer commit:

- Código de partida con un endpoint de salud en `/api/health`.
- `Dockerfile` multietapa con salida *standalone* y usuario sin privilegios.
- Integración continua en GitHub Actions: lint, tipos, build, imagen en GHCR
  y actualización del repositorio GitOps.
- Manifiestos de Kubernetes y *Application* de Argo CD en
  [`idp-gitops`](https://github.com/unir-idp-tfm/idp-gitops/tree/main/apps/prueba-local).
- Registro en el catálogo y esta documentación en TechDocs.
