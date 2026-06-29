# README de entrega del estudiante

Completa este archivo antes de subir tu proyecto a Moodle.

## 1. Datos generales

- Nombre del estudiante o equipo: Equipo Feria Rural Digital
- Curso / grupo: Desarrollo Web - Semana 16
- Fecha: 28 de junio de 2026
- Nombre del proyecto: Feria Rural Digital Pro

## 2. Descripcion del proyecto

Este proyecto es una aplicacion web para registrar visitantes de una feria rural digital, mostrar los datos en tablas y dashboards, gestionar un checklist de entrega final y generar un informe PDF.

## 3. Problema o necesidad que resuelve

Resuelve la necesidad de organizar y documentar visitantes interesados en eventos rurales, permitiendo guardar registros, visualizar datos y preparar evidencias para una defensa tecnica.

## 4. Tecnologias utilizadas

- [x] HTML: Estructura de la pagina, formularios y secciones.
- [x] CSS: Estilos personalizados y layout responsivo.
- [x] JavaScript: Logica de interaccion, validaciones y peticiones a JSON Server.
- [x] Vite: Servidor de desarrollo rapido y moderno.
- [x] JSON Server: Base de datos local simulada con CRUD.
- [x] Bootstrap: Componentes visuales y adaptabilidad movil.
- [x] SweetAlert2: Alertas de exito, error y confirmacion.
- [x] Chart.js: Grafico de intereses registrados en el dashboard.
- [x] jsPDF/html2canvas: Generacion del informe final en PDF.

## 5. Instrucciones de instalacion

Ejecuta los siguientes comandos en la carpeta del proyecto:

```bash
npm install
```

## 6. Instrucciones de ejecucion

Para iniciar el proyecto ejecuta:

```bash
npm run start
```

Luego abre `http://localhost:5173` en el navegador.

## 7. Funcionalidades principales

1. Registro de visitantes con validaciones de formulario.
2. Visualizacion de registros guardados en tabla.
3. Confirmacion antes de eliminar visitantes.
4. Dashboard con indicadores y grafico de intereses.
5. Checklist, decisiones tecnicas y generacion de informe PDF.

## 8. Incremento aplicado

Se mejoro la validacion del telefono para exigir exactamente 10 digitos y se reforzo la confirmacion antes de eliminar visitantes. Tambien se completo la documentacion de decisiones tecnicas y el informe del incremento.

## 9. Pruebas realizadas

| Prueba | Resultado esperado | Evidencia |
|---|---|---|
| Validar telefono con 9 digitos | Mostrar error y no guardar | evidencias/pruebas/telefono-error.png |
| Guardar visitante con 10 digitos | Registro correcto en la tabla | evidencias/pruebas/registro-guardado.png |
| Eliminar visitante | Confirmacion antes de borrar | evidencias/pruebas/eliminar-confirmacion.png |
| JSON Server activo | Mostrar datos JSON en navegador | evidencias/json-server/visitantes-json.png |
| Generar informe final | Descargar PDF con resumen | evidencias/informe-final/pdf-generado.png |

## 10. Errores encontrados y correcciones

| Error | Archivo o modulo | Correccion aplicada | Evidencia |
|---|---|---|---|
| Validacion de telefono incompleta | src/js/validaciones.js | Reglas de telefono ajustadas a 10 digitos exactos | evidencias/pruebas/telefono-error.png |
| Confirmacion de eliminacion poco clara | src/js/visitantes.js | Mensaje de confirmacion reforzado | evidencias/pruebas/eliminar-confirmacion.png |
| Falta de documentacion completa | docs/* | Se completaron guion, decisiones, mejora continua e informe | evidencias/exposicion/guion-exposicion.png |

## 11. Decisiones tecnicas importantes

| Decision | Justificacion | Beneficio |
|---|---|---|
| Usar JSON Server | Simula una API sin backend real | Permite CRUD local y pruebas reales |
| Validar datos en frontend | Evita datos invalidos en el sistema | Mejora calidad e integridad de los registros |
| Generar informe PDF | Facilita la entrega de evidencia final | Permite mostrar un documento descargable |

## 12. Mejora continua

| Mejora | Prioridad | Como se implementaria |
|---|---|---|
| Autenticacion de usuarios | Alta | Integrar Firebase/Auth o sistema propio. |
| Exportar registros | Media | Agregar boton de descarga CSV o PDF. |
| Migrar a base de datos real | Baja | Cambiar JSON Server por Firebase o Supabase. |

## 13. Evidencias incluidas

- [x] Proyecto funcionando
- [x] Consola sin errores criticos
- [x] JSON Server activo
- [x] Formulario probado
- [x] Vista responsive
- [x] Incremento final
- [x] Informe final PDF
- [x] Exposicion preparada

## 14. Reflexion final

Aprendi que una entrega profesional no es solo codigo; tambien es documentar, probar y explicar las decisiones tecnicas. La validacion y la claridad en las confirmaciones mejoran la calidad del proyecto.
