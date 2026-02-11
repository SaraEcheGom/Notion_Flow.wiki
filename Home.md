# Sección 1. Generalidades del Proyecto

## 1.1. Descripción del problema y su solución software

En muchas instituciones educativas ubicadas en corregimientos, los estudiantes no cuentan con plataformas digitales que les ayuden a organizar sus apuntes, repasar contenidos o evaluar su aprendizaje. A diferencia de otros colegios que utilizan herramientas como Moodle o Google Classroom, estos entornos dependen principalmente de cuadernos físicos, lo que dificulta el acceso a la información y la práctica constante.

Esta situación afecta el rendimiento académico, ya que los estudiantes no tienen un sistema centralizado para estudiar, generar ejercicios o revisar su progreso.

Notion Flow es una aplicación educativa diseñada para cubrir esta necesidad. Su propósito es permitir a los estudiantes crear, organizar y mejorar sus apuntes mediante inteligencia artificial, además de generar cuestionarios automáticos que refuercen el aprendizaje.

La aplicación está pensada para dispositivos móviles y computadores, con una interfaz simple y adaptada a estudiantes de colegio. Con su implementación, se busca mejorar la organización del estudio, fomentar la práctica autónoma y contribuir al aumento del rendimiento académico institucional.

---

## 1.2. Personas y roles del proyecto

| Integrante | Rol Scrum | Descripción del rol |
|------------|-----------|---------------------|
| Sara Echeverri Gómez | Product Owner | Representa las necesidades de los usuarios finales, define los requerimientos y prioriza las funcionalidades del sistema. |
| Paula Andrea Arroyave | Scrum Master | Coordina el proceso ágil, organiza las reuniones del equipo y asegura el cumplimiento de la metodología Scrum. |
| Juan Carlos Muñoz | Developer | Desarrolla funcionalidades del sistema y participa en la lógica del backend. |
| Juan Pablo Corena | Developer | Se encarga del desarrollo de la interfaz y la experiencia de usuario. |

---

## 1.3. Público objetivo y contexto

El sistema está dirigido a estudiantes de educación básica y media (entre 10 y 17 años) de un colegio ubicado en un corregimiento, donde no existen plataformas educativas digitales como Moodle o Google Classroom.

<img width="372" height="244" alt="Captura de pantalla 2026-02-11 a la(s) 2 16 11 p  m" src="https://github.com/user-attachments/assets/35c9e84f-6d59-4959-bf35-e701ebb47d06" />

### Tipos de usuarios
- Estudiantes que necesitan organizar sus apuntes digitalmente.
- Estudiantes que desean practicar mediante cuestionarios automáticos.
- Docentes que orientan el uso de la aplicación en el aula.

### Contexto de uso
- Instituciones educativas con acceso limitado a plataformas tecnológicas.
- Uso dentro y fuera del salón de clases.
- Acceso desde teléfonos móviles o computadores.

### Impacto esperado
- Mejor organización del material académico.
- Mayor práctica autónoma por parte de los estudiantes.
- Incremento del rendimiento académico de la institución.
- Introducción de herramientas digitales en el proceso educativo.

---

## 1.4. Descripción del proceso de interacción

### Interacción del estudiante con el sistema

1. El estudiante abre la aplicación en su dispositivo.
2. Inicia sesión en su cuenta personal.
3. Accede a sus materias o temas.
4. Crea una nueva nota o sube una imagen o archivo.
5. La aplicación procesa el contenido con inteligencia artificial.
6. Se generan:
   - Resúmenes automáticos.
   - Conceptos clave.
   - Cuestionarios de práctica.
7. El estudiante responde los cuestionarios.
8. La aplicación muestra resultados y progreso.
9. El estudiante continúa estudiando o crea nuevas notas.

---

## 1.5. Glosario de términos

