# 07 - Preguntas de defensa del proyecto

Prepárate para responder estas preguntas durante la exposicion.

1. Que problema resuelve tu proyecto?
2. Para que tipo de usuario fue pensado?
3. Que tecnologias utilizaste y por que?
4. Por que usaste JSON Server?
5. Como se guardan los datos?
6. Que validaciones implementaste?
7. Que evidencia demuestra que el formulario funciona?
8. Que evidencia demuestra que JSON Server esta activo?
9. Que error o reto corregiste durante el proceso?
10. Que decision tecnica fue la mas importante?
11. Que parte del proyecto mejorarias en una nueva version?
12. Como harías el proyecto mas accesible?
13. Como harías el proyecto mas seguro?
14. Que aprendiste sobre validacion y correccion?
15. Que aprendiste sobre exposicion y argumentacion tecnica?

## Respuestas preparadas

1. Que problema resuelve tu proyecto?
   - Resuelve la necesidad de registrar visitantes e intereses en una feria rural digital, permitiendo gestionar informacion de manera organizada y presentarla con evidencias.

2. Por que usaste JSON Server en lugar de una base real?
   - Use JSON Server porque permite simular una base de datos local de forma rapida, sin necesidad de crear un backend completo. Esto es ideal para validar la aplicacion en tiempo limitado.

3. Que evidencia demuestra que el proyecto funciona?
   - La evidencia incluye capturas de `http://localhost:5173` con el formulario funcionando, `http://localhost:3001/visitantes` mostrando JSON y un PDF generado desde la seccion de informe final.

4. Que error o reto corregiste durante el proceso?
   - Corregi la validacion del telefono para exigir exactamente 10 digitos y mejore la confirmacion antes de eliminar registros para evitar borrados accidentales.

5. Que decision tecnica fue la mas importante y por que?
   - La decision mas importante fue usar JSON Server para manejar datos en el proyecto. Esto permitio una experiencia CRUD real sin el costo de desarrollar un servicio backend.

6. Que mejora implementarias en una nueva version?
   - Implementaria autenticacion de usuario y migraria a una base de datos real en la nube como Firebase para tener datos persistentes y mayor seguridad.

7. Como harías el proyecto mas accesible?
   - Agregaria labels mas claros, aria-labels, contraste de colores mejorado y mensajes de error visibles para lectores de pantalla.

8. Como harías el proyecto mas seguro?
   - Limitaria el acceso con autenticacion, validaria datos en el servidor y almacenaria la informacion en una base de datos protegida en lugar de un archivo local.

9. Que aprendiste sobre validacion y correccion?
   - Aprendi que las validaciones deben ser precisas y que una confirmacion clara evita errores de usuario. Tambien vi la importancia de documentar los cambios.

10. Que aprendiste sobre exposicion y argumentacion tecnica?
   - Aprendi que es clave explicar decisiones, mostrar pruebas concretas y conectar cada funcionalidad con el beneficio del proyecto.


