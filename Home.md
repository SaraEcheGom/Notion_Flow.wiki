# 1.  Generalidades del Proyecto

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


# 2.  Caso de Negocio

## 2.1 Descripción del Negocio

Notion Flow es una propuesta de tecnología educativa diseñada para optimizar la organización y el estudio de contenidos académicos. Mediante el uso de Inteligencia Artificial, la plataforma convierte apuntes convencionales en recursos dinámicos, tales como resúmenes automáticos y evaluaciones de práctica, facilitando un aprendizaje autónomo y estructurado.

Su modelo de negocio se centra en cerrar la brecha digital en instituciones que carecen de herramientas propias, ofreciendo una solución que mejora la gestión del conocimiento. A futuro, la visión de la empresa es liderar la transformación digital escolar, integrando metodologías pedagógicas modernas con tecnología de vanguardia.

### 2.1.1 Misión

La misión de Notion Flow es potenciar el rendimiento académico mediante una plataforma digital que optimiza la gestión y comprensión del conocimiento. A través de Inteligencia Artificial, transformamos materiales convencionales en recursos de estudio estructurados, como evaluaciones y síntesis de contenido. Nuestro enfoque busca fomentar la autonomía del estudiante y proporcionar a los docentes herramientas avanzadas para el seguimiento pedagógico, facilitando la transición hacia un entorno educativo plenamente digitalizado.

### 2.1.2 Visión

La visión de Notion Flow es consolidarse como un referente de innovación pedagógica que integra herramientas de análisis de progreso y funciones avanzadas de aprendizaje. Proyectamos un crecimiento escalable hacia diversas instituciones, donde nuestra plataforma no solo organice el conocimiento, sino que optimice los procesos de enseñanza. Nos visualizamos como un motor de eficiencia académica que utiliza la analítica de datos y la IA para personalizar y mejorar la experiencia educativa en cualquier contexto.

----

## 2.2 Análisis del Mercado

### Investigación de mercado

A nivel global, el crecimiento acelerado de las plataformas digitales de aprendizaje ha transformado la educación. No obstante, existe un segmento crítico y desatendido: las instituciones en contextos vulnerables y zonas rurales. En estos entornos, la desconexión tecnológica obliga a estudiantes y docentes a depender exclusivamente de métodos manuales (apuntes físicos y papel), lo que genera tres barreras principales:

* Dificultad organizativa: La información se dispersa y se pierde con facilidad.

* Falta de práctica: El estudio se vuelve pasivo y carece de herramientas de autoevaluación.

* Desigualdad cognitiva: Se pierde el beneficio del desarrollo de habilidades digitales que organismos como la UNESCO y el Banco Mundial consideran vitales hoy en día.

Notion Flow se posiciona como la solución estratégica para cerrar esta brecha. Mediante la implementación de Inteligencia Artificial, la plataforma digitaliza y dinamiza los apuntes tradicionales, transformándolos en recursos de aprendizaje autónomo y estructurado,por eso el impacto que queremos generar es:

* Modernización Inmediata: Convierte el estudio analógico en digital de forma accesible, alineando a las instituciones con los estándares internacionales de calidad.

* Optimización del Rendimiento: Facilita la comprensión profunda mediante la generación automática de resúmenes y cuestionarios.

* Eficiencia Pedagógica: Provee una infraestructura tecnológica en lugares donde antes no existía, permitiendo un seguimiento real del progreso estudiantil.
---

### 2.2.1 Segmentación del mercado

El mercado objetivo de Notion Flow se define por una combinación de factores generacionales, geográficos y de carencia tecnológica, dividiéndose en los siguientes ejes estratégicos:


**_1. Perfil Demográfico y Formativo:_**
El usuario principal son estudiantes de educación básica y media (10 a 17 años). Esta audiencia se encuentra en una etapa crítica de desarrollo cognitivo donde la formación de hábitos de estudio y la estructuración del pensamiento son determinantes para su éxito académico futuro.

