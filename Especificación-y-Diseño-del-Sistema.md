## **Story Mapping**
---
## **Requisitos funcionales**
### *RF-01. Autenticación y gestión de usuarios*
- RF-01: El sistema debe permitir el inicio de sesión mediante correo/usuario institucional y contraseña.
- RF-02: El sistema debe permitir la recuperación de contraseña a través de correo.
- RF-03: El sistema debe manejar roles: Estudiante, Profesor y Administrador.
- RF-04: El sistema debe aplicar control de acceso por rol (RBAC) para limitar acciones y acceso a información.
- RF-05: El sistema debe permitir al usuario actualizar su perfil (nombre, foto, grado/curso).

### *RF-02. Gestión de cursos, grupos y temas (Profesor)*
- RF-06: El profesor debe poder crear y administrar cursos/grupos.
- RF-07: El profesor debe poder publicar temas de clase con título, descripción y fecha.
- RF-08: El profesor debe poder adjuntar recursos a un tema (PDF, enlaces, imágenes).
- RF-09: El profesor debe poder editar o archivar temas previamente publicados.

### *RF-03. Visualización de contenidos (Estudiante)*
- RF-10: El estudiante debe poder ver los temas asociados a sus cursos/grupos.
- RF-11: El estudiante debe poder acceder a los recursos publicados por el profesor.
- RF-12: El estudiante debe poder marcar temas como pendiente, en progreso o completado.

### *RF-04. Quizzes y evaluaciones*
- RF-13: El profesor debe poder crear quizzes asociados a un tema con: duración, número de intentos y fecha de cierre.
- RF-14: El sistema debe soportar preguntas tipo: opción múltiple, verdadero/falso y respuesta corta.
- RF-15: El estudiante debe poder presentar quizzes desde la app móvil.
- RF-16: El sistema debe calificar automáticamente preguntas objetivas y registrar el puntaje.
- RF-17: El sistema debe mostrar retroalimentación al estudiante (puntaje y aciertos/errores).
- RF-18: El estudiante debe poder ver el historial de intentos (fecha, puntaje, número de intento).
- RF-19: El profesor debe poder consultar resultados por evaluación y por estudiante.

### *RF-05. Apuntes del estudiante*
- RF-20: El estudiante debe poder crear, editar y eliminar apuntes asociados a un tema.
- RF-21: El estudiante debe poder adjuntar archivos a apuntes (imágenes/PDF).

### *RF-06. Seguimiento y control del profesor*
- RF-22: El sistema debe ofrecer al profesor un dashboard del curso con: progreso por tema, promedio de quizzes y participación.
- RF-23: El profesor debe poder ver el detalle por estudiante: puntajes, intentos y progreso.
- RF-24: El profesor debe poder exportar reportes por curso (CSV/PDF).

### *RF-07. Administración del sistema*
- RF-25: El administrador debe poder crear, editar, desactivar o eliminar usuarios.
- RF-26: El administrador debe poder asignar roles y permisos.
- RF-27: El administrador debe poder crear y administrar cursos/grupos.
- RF-28: El administrador debe poder matricular o desmatricular estudiantes en cursos/grupos.
- RF-29: El administrador debe poder asignar profesores a cursos/grupos.
- RF-30: El administrador debe poder configurar parámetros del sistema: intentos máximos, políticas de IA.
- RF-31: El administrador debe poder consultar reportes globales por curso/grado.
- RF-32: El sistema debe permitir al administrador ver un registro de auditoría (quién hizo qué cambios y cuándo).


### *RF-08. Asistente de IA*
- RF-33: El estudiante debe poder chatear con la IA sobre un tema específico.
- RF-34: La IA debe responder usando contexto del tema y recursos.
- RF-35: La IA debe poder explicar conceptos, dar ejemplos y generar preguntas de práctica.
- RF-36: El sistema debe guardar el historial del chat.

### *RF-09. Notificaciones*
- RF-37: El sistema debe enviar notificaciones cuando se publique un nuevo tema.
- RF-38: El sistema debe enviar notificaciones cuando se publique una nueva evaluación.

## **Diseño de Arquitectura**
---
## **Diseño de Interfaces**
---
## **BackLog**
[Proyecto](https://github.com/users/SaraEcheGom/projects/5/views/1)

