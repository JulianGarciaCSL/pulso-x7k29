# Pulso Comercial · versión web (iPhone y computadora) y datos en GitHub

La app se publica en GitHub Pages y los datos también: cifrados, en la carpeta `datos/` del mismo repositorio. Cada usuario pega la **clave de acceso** una sola vez; después **Actualizar** es un toque (y la app busca datos nuevos sola al abrirse).

## Contenido del zip (se sube a la raíz del repositorio)

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app, sin datos demo. Pide la clave de acceso. |
| `manifest.webmanifest` | Nombre, colores e íconos de la app instalada. |
| `sw.js` | Guarda la app para abrirla sin conexión y detecta versiones nuevas. |
| `icons/` | Ícono gris grafito con el pulso. |
| `robots.txt` | Pide a los buscadores que no la indexen. |

La carpeta `datos/` (`pulso_datos.json` y `estado.json`) **no** se sube a mano: la crea y actualiza el conversor con el botón **Publicar en GitHub**.

## Actualizar la app en GitHub

**Add file › Upload files** › arrastrá `index.html`, `sw.js` y `manifest.webmanifest` › **Commit changes**. Al abrir la app aparece "Hay una versión nueva · tocá para actualizar".

## Instalar

- **iPhone**: abrí el enlace en Safari › **Compartir** › **Agregar a inicio**.
- **Computadora**: Chrome o Edge › ícono **Instalar** en la barra de direcciones. Abre con tamaño de celular y sin franja de título.
- La primera vez: **Ingresar** › pegá la clave de acceso › elegí tu perfil y contraseña.

## Seguridad

- Los datos viajan cifrados (AES-256). La clave no está en el código: solo la tienen quienes la recibieron.
- La clave vence (30 a 180 días, a elección). Al vencer, la app se bloquea sola aunque esté sin internet.
- **Bloquear acceso a todos** (en el conversor): al abrir con conexión, cada equipo borra sus datos y pide la clave nueva.
- Un equipo que pasa más de N días sin conectarse (a elección, 7 por defecto) pide conexión antes de mostrar los datos.
- El repositorio es público: se ve en tu perfil de GitHub, pero sin la clave los archivos de `datos/` son ilegibles.
