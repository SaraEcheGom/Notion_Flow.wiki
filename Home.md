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


## 4.4 Estrategias de Mitigación 

### Cambios menores en UI
 
El riesgo de cambios menores en UI presenta una severidad baja, con probabilidad segura e impacto despreciable. Este riesgo se refiere a cambios cosméticos en colores o iconos que no afectan la funcionalidad del sistema. Los responsables RACI son el Tech Lead como responsable y el Equipo de Desarrollo como ejecutor. La estrategia de mitigación se basa en mantener un design system consistente, implementar pruebas visuales automáticas y realizar code review de todos los cambios UI. Las acciones específicas incluyen crear un design system estándar en Figma, automatizar pruebas de regresión visual en el CI/CD pipeline y revisar todos los cambios antes de hacer merge al repositorio principal. Esta estrategia se implementa de forma continua durante todo el proyecto.

### Retrasos leves en reuniones

El riesgo de retrasos leves en reuniones tiene severidad moderada, con probabilidad segura e impacto marginal. Se refiere a reuniones que se extienden unos minutos más de lo planeado, lo que puede afectar la productividad del equipo. El Scrum Master es responsable de ejecutar esta mitigación mientras que el Equipo de Desarrollo es consultado. La estrategia incluye establecer horarios fijos para las reuniones, crear agendas claras 24 horas antes, establecer una duración máxima de 1 hora y usar un timer visible. Las acciones específicas son publicar un calendario semanal de reuniones, enviar la agenda por email 24 horas antes, y registrar las decisiones en un acta formal. Esta actividad se revisa en cada reunión.

### Errores en documentación

El riesgo de errores en documentación presenta severidad moderada, con probabilidad segura e impacto moderado. Se refiere a errores ortográficos o de formato en documentos técnicos que pueden confundir al equipo. El Tech Lead es consultado mientras que el Equipo de Desarrollo es responsable. La estrategia de mitigación incluye establecer un proceso de revisión documentado, implementar spell checker automático y usar templates estándar para toda la documentación. Las acciones específicas son implementar un Markdown linter en el repositorio, designar un revisor de documentación por sprint, usar herramientas como Grammarly e implementar un checklist de documentación. Esta estrategia se implementa en cada commit al repositorio.

###  Falla temporal servidor

El riesgo de falla temporal del servidor presenta severidad extrema, con probabilidad segura e impacto catastrófico. Se refiere a caídas breves de AWS que se recuperan automáticamente pero que afectan la disponibilidad del servicio. El Tech Lead es accountable mientras que el Equipo de Desarrollo es responsable de ejecutar. La estrategia incluye implementar redundancia en AWS mediante Multi-AZ deployment, configurar auto-scaling automático, establecer alertas en tiempo real y mantener un SLA de 99.5%. Las acciones son usar AWS Multi-AZ deployment, configurar Auto Scaling Groups, crear CloudWatch alerts y probar failover mensualmente. La implementación se realiza en el Sprint 2 y se prueba mensualmente.

###  Error crítico en deploy

El riesgo de error crítico en deploy presenta severidad extrema, con probabilidad segura e impacto catastrófico. Se refiere a errores graves durante el despliegue que afectan servicios críticos del sistema. El Tech Lead es accountable y el Equipo de Desarrollo es responsable. La estrategia de mitigación incluye implementar CI/CD con tests automáticos, rollback automático en caso de error, usar canary deployments y monitoreo en tiempo real. Las acciones específicas son usar GitHub Actions para CI/CD, lograr 100% test coverage en código crítico, implementar canary deployments que escalen de 5% a 50% a 100%, y configurar rollback automático. La implementación inicia en Sprint 1 y continúa de forma continua.

###  Falta memoria caché

El riesgo de falta memoria caché presenta severidad baja, con probabilidad muy probable e impacto despreciable. Se refiere a ausencia de datos en caché que causa reloads innecesarios. El Tech Lead es accountable y el Equipo de Desarrollo es responsable de ejecutar. La estrategia incluye implementar Redis para almacenamiento en caché, configurar políticas de expiración automática y monitorear el uso de memoria en tiempo real. Las acciones específicas son integrar Redis desde el Sprint 1, configurar TTL máximo de 24 horas en los datos, y crear alertas cuando el uso de memoria exceda 80%. La implementación se completa en el Sprint 1.

### Retrasos sprint 3-5 días

El riesgo de retrasos en el sprint de 3-5 días presenta severidad moderada, con probabilidad muy probable e impacto marginal. Se refiere a extensión moderada del timeline de desarrollo que puede afectar la entrega del MVP. El Scrum Master es responsable de ejecutar y el Product Owner es accountable. La estrategia incluye realizar estimaciones realistas usando técnicas como planning poker, implementar un buffer del 20% en el timeline, identificar tareas críticas al inicio del sprint y hacer seguimiento diario del progreso. Las acciones son usar planning poker para estimaciones, agregar 20% de contingencia a cada sprint, implementar daily standups de 15 minutos y mantener un gráfico burndown actualizado. La revisión es semanal durante los sprints.

