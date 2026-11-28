# Kernel Estudio Creativo

Sitio web estático (HTML + CSS + JavaScript) publicado en Netlify:
https://kernelestudio.netlify.app/

## Estructura

```
index.html          Página principal (todas las secciones)
404.html            Página de error (Netlify la usa automáticamente)
robots.txt          Reglas para buscadores
sitemap.xml         Mapa del sitio
_headers            Cabeceras de seguridad de Netlify
style/style.css     Estilos propios (sobre Bootstrap 5)
assets/js/main.js   Modal de trabajos, navbar y menú móvil
assets/img/         Logo, imágenes del portafolio, pósters de videos, favicon y og-image
assets/video/       Videos de agendas y cuadernos (MP4 H.264, sin audio)
```

## Tecnologías

- Bootstrap 5.3.8 y Bootstrap Icons 1.13.1, cargados desde jsDelivr con firma de integridad (SRI).
- Fuente Poppins desde Google Fonts.
- Sin build ni dependencias: se publica tal cual.

## Cómo publicar

Subir el contenido de esta carpeta a Netlify (arrastrando la carpeta o desde el repositorio conectado).

## Cómo editar

- **Agendas y cuadernos (videos):** sección `#agendas` en `index.html`. Para sumar un video: copiar una tarjeta `video-card`, subir el MP4 a `assets/video/` (H.264, sin audio, idealmente menos de 3 MB) y su póster a `assets/img/`.
- **Trabajos del portafolio:** en `index.html`, sección `#trabajos`. Cada tarjeta usa `data-img`, `data-title` y `data-category`, que el modal lee en `main.js`.
- **App de pedidos de agendas:** https://miagenda-kernel.netlify.app/ (proyecto aparte). Se enlaza desde el botón "Diseñá tu agenda" de `#agendas`. Si cambia la dirección, actualizar ese enlace.
- **Dominio propio:** al cambiarlo, actualizar canonical, `og:url`, `og:image`, `twitter:image` y el JSON-LD en `index.html`, y las URLs de `sitemap.xml` y `robots.txt`.

## Cosas a tener en cuenta

- **Si se actualiza Bootstrap o Bootstrap Icons**, hay que cambiar también el atributo `integrity` de esos enlaces (en `index.html` y `404.html`); si no, el navegador los bloquea.
- **Si se suma un servicio externo** (agenda embebida, mapa, analítica, otra fuente), hay que permitirlo en la política `Content-Security-Policy` del archivo `_headers`; si no, el navegador lo bloquea.
- **Botón flotante de WhatsApp** (`#waFloat`, al final de `index.html`): se oculta solo cuando la sección Contacto está a la vista. Para quitarlo, borrar ese bloque y su bloque de `main.js`.
- Los datos "Anillos y tapa dura completa", "Demora: 1 semana" y "seña del 50%" salen de la app de pedidos; si cambian allá, actualizarlos en `#agendas`.
- El correo oficial está pendiente: hoy el sitio no muestra ninguno.
