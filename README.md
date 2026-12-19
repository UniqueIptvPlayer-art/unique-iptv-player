# Web de Unique IPTV Player (GitHub Pages)

Sitio estático, sin dependencias ni proceso de build. Esta carpeta **puede usarse como raíz de GitHub Pages**.

## Estructura bilingüe (importante)

- **Raíz (`/`) = Español** (versión ya publicada). No se borra ni se mueve.
- **`/en/` = English** (versión principal para alcance internacional).
- **URL española:** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/`
- **URL inglesa:** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/en/`

Cada página tiene un selector de idioma arriba (English | Español) para cambiar entre versiones.

## Contenido

### Español (raíz)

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

### English (`/en/`)

| Archivo | Page |
|---|---|
| `en/index.html` | Home |
| `en/download.html` | Download |
| `en/privacy.html` | Privacy policy |
| `en/support.html` | Support / FAQ |
| `en/legal-notice.html` | Legal notice |
| `en/404.html` | Not found page |
| `en/styles.css` | Same styles (local copy so relative paths work inside `/en/`) |
| `en/README.md` | Short note about the English version |

Todas las páginas enlazan entre sí con rutas relativas, así que funcionan tanto en la raíz del dominio como en una subruta (`usuario.github.io/repositorio/`).

## Cómo subir cambios a GitHub (pasos simples para novato)

La web ya está publicada. Para subir estos cambios **sin romper la web española**:

1. Abre tu repositorio: `https://github.com/UniqueIptvPlayer-art/unique-iptv-player`.
2. Entra a la carpeta donde está la web (la raíz del repo, donde ves `index.html`, `styles.css`, etc.).
3. Sube los archivos **modificados de la raíz** (los que ya existían: `index.html`, `descargar.html`, `privacidad.html`, `soporte.html`, `aviso-legal.html`, `404.html`, `styles.css`, `README.md` si aplica). Puedes usar **Add file → Upload files** y arrastrarlos.
4. Después, arrastra **la carpeta completa `en/`** al mismo sitio (Add file → Upload files y suelta la carpeta). GitHub creará la carpeta `en/` automáticamente con sus archivos dentro.
5. Baja, escribe un mensaje corto (ej. “Add English version + language switcher”) y pulsa **Commit changes**.
6. Espera 1–2 minutos y comprueba:
   - Español (sigue igual): `https://uniqueiptvplayer-art.github.io/unique-iptv-player/`
   - Inglés (nueva): `https://uniqueiptvplayer-art.github.io/unique-iptv-player/en/`

> **Importante:** no borres ni muevas los archivos españoles de la raíz. Solo estás añadiendo la carpeta `en/` y actualizando los archivos de la raíz para que muestren el selector de idioma.

## Publicar en GitHub Pages (referencia)

### Opción A — Repositorio dedicado (raíz)

1. Crea un repositorio, por ejemplo `unique-iptv-player-web`.
2. Sube **el contenido de esta carpeta** a la raíz del repositorio.
3. En GitHub: **Settings → Pages**.
4. En *Build and deployment* elige **Deploy from a branch**.
5. Branch: `main` · Folder: `/ (root)`.
6. Guarda y espera uno o dos minutos.

### Opción B — Carpeta `/docs` en el repositorio principal

1. Copia el contenido de esta carpeta a `docs/` en tu repositorio.
2. **Settings → Pages → Deploy from a branch**.
3. Branch: `main` · Folder: `/docs`.

## Datos personalizados

- **Cuenta GitHub:** `UniqueIptvPlayer-art`
- **Repo:** `https://github.com/UniqueIptvPlayer-art/unique-iptv-player`
- **Web (ES):** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/`
- **Web (EN):** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/en/`
- **Email de soporte:** `juandelo@hotmail.es`

## Antes de publicar: pendientes (sustituir)

Estos placeholders siguen pendientes (no inventar):

| Placeholder | Dónde aparece | Qué poner |
|---|---|---|
| `[URL_AMAZON]` | `descargar.html`, `en/download.html` | Enlace real a la ficha de Amazon Appstore (pendiente). |
| `[URL_PAGO]` | `descargar.html`, `privacidad.html`, `aviso-legal.html` y sus equivalentes en `en/` | Página/proceso real de pago para la licencia del APK (pendiente). |
| `[FECHA_DE_PUBLICACIÓN]` | `privacidad.html`, `aviso-legal.html` y sus equivalentes en `en/` | Fecha real de publicación. |

Comprobación:

```bash
cd web
grep -RIn "\[URL_AMAZON\]\|\[URL_PAGO\]\|\[FECHA_DE_PUBLICACIÓN\]" .
``` 

## Comprobar en local

```bash
cd web
python3 -m http.server 8000
```

Abre `http://localhost:8000/` (ES) y `http://localhost:8000/en/` (EN).

## Notas

- **Precio:** 7 días de prueba + Pro **19,99 € pago único**. No uses “anual” ni “suscripción”.
- **Disponibilidad:** todos los países del mundo.
- **Privacidad (ES):** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/privacidad.html`
- **Privacy (EN):** `https://uniqueiptvplayer-art.github.io/unique-iptv-player/en/privacy.html`
- **Sin contenido:** mantén el aviso “no incluye listas, canales ni suscripciones / no channels, playlists or subscriptions included” visible.
- **No subas** APK, keystores, credenciales ni listas de terceros a este repositorio web. Los APK van en **Releases**.
- **Analítica:** no se incluye ninguna. Si añades una, actualiza las políticas de privacidad (ES y EN) y añade el consentimiento que corresponda.
- Los estilos usan `prefers-color-scheme`; no necesitas configuración extra.
