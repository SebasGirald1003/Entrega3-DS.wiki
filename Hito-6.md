# Automatización Total del Pipeline

## Introducción

Este hito marca la culminación del proyecto, integrando todos los componentes en un **pipeline completamente automatizado**. El objetivo es ejecutar de forma secuencial e ininterrumpida todas las etapas: captura, ingesta, procesamiento, análisis y exposición, sin intervención manual.

---

## Objetivos del Hito

1. Automatizar la ejecución de todos los componentes del sistema.
2. Integrar Lambda, Glue, EMR y exposición por API en un solo script.
3. Permitir demostración completa del sistema operando de punta a punta.

---

## Script de Automatización `run.sh`

El archivo `emr/scripts/run.sh` orquesta todas las tareas del pipeline:

### 1. Limpieza de datos previos
- Elimina las carpetas `raw/`, `trusted/` y `refined/` del bucket S3.

### 2. Ingesta de datos COVID desde API
- Invoca una función **Lambda** que extrae datos de `https://www.datos.gov.co/resource/gt2j-8ykr.json`.
- Guarda los resultados como CSV en `s3://s3-proyecto3-sd/raw/covid_api/YYYY-MM-DD/data.csv`.

### 3. Ingesta de datos desde RDS
- Ejecuta un **Glue Job** que extrae tablas (`municipios`, `hospitales`, `covid_extra`) desde una instancia RDS PostgreSQL.
- Guarda los datos en CSV en `s3://s3-proyecto3-sd/raw/rds/`.

### 4. Procesamiento en Amazon EMR
- Crea un clúster EMR con 2 instancias `m5.xlarge`.
- Ejecuta 2 steps en secuencia:
  - `etl_step.py`: limpia y unifica los datos (RAW → TRUSTED).
  - `analytics_step.py`: genera indicadores analíticos (TRUSTED → REFINED).
- El clúster se autodestruye al finalizar.

### 5. Exposición mediante Lambda Function URL
- Invoca una función Lambda que publica los indicadores como JSON.
- Accede a los archivos en `refined/indicadores/` para construir la respuesta.

### 6. Exposición de la URL de acceso a los datos
- Al final muestra la URL en la que está el json accesible de manera pública.

---

## Características Clave del Script

- **Robustez**: manejo de errores en Glue con monitoreo del estado del job.
- **Secuencialidad**: garantiza el orden correcto del pipeline.
- **Integración total**: orquesta servicios heterogéneos de AWS (Lambda, S3, EMR, Glue).

---

## Resultado Final

El sistema puede ejecutarse desde una sola terminal mediante:

```bash
chmod +x run.sh
./run.sh
```

Esto activa un flujo completo que simula un ciclo real de ingesta, procesamiento y visualización de datos en una arquitectura batch moderna. Esta automatización demuestra la madurez y cohesión del proyecto final.