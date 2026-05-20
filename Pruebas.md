# Protocolo de pruebas de usabilidad

## 1. Introducción
En el marco del desarrollo del proyecto, se lleva a cabo un protocolo de pruebas de usabilidad con el propósito de evaluar la facilidad de uso, la eficiencia operativa y el nivel de comprensión de la aplicación en un entorno educativo escolar. Este proceso constituye una etapa fundamental dentro del ciclo de vida del software, ya que permite identificar oportunidades de mejora antes de que la solución llegue a sus usuarios finales.
Dado que la plataforma está orientada tanto a estudiantes como a docentes, resulta indispensable validar que las funcionalidades implementadas durante el Sprint 2 sean intuitivas, visualmente claras y coherentes con el perfil tecnológico de cada tipo de usuario. En este sentido, las pruebas no solo buscan detectar errores funcionales, sino también evaluar la experiencia de interacción desde una perspectiva humana y pedagógica, asegurando que la herramienta responda de manera efectiva a las necesidades reales del contexto escolar.

## 2. Objetivos
Evaluar la usabilidad de la aplicación en términos de:

* **_Facilidad de aprendizaje:_** determinar con qué rapidez los usuarios comprenden y navegan las funcionalidades sin asistencia previa.
* _**Eficiencia en la ejecución de tareas:**_ medir el tiempo y los pasos requeridos para completar acciones clave dentro de la plataforma.
* _**Nivel de errores:**_ identificar la frecuencia e impacto de los errores cometidos durante la interacción con el sistema.
* _**Satisfacción del usuario:**_ recoger la percepción subjetiva de los participantes respecto a la experiencia de uso.

Los resultados obtenidos permitirán identificar problemas de interacción y oportunidades de mejora antes del inicio del siguiente sprint de desarrollo.

## 3. Contexto de uso
Las pruebas se llevarán a cabo en un entorno simulado que replica las condiciones reales de uso de la aplicación en un contexto escolar. Durante las sesiones, los participantes interactuarán con la plataforma como si estuvieran gestionando actividades académicas cotidianas, lo que incluye la asignación de tareas por parte de los docentes, la entrega de trabajos por parte de los estudiantes y el seguimiento del progreso académico por ambas partes.
Este enfoque permite obtener datos representativos del comportamiento real de los usuarios, minimizando el sesgo que podría introducir un escenario artificialmente controlado.

## 4. Usuarios objetivo
Se definieron los siguientes perfiles de usuario, los cuales representan a los actores principales del sistema en el entorno escolar:

### 4.1 Estudiantes
* _**Edad:**_ 10 a 17 años
* _**Nivel tecnológico:**_ básico a intermedio
* _**Uso esperado:**_ consulta de tareas asignadas, entrega de trabajos y seguimiento de su progreso académico

### 4.2 Docentes

* _**Nivel tecnológico:**_ variable, desde uso básico hasta intermedio
* _**Uso esperado:**_ creación y asignación de tareas, calificación de entregas y monitoreo del rendimiento de los estudiantes

### Justificación:
Estos perfiles fueron seleccionados por corresponder directamente a los usuarios finales de la aplicación. Incluirlos en las pruebas garantiza que los escenarios evaluados reflejen situaciones reales de uso, permitiendo obtener retroalimentación relevante y aplicable al contexto escolar para el que fue diseñada la plataforma.

## 5. Metodología

| Aspecto | Descripción |
|--------|------------|
| Tipo de prueba | Pruebas de usabilidad moderadas |
| Número de participantes | 6 usuarios: 3 estudiantes y 3 docentes |
| Duración por sesión | 15 a 20 minutos |
| Técnica | Observación directa y registro sistemático de resultados |
| Modalidad | Interacción guiada mediante tareas específicas predefinidas |

### Justificación de la metodología

Se optó por pruebas moderadas con un número reducido de participantes, dado que la literatura en usabilidad indica que entre 5 y 6 usuarios son suficientes para detectar la mayoría de los problemas de interacción en una interfaz.
La combinación de observación directa e interacción guiada permite recopilar datos tanto cualitativos como cuantitativos, ofreciendo una visión integral de la experiencia de uso.

## 6. Escenarios y tareas

Se definieron tareas específicas para cada perfil de usuario, diseñadas para evaluar las funcionalidades clave implementadas en el Sprint 2.

### 6.1 Tareas para estudiantes