**_2. Enfoque Geográfico y Acceso:_**
La aplicación prioriza instituciones en corregimientos y zonas con brecha digital. El proyecto se especializa en atender contextos donde la oferta de herramientas EdTech es escasa o nula, diferenciándose de las soluciones saturadas en entornos urbanos y posicionándose donde la necesidad de transformación es más urgente.

**_3. Segmentación por Necesidades Críticas:_**
Hemos identificado cuatro pilares de demanda en nuestros usuarios:

* _Gestión del Conocimiento:_ Optimización de apuntes dispersos.

* _Refuerzo Cognitivo:_ Mejora en la comprensión de temáticas complejas.

* _Evaluación Formativa:_  Disponibilidad de cuestionarios dinámicos para la práctica constante.

* _Omnicanalidad:_ Acceso flexible desde dispositivos móviles o de escritorio.

**_4. Segmento Institucional (B2B / Alianzas):_**
Más allá del estudiante, el mercado incluye a docentes e instituciones que buscan digitalizar su seguimiento pedagógico. Este segmento requiere herramientas que reduzcan la carga administrativa en la creación de actividades y proporcionen datos claros sobre el progreso del alumnado.

--- 

### 2.2.2 Clientes objetivo

El público principal de Notion Flow se concentra en estudiantes de educación básica y media que enfrentan el reto de gestionar grandes volúmenes de información con herramientas limitadas. Se trata de jóvenes que, si bien están familiarizados con el uso de teléfonos móviles y computadores para sus deberes, carecen de un ecosistema digital especializado que dé sentido a sus notas. Para ellos, la aplicación actúa como un puente que transforma el contenido estático en material de estudio estructurado, resolviendo la desorganización que suele generar el uso exclusivo de cuadernos físicos.

El perfil conductual de estos estudiantes revela una clara inclinación por soluciones tecnológicas que prioricen la agilidad y la simplicidad. Buscan herramientas que minimicen el tiempo dedicado a transcribir o clasificar información, permitiéndoles enfocarse en la comprensión real de los temas. Además, muestran una mayor motivación cuando los recursos incluyen interactividad, como sistemas de seguimiento de progreso, cuestionarios dinámicos y elementos de gamificación que hacen del estudio una actividad menos monótona y más gratificante.

Por otro lado, el proyecto extiende su impacto hacia un público objetivo indirecto compuesto por docentes y directivos. Para este grupo, la plataforma no es solo un soporte para el alumno, sino una herramienta de gestión pedagógica que facilita la asignación de ejercicios y la supervisión del avance académico. Al integrar Notion Flow en su dinámica diaria, las instituciones pueden modernizar sus procesos de enseñanza, asegurando que el conocimiento esté mejor organizado y que los estudiantes mejoren su rendimiento mediante una práctica constante y tecnológicamente respaldada.

----
## 2.3 Producto o Servicio

### 2.3.1 Claridad en la descripción de características y funcionalidades

Notion Flow es una aplicación educativa diseñada para ayudar a los estudiantes a organizar sus apuntes, comprender mejor los contenidos académicos y practicar lo aprendido mediante herramientas automatizadas basadas en Inteligencia Artificial.

Entre sus principales características y funcionalidades se encuentran:

1. Creación y organización de notas digitales  
Los estudiantes pueden crear notas directamente dentro de la aplicación o subir archivos e imágenes con contenido académico. Estas notas se organizan por materias o temas, permitiendo una gestión estructurada del material de estudio.

2. Procesamiento de contenido con Inteligencia Artificial  
La plataforma analiza automáticamente el contenido de las notas y archivos cargados por el estudiante para identificar información relevante.

3. Generación automática de resúmenes  
A partir del contenido cargado, el sistema produce versiones resumidas del material de estudio, facilitando la comprensión de los temas principales.

4. Identificación de conceptos clave  
La aplicación extrae las ideas más importantes del contenido para ayudar al estudiante a reconocer los puntos fundamentales del tema.