###  Pérdida de datos 1-2 usuarios

El riesgo de pérdida de datos de 1-2 usuarios presenta severidad alta, con probabilidad muy probable e impacto moderado. Se refiere a corrupción de información académica de pocos estudiantes que puede afectar su progreso. El Tech Lead es accountable y el Equipo de Desarrollo es responsable. La estrategia incluye implementar backups automáticos diarios, usar transacciones en base de datos, crear logs de cambios de datos y establecer un proceso de recuperación. Las acciones son configurar backups automáticos en AWS S3 diarios, implementar soft deletes en lugar de hard deletes, crear audit trail de cambios y probar restauración mensualmente. La implementación se realiza en Sprint 1.

###  Vulnerabilidad seguridad leve

El riesgo de vulnerabilidad de seguridad leve presenta severidad alta, con probabilidad muy probable e impacto crítico. Se refiere a exposición de datos no sensibles o de prueba que puede comprometer la privacidad. El Tech Lead es accountable y el Equipo de Desarrollo es responsable. La estrategia incluye encriptación AES-256 de datos, implementar autenticación 2FA, realizar pruebas de seguridad regulares y mantener dependencias actualizadas. Las acciones son encriptar datos personales con AES-256, implementar 2FA obligatorio, hacer testing de penetración trimestral y auditar dependencias en Snyk. La implementación inicia en Sprint 1 y el testing se realiza trimestralmente.

### Falla API IA por mas de una hora

El riesgo de falla de API IA por más de 1 hora presenta severidad extrema, con probabilidad muy probable e impacto catastrófico. Se refiere a indisponibilidad prolongada de servicios Claude/OpenAI que detiene la generación de resúmenes y cuestionarios. El Tech Lead es accountable y el Equipo de Desarrollo es responsable. La estrategia incluye implementar fallback a múltiples APIs, usar caché inteligente de respuestas, crear generador offline y notificar a usuarios. Las acciones son configurar fallback Claude→OpenAI→Cohere, mantener caché de últimas 1000 respuestas, crear generador simple offline y enviar notificaciones por email. La implementación se realiza en Sprints 1-2.

###  Salida desarrollador junior

El riesgo de salida de un desarrollador junior presenta severidad baja, con probabilidad posible e impacto despreciable. Se refiere a rotación de personal no crítica durante el desarrollo que puede afectar productividad. El Scrum Master es accountable y el Product Owner es consultado. La estrategia incluye documentación exhaustiva de código, pair programming 2 veces por semana, mantener salarios competitivos y crear ambiente de trabajo positivo. Las acciones son documentar código con docstrings en cada función, realizar sesiones de pair programming los lunes y miércoles, hacer encuestas de satisfacción mensuales y realizar transferencia de conocimiento trimestral. Esta estrategia se implementa de forma continua.

###  Integración parcial sistemas

El riesgo de integración parcial con sistemas presenta severidad moderada, con probabilidad posible e impacto marginal. Se refiere a conexión limitada con sistemas educativos existentes que puede afectar interoperabilidad. El Tech Lead es accountable y el Cliente es consultado. La estrategia incluye analizar APIs de sistemas existentes, crear adapters modulares, documentar especificaciones de integración y realizar pruebas de integración. Las acciones son investigar APIs de SIEDs comunes, diseñar arquitectura modular para integraciones, crear mock servers para testing y documentar especificaciones en OpenAPI. La implementación se realiza en un sprint de integración específico.

###  Brecha digital zona rural

El riesgo de brecha digital en zona rural presenta severidad alta, con probabilidad posible e impacto moderado. Se refiere a conectividad insuficiente en algunos colegios que impide acceso a la plataforma. El Product Owner es accountable y el Tech Lead es consultado. La estrategia incluye optimizar para conexiones lentas, implementar modo offline, reducir tamaño de datos y usar CDN. Las acciones son crear Progressive Web App (PWA), implementar sincronización offline/online, comprimir imágenes automáticamente, usar CDN para contenido estático y crear versión ultra-ligera para móvil. La implementación se realiza en Sprints 2-3.

###  Competidor menor emerge

El riesgo de competidor menor que emerge presenta severidad alta, con probabilidad posible e impacto crítico. Se refiere a nuevo competidor con características similares que puede capturar mercado. El Product Owner es accountable y los Docentes son responsables de ejecutar. La estrategia incluye validación piloto, feedback loop continuo, marketing dirigido y demostraciones en colegios. Las acciones son seleccionar 3-5 colegios piloto en Q1, realizar focus groups mensuales, crear marketing por rol (docente, directivo) y hacer demostraciones en 10+ colegios. La frecuencia es pre-lanzamiento semanal y semanal durante operación.