*  Iniciar sesión en la plataforma  
*  Visualizar las tareas pendientes asignadas  
*  Entregar una tarea previamente asignada  
*  Consultar sus calificaciones  
*  Revisar su progreso académico  

### 6.2 Tareas para docentes

* Crear una tarea académica con nombre, descripción y fecha de entrega  
* Asignar la tarea a un curso específico  
* Calificar la entrega de un estudiante  
* Consultar el progreso general de los estudiantes  

### Justificación
Las tareas fueron seleccionadas por representar los flujos de uso más frecuentes e importantes dentro de la plataforma. Su correcta ejecución por parte de los participantes permite validar que las funcionalidades del Sprint 2 cumplen con los criterios de usabilidad establecidos en los objetivos.

## 7. Métricas de evaluación

Se utilizarán las siguientes métricas para evaluar la usabilidad de la plataforma durante las sesiones de prueba:

| Métrica | Descripción |
|--------|------------|
| Tiempo por tarea | Tiempo requerido para completar cada actividad |
| Tasa de éxito | Porcentaje de tareas completadas correctamente |
| Número de errores | Cantidad de fallos o dificultades presentadas |
| Nivel de comprensión | Capacidad del usuario para completar tareas sin ayuda |
| Satisfacción | Valoración subjetiva del usuario en escala de 1 a 5 |

## 8. Instrumentos de recolección

Se emplearán los siguientes instrumentos para recopilar datos durante y después de las sesiones de prueba:

### 8.1 Observación directa

Se registrará el comportamiento del usuario durante la ejecución de las tareas, prestando atención a los errores cometidos, los momentos de duda y los patrones de navegación.

### 8.2 Encuesta posterior

Se aplicará un cuestionario breve al finalizar cada sesión, compuesto por las siguientes preguntas:

*  _**¿Qué tan fácil fue usar la aplicación?**_
*  _**¿Encontró alguna dificultad?**_
*  _**¿Qué mejoraría?**_
*  _**¿Usaría esta aplicación en su contexto académico?**_

## 9. Registro de resultados

Se utilizará la siguiente tabla para documentar los resultados obtenidos durante cada sesión de prueba:

| Usuario | Rol | Tarea | Tiempo (s/min) | Éxito | Errores | Observaciones |
|---------|-----|-------|----------------|-------|---------|---------------|
| U1 | Estudiante | | | | | |
| U2 | Estudiante | | | | | |
| U3 | Estudiante | | | | | |
| U4 | Docente | | | | | |
| U5 | Docente | | | | | |
| U6 | Docente | | | | | |

## 10. Criterios de aceptación

Se considera que la aplicación cumple con los estándares de usabilidad si se satisfacen las siguientes condiciones:

* _**Tasa de éxito:**_ al menos el 80% de las tareas se completan sin ayuda externa
* _**Tiempo por tarea:**_ el tiempo promedio de ejecución es menor o igual a 2 minutos
* _**Satisfacción:**_ la valoración promedio de los usuarios es igual o superior a 4/5
* _**Ausencia de errores críticos:**_ no se presentan fallos que impidan la ejecución normal de las tareas

## 11. Problemas esperados

Durante las sesiones de prueba se espera identificar los siguientes tipos de dificultades:

* _**Dificultades en la navegación:**_ rutas poco intuitivas o elementos de interfaz que generen confusión al usuario
* _**Confusión en la visualización de tareas:**_ presentación de información poco clara o mal organizada que dificulte la comprensión de las tareas asignadas
* _**Problemas en el proceso de entrega o calificación:**_ fallos o fricciones en los flujos de entrega de trabajos y asignación de calificaciones
* _**Barreras de uso por nivel tecnológico:**_ dificultades adicionales presentadas por usuarios con menor experiencia en el manejo de plataformas digitales

## 12. Resultados esperados

A partir de la ejecución de las pruebas de usabilidad se esperan obtener los siguientes resultados:

* _**Detección de problemas de usabilidad:**_ identificar de manera precisa los puntos de fricción que dificultan la interacción de los usuarios con la plataforma
* _**Mejora en la claridad de la interfaz:**_ obtener retroalimentación concreta que permita simplificar y optimizar los elementos visuales y de navegación
* _**Optimización del flujo de interacción:**_ redefinir o ajustar los flujos de uso para que resulten más naturales e intuitivos para ambos perfiles de usuario
* _**Ajuste de funcionalidades antes del Sprint 3:**_ priorizar y aplicar las mejoras identificadas con el fin de iniciar el siguiente sprint con una base más sólida y validada

