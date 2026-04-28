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