5. Creación automática de cuestionarios  
El sistema genera preguntas de práctica basadas en el contenido de las notas, permitiendo a los estudiantes evaluar su comprensión del tema.

6. Seguimiento del progreso académico  
Los resultados de los cuestionarios se almacenan en la plataforma, lo que permite visualizar el progreso del estudiante y reforzar las áreas que requieren mayor estudio.

7. Acceso multiplataforma  
La aplicación puede utilizarse desde dispositivos móviles o computadores, facilitando el acceso tanto dentro como fuera del salón de clases.

Estas funcionalidades están diseñadas para ofrecer una experiencia de estudio más organizada, interactiva y eficiente para los estudiantes.

---

### 2.3.2 ¿Cómo el producto resuelve el problema del cliente?

El problema principal identificado es la falta de herramientas digitales educativas en instituciones ubicadas en corregimientos, donde los estudiantes dependen únicamente de cuadernos físicos para organizar y estudiar la información.

Esta situación genera varias dificultades:

- Desorganización de apuntes  
- Poca práctica autónoma de los contenidos  
- Falta de seguimiento del aprendizaje  
- Limitado acceso a herramientas tecnológicas educativas  

Notion Flow aborda este problema mediante una plataforma digital que transforma los apuntes tradicionales en recursos interactivos de aprendizaje.

Cuando el estudiante carga o crea una nota dentro del sistema, la aplicación analiza el contenido utilizando Inteligencia Artificial y genera automáticamente materiales de estudio como resúmenes, conceptos clave y cuestionarios. Esto permite que el contenido académico no solo se almacene, sino que también se transforme en una herramienta activa de aprendizaje.

Además, el sistema facilita la organización del material por materias, lo que reduce la pérdida de información y mejora la gestión del estudio. Al mismo tiempo, el seguimiento del progreso académico permite que los estudiantes identifiquen sus fortalezas y debilidades en cada tema.

De esta manera, Notion Flow convierte el estudio tradicional basado en papel en una experiencia digital estructurada que mejora la comprensión, la práctica y el rendimiento académico.

---

## Propuesta de Valor

### 2.3.3 Claridad en la propuesta de valor

La propuesta de valor de Notion Flow se centra en transformar apuntes tradicionales en herramientas digitales de aprendizaje inteligente mediante el uso de Inteligencia Artificial.

A diferencia de otras plataformas educativas que están orientadas a contextos universitarios o corporativos, Notion Flow está específicamente diseñado para estudiantes de educación básica y media en instituciones que no cuentan con plataformas digitales.

La aplicación no solo organiza la información, sino que también la convierte automáticamente en material de estudio dinámico. Esto permite que los estudiantes pasen de un modelo de estudio pasivo basado en la lectura de cuadernos a un modelo activo basado en la comprensión, la práctica y la retroalimentación.

Además, el sistema integra funciones de análisis de progreso que permiten evaluar el aprendizaje de manera continua, proporcionando información útil tanto para los estudiantes como para los docentes.

En este sentido, Notion Flow no es simplemente una herramienta de notas digitales, sino una plataforma educativa que facilita el aprendizaje autónomo y la modernización del proceso educativo en contextos con brecha tecnológica.

---

### 2.3.4 Beneficios clave para el cliente

Los principales beneficios que ofrece Notion Flow para los estudiantes y las instituciones educativas son los siguientes:

1. Mejor organización del estudio  
Los estudiantes pueden almacenar y clasificar sus apuntes de manera digital, evitando la pérdida de información y facilitando el acceso a los contenidos.

2. Comprensión más rápida de los temas  
Los resúmenes automáticos y los conceptos clave ayudan a identificar las ideas principales de cada tema, lo que mejora el proceso de aprendizaje.

3. Práctica constante mediante cuestionarios  
Los cuestionarios generados automáticamente permiten que los estudiantes refuercen sus conocimientos y evalúen su nivel de comprensión.

