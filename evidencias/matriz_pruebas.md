# Matriz de pruebas

Completa esta tabla después de probar el proyecto.

| Nº | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido | ¿Aprobó? | Evidencia |
|---:|---|---|---|---|---|---|
| 1 | Enviar formulario vacío | Todos los campos vacíos | Mostrar errores y no guardar | Se muestran errores en los campos obligatorios y no se guarda el registro. | Sí | Captura con formulario vacío y errores. |
| 2 | Edad menor a 13 | Edad: 12 | Mostrar error de edad | Se muestra el mensaje de error y no se guarda el registro. | Sí | Captura con error de edad. |
| 3 | Celular inválido | Celular: abc123 | Mostrar error de celular | Se muestra el mensaje de error y no se guarda el registro. | Sí | Captura con error de celular. |
| 4 | Correo inválido | Correo: prueba | Mostrar error de correo | Se muestra el mensaje de error y no se guarda el registro. | Sí | Captura con error de correo. |
| 5 | Registro correcto | Datos válidos | Guardar y mostrar en tabla | El registro se guarda y aparece en la tabla de inscritos. | Sí | Captura con registro exitoso. |
| 6 | Registro duplicado | Mismo correo o celular | Bloquear duplicado | Se bloquea el registro duplicado y muestra mensaje de error. | Sí | Captura con error de duplicado. |
| 7 | Buscar registro | Nombre o correo | Filtrar tabla | La tabla muestra solo los registros que coinciden con la búsqueda. | Sí | Captura del filtro aplicado. |
| 8 | Exportar datos | Registros existentes | Descargar archivo | Se descarga archivo JSON y CSV correctamente. | Sí | Captura de descarga realizada. |
| 9 | Prueba responsive | Vista móvil | Diseño legible | El diseño se adapta en móvil y la interfaz sigue siendo usable. | Sí | Captura en vista móvil. |
| 10 | Mejora incremental | Cambio realizado | Funciona sin dañar el sistema | Validación adicional para nombres sin números funciona correctamente. | Sí | Captura del nombre inválido con números. |
