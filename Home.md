# not_menu

Crea listas paginadas con teclado, ratón o controles táctiles. Para catálogos grandes, consulta cómo dimensionar la memoria dinámica y diferir las vistas 3D.

## Documentación

- [Instalación y ejemplos en Pawn](https://github.com/by-not/not_menu/wiki/Guia)
- [Cambios, migración y pruebas](https://github.com/by-not/not_menu/wiki/Cambios)
- [Referencia en español](https://github.com/by-not/not_menu/blob/main/README.es.md) · [English README](https://github.com/by-not/not_menu/blob/main/README.md)

## Mejoras de esta versión

- Antes se volvía a dibujar la página al añadir elementos. Ahora se prepara la lista y se presenta al finalizar. Al navegar se reutilizan las filas compatibles.
- El almacenamiento dinámico con YSI es opcional. Se añadieron contadores de memoria, caché de vistas 3D y carga diferida.
- El control de PC se configura por separado de la selección táctil para Android.