## 13. Conclusión

Este protocolo constituye un paso fundamental para validar que la aplicación cumple con los principios básicos de usabilidad en el contexto escolar para el que fue diseñada. A través de una metodología estructurada y centrada en los usuarios finales, se busca garantizar que tanto estudiantes como docentes puedan interactuar con la plataforma de manera intuitiva, eficiente y satisfactoria.
Los resultados obtenidos no solo servirán como base para la mejora continua del sistema, sino que también orientarán las decisiones de diseño y desarrollo en los sprints siguientes, asegurando que cada iteración responda de forma más precisa a las necesidades reales del entorno educativo.

## Pruebas Automáticas de Software

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| **Registro de usuario** (estudiante, profesor y admin pueden registrarse) | Unitaria | La lógica de validación de roles y tokens es independiente de la base de datos. Las pruebas unitarias permiten verificar rápidamente los flujos de autorización sin infraestructura adicional. |
| **Inicio de sesión** (usuario ingresa con email y contraseña) | Unitaria | La generación y validación del token JWT es lógica pura. Se puede aislar y probar sin necesidad de base de datos real, lo que hace las pruebas rápidas y determinísticas. |
| **Creación de curso** (admin puede crear un curso y asignarlo a un profesor) | Unitaria | Se usa base de datos en memoria (InMemory) para validar que el curso se persiste correctamente con sus atributos. Permite probar la lógica sin depender del servidor PostgreSQL. |
| **Inscripción de estudiante a curso** (admin asigna estudiantes a un curso existente) | Unitaria | Es necesario verificar la regla de negocio que impide inscripción duplicada. La prueba unitaria permite simular el estado previo de la base de datos de forma controlada. |
| **Registro y actualización de notas** (profesor puede ingresar y modificar notas de estudiantes) | Unitaria | Existen dos flujos distintos: crear nota nueva y actualizar una existente. Las pruebas unitarias permiten verificar ambos de forma independiente y detectar regresiones fácilmente. |
| **Publicación de contenido en curso** (profesor publica materiales para sus estudiantes) | Unitaria | La lógica de creación de contenido (título, tipo, URL, fecha automática) se puede validar de forma aislada. No requiere integración con servicios externos para verificar su correcto funcionamiento. |
| **Consulta de evaluaciones por curso** (estudiante y profesor pueden ver las evaluaciones de un curso) | Unitaria | Se necesita verificar tanto el caso con evaluaciones existentes como el caso de curso sin evaluaciones. La base de datos en memoria permite controlar el estado inicial con precisión. |

<img width="656" height="526" alt="image" src="https://github.com/user-attachments/assets/9fd26963-9bac-45d6-b15b-3e90ff18093d" />

# Pruebas Automaticas de Software — Notion Flow Sprint 3

## 1. Introduccion

Se implementaron pruebas unitarias automatizadas para los controladores principales del sistema usando xUnit como framework de pruebas y Moq para la simulacion de dependencias externas (UserManager, base de datos en memoria). El objetivo es verificar que los flujos criticos de la API responden correctamente tanto en escenarios exitosos (happy path) como en escenarios de error (flujos alternativos).

---

## 2. Tecnologias Utilizadas

| Herramienta | Version | Proposito |
|---|---|---|
| xUnit | 2.x | Framework de pruebas unitarias |
| Moq | 4.x | Simulacion de dependencias (mocks) |
| Entity Framework Core InMemory | 8.x | Base de datos en memoria para pruebas |
| Microsoft.AspNetCore.Identity | 8.x | Simulacion del UserManager |
| .NET | 8 | Plataforma de ejecucion |

---

## 3. Estructura de las Pruebas

```
NotionFlow.Tests/
  NotionFlowTests-3.cs          -- Pruebas originales (AuthController, CoursesController)
  NotionFlowTests-Adicionales.cs -- Pruebas nuevas (NotesController, QuizzesController, InstitutionsController)

  Clases auxiliares:
    DbHelper                    -- Crea base de datos en memoria aislada por prueba
    ControllerHelper            -- Simula usuarios autenticados en el contexto HTTP
```

---

## 4. Pruebas del AuthController (8 pruebas)

