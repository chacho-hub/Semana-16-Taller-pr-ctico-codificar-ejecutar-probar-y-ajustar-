# 05 - Informe del incremento aplicado

Una entrega incremental debe demostrar avance. No basta con cambiar colores: debes explicar que mejoraste, que archivos modificaste y como probaste el resultado.

## Nombre del incremento

Validacion de telefono y confirmaciones seguras en la entrega final.

## Problema o necesidad que mejora

El formulario admitia telefonos incompletos y la eliminacion de visitantes podia ocurrir sin una confirmacion detallada.

## Descripcion del incremento

Se mejoro la validacion del campo telefono para exigir exactamente 10 digitos numericos y se refuerzo la confirmacion al eliminar visitantes para evitar borrados accidentales.

## Archivos modificados

| Archivo | Cambio realizado | Por que fue necesario |
|---|---|---|
| src/js/validaciones.js | Se ajusto la regla de telefono a 10 digitos exactos. | Para asegurar que los datos de contacto esten completos y validos. |
| src/js/visitantes.js | Se mejoro el mensaje de confirmacion antes de eliminar un visitante. | Para evitar eliminaciones accidentales y explicar el impacto. |
| docs/02-decisiones-tecnicas.md | Se documentaron decisiones tecnicas clave. | Para soportar la exposicion y demostrar la toma de decisiones. |

## Pruebas realizadas

| Prueba | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|
| Enviar telefono con 9 digitos | Mostrar error de validacion y no guardar. | Se muestra el mensaje de error y no se crea el registro. | evidencias/pruebas/telefono-error.png |
| Enviar telefono con 10 digitos validos | Guardar el visitante correctamente. | Registro creado y visible en la tabla. | evidencias/pruebas/telefono-valido.png |
| Eliminar un visitante | Mostrar confirmacion clara antes de borrar. | Confirmacion requerida y registro eliminado solo despues de aceptar. | evidencias/pruebas/eliminar-confirmacion.png |
| Recargar visitantes | Lista actualizada desde JSON Server. | La tabla muestra los registros actuales y el dashboard se actualiza. | evidencias/proyecto-funcionando/tabla-actualizada.png |
| Generar PDF del informe | Descargar informe final en PDF. | Se genera el archivo `informe-final-semana16.pdf`. | evidencias/informe-final/pdf-generado.png |

## Decision tecnica relacionada

Se tomo la decision tecnica de validar los datos en el frontend y pedir confirmaciones explicitas antes de operaciones destructivas.

## Resultado final

El incremento funciona porque el formulario valida exactamente 10 digitos, el sistema evita eliminaciones accidentales y los cambios se reflejan en la tabla, el dashboard y el informe final.


