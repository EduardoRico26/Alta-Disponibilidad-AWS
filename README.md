
# ARSW - Alta Disponibilidad con Application Load Balancer en AWS

**Author:** Eduardo Rico Duarte 

**Course:** Software Architectures (ARSW)

**Escuela Colombiana de Ingeniería Julio Garavito**

---

## 1. Introducción 


En este laboratorio se implementó una arquitectura básica de alta disponibilidad en AWS utilizando:

- Amazon EC2 (dos instancias)
- Application Load Balancer (ALB)
- Target Group con Health Checks
- Security Groups
- Dos zonas de disponibilidad (AZ)

---

## 2. Conceptos base

### 2.1 ¿Qué es alta disponibilidad?

Es la capacidad de un sistema para mantenerse operativo incluso cuando alguno de sus componentes falla.

Un sistema con una sola instancia tiene un **punto único de falla**:

```
Usuario
  ↓
Servidor único
```

Una arquitectura de alta disponibilidad introduce redundancia:

```
Usuario
  ↓
Balanceador de carga
  ↓
Servidor A     Servidor B
```

Si el Servidor A falla, el balanceador envía el tráfico al Servidor B.

### 2.2 Disponibilidad vs. Escalabilidad

- **Disponibilidad:** ¿el sistema sigue funcionando si algo falla?
- **Escalabilidad:** ¿el sistema puede atender más carga si aumenta la demanda?

Una arquitectura puede ser escalable pero no altamente disponible (si todo está en una sola zona), o altamente disponible pero no escalar automáticamente (si no tiene Auto Scaling). Este laboratorio se centró en **alta disponibilidad mediante balanceo de carga**.

### 2.3 Application Load Balancer

Recibe las solicitudes de los usuarios y las distribuye entre varios servidores, operando a nivel HTTP/HTTPS. Permite configurar **health checks** para enviar tráfico únicamente a los targets saludables.

### 2.4 Target Group

Grupo de destinos (en este caso, dos instancias EC2) a los cuales el balanceador envía tráfico.

### 2.5 Health Check

Verificación periódica que realiza el balanceador para saber si una instancia puede recibir tráfico (ej. `GET /health`). Si responde correctamente se considera *healthy*; si no, se marca como *unhealthy* y deja de recibir tráfico.

---

## 3. Arquitectura implementada

```
Usuario / Navegador / curl
          │
          ▼
Application Load Balancer (DNS público)
          │
    ┌─────┴─────┐
    ▼           ▼
EC2 Web A    EC2 Web B
AZ 1         AZ 2
Apache HTTPD Apache HTTPD
```

Cada instancia sirve una página HTML distinta, generada dinámicamente vía User Data, que muestra:

- Nombre de la instancia
- Instance ID
- Zona de disponibilidad
- Estado del servicio

---

## 4. Desarrollo paso a paso

### 4.1 Creación de los Security Groups

Se crearon dos Security Groups:

- **`sg-alb-ha`**: permite tráfico HTTP (puerto 80) desde Internet (`0.0.0.0/0`) hacia el Load Balancer.
- **`sg-ec2-ha`**: permite tráfico HTTP (puerto 80) únicamente desde `sg-alb-ha`, es decir, solo el balanceador puede comunicarse con las instancias — no está expuesto directamente a Internet.

![Security Groups](./imagenes/security.png)

### 4.2 Creación de las instancias EC2

Se lanzaron dos instancias Amazon Linux 2023 (t2.micro/t3.micro), cada una en una zona de disponibilidad distinta, con un script de **User Data** que instala y configura Apache HTTPD automáticamente, generando una página HTML personalizada con el Instance ID y la AZ real de cada máquina, además del endpoint `/health` usado por el balanceador.

- **web-ha-a** → Zona de disponibilidad 1
- **web-ha-b** → Zona de disponibilidad 2

![Instancias EC2](./imagenes/instances.png)

### 4.3 Verificación individual de las instancias

Se accedió a la página web de cada instancia para confirmar que cada una respondía con su propia identidad visual (tarjeta azul para A, tarjeta verde para B):

**Instancia A:**

![Instancia A en navegador](./imagenes/instancia1.png)

**Instancia B:**

![Instancia B en navegador](./imagenes/instancia2.png)

