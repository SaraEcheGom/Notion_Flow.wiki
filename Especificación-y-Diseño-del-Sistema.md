## **Story Mapping**

[Mapa](https://www.figma.com/board/MxfJiYUImtVD5JS5bno0Wi/User-Story-Mapping?node-id=0-1&t=6zNAu21J9c179cwO-1)

****Vista previa:****

<img src="https://github.com/user-attachments/assets/c473308c-7e26-4f5a-8adf-4dda902a9330" width="50%" alt="image" />

---
## **Requisitos funcionales**
### *RF-1. Autenticación y gestión de usuarios*
- RF-01: El sistema debe permitir el inicio de sesión mediante correo/usuario institucional y contraseña.
- RF-02: El sistema debe permitir la recuperación de contraseña a través de correo.
- RF-03: El sistema debe manejar roles: Estudiante, Profesor y Administrador.
- RF-04: El sistema debe aplicar control de acceso por rol (RBAC) para limitar acciones y acceso a información.
- RF-05: El sistema debe permitir al usuario actualizar su perfil (nombre, foto, grado/curso).

### *RF-2. Gestión de cursos, grupos y temas (Profesor)*
- RF-06: El profesor debe poder crear y administrar cursos/grupos.
- RF-07: El profesor debe poder publicar temas de clase con título, descripción y fecha.
- RF-08: El profesor debe poder adjuntar recursos a un tema (PDF, enlaces, imágenes).
- RF-09: El profesor debe poder editar o archivar temas previamente publicados.

### *RF-3. Visualización de contenidos (Estudiante)*
- RF-10: El estudiante debe poder ver los temas asociados a sus cursos/grupos.
- RF-11: El estudiante debe poder acceder a los recursos publicados por el profesor.
- RF-12: El estudiante debe poder marcar temas como pendiente, en progreso o completado.

### *RF-4. Quizzes y evaluaciones*
- RF-13: El profesor debe poder crear quizzes asociados a un tema con: duración, número de intentos y fecha de cierre.
- RF-14: El sistema debe soportar preguntas tipo: opción múltiple, verdadero/falso y respuesta corta.
- RF-15: El estudiante debe poder presentar quizzes desde la app móvil.
- RF-16: El sistema debe calificar automáticamente preguntas objetivas y registrar el puntaje.
- RF-17: El sistema debe mostrar retroalimentación al estudiante (puntaje y aciertos/errores).
- RF-18: El estudiante debe poder ver el historial de intentos (fecha, puntaje, número de intento).
- RF-19: El profesor debe poder consultar resultados por evaluación y por estudiante.

### *RF-5. Apuntes del estudiante*
- RF-20: El estudiante debe poder crear, editar y eliminar apuntes asociados a un tema.
- RF-21: El estudiante debe poder adjuntar archivos a apuntes (imágenes/PDF).

### *RF-6. Seguimiento y control del profesor*
- RF-22: El sistema debe ofrecer al profesor un dashboard del curso con: progreso por tema, promedio de quizzes y participación.
- RF-23: El profesor debe poder ver el detalle por estudiante: puntajes, intentos y progreso.
- RF-24: El profesor debe poder exportar reportes por curso (CSV/PDF).

### *RF-7. Administración del sistema*
- RF-25: El administrador debe poder crear, editar, desactivar o eliminar usuarios.
- RF-26: El administrador debe poder asignar roles y permisos.
- RF-27: El administrador debe poder crear y administrar cursos/grupos.
- RF-28: El administrador debe poder matricular o desmatricular estudiantes en cursos/grupos.
- RF-29: El administrador debe poder asignar profesores a cursos/grupos.
- RF-30: El administrador debe poder configurar parámetros del sistema: intentos máximos, políticas de IA.
- RF-31: El administrador debe poder consultar reportes globales por curso/grado.
- RF-32: El sistema debe permitir al administrador ver un registro de auditoría (quién hizo qué cambios y cuándo).

### *RF-8. Asistente de IA*
- RF-33: El estudiante debe poder chatear con la IA sobre un tema específico.
- RF-34: La IA debe responder usando contexto del tema y recursos.
- RF-35: La IA debe poder explicar conceptos, dar ejemplos y generar preguntas de práctica.
- RF-36: El sistema debe guardar el historial del chat.

### *RF-9. Gamificación (Insignias)*
- RF-37: El sistema debe otorgar automáticamente insignias a estudiantes cuando cumplan los criterios definidos.
- RF-38: El estudiante debe poder ver su lista de insignias obtenidas y las disponibles.
- RF-39: El profesor/admin debe poder consultar qué insignias ha obtenido un estudiante.
- RF-40: El profesor/admin debe poder habilitar o deshabilitar insignias por curso/grupo.

### *RF-10. Notificaciones*
- RF-41: El sistema debe enviar notificaciones cuando se publique un nuevo tema.
- RF-42: El sistema debe enviar notificaciones cuando se publique un nuevo quiz.
- RF-43: El sistema debe enviar notificaciones cuando se obtenga una insignia.


## **Diseño de Arquitectura**
### *Alcance*
El MVP consiste en una app móvil educativa para un colegio, donde:

Estudiante puede:
- Ver temas publicados por el profesor.
- Realizar quizzes (selección múltiple / V-F / preguntas abiertas(calificables por el profesor)).
- Crear y organizar apuntes por tema.
- Recibir apoyo mediante un chat con IA por tema.

Profesor puede:
- Crear cursos/grupos.
- Publicar temas y recursos.
- Crear quizzes por tema.
- Ver control y seguimiento (puntajes, intentos, progreso).

Administrador puede:
- Gestionar usuarios, cursos, roles y habilitación de módulos (IA, quizzes, etc.).

Fuera de alcance del MVP (para futuras versiones):
- Gamificación avanzada (más allá de insignias básicas).
- Videollamadas o clases en vivo.
- Integración con plataformas externas del colegio (LMS).
- Calificación automática de preguntas abiertas con IA.


### *Dimensiones estimadas del sistema*
#### *Usuarios esperados:*
- 300–1500 estudiantes
- 20–100 profesores
- 1–5 administradores

#### *Concurrencia estimada (pico):*
- 100–300 estudiantes conectados simultáneamente (quizzes en horario de clase)

#### *Carga estimada:*
- 10–40 solicitudes/segundo en uso normal
- 50–120 solicitudes/segundo en picos (inicio/cierre de quiz)
- IA: 1–5 solicitudes/segundo (depende del uso del chat)

#### *Almacenamiento (aprox. anual):*
- Quizzes/intentos: miles de registros.
- Adjuntos (PDF/imágenes): 10–100 GB (según cantidad de material).


### *Requisitos no funcionales*
#### *Seguridad y privacidad*
- RNF-01: Toda comunicación debe ir por HTTPS/TLS.
- RNF-02: Autenticación con tokens (JWT o equivalente) y control de acceso por rol (RBAC).
- RNF-03: Contraseñas almacenadas con hash seguro.
- RNF-04: Registrar auditoría para acciones críticas (crear/editar quiz, cambios de rol, publicación de temas).
- RNF-05: La IA no debe exponer información personal ni mezclar datos entre estudiantes.

#### *Rendimiento y disponibilidad*
- RNF-06: Operaciones comunes deben responder < 2s (95% de las veces).
- RNF-07: Quizzes deben soportar picos de 200+ estudiantes simultáneos por curso/grado.
- RNF-08: Disponibilidad objetivo: 99% en horario escolar.

#### *Usabilidad y accesibilidad*
- RNF-09: Flujo “hacer quiz” debe ser directo (máx. 3 pasos desde el tema).
- RNF-10: Accesibilidad básica: tamaños de letra, contraste y navegación clara.

#### *Mantenibilidad*
- RNF-11: Arquitectura modular por servicios/módulos (quizzes, apuntes, IA, etc.).
- RNF-12: Logging y manejo de errores estandarizado para facilitar soporte.





### *Modelado del dominio*
#### *Entidades principales*
- Usuario (id, nombre, email, rol, estado)
- Curso/Grupo (id, nombre, grado, año)
- Matrícula (id, idEstudiante, idCurso)
- Tema (id, idCurso, título, descripción, fechaPublicación)
- Recurso (id, idTema, tipo, url/archivo)
- Quiz (id, idTema, título, tiempo, intentosMax, estado)
- Pregunta (id, idQuiz, tipo, enunciado, opciones, respuestaCorrecta, explicación)
- IntentoQuiz (id, idQuiz, idEstudiante, inicio, fin, puntaje)
- Respuesta (id, idIntento, idPregunta, respuesta, correcta)
- Apunte (id, idEstudiante, idTema, título, contenido, fecha)
- AdjuntoApunte (id, idApunte, url, tipo)
- ChatIA (id, idEstudiante, idTema, fecha)
- MensajeIA (id, idChatIA, rolMensaje, contenido, timestamp)

#### *Relacionamiento*

- Curso 1—N Tema
- Tema 1—N Quiz 1—N Pregunta
- Estudiante N—N Curso (matrícula) 
- Estudiante 1—N IntentoQuiz 1—N Respuesta
- Estudiante 1—N Apunte 1—N AdjuntoApunte
- Estudiante 1—N ChatIA 1—N MensajeIA


### *Descripción de los componentes*
#### *Clientes*

- App móvil (Estudiante/Profesor)
  - Funciones: ver temas, hacer quizzes, apuntes, chat IA, notificaciones.
  - Tecnología sugerida: .NET MAUI

- Panel web (Profesor/Admin)
  - Funciones: crear temas/quizzes, ver reportes, gestión básica.
  - Tecnología sugerida: ASP.NET Core (.NET)

#### *Backend (servicios/módulos)*

- API Backend (Gateway)
  - Expone endpoints y enruta a módulos (REST).
  - Tech sugerida: ASP.NET Core Web API (.NET) 

- Auth/RBAC
  - Login, tokens, permisos por rol.
  - Tech sugerida: 
   - ASP.NET Identity + JWT (.NET)
   - Firebase Authentication 

- Servicio Académico
  - Cursos, matrículas, temas, recursos.
  - Tech sugerida: 
   - NET (ASP.NET Core)
   - Entity Framework Core + PostgreSQL

- Servicio de Quizzes
  - Creación de quizzes, banco de preguntas, intentos, calificación automática (selección múltiple/VF).
  - Tech sugerida: 
   - .NET (ASP.NET Core)
   - Entity Framework Core

- Servicio de Apuntes
  - CRUD de apuntes, adjuntos, búsqueda.
  - Tech sugerida: 
   - .NET (ASP.NET Core)
   - Firebase Storage

- Servicio IA 
  - Construye contexto (tema + recursos autorizados) y consulta el modelo.
  - Aplica reglas: modo evaluación, límites de uso, filtros.
  - Tech sugerida: 
   - .NET
   - Integración con proveedor IA externo

- Servicio de Analítica
  - Progreso por tema, desempeño, reportes exportables.
  - Tech sugerida: 
   - .NET (ASP.NET Core)
   - PostgreSQL


- Servicio de Notificaciones
  - Maneja push y bandeja interna.
  - Tech sugerida: 
   - .NET (ASP.NET Core)
   - Firebase Cloud Messaging (FCM)

#### *Infraestructura*

- Base de datos relacional: PostgreSQL.
- Almacenamiento de archivos: Firebase Storage 
- Notificaciones PUSH: Firebase Messaging
- Proveedor IA: API externa


### *Diagrama de componentes del sistema*

<img width="1398" height="506" alt="imagen_2026-02-09_135826850" src="https://github.com/user-attachments/assets/d85ea711-4162-4d2b-a079-d492d804280d" />

## **Diseño de Interfaces**
[MockUp](https://www.figma.com/design/bN4ODPPfAi0rlXCKWmsyS3/Notequest2.0?node-id=0-1&t=yaAIfiPD6axZaVWg-1)

**Vista previa:**

<img src="https://github.com/user-attachments/assets/d806e20a-3a90-4f03-9e54-6e2e284b2ad2" width="50%" alt="image" />
<img src="https://github.com/user-attachments/assets/5a9e3dfa-bbf7-4976-a1c1-41265573cbc2" width="50%" alt="image" />

---
## **BackLog**
[Proyecto](https://github.com/users/SaraEcheGom/projects/5/views/1)

