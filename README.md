# Accidentalidad vial en Bogotá: preparación, análisis y visualización de datos

**Aprendiz:** David Vargas Franco · **Ficha:** 3169901  
**Actividad:** GA1-220501094-01-AA1-EV09 (SENA)  
**Proyecto:** Accidentalidad vial en Bogotá: análisis de datos con Pandas  
**Cobertura:** Bogotá, Colombia, año 2025.

## 1. Propósito

Preparar, limpiar, estandarizar, integrar y analizar diferentes conjuntos de datos sobre siniestralidad vial en Bogotá durante 2025, utilizando Python y Pandas.

El proyecto busca identificar patrones de siniestralidad relacionados con las horas del día, los días de la semana, las localidades y las clases de vehículos involucradas, especialmente en los siniestros con personas heridas o fallecidas.

Además, se desarrolla un análisis estadístico mediante técnicas de exploración de datos y visualizaciones, con el propósito de interpretar los resultados, responder la pregunta de investigación y formular recomendaciones basadas en la información obtenida.

El proceso incluye la preparación de los datos, su análisis, la elaboración de un informe analítico y el apoyo de herramientas de inteligencia artificial, documentando los prompts utilizados y verificando los resultados obtenidos.

## 2. Pregunta de investigación

¿A qué horas, en qué días de la semana y en qué localidades de Bogotá ocurrieron más siniestros viales con heridos o muertos durante 2025, y qué clases de vehículo estuvieron más involucradas?

## 3. Fuentes de datos

El proyecto utiliza principalmente los conjuntos de datos del Anuario de Siniestralidad Vial 2025 de Bogotá, publicados por la Secretaría Distrital de Movilidad.

| Dataset                               | Fuente                            | Archivo local                      |
| ------------------------------------- | --------------------------------- | ---------------------------------- |
| Anuario de Siniestralidad Vial 2025   | Secretaría Distrital de Movilidad | `data/raw/BaseSiniestralidad.xlsx` |
| Siniestros viales 2025                | Derivado del Anuario 2025         | `data/raw/anuario_siniestros.csv`  |
| Vehículos involucrados 2025           | Derivado del Anuario 2025         | `data/raw/anuario_vehiculos.csv`   |
| Actores viales 2025                   | Derivado del Anuario 2025         | `data/raw/anuario_actor_vial.csv`  |
| Mortalidad por accidentes de tránsito | Secretaría Distrital de Salud     | `data/raw/accidentes.csv`          |

**Fuentes oficiales:**