También se verificó el endpoint de salud (`/health`) de cada una, confirmando la respuesta `OK`:

**Health check Instancia A:**

![Health check instancia A](./imagenes/I1H.png)

**Health check Instancia B:**

![Health check instancia B](./imagenes/I2H.png)

### 4.4 Creación del Target Group

Se creó el Target Group **`tg-ha-web`** (protocolo HTTP, puerto 80), registrando ambas instancias (`web-ha-a` y `web-ha-b`) como targets, con la siguiente configuración de health check:

| Parámetro | Valor |
|---|---|
| Protocolo | HTTP |
| Path | `/health` |
| Puerto | traffic port |
| Healthy threshold | 2 |
| Unhealthy threshold | 2 |
| Timeout | 5 segundos |
| Interval | 15 segundos |
| Success codes | 200 |

![Target Group creado](./imagenes/target.png)

### 4.5 Creación del Application Load Balancer

Se creó el ALB **`alb-ha-web`**, de tipo *Internet-facing*, distribuido en al menos dos zonas de disponibilidad con subnets públicas, asociado al Security Group `sg-alb-ha`, con un listener HTTP:80 que reenvía el tráfico al Target Group `tg-ha-web`.

![Application Load Balancer](./imagenes/load.png)

### 4.6 Verificación de salud de los targets

Una vez desplegado el balanceador, se validó en el Target Group que ambas instancias aparecieran registradas y en estado **Healthy**, confirmando que el ALB ya podía enviarles tráfico:

![Targets registrados y Healthy](./imagenes/checks.png)

### 4.7 Prueba del balanceo de carga

Se accedió repetidamente al DNS público del Load Balancer, confirmando que el tráfico se distribuía entre ambas instancias de forma alternada:

**Petición respondida por Instancia A:**

![DNS respondiendo Instancia A](./imagenes/DNS1.png)

**Petición respondida por Instancia B:**

![DNS respondiendo Instancia B](./imagenes/DNS2.png)

### 4.8 Simulación de falla

Se detuvo manualmente la instancia **web-ha-a** (`Instance state → Stop instance`) para simular una caída:

![Instancia detenida](./imagenes/stopped.png)

Transcurridos unos segundos, el Target Group detectó que la instancia ya no respondía al health check y la marcó como **Unhealthy**, dejando de enviarle tráfico:

![Target en estado Unhealthy](./imagenes/targetunhealthy.png)

Al volver a probar el DNS del Load Balancer, el sistema **continuó respondiendo sin interrupciones**, sirviendo todas las solicitudes desde la instancia B, lo que demuestra que la caída de un componente no afectó la disponibilidad general del servicio.

### 4.9 Recuperación de la instancia

Se inició nuevamente la instancia `web-ha-a`:

![Instancia iniciada nuevamente](./imagenes/iniciada.png)

Tras superar los status checks, el Target Group volvió a marcarla como **Healthy**, y al probar de nuevo el DNS del balanceador, el tráfico volvió a alternar entre ambas instancias como al inicio.

---

## 5. Actividad 1: Análisis del balanceo

**¿Qué instancia respondió primero?**
En las primeras pruebas respondió la instancia A, aunque esto varía en cada ejecución porque el ALB no sigue un orden fijo predecible por el usuario; simplemente rota las solicitudes entre los targets saludables disponibles.

**¿El balanceador alternó entre ambas instancias?**
Sí. Al refrescar varias veces el navegador y al ejecutar múltiples peticiones con `curl`, las respuestas alternaron entre la tarjeta de la Instancia A y la de la Instancia B, confirmando que el ALB distribuye el tráfico entre los dos targets registrados.

**¿Qué información permite confirmar que hay más de una instancia activa?**
Cada página HTML muestra dinámicamente el **Instance ID** y la **Availability Zone** real de la máquina que respondió (generados en tiempo de arranque vía User Data). Al ver IDs y zonas distintas en respuestas sucesivas, se confirma que efectivamente hay dos servidores diferentes atendiendo las solicitudes.

**¿Qué papel cumple el Target Group?**
Actúa como el registro de destinos (instancias EC2) hacia los cuales el Load Balancer puede enviar tráfico. Además centraliza la configuración del protocolo, puerto y health checks que determinan si cada instancia está en condiciones de recibir solicitudes.

