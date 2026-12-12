# Para Tatiana · Feliz 20

Página de cumpleaños tipo carta editorial. Incluye portada con sobre y sello de cera,
historia en cinco capítulos, carta íntima, contador regresivo al 12 de diciembre de 2026,
pastel interactivo, 20 razones, **273 fotos**, 42 recuerdos en video y **dos muñecas**
(Rumi, la del cabello azul de K-pop Demon Hunters, y Anna, la del cabello castaño de Frozen).

## Abrir al extraer el ZIP (sin instalar nada)

1. Copia `cumple-tatiana.html` (o `index.html`) a tu carpeta `cumple/`, junto a `videos/` y `fotos/`, y ábrelo con doble clic.
2. Las imágenes de la historia y de las muñecas, los estilos, la música y el confeti van incrustados en el HTML: no se rompen al mover el archivo.

## Tus archivos

- **Videos:** `videos/video1.mp4` … `videos/video42.mp4`.
- **Fotos:** `fotos/foto1.jpg` … `fotos/foto273.jpg` (también `.jpeg`, `.png`, `.webp`).
- Si tus fotos tienen otros nombres, usa los botones **Cargar nuestras fotos** / **Elegir carpeta**
  de la galería: se asignan solas y se ven al instante.

La galería de fotos tiene filtros (Sonriendo, Enojadas, Viajes, En casa, Favoritas),
visor a pantalla completa con flechas y Escape, «Foto sorpresa» y favoritas guardadas
en el dispositivo. Si un archivo aún no existe, el espacio se muestra como una tarjeta
del álbum en lugar de una imagen rota.

## Contenido editable

- Historia, recuerdos de video y 20 razones: `src/data/content.ts`
- Fotografías y paletas de la galería: `src/data/photos.ts`
- Fecha del contador: `src/hooks/useCountdown.ts`
- Colores y tipografías: `src/index.css`

## Regenerar los HTML autónomos

```bash
npm install
npm run build
node scripts/build-standalone.mjs
npm run build
```

`node scripts/build-standalone.mjs` crea:

- `cumple-tatiana.html` — archivo único 100 % autónomo (recomendado).
- `index.html` — híbrido: funciona con Vite y también con doble clic (`file://`),
  incluso si solo copias ese archivo junto a tus carpetas `videos/` y `fotos/`.