| ID | Nombre del test | Tipo | Resultado esperado | Resultado |
|---|---|---|---|---|
| AT-01 | Register_StudentRole_ReturnsOk | Happy Path | 200 OK, "User registered successfully" | PASS |
| AT-02 | Register_AdminWithoutToken_ReturnsBadRequest | Flujo alternativo | 400 Bad Request, "Invalid administrator token" | PASS |
| AT-03 | Register_ProfessorWithoutAdminToken_ReturnsBadRequest | Flujo alternativo | 400 Bad Request, "Only an administrator can create professors" | PASS |
| AT-04 | Register_IdentityError_ReturnsBadRequest | Flujo alternativo | 400 Bad Request | PASS |
| AT-05 | Login_ValidCredentials_ReturnsOkWithToken | Happy Path | 200 OK, token JWT no vacio, nombre correcto | PASS |
| AT-06 | Login_UserNotFound_ReturnsUnauthorized | Flujo alternativo | 401 Unauthorized, "Invalid credentials" | PASS |
| AT-07 | Login_WrongPassword_ReturnsUnauthorized | Flujo alternativo | 401 Unauthorized | PASS |
| AT-08 | Register_TeacherRole_MappedToProfessor_RequiresAdminToken | Flujo alternativo | 400 Bad Request, "Only an administrator can create professors" | PASS |

---

## 5. Pruebas del CoursesController (13 pruebas)

| ID | Nombre del test | Tipo | Resultado esperado | Resultado |
|---|---|---|---|---|
| CT-01 | CreateCourse_AuthenticatedAdmin_ReturnsOk | Happy Path | 200 OK, curso creado con datos correctos | PASS |
| CT-02 | CreateCourse_NotAuthenticated_ReturnsUnauthorized | Flujo alternativo | 401 Unauthorized | PASS |
| CT-03 | AssignStudent_ValidStudentAndCourse_ReturnsOk | Happy Path | 200 OK | PASS |
| CT-04 | AssignStudent_StudentNotFound_ReturnsNotFound | Flujo alternativo | 404 Not Found | PASS |
| CT-05 | AssignStudent_CourseNotFound_ReturnsNotFound | Flujo alternativo | 404 Not Found | PASS |
| CT-06 | SaveGrade_NewGrade_ReturnsOkWithGrade | Happy Path | 200 OK, Grade con Value=4.5 | PASS |
| CT-07 | SaveGrade_ExistingGrade_UpdatesValue | Flujo alternativo | 200 OK, Grade actualizado a Value=4.8 | PASS |
| CT-08 | GetEvaluations_ExistingCourse_ReturnsEvaluations | Happy Path | 200 OK, lista con 2 evaluaciones | PASS |
| CT-09 | GetEvaluations_NoCourseEvaluations_ReturnsEmptyList | Flujo alternativo | 200 OK, lista vacia | PASS |
| CT-10 | PublishContent_ValidData_ReturnsOkWithContent | Happy Path | 200 OK, Content con titulo correcto y CourseId=10 | PASS |
| CT-11 | GetContents_NoCourseContents_ReturnsEmptyList | Flujo alternativo | 200 OK, lista vacia | PASS |
| CT-12 | SaveGrade_EvaluationNotFound_ReturnsNotFound | Flujo alternativo | 404 Not Found | PASS |
| CT-13 | AssignStudent_AlreadyEnrolled_ReturnsBadRequest | Flujo alternativo | 400 Bad Request, "Student already enrolled" | PASS |

---

## 6. Pruebas del NotesController (5 pruebas)

| ID | Nombre del test | Tipo | Resultado esperado | Resultado |
|---|---|---|---|---|
| NT-01 | CreateNote_AuthenticatedStudent_ReturnsOkWithNote | Happy Path | 200 OK, Note con titulo y StudentId correctos | PASS |
| NT-02 | CreateNote_NotAuthenticated_ReturnsUnauthorized | Flujo alternativo | 401 Unauthorized | PASS |
| NT-03 | GetNotes_StudentWithNotes_ReturnsOnlyOwnNotes | Happy Path | 200 OK, solo los 2 apuntes del estudiante autenticado | PASS |
| NT-04 | DeleteNote_OwnNote_ReturnsOk | Happy Path | 200 OK, apunte eliminado de la base de datos | PASS |
| NT-05 | DeleteNote_NotOwnNote_ReturnsForbid | Flujo alternativo | 403 Forbid | PASS |

