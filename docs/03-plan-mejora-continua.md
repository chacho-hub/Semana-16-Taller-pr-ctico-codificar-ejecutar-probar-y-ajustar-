# 03 - Plan de mejora continua

La mejora continua significa reconocer que un proyecto puede funcionar, pero aun puede crecer, optimizarse o adaptarse mejor a los usuarios.

## Mejoras propuestas

| Mejora propuesta | Problema que resuelve | Prioridad | Como se implementaria | Evidencia o justificacion |
|---|---|---|---|---|
| Agregar filtros y busqueda de visitantes | La tabla actual puede ser dificil de navegar con muchos registros. | Alta | Implementar un campo de busqueda y filtros por interes en el frontend. | Mejoraria la usabilidad del dashboard. |
| Incluir autenticacion de usuario | Cualquiera podria acceder y modificar los datos sin control. | Alta | Agregar inicio de sesion basico con Firebase/Auth o almacenamiento local seguro. | Aumentaria la seguridad del proyecto. |
| Exportar registros a CSV/PDF | Los datos no se pueden descargar directamente desde la aplicacion. | Media | Crear boton para exportar la lista de visitantes en CSV o PDF. | Facilita el uso administrativo y la presentacion de informes. |
| Mejorar accesibilidad de formularios | Los usuarios con necesidades de accesibilidad no tienen ayudas completas. | Media | Agregar labels explicitas, aria-labels y mensajes mas claros. | Mejora la inclusividad y cumplimiento de buenas practicas. |
| Migrar a una base de datos real | JSON Server es solo una simulacion local. | Baja | Cambiar los endpoints a Firebase, Supabase o un backend propio. | Permite persistencia real y accesibilidad desde cualquier equipo. |

## Mejora prioritaria

La mejora prioritaria es agregar filtros y busqueda de visitantes porque facilita trabajar con datos a medida que el proyecto crece, mejora la experiencia del usuario y maximiza el valor del dashboard sin cambiar la logica base.

## Mejora avanzada

Una mejora de mayor nivel es migrar a Firebase o Supabase para tener autenticacion, datos persistentes en la nube y un backend real. Esto transformaria el proyecto de una practica local a una aplicacion util en un entorno real.


