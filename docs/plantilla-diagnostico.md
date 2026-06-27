# Plantilla de diagnóstico inicial

## 1. Datos del estudiante

* **Nombre:** Juan David Rodriguez Garcia
* **Grupo:** ______________________
* **Fecha:** 27 de junio de 2026
* **Modalidad:** Individual

## 2. Primera revisión del sitio

### Usabilidad

**1. ¿Qué parte de la página te parece confusa?**
La sección del formulario puede mejorar la organización de algunos campos para que el usuario los identifique más fácilmente.

**2. ¿Qué botón o texto debería ser más claro?**
El botón "Click aquí" debería tener un nombre que indique claramente la acción que realiza.

**3. ¿El formulario se entiende fácilmente? Explica.**
Sí, en general es fácil de entender, aunque algunos mensajes y etiquetas podrían ser más descriptivos para facilitar el registro.

### Accesibilidad

**1. ¿Las imágenes tienen texto alternativo?**
Sí, las imágenes cuentan con el atributo `alt`.

**2. ¿Los campos del formulario tienen etiquetas claras?**
Sí, cada campo posee una etiqueta que indica la información solicitada.

**3. ¿El contraste de los textos permite leer sin dificultad?**
Sí, aunque se puede mejorar en algunos elementos para facilitar la lectura.

**4. ¿Los mensajes de error son claros?**
Sí, pero algunos fueron mejorados para indicar con mayor precisión cómo corregir el error.

### Diseño y estructura

**1. ¿La página está organizada por secciones claras?**
Sí, utiliza una estructura organizada con encabezado, contenido principal y pie de página.

**2. ¿Se ve bien en celular?**
Sí, el diseño es adaptable y mantiene una buena presentación en dispositivos móviles.

**3. ¿Hay elementos visuales desordenados?**
No, la distribución es ordenada y mantiene una apariencia uniforme.

### JavaScript y consola

**1. ¿Qué ocurre cuando haces clic en el botón `Click aquí`?**
Inicialmente generaba un comportamiento incorrecto debido a un error en el código JavaScript.

**2. ¿Aparece algún error en la consola?**
Sí, al inicio aparecía un error relacionado con la función del botón, el cual fue corregido.

**3. ¿Qué archivo crees que debes revisar para corregirlo?**
El archivo `js/app.js`.

## 3. Capturas iniciales

Agrega aquí los nombres de tus capturas guardadas en `evidencias/`.

* **Captura 1:** proyecto_vscode.png
* **Captura 2:** formulario_inicial.png
* **Captura 3:** consola_error.png

## 4. Problemas encontrados

| Numero | Problema encontrado                                                                | Archivo relacionado | Prioridad |
| ------ | ---------------------------------------------------------------------------------- | ------------------- | --------- |
| 1      | El botón "Click aquí" producía un error en JavaScript.                             | `js/app.js`         | Alta      |
| 2      | Algunos mensajes de error eran poco descriptivos.                                  | `js/app.js`         | Media     |
| 3      | El contraste de algunos textos podía mejorarse.                                    | `css/styles.css`    | Media     |
| 4      | El formulario necesitaba una mejor adaptación para dispositivos móviles.           | `css/styles.css`    | Baja      |
| 5      | El formulario aceptaba algunos datos inválidos antes de reforzar las validaciones. | `js/app.js`         | Alta      |