###  Cero usuarios post-lanzamiento

El riesgo de cero usuarios post-lanzamiento presenta severidad extrema, con probabilidad posible e impacto catastrófico. Se refiere a falta total de adopción en el mercado que lleva al fracaso del proyecto. El Product Owner es accountable, los Docentes son responsables y el Cliente es consultado. La estrategia incluye validación exhaustiva con colegios piloto, feedback loop continuo, plan de pivotaje documentado y financiamiento de escala. Las acciones son lanzar solo con 5+ colegios validados, realizar focus groups semanales pre-lanzamiento, documentar plan de pivotaje y pre-asignar presupuesto de marketing. La frecuencia es semanal pre-lanzamiento y diaria post-lanzamiento.

###  Rechazo de algunos docentes

El riesgo de rechazo de algunos docentes presenta severidad baja, con probabilidad poco probable e impacto despreciable. Se refiere a resistencia moderada de docentes al cambio tecnológico. El Product Owner es accountable y los Docentes son consultados. La estrategia incluye capacitación continua, canal de feedback directo, interfaz intuitiva y soporte técnico dedicado. Las acciones son crear webinars de capacitación mensuales, desarrollar manuales de usuario en PDF y video, establecer chat de soporte 24/7 y realizar focus groups con docentes. La implementación es pre-lanzamiento y post-lanzamiento.

###  Retrasos 2-4 semanas

El riesgo de retrasos de 2-4 semanas presenta severidad moderada, con probabilidad poco probable e impacto marginal. Se refiere a extensión significativa en el timeline del proyecto que puede afectar cumplimiento. El Scrum Master es responsable y el Product Owner es accountable. La estrategia incluye priorizar core del MVP, crear roadmap detallado, identificar riesgos técnicos al inicio y mantener 20% de reserva. Las acciones son definir funcionalidades core vs nice-to-have, crear roadmap con Gantt chart, hacer risk assessment técnico en semana 1 y reservar 1 sprint de contingencia. La frecuencia es semanal.

###  Falla API IA por tiempo leve

El riesgo de falla de API IA por 30 minutos presenta severidad alta, con probabilidad poco probable e impacto moderado. Se refiere a indisponibilidad temporal de Claude/OpenAI que afecta funcionalidades de IA. El Tech Lead es accountable y el Equipo de Desarrollo es responsable. La estrategia incluye fallback a segunda API, caché de respuestas, monitoreo 24/7 y SLA con proveedores. Las acciones son configurar fallback Claude→OpenAI, implementar caché inteligente de respuestas, crear alertas en tiempo real y mantener SLA con proveedores. La implementación se realiza en Sprint 1.

###  Pérdida datos múltiples usuarios

El riesgo de pérdida de datos de múltiples usuarios presenta severidad alta, con probabilidad poco probable e impacto crítico. Se refiere a corrupción de información de grupos de estudiantes que afecta gravemente su aprendizaje. El Tech Lead es accountable y el Equipo de Desarrollo es responsable. La estrategia incluye backups redundantes en múltiples regiones, replicación de datos en tiempo real y pruebas de restauración. Las acciones son configurar backups en us-east-1 y sa-east-1, implementar replicación RDS Multi-AZ y probar restauración cada 30 días. La implementación se realiza en Sprint 1.

###  Vulnerabilidad crítica LGPD

El riesgo de vulnerabilidad crítica LGPD presenta severidad extrema, con probabilidad poco probable e impacto catastrófico. Se refiere a exposición de datos sensibles de menores que viola leyes de protección de datos. El Tech Lead es accountable y el Product Owner es consultado. La estrategia incluye encriptación end-to-end, compliance LGPD/COPPA desde el inicio, auditorías de seguridad y seguro de ciberseguridad. Las acciones son encriptar datos en tránsito y reposo con AES-256, implementar data privacy by design, realizar auditoría de penetración pre-lanzamiento y contratar seguro ciberseguridad. La implementación se realiza en Sprint 1.

### Falta total financiamiento

El riesgo de falta total de financiamiento presenta severidad baja, con probabilidad rara e impacto despreciable. Se refiere a insolvencia total del proyecto que impide continuidad. El Product Owner es accountable. La estrategia incluye buscar diversas fuentes de financiamiento, crear modelo de negocio sostenible, presentar a inversionistas ángeles y aplicar a programas de aceleración. Las acciones son identificar 10+ inversionistas potenciales, desarrollar pitch deck profesional, aplicar a aceleradoras (Startup Colombia, SENA) y buscar subvenciones de MinTIC. La frecuencia es trimestral.

###  Competidor bien financiado

