# MOZA · Música de Martín 🎶

App para seguir la práctica diaria de caja, xilófono, timbales y trombón: fases de cada sesión, tempo, valoración, puntos y CRATES de merienda, metrónomo, resumen y partituras.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación |
| `manifest.webmanifest` | Nombre e icono al instalarla en el móvil |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icono de MOZA |
| `sw.js` | Permite abrirla sin conexión |
| `partituras.json` | Lista común de partituras (opcional, ver abajo) |

## Subirla a GitHub y publicarla

1. Entra en [github.com](https://github.com) → **New repository** → nombre `moza` → **Public** → **Create repository**.
2. En el repositorio nuevo: **Add file → Upload files** → arrastra **todos los archivos de esta carpeta** (no la carpeta) → **Commit changes**.
3. **Settings → Pages** → en *Branch* elige `main` y `/ (root)` → **Save**.
4. En 1-2 minutos estará en: `https://TU-USUARIO.github.io/moza/`

## Instalarla en el móvil o la tablet

- **Android (Chrome):** abre el enlace → menú ⋮ → **Añadir a pantalla de inicio / Instalar app**.
- **iPhone/iPad (Safari):** abre el enlace → botón Compartir → **Añadir a pantalla de inicio**.

Aparecerá el icono de MOZA como una app más.

## Datos

- Todo se guarda **en el propio dispositivo** (no hay servidor).
- Los datos de la versión anterior no pasan solos a la nueva dirección: la app empieza de cero en GitHub.
- En **Resumen → Copia de seguridad** se puede descargar una copia y cargarla en otro dispositivo.

## Partituras

Dos formas, se pueden combinar:

1. **Desde la app** (pestaña Partituras): nombre + enlace de Google Drive. Quedan guardadas en ese dispositivo.
2. **Lista común para todos los dispositivos:** edita `partituras.json` en GitHub (icono del lápiz) así:

```json
{
  "caja": [
    { "n": "Lección 12", "u": "https://drive.google.com/file/d/XXXXXXXX/view?usp=sharing" }
  ],
  "xilofono": [],
  "timbales": [],
  "trombon": []
}
```

En Drive, cada PDF tiene que estar compartido como **"Cualquier persona con el enlace"**.

## Metrónomo

Botón naranja 🎵 (abajo a la derecha), disponible en todas las pantallas. Se pone verde y muestra el BPM mientras suena, aunque se cierre el panel.
En iPhone, si no se oye, quita el modo silencio del interruptor lateral.

## Actualizar la app

Sube el `index.html` nuevo a GitHub (**Add file → Upload files**, sustituye el anterior). Los datos guardados en los dispositivos no se pierden.
