# Registro de uso de IA (`PROMPTS.md`)

En este archivo documento las consultas realizadas con herramientas de IA durante el desarrollo de **ViceWave Studio**, qué sugerencias apliqué o descarté y cómo verifiqué cada cambio.

## Consulta 1: Estructura inicial, flujo de ramas y cabecera
- **Herramienta:** Claude
- **Prompt resumido:** *"Ayúdame a hacer esto paso por paso, explicándome cada línea de código, no te saltes ni obvies nada"* (adjuntando el enunciado del simulacro).
- **Qué usé o descarté:**
  - Usé la estructura de carpetas, la configuración de Git con ramas `main`, `develop` y `feature/*`, el `<head>` con Tailwind CSS `4.1.18` Play CDN y Google Fonts (`Barlow Condensed` 700 y 800), y el menú móvil nativo con `<details>` y `<summary>`.
  - Descarté inicialmente las pruebas temporales dentro del `<body>` una vez comprobado el cambio de tema claro/oscuro.
- **Prueba realizada:** Verifiqué las ramas con `git branch` y `git log --oneline --graph --all`, y probé la apertura y cierre del menú móvil con teclado (`Tab` y `Enter`) a `375 px`.

## Consulta 2: Diagnóstico de carga de Tailwind CSS en la portada
- **Herramienta:** Gemini / Claude
- **Prompt resumido:** *"No da, quiero que me quede así y está así"* (adjuntando capturas de pantalla).
- **Qué usé o descarté:**
  - Confirmé que el script `@tailwindcss/browser@4.1.18` debía estar correctamente enlazado dentro de `<head>` y que el tema oscuro mostrado en la captura correspondía a `prefers-color-scheme: dark` del sistema.
- **Prueba realizada:** Revisé en DevTools (`Network` y `Console`) que el CDN cargara con estado `200` y alterné `prefers-color-scheme` entre `light` y `dark` en `Rendering`.

## Consulta 3: Construcción paso a paso de Inicio, Servicios y Contacto
- **Herramienta:** Gemini
- **Prompt resumido:** *"Sigue"* / *"Pero ese pie de página está raro"* / *"Pero por qué estás poniendo nav en el footer"*.
- **Qué usé o descarté:**
  - Usé las secciones semánticas de `index.html`, `servicios.html` y `contacto.html`, los estilos de tarjetas, las portadas con gradientes CSS y el formulario con validación nativa (`required`, `type="email"`, `method="post"`).
  - Descarté el `<nav>` redundante dentro de `<footer>` para mantener un único `<nav>` principal en el encabezado y una lista `<ul>` limpia en el pie de página.
- **Prueba realizada:** Probé los anclajes (`#proyectos` y `contacto.html#formulario`), las tres preguntas frecuentes con `<details>` y los estados de validación del formulario (vacío, correo inválido y envío válido).

## Consulta 4: Resolución de conflictos de Git y ubicación de archivos en la raíz
- **Herramienta:** Gemini
- **Prompt resumido:** *"Me falta el CSS en la nueva rama"* / *"Error: Your local changes to the following files would be overwritten by checkout"* / *"fatal: pathspec 'servicios.html' did not match any files"*.
- **Qué usé o descarté:**
  - Usé `git merge` para traer `css/site.css` entre ramas, `git stash` para trasladar cambios locales sin perder código, `git mv` para mover `servicios.html` y `contacto.html` desde `pages/` hacia la raíz del repositorio y renombrar `PROMTS.md` a `PROMPTS.md`.
- **Prueba realizada:** Verifiqué la estructura final en la raíz con `ls -la` y el estado limpio del repositorio con `git status`.