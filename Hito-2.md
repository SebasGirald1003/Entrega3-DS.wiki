# Hito 2 — Ingesta Automática hacia S3 (RAW)

## Introducción
El Hito 2 implementa la primera etapa funcional del pipeline batch: la captura automática de datos desde la API oficial de COVID-19 en Colombia y su almacenamiento en la zona RAW del bucket S3. Es un componente crítico porque suministra los datos base utilizados en las siguientes fases de procesamiento y análisis.

---

## Objetivos del Hito
- Crear una función Lambda para consumir la API oficial.
- Almacenar los datos crudos en S3 siguiendo una estructura basada en fecha.
- Programar la ejecución automática mediante EventBridge.
- Validar la ingesta completa, desde la ejecución hasta la escritura en RAW.

---

## Arquitectura de Ingesta

### AWS Lambda
La función Lambda:
- Realiza petición GET al endpoint público.
- Recibe datos en formato JSON.
- Crea la ruta dinámica: s3://proyecto3/raw/covid_api/YYYY-MM-DD/data.json

- Guarda los datos sin procesar en la zona RAW.

### Amazon EventBridge
Orquesta la ejecución automática:
- Frecuencia diaria.
- Soporte para ejecución manual durante pruebas.

### Zona RAW en S3
Estructura utilizada:

```bash
proyecto3-david/
└── raw/
  └── covid_api/
      └── YYYY-MM-DD/
          └── data.json

```

## API Utilizada

https://www.datos.gov.co/resource/gt2j-8ykr.json

## Flujo de Funcionamiento de la Lambda

1. La Lambda envía una solicitud GET al endpoint de Datos Abiertos.
2. Recibe la respuesta completa en JSON.
3. Genera automáticamente la carpeta correspondiente al día de ejecución:

    ```
    YYYY-MM-DD/
    ```

4. Guarda el archivo en:

    ```
    s3://proyecto3/raw/covid_api/...
    ```

5. Registra logs de éxito y fallos en CloudWatch.

### Ejemplo de salida en S3

s3://proyecto3/raw/covid_api/2025-11-19/data.json

## Pruebas Realizadas

- Ejecución manual desde la consola Lambda.
- Validación del archivo generado en la ruta RAW.
- Revisión de logs en CloudWatch.
- Confirmación de permisos IAM (PutObject sobre S3).
- Prueba del cron de EventBridge.
- Verificación del contenido JSON descargado.

---

## Estructura del Repositorio para este Hito

```bash
/ingestion
    /lambda_api
        lambda_handler.py
        requirements.txt
        README.md
/emr
/athena
/api
/documentation
README.md
```

## Resultado

El sistema está habilitado para capturar diariamente los datos oficiales de COVID-19 desde Datos Abiertos Colombia y almacenarlos automáticamente en la zona RAW del Data Lake en S3. Este proceso alimenta las fases posteriores de ETL en EMR y la generación de indicadores.

### Ingesta desde RDS (Extracción incremental de tablas)

En esta tarea implementamos la ingesta **incremental** desde una base de datos **AWS RDS**, enviando los datos hacia la capa **raw** del Data Lake en S3. Esta ingesta se realiza mediante **AWS Glue Python Shell**, ideal para procesos ETL ligeros, rápidos y asíncronos.

#### Objetivo
Extraer únicamente los datos nuevos o modificados desde RDS, evitando cargas completas innecesarias y optimizando costos y tiempos de procesamiento.

#### Razones por las que usamos Glue Python Shell
- Funciona perfectamente en **AWS Academy**.
- No requiere instalar librerías adicionales.
- Incluye por defecto los **drivers para RDS**.
- Es 100% compatible con scripts simples de ingesta.
- Ideal para pipelines **asíncronos** sin necesidad de Spark.

#### Pasos principales de la tarea
1. Crear un **AWS Glue Job (Python Shell)** dedicado a las extracciones RDS.
2. Utilizar credenciales almacenadas en **AWS Secrets Manager** para garantizar seguridad.
3. Establecer la conexión con la base de datos RDS.
4. Ejecutar una consulta **incremental** utilizando un campo clave (ej. `updated_at`, `created_at`, `id`, etc.).
5. Exportar los resultados hacia S3 en formato **Parquet**, dentro de: s3://proyecto3/raw/rds/<nombre_tabla>/

6. Actualizar el valor de control `last_run` guardado en S3 o en una tabla auxiliar.
7. Asegurar que cada ejecución procese únicamente los datos nuevos.

#### Resultado 
- Los datos de RDS comienzan a poblar la capa **raw** del Data Lake.
- La información llega en un formato **óptimo (Parquet)** para posteriores transformaciones.
- Se habilita una ingesta continua, confiable y eficiente.