**¿Qué papel cumplen los health checks?**
Permiten al Target Group verificar periódicamente, mediante solicitudes HTTP al path `/health`, si cada instancia está respondiendo correctamente. Si una instancia falla las verificaciones consecutivas configuradas, se marca como *Unhealthy* y el balanceador deja de enviarle tráfico automáticamente, sin intervención manual.

**¿Por qué el usuario no necesita conocer las IP públicas de las instancias?**
Porque el usuario solo interactúa con el **DNS público del Load Balancer**, que es un punto de entrada único y estable. El ALB se encarga internamente de decidir a cuál instancia enviar cada solicitud, lo cual desacopla al cliente de la infraestructura real detrás del sistema y permite agregar, quitar o reemplazar instancias sin que el usuario perciba ningún cambio.

---

## 6. Actividad 2: Análisis de falla

**¿Qué ocurrió cuando se detuvo la instancia A?**
Dejó de responder a las verificaciones de salud (`/health`) del Target Group. Tras dos chequeos fallidos consecutivos (unhealthy threshold: 2), el Target Group la marcó como *Unhealthy*.

**¿El sistema completo dejó de estar disponible?**
No. El Load Balancer continuó respondiendo todas las solicitudes utilizando la instancia B, que permaneció saludable. El servicio, visto desde el usuario, no presentó ninguna interrupción.

**¿Qué hizo el Load Balancer cuando detectó la falla?**
Dejó de enviar tráfico al target marcado como *Unhealthy* (instancia A) y concentró todas las solicitudes entrantes en el target que seguía saludable (instancia B), de forma automática y sin intervención manual.

**¿Qué diferencia habría si solo existiera una instancia?**
Si solo existiera una instancia y esta se detuviera o fallara, el sistema completo quedaría fuera de servicio, ya que no habría un target alternativo al cual redirigir el tráfico. Esto representaría un punto único de falla.

**¿Qué atributo de calidad mejora esta arquitectura?**
Principalmente la **disponibilidad**, y en menor medida la **tolerancia a fallos** y la **resiliencia**, ya que el sistema es capaz de seguir operando y de recuperarse ante la caída de un componente sin que el usuario final perciba una interrupción total del servicio.

---

## 7. Actividad 3: Análisis de recuperación

**¿Qué ocurrió cuando la instancia A volvió a estar saludable?**
El Target Group detectó, mediante los health checks periódicos, que la instancia A volvía a responder correctamente en el path `/health`, y tras alcanzar el umbral de chequeos exitosos configurado (healthy threshold: 2), la reincorporó automáticamente como target activo.

**¿El balanceador volvió a enviarle tráfico?**
Sí. Una vez marcada nuevamente como *Healthy*, el ALB volvió a incluirla en la rotación de solicitudes, alternando de nuevo entre la instancia A y la instancia B.

**¿Por qué es importante que la recuperación sea automática desde el punto de vista del usuario?**
Porque el usuario no tiene que hacer nada ni notar el evento: el sistema se autorregula, redistribuyendo el tráfico según la salud real de los componentes en cada momento. Esto reduce la necesidad de intervención humana inmediata y mejora la percepción de continuidad del servicio.

**¿Qué limitaciones tiene esta arquitectura si la instancia no se reinicia manualmente?**
Si nadie reinicia manualmente la instancia caída, esta permanecerá fuera de servicio indefinidamente. El Load Balancer y el Target Group **no crean instancias nuevas** ni reinician las existentes por sí mismos; solo dejan de enviarles tráfico. La recuperación de la capacidad total del sistema depende de una acción humana, a menos que se incorpore un Auto Scaling Group que reemplace automáticamente los targets no saludables.

---

## 8. Discusión: alta disponibilidad vs. recuperación automática

La arquitectura implementada mejora la disponibilidad porque el sistema puede seguir respondiendo aunque una instancia falle. Sin embargo, tiene una limitación importante: si una instancia falla, el balanceador deja de enviarle tráfico, **pero no crea una nueva instancia automáticamente**.

Para lograr recuperación automática se necesitaría agregar:

- Launch Template
- Auto Scaling Group
- Políticas de reemplazo
- Health checks integrados con el ELB

