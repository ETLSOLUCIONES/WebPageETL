# Despliegue en Azure Static Web Apps

Landing page `etl-web-site` (Angular 19, CSR, sin backend ni base de datos).

## 1. Arquitectura de despliegue

```
Repositorio GitHub (main)
        │
        ├── Vía A: GitHub Actions → Azure/static-web-apps-deploy@v1   (pipeline oficial)
        │
        └── Vía B: SWA CLI desde una máquina local                    (contingencia)
                                │
                                ▼
                 Azure Static Web Apps  ·  ETL-site
                 RG: rg-joyeria-qa-w2   ·  SKU: Free
                 https://kind-island-0815b4d1e.4.azurestaticapps.net
```

No hay API (`api_location` vacío): es un sitio 100 % estático servido por el CDN de
Azure, con TLS gestionado por Microsoft.

## 2. Requisitos

| Componente  | Versión                                          |
|-------------|--------------------------------------------------|
| Angular     | 19.x                                             |
| Angular CLI | 19.2.19                                          |
| TypeScript  | 5.6.x                                            |
| Node.js     | `^18.19.1 \|\| ^20.11.1 \|\| >=22.0.0`           |
| npm         | `>=8`                                            |

> Node 18.17.0 **no sirve**: el CLI de Angular 19 exige 18.19 como mínimo.

## 3. Compilación

```bash
npm ci
npm run build          # = ng build, con defaultConfiguration: production
```

### Directorio de salida — el detalle que causó el incidente

`angular.json` declara `outputPath: "dist/etl-web-site"`, pero el builder
`@angular-devkit/build-angular:application` (Angular 17+) trata ese valor como
**carpeta contenedora**, no como raíz publicable:

```
dist/etl-web-site/
├── 3rdpartylicenses.txt          ← metadatos, NO se publican
├── prerendered-routes.json       ← metadatos, NO se publican
└── browser/                      ← ESTO es lo que se despliega
    ├── index.html
    ├── staticwebapp.config.json
    ├── main-<hash>.js
    ├── polyfills-<hash>.js
    ├── styles-<hash>.css
    ├── favicon.ico
    └── assets/
```

**La raíz a publicar es `dist/etl-web-site/browser`.**

## 4. Configuración del workflow

`.github/workflows/azure-static-web-apps-kind-island-0815b4d1e.yml`

```yaml
app_location: "/"
api_location: ""
output_location: "dist/etl-web-site/browser"
```

No se define `app_build_command`: Oryx detecta el proyecto y ejecuta `npm run build`,
que ya compila en producción.

### Secretos de GitHub (nunca se escriben sus valores)

| Secreto | Uso |
|---|---|
| `AZURE_STATIC_WEB_APPS_API_TOKEN_KIND_ISLAND_0815B4D1E` | Token de despliegue del recurso |
| `GITHUB_TOKEN` | Comentarios del bot en los PR (lo inyecta GitHub) |

Disparadores: `push` a `main` y `pull_request` (`opened`, `synchronize`, `reopened`)
contra `main`. Un segundo job cierra el entorno de preview al cerrar el PR.

## 5. Enrutamiento SPA

`public/staticwebapp.config.json` se copia a la raíz de `browser/` durante la
compilación (por la regla de assets `{"glob": "**/*", "input": "public"}`), que es
donde Azure exige encontrarlo.

```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/assets/*", "/*.{css,js,mjs,map,json,txt,png,...}"]
  }
}
```

Sin esto, recargar o entrar directo a `/aboutUs` o `/services/*` devuelve 404, porque
no existe ningún archivo físico en esas rutas. El `exclude` evita el efecto secundario
clásico: que una imagen inexistente devuelva `index.html` con 200 en lugar de un 404 real.

## 6. Procedimiento de despliegue

### Vía A — GitHub Actions (preferida)

`git push` a `main` y el workflow hace el resto.

### Vía B — SWA CLI desde local (contingencia)

Usada cuando Actions no dispone de runners. Requiere Azure CLI con sesión iniciada
y permisos sobre el recurso.

```bash
npm ci
npm run build

TOKEN=$(az staticwebapp secrets list \
          --name ETL-site --resource-group rg-joyeria-qa-w2 \
          --query "properties.apiKey" -o tsv)

npx --yes @azure/static-web-apps-cli@latest deploy \
    ./dist/etl-web-site/browser \
    --deployment-token "$TOKEN" \
    --env production
```

Nunca escribas el token en un archivo, en el historial del shell ni en un commit.

## 7. Procedimiento de validación

```bash
BASE=https://kind-island-0815b4d1e.4.azurestaticapps.net
for p in / /principal /aboutUs \
         /services/itOperationsManagementService \
         /services/dataManagementService \
         /services/processAutomationService \
         /services/softwareFactoryService \
         /services/softwareQualityService ; do
  echo "$(curl -s -o /dev/null -w '%{http_code}' $BASE$p)  $p"
done
curl -s -o /dev/null -w '%{http_code}\n' $BASE/assets/no-existe.png   # debe dar 404
```

Criterios de aceptación:

- Las 8 rutas devuelven **200** con `Content-Type: text/html`.
- `/assets/no-existe.png` devuelve **404** (prueba de que `exclude` funciona).
- `index.html` contiene `<title>EtlWebSite</title>` y `<app-root>`.
- JS, CSS, imágenes y fuentes cargan con su `Content-Type` correcto.
- Certificado HTTPS válido; sin contenido mixto.
- Sin errores críticos en consola.

