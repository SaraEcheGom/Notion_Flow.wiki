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

El archivo de pruebas `NotionFlowTests-3.cs` esta organizado en dos clases principales de prueba, mas dos clases auxiliares de soporte:

```
NotionFlow.Tests/
  NotionFlowTests-3.cs
    DbHelper                  -- Crea base de datos en memoria para cada prueba
    ControllerHelper          -- Simula usuarios autenticados en el contexto HTTP
    AuthControllerTests       -- 8 pruebas del controlador de autenticacion
    CoursesControllerTests    -- 13 pruebas del controlador de cursos
```

### Clases auxiliares

**DbHelper:** crea una instancia de `AppDbContext` con base de datos en memoria (InMemory) usando un nombre unico por prueba (GUID), garantizando aislamiento total entre tests.

**ControllerHelper:** inyecta un `ClaimsPrincipal` con un `NameIdentifier` especifico al `HttpContext` del controlador, simulando un usuario autenticado con JWT sin necesidad de levantar un servidor HTTP real.

---

## 4. Pruebas del AuthController

El `AuthController` gestiona el registro e inicio de sesion de usuarios. Se probaron 8 escenarios:

### 4.1 Tabla de pruebas

| ID | Nombre del test | Tipo | Entrada | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|---|
| AT-01 | Register_StudentRole_ReturnsOk | Happy Path | Rol: Student, datos validos | 200 OK, "User registered successfully" | PASS |
| AT-02 | Register_AdminWithoutToken_ReturnsBadRequest | Flujo alternativo | Rol: Admin, token incorrecto "WRONG_TOKEN" | 400 Bad Request, "Invalid administrator token" | PASS |
| AT-03 | Register_ProfessorWithoutAdminToken_ReturnsBadRequest | Flujo alternativo | Rol: Professor, token vacio | 400 Bad Request, "Only an administrator can create professors" | PASS |
| AT-04 | Register_IdentityError_ReturnsBadRequest | Flujo alternativo | Password debil, Identity falla | 400 Bad Request | PASS |
| AT-05 | Login_ValidCredentials_ReturnsOkWithToken | Happy Path | Email y password correctos | 200 OK, token JWT no vacio, nombre correcto | PASS |
| AT-06 | Login_UserNotFound_ReturnsUnauthorized | Flujo alternativo | Email inexistente | 401 Unauthorized, "Invalid credentials" | PASS |
| AT-07 | Login_WrongPassword_ReturnsUnauthorized | Flujo alternativo | Password incorrecta | 401 Unauthorized | PASS |
| AT-08 | Register_TeacherRole_MappedToProfessor_RequiresAdminToken | Flujo alternativo | Rol: Teacher (alias de Professor), sin token | 400 Bad Request, "Only an administrator can create professors" | PASS |

### 4.2 Detalle de casos representativos

**AT-01 — Registro exitoso de estudiante**

Verifica el flujo normal de registro. Se simula que `UserManager.CreateAsync` y `AddToRoleAsync` retornan exito. Se espera un `200 OK` con el mensaje de confirmacion.

```csharp
var dto = new RegisterDto("Ana Lopez", "ana@test.com", "Pass123!", "Student", "");
// UserManager simulado retorna IdentityResult.Success
var result = await _controller.Register(dto);
// Esperado: 200 OK con "User registered successfully"
```

**AT-05 — Login con credenciales validas retorna token JWT**

Verifica que al autenticarse con credenciales correctas, la respuesta contiene un token JWT no vacio y el nombre del usuario.

```csharp
var dto = new LoginDto("ana@test.com", "Pass123!");
// UserManager encuentra el usuario y valida la password
var result = await _controller.Login(dto);
// Esperado: 200 OK, AuthResponseDto con Name="Ana" y Token no vacio
```

**AT-02 — Registro de Admin con token incorrecto**

Verifica que el sistema rechaza la creacion de cuentas de administrador cuando el token especial de registro no coincide.

---

## 5. Pruebas del CoursesController

El `CoursesController` gestiona cursos, inscripciones de estudiantes, calificaciones, evaluaciones y contenidos. Se probaron 13 escenarios:

### 5.1 Tabla de pruebas