4. Seguimiento del progreso académico  
La plataforma registra los resultados de los cuestionarios, permitiendo observar el avance del estudiante y detectar áreas que necesitan refuerzo.

5. Mayor motivación para estudiar  
El uso de herramientas digitales, cuestionarios interactivos y seguimiento de progreso hace que el estudio sea más dinámico y atractivo.

6. Apoyo para docentes e instituciones  
Los docentes pueden utilizar la plataforma como apoyo pedagógico para asignar actividades y monitorear el desempeño de los estudiantes.

7. Reducción de la brecha digital  
La aplicación introduce herramientas tecnológicas en instituciones que no cuentan con plataformas educativas digitales, contribuyendo a la modernización del proceso de enseñanza.

# 3 Finanzas

## 3.1 Presupuesto Pre-Operación

La metodología de estimación de costos utilizada en este presupuesto se basó en la investigación de múltiples fuentes de información en internet. Se realizó un análisis de salarios mediante la consulta de plataformas especializadas en empleo tecnológico, como LinkedIn Salaries, Glassdoor y sitios de empleo colombianos, con el fin de determinar los sueldos promedio de profesionales junior en el sector. Asimismo, se consideraron los costos de servicios en la nube a partir de información referencial de AWS, Google Cloud Platform y Azure, incluyendo precios de servidores, almacenamiento y bases de datos orientados a startups. También se incorporaron precios de APIs mediante la revisión de plataformas de inteligencia artificial como OpenAI y Anthropic (Claude), para estimar costos reales de procesamiento y uso. Adicionalmente, se tomaron en cuenta estudios de mercado del sector EdTech en contextos latinoamericanos y colombianos, así como benchmarks operacionales basados en reportes públicos sobre costos típicos en empresas tecnológicas emergentes. En conjunto, estos valores representan estimaciones conservadoras y realistas, adaptadas al contexto de nuestro euipo a lo largo de aproximadamente 5 meses. 

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| **PERSONAL** | | | | |
| Product Owner | persona-mes | $2.100.000 | 5 | $10.500.000 |
| Scrum Master  | persona-mes | $2.100.000 | 5 | $10.500.000 |
| Developer Backend    | persona-mes | $2.500.000 | 5 | $12.500.000 |
|  Developer Frontend | persona-mes | $2.500.000 | 5 | $12.500.000 |
| | | | | |
| **EQUIPOS** | | | | |
| Laptops | unidades | $0  | 4 | $0 |
| Servidores AWS | créditos | $0  | 1 | $0 |
| Adaptador HDMI/cables diversos | unidades | $50.000 | 2 | $100.000 |
| Materiales office (papelería) | unidades | $30.000 | 1 | $30.000 |
| | | | | |
| **LICENCIAS** | | | | |
| APIs de IA (Claude/OpenAI) | mes | $168.000 | 5 | $840.000 |
| Herramientas desarrollo (Version Gratuita) | mes | $0 (GitHub, Figma) | 5 | $0 |
| | | | | |
| **ACTIVOS DIGITALES** | | | | |
| Diseño e identidad visual | unidades | $0 | 1 | $0 |
| Desarrollo backend | unidades | $0 | 1 | $0 |
| Desarrollo frontend | unidades | $0 | 1 | $0 |
| Integración de APIs de IA | unidades | $0  | 1 | $0 |
| Base de datos (Firebase Free) | unidades | $0  | 1 | $0 |
| | | | | |
| **TRANSPORTE** | | | | |
| Transporte público equipo (5 meses) | mes | $80.000 | 5 | $400.000 |
| Reuniones presenciales y eventos | unidades | $120.000 | 5 | $600.000 |
| | | | | |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Dominio web (.co) | unidades | $252.000 | 1 | $252.000 |
| Términos de servicio | unidades | $100.000 | 1 | $100.000 |
| | | | | |
| **PUBLICIDAD** | | | | |
| Campaña de lanzamiento (diseño/copys) | unidades | $0 | 1 | $0 |
| Materiales promocionales | unidades | $150.000 | 1 | $150.000 |
| Publicidad digital inicial | unidades | $200.000 | 1 | $200.000 |
| | | | | |
| **OTROS GASTOS** | | | | |
| Refrigerios para reuniones del equipo | mes | $40.000 | 5 | $200.000 |
| Documentación y copias | unidades | $50.000 | 1 | $50.000 |
| Contingencia | unidades | $1.850.000 | 1 | $1.850.000 |
| | | | | |
| **TOTAL** | | | | **$37.872.000** |

