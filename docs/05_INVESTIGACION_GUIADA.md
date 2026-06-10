# 05 - Investigación guiada

La actividad no termina cuando el sitio funciona. Debes investigar para comprender mejor las decisiones técnicas.

## Preguntas de investigación

Responde con tus palabras:

1. ¿Qué es la validación de formularios?
   La validación de formularios es el proceso de comprobar que los datos que ingresa un usuario cumplen reglas de formato, obligatoriedad y coherencia antes de guardarlos o enviarlos.

2. ¿Qué diferencia hay entre validación HTML y validación con JavaScript?
   La validación HTML usa atributos del formulario (`required`, `type`, `min`, `max`, `pattern`) y el navegador muestra mensajes genéricos automáticos. La validación con JavaScript permite reglas personalizadas, mensajes más claros, revisar duplicados y controlar mejor cuándo y cómo se guarda la información.

3. ¿Por qué no conviene guardar datos incompletos o duplicados?
   Porque los datos incompletos no sirven para informes ni decisiones fiables, y los duplicados distorsionan las estadísticas, confunden el seguimiento y bajan la calidad de la base de datos.

4. ¿Qué es `localStorage` y para qué sirve?
   `localStorage` es una herramienta del navegador que guarda datos en el equipo del usuario como texto. Sirve para mantener registros entre recargas de página sin necesidad de un servidor.

5. ¿Qué limitaciones tiene `localStorage` frente a una base de datos real?
   LocalStorage tiene espacio limitado, solo funciona en el dispositivo local, no es compartido entre usuarios y no ofrece consultas avanzadas ni seguridad de datos profesional.

6. ¿Qué significa experiencia de usuario en un formulario web?
   Significa que el formulario sea claro, fácil de usar y que guíe al usuario para completar los datos correctamente, con etiquetas visibles, ayuda contextual y respuesta rápida a los errores.

7. ¿Por qué los mensajes de error deben ser específicos?
   Porque un mensaje específico le dice al usuario qué campo falla y cómo corregirlo. Eso reduce la confusión, acelera la corrección y mejora la satisfacción al usar el formulario.

8. ¿Qué pruebas debe hacer un desarrollador antes de entregar un formulario?
   Debe probar datos válidos, datos inválidos, duplicados, búsqueda y filtros, exportación de datos, funcionamiento en móvil y revisar la consola del navegador en busca de errores.

9. ¿Cómo se puede mejorar la accesibilidad de un formulario?
   Se mejora usando etiquetas vinculadas a cada campo, descripciones claras, foco visible, navegación con teclado, contraste adecuado y mensajes legibles por lectores de pantalla.

10. ¿Qué mejora harías si este proyecto fuera usado por una comunidad real?
   Agregaría un sistema real de almacenamiento en servidor o base de datos compartida, filtros más completos, opciones de deshacer eliminación y un mejor control de usuarios para que varios miembros gestionen los registros.

---

## Palabras clave para buscar

- HTML form validation
- JavaScript form validation
- UX forms best practices
- localStorage JavaScript
- data integrity
- client-side validation
- accessibility forms
- responsive web design

---

## Producto de investigación

Entrega una respuesta breve de una página o media página donde expliques qué aprendiste y cómo se relaciona con el proyecto.

Aprendí que la validación de formularios es clave para evitar datos erróneos, incompletos o duplicados. En este proyecto eso se refleja en el formulario de registro, donde se controla el nombre, la edad, el celular, el correo, el taller, la modalidad y el consentimiento antes de guardar cada inscripción.

También comprendí que `localStorage` es útil para mantener los registros en el navegador sin usar servidor, pero que no es una solución de base de datos completa porque solo guarda información localmente y con límites de espacio. Por eso, la mejora incremental del proyecto se enfoca en la integridad de datos y en una experiencia de usuario clara: mensajes de error precisos, ayuda contextual y herramientas de prueba para saber si el sistema funciona bien.

Esta investigación se relaciona directamente con el proyecto porque explica por qué se implementaron validaciones con JavaScript, cómo se protege la calidad de los datos, y por qué la interfaz debe ser accesible y comprensible antes de entregar la aplicación.
