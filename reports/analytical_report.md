# Informe analítico: accidentalidad vial en Bogotá durante 2025

**Aprendiz:** David vargas franco 
**Ficha:** 3169901 
**Programa:** Desarrollo De Software
**Actividad:** GA1-220501094-01-AA1-EV09  
**Proyecto:** Análisis de siniestros viales en Bogotá durante 2025  
**Fecha:** 30/11/2026

---

## 1. Resumen ejecutivo

El presente informe analiza los siniestros viales ocurridos en Bogotá durante 2025, con énfasis en aquellos que registraron personas heridas o fallecidas. El propósito es identificar los horarios, días de la semana y localidades con mayor concentración de siniestros, así como las clases de vehículos más involucradas.

Para el desarrollo del proyecto se utilizaron conjuntos de datos relacionados con siniestros, vehículos y actores viales. Después de las actividades de limpieza, preparación e integración, se obtuvo un conjunto de datos de 11.573 siniestros, 19.974 registros de vehículos y 28.029 registros de actores viales.

Los resultados muestran que las 7:00 a. m. fue la hora con mayor frecuencia de siniestros, con 789 casos. El viernes presentó la mayor cantidad de siniestros, con 1.826 registros, y Kennedy fue la localidad con mayor frecuencia, con 1.510 casos. En cuanto a los vehículos, la motocicleta fue la clase con más registros, con 8.770.

Estos resultados permiten reconocer patrones temporales y territoriales que pueden servir como orientación para la prevención y la planificación de acciones de seguridad vial.

## 2. Planteamiento del problema

Los siniestros viales representan un problema de seguridad y salud pública, debido a sus consecuencias sobre la vida, la integridad física y la movilidad de las personas.

En Bogotá, conocer los momentos y lugares donde se concentra la mayor cantidad de siniestros permite identificar patrones que pueden orientar las estrategias de prevención. También resulta importante reconocer las clases de vehículos más involucradas para comprender mejor las características del fenómeno.

Por esta razón, se desarrolla un análisis de los datos correspondientes al año 2025, utilizando herramientas de Python y Pandas para organizar, explorar, relacionar y visualizar la información.

## 3. Pregunta analítica principal

¿A qué horas, en qué días de la semana y en qué localidades de Bogotá ocurrieron más siniestros viales con heridos o muertos durante 2025, y qué clases de vehículo estuvieron más involucradas?

## 4. Objetivo general

Analizar los siniestros viales con heridos o muertos ocurridos en Bogotá durante 2025, mediante técnicas de preparación, análisis exploratorio y visualización de datos, para identificar patrones temporales, territoriales y relacionados con las clases de vehículos involucradas.
:::

## 5. Descripción de los datos

Para desarrollar el análisis se utilizaron tres archivos de datos correspondientes a la accidentalidad vial en Bogotá durante 2025:

- **Anuario de siniestros:** contiene información sobre los accidentes, sus fechas, horas, localidades, direcciones, coordenadas y gravedad.
- **Anuario de vehículos:** contiene información sobre las clases de vehículos involucrados en los siniestros.
- **Anuario de actores viales:** contiene información sobre las personas involucradas y sus condiciones, como conductores, motociclistas, peatones, pasajeros y ciclistas.

Después de la preparación e integración de los archivos, se obtuvo un conjunto de datos consolidado con las siguientes características:

| Elemento | Cantidad |
|---|---:|
| Siniestros integrados | 11.573 |
| Registros de vehículos | 19.974 |
| Registros de actores viales | 28.029 |
| Actores heridos | 19.605 |
| Actores fallecidos | 562 |

Es importante diferenciar la cantidad de siniestros de la cantidad de personas y vehículos registrados. Por ejemplo, los 562 fallecidos corresponden a personas, mientras que los 551 casos clasificados como siniestros con muertos corresponden a eventos viales.

## 6. Metodología

