:::writing{variant="document" id="63821"}
# Registro de prompts – EV09

## 0. Datos del proyecto

- **Proyecto:** Análisis de siniestros viales en Bogotá durante 2025.
- **Aprendiz:** David Vargas Franco
- **Ficha:** 3169901
- **Actividad:** GA1-220501094-01-AA1-EV09.
- **Repositorio:** https://github.com/peaceathome316-Tic/EV06
- **Rama de trabajo:** feature/analytical-report

### Prompt 1. Definición de la pregunta analítica

- **Herramienta:** Claude.
- **Técnica:** Contexto estructurado y descomposición.
- **Objetivo:** Definir el problema de análisis y establecer las preguntas que orientan el proyecto.
- **Prompt reconstruido:**

Actúa como un asistente especializado en ciencia de datos. Estoy desarrollando un proyecto sobre accidentalidad vial en Bogotá durante 2025. Necesito analizar los siniestros viales con heridos o muertos para identificar las horas, los días de la semana y las localidades con mayor ocurrencia, así como las clases de vehículos más involucradas. Ayúdame a estructurar la pregunta analítica principal y sus preguntas secundarias.

- **Verificación:** Se revisó que la pregunta correspondiera con los datos disponibles y con el objetivo general del proyecto.
- **Ajustes:** Se precisó que el análisis se enfocara en siniestros con heridos o muertos durante 2025.

### Prompt 2. Revisión y diccionario de datos

- **Herramienta:** Claude.
- **Técnica:** Rol o persona, contexto estructurado y formato de salida.
- **Objetivo:** Identificar las características de los archivos disponibles y documentar sus variables.

**Prompt reconstruido:**

Actúa como un experto en análisis de datos con Python y Pandas. Estoy trabajando con un proyecto de accidentalidad vial en Bogotá durante 2025. Tengo archivos CSV relacionados con siniestros, vehículos y actores viales. Ayúdame a revisar su estructura, identificar las columnas, los tipos de datos, los valores faltantes y posibles problemas de calidad. También necesito construir un diccionario de datos que describa las variables relevantes para el análisis.

- **Verificación:** Se contrastaron las descripciones y los tipos de datos con los archivos originales.
- **Ajustes:** Se tuvieron en cuenta las relaciones entre los archivos mediante el código del siniestro.

### Prompt 3. Carga y validación de datos

- **Herramienta:** Claude.
- **Técnica:** Rol o persona, contexto estructurado y restricciones.
- **Objetivo:** Cargar los datos procesados y comprobar que estén listos para el análisis.

**Prompt reconstruido:**

Actúa como un científico de datos especializado en Python y Pandas. Necesito cargar los archivos CSV y Parquet del proyecto de accidentalidad vial de Bogotá de 2025. Utiliza rutas relativas para acceder a los archivos. Comprueba las dimensiones de los conjuntos de datos, los tipos de datos, los valores nulos, los registros duplicados y la integridad de las relaciones entre siniestros, vehículos y actores viales. Presenta los resultados de forma organizada y señala cualquier problema que deba corregirse.

- **Verificación:** Se ejecutó el código y se revisaron las dimensiones, los tipos de datos y la integridad de los datos.
- **Ajustes:** Se utilizaron los archivos procesados y validados durante la actividad anterior.

### Prompt 4. Análisis univariado

- **Herramienta:** Claude.
- **Técnica:** Contexto estructurado, descomposición y formato de salida.
- **Objetivo:** Analizar individualmente las variables principales del proyecto e identificar sus frecuencias y comportamientos.

**Prompt reconstruido:**

Actúa como un científico de datos experto en Pandas. Utilizando el conjunto de datos integrado de accidentalidad vial en Bogotá durante 2025, realiza un análisis univariado de las variables relacionadas con la hora del siniestro, el día de la semana, la localidad y las clases de vehículos involucradas. Calcula frecuencias, identifica las categorías con mayor cantidad de registros y presenta los resultados de manera organizada. Explica qué información aporta cada variable para responder la pregunta analítica del proyecto.

- **Verificación:** Se compararon las frecuencias obtenidas con los registros del conjunto de datos.
- **Ajustes:** Se priorizaron las variables relacionadas directamente con la pregunta analítica.