| ID | Nombre del test | Tipo | Entrada | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|---|
| CT-01 | CreateCourse_AuthenticatedAdmin_ReturnsOk | Happy Path | Admin autenticado, profesor existente, datos validos | 200 OK, curso creado | PASS |
| CT-02 | CreateCourse_NotAuthenticated_ReturnsUnauthorized | Flujo alternativo | Sin usuario autenticado | 401 Unauthorized | PASS |
| CT-03 | AssignStudent_ValidStudentAndCourse_ReturnsOk | Happy Path | Estudiante y curso existentes | 200 OK | PASS |
| CT-04 | AssignStudent_StudentNotFound_ReturnsNotFound | Flujo alternativo | StudentId inexistente | 404 Not Found | PASS |
| CT-05 | AssignStudent_CourseNotFound_ReturnsNotFound | Flujo alternativo | CourseId inexistente (999) | 404 Not Found | PASS |
| CT-06 | SaveGrade_NewGrade_ReturnsOkWithGrade | Happy Path | Evaluacion existente, nota nueva 4.5 | 200 OK, Grade con Value=4.5 | PASS |
| CT-07 | SaveGrade_ExistingGrade_UpdatesValue | Flujo alternativo | Nota existente (3.0), actualizar a 4.8 | 200 OK, Grade con Value=4.8 | PASS |
| CT-08 | GetEvaluations_ExistingCourse_ReturnsEvaluations | Happy Path | Curso con 2 evaluaciones | 200 OK, lista con 2 items | PASS |
| CT-09 | GetEvaluations_NoCourseEvaluations_ReturnsEmptyList | Flujo alternativo | Curso sin evaluaciones (id=999) | 200 OK, lista vacia | PASS |
| CT-10 | PublishContent_ValidData_ReturnsOkWithContent | Happy Path | Titulo, descripcion, tipo y URL validos | 200 OK, Content con titulo correcto y CourseId=10 | PASS |
| CT-11 | GetContents_NoCourseContents_ReturnsEmptyList | Flujo alternativo | Curso sin contenidos (id=999) | 200 OK, lista vacia | PASS |

### 5.2 Detalle de casos representativos

**CT-01 — Creacion de curso por admin autenticado**

Verifica el flujo completo de creacion de un curso: el admin esta autenticado via JWT simulado, el profesor asignado existe en la base de datos, y el curso se crea correctamente.

```csharp
// Admin y profesor simulados en UserManager
ControllerHelper.SetAuthenticatedUser(controller, "admin-1");
var dto = new CreateCourseDto("Matematicas", "Algebra Lineal", "Curso de algebra", "teacher-1");
var result = await controller.CreateCourse(dto);
// Esperado: 200 OK con el objeto del curso creado
```

**CT-06 y CT-07 — Guardar y actualizar notas**

Verifica dos comportamientos del endpoint de notas: cuando no existe nota previa se crea una nueva, y cuando ya existe se actualiza su valor. Ambos retornan el objeto `Grade` con el valor correcto.

**CT-08 — Obtener evaluaciones de un curso**

Verifica que el endpoint retorna exactamente las evaluaciones asociadas al `CourseId` especificado, sin mezclar evaluaciones de otros cursos.

---

## 6. Resumen de Resultados

| Controlador | Total de pruebas | Pasaron | Fallaron |
|---|---|---|---|
| AuthController | 8 | 8 | 0 |
| CoursesController | 13 | 13 | 0 |
| **Total** | **21** | **21** | **0** |

Todas las pruebas pasan. Cobertura funcional de los flujos criticos: autenticacion, registro por roles, gestion de cursos, inscripcion de estudiantes, evaluaciones, notas y contenidos.

---

## 7. Cobertura Funcional

Las pruebas automaticas cubren las siguientes historias de usuario del backlog:

| Historia de usuario | Endpoint cubierto | Pruebas |
|---|---|---|
| HU-01: Registro de usuarios | POST /auth/register | AT-01, AT-02, AT-03, AT-04, AT-08 |
| HU-02: Inicio de sesion | POST /auth/login | AT-05, AT-06, AT-07 |
| HU-03: Crear curso | POST /courses | CT-01, CT-02 |
| HU-04: Inscribir estudiante | POST /courses/{id}/students | CT-03, CT-04, CT-05 |
| HU-05: Registrar nota | POST /courses/evaluations/{id}/grades | CT-06, CT-07 |
| HU-06: Consultar evaluaciones | GET /courses/{id}/evaluations | CT-08, CT-09 |
| HU-07: Publicar contenido | POST /courses/{id}/contents | CT-10 |
| HU-08: Consultar contenidos | GET /courses/{id}/contents | CT-11 |

---

## 8. Ejecucion de las Pruebas

Para ejecutar las pruebas localmente:

```bash
# Desde la raiz del repositorio
cd NotionFlow.Tests

# Ejecutar todas las pruebas
dotnet test

# Ejecutar con detalle de cada prueba
dotnet test --verbosity normal

# Ejecutar solo las pruebas de autenticacion
dotnet test --filter "ClassName=AuthControllerTests"

# Ejecutar solo las pruebas de cursos
dotnet test --filter "ClassName=CoursesControllerTests"
```

Salida esperada:
```
Test run for NotionFlow.Tests.dll (.NETCoreApp,Version=v8.0)
Microsoft (R) Test Execution Command Line Tool Version 17.x

Starting test execution, please wait...

Passed! - Failed: 0, Passed: 21, Skipped: 0, Total: 21
```

---

*Pruebas Automaticas — Notion Flow v1.0 — Sprint 3*

