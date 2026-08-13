# Introducción a la IA — Landing Page

Landing page educativa de una sola página, creada como parte del taller **"El Enigma del Laboratorio de IA"** del curso *Fundamentos de IA y Big Data en la Comunicación* (Unidad 1, Semana 1).

**Tema:** conceptos, historia, aplicaciones y herramientas de la inteligencia artificial en comunicación y diseño.
**Estilo visual:** Minimalismo.

## Autoría

Shyrle Mayhuay de la Cruz

## Contenido del sitio

- Hero con pregunta interactiva: *¿Humano, IA o ambos?*
- ¿Qué es la inteligencia artificial?
- Evolución histórica de la IA (línea de tiempo)
- No todo es IA (IA vs. automatización vs. machine learning vs. IA generativa)
- Aplicaciones de la IA en comunicación y diseño
- Categorías de herramientas de IA (tarjetas interactivas)
- Analítica de datos y seguimiento de audiencias
- Riesgos éticos del uso de IA
- Automatización y asistentes conversacionales
- Accesibilidad, transcripciones y subtítulos
- Principios éticos UNESCO para la IA
- Reflexión final

## Estructura del proyecto

```
.
└── index.html   # HTML, CSS y JS en un único archivo, sin dependencias externas
```

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube este archivo como `index.html` en la raíz del repositorio (rama `main`).
3. Ve a **Settings → Pages** y en "Build and deployment" selecciona **Deploy from a branch**, rama `main`, carpeta `/root`.
4. Espera unos minutos y abre tu URL:

   ```
   https://tu-usuario.github.io/tu-repositorio/
   ```

## Notas técnicas

- Un solo archivo HTML (CSS y JavaScript internos, sin librerías ni fuentes externas).
- Responsive: se adapta desde escritorio hasta móvil.
- Accesibilidad: estados de foco visibles y respeto a `prefers-reduced-motion`.
- Interactividad en JavaScript vainilla: el toggle del hero y las tarjetas de herramientas.