El riesgo de competidor bien financiado presenta severidad moderada, con probabilidad rara e impacto marginal. Se refiere a competidor con mejor financiamiento y más características que puede dominat el mercado. El Product Owner es accountable y el Cliente es consultado. La estrategia incluye diferenciarse en contexto rural, proteger propiedad intelectual, crear alianzas estratégicas e innovación continua. Las acciones son registrar marca y dominio, patentar modelo pedagógico, crear 5+ alianzas con colegios e implementar features nuevas trimestralmente. La frecuencia es mensual.

###  Rechazo masivo instituciones

El riesgo de rechazo masivo de instituciones presenta severidad moderada, con probabilidad posible e impacto moderado. Se refiere a rechazo total del cambio tecnológico por directivos que impide adopción. El Product Owner es accountable y el Tech Lead es consultado. La estrategia incluye monitorear mercado regularmente, mantener ventaja tecnológica, crear community de usuarios e innovación constante. Las acciones son análisis de competencia mensual, implementar features nuevas trimestralmente, crear comunidad en WhatsApp/Discord y publicar casos de éxito. La frecuencia es mensual.

###  Cambios regulatorios LGPD

El riesgo de cambios regulatorios LGPD presenta severidad moderada, con probabilidad rara e impacto moderado. Se refiere a nuevas leyes que requieren rediseño de arquitectura y procesos. El Tech Lead es accountable y el Product Owner es consultado. La estrategia incluye mantenerse actualizado en normativa, implementar compliance desde el inicio, contratar asesor legal y realizar auditorías. Las acciones son suscribirse a alertas de LGPD, implementar data privacy by design, contratar asesor legal en Q1 y hacer auditoría cada 6 meses. La frecuencia es trimestral.

###  Pérdida total BD 

El riesgo de pérdida total de base de datos más quiebra presenta severidad extrema, con probabilidad rara e impacto catastrófico. Se refiere a fallos graves que causan pérdida completa de información y colapso del proyecto. El Tech Lead es accountable y el Product Owner es consultado. La estrategia incluye backups redundantes en 3+ regiones, disaster recovery plan documentado, plan financiero de contingencia y seguro de responsabilidad. Las acciones son configurar backups en 3 regiones geográficas, probar recuperación cada mes, mantener RTO < 4 horas, asegurar 6 meses de runway financiero y documentar plan de disaster recovery completo. La implementación se realiza en Sprint 1 con pruebas mensuales.

---
# 6. Viabilidad del Proyecto

## 6.1 Análisis de Viabilidad

### 6.1.1 Viabilidad Técnica

Notion Flow es técnicamente viable gracias a la madurez de las tecnologías seleccionadas y a la experiencia del equipo en su uso.

**Stack tecnológico consolidado:**
El backend está construido sobre ASP.NET Core (.NET), uno de los frameworks más robustos y ampliamente soportados del mercado. La app móvil usa .NET MAUI, lo que permite una base de código unificada para iOS y Android. La base de datos PostgreSQL es una solución madura, gratuita y de alto rendimiento. Todos estos componentes tienen comunidades activas, documentación extensa y soporte garantizado a largo plazo.

**Infraestructura escalable:**
El sistema se despliega mediante Docker y docker-compose, lo que facilita la reproducibilidad del entorno y el despliegue en cualquier proveedor de nube pública (AWS, Azure, Google Cloud). La arquitectura modular por servicios permite escalar componentes de forma independiente según la demanda.

**Integración de IA:**
La integración con APIs externas de inteligencia artificial (Claude/OpenAI) está técnicamente demostrada y documentada. El sistema incluye mecanismos de fallback entre proveedores, lo que garantiza resiliencia ante interrupciones del servicio.

**Evidencia del Sprint 3:**
El MVP fue desarrollado e implementado exitosamente. Se ejecutaron 21 pruebas unitarias automatizadas con xUnit y Moq, distribuidas en dos controladores: AuthController (8 pruebas) y CoursesController (13 pruebas). Todas pasaron sin fallos, cubriendo los flujos criticos del sistema: registro por roles, autenticacion con JWT, creacion de cursos, inscripcion de estudiantes, registro y actualizacion de notas, evaluaciones y publicacion de contenidos.

**Limitaciones técnicas identificadas y mitigadas:**
- La conectividad en zonas rurales puede afectar el rendimiento: se planificó una versión PWA optimizada para redes lentas.
- La dependencia de APIs de IA externas supone un costo variable: se diseñó un sistema de caché inteligente para reducir llamadas redundantes.

### 6.1.2 Viabilidad Operativa

La viabilidad operativa de Notion Flow es sólida, respaldada por la necesidad real del contexto educativo objetivo y por la estructura organizacional del equipo.

**Adopción por parte de los usuarios:**
Las pruebas de usabilidad realizadas con 6 participantes (3 estudiantes y 3 docentes) arrojaron una tasa de éxito en tareas superior al 80% y una satisfacción promedio de 4.1/5. Esto confirma que la curva de aprendizaje de la plataforma es adecuada para el perfil tecnológico del público objetivo (estudiantes de 10 a 17 años en contexto rural). Los participantes mostraron disposición positiva a adoptar la herramienta en su vida académica cotidiana.

