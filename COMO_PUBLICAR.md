# Cómo publicar zgwave.com (gratis, con GitHub Pages)

La carpeta `ZGwaveWeb` es la página completa: `index.html`, las imágenes en `img/` y el archivo `CNAME` que le dice a GitHub
que el dominio es zgwave.com. Por ahora la página dice «Muy pronto» y NO lleva instalador (está guardado en
`DAW-DAW/dist/web_descargas_no_publicar/`; cuando se publique la descarga, vuelve a `descargas/` y se enlaza en `index.html`).

## 1. Subir la carpeta a GitHub

1. Entra en github.com con tu cuenta y crea un repositorio nuevo, público, llamado `zgwave`.
2. Sube el contenido de esta carpeta (todo: `index.html`, `img`, `CNAME`, `.nojekyll`).
   Desde la web: «Add file › Upload files», arrastra todo y pulsa «Commit changes».
3. En el repositorio: Settings › Pages › Build and deployment › Source: «Deploy from a branch», Branch: `main`, carpeta `/ (root)`. Guardar.
4. En esa misma pantalla, en «Custom domain», escribe `zgwave.com` y guarda. Marca «Enforce HTTPS» cuando GitHub lo permita (tarda unos minutos tras el DNS).

## 2. Apuntar el dominio (Namecheap › zgwave.com › Advanced DNS)

Borra primero la línea de **Redirect Domain** (zgwave.com → www.zgwave.com) de la pestaña Domain, y en Advanced DNS
borra cualquier registro A o CNAME que apunte a parkingpage.namecheap.com. Luego agrega:

| Tipo  | Host | Valor                         | TTL       |
|-------|------|-------------------------------|-----------|
| A     | @    | 185.199.108.153               | Automatic |
| A     | @    | 185.199.109.153               | Automatic |
| A     | @    | 185.199.110.153               | Automatic |
| A     | @    | 185.199.111.153               | Automatic |
| CNAME | www  | galezmusic-ux.github.io          | Automatic |

(Usuario de GitHub: `galezmusic-ux` · repositorio: https://github.com/galezmusic-ux/zgwave)

No toques los registros MX ni la sección «Mail Settings»: son el reenvío de contacto@zgwave.com.

## 3. Esperar

Entre unos minutos y un par de horas, https://zgwave.com abre la página con candado. Si GitHub muestra
«DNS check in progress», es normal: vuelve a mirar más tarde.

## Actualizar la página o el instalador después

La carpeta ZGwaveWeb ya es un repositorio git conectado a https://github.com/galezmusic-ux/ZGwave (subido el 7-12-2026).
Para publicar un cambio, desde esta carpeta:

```
git add -A
git commit -m "qué cambió"
git push
```

En un minuto está en línea. (La subida por la web de GitHub admite máximo 100 archivos por vez; `img/` tiene más.)
El instalador nuevo va a `descargas/` con el mismo nombre que diga el botón de `index.html` (o cambia el nombre en los dos sitios).
