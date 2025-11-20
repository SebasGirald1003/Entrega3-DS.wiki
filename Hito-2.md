# Ingesta Automática hacia S3 (RAW)

## Introducción
El Hito 2 implementa la primera etapa funcional del pipeline batch: la captura automática de datos desde la API oficial de COVID-19 en Colombia y también la captura desde la base de datos creada en RDS, para posteriormente realizar su almacenamiento en la zona RAW del bucket S3. Es un componente crítico porque suministra los datos base utilizados en las siguientes fases de procesamiento y análisis.

---

## Objetivos del Hito
- Crear una función Lambda para consumir la API oficial.
- Crear un Job AWS Glue para tomar los datos desde la base de datos `db-proyecto3-sd`
- Almacenar los datos crudos en S3 siguiendo una estructura basada en fecha.
- Validar la ingesta completa, desde la ejecución hasta la escritura en RAW.

---

## Arquitectura de Ingesta

### AWS Lambda
La función Lambda:
- Realiza petición GET al endpoint público.
- Recibe datos en formato JSON y los transforma a csv
- Crea la ruta dinámica: s3://proyecto3/raw/covid_api/YYYY-MM-DD/data.csv
- Guarda los datos sin procesar en la zona RAW.

### Configuración Lambda Function
![LambdaExtraccionAPIConfig1](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/LambdaExtraccionAPIConfig1.png)
  
El codigo utilizado para esta Lambda está ubicado en `ingestion/lambda_api/lambda_function_ingest.py`

### Zona RAW en S3
Estructura utilizada:

```bash
proyecto3-david/
└── raw/
  └── covid_api/
      └── YYYY-MM-DD/
          └── data.json

```

### API Utilizada

https://www.datos.gov.co/resource/gt2j-8ykr.json

### Ejemplo de salida en S3

s3://proyecto3/raw/covid_api/2025-11-19/data.json

### Pruebas Realizadas

- Ejecución manual desde la consola Lambda.
- Validación del archivo generado en la ruta RAW.
- Revisión de logs en CloudWatch.
- Verificación del contenido CSV descargado.

---

### AWS Glue con RDS (Extracción incremental de tablas)

En esta tarea implementamos la ingesta **incremental** desde una base de datos **AWS RDS**, enviando los datos hacia la capa **raw** del Data Lake en S3. Esta ingesta se realiza mediante **AWS Glue Python Shell**, ideal para procesos ETL ligeros, rápidos y asíncronos.

### Objetivo
Extraer únicamente los datos nuevos o modificados desde RDS, evitando cargas completas innecesarias y optimizando costos y tiempos de procesamiento.

### Razones por las que usamos Glue Python Shell
- Funciona perfectamente en **AWS Academy**.
- No requiere instalar librerías adicionales.
- Incluye por defecto los **drivers para RDS**.
- Es 100% compatible con scripts simples de ingesta.
- Ideal para pipelines **asíncronos** sin necesidad de Spark.

### Configuración Job AWS Glue

![Glue1](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/GlueJobConfig1.png)
  
![Glue2](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/GlueJobConfig2.png)
  
![Glue3](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/GlueJobConfig3.png)
  
![Glue4](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/GlueJobConfig4.png)
  
El codigo utilizado para este Job está ubicado en `ingestion/glue_rds/job-rds-to-s3.py`

### Resultados 
- Los datos de RDS comienzan a poblar la capa **raw** del Data Lake.
- La información llega en un formato **óptimo (CSV)** para posteriores transformaciones.
- Se habilita una ingesta continua, confiable y eficiente.

---

## Estructura del Repositorio para este Hito

```bash
/ingestion
    /lambda_api
        lambda_funcion_ingest.py
    /glue_rds
        job-rds-to-s3.py
```

## Conclusión

El sistema está habilitado para capturar los datos oficiales de COVID-19 desde Datos Abiertos Colombia y la base datos RDS para luego almacenarlos automáticamente en la zona RAW del Data Lake en S3. Este proceso alimenta las fases posteriores de ETL en EMR y la generación de indicadores.