| Término | Definición |
|--------|------------|
| Notion Flow | Aplicación educativa para organizar apuntes y generar material de estudio automáticamente. |
| Nota digital | Apunte creado dentro de la aplicación sobre un tema específico. |
| Materia | Espacio donde se agrupan las notas relacionadas con una asignatura. |
| Inteligencia Artificial | Tecnología que analiza el contenido de las notas y genera resúmenes o preguntas automáticamente. |
| OCR | Tecnología que convierte imágenes de texto en texto digital editable. |
| Cuestionario | Conjunto de preguntas generadas automáticamente para practicar un tema. |
| Resumen automático | Versión corta del contenido de una nota generada por la inteligencia artificial. |
| Conceptos clave | Ideas principales extraídas automáticamente de una nota o archivo. |
| Progreso académico | Registro del desempeño del estudiante en los cuestionarios. |
| Gamificación | Uso de puntajes, niveles o logros para motivar el aprendizaje. |
| Usuario | Estudiante o docente que utiliza la aplicación. |
| Archivo de estudio | Documento o imagen subida a la aplicación para procesar su contenido. |

 ---
##  **Análisis de la competencia**

### 1. Notebook Lm
**Empresa:** Fue desarrollada por Google y actualmente se encuentra integrada dentro de su ecosistema de servicios digitales.

**Costo:** En la actualidad, tiene una versión gratuita y también versiones de acceso extendido a través de planes pagos como Google Workspace o Google One, que dan ventajas adicionales.

 * _Versión gratuita:_ Acceso a funciones elementales con una cuenta Google que beneficia hasta 100 notebooks y 50 fuentes por notebooks, a su vez cuenta con restricciones en la  consultas diarias y los resúmenes de audio.

* _Versión Premium:_ Funciones ampliadas disponibles a través de la suscripción Google One AI Premium, con un costo aproximado de $19.99 USD mensuales. En algunos casos puede incluir beneficios para estudiantes o estar integrado dentro de planes de Google Workspace.
Esta versión reduce las restricciones de uso diario, permite un mayor volumen de consultas y ofrece acceso a funciones avanzadas con capacidades superiores de procesamiento y análisis.

**Diferencia:** A diferencia de NotebookLM, que está orientada principalmente al análisis de documentos y a la generación de resúmenes o respuestas para uso individual, nuestra solución se enfoca específicamente en el entorno educativo escolar, particularmente en una institución educativa de un corregimiento antioqueño.

Nuestra aplicación móvil permite que directivos, docentes y estudiantes carguen documentos académicos y, mediante el uso de inteligencia artificial, el sistema genere automáticamente actividades pedagógicas alineadas con la materia correspondiente. De esta manera, el contenido no solo se analiza, sino que se transforma en experiencias de aprendizaje estructuradas.

Estas actividades no funcionan como simples cuadernos digitales, sino como herramientas diseñadas para fortalecer el rendimiento académico en las distintas áreas del colegio. Además, el sistema permite a los docentes asignar las actividades directamente a sus alumnos y realizar un seguimiento detallado de su progreso, facilitando la toma de decisiones pedagógicas basadas en datos.

**Imagen:** 

<img src="https://github.com/user-attachments/assets/11a2179d-f8cf-4641-ba48-dc232d9f140c" width="50%" />


### 2. Scholarcy
**Empresa:** Es una herramienta web desarrollada por Scholarcy Limited.

**Costo:** En la actualidad, Scholarcy opera bajo un modelo freemium,, ofreciendo una versión gratuita con funcionalidades básicas y planes pagos que brindan acceso ampliado a la herramienta.

 * _Versión gratuita:_ Posibilita la creación de una cantidad restringida de resúmenes cada día desde la plataforma web. Aunque tiene limitaciones en cuanto al número de documentos procesados y las opciones de exportación, abarca funciones fundamentales como la extracción de ideas principales y la creación básica de tarjetas para estudiar.

* _Versión Premium:_ Se puede acceder a través de un plan anual con tarifa reducida o mediante una suscripción mensual, que cuesta cerca de $9.99 USD mensuales. Esta versión proporciona acceso ilimitado, exportación a gran escala de tarjetas de estudio, manejo de referencias bibliográficas y acceso a funciones avanzadas para analizar y organizar contenido académico.

**Diferencia:** A diferencia de Scholarcy, que está pensado como una herramienta de apoyo individual para estudiantes e investigadores que necesitan sintetizar información académica, nuestra propuesta se concibe como una solución institucional orientada al contexto escolar. 

