README de entrega final
1. Nombre del proyecto

Feria Rural Digital

2. Descripción general

El proyecto Feria Rural Digital es una aplicación web que permite registrar visitantes interesados en actividades rurales como productos agrícolas, talleres comunitarios y emprendimientos. Los datos se almacenan en una base simulada con JSON Server y se visualizan en una tabla dinámica y un dashboard con métricas y gráficos. Además, incluye un sistema de validación de formularios y una sección de mejora continua para proponer futuras mejoras del sistema.

3. Objetivo del proyecto

El objetivo del proyecto es desarrollar una aplicación web funcional que permita registrar, almacenar y analizar información de visitantes de forma organizada, utilizando tecnologías modernas del desarrollo frontend y simulación de backend.

4. Tecnologías utilizadas
Tecnología	Para qué se usó en el proyecto
HTML	Estructura principal de la página web
CSS	Estilos visuales y diseño del proyecto
JavaScript	Lógica del sistema, validaciones y conexión con la API
Vite	Entorno de desarrollo rápido para ejecutar el proyecto
JSON Server	Simulación de base de datos para almacenar información
Bootstrap	Diseño responsive y componentes visuales
SweetAlert2	Alertas modernas para confirmaciones y errores
Chart.js	Creación de gráficos para el dashboard
5. Instrucciones de instalación
npm install
6. Instrucciones de ejecución
npm run start
7. Funcionalidades principales
Registro de visitantes mediante formulario validado.
Almacenamiento de datos en JSON Server como base simulada.
Visualización de visitantes en una tabla dinámica.
Dashboard con métricas y gráficos de intereses.
Sistema de eliminación de registros con confirmación.
Módulo de mejora continua para proponer mejoras futuras.
8. Pruebas realizadas
Prueba	Resultado	Evidencia
Registro de visitante válido	Se guarda correctamente en JSON Server y aparece en la tabla	Captura de tabla y API
Validación de formulario vacío	Muestra mensajes de error en campos obligatorios	Captura formulario con errores
Eliminación de registro	El sistema elimina el dato con confirmación	Captura de alerta y tabla actualizada
9. Errores corregidos
Error encontrado	Archivo modificado	Corrección aplicada
Validación incorrecta en formulario	validaciones.js	Se corrigió el manejo de errores en campos del formulario
Problemas al actualizar datos en tabla	app.js	Se agregó recarga de datos después de guardar o eliminar
Gráfico sin datos causaba error	dashboard.js	Se agregó validación para evitar render sin información
10. Decisiones técnicas importantes
Uso de JSON Server para simular una base de datos y practicar operaciones CRUD sin backend real.
Separación del código en módulos (API, UI, validaciones y dashboard) para mejorar organización y mantenimiento.
Uso de Bootstrap y Chart.js para mejorar la presentación visual y facilitar la creación de componentes y gráficos.
11. Mejora continua
Implementar sistema de inicio de sesión para controlar acceso de usuarios.
Migrar JSON Server a una base de datos en la nube como Firebase o Supabase.
Agregar filtros de búsqueda y exportación de datos a Excel o CSV.
12. Conclusiones de aprendizaje

Este proyecto me permitió comprender la importancia de estructurar correctamente una aplicación web, validar datos, organizar el código en módulos y trabajar con herramientas que simulan entornos reales de desarrollo. También aprendí que un proyecto no solo debe funcionar, sino que debe ser probado, documentado y explicado claramente para una presentación técnica.