# Hito 4 — Analítica con Spark SQL en EMR

## Introducción

Este hito representa la fase analítica del pipeline batch, en la cual se generan indicadores clave sobre la evolución del COVID-19 en Colombia a partir de los datos ya preparados en la capa **Trusted**. La analítica se realiza mediante Spark SQL sobre Amazon EMR, y los resultados son almacenados en la capa **Refined** del Data Lake.

---

## Objetivos del Hito

- Construir indicadores epidemiológicos a nivel nacional y departamental.
- Implementar un script Spark SQL (`analytics_step.py`) que ejecute consultas sobre los datos consolidados.
- Almacenar los resultados en S3 en un formato estructurado para su posterior consumo por Athena y APIs.
- Automatizar la ejecución analítica mediante Steps en Amazon EMR.

---

## Indicadores Calculados

Las siguientes métricas fueron desarrolladas como parte del script:

1. **Casos totales por departamento**  
2. **Casos por municipio**  
3. **Casos por fecha de reporte**  
4. **Tasa de mortalidad por departamento**  
5. **Tasa de recuperación por departamento**  
6. **Top 10 municipios más afectados**

Cada indicador se calcula a través de sentencias SQL ejecutadas sobre una tabla temporal llamada `covid`, registrada a partir del dataset en la zona Trusted.

---

## Estructura del Script `analytics_step.py`

El script realiza:

- Lectura de los datos desde `s3://s3-proyecto3-sd/trusted/covid_merged/<fecha>/*.csv`
- Registro de la tabla temporal `covid`
- Ejecución de 6 consultas Spark SQL
- Escritura de los resultados en la zona Refined en formato **CSV**

### Ejemplo de rutas generadas:

```bash
s3://s3-proyecto3-sd/refined/indicadores/casos_por_departamento/
s3://s3-proyecto3-sd/refined/indicadores/tasa_mortalidad/
...
```

---

## Automatización del Step en EMR

La ejecución de este análisis fue automatizada mediante un **Step** en Amazon EMR, definido dentro del archivo `run.sh`.

- El cluster EMR se crea dinámicamente con los scripts `etl_step.py` y `analytics_step.py` como pasos consecutivos.
- Cada Step es declarado con `Type=CUSTOM_JAR`, utilizando el JAR `"command-runner.jar"` para invocar `spark-submit` desde S3.
- Al finalizar, el cluster se **autotermina**, reduciendo costos y manteniendo la arquitectura limpia.

### Fragmento del comando EMR en `run.sh`:

```bash
--steps Type=CUSTOM_JAR,Name="ETL-step",Args=["spark-submit",..., "s3://s3-proyecto3-sd/scripts/etl/etl_step.py"],
       Type=CUSTOM_JAR,Name="ANALYTICS-step",Args=["spark-submit",..., "s3://s3-proyecto3-sd/scripts/etl/analytics_step.py"]
```

---

## Validaciones Realizadas

- Verificación de los datasets generados en `refined/indicadores/`
- Lectura de los archivos CSV desde Athena.
- Validación del contenido y formato de los resultados.
- Revisión de logs en Amazon EMR y CloudWatch para cada Step.

---

## Resultado Final

El pipeline analítico fue ejecutado exitosamente, generando indicadores críticos sobre la pandemia a partir de datos consolidados. Los resultados están disponibles para consulta automática mediante Athena y API, marcando la transición desde la capa **Trusted → Refined**.

