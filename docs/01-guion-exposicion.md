## 1. Saludo e introduccion

- Nombre del estudiante: SALOMÉ BEDOYA ARENAS
- Nombre del proyecto: FERIA RURAL DIGITAL
- Duracion estimada de la exposicion: 8 a 10 minutos aprox

Frase de inicio sugerida:

> Buenos dias. Hoy voy a presentar mi proyecto web final, explicar su objetivo, demostrar su funcionamiento, justificar las decisiones tecnicas tomadas y proponer mejoras para una siguiente version.

## 2. Problema o necesidad

El proyecto Feria Rural Digital atiende la necesidad de registrar y organizar la información de personas interesadas en actividades comunitarias rurales como productos agrícolas, talleres y emprendimientos.

Muchas comunidades no tienen un sistema digital sencillo para llevar este tipo de registros, por lo que la información se pierde o se maneja de forma manual.

Beneficiarios:

Comunidades rurales
Organizadores de ferias o eventos
Estudiantes o emprendedores locales

Importancia:
Es importante porque permite centralizar la información, facilitar el seguimiento de visitantes y analizar intereses para mejorar la organización de actividades comunitarias.

## 3. Objetivo del proyecto

El objetivo de este proyecto es desarrollar una aplicación web funcional que permita registrar visitantes, almacenar datos en una base simulada, visualizar información en una tabla y dashboard, y proponer mejoras continuas del sistema para una futura evolución del proyecto.

## 4. Tecnologias utilizadas

Explica que herramientas usaste y para que.

| Tecnologia | Explicacion breve para la exposicion |
|---|---     |
| HTML       | Estructura principal de la página web, donde se organizan todas las secciones del proyecto|
| CSS        | Personaliza el diseño visual, colores, espacios y estilos del proyecto |
| JavaScript | Pemrite la lógica del sistema como validaciones, conexión con la API y actualización dinámica de la interfaz |
| Vite        | Herramienta que permite ejecutar el proyecto de forma rápida en un servidor local|
| JSON Server | Simula una base de datos donde se alamcenan visitantes, mejoras y pruebas |
| Bootstrap   | Facilita la creación de una interfaz responsive y organizada sin escribir el CSS desde cero |
| SweetAlert2 | Permite mostrar alertas modernas para confirmaciones, errores y mensajes de éxito |
| Chart.js    | Permite crear gráficos para visualzar los intereses de los visitantes en el dashboard|

## 5. Demostracion funcional

Durante la demostracion muestra:

1. La pagina principal.
2. El formulario de visitantes.
3. La validacion de un dato incorrecto.
4. El registro de un visitante correcto.
5. La tabla con datos guardados.
6. La API de JSON Server en `localhost:3001/visitantes`.
7. El dashboard mostrando:
    Total de visitantes
    Total de mejoras
    Total de pruebas
    Gráfico de intereses
8. La seccion de mejora continua con un registro nuevo


## 6. Pruebas realizadas

Explica al menos tres pruebas.

| Prueba | Que querias comprobar | Resultado |
|---|---|---|
| Envío de formulario vacío| Validar que el sistema detecte errores | El sistema muestra mensajes de validación correctamente |
| Registro de visitante válido| Verificar que los datos se guarden en HSON Server | El registro se almacena correctamente y aparece en la tabla |
| Eliminación de visitante| Comprobar confirmacipon y eliminación| El sistema pide confirmación y elimina el registro correctamente |

## 7. Errores corregidos

Menciona errores o ajustes realizados.

| Error o ajuste | Como lo corregiste | Evidencia |
|---|---|---|
| Campos sin validación visual| Se agregaron clases is-invalid y mensajes dinámaicos | Formulario mostrando errores en rojo |
| Datos no actualizados en la tabla| Se implementó recarga con cargarDatos() | Tabla actualizada después de guardar |
| Problemas de conexión con API| Se verificó que JSON Server esté en localhost:3001| Respuesta correcta en navegador|

## 8. Decisiones tecnicas

- Bootstrap: Se utilizó para facilitar el diseño responsive y ahorrar tiempo en estilos complejos.
- JSON Server: Se eligió para simular una base de datos sin necesidad de backend real, permitiendo practicar operaciones CRUD.
- SweetAlert2: Se usó para mejorar la experiencia del usuario con alertas más claras y modernas.
- Chart.js: Permite visualizar los datos de visitantes de forma gráfica para facilitar el análisis en la exposición.
- Vite: Se utilizó porque ofrece un entorno de desarrollo rápido y eficiente para proyectos modernos.

## 9. Plan de mejora continua

Agregar sistema de inicio de sesión
    Permitir usuarios autenticados.
    Importante para seguridad y control de acceso.
Exportar datos a Excel o CSV
    Facilitar el análisis externo de la información.
    Útil para reportes.
Migrar JSON Server a backend real (Firebase o Supabase)
    Permitir almacenamiento en la nube.
    Mejor escalabilidad y persistencia real de datos.

## 10. Cierre

Este proyecto me permitió comprender que una entrega final no depende solo de que el código funcione, sino también de probar, documentar, explicar y proponer mejoras. Esto refleja un proceso real de desarrollo de software donde no solo se construye, sino que también se valida y se mejora continuamente.
