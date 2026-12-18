
# Big Data Analytics aplicado al sector asegurador

Diseño de una solución de Big Data y analítica predictiva orientada a la evaluación del riesgo de siniestralidad y la personalización de seguros de automóvil.

Proyecto final desarrollado en equipo en el marco del programa especializado en Big Data Analytics de ESIC (2021), tomando como caso de negocio la aseguradora Verti.

## 1. Contexto y objetivo

El proyecto plantea una estrategia de captación de clientes basada en el análisis del comportamiento de los conductores y la estimación de su riesgo de accidente.

El objetivo es diseñar una solución que permita personalizar las condiciones de contratación de seguros de automóvil mediante la incorporación progresiva de diferentes fuentes de datos y técnicas de Machine Learning.

## 2. Planteamiento del proyecto

La solución se estructura en cinco fases:

1. Desarrollo de un MVP basado en el análisis predictivo de datos de siniestralidad.
2. Enriquecimiento del modelo mediante fuentes de datos externas.
3. Diseño de una aplicación móvil para la recopilación de datos.
4. Incorporación y procesamiento batch de los datos capturados.
5. Monitorización y procesamiento de datos de conducción en tiempo real.

La primera fase se aborda mediante una prueba de concepto analítica, mientras que las restantes forman parte del diseño y planificación de la solución.

## 3. Datos y modelado predictivo

Para la prueba de concepto se utiliza un conjunto de datos de seguros de automóvil con 9.134 registros y 26 variables originales.

El proceso analítico comprende:

- Análisis y transformación de datos en R.
- Codificación de variables categóricas.
- Normalización de variables.
- Partición estratificada en conjuntos de entrenamiento y test (70/30).
- Experimentación con Decision Tree y XGBoost.
- Evaluación mediante matrices de confusión.

El modelado se desarrolla mediante KNIME Analytics Platform.

![Flujo de modelado predictivo en KNIME](https://user-images.githubusercontent.com/79086731/136378158-9ba8e279-facc-4f80-bf7d-9ea45c07539f.png)

![Matrices de confusión](https://user-images.githubusercontent.com/79086731/136377777-79a5a51b-ea29-4c16-a262-922592671d19.png)

Los resultados tienen carácter exploratorio. Su utilización en un entorno real requeriría una revisión de las variables predictoras, posibles fugas de información y una validación adicional de la capacidad de generalización.

## 4. Arquitectura Big Data

Como parte del proyecto, se diseña una propuesta de arquitectura escalable basada en Microsoft Azure, contemplando:

- Ingesta de datos estructurados y no estructurados.
- Procesamiento batch y streaming.
- Almacenamiento y transformación de grandes volúmenes de datos.
- Incorporación de información procedente de dispositivos IoT.
- Modelado predictivo y reporting.

Entre los servicios analizados para el diseño de la arquitectura destacan Azure Data Factory, Azure Event Hubs, Azure IoT Hub, Azure Data Explorer, Azure Synapse Analytics y Azure Databricks.

## 5. Gobierno del dato y gestión del proyecto

El proyecto contempla aspectos transversales necesarios para el desarrollo de una solución empresarial:

- Gobierno y calidad del dato.
- Protección de datos y privacidad.
- Definición de perfiles y responsabilidades.
- Planificación mediante metodología Scrum.
- Evaluación y control de los modelos.
- Estimación de costes, rentabilidad y oportunidades de negocio.

## 6. Tecnologías y herramientas

| Área | Tecnologías y técnicas |
|---|---|
| Tratamiento de datos | R, Google Colab |
| Modelado predictivo | KNIME, Decision Tree, XGBoost |
| Evaluación | Matrices de confusión |
| Arquitectura cloud propuesta | Microsoft Azure |
| Business Intelligence propuesto | Power BI |
| Gestión de proyectos | Scrum |
| Áreas complementarias | Data Governance, IoT, Big Data |

## 7. Documentación del proyecto

- [Memoria completa del proyecto](Proyecto%20Verti.pdf)
- [Workflow de KNIME](KNIME_Verti.knwf)
- [Dataset de seguros de automóvil](Auto_Insurance_Claims_Sample.csv)

La memoria recoge el planteamiento de negocio, la metodología, el diseño tecnológico, el modelado predictivo y el estudio de viabilidad económica.

## 8. Conclusiones

El proyecto aborda el diseño de una solución de Big Data desde una perspectiva integral, combinando analítica predictiva, arquitectura tecnológica, gobierno del dato y estrategia de negocio.

La prueba de concepto permite explorar la aplicación de técnicas de Machine Learning al sector asegurador y establecer las bases para una propuesta de evolución hacia una solución escalable.