**Capacidad del equipo:**
El equipo cuenta con los roles necesarios para la operación: Product Owner (gestión de producto y relación con el cliente), Scrum Master (coordinación y procesos), y dos desarrolladores (mantenimiento técnico). Esta estructura es suficiente para operar el MVP en su fase inicial con el colegio piloto.

**Gestión del cambio:**
Se desarrolló un Manual de Usuario completo, accesible para estudiantes y docentes sin conocimientos técnicos previos. La interfaz fue validada mediante pruebas de usabilidad y ajustada en función de los hallazgos, reduciendo las barreras de adopción. Adicionalmente, se contempla capacitación inicial en la institución.

**Modelo de soporte:**
Para la fase inicial, el equipo de desarrollo actuará como soporte técnico directo. En la fase de escalamiento, se incorporará un rol de Community Manager/Soporte técnico (contemplado en el presupuesto operativo a $2.000.000/mes).

**Riesgos operativos gestionados:**
Los principales riesgos identificados rechazo de docentes, brecha digital, y falta de adopción cuentan con estrategias de mitigación documentadas en la sección 4 de este caso de negocio. La validación con usuarios reales durante el Sprint 3 redujo significativamente el riesgo de rechazo.

### 6.1.3 Análisis Costo-Beneficio

**Costos del proyecto (fase de desarrollo 5 meses):**

| Rubro | Total |
|---|---|
| Personal (4 integrantes × 5 meses) | $46.000.000 |
| APIs de IA | $840.000 |
| Infraestructura y herramientas | $0 (créditos/gratuito) |
| Otros (transporte, materiales, publicidad, contingencia) | $3.032.000 |
| **Total pre-operación** | **$37.872.000** |

*Nota: los salarios del equipo están contabilizados a valor de mercado para profesionales junior en Colombia. En la práctica académica, estos costos son asumidos como parte del proyecto de grado.*

**Costos operativos mensuales (post-lanzamiento):**
- Costo fijo mensual: $48.620.000
- Costo variable por usuario: $16.800/mes

**Punto de equilibrio:**
Con un modelo de suscripción institucional de $15.000 COP por estudiante activo al mes, el punto de equilibrio se alcanza con aproximadamente 3.500 estudiantes activos. Considerando que el mercado objetivo inicial es un colegio piloto con 300-1.500 estudiantes, la viabilidad financiera en el corto plazo depende de la expansión a múltiples instituciones o de alianzas con entidades como el Ministerio de Educación o el SENA.

**Beneficios cuantificables:**
- Reducción del tiempo de preparación de material de estudio por parte de docentes: estimado en 2-3 horas semanales.
- Aumento proyectado en tasas de aprobación: estudios de EdTech en contextos similares reportan mejoras del 15-25% en rendimiento académico con uso de plataformas digitales de práctica.
- Reducción del costo de fotocopias y material físico: estimado en $50.000-$100.000 COP mensuales por docente.

**Beneficios no cuantificables:**
- Modernización del proceso educativo en una comunidad con brecha digital.
- Desarrollo de competencias digitales en estudiantes de zonas rurales.
- Datos académicos estructurados que permiten tomar decisiones pedagógicas informadas.
- Posicionamiento de la institución como referente de innovación educativa en su región.

---

## 6.2 Conclusión del Caso de Negocio

Notion Flow es un proyecto **viable técnica, operativa y estratégicamente**.

Desde el punto de vista técnico, el MVP desarrollado a lo largo de los tres sprints demuestra que las tecnologías seleccionadas son adecuadas para el contexto de uso y que el equipo tiene la capacidad de implementarlas de forma funcional y estable. La arquitectura modular, el uso de contenedores Docker y el despliegue en nube pública garantizan que la solución puede mantenerse y escalarse.

Desde el punto de vista operativo, las pruebas de usabilidad confirman que la plataforma es accesible para el público objetivo. La tasa de éxito de tareas superior al 80% y la satisfacción promedio de 4.1/5 son indicadores positivos de adopción. El Manual de Usuario y la capacitación planificada refuerzan la probabilidad de una implementación exitosa en la institución.

Desde el punto de vista financiero, si bien los costos operativos son significativos para una etapa inicial, el modelo de negocio tiene potencial de escala. El valor diferencial de Notion Flow enfocado específicamente en contextos educativos con brecha digital, con integración de IA y seguimiento académico le otorga una ventaja competitiva respecto a soluciones genéricas como Notion AI, NotebookLM o Kahoot.

El análisis de riesgos realizado demuestra que los riesgos más críticos (pérdida de datos, vulnerabilidades de seguridad, falla de APIs) cuentan con estrategias de mitigación concretas y técnicamente implementadas. Los riesgos de mercado (rechazo, competencia) son manejables con una estrategia de validación continua con usuarios reales.

