# Página personal

Sitio estático: `index.html` (contenido) + `style.css` (estilo). Sin frameworks ni compilación.

## Cómo editar
- **Textos y links:** editá `index.html`. Un link es `<a href="https://...">texto</a>`.
- **PDFs:** copialos a `files/` y enlazalos así: `<a href="files/cv.pdf">CV</a>`.
- **Foto:** guardala como `images/foto.jpg` (cuadrada idealmente). Si no existe, no se muestra.
- **Agregar una sección:** copiá un bloque `<section>...</section>` y cambiá el título.

## Publicar gratis con GitHub Pages
1. Creá una cuenta en github.com y un repositorio llamado `TU_USUARIO.github.io`.
2. Subí todos estos archivos (botón "Add file → Upload files" sirve).
3. En el repo: Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
4. En un par de minutos queda en `https://TU_USUARIO.github.io`.

## Conectar el dominio .ar (cuando lo compres)
1. Registralo en **NIC Argentina** (nic.ar), con CUIT/CUIL y clave fiscal (trámite a distancia nivel 2+).
2. En NIC Argentina, delegá el dominio a un servicio de DNS. Lo más simple: crear una zona gratuita
   en **Cloudflare**, que te da dos nameservers; esos se cargan como "delegación" en NIC.
3. En el DNS (Cloudflare) creá estos registros (DNS only, nube gris):
   - `A` para `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` para `www` → `TU_USUARIO.github.io`
4. En GitHub: Settings → Pages → Custom domain → `tunombre.com.ar` → Save, y luego tildá "Enforce HTTPS".
   (Esto crea un archivo `CNAME` en el repo; no lo borres.)
5. La propagación puede tardar desde minutos hasta 24–48 h.
