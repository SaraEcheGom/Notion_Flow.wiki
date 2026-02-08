## Semana 1
### Resumen semanal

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