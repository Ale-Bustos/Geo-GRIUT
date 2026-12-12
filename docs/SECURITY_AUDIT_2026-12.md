# Auditoría de seguridad — Geo-GRIUT (diciembre 2026)

- **Fecha:** 2026-12-11. **Actualizado el 2026-12-12** con la publicación de la imagen, el despliegue en producción y el PR de seguridad permanente
- **Ramas:** `security/dependabot-remediation-2026-12` (PR #38, fusionado en `4e1a35c`) y `security/seguridad-permanente`
- **Alcance:** frontend (React + Vite + OpenLayers), API Go (`backend/`), Dockerfile, GitHub Actions, configuración de Vercel, gestión de secretos y alertas de Dependabot.

## Resumen ejecutivo

**Las 28 alertas abiertas de Dependabot (26 en la auditoría inicial y 2 abiertas el 2026-12-12), incluidas las 9 notificadas (websocket-driver, node-forge, http-proxy-middleware), corresponden a un `package-lock.json` que ya no existe.** Sus versiones (`websocket-driver 0.7.4`, `node-forge 1.3.1`, `http-proxy-middleware 2.0.6`, `ws 7.5.10/8.18.0`, `terser 5.31.1`, `glob 7.2.3`) coinciden exactamente con el lockfile de la era create-react-app (`react-scripts 5.0.1` → `webpack-dev-server 4.15.2`), eliminado en `70c3a9f` (migración a Vite, 2026-10-28). El lockfile actual de `master` no contiene ninguno de esos paquetes. El grafo de dependencias de GitHub tiene hoy **0 manifiestos** (`dependencyGraphManifests.totalCount = 0`), así que Dependabot evaluó los avisos nuevos contra una instantánea obsoleta. Además, esos paquetes solo existían en el servidor de desarrollo de webpack: nunca formaron parte del bundle estático que sirve Vercel.

En cambio, la auditoría del código actual encontró **14 avisos reales**, que quedan corregidos en esta rama:

| Ámbito | Avisos | Exposición | Estado |
|---|---|---|---|
| npm (`cross-spawn`, `minimatch`, vía ESLint) | 5 | Solo desarrollo; nunca en producción | Corregido |
| Go stdlib 1.27.3/1.27.4 (`net/http`, `encoding/json`, `mime/multipart`) | 7 | La API en producción estaba compilada con Go 1.27.3 | **Corregido y desplegado** (2026-12-12) |
| `golang.org/x/text` v0.29.0 (vía `pgx`) | 2 | Baja: solo procesa la contraseña propia de la BD (SASLprep/SCRAM) | Corregido |

| | Antes | Después |
|---|---|---|
| `npm audit` | 10 paquetes (1 crítica, 9 moderadas) | **0 vulnerabilidades** |
| Avisos OSV en dependencias Go + stdlib | 9 | **0** |
| Bundle de producción (`dist/`) | — | **Idéntico byte a byte a `master`** (38 archivos) |

## Vulnerabilidades

### A. Alertas de Dependabot (28 abiertas): instantánea obsoleta

Todas tienen `manifest_path: package-lock.json`, `relationship: transitive` y fecha de creación 2026-12-09/11. Dependabot las clasifica como `scope: runtime` porque la instantánea no distinguía dependencias de desarrollo; en realidad, todas venían de `react-scripts`, que era una dependencia de desarrollo/compilación.

| # | CVE | Biblioteca (versión en la alerta) | Severidad | ¿En el lockfile actual? | Exposición real | Estado |
|---|---|---|---|---|---|---|
| 15 | CVE-2026-140004 | websocket-driver 0.7.4 | Crítica | No | Ninguna. Solo existía en el WebSocket de recarga en caliente de `webpack-dev-server` (vía `sockjs`/`faye-websocket`) | Ya no aplica desde `70c3a9f` |
| 14 | CVE-2026-140003 | websocket-driver 0.7.4 | Alta | No | Ídem | Ya no aplica |
| 16 | CVE-2026-140005 | websocket-driver 0.7.4 | Alta | No | Ídem | Ya no aplica |
| 13 | CVE-2026-140002 | websocket-driver 0.7.4 | Alta | No | Ídem | Ya no aplica |
| 17 | CVE-2026-140001 | websocket-driver 0.7.4 | Alta | No | Ídem | Ya no aplica |
| 22 | CVE-2026-140000 | websocket-driver 0.7.4 | Alta | No | Ídem | Ya no aplica |
| 23, 24 | CVE-2026-144303, CVE-2026-144302 | websocket-driver 0.7.4 | Alta | No | Ídem | Ya no aplica |
| 1 | CVE-2026-119192 | node-forge 1.3.1 | Alta | No | Ninguna. `selfsigned` lo usaba para el certificado HTTPS local de `webpack-dev-server` | Ya no aplica |
| 11 | CVE-2026-85393 | node-forge 1.3.1 | Alta | No | Ídem | Ya no aplica |
| 3 | CVE-2026-119191 | node-forge 1.3.1 | Alta | No | Ídem | Ya no aplica |
| 2, 4–9, 12 | CVE-2026-118774, -119189, -125334, -125333, -125332, -125335, -118776, -140099 | node-forge 1.3.1 | Media/Baja | No | Ídem | Ya no aplica |
| 10 | CVE-2026-140102 | http-proxy-middleware 2.0.6 | Alta | No | Ninguna. Proxy del servidor de desarrollo de webpack. Hoy el proxy `/api` de desarrollo es el de Vite y no habilita `ws: true` | Ya no aplica |
| 20, 21 | CVE-2026-140009 | ws 7.5.10 / 8.18.0 | Alta | No | Ninguna. Solo en el servidor de desarrollo de webpack | Ya no aplica |
| 18 | CVE-2026-140012 | terser 5.31.1 | Media | No | Ninguna. Vite 8 minifica con Oxc/Rolldown | Ya no aplica |
| 25 | CVE-2026-144291 | glob 7.2.3 | Media | No | Ninguna | Ya no aplica |
| 26 | CVE-2026-137197 | cross-spawn 7.0.3 | Alta | **Sí** (7.0.6, otra ruta: ESLint) | Ver sección B | **Corregido** (7.1.2) |
| 19 | CVE-2026-140006 | minimatch (CRA) | Media | **Sí** (10.2.6, ESLint) | Ver sección B | **Corregido** (11.0.12) |
| 27 | CVE-2026-118773 | glob 10.4.4 (vía `sucrase`, CRA) | Media | No | Ninguna | Ya no aplica |
| 28 | CVE-2026-76844 | webpack-dev-middleware 5.3.4 | Alta | No | Ninguna. Solo en el servidor de desarrollo de webpack | Ya no aplica |

Las alertas 27 y 28 se abrieron el 2026-12-12, después de la auditoría inicial. Son avisos nuevos evaluados contra la misma instantánea obsoleta: las versiones afectadas solo existían en el lockfile anterior a `70c3a9f`, y el lockfile actual no contiene `glob` ni `webpack-dev-middleware`. Esto confirma que, mientras el grafo de dependencias siga desactivado, cada aviso nuevo de esas dependencias abrirá otra alerta falsa.

No cerré ni descarté ninguna alerta (ver «Riesgos pendientes»).

### B. Dependencias npm vulnerables en el lockfile actual

| Aviso | Biblioteca | Instalada → corregida | Introducida por | Uso | Condición de explotación | Exposición real |
|---|---|---|---|---|---|---|
| GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f (CVE-2026-137197) | cross-spawn | 7.0.6 → **7.1.2** | `eslint` | Desarrollo (lint) | Ejecución en **Windows** con un comando o argumentos controlados por un atacante | Prácticamente nula: ESLint no lanza procesos con entradas externas; el desarrollo se hace en WSL/Linux y Vercel compila en Linux |
| GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4 (CVE-2026-140006) | minimatch | 10.2.6 → **11.0.12** | `eslint`, `@eslint/config-array`, `typescript-eslint` | Desarrollo (lint) | Patrones glob maliciosos (DoS) o `escape()` sobre entrada no confiable | Nula: los patrones salen de `eslint.config.js`, que es del propio repositorio |

### C. Dependencias Go y biblioteca estándar

Primero consulté cada módulo en la base pública OSV (`api.osv.dev`). Después, con autorización expresa, instalé `govulncheck` v1.11.0 desde `golang.org/x/vuln` (base de datos `vuln.go.dev` actualizada el 2026-12-11) y analicé la alcanzabilidad sobre el código de `master` (Go 1.27.3, igual que producción) y sobre esta rama:

- **`master`:** *«Your code is affected by 5 vulnerabilities»*, más 4 en paquetes importados pero **no alcanzables** (GO-2026-7037, 7039, 7049 y 7051).
- **Rama (Go 1.27.5, x/text v0.41.0):** *«No vulnerabilities found.»*

| Aviso | CVE | Paquete | Versión → corregida | Alcanzable en `master` (govulncheck) | Exposición real |
|---|---|---|---|---|---|
| GO-2026-6859 | CVE-2026-97054 | net/http (servidor HTTP/1) | Go 1.27.3 → **1.27.5** (corregido desde 1.27.4) | **Sí**: `ejecutar` → `http.Server.ListenAndServe`; `respuestaRegistrada.WriteHeader` → `http.response.WriteHeader` | **Real.** Caída del servidor HTTP/1, que está publicado en Internet tras Cloudflare Tunnel (cloudflared reenvía al origen por HTTP/1.1). Es la exposición más relevante |
| GO-2026-7052 | CVE-2026-97047 | net/http (trailers HTTP/2) | → 1.27.5 | Sí, de forma estática: `ListenAndServe` → `http2.Server.ServeConn` | Baja: el vector descrito es `ReverseProxy`, que la API no usa, y el servidor escucha HTTP sin TLS (sin HTTP/2 hacia el origen) |
| GO-2026-7038 | CVE-2026-97050 | encoding/json (decodificación) | → 1.27.5 | Sí: `Postgres.Elemento` → `pgx` `Scan` → `json.Unmarshal` | Baja: solo decodifica `jsonb` de la BD propia, no datos de visitantes |
| GO-2026-5970 | CVE-2026-56852 | golang.org/x/text/unicode/norm | v0.29.0 → **v0.41.0** | Sí: `NuevoPostgres` → `pgxpool.New` → `norm.Form.*` | Baja: solo procesa la configuración de conexión y la contraseña de la BD (SASLprep de SCRAM) |
| GO-2026-6629 | CVE-2026-56851 | golang.org/x/text/secure/precis | v0.29.0 → **v0.41.0** | Sí: `NuevoPostgres` → `pgxpool.New` → `precis.Profile.String` | Baja: ídem |
| GO-2026-7037 | CVE-2026-97048 | net/http, mime/multipart (tipos MIME) | → 1.27.5 | No | Nula |
| GO-2026-7039 | CVE-2026-97049 | mime/multipart | → 1.27.5 | No | Nula |
| GO-2026-7049 | CVE-2026-97053 | net/http (cliente con proxy HTTPS) | → 1.27.5 | No | Nula |
| GO-2026-7051 | CVE-2026-97044 | net/http, x/net/idna (cliente) | → 1.27.5 | No | Nula |

La imagen que corre en producción reporta `version: 4e3206a`, un commit del 2026-10-31. Se compiló con `golang:1.27-alpine` **antes** de que existiera Go 1.27.4 (2026-11-02), por lo que **los 7 avisos de la stdlib están presentes hoy en producción**. Los módulos `pgx/v5 v5.11.0`, `puddle/v2`, `pgpassfile`, `pgservicefile` y `x/sync` no tienen avisos conocidos.

### D. Revisión de configuración (sin vulnerabilidades explotables)

| Área | Hallazgo | Valoración |
|---|---|---|
| SQL | `postgres.go` y `teselas.go` arman SQL concatenando y con `Sprintf`, pero **solo** a partir de las listas fijas `Capas`/`CapasTeselas`. Los segmentos de la URL se validan contra esas listas y los valores van como parámetros (`$1…`) | Correcto |
| Validación de entrada | `q` limitado a 2–100 runas, `limite` a 1–50, `radio` a 1–20000, `z/x/y` dentro de rango, `id` > 0 | Correcto |
| Servidor HTTP | `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout` e `IdleTimeout` configurados; los pánicos se recuperan y los errores no revelan detalles internos | Correcto |
| Base de datos | Usuario de solo lectura `gis_reader` | Correcto |
| CORS | `https://*.vercel.app` acepta **cualquier** proyecto de Vercel (verificado contra producción con `Origin: https://cualquiera.vercel.app`). La API es pública, de solo lectura y no usa cookies ni credenciales, así que no hay datos que proteger con CORS | Riesgo bajo; recomiendo acotarlo |
| Límite de peticiones | La API no limita la tasa de peticiones; una tesela fuera de caché o una búsqueda generan consultas PostGIS | Riesgo de DoS; mitigable en Cloudflare |
| Docker | Compilación multietapa, binario estático, `distroless/static:nonroot`, `USER nonroot`, sin shell | Correcto; las imágenes base no están fijadas por digest |
| GitHub Actions | `permissions: contents: read` global; `packages: write` solo en el job de push a `master`; `pull_request` (no `pull_request_target`); permisos por defecto del token: solo lectura | Correcto; las acciones están fijadas por etiqueta, no por SHA |
| Secretos | `.env.local` nunca se versionó (está en `.gitignore`). No hay tokens secretos (`sk.`) ni credenciales de PostGIS en el historial. Un token **público** de Mapbox (`pk.`) estuvo escrito en `src/MapComponent.*` (3 commits antiguos); hoy se inyecta con `VITE_MAPBOX_TOKEN` | Los tokens `pk.` son públicos por diseño y aparecen igualmente en el bundle. Conviene que esté restringido por URL |
| XSS | `innerHTML` en `TutorialMapa.ts`/`SelectorCapas.ts` solo recibe textos e íconos estáticos de `config*.ts`, escapados con `esc()` en la leyenda. `FichaLugar.tsx` (datos de GeoJSON/API) usa React, que escapa el contenido | Correcto |
| Servidor de desarrollo | Vite escucha en `localhost` (sin `host: true`); el proxy `/api` no habilita WebSockets | Correcto |
| Repositorio | `master` **sin protección de rama**; Dependabot security updates, secret scanning y push protection **desactivados**; sin code scanning | Ver «Recomendaciones» |

## Cambios realizados

| Archivo | Cambio | Justificación |
|---|---|---|
| `package.json` | `eslint` 10.12.0 → **10.15.0**; `typescript-eslint` 8.72.1 → **8.73.0** | Primeras versiones que dependen de `minimatch ^11`. Elegí estas en lugar de las últimas (`eslint` 10.17.0 se publicó el mismo día de la auditoría) para mantener el cambio mínimo y usar versiones con ≥ 3 semanas de antigüedad |
| `package-lock.json` | `cross-spawn` 7.0.6 → **7.1.2** (dentro del rango `^7.0.6` que ya declaraba ESLint, sin `overrides`); `minimatch` 10.2.6 → 11.0.12; `@eslint/config-array` 0.23.5 → 0.23.7; `@typescript-eslint/*` → 8.73.0; `brace-expansion` 5.0.12 → 5.1.4; nueva `@isaacs/nonrecursive-glob-match` 1.1.0 (dependencia de `minimatch` 11, del mismo mantenedor) | Arrastre de los cambios anteriores. No cambia ninguna dependencia de ejecución (`ol`, `react`, `react-dom`) ni de compilación (`vite`, `typescript`) |
| `backend/go.mod`, `backend/go.sum` | `golang.org/x/text` v0.29.0 → **v0.41.0**; `golang.org/x/sync` v0.17.0 → v0.22.0 (requerido por x/text, por selección de versión mínima); `toolchain go1.27.5` | Corrige GO-2026-5970/6629. La directiva `toolchain` hace que CI (`setup-go` con `go-version-file`) y el desarrollo local usen 1.27.5 |
| `backend/Dockerfile` | `golang:1.27-alpine` → **`golang:1.27.5-alpine`** | Fija la versión mínima de Go con la que se compila la imagen de producción (corrige los 7 avisos de la stdlib). Las imágenes oficiales de Go usan `GOTOOLCHAIN=local`, así que la directiva de `go.mod` no basta para la imagen |
| `docs/SECURITY_AUDIT_2026-12.md` | Este informe | — |

No usé `npm audit fix --force`: no hizo falta y forzaría cambios mayores. No hubo cambios funcionales ni de código fuente.

## Validación

| Verificación | Resultado |
|---|---|
| `npm ci` limpio (npm 10.9.2, Node 22.22.1) | ✅ |
| `npm audit` | ✅ 0 vulnerabilidades (antes: 1 crítica, 9 moderadas) |
| `npm audit signatures` | ✅ 265 paquetes con firma de registro verificada, 94 con atestación |
| `npm run typecheck` | ✅ |
| `npx vitest run` | ✅ 12 archivos, 65 pruebas |
| `npm run build` | ✅ |
| **`dist/` comparado con el build de `master`** (mismo `.env.local`) | ✅ **Idéntico byte a byte**: 38 archivos, mismos SHA-256 |
| `npm run lint` | ⚠️ 15 errores, **todos** en `simbologia_mapa_web/` (material local ignorado por git, que no existe en CI ni en Vercel). `master` con ESLint 10.12.0 da los **mismos 15 errores**. Excluyendo las carpetas locales: ✅ 0 errores |
| `gofmt -l .` | ✅ vacío |
| `go vet ./...` | ✅ |
| `go test -race -count=1 ./...` con Go 1.27.5 | ✅ `internal/api`, `internal/datos` |
| Binario compilado (`go version -m`) | ✅ go1.27.5, x/text v0.41.0, x/sync v0.22.0 |
| OSV sobre las versiones nuevas (x/text 0.41.0, x/sync 0.22.0, stdlib 1.27.5) | ✅ sin avisos conocidos |
| `docker build` de `backend/` (local, sin publicar) | ✅ La imagen compila y arranca (termina con `falta DATABASE_URL`, que es lo esperado) |
| `govulncheck ./...` (v1.11.0, DB 2026-12-11) en la rama | ✅ *No vulnerabilities found* (en `master`: 5 alcanzables, ver sección C) |
| Workflow `backend.yml` en el PR | ✅ Tras resolver la facturación (2026-12-12), reejecuté el job: `pruebas` pasa (formato, `go vet`, `go test -race`) con **Go 1.27.5**, tomado de la directiva `toolchain`. Antes, todos los runs desde el 2026-10-31 fallaban sin ejecutarse por el bloqueo de facturación |
| Vercel (preview del PR #38) | ✅ Despliegue completado. El preview está protegido por Vercel Authentication (SSO), por lo que no pude abrirlo con un navegador automatizado sin sesión |
| Visor en Chromium headless (Playwright 1.47) sobre el mismo `dist/`, servido con `vite preview` | ✅ Escritorio (1366×800) y móvil (360×780): mapa base de Mapbox, teselas de GeoServer (`prov_conce`), GeoJSON de toponimia y de las tres pinturas (todo 200), brújula, tutorial y selector de capas visibles, sin errores de JavaScript. Únicos errores de consola: CORS de `/api/salud` desde `http://localhost:4173` (esperado: ese origen no está permitido y el buscador se oculta) y 2 respuestas 404 de teselas `terrain-rgb` de Mapbox (preexistentes: el bundle es idéntico al de `master`) |
| API de producción (solo `GET /api/salud`) | ✅ responde `ok`, versión `4e3206a` |

**Visor, capas, simbología, teselas, recorridos y búsqueda:** no cambió ningún archivo de `src/`, `public/` ni la configuración de Vite/Vercel, y el bundle de producción es idéntico al de `master`. La carga en Chromium headless lo confirma.

**Limitaciones (no simuladas):**

- **PostGIS:** no tengo credenciales de `DATABASE_URL`, así que no ejecuté la imagen nueva contra la base real. Las pruebas del backend usan el `Almacen` falso, y los cambios del backend no tocan código, solo versiones de dependencias y del compilador. La validación contra PostGIS queda como paso del despliegue en TrueNAS.
- **Búsqueda contra la API desde el navegador:** no se puede probar desde `localhost`, porque CORS lo impide correctamente, ni en el preview protegido.

## Publicación y despliegue (2026-12-12)

### Imagen

| | |
|---|---|
| Commit | `4e1a35ca99a1dc12ed01165f4b814d072f3cd02d` (merge del PR #38) |
| Etiquetas en GHCR | `latest`, `4e1a35ca99a1dc12ed01165f4b814d072f3cd02d` |
| Digest | `sha256:df498e95965de74f701c0805b0ffab6851f14a7598bed9e2d4ba427490ec7f88` |
| Binario (`go version -m`) | go1.27.5, `golang.org/x/text` v0.41.0, `golang.org/x/sync` v0.22.0, SHA del commit incrustado |
| `govulncheck -mode=binary` | ✅ *No vulnerabilities found* (la imagen anterior, `4e3206a`: 9 vulnerabilidades, go1.27.3 / x/text v0.29.0) |
| Usuario / base | `nonroot`, `distroless/static` |

El primer intento del job `imagen` compiló la imagen, pero falló al subirla (`denied: permission_denied: write_package`). El paquete de GHCR se había creado con subidas manuales y no estaba vinculado al repositorio. Tras darle al repositorio acceso de escritura en *Manage Actions access* del paquete, el reintento publicó la imagen correctamente.

### Despliegue

- **Configuración:** la imagen del servicio de la API quedó **fijada por digest** (antes usaba `:latest` con `pull_policy: always`). Una comparación de configuraciones confirmó que ese era el único cambio. Antes de aplicarlo se guardó en el servidor un respaldo íntegro de la configuración, con permisos 600.
- **La plataforma reinicia toda la aplicación al actualizar.** El orquestador del servidor (TrueNAS SCALE 25.10) aplica cualquier cambio de configuración con `compose down` seguido de `up --force-recreate` de **todo** el proyecto. Por eso también se reiniciaron PostGIS, GeoServer, Martin y el conector de Cloudflare. Todos los datos están en montajes persistentes y ninguna otra imagen cambió.
- **Indisponibilidad medida** (sondeo cada 1–2 s):
  - API pública: **≈ 10 s**
  - GeoServer: **≈ 22 s**
- **Validación posterior:** `/api/salud` informa `4e1a35ca99a1…`. Las 14 comprobaciones funcionales pasan, tanto por la red local como por el dominio público:
  - salud y conexión con PostGIS;
  - búsqueda y su validación;
  - ficha y su caso 404;
  - lugares relacionados (antes 404: el endpoint del PR #32 no se había desplegado nunca);
  - población por comuna;
  - teselas MVT, ETag/304 y lista blanca de capas;
  - CORS.
- **Prueba en navegador:** en Chromium headless, el sitio de producción muestra la ficha con «Lugares relacionados» y el buscador devuelve resultados, sin errores de JavaScript. Las teselas de GeoServer responden 200 por el dominio público.
- **Monitorización (resultado final):** sondeo continuo de la API pública, la API por la red local y GeoServer durante **≈ 16 minutos** (01:11:52–01:27:51, 698 muestras). Desde la estabilización (01:12:21) hubo **0 fallos**, y todas las respuestas informaron la versión `4e1a35c`. Los logs de la API tienen más de 800 entradas, todas `INFO`, sin errores ni pánicos. Los 5 contenedores siguen activos y no volvieron a reiniciarse. **Despliegue dado por finalizado.**
- **Rollback:** preparado (imagen anterior fijada por digest, disponible en GHCR y en el servidor), pero no fue necesario.

## Riesgos pendientes

1. **Las 28 alertas de Dependabot siguen abiertas.** El merge no las cerró porque el **grafo de dependencias del repositorio está desactivado**: la API de SBOM devuelve 404 y `dependencyGraphManifests` da 0. Hay que activarlo (Settings → Code security). Después, las alertas deberían pasar a `fixed` solas. Si alguna queda abierta, se puede descartar como «Vulnerable code is not actually used», citando `70c3a9f` y este informe. **No se descartó ninguna.**
2. **Cada actualización de la API reinicia toda la aplicación** en el servidor (≈ 10–22 s de corte medido). Se está evaluando desacoplar la API en una aplicación propia.
3. **Sin límite de tasa en la API:** posible DoS contra PostGIS mediante teselas fuera de caché o búsquedas masivas.
4. **CORS `https://*.vercel.app`:** demasiado amplio, aunque sin impacto mientras la API sea pública y sin credenciales.
5. **`master` sin protección de rama**, y el escaneo de secretos desactivado.

## Recomendaciones

1. ~~Resolver el bloqueo de facturación de GitHub Actions~~ — resuelto el 2026-12-12; el CI vuelve a ejecutarse.
2. ~~Redesplegar la API~~ — desplegada el 2026-12-12 (ver «Publicación y despliegue»).
3. **Activar el grafo de dependencias**, *Dependabot alerts* y *Dependabot security updates* (Settings → Code security). El archivo `.github/dependabot.yml` lo añade el PR de seguridad permanente: npm, Go, Docker y Actions, mensual y agrupado.
4. **Proteger `master`**: exigir PR, los checks obligatorios `pruebas` (workflow Backend) y `verificacion` (workflow Frontend), ambos con origen GitHub Actions, y bloquear force-push y borrado. Encaja con el flujo actual de una rama y un PR por bloque. Los dos checks se ejecutan en **todos** los PR, sin filtros de rutas, así que no bloquean PR de solo documentación, solo frontend, solo backend ni de Dependabot.
5. **Activar secret scanning y push protection** (gratis en repositorios públicos).
6. ~~CI del frontend y `govulncheck` en el backend~~ — añadidos en el PR de seguridad permanente.
7. ~~Fijar por SHA las acciones~~ — hecho en el PR de seguridad permanente, que además aplica `persist-credentials: false`. Las imágenes base de Docker siguen por etiqueta y Dependabot las mantiene al día.
8. **Limitar la tasa en Cloudflare** (regla WAF o *rate limiting*) sobre `/api/buscar` y `/api/teselas/*`.
9. **Acotar CORS** a los previews del proyecto (p. ej. `https://geo-griut-*.vercel.app`) mediante `ORIGENES_PERMITIDOS`, sin cambiar el código.
10. **Restringir el token público de Mapbox** a las URLs `geo-griut.vercel.app`, los previews y `localhost` en el panel de Mapbox, si no lo está ya.
11. **Cabeceras de seguridad en Vercel** (`X-Content-Type-Options: nosniff`, `Referrer-Policy`, y una CSP que permita Mapbox, GeoServer y la API): probarlas primero en un preview, porque una CSP mal ajustada rompería el mapa base o las teselas.
12. ~~Exclusiones de ESLint~~ — hecho en el PR de seguridad permanente: `npm run lint` pasa localmente.

## PR de seguridad permanente (rama `security/seguridad-permanente`)

| Archivo | Cambio |
|---|---|
| `.github/dependabot.yml` | npm, Go (`/backend`), Docker (`/backend`) y GitHub Actions, con frecuencia mensual. **Agrupado** para limitar el número de PR: npm en «desarrollo», «ejecución» (menores y parches) y «mayores»; Go, Docker y Actions en un grupo cada uno; las actualizaciones de seguridad en su propio grupo «seguridad». `cooldown` de 14 días (solo versiones con dos semanas publicadas, salvo en Docker, para recibir pronto los parches de Go). React 19 queda fuera: es una migración aparte |
| `.github/workflows/frontend.yml` (nuevo) | `npm ci`, lint, typecheck, vitest, build, `npm audit --omit=dev --audit-level=high` (bloqueante) y auditoría completa solo como aviso. Node tomado de `engines` (22.x), igual que Vercel |
| `.github/workflows/backend.yml` | `govulncheck` v1.11.0 en el job `pruebas` (falla solo con vulnerabilidades alcanzables), ejecución semanal programada y `timeout-minutes` |
| Disparadores | Los dos workflows se ejecutan en **todos los PR** sin filtros de rutas (≈ 1–2 min cada uno), para que sus checks puedan ser obligatorios en `master` sin dejar PR bloqueados en «Expected». El push a `master` del backend conserva el filtro `backend/**`, de modo que la imagen solo se publica cuando cambia el backend. La ejecución semanal de `govulncheck` se mantiene. Los PR de Dependabot se ejecutan con un token de solo lectura y sin secretos, y ninguno de los dos checks los necesita |
| Ambos workflows | Acciones **fijadas por SHA** con la versión en un comentario; `permissions: contents: read` a nivel global; `packages: write` solo en el job `imagen`; `persist-credentials: false` en `checkout` |
| `eslint.config.js` | Ignora `asets/`, `simbologia_mapa_web/`, `arte/` y `coverage/`, que son material local no versionado |
| `backend/README.md` | La IP privada del ejemplo de `DATABASE_URL` se sustituye por un marcador. La IP sigue en el historial de git; es una dirección privada no enrutable, así que el riesgo es bajo |
