# 02 - Decisiones tecnicas del proyecto

Argumentar una decision tecnica significa explicar por que elegiste una herramienta, estructura o solucion. No escribas solo que usaste algo; explica por que fue util.

## Tabla de decisiones

| Decisión técnica                 | Por qué la tome                                                                                          | Beneficio para el proyecto                                                       | Evidencia o archivo relacionado                      |
| -------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Usar Vite                        | Porque permite ejecutar el proyecto de forma rápida en un servidor local moderno con recarga automática. | Facilita el desarrollo, pruebas en tiempo real y mejora la velocidad de trabajo. | `package.json`, ejecución con `npm run start`        |
| Usar JSON Server                 | Porque simula una base de datos sin necesidad de backend real.                                           | Permite guardar, consultar y eliminar datos como en una API real.                | `db.json`, `api.js`                                  |
| Usar Bootstrap                   | Porque permite crear una interfaz responsive sin escribir todo el CSS desde cero.                        | Mejora la apariencia visual y adaptabilidad en celular y PC.                     | `index.html`, clases Bootstrap                       |
| Usar Bootstrap Icons             | Porque ofrece iconos listos para usar sin descargar imágenes externas.                                   | Mejora la experiencia visual y hace la interfaz más intuitiva.                   | `<i class="bi bi-...">` en HTML                      |
| Usar SweetAlert2                 | Porque permite mostrar alertas modernas en lugar de alertas básicas del navegador.                       | Mejora la experiencia del usuario en validaciones, errores y confirmaciones.     | `app.js` (Swal.fire)                                 |
| Usar Chart.js                    | Porque facilita la creación de gráficos dinámicos con datos del sistema.                                 | Permite visualizar estadísticas de visitantes de forma clara.                    | `dashboard.js`                                       |
| Separar archivos JavaScript      | Porque ayuda a organizar el código por responsabilidades.                                                | Facilita mantenimiento, lectura y escalabilidad del proyecto.                    | `api.js`, `ui.js`, `dashboard.js`, `validaciones.js` |
| Crear validaciones en formulario | Porque es necesario asegurar que los datos ingresados sean correctos.                                    | Evita errores, mejora la calidad de datos y guía al usuario.                     | `validaciones.js`                                    |
| Crear carpeta de evidencias      | Porque se requiere documentar pruebas del funcionamiento del sistema.                                    | Permite demostrar el trabajo realizado en la entrega final.                      | Carpeta `evidencias/`                                |
| Crear plan de mejora continua    | Porque un proyecto real siempre puede evolucionar.                                                       | Permite proponer mejoras futuras y demostrar pensamiento crítico.                | `03-plan-mejora-continua.md`                         |

## Preguntas de apoyo

1. Que problema resolvio esta decision?
    Cada decisión resolvió problemas específicos como:
        Evitar desarrollar todo desde cero (Bootstrap, Chart.js).
        Simular backend sin servidor real (JSON Server).
        Mejorar la interacción del usuario (SweetAlert2).
        Organizar el proyecto para evitar caos de código (modularización).

2. Como mejoro la experiencia del usuario?
    Validaciones evitan errores al llenar formularios.
    Alertas más claras con SweetAlert2.
    Diseño responsive con Bootstrap.
    Visualización de datos con gráficos.

3. Como facilito la organizacion del codigo?
    Separar el código en archivos como:
        api.js (conexión con backend)
        ui.js (interfaz)
        dashboard.js (estadísticas)
        validaciones.js (reglas del formulario)
    permitió que cada archivo tenga una única responsabilidad.

4. Como ayudo a probar o presentar el proyecto?
    JSON Server permite demostrar datos reales.
    Chart.js muestra resultados visuales para exposición.
    Evidencias permiten comprobar funcionamiento.
    SweetAlert2 facilita demostrar acciones exitosas o errores.

5. Que pasaria si no hubieras tomado esa decision?
    El código estaría desordenado y difícil de mantener.
    No habría validación de datos (errores del usuario).
    No habría forma de simular base de datos.
    La interfaz sería menos atractiva y difícil de entender.
    La exposición no tendría evidencias claras ni datos visuales.