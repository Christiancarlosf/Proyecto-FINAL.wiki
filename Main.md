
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

1. Elaboración de EDA preliminar: 
Se realizó un analisís para tener en cuenta la consistencia de los datos, la relación entre ellos, las categorias numericas y categoricas, las variables y valores faltantes. 
![EDA](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/EDA.png)

2. Conexión al API de Kaggle con un Json.Key para la descarga de nuestros datos mediante un script.
![Kaggle Connection ](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/ApiKaggle.png)

3. Creación del bucket de Google Data Storage que actua como repositorio unico de todo tipo de datos y su conexión mediante la API y libreria de gcloud con una cuenta de servicio json, mejor conocido como Data Lake.
![Data Lake](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/DataLake.png)

Cloud Storage es ideal para funcionar como el repositorio de almacenamiento central por muchas razones.

Rendimiento y durabilidad: con Cloud Storage puedes comenzar con unos cuantos archivos pequeños y hacer crecer el data lake hasta exabytes de tamaño. En Cloud Storage se admiten transferencias de alto volumen de datos nuevos y alto volumen de consumo de datos almacenados.
Si bien el rendimiento es crítico para un data lake, la durabilidad es aún más importante, y Cloud Storage está diseñado para una durabilidad anual del 99.999999999%.

Coherencia sólida: una característica clave que diferencia a Cloud Storage de muchos otros almacenes de objetos es su compatibilidad con la coherencia sólida en situaciones como operaciones de lectura después de escritura, otorgamiento de acceso a recursos y creación de listas de depósitos y objetos. Sin esta coherencia, debes implementar soluciones alternativas complejas que requieren mucho tiempo a fin de determinar cuándo los datos están disponibles para el procesamiento.

Eficacia en costos: en Cloud Storage se proporciona un número de clases de almacenamiento a precios múltiples para adaptarse a diferentes patrones de acceso y necesidades de disponibilidad, y también ofrecer la flexibilidad a fin de equilibrar el costo y la frecuencia del acceso a los datos. Sin sacrificar el rendimiento, puedes acceder a los datos de estas clases de almacenamiento diferentes mediante una API coherente. Por ejemplo, puedes almacenar datos que se usan con poca frecuencia en una clase de almacenamiento de bajo costo y acceder a ellos más adelante, tal vez a fin de recopilar datos de entrenamiento para el aprendizaje automático con una latencia menor que un segundo.

Procesamiento flexible: en Cloud Storage se proporciona integración nativa con una serie de servicios potentes de Google Cloud, como BigQuery(ecosistema Hadoop), lo que te brinda flexibilidad para elegir la herramienta adecuada a fin de analizar tus datos.

Repositorio central: se ofrece una ubicación central para almacenar y acceder a los datos de los equipos y departamentos. De esa forma, Cloud Storage te ayuda a evitar los sistemas aislados de datos que deben mantenerse sincronizados.

Seguridad: dado que los data lakes están diseñados para almacenar todo tipo de datos, las empresas esperan que las capacidades de control de acceso sean sólidas para garantizar que sus datos no caigan en las manos equivocadas. En Cloud Storage se ofrecen una serie de mecanismos para implementar un control de acceso detallado sobre tus activos de datos.

4. Extract/Extracción y transform/transformación de datos hacia el Data Lake mediante un script con conexión a gcloud.
![ET](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/Ingest%20DataLake.png)


5. Creación del Data Warehouse en Google BigQuery, datasets y conexión con gcloud.

BigQuery es un servicio de data warehouse moderno, que actúa como pieza central en muchas arquitecturas de datos en Google Cloud. Nuestra solución migra el archivo de datos a un Datalake, lo analiza, transforma los datos y los ingesta en el Data Warehouse con los resultados del post-procesamiento.

¿Por que Google BigQuery?

BigQuery se basa en una arquitectura distribuida de tenencia múltiple que usa una pequeña parte de un clúster de proceso supergrande. Esta escala enorme es lo que permite a la solución ejecutar de forma rápida hasta las consultas más grandes y complejas. Incluso cuando se pase de consultar terabytes a pentabytes, BigQuery proporcionará respuestas satisfactorias.

Esta solución ofrece las siguientes ventajas:

- Escalabilidad. Se pueden escalar desde unos pocos megabytes hasta cientos de petabytes de manera horizontal y con alto rendimiento.

- Simplicidad. Es una solución muy sencilla de usar y que, al funcionar como servicio gestionado, permite despreocuparse de la gestión del almacenamiento y de la computación. Además, cualquier analista puede realizar consultas sin necesidad de expertos.

- Compatibilidad. Permite compartir el acceso a los datos y resultados a un grupo amplio de usuarios. Se incluyen conjuntos de datos públicos y comerciales para enriquecer los análisis.

- Seguridad. Los datos se encuentran cifrados e, incluso con las propias claves, para garantizar la máxima protección de los mismos. Además, la gestión de acceso es granular y permite definir qué usuarios pueden acceder a los datos, cómo y en cada momento.

- Ahorro económico. El pago por uso y la facturación flexible con detalles de coste para cada proyecto y recurso permiten disminuir el coste de propiedad del almacén de datos corporativos.

6. Load/Carga de datos del Data Lake al Data Warehouse mediante un script y conexión a gcloud.
![Data Warehouse](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/Data%20Warehouse.png)


7. Creación de instancia de Airflow en Google Cloud Composer para la ingesta del DAG y su automatización.

![Airflow](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/Airflow_Composer.png)

8. Elaboracion del DAG para la automatización y control del proceso. 
![DAG](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/DAG_code.png)

9. Proceso.
![FLOW](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/Airflow_GCP.png)

Resumen Data Arch
![Data architecture](https://github.com/Christiancarlosf/Proyecto-FINAL/blob/main/images/Arch_GCP.png)

[EDA](https://github.com/Christiancarlosf/Proyecto-FINAL/tree/main/EDA)
[ETL](https://github.com/Christiancarlosf/Proyecto-FINAL/tree/main/ETL)
[DAG](https://github.com/Christiancarlosf/Proyecto-FINAL/tree/main/Dag)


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

