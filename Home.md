README — Hito 1
Preparación del Entorno

1. Introducción

Este primer hito corresponde a la preparación completa del entorno técnico que permitirá construir posteriormente el pipeline batch de datos para el análisis de COVID-19 en Colombia.

El objetivo es dejar configurados todos los recursos base: almacenamiento, base de datos relacional, conectividad y organización del repositorio. Esto garantiza que las siguientes etapas (ingesta, procesamiento ETL, analítica y exposición) puedan ejecutarse de manera fluida.

2. Objetivos del Hito

Crear un bucket S3 con la estructura inicial del proyecto.

Crear y configurar una base de datos en RDS (PostgreSQL o MySQL).

Insertar datos complementarios y validar la conexión.

Organizar la estructura del repositorio GitHub para soportar el pipeline completo.

3. Estructura del bucket S3

El bucket se construye con tres zonas, siguiendo la arquitectura de datos tipo lakehouse:

proyecto3-david/
    raw/
    trusted/
    refined/


Cada carpeta representará una etapa del ciclo de vida de los datos:

raw/: datos sin procesar provenientes de API y RDS.

trusted/: datos limpios estandarizados mediante Spark.

refined/: resultados finales e indicadores listos para análisis y consumo.

4. Configuración de la base de datos RDS

Se despliega una instancia PostgreSQL db.t3.micro, la cual contendrá las tablas complementarias para enriquecer la información proveniente de Datos Abiertos.

4.1 Tablas creadas

municipios

departamentos

eps

hospitales

covid_extra (tabla simulada con datos adicionales)

Cada tabla contiene al menos 1000 registros simulados, y se validó la correcta inserción mediante herramientas como DBeaver.

4.2 Verificación de la conexión

Se probó la conectividad hacia la instancia RDS:

Validación del host público

Prueba de consultas básicas (SELECT * FROM municipios LIMIT 5;)

Confirmación de puertos y grupos de seguridad

5. Organización del repositorio GitHub

El repositorio queda estructurado para soportar todas las fases del proyecto:

/ingestion
    /lambda_api
    /lambda_rds
/emr
    /steps
    /scripts
/athena
/api
/documentation
README.md


Esta estructura permitirá añadir componentes sin perder claridad a medida que el pipeline crece.