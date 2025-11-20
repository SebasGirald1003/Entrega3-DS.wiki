# Preparación del Entorno

## Introducción
Este primer hito corresponde a la preparación completa del entorno técnico que permitirá construir posteriormente el pipeline batch de datos para el análisis de COVID-19 en Colombia.

El objetivo es dejar configurados todos los recursos base: almacenamiento, base de datos relacional, conectividad y organización del repositorio. Esto garantiza que las siguientes etapas (ingesta, procesamiento ETL, analítica y exposición) puedan ejecutarse de manera fluida.

---

## Objetivos del Hito
- Crear un bucket S3 con la estructura inicial del proyecto.  
- Crear y configurar una base de datos en RDS (PostgreSQL).  
- Insertar datos complementarios y validar la conexión.  
- Organizar la estructura del repositorio GitHub para soportar el pipeline completo.

---

## Estructura del bucket S3
El bucket se construye con tres zonas, siguiendo la arquitectura de datos tipo lakehouse, y además tiene otras tres carpetas necesarias para la implementación explicadas a continuación.
 
```bash
s3-proyecto3-sd/
  athena/
  emr/
  raw/
  refined/
  scripts/
  trusted/
```

Cada carpeta representará una etapa del ciclo de vida de los datos:

- **athena/**: guarda las consultas realizadas a la base de datos `covid_db` con los datos refinados.
- **emr/**: guarda los logs de todos los emr creados de manera automática por el script.
- **raw/**: datos sin procesar provenientes de API y RDS.   
- **refined/**: resultados finales e indicadores listos para análisis y consumo.
- **scripts/**: almacena scripts de python usados por los diferentes servicios: AWS Lambda y AWS Glue.
- **trusted/**: datos limpios estandarizados mediante Spark. 

![S3](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/CreacionBucketS3.png)

---

## Configuración de la base de datos RDS

Se despliega una instancia **PostgreSQL db.t3.micro**, la cual contendrá las tablas complementarias para enriquecer la información proveniente de Datos Abiertos.

### Tablas creadas
- municipios  
- departamentos  
- eps  
- hospitales  
- covid_extra (tabla simulada con datos adicionales)

Cada tabla contiene al menos **1000 registros simulados**, y se validó la correcta inserción mediante herramientas como **DBeaver**.

<img width="800" height="400" alt="CreacionBD-RDS" src="https://github.com/user-attachments/assets/88d19de5-a821-4947-8d37-7778fde91d6c" />

<img width="800" height="400" alt="GestionBD-BDBeaver" src="https://github.com/user-attachments/assets/dbe45b73-2829-4557-b029-25afffafd890" />

### Verificación de la conexión
Se probó la conectividad hacia la instancia RDS mediante:

- Validación del host público  
- Prueba de consultas básicas:  
  ```sql
  SELECT * FROM municipios LIMIT 5;

## Security Groups
Estos SG serán importantes para más adelante
### Security Group 1: 
A este pertenecen el S3, RDS y otros servicios utilizados
  
![SG1](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/SecurityGroup1.png)

### Security Group 2: 
Este es el security group del EMR Master (Ya configurado gracias al laboratorio 3), utilizado por cada EMR creado automaticamente. Los EMR también utilizan como grupo secundario el Security Group 1.
  
![SG2](https://github.com/SebasGirald1003/Entrega3-DS/blob/main/media/SecurityGroup2.png)
