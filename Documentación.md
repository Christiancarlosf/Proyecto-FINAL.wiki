
# Resumen (Abstract)
El proyecto presentado representa el trabajo grupal final dentro del bootcamp de Data-Science en [Henry](https://www.soyhenry.com/).
Encontrará la descripción detallada del proyecto en el siguiente link: [Proyecto Grupal # 1](https://github.com/soyHenry/PF_DS/blob/main/Proyectos/Vuelos%20Comerciales.md)

# Introducción
Esta investigación está encaminada a afianzar los conocimientos adquiridos dentro del bootcamp que se enfocan en la metodología de análisis de big-data y sus diferentes pasos: Data Description, Data Cleaning, ETL, Testing/Monitoring, Pipelines, Data Lake, Data WareHouse, Reporting, Dashboards, Storytelling.


El tema escogido sobre tráfico aéreo nos presenta el reto de desarrollar algoritmos que permitan optimizar la red de transporte aéreo en términos de resiliencia y el entender si existe una correlación de propagación de los retrasos a nivel de red. Una mejora de la que se verán beneficiados los pasajeros al contar con información más precisa y permitir a las aerolíneas actuar en consecuencia y mejorar así sus indicadores económicos al reducir costes y aumentar ingresos con la mejora en la puntualidad de los vuelos.

# Estado del Arte (Background research)
La fuente de información primaria para analizar la data de vuelos comerciales y datos del clima para EEUU escogida fue Kaggle, una subsidiaria de [Google LLC](https://es.wikipedia.org/wiki/Google), es una comunidad en línea de [científicos](https://es.wikipedia.org/wiki/Ciencia_de_datos) de datos y profesionales del [aprendizaje automático](https://es.wikipedia.org/wiki/Aprendizaje_autom%C3%A1tico). Kaggle permite a los usuarios encontrar y publicar conjuntos de datos, explorar y crear modelos en un entorno de ciencia de datos basado en la web; trabajar con otros científicos de datos e ingenieros de aprendizaje automático y participar en concursos para resolver desafíos de ciencia de datos.

Por un lado el dataset escogido para analizar los vuelos fue [US National Flight Data 2015 - 2020](https://www.kaggle.com/datasets/bingecode/us-national-flight-data-2015-2020). Este conjunto de datos se obtuvo de la página web [Transtats](https://www.transtats.bts.gov/homepage.asp) de la Oficina de Estadísticas de Transporte del Departamento de Transporte de EE. UU. Estos datos se limpiaron y prepararon para su uso en un [proyecto universitario](https://github.com/BingeCode/columnstore-innodb-monetdb) cuyo objetivo era comparar diferentes motores de bases de datos en términos de rendimiento y más.

Por otro lado tenemos el dataset [US Weather Events (2016 - 2021)](https://www.kaggle.com/datasets/sobhanmoosavi/us-weather-events). Este es un conjunto de datos de eventos meteorológicos de todo el país que incluye 7,5 millones de eventos y cubre 49 estados de los Estados Unidos . Ejemplos de fenómenos meteorológicos son la lluvia , la nieve , las tormentas y las heladas . Algunos de los eventos en este conjunto de datos son eventos extremos (p. ej., tormentas) y algunos podrían considerarse eventos regulares (p. ej., lluvia y nieve). Los datos se recopilan desde enero de 2016 hasta diciembre de 2021 , utilizando informes meteorológicos históricos que se recopilaron de 2071 estaciones meteorológicas en aeropuertos de todo el país.

# Desarrollo de concepto

Se procedió siguiendo los siguientes pasos:

1. Definición de la situación actual:

> Retraso y suspensión de vuelos por varios factores:
> * Incertidumbre sobre el mercado de vuelos comerciales(post-covid).
> * Estado del clima y otros.
> * Falla en los itinerarios.
> * Problemas técnicos

2. Definición de objetivos:
> * Describir la variabilidad en la cancelación de vuelos y factores que intervienen en la misma.
> * Describir a través de mapas la realidad, la concentración de vuelos, principales destinos y las rutas mas frecuentes teniendo como punto de origen EE.UU

3. Definición de alcances:
> * El presente estudio enfocará su análisis en vuelos nacionales tomando como punto de origen únicamente EEUU, por concentrar el mayor tránsito aéreo.
> * El estudio además incluirá un análisis en base a datos respecto a los factores externos como los climatológicos, tráfico aéreo, cierre de aeropuertos, etc. y factores internos como fallas en los itinerarios, problemas técnicos.

FUERA DE ALCANCE:
* El proyecto no  abordará información sobre vuelos pertenecientes a países fuera de EEUU, ni en los itinerarios por problemas técnicos.

4. Propuesta de Solución:

> La propuesta sería implementar una arquitectura de datos compuesta por un Cloud Data Lake(GCS) como repositorio único de los datos iniciales(raw data) con pipelines ETL automatizados y orquestados para depositar los datos que estén listos (processed data) en un Data Warehouse (GBQ) para aplicarle BI y ejecutar los dashboards(PowerBI) para asi tener con claridad los datos analizados. 

5. Herramientas:

> * Apache Airflow
> * Python
> * Google Cloud Platform
> * PowerBi
 
6. Metodología de trabajo
> Durante el desarrollo de este proyecto usaremos la metodología ágil Scrum, estableciendo dailys que durarán 15 min, donde cada integrante informará de avances, oportunidades, y la tarea diaria.

7. Etapas del proyecto
* Semana1:
> * kickoff del proyecto
> * Indagación del tema
> * Objetivos
* Semana 2:
> * Creación del Data Lake
> * Creación del Data Warehouse
> * EDA
* Semana 3:
> * Reportes
> * Storytelling
* Semana 4:
> * Demo final
> * Documentación


# Diseño e implementación

Pasos completados:
1. Creación del DW:

BigQuery es un servicio de data warehouse moderno, que actúa como pieza central en muchas arquitecturas de datos en Google Cloud. Nuestra solución migra el archivo de datos a un Datalake, lo analiza, transforma los datos y los ingesta en el Data Warehouse con los resultados del post-procesamiento.

![Imagen código](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/creacionDW.png)

2. Google Cloud Storage --> Data Lake

![Data Lake](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/datalake.png)

3. Google BigQuery --> Data Warehouse

![Data WareHouse](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/datawarehouse.png)

4. Automatización del DW

![Automatizar DW](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/automatizarDW.png)

5. Flujo de Datos

![Flujo Datos](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/FlujoDatos.png)


# Evaluación y análisis

¿Cómo le fue en la exploración del tema/pregunta de proyecto que usted decidió examinar?
¿Dónde obtuvo éxito y como?
¿Dónde no fue exitoso? ¿Qué falló?, ¿por qué y cómo pudo haber sido diferente?
¿Cómo puede esto ser posible en términos de negocios o económicos?, ¿consideracioes ambientales?
Hallazgos importantes


# Conclusiones finales

Lugar del proyecto en el diseño (y otros campos)
Pasos siguientes – Si usted sigue trabajando en esto, ¿qué haría enseguida?

# Material final

Referencias
Bibliografía
Apéndices

