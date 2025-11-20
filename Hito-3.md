# HITO 3 — Procesamiento ETL en EMR

Este hito marca el inicio de la fase **Trusted** dentro del Data Lake. Aquí realizamos la limpieza, normalización y unificación de los datos provenientes de las capas RAW: **API COVID** y **RDS**.  
Toda la lógica de transformación se ejecuta en **Amazon EMR** mediante un **Spark Step**.

---

## Objetivo del Hito
Transformar y estandarizar los datos provenientes de múltiples fuentes, generando un dataset unificado y optimizado en formato **Parquet**, listo para consultas analíticas y consumo en fases posteriores.

---

## Creación de EMR de forma automática

```shell
CLUSTER_ID=$(aws emr create-cluster \
  --region $REGION \
  --name "pipeline-proyecto3" \
  --release-label emr-7.12.0 \
  --applications Name=Spark \
  --instance-type m5.xlarge \
  --instance-count 3 \
  --use-default-roles \
  --ec2-attributes SubnetId=$SUBNET \
  --auto-terminate \
  --steps Type=CUSTOM_JAR,Name="ETL-step",ActionOnFailure=CONTINUE,Jar="command-runner.jar",Args=["spark-submit","--deploy-mode","client","--master","yarn","s3://s3-proyecto3-sd/scripts/etl/etl_step.py"] \
        Type=CUSTOM_JAR,Name="ANALYTICS-step",ActionOnFailure=CONTINUE,Jar="command-runner.jar",Args=["spark-submit","--deploy-mode","client","--master","yarn","s3://s3-proyecto3-sd/scripts/etl/analytics_step.py"] \
  --query "ClusterId" --output text)
```
Codigo completo en `emr/scripts/run.sh`

## Tareas Ejecutadas

### 1. Desarrollo del script Spark `etl_step.py`

El script Spark realiza las siguientes operaciones principales:

#### Lectura de datos desde S3 (Capa RAW)
- `raw/covid_api/`
- `raw/rds/`

#### Limpieza y estandarización
- Normalización de **fechas** a un formato único.
- Corrección y homogenización de **nombres de departamentos**.
- Eliminación y/o imputación de **valores nulos** críticos.
- Conversión de tipos (string → date, string → numeric, etc.).

#### Unión de datasets
Los conjuntos de datos se unen mediante:
- Municipio
- Departamento
- Códigos dane

> El resultado es una tabla consolidada con información limpia, uniforme y lista para análisis.

#### Escritura de la salida optimizada
El dataset final se almacena en formato **CSV**, en la zona Trusted: s3://proyecto3/trusted/covid_merged/

---

### 3. Pruebas de Ejecución Manual

Se realizaron pruebas:

- Carga del Spark step desde la consola EMR.
- Validación de logs (stdout / stderr) en Amazon EMR y CloudWatch.
- Revisión de la carpeta `trusted/covid_merged/` para confirmar generación de datos.
- Validación del esquema del CSV usando Athena.

---

### 4. Automatización desde AWS CloudShell

Para facilitar la ejecución sin intervenir manualmente en EMR:

- Se creó un script ejecutable desde **CloudShell**.
- El script invoca el **add-steps** del EMR automáticamente.
- Reduce a un solo comando la ejecución del ETL diario o bajo demanda.

---

## Resultado Final del Hito 3

El sistema cuenta ahora con un proceso ETL estable, modular y escalable bajo EMR + Spark.  
Los datos limpios y unificados en **`trusted/covid_merged/`** sirven como base para:

- Analisis con SparkSQL
- Modelos de machine learning  
- Dashboards y análisis con Athena  
- KPIs para fases posteriores  

Este hito consolida la transición desde **RAW → TRUSTED**, fortaleciendo la calidad y confiabilidad del Data Lake.

---
