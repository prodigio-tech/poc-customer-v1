# poc-customer-v1
Repo base para la PoC CI/CD Apigee CENAM (PRO-16981).

## Proposito
Referencia inicial entregada por Claro CENAM a los 9 proveedores convocados para la PoC del 30-nov-2026.
El proveedor puede **extender** esta estructura pero no **simplificarla**.

## Estructura
```
.
+- apiproxy/           API proxy bundle Apigee (poc-customer-v1)
|  +- proxies/         ProxyEndpoint (default, fault)
|  +- policies/        5 policies obligatorias + extras
|  +- targets/         TargetEndpoint (default)
|  +- resources/       JS/Python/XSL resources
|  +- poc-customer-v1.xml   Bundle descriptor
+- config/             Configuracion por ambiente (NO en el bundle)
|  +- dev/             DEV: target, kvm, certs, quotas
|  +- qa/              QA:  target, kvm, certs, quotas
+- test/               Tests de invocacion (pytest/newman)
+- scripts/            Scripts deploy/promote/rollback (apigeecli)
+- .github/workflows/  Pipelines GitHub Actions
+- docs/               Documentacion PoC
```

## Prerequisitos
- Apigee X o Hybrid con org + env DEV y QA
- Service account JSON con rol `apigee.admin` (guardar en GitHub Secret `APIGEE_SA`)
- GitHub Actions habilitado
- `apigeecli` (o plugin maven apigee) disponibles en el runner

## Configurar secrets en GitHub
| Nombre | Tipo | Nivel | Uso |
|---|---|---|---|
| `GCP_CORE_INFRA_SA` | secret | repositorio | JSON de la service account del pipeline (Apigee, Secret Manager) |
| `SONAR_TOKEN` | secret | repositorio | Análisis de SonarQube |
| `API_SECRET` | secret | environment `qa` | `api_secret` de la KVM de QA (`api_secret_ref: API_SECRET`) |
| `APIGEE_ORGANIZATION`, `APIGEE_ENV_DEV`, `APIGEE_ENV_QA` | variable | repositorio | Org y ambientes de Apigee |
| `API_HOST_DEV`, `API_HOST_QA` | variable | repositorio | Host del API para las pruebas |
| `SONAR_HOST_URL`, `DEVELOPER_PORTAL_URL` | variable | repositorio | SonarQube y portal |

El `api_secret` de DEV se lee de Secret Manager (`api_secret_ref: projects/<proyecto>/secrets/<nombre>`); la service account necesita `roles/secretmanager.secretAccessor` sobre ese secret. Las API keys de las pruebas no son secrets: el pipeline las lee de la app de CI de cada ambiente en Apigee.

## Comandos rapidos
```
# Validar: push a cualquier rama (lint, SAST, secretos, SonarQube, build)
git push origin feature/<rama>

# Desplegar a DEV + pruebas: merge a main
gh pr merge <pr> --merge

# Promocion DEV -> QA (misma revision, requiere aprobacion del environment qa)
gh workflow run main.yaml --ref main -f promote_to=qa

# Rollback a la revision anterior (o -f rollback_revision=N)
gh workflow run main.yaml --ref main -f rollback=true -f rollback_environment=qa
```

## Workflows GitHub Actions
`.github/workflows/main.yaml` llama al workflow reutilizable `prodigio-tech/ci-templates/.github/workflows/proxy-apigee-deploy.yml`:
- push a cualquier rama: validacion (apigeelint, spectral, eslint, semgrep, gitleaks, SonarQube) y build, sin deploy
- push a `main`: configuracion del ambiente (KVM, target server), deploy a DEV, product/app, pruebas, trazabilidad (tag y release), AAS y portal
- manual con `promote_to: qa`: promueve la revision de DEV a QA y corre las pruebas
- manual con `rollback: true`: vuelve a la revision anterior del ambiente indicado y corre las pruebas

## Versionado
Cada deploy a DEV crea el tag `v<N>.0.0` y su GitHub Release, donde N es la revision que Apigee asigno al proxy (Apigee numera las revisiones 1, 2, 3...).
El tag apunta al commit desplegado, asi que `vN.0.0` en Git es la revision N en Apigee (revision 1 = `v1.0.0`). El promote a QA reutiliza la misma revision.

## Mapeo capability -> evidencia
Ver `docs/capability-mapping.md`.

## Restricciones
- No hard-codar valores DEV/QA en el bundle; usar config/ y env vars.
- Ningun secreto en texto plano: GitHub Secrets + Apigee vault/KVM.
- El workflow debe estar en GitHub Actions.
- Rollback debe ejecutarse en vivo.



