# 07 - Preguntas para defensa del proyecto

Prepara respuestas claras para estas preguntas. Te ayudaran a defender tu proyecto durante la exposicion.

1. ¿Qué problema resuelve tu proyecto?

Resuelve la necesidad de registrar, organizar y analizar información de visitantes interesados en actividades rurales de forma digital y centralizada.

2. ¿Para qué tipo de usuarios fue pensado?

Fue pensado para comunidades rurales, organizadores de ferias, instituciones educativas y personas interesadas en actividades comunitarias.

3. ¿Cuál es la funcionalidad más importante?

El registro de visitantes, ya que permite capturar información, almacenarla en JSON Server y visualizarla en una tabla y dashboard.

4. ¿Por qué usaste Vite?

Porque permite ejecutar el proyecto de forma rápida, moderna y eficiente, con recarga automática durante el desarrollo.

5. ¿Por qué usaste JSON Server?

Porque simula una base de datos real sin necesidad de backend, permitiendo practicar operaciones CRUD como en aplicaciones reales.

6. ¿Por qué usaste Bootstrap?

Porque facilita la creación de interfaces responsivas y profesionales sin necesidad de escribir todo el CSS manualmente.

7. ¿Cómo validas los datos del formulario?

Mediante JavaScript en validaciones.js, verificando campos vacíos, correos válidos, longitud mínima y mostrando mensajes de error dinámicos.

8. ¿Cómo sabes que los datos se guardan correctamente?

Porque se almacenan en JSON Server y se pueden consultar en http://localhost:3001/visitantes, además de aparecer en la tabla del sistema.

9. ¿Qué evidencias demuestran que probaste el proyecto?

Capturas del formulario, tabla con datos, dashboard funcionando, API de JSON Server y pruebas de validación.

10. ¿Qué error fue el más difícil de corregir?

La sincronización entre el frontend y JSON Server al actualizar datos en tiempo real después de crear o eliminar registros.

11. ¿Qué decisión técnica consideras más importante?

La separación del código en módulos (API, UI, validaciones, dashboard), porque mejora la organización y mantenimiento del proyecto.

12. ¿Cómo organizaste los archivos del proyecto?

Separando responsabilidades:

api.js → comunicación con datos
ui.js → interfaz visual
dashboard.js → métricas y gráficos
validaciones.js → reglas del formulario
13. ¿Cómo mejorarías la accesibilidad del sitio?

Agregando mejor navegación por teclado, etiquetas ARIA más completas, contraste de colores optimizado y soporte para lectores de pantalla.

14. ¿Qué harías si tuvieras que convertir este proyecto en una aplicación real?

Implementaría un backend real con autenticación, base de datos en la nube (Firebase o Supabase) y seguridad para usuarios.

15. ¿Qué aprendiste sobre mejora continua?

Que un proyecto nunca está terminado, siempre puede evolucionar con nuevas funciones, optimizaciones y mejores experiencias para el usuario.