En conclusión, Notion Flow no solo resuelve un problema real y desatendido en el sistema educativo colombiano, sino que lo hace con una solución técnicamente sólida, validada con usuarios y con un modelo de crecimiento escalable. Se recomienda proceder con la implementación piloto en la institución objetivo y evaluar la expansión a nuevas instituciones durante el primer año de operación.

---
# Manual de Usuario Notion Flow

**Versión:** 1.0
**Fecha:** Mayo 2026
**Aplicación:** Notion Flow Plataforma Educativa con Inteligencia Artificial

---

## ¿Qué es Notion Flow?

Notion Flow es una aplicación educativa que te ayuda a organizar tus materias, estudiar con el apoyo de inteligencia artificial, practicar con quizzes automáticos y hacer seguimiento de tu progreso académico. Está diseñada para estudiantes y docentes de colegios que quieren mejorar su experiencia de aprendizaje de forma digital.

---

# PARTE 1 GUÍA PARA ESTUDIANTES

## Paso 1: Ingresar a la aplicación

1. Abre la aplicación Notion Flow en tu celular o computador.
2. Verás la pantalla de inicio de sesión.
3. Ingresa tu **correo institucional** (el que te dio el colegio).
4. Ingresa tu **contraseña**.
5. Toca el botón **"Iniciar sesión"**.

> **¿Olvidaste tu contraseña?** Toca el enlace "¿Olvidaste tu contraseña?" y sigue las instrucciones que llegarán a tu correo.

---

## Paso 2: Conocer el menú principal

Una vez que ingreses, verás el menú principal con estas secciones:

| Sección | ¿Para qué sirve? |
|---|---|
| **Inicio** | Resumen de tus actividades recientes y pendientes |
| **Mis Materias** | Lista de los cursos a los que estás inscrito |
| **Apuntes** | Tus notas y apuntes personales por tema |
| **Quizzes** | Evaluaciones y cuestionarios de práctica |
| **Mi Progreso** | Tu historial de resultados y avance académico |
| **Asistente IA** | Chat con inteligencia artificial para resolver dudas |

---

## Paso 3: Ver tus materias y temas

1. Toca **"Mis Materias"** en el menú.
2. Verás la lista de cursos en los que estás inscrito.
3. Toca el nombre de una materia para ver su contenido.
4. Dentro de la materia, encontrarás los **temas** publicados por tu profesor.
5. Toca un tema para ver su descripción y los recursos adjuntos (documentos, imágenes, enlaces).

> Puedes marcar un tema como **"En progreso"** o **"Completado"** tocando el ícono de estado al lado del título.

---

## Paso 4: Acceder a recursos de un tema

1. Entra a una materia y selecciona un tema.
2. Desplázate hacia abajo para ver la sección **"Recursos"**.
3. Aquí encontrarás archivos PDF, imágenes o enlaces que tu profesor publicó.
4. Toca el recurso para abrirlo o descargarlo.

---

## Paso 5: Crear y gestionar apuntes

Los apuntes son notas personales que puedes crear para cada tema.

**Para crear un apunte:**
1. Entra al tema sobre el que quieres tomar apuntes.
2. Toca el botón **"+" (Nuevo apunte)** en la esquina inferior derecha.
3. Escribe el **título** de tu apunte.
4. Escribe el **contenido** de tu nota en el campo de texto.
5. Si quieres adjuntar una imagen o archivo, toca el ícono de **clip **.
6. Toca **"Guardar"** cuando termines.

**Para editar un apunte existente:**
1. Ve a **"Apuntes"** en el menú principal.
2. Busca el apunte que quieres editar.
3. Tócalo para abrirlo.
4. Toca el ícono de **lápiz ** para editar.
5. Realiza tus cambios y toca **"Guardar"**.

**Para eliminar un apunte:**
1. Abre el apunte.
2. Toca el ícono de **tres puntos ⋮** en la esquina superior derecha.
3. Selecciona **"Eliminar"** y confirma.

---

## Paso 6: Presentar un quiz

Los quizzes son evaluaciones de práctica creadas por tu profesor.

1. Ve a **"Quizzes"** en el menú principal, o búscalos dentro del tema correspondiente.
2. Verás los quizzes disponibles con su nombre, número de preguntas y fecha límite.
3. Toca el quiz que quieres presentar.
4. Lee las instrucciones y toca **"Comenzar"**.
5. Responde cada pregunta:
 - **Selección múltiple:** toca la opción correcta.
 - **Verdadero/Falso:** toca la opción correspondiente.
 - **Respuesta corta:** escribe tu respuesta en el campo de texto.
