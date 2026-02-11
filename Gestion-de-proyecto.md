## Semana 1
---
Responsable | Área| Lo que debía hacer | Lo que realizó esta semana | Bloqueos | Próximas actividades
-- | -- | -- | -- | -- | --
Sara Echeverri Gómez | Story Mapping, Backlog, Sprint Planning y Análisis de la Competencia | Organizar el proyecto bajo metodología ágil y planificar el sprint | Elaboró el Story Mapping del sistema, construyó el backlog de 20 historias de usuario agrupadas por épicas, desarrolló la planificación del Sprint 1 y realizó el análisis comparativo de la competencia . | No se presentaron bloqueos. | Iniciar la implementación técnica del modelo Profesor y apoyar ajustes finales de arquitectura.
Paula Andrea Arroyave | Generalidades del Proyecto | Documentar la idea general del proyecto | Redactó la descripción del problema y solución, definió personas y roles del proyecto, público objetivo, contexto del sistema, proceso de interacción y glosario de términos. | No se presentaron bloqueos. | Apoyar documentación complementaria y comenzar implementación del modelo Estudiante.
Juan Pablo Corena | Requisitos Funcionales y Diseño de Arquitectura | Definir requerimientos del sistema y estructura técnica | Documentó cómo se identificaron los requisitos funcionales y estructuró el diseño de arquitectura del sistema, incluyendo componentes principales y bases del MVP. | No se presentaron bloqueos. | Traducir la arquitectura en estructura técnica inicial.
Juan Carlos Muñoz | Diseño de Interfaces | Diseñar las vistas principales del sistema | Diseñó las interfaces clave de la aplicación móvil (pantalla de inicio de sesión, vista de profesor, lista de alumnos y estructura de navegación general). | No se presentaron bloqueos. | Ajustar interfaces según la arquitectura definida y preparar integración con el backend.

### Retrospectiva
* **_Objetivo:_** Poner en marcha la funcionalidad base del sistema, estableciendo la gestión de usuarios, autenticación y la planificación del MVP, incluyendo documentación inicial, Story Mapping, backlog, diseño de interfaces y análisis de la competencia.

* _**Lo que fue bien:**_
  * El equipo logró avanzar en paralelo en varias capas del proyecto: conceptual, técnico, visual y organizativa.

  * Sara consolidó Story Mapping, backlog y planificación de Sprint, asegurando claridad en las historias de usuario.

  * Paula completó toda la Sección 1 – Generalidades del Proyecto, definiendo roles, público objetivo, contexto y glosario.

  * Juan Pablo documentó los requisitos funcionales y diseño de arquitectura, estableciendo la base técnica para el desarrollo futuro.

  * Juan Carlos diseñó las interfaces principales de la app, creando un prototipo visual coherente con la estructura planeada.

  * No hubo bloqueos críticos; todos los miembros avanzaron según lo planificado.

* **_Lo que no fue tan bien:_** La comunicación del equipo no fue siempre fluida, lo que generó algunos retrasos en aclarar dudas y coordinar tareas entre diseño, arquitectura y planificación.

* _**Acciones de mejora:**_
 
  * Mejorar la coordinación y comunicación interna, usando reuniones diarias o chats de seguimiento para mantener a todos alineados.

  * Revisar semanalmente la alineación entre interfaces y arquitectura, evitando retrabajo.

  * Detallar cada historia de usuario con criterios de aceptación y estimaciones precisas antes de comenzar su desarrollo.

  * Iniciar tareas de backend en paralelo con ajustes de diseño para preparar la integración con las interfaces.

<img width="1863" height="834" alt="image" src="https://github.com/user-attachments/assets/98114d95-8d62-42df-bc4e-d918d868bf4e" />

 
---
## Sprint 1
El propósito del Sprint 1 es desarrollar e implementar la funcionalidad base del sistema, centrada en la gestión inicial de cuentas y la autenticación de usuarios dentro de la aplicación móvil. Durante este sprint se habilitará el acceso al sistema mediante roles diferenciados (Profesor, Estudiante y Administrador) y se definirá la estructura necesaria para la asignación de estudiantes a docentes.

Este propósito se encuentra alineado con la **_Épica 1: Gestión de Usuarios y Acceso al Sistema_**, cuyo objetivo es garantizar un control de acceso basado en roles y establecer los cimientos estructurales del MVP. El incremento resultante de este sprint permitirá contar con un sistema funcional de registro e inicio de sesión con diferenciación de roles, requisito indispensable para la implementación posterior de la creación, asignación y seguimiento de actividades académicas dentro de la plataforma.

### Capacidad del Sprint
* **Duración:** Se estima que el desarrollo de las historias de usuario incluidas en este Sprint tendrá una duración aproximada de dos semanas.
* **Capacidad estimada del equipo:** 23 puntos

### **Historias De Usuario**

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