### Prompt 5. Análisis bivariado y segmentación

- **Herramienta:** Claude.
- **Técnica:** Descomposición o encadenamiento, contexto estructurado y formato de salida.
- **Objetivo:** Identificar patrones al relacionar dos o más variables del proyecto.

**Prompt reconstruido:**

Actúa como un científico de datos especializado en análisis exploratorio con Pandas. A partir del conjunto de datos integrado de accidentalidad vial en Bogotá durante 2025, realiza análisis bivariados y segmentados para explorar las relaciones entre la hora, el día de la semana, la localidad y las clases de vehículos involucradas. Utiliza operaciones groupby, agg y pivot_table cuando sean pertinentes. Identifica los grupos con mayor frecuencia y explica los patrones encontrados. Si es posible, revisa también valores atípicos y posibles asociaciones entre variables.

- **Verificación:** Se revisaron los resultados de las agrupaciones y se contrastaron con los datos originales.
- **Ajustes:** Se conservaron las comparaciones que aportaban información útil para responder la pregunta analítica.

### Prompt 6. Visualización de datos

- **Herramienta:** Claude.
- **Técnica:** Rol o persona, formato de salida y restricciones.
- **Objetivo:** Representar gráficamente los resultados del análisis para facilitar su interpretación.

**Prompt reconstruido:**

Actúa como un experto en visualización de datos con Python, Matplotlib y Seaborn. A partir de los resultados del análisis de accidentalidad vial en Bogotá durante 2025, crea visualizaciones claras y adecuadas para representar la distribución de los siniestros por hora, día de la semana y localidad, así como las clases de vehículos involucradas. Utiliza diferentes tipos de gráficos según la naturaleza de las variables. Cada gráfico debe incluir título, nombres de ejes, unidades cuando correspondan y leyendas si son necesarias. Guarda las imágenes en la carpeta reports/figures/.

- **Verificación:** Se revisó que los gráficos se generaran correctamente y que sus títulos y etiquetas fueran comprensibles.
- **Ajustes:** Se seleccionaron gráficos adecuados para comparar frecuencias y distribuciones.

### Prompt 7. Interpretación de resultados y recomendaciones

- **Herramienta:** Claude.
- **Técnica:** Cadena de pensamiento (paso a paso), contexto estructurado y autoverificación o crítica.
- **Objetivo:** Interpretar los resultados obtenidos, responder la pregunta analítica y formular recomendaciones.

**Prompt reconstruido:**

Actúa como un analista de datos especializado en seguridad vial. Utiliza los resultados del análisis de accidentalidad vial en Bogotá durante 2025 para identificar los principales hallazgos. Explica cuáles fueron las horas, los días de la semana y las localidades con mayor cantidad de siniestros, y qué clases de vehículos estuvieron más involucradas. Responde la pregunta analítica principal con base en los datos, formula entre tres y cinco hallazgos relevantes y propone recomendaciones prácticas para la prevención de siniestros viales. No inventes cifras ni conclusiones que no estén respaldadas por los resultados.

- **Verificación:** Se contrastaron las cifras y conclusiones con las tablas y visualizaciones del notebook.
- **Ajustes:** Se diferenciaron los siniestros con víctimas de los registros individuales de personas y vehículos para evitar confundir las cantidades.

### Prompt 8. Elaboración del informe analítico

- **Herramienta:** Claude.
- **Técnica:** Formato de salida, contexto estructurado y refinamiento iterativo.
- **Objetivo:** Organizar los resultados del análisis en un informe técnico y comprensible.

**Prompt reconstruido:**

Actúa como un profesional en ciencia de datos y redacción de informes técnicos. Con base en el análisis de accidentalidad vial en Bogotá durante 2025, estructura un informe analítico que incluya portada, resumen ejecutivo, pregunta de investigación, descripción de los datos, metodología, resultados, hallazgos principales, recomendaciones, limitaciones y conclusiones. Utiliza las cifras obtenidas en el notebook y explica los gráficos. Mantén una redacción clara, objetiva y coherente, sin inventar información ni resultados.

- **Verificación:** Se revisó que las conclusiones y cifras coincidieran con los resultados del notebook.
- **Ajustes:** Se organizó el contenido de acuerdo con los apartados solicitados en la evidencia EV09.

