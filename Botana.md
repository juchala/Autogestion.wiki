# Problemas comunes
En sección se tiene un inventario de los problemas mas comunes que se presentan en el soporte de la aplicación.

## Contenido
- [Introducción](#Introducción)
- [Componentes](#Componentes)
    * [Canales](#canales)
    * [Enrutador](#enrutador)
    * [Agentes](#agentes)
    * [Bot](#bot)
    * [Luis-orquestador](#Luis-orquestador)
    * [Stack API WhatsApp](#Stack-API-WhatsApp)

## Introducción

Para mayor información y entendimiento de la arquitectura puede ir a la página de [Arquitectura](https://git.nh.inet/gitea/AutoGestion/chatbot_wiki/wiki/Arquitectura).

En esta pagina se ponen clasificados por componente los principales problemas detectados en el proceso de soporte de la aplicación.

_Poner imagen de arquitectura conceptual de la aplicación_


## Componentes

### Buffer
| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| | | |

### Canales

| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| El bot responde con latencia mayor a 5 segundos a una interacción transaccional o no transaccional en cualquier canal | El componente de canales es el punto de entrada al Stack GuíaBot, es posible que tenga problemas para acceder a la base de datos (Azure SQL) por lo que se recomienda revisar si hay una saturación en los recursos disponibles para la base de datos. Recuerde que las bd Azure son servicios PaaS y los recursos se miden en DTU.|  Si hay saturación (uso del 100% de los recursos) valide a través de las métricas de conteo de request del function _aprodbotanafv06_, esto puede ser un indicador de aumento natural del tráfico. Si no se evidencia un aumento del trafico respecto a otros días anteriores, es posible que la tabla _whats_app_usuario_ del componente de canales ([mas información](https://git.nh.inet/gitea/AutoGestion/chatbot_wiki/wiki/Arquitectura#Canales)). Si ninguna de estas acciones funciona verifique si hay problemas en el componente de [Enrutador](#Enruador). |

### Enrutador

| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| El bot responde con latencia en cualquier canal y el componente de canales parece estar bien. | Al igual que todos los componentes, es posible que tenga problemas para acceder a la base de datos (Azure SQL) por lo que se recomienda revisar si hay una saturación en los recursos disponibles para la base de datos. Recuerde que las bd Azure son servicios PaaS y los recursos se miden en DTU.| Si hay saturación (uso del 100% de los recursos) valide a través de las métricas de conteo de request del function _aprodbotanafv06_, esto puede ser un indicador de aumento natural del tráfico. Si no se evidencia un aumento del trafico respecto a otros días anteriores verifique si hay problemas en el componente de [Agentes](#Agentes). |

### Agentes

| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| Se caen las conversaciones con agentes de Genesys| El componente de Agentes tiene implementada la integración con Genesys. Esta se hace a tráves de hilos que hacen polling constantemente al servicio de refresh de la conversación de Genesys (poner link al servicio). Si falla el refresh o la creación de la conversación se devuelve inmediatamente la conversación al bot. | Valide si hay una saturación en el pool de hilos que hacen el refresh; compare la configuración de tamaño de pool de hilos en la base de datos de agentes con el número de sesiones activas _sesion_genesys_. Recuerde que las sesiones se distribuyen en el número de instancias que esten activas. Valide también si los contenedores se han reiniciado, si se han reiniciado, valide que el clúster tenga suficientes recursos para alojar todos los contenedores (Recuerde que es posible que algunos servicios pueden tener configurado auto-scaling. Cuando se reinicia una instancia de Agentes, esta limpia la tabla de sesiones haciendo que las conversaciones retornen inmediatamente al Bot. En caso de que todos los contenedores esten funcionando bien y no exista presión por uso de recursos, valide si hay un aumento de errores tipo REFRESH_CHAT_FAIL en el Kibana, en este caso, pongase en contacto con las personas de soporte de Datapower y de Genesys. Existe reportado en Kubernetes problemas de timeouts en conexiones a servicios externos cuando se ocupan todos los puertos SNAT del clúster, verifique que el número de solicitudes de salida de todo el clúster es menor al número de puertos disponibles. |

### Bot

| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| Algunas intenciones transaccionales no responden adecuadamente | | |

### Luis-orquestador

| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| | | |

### Stack API WhatsApp

| **Sintoma** | **Posible causa** | **Solución** |
| --- | --- | -- |
| El bot responde con latencia mayor a 5 segundos a una interacción transaccional o no transaccional solo por el canal de WhatsApp | En este caso revise utilizando el Grafana si existe saturación en las colas de mensajes de salida  'Messages Waiting to Send' o 'Pending Callbacks' si estas colas estan superando el umbral establecido revise la salud de los contenedores de CoreApp o el estado de salud del servicio de WhatsApp | Si la falla se debe a un servicio de WhatsApp (que es diferente a la API WhatsApp Business) pongase en contacto con el soporte de Facebook. Si la salud de los contenedores no es la adecuada revise si el clúster tiene recursos suficentes para alojar todos los contendores de la aplicación (Stack WhatsApp, Stack GuíaBot, Stack Kibana, Grafana, etc) |