El proyecto se desarrolló mediante un proceso de análisis de datos utilizando Python, Pandas, Matplotlib y Seaborn.

Las principales etapas fueron:

### 6.1. Preparación y limpieza

Se revisaron los archivos originales para identificar sus dimensiones, tipos de datos, valores faltantes y posibles registros duplicados. Se ajustaron los formatos de las fechas y coordenadas, y se revisaron las variables utilizadas en el análisis.

### 6.2. Integración de los datos

Los archivos de siniestros, vehículos y actores viales se relacionaron mediante el código identificador del siniestro. Para evitar duplicar información, los registros de vehículos y actores se agruparon por siniestro antes de integrarlos con la tabla principal.

### 6.3. Análisis exploratorio

Se realizaron análisis univariados y bivariados para identificar las frecuencias y relaciones entre las variables principales:

- Hora de ocurrencia.
- Día de la semana.
- Localidad.
- Clase de vehículo involucrada.

Se utilizaron operaciones de agrupación y resumen con Pandas para identificar las categorías con mayor frecuencia.

### 6.4. Visualización

Se utilizaron Matplotlib y Seaborn para representar los resultados mediante gráficos que facilitan la comparación de frecuencias y la identificación de patrones.

### 6.5. Interpretación

Finalmente, se revisaron las tablas y visualizaciones para identificar los principales hallazgos, responder la pregunta analítica y formular recomendaciones relacionadas con la seguridad vial.

## 7. Resultados del análisis

### 7.1. Distribución de siniestros por hora

**Figura 1. Distribución de siniestros por hora**

![Cantidad de siniestros viales por hora del día](figures/crashes_by_hour.png)
El análisis de la hora de ocurrencia permitió identificar que las 7:00 a. m. fue el horario con mayor cantidad de siniestros, con 789 casos.

También se encontraron frecuencias importantes en los siguientes horarios:

| Hora | Cantidad de siniestros |
|---|---:|
| 07:00 | 789 |
| 17:00 | 687 |
| 18:00 | 674 |
| 08:00 | 662 |
| 06:00 | 648 |

Estos resultados muestran una concentración de siniestros durante las primeras horas de la mañana y al final de la tarde, periodos que coinciden con importantes desplazamientos de personas en la ciudad.

### 7.2. Distribución por día de la semana

El viernes fue el día con mayor cantidad de siniestros, con 1.826 casos, seguido del miércoles y el sábado.

| Día | Cantidad de siniestros |
|---|---:|
| Viernes | 1.826 |
| Miércoles | 1.812 |
| Sábado | 1.738 |
| Jueves | 1.717 |
| Martes | 1.665 |
| Lunes | 1.463 |
| Domingo | 1.352 |

Se observa una mayor frecuencia de siniestros durante los días laborales y el sábado. El domingo presentó la menor cantidad de casos.

**Figura 2. Distribución de siniestros por día de la semana**
![Cantidad de siniestros viales por día de la semana](figures/crashes_by_weekday.png)

### 7.3. Distribución por localidad

El análisis territorial permitió identificar las localidades con mayor cantidad de siniestros:

| Localidad | Cantidad de siniestros |
|---|---:|
| Kennedy | 1.510 |
| Suba | 1.030 |
| Engativá | 955 |
| Puente Aranda | 873 |
| Fontibón | 844 |
| Bosa | 784 |
| Usaquén | 648 |
| Ciudad Bolívar | 642 |

Kennedy presentó la mayor concentración de siniestros, seguida de Suba y Engativá. Estos resultados permiten reconocer zonas que merecen atención prioritaria en las estrategias de seguridad vial.

**Figura 3. Distribución de siniestros por localidad**
![Cantidad de siniestros viales por localidad de Bogotá](figures/crashes_by_locality.png)

### 7.4. Clases de vehículos involucradas

La motocicleta fue la clase de vehículo con mayor cantidad de registros, con 8.770. En segundo lugar se encontró el automóvil, con 4.513 registros.