### Prompt 9. Versionamiento y documentación del repositorio

- **Herramienta:** Claude.
- **Técnica:** Rol o persona, contexto estructurado y restricciones.
- **Objetivo:** Organizar el proyecto y documentar los cambios realizados mediante Git y GitHub.

**Prompt reconstruido:**

Actúa como un desarrollador experto en Git, GitHub y proyectos de ciencia de datos con Python. Ayúdame a organizar el repositorio del proyecto de accidentalidad vial en Bogotá durante 2025. Revisa la estructura de carpetas, recomienda buenas prácticas para documentar los archivos, actualizar el README.md, controlar las versiones y trabajar con ramas. Propón mensajes de commit claros y relacionados con los cambios realizados. No elimines archivos ni modifiques información sin explicar previamente el cambio.

- **Verificación:** Se revisó la estructura del repositorio y la correspondencia entre los archivos documentados y los existentes.
- **Ajustes:** Se mantuvo la organización del proyecto y se utilizaron rutas relativas para facilitar su ejecución.

### Prompt 10. Preparación de la presentación

- **Herramienta:** Claude.
- **Técnica:** Formato de salida, restricciones y contexto estructurado.
- **Objetivo:** Organizar los resultados del proyecto para una presentación oral.

**Prompt reconstruido:**

Actúa como un asesor de presentaciones académicas de proyectos de ciencia de datos. Con base en el análisis de accidentalidad vial en Bogotá durante 2025, ayúdame a estructurar una presentación de entre 5 y 8 diapositivas para una exposición de 8 a 10 minutos. Incluye el problema, la pregunta analítica, los datos utilizados, la metodología, las visualizaciones más importantes, los hallazgos, las recomendaciones y las conclusiones. Utiliza un lenguaje claro y prioriza los resultados más relevantes. No inventes cifras ni información.

- **Verificación:** Se comprobó que la estructura propuesta cubriera los principales componentes del proyecto.
- **Ajustes:** Se priorizaron los hallazgos y gráficos más útiles para explicar los resultados.

### Prompt 11. Depuración y solución de errores

- **Herramienta:** Claude.
- **Técnica:** Refinamiento iterativo, autoverificación o crítica y restricciones.
- **Objetivo:** Identificar y corregir errores durante la ejecución del código y el desarrollo del análisis.

**Prompt reconstruido:**

Actúa como un experto en Python, Pandas y Jupyter Notebook. Estoy desarrollando un análisis de accidentalidad vial en Bogotá durante 2025 y necesito solucionar los errores que puedan aparecer al ejecutar el notebook. Analiza los mensajes de error, identifica sus posibles causas y propón correcciones que respeten la estructura de los datos y los objetivos del proyecto. Explica los cambios realizados y comprueba que las correcciones no alteren incorrectamente los resultados.

- **Verificación:** Se ejecutaron las celdas del notebook y se revisó que el código funcionara correctamente.
- **Ajustes:** Se instalaron las dependencias necesarias y se corrigieron los problemas encontrados durante la ejecución.

### Prompt 12. Resumen y reflexión sobre el uso de inteligencia artificial

- **Herramienta:** Claude.
- **Técnica:** Autoverificación o crítica, refinamiento iterativo y formato de salida.
- **Objetivo:** Evaluar el aporte de la inteligencia artificial al desarrollo del proyecto y reconocer sus limitaciones.

**Prompt reconstruido:**

Actúa como un asesor académico especializado en ciencia de datos. Con base en el desarrollo del proyecto de accidentalidad vial en Bogotá durante 2025, ayúdame a elaborar una reflexión sobre el uso de inteligencia artificial en las diferentes etapas del trabajo. Identifica sus aportes, las dificultades encontradas, los posibles errores de las respuestas generadas y la importancia de verificar el código y los resultados con los datos reales. Presenta una reflexión crítica sobre las ventajas, limitaciones y responsabilidades del uso de estas herramientas.

- **Verificación:** Se contrastó la reflexión con las actividades realizadas durante el proyecto.
- **Ajustes:** Se reconoció que la IA fue una herramienta de apoyo y que las decisiones y verificaciones finales correspondieron al aprendiz.

## 1. Pregunta analítica

