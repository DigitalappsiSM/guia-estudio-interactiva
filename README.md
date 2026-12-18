# Guía de estudio interactiva

Cuestionario público de práctica basado en la guía original **Evaluación de Aprendizajes Adquiridos**.

## Funciones
- 40 preguntas y 156 opciones reproducidas del archivo original, sin cambiar su redacción.
- Registro local de nombre y correo; no se transmiten a un servidor.
- Navegación entre preguntas y barra de avance.
- Calificación inmediata y revisión individual de respuestas.
- Impresión de resultados.

## IMPORTANTE: clave no validada
El documento original no contiene clave de respuestas. La propiedad `correct` de cada reactivo en `preguntas.json` es una **propuesta pendiente de validación académica**. Especialmente revisar la pregunta 39, cuyo texto/opciones pueden ser ambiguos. Hasta entonces, los resultados son orientativos, no oficiales.

## Activar GitHub Pages
En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → Folder: /(root) → Save**. Cuando el despliegue termine, el sitio estará en https://digitalappsism.github.io/guia-estudio-interactiva/ .

## Privacidad
La versión actual procesa datos y respuestas **solo dentro del navegador**, sin enviar nombre, correo ni resultados a ningún servicio. No hay registro administrativo central y la identidad no se verifica. Antes de habilitar Google Sheets u otro backend, establecer un aviso de privacidad y controles de acceso apropiados. Una aplicación estática no sirve para una evaluación oficial resistente a trampas, ya que expone la clave en el navegador.

## Archivos
`index.html`, `styles.css`, `app.js`, `preguntas.json`, `config.js`.