---

## 3.2 Presupuesto de la Operacion 

### 3.2.1 Costos Fijos
| RUBRO | VALOR MENSUAL |
|---|---|
| **PERSONAL (Equipo Operativo)** | |
| 2 Developers | $5.000.000 |
| 1 Product Manager | $2.100.000 |
| 1 Community Manager/Soporte técnico | $2.000.000 |
| | |
| **INFRAESTRUCTURA Y HOSTING** | |
| Servidor en la nube (AWS - post créditos) | $2.520.000 |
| Almacenamiento y base de datos | $840.000 |
| | |
| **HERRAMIENTAS Y SERVICIOS DIGITALES** | |
| APIs de IA (Claude/OpenAI) | $8.400.000 |
| Monitoreo y análisis | $840.000 |
| | |
| **MARKETING Y CRECIMIENTO** | |
| Publicidad digital / Redes sociales | $2.520.000 |
| Creación de contenidos educativos | $1.680.000 |
| | |
| **ADMINISTRACIÓN Y LEGAL** | |
| Asesoría legal | $420.000 |
| Contabilidad | $420.000 |
| | |
| **OTROS** | |
| Dominio y certificados SSL | $420.000 |
| Suscripciones de software | $420.000 |
| | |
| **TOTAL COSTOS FIJOS** | **$48.620.000** |

### 3.2.2 Costos Variables

Costos asociados a la cantidad de usuarios activos:
 
| RUBRO | VALOR POR USUARIO/MES |
|---|---|
| Procesamiento de IA  | $8.400|
| Almacenamiento de datos por usuario | $2.520 |
| Consumo de API | $4.200 |
| Soporte técnico | $1.680|
| **TOTAL COSTOS VARIABLES** | **$16.800 por usuario/mes** |

---
# 4. Riesgos

## 4.1 Inventario de Riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Cambios menores en UI | Cambios cosméticos en colores o iconos. |
| R2 | Retrasos leves en reuniones | Reuniones que se extienden unos minutos. |
| R3 | Errores en documentación | Errores ortográficos en documentos técnicos. |
| R4 | Falla temporal servidor (5 min) | Caída breve de AWS con recuperación automática. |
| R5 | Error crítico en deploy | Error grave durante despliegue afectando servicio crítico. |
| R6 | Falta memoria caché | Ausencia de datos en caché causando reloads. |
| R7 | Retrasos sprint 3-5 días | Extensión moderada del timeline. |
| R8 | Pérdida de datos 1-2 usuarios | Corrupción de información de pocos estudiantes. |
| R9 | Vulnerabilidad seguridad leve | Exposición de datos no sensibles. |
| R10 | Falla API IA (30 minutos) | Indisponibilidad temporal de Claude/OpenAI. |
| R11 | Salida desarrollador junior | Rotación de personal durante desarrollo. |
| R12 | Integración parcial sistemas | Conexión limitada con sistemas educativos. |
| R13 | Brecha digital zona rural | Conectividad insuficiente en colegios. |
| R14 | Competidor menor emerge | Nuevo competidor con menor alcance. |
| R15 | Aumento moderado de costos | Costos APIs más altos que presupuestado. |
| R16 | Rechazo de algunos docentes | Resistencia moderada al cambio tecnológico. |
| R17 | Retrasos 2-4 semanas | Extensión significativa en timeline. |
| R18 | Falla equipos desarrollo | Hardware dañado impidiendo productividad. |
| R19 | Pérdida datos múltiples usuarios | Corrupción de información de grupos. |
| R20 | Vulnerabilidad crítica LGPD | Exposición de datos sensibles de menores. |
| R21 | Falta total financiamiento | Insolvencia total del proyecto. |
| R22 | Rechazo masivo instituciones | Rechazo total del cambio tecnológico. |
| R23 | Competidor bien financiado | Competidor con mejor financiamiento. |
| R24 | Pérdida total BD | Fallos graves causando pérdida completa. |
| R25 | Cero usuarios post-lanzamiento | Falta total de adopción en mercado. |

