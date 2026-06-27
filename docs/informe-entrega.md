# Informe de entrega - Semana 14

## 1. Datos generales

* **Nombre del estudiante:** Juan David Rodriguez Garcia
* **Grupo:** ______________________
* **Fecha:** 27 de junio de 2026
* **Nombre del proyecto:** Sistema Web de Registro de Talleres Comunitarios

## 2. Librerías instaladas

Marca las librerías que usaste después de ejecutar `npm install`.

* [x] Vite
* [x] Bootstrap
* [x] Bootstrap Icons
* [x] Chart.js

## 3. Cambios realizados

| Numero | Problema inicial                    | Cambio aplicado                                            | Archivo modificado | Tipo de mejora |
| ------ | ----------------------------------- | ---------------------------------------------------------- | ------------------ | -------------- |
| 1      | Mensajes de error poco claros       | Se mejoraron los mensajes de validación                    | `js/app.js`        | Usabilidad     |
| 2      | Edad mínima incorrecta              | Se ajustó la validación del rango de edad                  | `js/app.js`        | JS             |
| 3      | Campos inválidos poco visibles      | Se agregaron estilos para resaltar errores                 | `css/styles.css`   | CSS            |
| 4      | Teléfono aceptaba datos incorrectos | Se reforzó la validación de 10 dígitos                     | `js/app.js`        | JS             |
| 5      | Diseño poco adaptable               | Se mejoró la visualización en dispositivos móviles         | `css/styles.css`   | Accesibilidad  |
| 6      | Botones con poco contraste          | Se mejoró el estilo y visibilidad de los botones           | `css/styles.css`   | Accesibilidad  |
| 7      | Código con funciones repetidas      | Se reorganizaron funciones para facilitar el mantenimiento | `js/app.js`        | Optimización   |
| 8      | Formulario poco intuitivo           | Se mejoró la organización visual de los campos             | `index.html`       | Usabilidad     |

## 4. Pruebas realizadas

* [x] Ejecuté el proyecto con `npm run dev`.
* [x] Revisé la página en el navegador.
* [x] Probé el formulario con datos vacíos.
* [x] Probé el formulario con teléfono incorrecto.
* [x] Probé el formulario con teléfono de 10 dígitos.
* [x] Revisé la consola del navegador.
* [x] Ejecuté `npm run check`.
* [x] Revisé la página en vista móvil.

## 5. Evidencias

| Evidencia                    | Nombre del archivo  |
| ---------------------------- | ------------------- |
| Antes de los cambios         | antes_cambios.png   |
| Después de los cambios       | despues_cambios.png |
| Consola sin errores          | consola_ok.png      |
| Resultado de `npm run check` | check_ok.png        |
| Vista móvil                  | vista_movil.png     |

## 6. Recursos consultados

| Recurso consultado      | Qué aprendiste                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| MDN Web Docs            | Aprendí cómo funcionan las validaciones de formularios y las buenas prácticas en HTML y JavaScript. |
| Bootstrap Documentation | Aprendí a utilizar componentes responsivos y mejorar la accesibilidad de la interfaz.               |

## 7. Reflexión final

**1. ¿Qué fue lo más difícil de corregir?**

Lo más difícil fue ajustar las validaciones para que aceptaran únicamente datos correctos sin afectar el funcionamiento general del formulario.

**2. ¿Qué aprendiste sobre accesibilidad?**

Aprendí que una página debe ser fácil de usar para cualquier persona, utilizando colores adecuados, mensajes claros y un diseño adaptable a diferentes dispositivos.

**3. ¿Por qué no basta con que una página simplemente funcione?**

Porque además de funcionar correctamente, debe ser segura, fácil de entender, accesible y brindar una buena experiencia al usuario para evitar errores y facilitar su uso.

**4. ¿Qué mejora agregarías si tuvieras más tiempo?**

Implementaría una base de datos para almacenar la información de forma permanente, autenticación de usuarios y validaciones también en el servidor para aumentar la seguridad del sistema.
