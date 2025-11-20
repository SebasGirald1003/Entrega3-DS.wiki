# Exposición de Resultados (Athena + Function URL)

## Introducción

Este hito aborda la fase de **exposición** de los datos analizados, permitiendo que los indicadores generados puedan ser accedidos por herramientas de consulta como **Athena** o por aplicaciones cliente mediante una **Function URL** de AWS Lambda. Esto transforma el sistema en una verdadera arquitectura de datos accesible y reutilizable.

---

## Parte A — Exposición con Amazon Athena

### Objetivo
Permitir la consulta interactiva de los indicadores generados mediante SQL, usando **AWS Athena** conectado al **Glue Data Catalog**.

### Configuración Realizada

Se creó una base de datos en Glue llamada `covid_db` y se registraron las siguientes tablas externas sobre la capa **Refined**:

- `casos_por_municipio`
- `casos_por_departamento`
- `casos_por_fecha`
- `tasa_mortalidad`
- `tasa_recuperacion`
- `top_10_municipios`

Cada tabla se definó con el siguiente esquema general:

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS covid_db.casos_por_departamento (
  departamento STRING,
  total_casos BIGINT
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES ('separatorChar' = ',', 'quoteChar' = '"')
LOCATION 's3://s3-proyecto3-sd/refined/indicadores/casos_por_departamento/'
TBLPROPERTIES ('skip.header.line.count'='1');
```
Las demás querys se encuentran en `athena/query.sql`

### Vista de Athena

![Athena1](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/AthenaQuerys.png)

### Validación
- Se ejecutaron consultas sobre las tablas en Athena.
- Se comprobó la integridad de los datos y su correspondencia con los indicadores generados por Spark.

---

## Parte B — Exposición mediante API

### Objetivo
Publicar los resultados del análisis como una API REST para facilitar su integración con dashboards, clientes web o sistemas externos.

### Implementación

Se desarrolló una **Función Lambda** que:

- Se conecta al bucket S3 `s3-proyecto3-sd`
- Lee las carpetas refinadas en `refined/indicadores/`
- Devuelve los datos como un JSON estructurado por tipo de indicador

```json
{
  "casos_por_departamento": [...],
  "casos_por_fecha": [...],
  "tasa_mortalidad": [...],
  ...
}
```
Ruta de acceso: https://tos5re76zbkdv7xacw4tmd3kne0hsjkv.lambda-url.us-east-1.on.aws/

### Configuración Lambda Function

![LambdaApi1](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/LambdaExposicionAPIConfig1.png)
  
![LambdaApi2](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/LambdaExposicionAPIConfig2.png)

### Integración
- En AWS Academy no fue posible usar API Gateway directamente.
- Se utilizó **Lambda Function URL** como alternativa para exponer la API.
- Se configuró CORS para permitir el acceso desde clientes externos.

### Validaciones
- Pruebas con clientes REST como Postman.
- Confirmación de headers, CORS y formato JSON.
- Pruebas de latencia y volumen de respuesta.

---

## Resultado Final

El sistema ahora permite exponer los datos analíticos generados por Spark mediante:

- **Consultas SQL en Athena** sobre tablas definidas en Glue.
- **API REST sin servidor**, accediendo directamente a S3 mediante Lambda Function URL.

Esto habilita el consumo de los resultados por aplicaciones de BI, integraciones externas o exploración interactiva.