- [Observatorio de Movilidad de Bogotá](https://observatorio.movilidadbogota.gov.co/node/354).
- [Datos Abiertos Bogotá: Mortalidad por accidentes de tránsito](https://datosabiertos.bogota.gov.co/en/dataset/mortalidad-por-accidentes-de-transito/resource/a956ec09-e22b-4b84-aeb9-25702cf610a0).

Los archivos `anuario_siniestros.csv`, `anuario_vehiculos.csv` y `anuario_actor_vial.csv` constituyen las fuentes principales para la preparación e integración de los datos y el análisis de EV09.

El archivo `accidentes.csv` contiene información histórica de 2015 a 2026 y se conserva como fuente complementaria. No se integra directamente con las tablas del Anuario 2025 porque no se identificó una clave común válida para relacionarlas.

Los datos integrados y preparados para el análisis se encuentran en:

- `data/processed/siniestros_integrados_2025.csv`
- `data/processed/siniestros_integrados_2025.parquet`

## 4. Estructura del repositorio

```
accidentalidad-Colombia/
│
├── README.md
├── prompts.md
├── .gitignore
├── requirements.txt
│
├── data/
│   ├── raw/
│   │   └── Archivos originales (ignorados por Git)
│   │
│   └── processed/
│       ├── siniestros_integrados_2025.csv
│       └── siniestros_integrados_2025.parquet
│
├── notebooks/
│   ├── 00_entorno.ipynb
│   ├── data_quality.ipynb
│   ├── data_preparation.ipynb
│   └── analytical_report.ipynb
│
└── reports/
    ├── data_quality.md
    ├── analytical_report.md
    ├── analytical_report.pdf
    │
    └── figures/
        ├── crashes_by_hour.png
        ├── crashes_by_weekday.png
        ├── crashes_by_locality.png
        ├── vehicle_class_involvement.png
        ├── fatal_share_by_locality.png
        ├── heatmap_hour_weekday.png
        ├── hour_by_severity_boxplot.png
        ├── vehicles_vs_actors_scatter.png
        └── crashes_by_month.png
```

## 5. Preparación y limpieza de datos

<<<<<<< HEAD
Se trabajó principalmente con tres tablas del Anuario de Siniestralidad Vial 2025:

| Tabla          | Registros originales | Columnas |
| -------------- | -------------------- | -------- |
| Siniestros     | 11.573               | 25       |
| Vehículos      | 19.974               | 18       |
| Actores viales | 28.029               | 31       |

Las actividades de limpieza incluyeron:

- Estandarización de nombres de columnas y campos de texto.
- Conversión de fechas a tipos datetime.
- Conversión de coordenadas geográficas a valores numéricos.
- Normalización de indicadores de presencia de elementos (`Con_*`).
- Tratamiento de valores faltantes según el significado y comportamiento observado de las variables.
- Conservación de registros sin información cuando no era posible determinar un valor correcto.
- Validación de dimensiones y registros duplicados.

En los campos indicadores `Con_*`, los valores nulos se reemplazaron por `NO`, de acuerdo con la estructura observada de estos campos, que contenían únicamente `SI` y valores nulos.

También se implementaron funciones reutilizables para limpiar texto, nombres de columnas, indicadores, fechas y coordenadas. Estas funciones se aplicaron mediante el método `pipe()` de Pandas.

## 6. Filtrado y análisis de datos

Se seleccionaron los siniestros clasificados como `Con Heridos` o `Con Muertos`.

El conjunto de análisis contiene 11.573 siniestros:

- 11.022 siniestros con heridos.
- 551 siniestros con muertos.

Se desarrollaron agrupaciones para responder la pregunta de investigación:

- Cantidad de siniestros por hora.
- Cantidad de siniestros por día de la semana.
- Cantidad de siniestros por localidad.
- Cantidad de vehículos involucrados por clase.

### Principales resultados

**Siniestros por hora**

| Hora  | Siniestros |
| ----- | ---------- |
| 07:00 | 789        |
| 17:00 | 687        |
| 18:00 | 674        |
| 08:00 | 662        |
| 06:00 | 648        |

La hora con mayor concentración de siniestros fue las 7:00 a. m.

**Siniestros por día**

| Día       | Siniestros |
| --------- | ---------- |
| Viernes   | 1.826      |
| Miércoles | 1.812      |
| Sábado    | 1.738      |
| Jueves    | 1.717      |
| Martes    | 1.665      |
| Lunes     | 1.463      |
| Domingo   | 1.352      |

El viernes fue el día con mayor cantidad de siniestros.

**Siniestros por localidad**

| Localidad     | Siniestros |
| ------------- | ---------- |
| Kennedy       | 1.510      |
| Suba          | 1.030      |
| Engativá      | 955        |
| Puente Aranda | 873        |
| Fontibón      | 844        |

Kennedy presentó la mayor cantidad de siniestros registrados.

**Vehículos involucrados por clase**

| Clase       | Vehículos |
| ----------- | --------- |
| Motocicleta | 8.770     |
| Automóvil   | 4.513     |
| Bus         | 1.841     |
| Camioneta   | 1.760     |
| Bicicleta   | 1.740     |

Las motocicletas fueron la clase de vehículo con mayor participación en los registros de vehículos involucrados. Estos valores representan vehículos registrados y no cantidades de siniestros.

Los resultados representan cantidades absolutas y no tasas de accidentalidad por población o cantidad de vehículos.

## 7. Integración de datos

Para integrar las tablas se utilizó `Codigo_Siniestro` como clave de relación.

Antes de realizar las uniones, se agruparon los registros de vehículos y actores por código de siniestro. Esto permitió evitar duplicaciones y relaciones muchos a muchos que pudieran multiplicar los registros.

Se construyeron dos resúmenes:

- **Resumen de vehículos:** cantidad de vehículos y clases involucradas por siniestro.
- **Resumen de actores:** cantidad de actores, heridos, muertos y condiciones de los actores por siniestro.

Posteriormente, estos resúmenes se integraron con la tabla principal de siniestros mediante `merge()` y validación `one_to_one`.

### Resultado de la integración

| Indicador                       | Resultado |
| ------------------------------- | --------- |
| Siniestros integrados           | 11.573    |
| Vehículos involucrados          | 19.974    |
| Actores viales                  | 28.029    |
| Actores heridos                 | 19.605    |
| Actores muertos                 | 562       |
| Columnas del conjunto integrado | 31        |

Cada `Codigo_Siniestro` aparece una sola vez en el conjunto final.

### Uso del conjunto integrado en EV09

El conjunto de datos integrado, compuesto por 11.573 registros y 31 columnas, se utilizó como fuente principal para desarrollar el análisis exploratorio y estadístico de EV09.

A partir de esta información se analizaron los siniestros según la hora, el día de la semana, la localidad, la gravedad y las clases de vehículos involucradas. También se generaron tablas de resumen y visualizaciones para identificar patrones y responder la pregunta de investigación.

## 8. Visualizaciones

Para facilitar la interpretación de los resultados del análisis exploratorio, se generaron nueve visualizaciones utilizando Python, Pandas, Matplotlib y Seaborn.

Las gráficas se encuentran almacenadas en `reports/figures/` y permiten observar los patrones de siniestralidad vial durante 2025.

Las visualizaciones desarrolladas son:

1. `crashes_by_hour.png`: distribución de siniestros por hora.
2. `crashes_by_weekday.png`: distribución de siniestros por día de la semana.
3. `crashes_by_locality.png`: siniestros registrados por localidad.
4. `vehicle_class_involvement.png`: participación de las clases de vehículos.
5. `fatal_share_by_locality.png`: proporción de siniestros con víctimas fatales por localidad.
6. `heatmap_hour_weekday.png`: distribución de siniestros según hora y día de la semana.
7. `hour_by_severity_boxplot.png`: distribución de las horas según la gravedad del siniestro.
8. `vehicles_vs_actors_scatter.png`: relación entre vehículos y actores viales por siniestro.
9. `crashes_by_month.png`: distribución mensual de los siniestros.

Estas visualizaciones complementan las tablas estadísticas y permiten identificar concentraciones temporales, geográficas y diferencias relacionadas con los vehículos y la gravedad de los siniestros.

## 9. Archivos procesados y validaciones

Los resultados se exportaron en dos formatos:

| Archivo                              | Descripción                            |
| ------------------------------------ | -------------------------------------- |
| `siniestros_integrados_2025.csv`     | Conjunto integrado en formato CSV.     |
| `siniestros_integrados_2025.parquet` | Conjunto integrado en formato Parquet. |

Ambos archivos contienen 11.573 registros y 31 columnas.

Se realizó una lectura posterior de los archivos exportados para comprobar sus dimensiones y la unicidad de los códigos de siniestro.

También se implementaron comprobaciones mediante `assert` para verificar:

- Conservación de las dimensiones originales durante la limpieza.
- Ausencia de filas completamente duplicadas.
- Ausencia de valores nulos en los indicadores estandarizados.
- Correspondencia de los códigos de siniestro entre las tablas.
- Unicidad de los códigos en los resúmenes y en el conjunto integrado.
- Conservación de los 11.573 registros durante la integración.
- Correcta exportación y lectura de los archivos CSV y Parquet.

Todas las validaciones finales fueron superadas.

## 10. Tecnologías y herramientas utilizadas

- **Python:** lenguaje utilizado para el procesamiento y análisis de datos.
- **Pandas y NumPy:** limpieza, transformación y análisis de datos.
- **PyArrow:** soporte para el formato Parquet.
- **Matplotlib y Seaborn:** elaboración de visualizaciones.
- **SciPy:** apoyo en análisis estadísticos.
- **Jupyter Notebook:** desarrollo y ejecución del análisis.
- **Git y GitHub:** control de versiones y documentación del proyecto.
- **Visual Studio Code:** entorno de desarrollo.

### Apoyo de inteligencia artificial

Se utilizaron herramientas de inteligencia artificial como apoyo durante las diferentes etapas del proyecto, incluyendo la definición de la pregunta analítica, la revisión del código, la interpretación de resultados y la elaboración del informe.

Los prompts y las técnicas de prompting se documentaron en el archivo `prompts.md`.

Las respuestas generadas por inteligencia artificial fueron contrastadas con los datos, la ejecución del código y los resultados obtenidos, manteniendo la verificación humana como parte del proceso.

## 11. Hallazgos y recomendaciones

### Hallazgos principales

1. La mayor concentración de siniestros se presentó a las 7:00 a. m., con 789 registros.
2. El viernes fue el día de la semana con más siniestros, con 1.826 registros.
3. Kennedy fue la localidad con mayor cantidad de siniestros, con 1.510 registros.
4. Las motocicletas fueron la clase de vehículo con mayor participación, con 8.770 registros.
5. Los resultados muestran concentraciones temporales y geográficas que pueden orientar acciones de prevención vial.

### Recomendaciones

1. Fortalecer las campañas de prevención y educación vial dirigidas a motociclistas.
2. Priorizar acciones de seguridad vial en localidades con mayor concentración de siniestros, especialmente Kennedy, Suba y Engativá.
3. Reforzar las medidas de prevención durante las horas de mayor ocurrencia, especialmente alrededor de las 7:00 a. m. y en las horas de la tarde.
4. Desarrollar estrategias de prevención específicas para los días con mayor cantidad de siniestros, especialmente viernes y miércoles.
5. Continuar mejorando la calidad y disponibilidad de los datos para facilitar análisis periódicos y evaluar el impacto de las medidas implementadas.

Estas recomendaciones se plantean a partir de las cantidades observadas. Para establecer niveles de riesgo se necesitarían datos adicionales, como población, flujo vehicular y exposición al tránsito.

## 12. Reproducción del proyecto

### Requisitos

- Python 3.13 o compatible.
- Git.
- Dependencias incluidas en `requirements.txt`.

### Clonar el repositorio

```
git clone https://github.com/peaceathome316-Tic/EV06.git
cd EV06
```

### Crear y activar el entorno virtual en Windows

```
=======
```bash
git clone <https://github.com/peaceathome316-Tic/EV06.git>
cd <accidentalidad-Colombia>
>>>>>>> main
python -m venv .venv
.venv\Scripts\activate
```

### Instalar las dependencias

```
python -m pip install -r requirements.txt
```

Descargar los archivos originales desde las fuentes oficiales y guardarlos en `data/raw/` con los nombres indicados en la sección de fuentes de datos.

### Ejecutar los notebooks

Iniciar Jupyter:

```
jupyter notebook
```

Abrir y ejecutar los notebooks en este orden:

1. `notebooks/00_entorno.ipynb`
2. `notebooks/data_quality.ipynb`
3. `notebooks/data_preparation.ipynb`
4. `notebooks/analytical_report.ipynb`

Para ejecutar completamente cada notebook, utilizar la opción **Kernel → Restart Kernel and Run All Cells**.

El notebook de análisis utiliza el conjunto de datos procesado ubicado en `data/processed/`.

Las visualizaciones generadas se almacenan en `reports/figures/` y el informe analítico se encuentra disponible en:

- `reports/analytical_report.md`
- `reports/analytical_report.pdf`

## 13. Consideraciones y limitaciones

Los archivos originales se conservan sin modificaciones en `data/raw/` y están excluidos del seguimiento de Git mediante `.gitignore`.

Los resultados corresponden a los registros disponibles en el Anuario de Siniestralidad Vial 2025 y dependen de la calidad y cobertura de la fuente original.

Las principales limitaciones del análisis son:

- Los resultados corresponden a los registros disponibles para el año 2025.
- Las cantidades absolutas no representan tasas de riesgo por población o flujo vehicular.
- La calidad del análisis depende de la integridad y precisión de los datos originales.
- No se establecen relaciones causales entre las variables analizadas.
- Se requieren datos adicionales para profundizar en los factores asociados a la ocurrencia de los siniestros.

Como trabajo futuro, se propone incorporar información de exposición al tránsito, ampliar el análisis temporal y evaluar la evolución de los patrones de siniestralidad en otros años.

## 14. Conclusiones

El desarrollo del proyecto permitió completar las etapas de preparación, limpieza, integración y análisis de datos de siniestralidad vial en Bogotá durante 2025.

Los resultados identificaron concentraciones de siniestros en determinados horarios, días de la semana y localidades. También se observó una mayor participación de motocicletas entre los vehículos registrados.

El análisis permitió responder la pregunta de investigación mediante estadísticas, tablas y visualizaciones que facilitan la interpretación de los datos.

El uso de herramientas de programación e inteligencia artificial sirvió como apoyo para desarrollar el proceso analítico, documentar las técnicas utilizadas y presentar los resultados de manera organizada. La verificación de los datos y resultados se realizó mediante la ejecución del código y las validaciones correspondientes.