| Clase de vehículo | Cantidad de registros |
|---|---:|
| Motocicleta | 8.770 |
| Automóvil | 4.513 |
| Bus | 1.841 |
| Camioneta | 1.760 |
| Bicicleta | 1.740 |

Los resultados muestran una participación destacada de las motocicletas en los registros de vehículos asociados a los siniestros analizados.

**Nota:** Estas cantidades corresponden a registros de vehículos, no al número de siniestros. En un mismo siniestro puede estar involucrado más de un vehículo.

**Figura 4. Participación de las clases de vehículos**
![Registros de vehículos involucrados por clase](figures/vehicle_class_involvement.png)

### 7.5. Gravedad de los siniestros

En el conjunto de datos se identificaron 11.022 siniestros clasificados con heridos y 551 clasificados con muertos.

Adicionalmente, los registros de actores viales reportaron 19.605 personas heridas y 562 personas fallecidas.

Esta diferencia se debe a que un siniestro puede involucrar a varias personas, por lo que no deben confundirse los eventos viales con la cantidad de víctimas.

### 7.6. Participación de siniestros con víctimas fatales por localidad
![Proporción de siniestros con fallecidos por localidad](figures/fatal_share_by_locality.png)
Esta visualización permite comparar la proporción de siniestros con víctimas fatales entre las localidades. Complementa el análisis de frecuencias, pues una mayor cantidad de siniestros no implica necesariamente una mayor proporción de eventos fatales.

### 7.7. Relación entre hora y día de la semana
![Distribución de siniestros según hora y día de la semana](figures/heatmap_hour_weekday.png)
El mapa de calor permite observar cómo se distribuyen los siniestros según la combinación de hora y día de la semana, facilitando la identificación de concentraciones temporales.

### 7.8. Distribución horaria según gravedad
![Distribución de las horas de ocurrencia según gravedad](figures/hour_by_severity_boxplot.png)
Este gráfico permite comparar la distribución de las horas de ocurrencia según la gravedad registrada en los siniestros.

### 7.9. Relación entre vehículos y actores viales
![Relación entre registros de vehículos y actores viales](figures/vehicles_vs_actors_scatter.png)
Esta visualización permite explorar la relación entre la cantidad de vehículos y actores viales registrados en los siniestros integrados.

### 7.10. Distribución de siniestros por mes
![Cantidad de siniestros viales por mes](figures/crashes_by_month.png)
Esta visualización permite observar cómo se distribuyeron los siniestros durante los meses de 2025 e identificar posibles variaciones a lo largo del año.

## 8. Hallazgos principales

A partir de los resultados obtenidos se identificaron los siguientes hallazgos:

1. **Concentración horaria:** las 7:00 a. m. fue la hora con mayor frecuencia, con 789 siniestros. También se observaron frecuencias elevadas entre las 5:00 p. m. y las 6:00 p. m.

2. **Días de mayor ocurrencia:** el viernes registró la mayor cantidad de siniestros, con 1.826 casos, seguido del miércoles, con 1.812.

3. **Concentración territorial:** Kennedy fue la localidad con más siniestros, con 1.510 casos. Suba y Engativá ocuparon el segundo y tercer lugar.

4. **Vehículos involucrados:** la motocicleta presentó la mayor cantidad de registros, con 8.770, seguida del automóvil, con 4.513.

5. **Consecuencias humanas:** se registraron 19.605 personas heridas y 562 fallecidas en los datos de actores viales, lo que evidencia la importancia de fortalecer las acciones de prevención y protección de los usuarios de las vías.

## 9. Recomendaciones

Con base en los patrones identificados, se proponen las siguientes recomendaciones:

1. **Fortalecer la prevención en horarios críticos:** desarrollar campañas de seguridad vial y controles preventivos durante las primeras horas de la mañana y al final de la tarde.

