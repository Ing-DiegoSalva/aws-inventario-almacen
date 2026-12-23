# Inventario de un almacén en AWS

Proyecto integrador del curso **Desarrollo de Soluciones Cloud Básico** (ISIL, NRC 4530, Grupo 03, Evaluación Integral 2026-20). Es una aplicación CRUD de inventario desplegada en AWS (región `us-east-1`), con almacenamiento privado de archivos, mensajería asíncrona, auditoría, notificaciones y monitoreo.

> Trabajo grupal de 4 integrantes. En este repositorio documento la arquitectura y mi parte del trabajo.

## Mi aporte

- Aplicación CRUD de productos en **EC2** (alta con foto, listado, edición y eliminación).
- Base de datos MySQL en **RDS** privada (tablas `categorias` y `productos`).
- Bucket **S3** privado para las fotos, con acceso mediante URL prefirmada.
- Presupuesto mensual de USD 5 con alerta por correo al 80 %.
- Código de envío de eventos a **SQS** desde la aplicación.

Mis compañeras y compañero trabajaron en las pruebas y la demo, y en la cola de mensajes, la auditoría, la seguridad IAM, la alarma de CPU y los costos.

## Arquitectura

```
Navegador -> EC2 (app CRUD) -> RDS MySQL (inventario)
                |-> S3 privado (fotos, URL prefirmada de 300 s)
                |-> SQS (cola de registros) -> Worker en EC2
                                                |-> DynamoDB (auditoría)
                                                |-> SNS (correo)
SQS -> DLQ (mensajes no procesados tras 3 recepciones)
IAM (rol de instancia) + CloudWatch (alarma de CPU) -> SNS
```

| Servicio | Uso |
| --- | --- |
| EC2 (t3.micro) | Aplicación CRUD y worker (servicio systemd) |
| RDS MySQL | Base `almacen_g03`, sin acceso público |
| S3 | Archivos privados con Block Public Access |
| SQS + DLQ | Cola de eventos y cola de mensajes fallidos |
| SNS | Correos de alta, edición y eliminación |
| DynamoDB | Tabla de auditoría (capacidad bajo demanda) |
| IAM | Rol de instancia con permisos mínimos, sin access keys |
| CloudWatch | Alarma de CPU con acción hacia SNS |

## Flujo de un evento

1. La aplicación guarda el producto en RDS y la foto en S3.
2. Envía un mensaje a SQS.
3. El worker lo lee, lo guarda en DynamoDB, publica el aviso por SNS y borra el mensaje.
4. Si el mensaje es inválido, SQS lo reintenta 3 veces y lo manda a la DLQ.

## Seguridad

- La base de datos RDS no es pública: su Security Group solo permite MySQL (3306) desde el Security Group de la aplicación.
- El bucket S3 tiene el acceso público bloqueado. Sin firma el acceso da `AccessDenied` y con la URL vencida da `Request has expired`.
- La aplicación y el worker usan el rol de la instancia (IAM), sin claves en el código. Las políticas se limitan a acciones y recursos concretos.

## Pruebas realizadas

Alta con foto, listado, edición de stock, eliminación, acceso a S3 sin firma, URL vencida, mensaje inválido hacia la DLQ y el flujo completo alta, auditoría y correo.

## Costos

Estimación con AWS Pricing Calculator: unos USD 27.55 al mes (USD 23.82 en la versión anterior del proyecto). El aumento se debe sobre todo a la IPv4 pública. Durante el curso se usaron créditos y un presupuesto de USD 5 como control.

## Tecnologías

AWS (EC2, RDS, S3, SQS, SNS, DynamoDB, IAM, CloudWatch), MySQL, Python, systemd, AWS CLI.

## Autor

Diego Salva · Egresado de Desarrollo de Sistemas de Información, ISIL · [GitHub](https://github.com/Ing-DiegoSalva)
