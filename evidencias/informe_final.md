# Informe final de entrega

## 1. Nombre del proyecto

Registro Inteligente de Talleres Comunitarios.

## 2. Objetivo de la entrega

Explica con tus palabras qué buscaba esta actividad:

```text
Desarrollar una aplicación web que registre participantes para talleres comunitarios, garantizando validación de datos, persistencia en el navegador, control de duplicados y una experiencia de usuario clara y accesible.
```

## 3. Descripción de la mejora incremental

¿Qué característica agregaste o mejoraste?

```text
Agregué una validación adicional para que el nombre no pueda contener números. De esta forma se evita ingresar información claramente incorrecta y se mejora la integridad de los registros.
```

## 4. Validaciones implementadas o comprobadas

Enumera las validaciones principales:

```text
- Nombre: mínimo 3 caracteres y sin números.
- Edad: entre 13 y 100 años.
- Celular: exactamente 10 dígitos numéricos.
- Correo: formato válido.
- Municipio o vereda: mínimo 3 caracteres.
- Institución o grupo: mínimo 3 caracteres.
- Taller y modalidad: deben seleccionarse.
- Consentimiento: debe marcarse.
- No se admiten registros duplicados por correo o celular.
```

## 5. Integridad de datos

¿Cómo evita el sistema guardar datos incorrectos, incompletos o duplicados?

```text
El formulario valida cada campo antes de guardar, mostrando mensajes claros cuando hay errores. Los datos se normalizan, se comprueba que no haya duplicados por correo o celular y los registros se guardan en localStorage para mantenerlos después de recargar la página.
```

## 6. Experiencia de usuario UX

¿Qué elementos ayudan al usuario a entender y corregir el formulario?

```text
El diseño incluye etiquetas claras, mensajes de ayuda bajo cada campo, errores específicos en campos incorrectos, confirmaciones visibles de guardado y un panel de resúmenes con estadísticas y registro de acciones.
```

## 7. Pruebas realizadas

Resume las pruebas más importantes:

```text
Se probaron casos de formulario vacío, edad fuera del rango, celular inválido, correo inválido, registro válido, duplicado por correo, búsqueda en la tabla, exportación a JSON/CSV y vista responsive en móvil.
```

## 8. Conclusión

¿Qué aprendiste y qué mejorarías en una próxima versión?

```text
Aprendí la importancia de combinar validación técnica con retroalimentación clara para el usuario. En la próxima versión mejoraría la gestión de registros con filtros adicionales, una función de deshacer eliminación y una mejor interfaz para dispositivos móviles.
```
