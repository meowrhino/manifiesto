# Plan de migración GH Pages → CF — repos existentes

Documento operativo para migrar webs vivas de GitHub Pages a Cloudflare manteniendo el repo en GitHub. Última actualización: 2026-05-07 tras la migración de becasDigMeow.

**Flow estándar: Workers + assets** (lo que documenta `guiaSetupCloudflarePages/`). Cloudflare está unificando todo bajo Workers; el producto "Pages legacy" sigue funcionando pero queda en mantenimiento — no la usamos para no arriesgar deprecación futura.

## Pasos genéricos (Workers + assets)

Aplican igual a todos los repos. Los detalles por repo viven más abajo.

### Antes de abrir el dashboard de CF: preparar el repo

1. Añadir a la raíz `wrangler.jsonc`:

   ```jsonc
   {
     "$schema": "node_modules/wrangler/config-schema.json",
     "name": "<nombre-del-proyecto>",
     "compatibility_date": "2026-05-07",
     "assets": {
       "directory": "./",
       "not_found_handling": "404-page"
     }
   }
   ```

   `name` debe coincidir con el Project name que pondremos en CF. Si el repo no tiene `404.html`, quitar la línea `not_found_handling`.

2. Añadir a la raíz `.assetsignore`:

   ```
   .git
   .gitignore
   .assetsignore
   .wrangler
   node_modules
   wrangler.jsonc
   *.md
   .DS_Store
   .vscode
   ```

3. Añadir `.wrangler/` al `.gitignore`.
4. Commit + push de estos cambios a `main`.

### En el dashboard de CF

5. Workers & Pages → **Create application** → **Import a repository** → seleccionar el repo.
   - Si el repo no aparece, GitHub App no tiene permisos: arreglar en GitHub → Settings → Applications → Cloudflare → Configure → añadir el repo (o "All repositories").
6. Project name: igual que el `name` del `wrangler.jsonc`. Build command: vacío. Deploy command: `npx wrangler deploy` (default). **Deploy**.
7. Esperar ~1 min, verificar que `<proyecto>.<cuenta>.workers.dev` carga bien.

### Conectar dominio (si aplica)

8. En el proyecto: **Settings → Domains & Routes → Add → Custom domain** → escribir el dominio.
   - Si la zona DNS está en la misma cuenta CF, los registros se crean automáticamente. CF sustituye los A-records `185.199.x.153` de GitHub Pages por el CNAME al worker.
9. Repetir para `www.dominio` si quieres que también responda. Si la zona no tiene CNAME para `www`, CF mostrará "Verifying" + "Complete DNS setup" — pulsar el link y crear el registro indicado.
10. Verificar que el estado pasa a **Active** y SSL aparece como **enabled** (~1-5 min).

### Cierre

11. Verificar HTTPS, candado en el navegador, y que el dominio sirve desde CF (`curl -sI https://dominio` debe mostrar `server: cloudflare`).
12. **GitHub** → Settings → Pages → Source: **None**. Apaga GH Pages.
13. Borrar archivo `CNAME` de la raíz del repo (lo creó GH Pages, ya no aplica). Commit + push.

---

## Repos migrados

### becasDigMeow (hecho 2026-05-07)
- Migrado en dos pasos el mismo día: primero a **Pages legacy** (la sesión iba por ahí), después trasladado a **Workers + assets** una vez decidido el estándar. Project name CF: `meowrhino-studio`. Dominio `meowrhino.studio` + `www.meowrhino.studio` Active sobre Worker.
- Para el traslado de Pages legacy → Workers + assets: borrar primero los Custom domains del proyecto Pages (CF lo exige antes de borrar el proyecto), luego borrar el proyecto, crear el Workers nuevo desde el repo, añadir Custom domains al nuevo. Downtime real: ~5 min.
- Lecciones que se aplican a futuras migraciones (ya incorporadas a los pasos genéricos arriba):
  - Aviso amarillo "disconnected from Git" puede aparecer tras crear el proyecto. Settings → Build → Manage al lado del repo, reconectar GitHub App.
  - El custom domain `www` se añade aparte del apex y a veces pide "Complete DNS setup" si el CNAME no existe en la zona.
  - El push con archivos de config dispara redeploy automático si la conexión Git quedó bien.
  - `.assetsignore` con `wrangler.jsonc` y `*.md` confirmado funcionando: esos paths devuelven 404 aunque estén en el repo.

