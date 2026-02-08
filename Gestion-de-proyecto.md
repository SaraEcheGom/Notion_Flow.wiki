## Semana 1
### Resumen semanal
<html>
<body>
<!--StartFragment--><html><head></head><body>
Responsable | Área / Entregable | Lo que debía hacer | Lo que realizó esta semana | Bloqueos | Próximas actividades
-- | -- | -- | -- | -- | --
Sara Echeverri Gómez | Story Mapping, Backlog, Sprint Planning y Análisis de la Competencia | Organizar el proyecto bajo metodología ágil y planificar el sprint | Elaboró el Story Mapping del sistema (flujo general de uso), construyó el backlog con más de 20 historias de usuario agrupadas por épicas, desarrolló la planificación del Sprint 1 y realizó el análisis comparativo de la competencia (NotebookLM, Scholarcy, Notion AI y Kahoot). | No se presentaron bloqueos. | Iniciar la implementación técnica del modelo Profesor y apoyar ajustes finales de arquitectura.
Paula Andrea Arroyave | Sección 1 – Generalidades del Proyecto | Documentar la idea general del proyecto | Redactó la descripción del problema y solución, definió personas y roles del proyecto, público objetivo, contexto del sistema, proceso de interacción y glosario de términos. | No se presentaron bloqueos. | Apoyar documentación complementaria y comenzar implementación del modelo Estudiante.
Juan Pablo Corena | Requisitos Funcionales y Diseño de Arquitectura | Definir requerimientos del sistema y estructura técnica | Documentó cómo se identificaron los requisitos funcionales y estructuró el diseño de arquitectura del sistema, incluyendo componentes principales y bases del MVP. | No se presentaron bloqueos. | Traducir la arquitectura en estructura técnica inicial (modelo de base de datos y endpoints principales).
Juan Carlos Muñoz | Diseño de Interfaces | Diseñar las vistas principales del sistema | Diseñó las interfaces clave de la aplicación móvil (pantalla de inicio de sesión, vista de profesor, lista de alumnos y estructura de navegación general). | No se presentaron bloqueos. | Ajustar interfaces según la arquitectura definida y preparar integración con el backend.

</body></html><!--EndFragment-->
</body>
</html>

## Sprint 1
El propósito del Sprint 1 es desarrollar e implementar la funcionalidad base del sistema, centrada en la gestión inicial de cuentas y la autenticación de usuarios dentro de la aplicación móvil. Durante este sprint se habilitará el acceso al sistema mediante roles diferenciados (Profesor, Estudiante y Administrador) y se definirá la estructura necesaria para la asignación de estudiantes a docentes.

Este propósito se encuentra alineado con la **_Épica 1: Gestión de Usuarios y Acceso al Sistema_**, cuyo objetivo es garantizar un control de acceso basado en roles y establecer los cimientos estructurales del MVP. El incremento resultante de este sprint permitirá contar con un sistema funcional de registro e inicio de sesión con diferenciación de roles, requisito indispensable para la implementación posterior de la creación, asignación y seguimiento de actividades académicas dentro de la plataforma.

**Capacidad del Sprint**
* **Duración:** Se estima que el desarrollo de las historias de usuario incluidas en este Sprint tendrá una duración aproximada de dos semanas.
* **Capacidad estimada del equipo:** 23 puntos

**Historias De Usuario**

**1. Crear cuenta de profesor:**

_Como_ administrador

_Quiero_ crear cuentas para profesores 

_Para_ que gestionen sus alumnos y actividades

**Prioridad:**  Alta

**Estimación:** 5 Puntos

**Tareas:**

* Crear modelo Profesor

* Implementar endpoint de creación

* Validar unicidad del correo

* Guardar en base de datos

**Criterios:**

* Permite ingresar nombre, correo y materia

* El profesor queda registrado en el sistema

* El profesor puede iniciar sesión desde la app móvil

**Responsable:** Sara Echeverri Gómez

**2. Registrar estudiantes:**

_Como_ administrador 

_Quiero_ registrar estudiantes 

_Para_ asignarlos a un profesor específico

**Prioridad:** Alta

**Estimación:** 5 Puntos

**Tareas:**

* Crear modelo Estudiante

* Relacionarlo con Profesor

* Implementar endpoint de registro

* Validar datos obligatorios

**Criterios:**

* Permite ingresar nombre y grado

* Se puede asignar a un profesor

* El estudiante aparece en la lista del profesor

**Responsable:** Paula Andrea Arroyave

**3. Visualizar lista de alumnos asignados:**

_Como_ profesor

_Quiero_ ver mis alumnos asignados

_Para_ hacer seguimiento a su progreso

**Prioridad:** Media

**Estimación:** 5 puntos

**Tareas:**

* Crear vista lista alumnos

* Consumir API

* Mostrar información básica

* Manejar estado vacío

**Criterios:**

* Muestra lista con nombre y grado

* Permite acceder al perfil individual

**Responsable:** Juan Carlos Muñoz

**4. Inicio de sesión móvil:**

_Como_ usuario

_Quiero_ iniciar sesión desde la app

_Para_ acceder a mis funciones según mi rol

**Prioridad:** Alta

**Estimación:** 8 Puntos

**Tareas:**

* Diseñar interfaz de login

* Implementar endpoint de autenticación

* Implementar validación de credenciales

* Generar y validar token de sesión

* Configurar redirección según rol

**Criterios:**

* Login con correo y contraseña

* Redirección según rol

**Responsable:** Juan Pablo Corena