6. Usa los botones **"Anterior"** y **"Siguiente"** para navegar entre preguntas.
7. Cuando termines todas las preguntas, toca el botón **"Enviar respuestas"** al final.
8. Verás tu puntaje inmediatamente para preguntas objetivas.

> **Importante:** Una vez que envíes el quiz, no podrás modificar tus respuestas. Revisa bien antes de enviar.

---

## Paso 7: Revisar tu progreso

1. Toca **"Mi Progreso"** en el menú.
2. Verás un resumen de tu desempeño en cada materia.
3. Podrás ver:
 - **Puntajes** de cada quiz presentado.
 - **Historial de intentos** (fecha, puntaje, número de intento).
 - **Progreso por tema** (pendiente, en progreso, completado).

---

## Paso 8: Usar el Asistente de IA

El asistente de inteligencia artificial puede ayudarte a entender los temas de tus materias.

1. Entra al tema sobre el que tienes dudas.
2. Toca el botón **"Preguntar a la IA "**.
3. Escribe tu pregunta en el chat. Por ejemplo:
 - *"¿Puedes explicarme qué es la fotosíntesis?"*
 - *"Dame un ejemplo de la ley de Newton"*
 - *"Hazme 3 preguntas de práctica sobre este tema"*
4. La IA responderá usando el contenido del tema.
5. Puedes seguir haciendo preguntas en el mismo chat.
6. El historial del chat se guarda automáticamente.

> **Tip:** La IA funciona mejor cuando tus preguntas están relacionadas con el tema que estás estudiando. ¡Sé específico en tus preguntas!

---

## Paso 9: Actualizar tu perfil

1. Toca el ícono de **perfil ** en la esquina superior.
2. Toca **"Editar perfil"**.
3. Puedes actualizar tu nombre, foto de perfil y grado/curso.
4. Toca **"Guardar cambios"**.

---

# PARTE 2 GUÍA PARA DOCENTES

## Paso 1: Ingresar a la aplicación

1. Abre Notion Flow en tu celular, computador o tablet.
2. Ingresa tu **correo institucional** y **contraseña**.
3. Toca **"Iniciar sesión"**.

> Como docente, tendrás acceso a funcionalidades adicionales en comparación con los estudiantes.

---

## Paso 2: Conocer el panel del docente

El menú principal del docente incluye:

| Sección | ¿Para qué sirve? |
|---|---|
| **Inicio** | Resumen de actividad reciente de tus cursos |
| **Mis Cursos** | Lista de los cursos/grupos que gestionas |
| **Crear tema** | Publicar nuevo contenido para un curso |
| **Crear Quiz** | Diseñar evaluaciones de práctica |
| **Seguimiento** | Ver el progreso y puntajes de tus estudiantes |

---

## Paso 3: Crear un curso o grupo

1. Ve a **"Mis Cursos"** y toca el botón **"+ Nuevo Curso"**.
2. Completa los campos:
 - **Nombre del curso:** ej. "Matemáticas 8°"
 - **Descripción:** breve descripción de la materia
 - **Grado/Grupo:** ej. "Octavo A"
3. Toca **"Crear"**.
4. Una vez creado, puedes empezar a añadir estudiantes y publicar contenido.

> El administrador del sistema puede encargarse de matricular estudiantes a tu curso si prefieres.

---

## Paso 4: Publicar un tema

1. Entra a tu curso y toca **"+ Nuevo Tema"**.
2. Completa la información:
 - **Título del tema:** ej. "Ecuaciones de primer grado"
 - **Descripción:** explicación breve de lo que cubre el tema
 - **Fecha de publicación:** se completa automáticamente con la fecha de hoy
3. Para adjuntar recursos, toca el ícono de **clip ** y selecciona:
 - Un archivo PDF o imagen desde tu dispositivo, o
 - Un enlace web externo
4. Puedes adjuntar varios recursos.
5. Toca **"Publicar"** cuando esté listo.

> Los estudiantes recibirán una notificación automática cuando publiques un nuevo tema.

---

## Paso 5: Crear un quiz

1. Entra al tema al que quieres añadir un quiz.
2. Toca **"+ Crear Quiz"**.
3. Configura el quiz:
 - **Título:** ej. "Quiz Ecuaciones Semana 3"
 - **Duración:** en minutos (ej. 30 minutos)
 - **Número de intentos permitidos:** ej. 2
 - **Fecha de cierre:** fecha límite para presentarlo

**Agregar preguntas:**

4. Toca **"+ Agregar pregunta"**.
5. Elige el tipo de pregunta:

 **Opción múltiple:**
 - Escribe el enunciado de la pregunta.
 - Escribe entre 3 y 4 opciones de respuesta.
 - Toca el círculo al lado de la **opción correcta** para marcarla.
 - Puedes agregar una explicación que se mostrará al estudiante después del quiz.

 **Verdadero/Falso:**
 - Escribe el enunciado.
 - Selecciona si la afirmación es verdadera o falsa.

 **Respuesta corta:**
 - Escribe la pregunta.
 - Escribe la respuesta esperada (para calificación manual posterior).