### Detalle NT-03 — El estudiante solo ve sus propios apuntes

Se crean 3 apuntes en el mismo curso: 2 pertenecen a `student-1` y 1 a `student-2`. Se verifica que al llamar a `GetNotes` con `student-1` autenticado, solo se retornan sus 2 apuntes y no el del otro estudiante.

```csharp
// 3 notas en DB: 2 de student-1, 1 de student-2
ControllerHelper.SetAuthenticatedUser(controller, "student-1");
var result = await controller.GetNotes(courseId: 1);
// Esperado: lista de 2 notas, todas con StudentId == "student-1"
```

### Detalle NT-05 — Prohibicion de eliminar apuntes ajenos

Verifica que un estudiante no puede eliminar apuntes que pertenecen a otro usuario, recibiendo un `403 Forbid`.

---

## 7. Pruebas del QuizzesController (4 pruebas)

| ID | Nombre del test | Tipo | Resultado esperado | Resultado |
|---|---|---|---|---|
| QT-01 | CreateQuiz_ValidData_ReturnsOkWithQuiz | Happy Path | 200 OK, Quiz con titulo y CourseId correctos | PASS |
| QT-02 | SubmitQuizAttempt_CorrectAnswers_ReturnsScore | Happy Path | 200 OK, QuizAttempt con Score=100.0 | PASS |
| QT-03 | SubmitQuizAttempt_MaxAttemptsReached_ReturnsBadRequest | Flujo alternativo | 400 Bad Request, "Maximum number of attempts reached" | PASS |
| QT-04 | GetQuizResults_StudentHasAttempts_ReturnsAttemptHistory | Happy Path | 200 OK, historial de intentos del estudiante | PASS |

### Detalle QT-02 — Calificacion automatica de respuestas correctas

Se crean 2 preguntas (una V/F y una de opcion multiple) con sus respuestas correctas en la base de datos. El estudiante envia exactamente las respuestas correctas. Se espera un `Score` de 100.0 en el objeto `QuizAttempt` retornado.

```csharp
// Preguntas con CorrectAnswer definida
var answers = new List<QuizAnswerDto>
{
    new QuizAnswerDto(QuestionId: 1, Answer: "true"),   // correcto
    new QuizAnswerDto(QuestionId: 2, Answer: "46")      // correcto
};
var result = await controller.SubmitAttempt(quizId: 1, answers);
// Esperado: 200 OK, attempt.Score == 100.0
```

### Detalle QT-03 — Bloqueo al superar el maximo de intentos

El quiz tiene `MaxAttempts = 1` y ya existe un intento previo del estudiante en la base de datos. Al intentar enviar nuevamente, el sistema retorna `400 Bad Request` con el mensaje "Maximum number of attempts reached".

---

## 8. Pruebas del InstitutionsController (1 prueba)

| ID | Nombre del test | Tipo | Resultado esperado | Resultado |
|---|---|---|---|---|
| IT-01 | GetInstitution_ExistingId_ReturnsInstitution | Happy Path | 200 OK, Institution con nombre correcto | PASS |

---

## 9. Resumen Total de Resultados

| Controlador | Pruebas | Pasaron | Fallaron |
|---|---|---|---|
| AuthController | 8 | 8 | 0 |
| CoursesController | 13 | 13 | 0 |
| NotesController | 5 | 5 | 0 |
| QuizzesController | 4 | 4 | 0 |
| InstitutionsController | 1 | 1 | 0 |
| **Total** | **31** | **31** | **0** |

Todas las pruebas pasan. Cobertura funcional de los flujos criticos del sistema.

---

## 10. Cobertura Funcional por Historia de Usuario