Amazon EC2 Auto Scaling puede integrarse con Elastic Load Balancing para que el Auto Scaling Group use los health checks del balanceador y reemplace automáticamente las instancias reportadas como no saludables. En este laboratorio, esta extensión se dejó como **opcional**, dado que su disponibilidad depende de los permisos habilitados en el entorno de AWS Academy.

---

## 9. Validación arquitectónica

| Elemento | Función en la arquitectura |
|---|---|
| EC2 instancia A | Servidor web redundante, ubicado en la primera zona de disponibilidad, atiende solicitudes HTTP reenviadas por el balanceador. |
| EC2 instancia B | Servidor web redundante, ubicado en una segunda zona de disponibilidad, actúa como respaldo activo de la instancia A. |
| Application Load Balancer | Punto de entrada único para los usuarios; distribuye el tráfico HTTP entre las instancias saludables registradas en el Target Group. |
| Target Group | Registra las instancias EC2 como destinos válidos y centraliza la configuración de health checks que determinan su disponibilidad. |
| Health Check | Verifica periódicamente el estado de cada instancia mediante el endpoint `/health`, habilitando o deshabilitando el envío de tráfico según su salud. |
| Security Group del ALB | Controla el acceso desde Internet hacia el balanceador, permitiendo tráfico HTTP público en el puerto 80. |
| Security Group de EC2 | Restringe el acceso a las instancias, permitiendo tráfico HTTP únicamente desde el Security Group del ALB, evitando exposición directa a Internet. |
| Zonas de disponibilidad | Aíslan físicamente las instancias entre sí, de modo que una falla en una zona (energía, red, hardware) no afecte a la otra. |

---

## 10. Actividad 4: Propuesta de mejora hacia producción

A partir de la arquitectura construida, una versión mejorada orientada a producción podría incluir:

- **Recuperación automática:** incorporar un Auto Scaling Group con Launch Template, configurado con capacidad mínima y deseada de 2 instancias, integrado con los health checks del ALB, de modo que las instancias no saludables sean reemplazadas automáticamente.
- **Instancias privadas:** mover las instancias EC2 a subnets **privadas**, sin IP pública, accesibles únicamente a través del Load Balancer, reduciendo la superficie de ataque expuesta a Internet.
- **HTTPS:** agregar un listener HTTPS (puerto 443) en el ALB, usando un certificado gestionado por AWS Certificate Manager (ACM), y redirigir todo el tráfico HTTP a HTTPS.
- **Logs y métricas:** habilitar *access logs* del ALB hacia un bucket S3, y configurar métricas y alarmas en Amazon CloudWatch (por ejemplo, `HealthyHostCount`, `UnHealthyHostCount`, latencia y códigos de error 5xx).
- **Despliegues sin caída (zero downtime):** aplicar estrategias de despliegue *rolling* o *blue/green* a través del Auto Scaling Group, reemplazando instancias de forma gradual mientras el balanceador redirige el tráfico solo a los targets saludables.
- **Base de datos altamente disponible:** utilizar un servicio gestionado como Amazon RDS Multi-AZ (o Aurora), con una instancia primaria y una réplica en espera en otra zona de disponibilidad, con conmutación por error (*failover*) automática.

---

## 11. Conclusiones

Este laboratorio permitió implementar una arquitectura básica de alta disponibilidad en AWS utilizando un Application Load Balancer y dos instancias EC2 distribuidas en diferentes zonas de disponibilidad.

El aprendizaje central es que la alta disponibilidad no depende únicamente de "tener más servidores", sino de diseñar correctamente:

- Redundancia
- Balanceo de carga
- Health checks
- Distribución por zonas
- Seguridad de red
- Recuperación ante fallos
- Monitoreo
- Limpieza operativa

Se comprobó experimentalmente que, ante la caída de una instancia, el sistema continuó operativo gracias a la redundancia y a la detección automática de fallos mediante health checks, y que al restaurar la instancia caída, el balanceador la reincorporó automáticamente al flujo de tráfico sin intervención adicional.

---

## 12. Limpieza de recursos

Al finalizar el laboratorio, se eliminaron los recursos en el siguiente orden para evitar consumo innecesario de créditos:

1. Application Load Balancer
2. Target Group
3. Instancias EC2
4. Security Groups creados