6. Toca **"Agregar"** para guardar cada pregunta.
7. Repite el paso anterior para todas las preguntas que necesites.
8. Cuando termines, toca **"Publicar Quiz"**.

> Las preguntas de opción múltiple y verdadero/falso se califican automáticamente. Las de respuesta corta requieren revisión manual del docente.

---

## Paso 6: Calificar respuestas cortas

1. Ve a **"Seguimiento"** y selecciona el quiz.
2. Verás la lista de estudiantes que lo presentaron.
3. Toca el nombre de un estudiante para ver sus respuestas.
4. Para las preguntas de respuesta corta, verás el campo de calificación manual.
5. Ingresa el puntaje correspondiente y toca **"Guardar"**.

---

## Paso 7: Ver el progreso de tus estudiantes

1. Toca **"Seguimiento"** en el menú principal.
2. Selecciona el curso que quieres revisar.
3. Verás el **dashboard del curso** con:
 - Progreso promedio por tema.
 - Puntajes promedio en quizzes.
 - Lista de estudiantes con su desempeño individual.
4. Toca el nombre de un estudiante para ver su detalle: puntajes por quiz, número de intentos, temas completados.
5. Para exportar un reporte, toca el botón **"Exportar"** y elige el formato (CSV o PDF).

---

## Paso 8: Editar o archivar un tema

**Para editar:**
1. Entra al tema.
2. Toca el ícono de **tres puntos ⋮** en la esquina superior.
3. Selecciona **"Editar"**, haz tus cambios y toca **"Guardar"**.

**Para archivar:**
1. Toca los **tres puntos ⋮** del tema.
2. Selecciona **"Archivar"**.
3. El tema dejará de ser visible para los estudiantes pero se conservará en tu historial.

---

# PARTE 3 GUÍA PARA ADMINISTRADORES

## Funciones del administrador

El administrador gestiona los usuarios, cursos y configuraciones globales del sistema.

**Gestión de usuarios:**
1. Ve a **"Usuarios"** en el panel de administración.
2. Puedes **crear, editar, desactivar o eliminar** cuentas de estudiantes, docentes u otros administradores.
3. Usa el botón **"+ Nuevo Usuario"** para crear una cuenta.
4. Completa nombre, correo, contraseña temporal y rol (Estudiante / Docente / Administrador).
5. Toca **"Crear"**.

**Gestión de cursos y matrículas:**
1. Ve a **"Cursos"** en el panel.
2. Puedes crear cursos, asignar profesores y matricular o desmatricular estudiantes.
3. Para matricular estudiantes, entra al curso, ve a la pestaña **"Estudiantes"** y toca **"+ Matricular"**.

**Configuración del sistema:**
1. Ve a **"Configuración"**.
2. Aquí puedes ajustar políticas globales como:
 - Número máximo de intentos en quizzes.
 - Habilitación/deshabilitación del módulo de IA por curso.
 - Configuración de notificaciones.

---

# PARTE 4 PREGUNTAS FRECUENTES

**¿Puedo usar Notion Flow sin conexión a internet?**
Por el momento, Notion Flow requiere conexión a internet para funcionar. Se recomienda tener conexión WiFi o datos móviles al usarla.

**¿Mis apuntes se pueden perder?**
No. Todos los apuntes se guardan automáticamente en la nube. Puedes acceder a ellos desde cualquier dispositivo.

**¿Cuántas veces puedo presentar un quiz?**
Depende de lo que haya configurado tu profesor. El número máximo de intentos está visible antes de empezar el quiz.

**¿La IA puede responderme cualquier pregunta?**
El asistente de IA está diseñado para responder preguntas relacionadas con los temas de tus materias. No responde preguntas fuera del contexto académico.

**¿Qué hago si tengo un problema técnico?**
Contacta a tu docente o al administrador del sistema en tu institución.

**¿Cómo recupero mi contraseña?**
En la pantalla de inicio de sesión, toca **"¿Olvidaste tu contraseña?"** e ingresa tu correo. Recibirás un enlace para restablecerla.

---

# PARTE 5 GLOSARIO

| Término | Significado |
|---|---|
| **Materia / Curso** | Asignatura a la que estás inscrito (ej. Matemáticas, Español) |
| **Tema** | Unidad de contenido dentro de una materia |
| **Recurso** | Archivo o enlace que el profesor adjunta a un tema |
| **Quiz** | Evaluación de práctica con preguntas |
| **Intento** | Cada vez que presentas un quiz |
| **Asistente IA** | Chat con inteligencia artificial para ayudarte a estudiar |
| **Apunte** | Nota personal que creas para estudiar un tema |
| **Dashboard** | Panel de resumen con información de tu progreso o el de tus estudiantes |

---


