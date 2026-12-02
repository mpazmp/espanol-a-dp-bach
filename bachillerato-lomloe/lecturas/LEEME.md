# Lecturas obligatorias · 2º Bachillerato

Itinerarios de lectura y simulacros de la pregunta 5b de la PEvAU (Anexo III de las orientaciones 2026-27).

## Estructura

```
bachillerato-lomloe/
└── lecturas/
    ├── index.html                  ← portada con las cuatro obras
    ├── LEEME.md                    ← este archivo
    ├── arbol-de-la-ciencia/
    │   └── index.html              ← Baroja (publicado)
    ├── la-realidad-y-el-deseo/
    │   └── index.html              ← Cernuda (publicado)
    ├── la-casa-de-bernarda-alba/   ← Lorca (pendiente)
    └── el-cuarto-de-atras/
        └── index.html              ← Martín Gaite (publicado)
```

## Reglas para cada libro nuevo

1. **Una carpeta por obra**, con el título en minúsculas, sin tildes y con guiones (`la-casa-de-bernarda-alba`).
2. **Dentro, un único archivo `index.html`.** Así la dirección queda limpia: `.../lecturas/la-casa-de-bernarda-alba/`.
3. **Prefijo de autoguardado propio** en el código de cada página (`arbol-2b-`, `bernarda-2b-`, `cernuda-2b-`, `cuarto-2b-`), para que las respuestas de un libro no pisen las de otro.
4. **Activar el libro en la portada**: en `lecturas/index.html`, cambiar `url: null` por `url: 'nombre-de-la-carpeta/'`.
5. **Solo material para las alumnas.** La guía de la profesora (claves, respuestas modelo, prueba final) y los Word no se suben a GitHub: el repositorio es público. Van a Drive, restringidos al dominio Attendis.
6. **Citas breves.** Las obras tienen derechos vigentes: nada de capítulos o poemas completos en páginas públicas.

## Direcciones (GitHub Pages)

- Portada: `https://mpazmp.github.io/espanol-a-dp-bach/bachillerato-lomloe/lecturas/`
- El árbol de la ciencia: `https://mpazmp.github.io/espanol-a-dp-bach/bachillerato-lomloe/lecturas/arbol-de-la-ciencia/`
- La realidad y el deseo: `https://mpazmp.github.io/espanol-a-dp-bach/bachillerato-lomloe/lecturas/la-realidad-y-el-deseo/`
- El cuarto de atrás: `https://mpazmp.github.io/espanol-a-dp-bach/bachillerato-lomloe/lecturas/el-cuarto-de-atras/`

## Cernuda: antología de clase

Los 40 poemas no están en GitHub. Están en un documento de Google Drive («Cernuda · La realidad y el deseo · Antología de clase (40 poemas)»), compartido solo con el dominio del colegio. Cada ficha de la página enlaza a su poema dentro de ese documento.

## El cuarto de atrás: envío de respuestas

Las respuestas llegan a la hoja «El cuarto de atrás 2º Bach · Respuestas de las alumnas» (Drive › 2º Bachillerato 26-27 › Hojas de respuestas). La dirección del Apps Script está en la línea `var CUARTO_ENDPOINT` de `el-cuarto-de-atras/index.html`. El módulo se identifica como «Martín Gaite · El cuarto de atrás». La versión con respuestas no se sube aquí.