Un 200 en `/` **no basta**: la página marcador de Azure también responde 200. Comprueba
siempre que exista `<app-root>` en el HTML.

## 8. Errores conocidos

### `Failed to find a default file in the app artifacts folder (dist/etl-web-site)`

El `output_location` apunta al contenedor en vez de a `browser/`. Corrige el workflow
según la sección 4. Es el incidente original.

### Los jobs de Actions quedan `cancelled` sin ejecutar ningún step

`runner_name` vacío y cero steps registrados: el job nunca recibió runner. No es un
fallo del workflow ni del build. Revisa, en la organización `ETLSOLUCIONES`:
Settings → Actions → *General* y *Runners* (políticas de permisos, acciones
permitidas, disponibilidad de runners alojados). Mientras tanto, usa la **Vía B**.

### `Could not find StaticSitesClient local binary`

El SWA CLI descarga un cliente de ~71 MB en `~/.swa/deploy/` la primera vez. Si la
descarga se corta, falla. Vuelve a lanzar el comando: la caché se reaprovecha.

### `NG0904` en consola (pendiente, no bloquea el despliegue)

`src/app/items/services/description/description.component.html` enlaza
`[src]="videoUrl"` (string sin sanear) en un `<iframe>`. Angular bloquea la URL y el
vídeo no carga. El propio componente ya calcula `safeVideoUrl` con
`bypassSecurityTrustResourceUrl` pero no lo usa. Arreglo: usar `[src]="safeVideoUrl"`
y asignarlo en `ngOnInit`, no en `ngAfterViewInit`.

### Las pruebas unitarias no compilan (pendiente, no bloquea el despliegue)

- `app.component.spec.ts`: `Property 'title' does not exist on type 'AppComponent'`.
- `items/modal/modal.component.spec.ts`: `async` ya no se exporta desde
  `@angular/core/testing` en Angular 19 — hoy es `waitForAsync`.

El workflow no ejecuta pruebas, así que no afectan al despliegue.

## 9. Rollback

1. **Por Git** (si desplegó Actions): `git revert <sha>` y push. El workflow
   vuelve a desplegar el estado anterior.
2. **Por SWA CLI**: recompila desde el commit anterior y relanza el comando de la
   sección 6, Vía B.

Azure Static Web Apps **no guarda historial de versiones del entorno de producción**:
no existe un botón de "volver atrás". El rollback siempre es un nuevo despliegue.
Los entornos de preview de los PR sí son independientes y no afectan a producción.

## 10. Recomendaciones de seguridad

- **Peso del artefacto: ~155 MB en 140 archivos**, casi todo PNG sin optimizar
  (`data_wallpaper.png` 16 MB, `image1.png` 11 MB, `automation_wallpaper.png` 10 MB).
  El SKU **Free** limita el tamaño de la app al orden de 250 MB: el margen es
  estrecho y la carga para el visitante es lenta. Conviene convertir a WebP/AVIF y
  redimensionar.
- **EmailJS**: `EMAILJS_PUBLIC_KEY`, `SERVICE_ID` y `TEMPLATE_ID` viajan en el bundle.
  Es el diseño previsto del SDK de navegador, no una fuga, pero permite que un tercero
  envíe correos con tu plantilla. Activa la lista blanca de dominios y el captcha en
  el panel de EmailJS.
- **No hay secretos reales en el bundle**: sin claves, tokens ni source maps publicados.
- `npm audit` reporta 93 vulnerabilidades, prácticamente todas en la cadena de
  build/test (`@angular/cli`, `karma`, `vite`, `webpack-dev-middleware`…), que no
  llega al navegador. Sí merecen parcheo propio los avisos de `@angular/core` y
  `@angular/compiler` (XSS en bindings i18n), que son runtime.
  **No ejecutes `npm audit fix --force`**: rompería Angular 19.
- Azure ya envía `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`,
  `X-XSS-Protection` y `Referrer-Policy`. Añadir una CSP es deseable, pero debe
  contemplar `cdn.jsdelivr.net`, `fonts.googleapis.com`, `fonts.gstatic.com`,
  `api.emailjs.com` y el proveedor de vídeo, o romperá la página.

## 11. Pendiente: dominio personalizado

Hoy el recurso **no tiene ningún hostname registrado** (`az staticwebapp hostname list`
devuelve lista vacía). Pasos:

1. `az staticwebapp hostname set -n ETL-site -g rg-joyeria-qa-w2 --hostname www.<dominio>`
   (o desde el portal: Static Web App → *Custom domains* → *Add*).
2. Azure indica el registro de validación. Para un subdominio como `www`, crea un
   **CNAME** → `kind-island-0815b4d1e.4.azurestaticapps.net`. Para el dominio raíz
   (apex), usa la validación **TXT** y luego un registro **ALIAS/ANAME/A**, según lo
   que soporte tu proveedor de DNS.
3. Espera la propagación DNS y la validación de Azure.
4. El certificado TLS lo emite y renueva Microsoft automáticamente; no hay que
   cargar nada.
5. Decide el dominio canónico (con o sin `www`) y configura la redirección del otro
   en `staticwebapp.config.json` mediante `routes`, para no partir el SEO.

Mientras no exista el dominio, el sitio responde solo en el hostname por defecto.
