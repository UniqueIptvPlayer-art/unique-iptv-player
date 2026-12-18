# Web de Unique IPTV Player (GitHub Pages)

Sitio estático, sin dependencias ni proceso de build. Esta carpeta **puede usarse como raíz de GitHub Pages**.

## Contenido

| Archivo | Página |
|---|---|
| `index.html` | Inicio: qué es la app, funciones, aviso “no incluye contenido”, prueba y precio. |
| `descargar.html` | Descarga (Amazon/GitHub), requisitos, instalación del APK y activación Pro. |
| `privacidad.html` | Política de privacidad publicable. |
| `soporte.html` | Contacto y preguntas frecuentes. |
| `aviso-legal.html` | Disclaimer IPTV y condiciones de uso. |
| `styles.css` | Estilos comunes, responsive y con modo oscuro automático. |
| `404.html` | Página de error (GitHub Pages la usa automáticamente). |
| `robots.txt` | Reglas para buscadores. |

Todas las páginas enlazan entre sí con rutas relativas, así que funcionan tanto en la raíz del dominio como en una subruta (`usuario.github.io/repositorio/`).

## Publicar en GitHub Pages

### Opción A — Repositorio dedicado (raíz)

1. Crea un repositorio, por ejemplo `unique-iptv-player-web`.
2. Sube **el contenido de esta carpeta** a la raíz del repositorio (no la carpeta `web/` como subcarpeta, salvo que quieras que la web viva en `/web/`).
3. En GitHub: **Settings → Pages**.
4. En *Build and deployment* elige **Deploy from a branch**.
5. Branch: `main` · Folder: `/ (root)`.
6. Guarda y espera uno o dos minutos.
7. La URL será `https://UniqueIptvPlayer-art.github.io/unique-iptv-player-web/`.

### Opción B — Carpeta `/docs` en el repositorio principal

1. Copia el contenido de esta carpeta a `docs/` en tu repositorio.
2. **Settings → Pages → Deploy from a branch**.
3. Branch: `main` · Folder: `/docs`.
4. La URL será `https://UniqueIptvPlayer-art.github.io/<repositorio>/`.

### Dominio propio (opcional)

1. En **Settings → Pages → Custom domain**, escribe tu dominio (por ejemplo `uniqueiptvplayer.com`).
2. En tu proveedor DNS, crea el registro `CNAME` que GitHub indique.
3. Activa **Enforce HTTPS** cuando el certificado esté listo.
4. GitHub crea un archivo `CNAME` en la rama publicada: no lo borres.

## Datos ya personalizados / repo sugerido

- **Cuenta GitHub:** `UniqueIptvPlayer-art`
- **Nombre de repo sugerido:** `unique-iptv-player` (bajo `UniqueIptvPlayer-art`)
- **URL repo sugerida:** `https://github.com/UniqueIptvPlayer-art/unique-iptv-player`
- **URL web (GitHub Pages) sugerida:** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/`
- **Email de soporte:** `juandelo@hotmail.es`

> Si eliges otro nombre de repositorio o de cuenta, tendrás que ajustar las URLs (`https://github.com/...` y `https://....github.io/...`) en todos los archivos de `web/` y en los `.md` del paquete.

## Antes de publicar: pendientes (sustituir)

Estos placeholders siguen pendientes (no inventar):

| Placeholder | Dónde aparece | Qué poner |
|---|---|---|
| `[URL_AMAZON]` | `descargar.html` | Enlace real a la ficha de Amazon Appstore (pendiente). Si aún no existe, deja el botón/enlace tal cual hasta publicarla. |
| `[URL_PAGO]` | `descargar.html`, `privacidad.html`, `aviso-legal.html` | Página/proceso real de pago para la licencia del APK (pendiente). |
| `[FECHA_DE_PUBLICACIÓN]` | `privacidad.html`, `aviso-legal.html` | Fecha real de publicación (ej. `14 de diciembre de 2026`). |

Consejo: en Linux/macOS puedes comprobar que no quedan placeholders pendientes (los que aún debes rellenar):

```bash
cd web
grep -RIn "\[URL_AMAZON\]\|\[URL_PAGO\]\|\[FECHA_DE_PUBLICACIÓN\]" .
``` 

Los datos de email, usuario GitHub y URLs del repo/web sugerido ya están personalizados en esta copia.

> Revisa el resultado con `grep -rn '\[' .` para asegurarte de que no queda ningún placeholder.

## Comprobar en local

```bash
cd web
python3 -m http.server 8000
```

Abre `http://localhost:8000/`. No abras los HTML con `file://` si quieres probar el 404 y las rutas tal como funcionarán en Pages.

## Notas

- **Precio:** 7 días de prueba + Pro **19,99 € pago único**. No uses “anual” ni “suscripción”.
- **Disponibilidad:** todos los países del mundo. La ficha de Amazon puede limitar países según la tienda; el APK de GitHub cubre el resto.
- **Privacidad:** la URL pública para Amazon será `https://uniqueiptvplayer-art.github.io/unique-iptv-player/privacidad.html`.
- **Sin contenido:** mantén el aviso “no incluye listas, canales ni suscripciones” visible en inicio, descarga y aviso legal.
- **No subas** APK, keystores, credenciales ni listas de terceros a este repositorio web. Los APK van en **Releases**.
- **Analítica:** no se incluye ninguna. Si añades Meta Pixel u otra, actualiza `privacidad.html` y añade el consentimiento que corresponda.
- Los estilos usan `prefers-color-scheme`; no necesitas configuración extra.