---

## Repos pendientes de migrar

### viciostorpesV2 (Marc, tatuador)
- Estado: web estática en GH Pages, dominio con DNS en Cloudflare apuntando a IPs de GitHub. Form vía Formsubmit.
- Riesgo: bajo. Es estático puro, sin backend nuestro. Formsubmit es POST a su endpoint, indiferente al host.
- TTL DNS actual: revisar antes (panel CF → DNS → records). Si >300s, bajar a 60s la noche anterior por si hay que dar marcha atrás rápido.
- Pasos: aplicar el flow genérico arriba. Tras paso 13, probar el formulario de Formsubmit desde el dominio de producción (no localhost).

### arxiu (frontend)
- Estado: frontend en GH Pages. Hay también un Worker que sube PDFs a GitHub usando token (vive en su propio host CF, independiente).
- Riesgo: medio. Hay que confirmar que el frontend llama al Worker con URL absoluta (no relativa al host actual de GH Pages).
- Pre-check: `grep -r "workers.dev\|/api"` en el código del frontend. Si llama con URL absoluta a `https://*.workers.dev/...`, no toca nada. Si llama relativo (`/api/...`), hay que configurar route en el Worker para el dominio nuevo o hardcodear URL absoluta.
- Pasos: aplicar el flow genérico arriba. Tras paso 13, probar la subida de PDFs end-to-end desde el dominio de producción.

### manifiesto (este repo)
- Estado: HTML estático en GH Pages.
- Riesgo: nulo (web propia, sin tráfico crítico).
- Pasos: aplicar el flow genérico arriba. Project name sugerido: `manifiesto`. Sin custom domain, queda en `manifiesto.<cuenta>.workers.dev`.

### guiaSetupCloudflarePages
- Pasos: aplicar el flow genérico arriba. Project name: `guiasetupcloudflarepages`. Sin custom domain, queda en `guiasetupcloudflarepages.<cuenta>.workers.dev`.

---

## Edge cases globales

- **Archivo `CNAME`** en raíz: lo generaba GH Pages al añadir custom domain. CF lo ignora silenciosamente. Borrar manualmente para limpieza.
- **`.nojekyll`**: irrelevante en CF. Borrar opcional.
- **A-records 185.199.x.153** en la zona DNS: son los IPs de GitHub Pages. Cloudflare los **sobrescribe automáticamente** al añadir Custom domain en el flow Workers. Si quedan tras la migración, borrarlos a mano. **Ojo**: no tocar `MX`, `TXT` de SPF/DKIM/DMARC ni records de otros subdominios.
- **TTL DNS**: si los A-records tienen TTL >300s, considerar bajarlo a 60s antes del switch para que la propagación sea casi instantánea.
- **Aviso "disconnected from Git account"** tras crear el proyecto: arreglar en Settings → Build → Manage del repo, reconectar GitHub App. Sin esto, los push a `main` no disparan redeploys automáticos.
- **Custom domain `www`**: hay que añadirlo separado del apex. Si la zona no tiene CNAME para `www`, CF muestra "Verifying" + "Complete DNS setup" — pulsa el link y crea el CNAME que indica. Tarda 1-3 min en pasar a Active.
- **Cache del navegador**: si el usuario ya visitó la web en GH Pages, puede ver el viejo durante minutos. Recarga forzada (Cmd+Shift+R) o incógnito para verificar.

---

## Stack para repos nuevos (Codeberg, desde 2026-05-06)

Para repos creados a partir de esa fecha:
1. Crear repo en Codeberg en lugar de GitHub.
2. Configurar push mirror Codeberg → GitHub (Settings → Mirror Settings) con un PAT de GitHub.
3. Desde Cloudflare, conectar al espejo de GitHub usando el flow Workers + assets.
4. Resultado: el desarrollo vive en Codeberg, GitHub recibe espejo, CF despliega del espejo. Para el flow de VSCode y push, transparente.

Alternativa sin mirror (más control, menos automático): deploy directo con `npx wrangler deploy` desde local o pipeline en Woodpecker CI dentro de Codeberg. Decisión por proyecto.
