# Entrenador de índices

Página estática (HTML + JS, sin dependencias) para memorizar los índices de tus temas.

1. Baraja tus temas y te muestra el nombre de uno.
2. Tú escribes su índice de memoria.
3. La página lo corrige: qué tienes bien, qué casi, qué te falta, qué está en otro nivel o en otro orden y qué sobra.

## Publicar en GitHub Pages

1. Crea un repositorio y sube `index.html`, `temas.json` y este `README.md`.
2. En **Settings → Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. Tu página estará en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/`.

Para añadir o cambiar temas, edita `temas.json` y haz commit.

## Formato del JSON

```json
{
  "temas": [
    {
      "nombre": "Nombre del tema",
      "indice": [
        {
          "titulo": "Apartado 1",
          "subapartados": [
            {
              "titulo": "Subapartado 1.1",
              "subsubapartados": ["Sub-subapartado 1.1.1", "Sub-subapartado 1.1.2"]
            }
          ]
        },
        { "titulo": "Apartado 2" }
      ]
    }
  ]
}
```

- Cualquier elemento puede ser un texto simple (`"Introducción"`) o un objeto con `titulo`.
- Los hijos pueden llamarse `subapartados`, `subsubapartados` o `hijos`.
- Puedes anidar más niveles si quieres.

## Cómo escribir el índice

Un apartado por línea. El nivel se detecta por:

- **Numeración**: `1.`, `1.1`, `1.1.1`
- **Guiones**: `-`, `--`, `---`
- **Sangría** con la tecla Tab

Atajo: `Ctrl+Enter` corrige.

## Uso en local

Los navegadores bloquean `fetch` desde `file://`. Lanza un servidor con `python -m http.server` y abre `http://localhost:8000`, o usa el desplegable "Cargar mis temas" para subir el JSON a mano.

## Cómo puntúa

- Texto correcto (tolera tildes, mayúsculas y erratas pequeñas): 1 punto
- Texto parecido: 0,5 puntos
- Nivel equivocado: -0,25
- Fuera de orden: -0,25
- Slider **Exigencia**: cuanto más alto, más parecido debe ser el texto.