## 4.2 Matriz de Probabilidad e Impacto

* _Imagen de guia:_
<img width="611" height="248" alt="image" src="https://github.com/user-attachments/assets/44c4bd38-832e-42e0-89b0-55c4bcdee982" />

* _Matriz Notion Flow:_ 
<img width="753" height="151" alt="image" src="https://github.com/user-attachments/assets/eb9f176b-6358-49bb-b6f6-ffc3cbd09846" />

## 4.3  Matriz RACI - Gestión de Riesgos

| Actividad de Gestión de Riesgos | Scrum Master| Product Owner| Tech Lead| Equipo de Desarrollo | Docentes| Cliente |
|---|---|---|---|---|---|---|
| **1. Identificar riesgos** | R | A | C | C | C | I |
| **2. Analizar probabilidad e impacto** | A | C | R | C | C | I |
| **3. Priorizar riesgos** | R | A | C | C | C | I |
| **4. Diseñar planes de mitigación** | R | C | A | C | C | C |
| **5. Implementar controles de riesgo** | C | I | A | R | C | C |
| **6. Monitorear riesgos** | A | C | R | C | C | I |
| **7. Comunicar cambios de riesgo** | R | A | C | C | C | I |
| **8. Revisar matriz de riesgos** | R | A | C | I | C | I |
| **9. Escalar riesgos críticos** | R | A | C | I | C | I |
| **10. Reportar estado de riesgos** | R | A | C | C | C | I |

### 4.3.1 Descripción de Responsabilidades

####  _Scrum Master_
- **Responsible (R)**: Facilita reuniones de identificación, análisis y monitoreo de riesgos
- **Accountable (A)**: Asegura que el proceso de gestión de riesgos se sigue correctamente
- **Consulted (C)**: Perspectiva sobre impacto en el proceso Scrum

####  _Product Owner_
- **Accountable (A)**: Responsable final de los riesgos relacionados con requerimientos y visión del producto
- **Responsible (R)**: Prioriza y comunica riesgos al equipo
- **Consulted (C)**: Opinión sobre viabilidad y impacto de mitigaciones
- **Informed (I)**: Recibe notificaciones de estado

####  _Tech Lead_
- **Responsible (R)**: Analiza riesgos técnicos y propone soluciones técnicas
- **Accountable (A)**: Responsable de implementar controles técnicos
- **Consulted (C)**: Opinión experta en arquitectura y seguridad

####  _Equipo de Desarrollo_
- **Responsible (R)**: Implementa controles de riesgo identificados
- **Consulted (C)**: Opinión técnica sobre factibilidad y esfuerzo
- **Informed (I)**: Recibe actualizaciones sobre riesgos que afectan desarrollo

####  _Docentes_
- **Consulted (C)**: Proporcionan feedback sobre riesgos operacionales y de usabilidad
- **Responsible (R)**: Implementan controles de uso en instituciones
- **Informed (I)**: Notificaciones sobre riesgos que afectan enseñanza

####  _Cliente_
- **Consulted (C)**: Proporcionan feedback sobre riesgos del negocio y adopción
- **Informed (I)**: Notificaciones sobre riesgos críticos que afectan servicio
- **Responsible (R)**: Responsables de adopción y operación de la plataforma

---

