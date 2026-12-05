# Pipeline de datos de temperatura en AWS

Proyecto de la asignatura Infraestructura para la Computación de Altas Prestaciones (Grado en Ciencia e Ingeniería de Datos, UPCT), hecho en equipo de 3.

La idea es subir un CSV con medidas semanales de temperatura a S3 y que se procese solo: los datos se guardan en DynamoDB, se manda una alerta si la desviación es demasiado alta y se pueden consultar desde una API REST desplegada en contenedores con balanceo de carga.

## Arquitectura

![Arquitectura](img/arquitectura.png)

## Cómo funciona

1. Al subir un CSV al bucket, S3 lanza la función Lambda (`lambda_ingesta.py`).
2. La Lambda lee cada fila (`Fecha`, `Medias`, `Desviaciones`), saca el mes y el año, y la guarda en la tabla `proy-medidas` de DynamoDB.
3. Si la desviación de una semana pasa de 0.5, manda un aviso por email con SNS.
4. La API (`proy-app.py`) consulta la tabla y devuelve estadísticas por mes:

| Endpoint | Devuelve |
|---|---|
| `/temp?month=M&year=A` | Temperatura media del mes |
| `/sd?month=M&year=A` | Desviación máxima del mes |
| `/maxdiff?month=M&year=A` | Diferencia entre el máximo del mes y el del mes anterior |

Tabla con los 380 registros cargados después de subir los CSV:

![DynamoDB](img/dynamodb.png)

Respuesta de la API:

![API](img/api-temp.png)

## Escalabilidad

Después de probar la API en una única EC2, la desplegamos de forma escalable:

- La imagen Docker se sube a un repositorio de **ECR**.
- Un clúster de **ECS** ejecuta el servicio con 2 réplicas.
- Un **Application Load Balancer** reparte el tráfico entre las dos subredes públicas (us-east-1a y us-east-1b).
- Un **endpoint de VPC** de tipo Gateway permite a los contenedores acceder a DynamoDB.

La API respondiendo a través del balanceador:

![Balanceador](img/balanceador.png)

## Infraestructura como código

`proy-infraestructura.yaml` es una plantilla de CloudFormation que crea la VPC con dos subredes públicas, el Internet Gateway, la tabla de rutas, los grupos de seguridad (puertos 22, 80 y 5000), la instancia EC2 con Docker y su volumen EBS, y el bucket S3. La Lambda, DynamoDB, SNS, ECR, ECS y el balanceador se configuraron desde la consola.

## Archivos

- `lambda_ingesta.py`: ingesta del CSV de S3 a DynamoDB y alertas
- `proy-app.py`: API REST con Flask
- `proy-Dockerfile` y `proy-requirements.txt`: contenedor de la API
- `proy-infraestructura.yaml`: plantilla de CloudFormation
- `proy-comandos_cli.txt`: comandos usados para desplegar la API en la EC2
- `Temperatura.csv`: datos de ejemplo

## Tecnologías

AWS (S3, Lambda, DynamoDB, SNS, EC2, CloudFormation, ECR, ECS, ALB), Python, boto3, Flask y Docker.
