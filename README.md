# Christian Comes - Portfolio

Sitio web estático de carácter personal y profesional que documenta la construcción de un clúster doméstico de tres mini PC con Proxmox, pfSense y Kubernetes. Reúne la bitácora del proceso, informes técnicos, el catálogo de proyectos y la información de contacto.

**Sitio publicado:** [https://christiancomes.github.io/Portfolio/](https://christiancomes.github.io/Portfolio/)

**Repositorio:** [https://github.com/christiancomes/Portfolio](https://github.com/christiancomes/Portfolio)

## Páginas principales

- **Inicio (`index.html`):** presentación del proyecto, accesos directos a la última entrada del blog y resumen de las líneas de trabajo del homelab.
- **Sobre mí (`sobremi.html`):** perfil profesional, trayectoria en soporte IT y motivación del proyecto.
- **Proyectos (`proyectos.html`):** catálogo que organiza las entradas del blog y los informes técnicos por proyecto, con acceso a las series de Nucster y del propio sitio web.
- **Contacto (`contacto.html`):** formulario de contacto con validación nativa en el navegador, agrupado por secciones y con campos obligatorios y opcionales.
- **CV (`cv-es.html`):** currículum en formato web, con acceso a las versiones PDF en español e inglés.
- **Gracias (`gracias.html`):** confirmación que se muestra tras el envío del formulario de contacto.

## Contenido

- **Blog (`content/posts/`):** índice de entradas y dos series: la bitácora del clúster Nucster (germen, primeros pasos y primer pfSense) y el portfolio de construcción del sitio (planificación, construcción, validación, tablas y galería, y formularios). Incluye también el inventario histórico de hardware.
- **Informes técnicos (`content/informes/`):** índice de informes y documentación detallada del clúster: planificación, puesta en servicio, validación y accesibilidad, e instalación del firewall pfSense.
- **Índices auxiliares (`content/`):** páginas de entrada a los proyectos, a las entradas del blog y a los informes.

## Temas 2–4

- **Tema 2 — Estructura y semántica:** organización del sitio con HTML semántico, navegación común de seis apartados, rutas relativas entre páginas y contenido alojado en carpetas por tipo de publicación.
- **Tema 3 — Tablas y galería:** tabla de datos compleja con `caption`, `thead` y `scope`, y galería de imágenes con variantes responsive, texto alternativo, metadatos y licencia.
- **Tema 4 — Formularios:** formulario completo de contacto con `fieldset`, etiquetas asociadas, ayudas accesibles y validación nativa mediante `required`, `type`, `pattern`, `minlength`, `maxlength`, `min` y `max`.

## Recursos

- Imágenes y diagramas del sitio en `img/`; capturas de la galería y sellos de licencia en `assets/images/`.
- Estilos integrados en cada página mediante bloques `<style>`.
- Documentación de decisiones, casos de prueba y licencias en `docs/`.
- Currículums en PDF en `src/CV/`.
- Vídeo demostrativo del clúster en `vid/`.