Scholarcy facilita la comprensión de textos mediante resúmenes automáticos y apoyo al estudio personal, mientras que nuestra aplicación forma parte de una dinámica educativa estructurada, donde intervienen directivos, docentes y estudiantes. 

El sistema no solo procesa información, sino que se integra al proceso formativo del colegio, permitiendo planificar actividades, asignarlas dentro del aula digital y monitorear el desempeño académico de manera continua, alineado con los objetivos pedagógicos de cada materia.

**Imagen:** 

<img src="https://github.com/user-attachments/assets/8c22b944-5c41-4718-b880-e7191de77467" width="50%" />

### 3. Notion AI

**Empresa:**  Notion AI es una herramienta desarrollada por Notion Labs, integrada dentro de la plataforma de productividad Notion.

**Costo:** Notion AI se presenta como una función integrada en los planes de suscripción de Notion, fusionando una versión gratuita con planes pagos que proporcionan acceso a funciones avanzadas de inteligencia artificial en el espacio laboral.

 * _Versión gratuita:_ Posibilita la colaboración en documentos, la organización de información y la gestión de contenido. No obstante, el acceso a las funciones integrales de inteligencia artificial es restringido o puede estar disponible únicamente como prueba.

* _Versión Premium:_  Esta version necesita un plan de pago, como Business o Enterprise, cuyo precio es de aproximadamente $20 USD por usuario al mes. Esto posibilita el uso generalizado de herramientas para crear contenido, resumir automáticamente, asistir en la redacción y automatizar tareas dentro del entorno colaborativo.

**Diferencia:** Aunque Notion AI fue creado como una herramienta de productividad general, enfocada en la organización, redacción, anotación y automatización dentro de un espacio colaborativo laboral, nuestro sistema está dirigido particularmente al ámbito escolar educativo. 

En vez de enfocarse en la gestión de documentos y la productividad, nuestra aplicación móvil emplea inteligencia artificial para crear automáticamente actividades educativas basadas en documentos académicos. De esta manera, los directivos y maestros pueden cargar material, convertirlo en ejercicios prácticos relacionados con las materias escolares y asignar estas actividades a sus estudiantes directamente. 

Asimismo, incluye el monitoreo de avances y la evaluación constante, con el propósito de mejorar el desempeño académico de los alumnos; una función que Notion AI no proporciona como característica principal.

**Imagen:** 

<img src="https://github.com/user-attachments/assets/ae3111ff-ca0f-47b0-b08c-3e80983f6316" width="50%" alt="image" />

### 4. Kahoot
**Empresa:**  Es una plataforma educativa desarrollada por Kahoot! Group.

**Costo:** Hoy en día, Kahoot funciona bajo un modelo freemium: proporciona una versión gratuita con funciones básicas y varias suscripciones que aumentan las posibilidades de la plataforma.

 * _Versión gratuita:_ Posibilita la creación de encuestas interactivas con un número restringido de participantes y opciones de personalización. Incluye instrumentos esenciales para llevar a cabo evaluaciones de tipo trivia en tiempo real dentro del salón de clases.

* _Versión Premium:_ Se puede acceder a través de una suscripción mensual o anual, cuyos precios dependen del tipo de plan. Estos formatos posibilitan un número más alto de participantes, la personalización del contenido, el uso de bancos de preguntas sofisticados, acceso a informes detallados sobre el rendimiento y herramientas complementarias para el análisis.

**Diferencia:**  A pesar de que Kahoot se centra en la gamificación a través de cuestionarios interactivos elaborados por el profesor, nuestra solución incorpora inteligencia artificial para automatizar la formulación de actividades basándose en documentos académicos. 

El sistema convierte el contenido educativo en ejercicios estructurados que se alinean con las asignaturas concretas de la escuela, en vez de basarse solamente en preguntas formuladas por el docente. 

Adicionalmente, nuestra aplicación se enfoca en la supervisión constante del desempeño académico, lo que posibilita el seguimiento individualizado del progreso, asignaciones personalizadas y un respaldo pedagógico sostenido en el ambiente escolar; mientras que Kahoot da prioridad a las dinámicas de juego en tiempo real.

**Imagen:** 

<img src="https://github.com/user-attachments/assets/bd888a2f-529d-4cb5-93af-2897a843eec3" width="50%" alt="image" />

