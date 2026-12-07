# Bitácora del proyecto — ViceWave Studio

Registro cronológico de decisiones técnicas, avances por rama, ajustes y pruebas realizadas durante el desarrollo de **ViceWave Studio**.

## 1. Inicialización del repositorio y estrategia de ramas
- Se inicializó el repositorio Git con rama principal `main`, rama de integración `develop` y ramas de trabajo `feature/home`, `feature/services` y `feature/contact`.
- Se crearon las carpetas `css/` y `assets/` y los archivos base del sitio (`index.html`, `servicios.html`, `contacto.html`, `css/site.css`, `README.md`, `PROMPTS.md` y `BITACORA.md`).

## 2. Sistema de temas (`light` / `dark`), tipografía y encabezado
- Se definieron las variables de color en `:root` para el tema diurno y en `@media (prefers-color-scheme: dark)` para el tema oscuro, junto con `color-scheme: light dark`.
- Se configuraron `Barlow Condensed` (pesos `700` y `800`) para títulos, `Georgia` en cursiva (`.highlight-serif`) para palabras destacadas y tipografía del sistema para cuerpo y controles.
- Se construyó el encabezado con marca, enlaces de navegación con `aria-current="page"` en la página activa y menú móvil accesible por teclado mediante `<details>` y `<summary>` sin JavaScript.

## 3. Construcción de Inicio (`index.html`)
- Portada con degradado adaptable (`.hero-gradient`), titular principal, botones de acción (`Hablemos de tu proyecto` hacia `contacto.html#formulario` y `Ver proyectos` hacia `#proyectos`) e imagen costera (`assets/hero-costa.jpg`).
- Secciones *Qué hacemos* (4 tarjetas en cuadrícula adaptable a 1, 2 y 4 columnas), *De la calle a la pantalla* (párrafos y 4 métricas de demostración), *Proyectos* (*Ocean Club*, *Bahía Bistro* y *Coast Fest* con portadas en CSS), *Testimonios de ejemplo* (marcado como ficticio y citas en `<blockquote>`), cierre y `<footer>` (con marca, aviso de estudio ficticio y tres enlaces).

## 4. Construcción de Servicios (`servicios.html`) y Contacto (`contacto.html`)
- En `servicios.html`: se detallaron los cuatro servicios con resumen, *Alcance*, *Beneficios* y *Caso* en cuadrícula adaptable, los cuatro pasos de *Cómo trabajamos* (`01` a `04`) y el cierre hacia `contacto.html#formulario`.
- En `contacto.html`: se incluyeron los datos de contacto marcados como ficticios, el formulario `#formulario` con cinco campos obligatorios (`required`), correo con ayuda de ejemplo y validación nativa (`method="post"`), y las preguntas frecuentes con `<details>` y `<summary>`.

## 5. Ajustes de Git, rutas de archivos y verificaciones
- Se corrigieron situaciones de Git al cambiar de rama (`git merge` para compartir avances de `css/site.css`, `git stash` para trasladar cambios sin perder trabajo y `git mv` para ubicar `servicios.html` y `contacto.html` en la raíz y corregir el nombre de `PROMPTS.md`).
- Se ajustó el `<footer>` para evitar un `<nav>` redundante y mantener una lista limpia con los tres enlaces de navegación.
- Se verificaron los anchos de pantalla (`320 px`, `375 px`, `768 px`, `1024 px` y `1440 px`), la navegación por teclado (`Tab`, `Enter`, `Espacio`), el comportamiento del formulario y la alternancia entre temas `light` y `dark`.