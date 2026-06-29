# 02 - Decisiones tecnicas

Argumentar una decision tecnica significa explicar por que elegiste una herramienta, estructura o solucion y que beneficio aporto al proyecto.

## Tabla de decisiones

| Decision tecnica | Por que la tome | Beneficio para el proyecto | Evidencia |
|---|---|---|---|
| Usar Bootstrap | Facilita el desarrollo rapido de una interfaz responsive y consistente. | Mejora la experiencia de usuario en dispositivos moviles y escritorio sin escribir estilos complejos. | La interfaz del formulario, dashboard y tarjetas usa clases de Bootstrap. |
| Usar JSON Server | Permite simular una API REST local sin construir un backend completo. | Se pueden guardar, consultar y eliminar registros con datos reales durante la practica. | Los visitantes se cargan desde `http://localhost:3001/visitantes`. |
| Separar archivos JS por modulos | Mejora la organizacion y facil acceso a funcionalidades especificas. | Facilita el mantenimiento, las pruebas y la localizacion de errores. | El proyecto tiene `api.js`, `visitantes.js`, `dashboard.js` y modulos de entrega final. |
| Crear validaciones antes de guardar datos | Evita que se almacenen registros invalidos o incompletos. | Reduce errores de datos y mejora la calidad de la informacion registrada. | `src/js/validaciones.js` valida nombre, correo, telefono, interes y comentario. |
| Usar SweetAlert2 | Proporciona alertas modernas y claras al usuario. | Hace que los mensajes de exito, error y confirmacion sean faciles de entender. | Se usa en `mostrarExito`, `mostrarError` y `confirmarAccion`. |
| Usar Chart.js | Permite mostrar datos con un grafico interactivo y profesional. | Facilita la visualizacion de intereses registrados para la exposicion. | El dashboard muestra un grafico de barras de intereses. |
| Generar informe PDF | Permite descargar un resumen final del proyecto. | Facilita entregar evidencia en formato estandar y documentar el trabajo. | `btnGenerarPdf` genera el archivo `informe-final-semana16.pdf`. |
| Documentar con README | Ayuda a explicar instalacion, ejecucion y pruebas. | Permite que el evaluador entienda el proyecto sin abrir codigo. | Este README y los documentos en `docs/` describen el proyecto. |

## Decision mas importante

La decision mas importante fue usar JSON Server para simular una base de datos local. Esto permitio practicar operaciones CRUD reales sin necesidad de crear un backend completo, lo que logro que el proyecto fuera funcional y escalable en tiempo limitado.

## Decision que cambiarias

Si volviera a desarrollar el proyecto, cambiaria la decision de usar JSON Server por una solucion real en la nube como Firebase o Supabase, para tener datos persistentes y un soporte autentico a largo plazo. Esto mejoraria la escalabilidad y seguridad de los registros.