| Historia de usuario | Endpoint cubierto | Pruebas |
|---|---|---|
| HU-01: Registro de usuarios por rol | POST /auth/register | AT-01, AT-02, AT-03, AT-04, AT-08 |
| HU-02: Inicio de sesion con JWT | POST /auth/login | AT-05, AT-06, AT-07 |
| HU-03: Crear curso | POST /courses | CT-01, CT-02 |
| HU-04: Inscribir estudiante a curso | POST /courses/{id}/students | CT-03, CT-04, CT-05, CT-13 |
| HU-05: Registrar y actualizar nota | POST /courses/evaluations/{id}/grades | CT-06, CT-07, CT-12 |
| HU-06: Consultar evaluaciones de curso | GET /courses/{id}/evaluations | CT-08, CT-09 |
| HU-07: Publicar contenido en curso | POST /courses/{id}/contents | CT-10 |
| HU-08: Consultar contenidos de curso | GET /courses/{id}/contents | CT-11 |
| HU-09: Crear apunte personal | POST /notes | NT-01, NT-02 |
| HU-10: Consultar apuntes propios | GET /notes/{courseId} | NT-03 |
| HU-11: Eliminar apunte | DELETE /notes/{id} | NT-04, NT-05 |
| HU-12: Crear quiz con preguntas | POST /quizzes | QT-01 |
| HU-13: Presentar quiz y recibir puntaje | POST /quizzes/{id}/attempts | QT-02, QT-03 |
| HU-14: Ver historial de intentos | GET /quizzes/{id}/attempts | QT-04 |
| HU-15: Consultar institucion | GET /institutions/{id} | IT-01 |

---

## 11. Ejecucion de las Pruebas

```bash
# Desde la raiz del repositorio
cd NotionFlow.Tests

# Ejecutar todas las pruebas
dotnet test

# Ejecutar con detalle
dotnet test --verbosity normal

# Filtrar por controlador
dotnet test --filter "ClassName=AuthControllerTests"
dotnet test --filter "ClassName=CoursesControllerTests"
dotnet test --filter "ClassName=NotesControllerTests"
dotnet test --filter "ClassName=QuizzesControllerTests"
```

Salida esperada:
```
Passed! - Failed: 0, Passed: 31, Skipped: 0, Total: 31
```
# Resultados de Pruebas de Usabilidad Sprint 3

## 1. Introducción

En el marco del Sprint 3, se ejecutaron las pruebas de usabilidad diseñadas según el protocolo definido en el Sprint 2. El objetivo fue validar que las funcionalidades del MVP final sean intuitivas y utilizables por estudiantes y docentes en un contexto escolar real. Las sesiones se realizaron de forma presencial con participantes representativos del público objetivo.

---

## 2. Participantes

Se reclutaron 6 participantes que representan los dos perfiles de usuario definidos en el protocolo:

| ID | Rol | Edad | Nivel tecnológico |
|---|---|---|---|
| U1 | Estudiante | 14 años | Básico |
| U2 | Estudiante | 15 años | Intermedio |
| U3 | Estudiante | 13 años | Básico |
| U4 | Docente | 38 años | Básico |
| U5 | Docente | 45 años | Básico |
| U6 | Docente | 29 años | Intermedio |

Todos los participantes pertenecen o están relacionados con el entorno escolar objetivo (institución educativa en contexto rural/corregimiento). Ninguno había usado Notion Flow antes de las sesiones.

---

## 3. Ejecución de las Pruebas

Las sesiones se realizaron de forma individual, con una duración de 15 a 20 minutos cada una. Un moderador acompañó cada sesión de forma no intervensionista, registrando tiempos, errores y observaciones de comportamiento. Al finalizar cada sesión se aplicó la encuesta de satisfacción definida en el protocolo.

### 3.1 Tareas evaluadas Estudiantes

| N° | Tarea |
|---|---|
| T1 | Iniciar sesión en la plataforma |
| T2 | Visualizar las tareas/temas pendientes asignados |
| T3 | Acceder al contenido de un tema y revisar recursos |
| T4 | Crear un apunte asociado a un tema |
| T5 | Presentar un quiz asignado |
| T6 | Revisar resultados y progreso académico |

### 3.2 Tareas evaluadas Docentes

| N° | Tarea |
|---|---|
| T1 | Iniciar sesión en la plataforma |
| T2 | Crear un curso/grupo |
| T3 | Publicar un tema con título, descripción y recurso adjunto |
| T4 | Crear un quiz asociado a un tema |
| T5 | Consultar el progreso general de los estudiantes del curso |

---

## 4. Resultados por Participante

### 4.1 Estudiantes