**Pregunta principal:**

¿A qué horas, en qué días de la semana y en qué localidades de Bogotá ocurrieron más siniestros viales con heridos o muertos durante 2025, y qué clases de vehículo estuvieron más involucradas?

## 2. Herramientas de inteligencia artificial

- Claude: apoyo en la elaboración de análisis y notebooks.
- ChatGPT: apoyo en la revisión, explicación, documentación y desarrollo del proyecto.

## 3. Evidencias de trabajo

- Notebook de análisis: `notebooks/analytical_report.ipynb`.
- Notebook de preparación: `notebooks/data_preparation.ipynb`.
- Visualizaciones: `reports/figures/`.
- Datos procesados: `data/processed/`.

## 4. Registro de prompts

Este registro se completará con los prompts utilizados durante las diferentes etapas del proyecto, conservando su redacción original cuando esté disponible.

## 5. Reflexión sobre el uso de IA

La inteligencia artificial se utilizó como herramienta de apoyo para organizar el trabajo, desarrollar código, analizar los datos y documentar los resultados. Las respuestas y los resultados generados fueron revisados y contrastados con los datos del proyecto antes de incorporarlos al trabajo final.

## 6. Matriz de técnicas de prompting

| Técnica | Aplicación en el proyecto |
|---|---|
| Zero-shot | Solicitar análisis y explicaciones sin proporcionar ejemplos previos. |
| Rol o persona | Asignar a la IA el papel de científico de datos o experto en Python. |
| Contexto estructurado | Proporcionar información sobre el proyecto, los datos y la pregunta analítica. |
| Formato de salida | Solicitar tablas, listas, informes y estructuras específicas. |
| Restricciones | Indicar que no se inventen cifras y que se respeten los datos originales. |
| Descomposición o encadenamiento | Dividir el análisis en etapas: preparación, análisis, visualización e interpretación. |
| Refinamiento iterativo | Ajustar las instrucciones y las respuestas durante el desarrollo. |
| Autoverificación o crítica | Solicitar la revisión de resultados, código y posibles errores. |

## 7. Registro de errores y verificaciones

| Situación o posible error | Verificación realizada | Resultado o corrección |
|---|---|---|
| Posibles errores en el código Python. | Se ejecutaron las celdas del notebook. | El notebook analítico se ejecutó correctamente. |
| Posibles inconsistencias en los datos. | Se revisaron dimensiones, tipos de datos y resultados de las agrupaciones. | Se contrastaron los resultados con el conjunto de datos procesado. |
| Posibles errores en las visualizaciones. | Se revisaron los archivos generados en reports/figures/. | Se comprobaron la generación y presentación de los gráficos. |
| Posibles interpretaciones incorrectas. | Se compararon las conclusiones con las frecuencias obtenidas. | Se evitaron afirmaciones que no estuvieran respaldadas por los datos. |

**Observación:** Este registro resume las verificaciones realizadas. No se atribuyen a la IA errores específicos que no hayan sido comprobados.

## 8. Reflexión sobre el uso de inteligencia artificial

La inteligencia artificial fue una herramienta de apoyo durante el desarrollo del proyecto de análisis de accidentalidad vial en Bogotá durante 2025. Su utilización facilitó la organización del código, la exploración de los datos, la elaboración de visualizaciones y la interpretación de los resultados.

Entre sus principales ventajas se encuentran el ahorro de tiempo, la orientación técnica y la posibilidad de explorar diferentes alternativas para resolver problemas. Sin embargo, también fue necesario revisar las respuestas generadas, porque pueden contener errores, interpretaciones imprecisas o código que requiere ajustes.

El desarrollo del proyecto permitió comprender que la inteligencia artificial no reemplaza el análisis crítico del aprendiz. Los datos, las operaciones realizadas y los resultados debieron comprobarse antes de incorporarlos al informe final.

## 9. Declaración de uso responsable

Declaro que utilicé herramientas de inteligencia artificial como apoyo para el desarrollo de esta actividad. Revisé y contrasté el código, los análisis y las conclusiones con los datos del proyecto. Asumo la responsabilidad sobre el contenido final presentado y reconozco el uso de estas herramientas como apoyo, no como sustituto de mi propio aprendizaje.