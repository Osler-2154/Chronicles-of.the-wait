# Chronicles of the Wait

Diario digital interactivo (Crónicas de la espera), hecho como un libro que se abre página por página.

## Ver el diario en línea

Una vez publicada con GitHub Pages, la dirección es:

**https://osler-2154.github.io/Chronicles-of.the-wait/**

## Estructura del proyecto

- `index.html`: portada y libro (página principal del sitio).
- `entradas/entradas.js`: los textos de cada día, sus fotos y el nivel de "te extraño".
- `src/css/indexstyle.css`: estilos y modo oscuro.
- `src/img/`: imágenes del diario.
- `FOTOS_PENDIENTES.md`: lista de las fotos que menciona el diario y cuáles ya están en `src/img/`.

Si un día no tiene `titulo`, en el índice se muestra la fecha en su lugar. Si una foto todavía no está en `src/img/`, la página muestra un recuadro de "Foto pendiente" con el nombre exacto que debe tener el archivo.

## Cómo agregar un día nuevo

Edita `entradas/entradas.js` y agrega un objeto dentro de `entradasDiario`:

```js
{
    dia: 3,
    fecha: "18 de octubre de 2026",
    titulo: "Título del día",
    contenido: [
        "Primer párrafo...",
        "Segundo párrafo..."
    ],
    imagenes: ["src/img/nombre-de-la-foto.jpg"],
    nivelExtrano: 8
}
```

Las rutas de las imágenes deben empezar con `src/img/` (todo en minúsculas excepto el nombre exacto del archivo, respetando mayúsculas y espacios).

Para varias fotos en el mismo día, agrega todas las rutas dentro de la lista `imagenes` (o `imagen`):

```js
imagenes: [
    "src/img/foto-1.jpg",
    "src/img/foto-2.jpg",
    "src/img/foto-3.jpg"
],
```

Se acomodan automáticamente en una galería de cuadrícula y, al tocar cualquiera, se abre en grande a pantalla completa. En el celular el índice de días se puede plegar con el botón "Mostrar / Ocultar".