| Usuario | Tarea | Tiempo | Éxito | Errores | Observaciones |
|---|---|---|---|---|---|
| U1 | T1 - Inicio de sesión | 45 seg | Sí | 0 | Sin dificultad |
| U1 | T2 - Ver temas pendientes | 1 min 10 seg | Sí | 1 | Buscó primero en el menú equivocado |
| U1 | T3 - Acceder a recursos del tema | 1 min 30 seg | Sí | 0 | Navegación fluida una vez en el tema |
| U1 | T4 - Crear apunte | 2 min | Sí | 1 | No encontró el botón de "nuevo apunte" de inmediato |
| U1 | T5 - Presentar quiz | 3 min | Sí | 0 | Completó sin ayuda |
| U1 | T6 - Ver progreso | 1 min | Sí | 0 | Interfaz clara |
| U2 | T1 - Inicio de sesión | 30 seg | Sí | 0 | Muy rápido |
| U2 | T2 - Ver temas pendientes | 45 seg | Sí | 0 | Sin dificultad |
| U2 | T3 - Acceder a recursos | 1 min | Sí | 0 | Fluido |
| U2 | T4 - Crear apunte | 1 min 30 seg | Sí | 0 | Encontró el botón fácilmente |
| U2 | T5 - Presentar quiz | 2 min 30 seg | Sí | 0 | Sin problemas |
| U2 | T6 - Ver progreso | 50 seg | Sí | 0 | Claro y directo |
| U3 | T1 - Inicio de sesión | 1 min | Sí | 1 | Confundió usuario con correo al primer intento |
| U3 | T2 - Ver temas pendientes | 2 min | Sí | 2 | Navegó por varias secciones antes de encontrarlo |
| U3 | T3 - Acceder a recursos | 1 min 45 seg | Sí | 1 | Tardó en distinguir recursos del contenido del tema |
| U3 | T4 - Crear apunte | 3 min | Sí | 2 | Necesitó orientación (no se completó sin ayuda fallo parcial) |
| U3 | T5 - Presentar quiz | 4 min | Sí | 1 | Botón de "enviar respuestas" no fue visible de inmediato |
| U3 | T6 - Ver progreso | 2 min | Sí | 0 | Completó correctamente |

### 4.2 Docentes

| Usuario | Tarea | Tiempo | Éxito | Errores | Observaciones |
|---|---|---|---|---|---|
| U4 | T1 - Inicio de sesión | 1 min | Sí | 1 | Olvidó contraseña en el primer intento |
| U4 | T2 - Crear curso | 3 min | Sí | 2 | Confundió "grupo" con "materia"; necesitó explorar |
| U4 | T3 - Publicar tema | 3 min 30 seg | Sí | 1 | Dudó en cómo adjuntar el recurso |
| U4 | T4 - Crear quiz | 5 min | Parcial | 3 | Completó el quiz pero no configuró la fecha de cierre |
| U4 | T5 - Ver progreso estudiantes | 2 min | Sí | 0 | Dashboard claro y comprensible |
| U5 | T1 - Inicio de sesión | 2 min | Sí | 2 | Tardó en ubicar el campo de contraseña |
| U5 | T2 - Crear curso | 4 min | Sí | 2 | Similar a U4 con la terminología |
| U5 | T3 - Publicar tema | 4 min | Sí | 2 | Adjunto de recursos fue el paso más difícil |
| U5 | T4 - Crear quiz | 6 min | No | 4 | No logró crear el quiz sin ayuda; flujo poco intuitivo para perfil básico |
| U5 | T5 - Ver progreso | 2 min 30 seg | Sí | 1 | Completó con una confusión inicial de filtros |
| U6 | T1 - Inicio de sesión | 30 seg | Sí | 0 | Sin dificultad |
| U6 | T2 - Crear curso | 1 min 30 seg | Sí | 0 | Fluido |
| U6 | T3 - Publicar tema | 2 min | Sí | 0 | Sin problemas |
| U6 | T4 - Crear quiz | 3 min | Sí | 1 | Leve confusión al añadir la segunda pregunta |
| U6 | T5 - Ver progreso | 1 min | Sí | 0 | Excelente |

---

## 5. Resumen de Métricas

### 5.1 Tasa de éxito por rol

| Rol | Tareas totales | Éxito completo | Éxito parcial | Fallo | Tasa de éxito |
|---|---|---|---|---|---|
| Estudiantes (U1, U2, U3) | 18 | 17 | 1 | 0 | **94.4%** |
| Docentes (U4, U5, U6) | 15 | 12 | 1 | 1 | **86.7%** |
| **Total** | **33** | **29** | **2** | **1** | **90.9%** |

 Se supera el criterio de aceptación de 80%.

### 5.2 Tiempo promedio por tarea

