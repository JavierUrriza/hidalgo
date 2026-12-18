# Hidalgo

Registro de lecturas del canon de la literatura en español. Funciona en el móvil como una app, sin conexión, y guarda los datos solo en el propio móvil.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app entera (lista, fichas, copias, CSV, modo claro/oscuro) |
| `manifest.webmanifest` | Nombre, colores e icono para instalarla en el móvil |
| `sw.js` | Hace que funcione sin conexión |
| `icon-*.png`, `apple-touch-icon.png` | Icono del molino |
| `molino.svg` | El icono original, por si quieres editarlo |

## Ponerla en internet con GitHub Pages (gratis)

Más cómodo desde un ordenador.

1. Crea una cuenta en https://github.com y activa la verificación en dos pasos (Settings › Password and authentication).
2. Pulsa **New repository**. Nombre: `hidalgo`. Déjalo **Public** (GitHub Pages gratis lo necesita; en el código no hay ningún dato vuestro). Pulsa **Create repository**.
3. En el repositorio, pulsa **Add file › Upload files**, arrastra todos los archivos de esta carpeta (no la carpeta en sí) y pulsa **Commit changes**.
4. Ve a **Settings › Pages**. En *Build and deployment*, elige *Deploy from a branch*, rama `main` y carpeta `/ (root)`. Pulsa **Save**.
5. Espera uno o dos minutos. La app estará en `https://TU-USUARIO.github.io/hidalgo/`.

## Instalarla en el móvil (Samsung)

**Con Chrome:** abre la dirección, pulsa el menú ⋮ y elige **Añadir a pantalla de inicio** (o **Instalar aplicación**).

**Con Samsung Internet:** abre la dirección, pulsa el menú ☰ y elige **Añadir página a › Pantalla de inicio**.

Usa siempre la app desde el icono y desde el mismo navegador: cada navegador guarda sus propios datos.

Tu hermano abre la misma dirección en su móvil e instala la app igual. Cada uno tiene sus datos en su propio móvil; no se mezclan.

## Copias de seguridad

Botón del engranaje › **Exportar copia** › elige **Drive** en el menú de compartir y guárdala en una carpeta como «Copias Hidalgo».

En un móvil nuevo: instala la app, engranaje › **Importar copia**, elige el archivo de Drive y pulsa **Reemplazar todo**.

Si pasan más de 30 días sin copia, la app te lo recordará bajo el título.

## Usar el CSV en Python

```python
import pandas as pd
df = pd.read_csv("hidalgo-lecturas-2026-12-18.csv", sep=";")
```

El separador es `;` para que Excel en español lo abra bien en columnas.

## Actualizar la app más adelante

Sube los archivos nuevos al repositorio (reemplazando los viejos) y cambia `VERSION` en `sw.js` (por ejemplo, de `hidalgo-1` a `hidalgo-2`). Los datos guardados en el móvil no se tocan.