2. **Priorizar las localidades con mayor frecuencia:** orientar acciones de diagnóstico, señalización, educación vial y control en Kennedy, Suba y Engativá, teniendo en cuenta sus características particulares.

3. **Desarrollar estrategias para motociclistas:** promover programas de conducción segura, uso adecuado de elementos de protección y prevención de comportamientos de riesgo.

4. **Reforzar las campañas durante los días de mayor ocurrencia:** prestar especial atención a los viernes, miércoles y sábados mediante acciones de sensibilización y control.

5. **Mantener el seguimiento de los indicadores:** actualizar periódicamente el análisis para identificar cambios en los horarios, localidades y tipos de vehículos involucrados, y evaluar los resultados de las medidas implementadas.

## 10. Limitaciones del análisis

Durante el desarrollo del proyecto se identificaron algunas limitaciones que deben tenerse en cuenta al interpretar los resultados:

- El análisis depende de la calidad y completitud de los registros disponibles. Los datos faltantes pueden limitar la interpretación de algunas variables.
- Los resultados describen los siniestros registrados durante 2025 y no permiten establecer por sí solos las causas de cada evento.
- La cantidad de registros de vehículos no representa necesariamente la cantidad de siniestros en los que participó cada clase de vehículo.
- La mayor frecuencia de siniestros en una localidad no significa necesariamente que tenga el mayor riesgo vial, ya que para determinarlo sería necesario considerar factores como la población, el volumen de tránsito y la cantidad de desplazamientos.
- Los resultados corresponden al periodo estudiado y no deben generalizarse automáticamente a otros años.

### 10.1. Trabajos futuros

Para ampliar el análisis se recomienda:

- Comparar los resultados de 2025 con los de años anteriores.
- Incorporar información sobre volumen de tránsito y características de la infraestructura vial.
- Analizar las ubicaciones geográficas de los siniestros mediante herramientas de análisis espacial.
- Estudiar con mayor profundidad la gravedad de los eventos y las condiciones de los actores viales.

## 11. Conclusiones

El análisis de los siniestros viales de Bogotá durante 2025 permitió identificar patrones relacionados con la hora, el día de la semana, la localidad y las clases de vehículos involucradas.

Los resultados mostraron que las 7:00 a. m. fue la hora con mayor frecuencia de siniestros, el viernes fue el día con más registros y Kennedy fue la localidad con mayor cantidad de eventos. Asimismo, la motocicleta fue la clase de vehículo con más registros dentro de los datos analizados.

Estos hallazgos permiten orientar acciones de prevención hacia los horarios, territorios y actores viales que requieren especial atención. Sin embargo, las frecuencias identificadas deben interpretarse considerando las limitaciones de los datos y sin asumir relaciones causales que el análisis no demuestra.

Finalmente, el proyecto permitió aplicar herramientas de Python y Pandas para preparar, integrar, analizar y visualizar información real, demostrando la utilidad de la ciencia de datos para comprender problemas de seguridad vial y apoyar la toma de decisiones.

## 12. Referencias

Anthropic. (2025). *Claude* [Modelo de lenguaje de gran tamaño]. https://claude.ai/

Observatorio de Movilidad de Bogotá. (s. f.). *Anuario de siniestralidad vial de Bogotá 2025*. https://observatorio.movilidadbogota.gov.co/publicaciones/anuarios

OpenAI. (2025). *ChatGPT* [Modelo de lenguaje de gran tamaño]. https://chatgpt.com/

Secretaría Distrital de Movilidad. (s. f.). *Siniestros viales consolidados Bogotá D. C.* Datos Abiertos Bogotá. https://datosabiertos.bogota.gov.co/dataset/siniestros-viales-consolidados-bogota-d-c

The pandas development team. (2020). *pandas-dev/pandas: Pandas* [Software]. Zenodo. https://doi.org/10.5281/zenodo.3509134