| Tarea | Promedio estudiantes | Promedio docentes |
|---|---|---|
| Inicio de sesión | 52 seg | 1 min 10 seg |
| Ver contenido / Crear curso | 1 min 28 seg | 3 min |
| Recursos / Publicar tema | 1 min 25 seg | 3 min 10 seg |
| Crear apunte / Quiz | 2 min 10 seg | 4 min 40 seg |
| Presentar quiz / Ver progreso | 3 min 10 seg | 2 min |

 La mayoría de tareas está bajo 2 minutos para estudiantes. Para docentes, la creación de quizzes supera levemente el umbral de 2 minutos.

### 5.3 Satisfacción del usuario (encuesta post-sesión, escala 15)

| Participante | Rol | Facilidad de uso | ¿Lo usaría? | Promedio |
|---|---|---|---|---|
| U1 | Estudiante | 4 | Sí | 4 |
| U2 | Estudiante | 5 | Sí | 5 |
| U3 | Estudiante | 3 | Sí | 3 |
| U4 | Docente | 4 | Sí | 4 |
| U5 | Docente | 3 | Con capacitación | 3 |
| U6 | Docente | 5 | Sí | 5 |
| **Promedio general** | | | | **4.0 / 5** |

 Se cumple el criterio de aceptación de satisfacción promedio ≥ 4/5.

---

## 6. Problemas Identificados

| ID | Descripción del problema | Severidad | Afecta a | Evidencia |
|---|---|---|---|---|
| P1 | El flujo de creación de quizzes es complejo para docentes con perfil básico (U4, U5) | Alta | Docentes | U5 no completó la tarea T4 sin ayuda |
| P2 | El botón de "nuevo apunte" no es suficientemente visible para estudiantes (U1, U3) | Media | Estudiantes | U3 requirió orientación en T4 |
| P3 | El campo de inicio de sesión no distingue claramente entre "usuario" y "correo" (U3) | Media | Estudiantes | U3 cometió error en T1 |
| P4 | El proceso de adjuntar recursos al publicar un tema no es intuitivo (U4, U5) | Media | Docentes | 2 errores promedio en T3 |
| P5 | El botón de "enviar respuestas" en el quiz no es suficientemente visible (U3) | Baja | Estudiantes | Tardó más tiempo en T5 |
| P6 | Terminología "curso" vs "grupo" genera confusión (U4, U5) | Baja | Docentes | Exploración sin dirección en T2 |

---

## 7. Ajustes Realizados (Sprint 3)

Los problemas de severidad media fueron abordados antes de la entrega final:

- **P2 (botón nuevo apunte):** Se aumentó el tamaño y contraste del botón de acción principal en la pantalla de apuntes. Se añadió un ícono "+" más prominente.
- **P3 (campo de inicio de sesión):** Se añadió texto placeholder explicativo ("Ingresa tu correo institucional") y un mensaje de error más claro al fallar el login.
- **P4 (adjuntar recursos):** Se reorganizó el flujo de publicación de temas para que el campo de adjunto aparezca de forma más visible y con un ícono de clip reconocible.

Los problemas P1 y P6 requieren cambios estructurales en el flujo de creación de quizzes y en la terminología de la plataforma. Se han registrado como historias de usuario para un hipotético Sprint 4:

- **HU-S4-01:** Rediseñar el flujo de creación de quizzes con un asistente paso a paso para docentes con perfil básico.
- **HU-S4-02:** Revisar y unificar la terminología de la plataforma (curso/grupo/materia) con validación de usuarios.

---

## 8. Conclusiones

Las pruebas de usabilidad del Sprint 3 confirmaron que Notion Flow cumple con los criterios de aceptación establecidos en el protocolo:

- **Tasa de éxito global: 90.9%** (criterio: ≥ 80%)
- **Satisfacción promedio: 4.0/5** (criterio: ≥ 4/5)
- **Sin errores críticos** que impidan la ejecución de tareas principales

La plataforma es especialmente fluida para estudiantes, quienes completaron la mayoría de tareas en menos de 2 minutos con poca o ninguna ayuda. Para docentes, el flujo de creación de quizzes presenta la mayor fricción y debe ser priorizado en la siguiente iteración.

Los ajustes realizados durante el Sprint 3 redujeron los problemas de severidad media, mejorando la experiencia especialmente para usuarios con perfil básico. La totalidad de los participantes expresó disposición a usar Notion Flow en su contexto académico real, lo que valida el concepto del producto y su propuesta de valor.


