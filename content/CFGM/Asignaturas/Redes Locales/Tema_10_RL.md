---
title: Tema 10
tags:
  - RedesLocales
  - Monitorizacion
  - Rendimiento
  - Seguridad
  - SNMP
---
# Tema 10 - Monitorización de la red

La **monitorización** consiste en observar el funcionamiento de la red y sus dispositivos para detectar incidencias, cambios y posibles problemas de rendimiento.

## 10.1. ANÁLISIS DE COMUNICACIONES

Un **analizador de protocolos** permite capturar y examinar paquetes para estudiar las comunicaciones.

- **Wireshark:** herramienta gráfica para analizar capturas y aplicar filtros.
- **tcpdump:** herramienta de captura y análisis desde línea de comandos.
- **Filtro:** permite limitar o localizar el tráfico de interés según los criterios configurados.
- **Sonda:** elemento que recoge información de un punto de la red y la facilita al sistema de monitorización.
- **IDS:** sistema que detecta actividad o patrones sospechosos y puede generar alertas.

La captura debe realizarse únicamente en redes y equipos para los que se disponga de autorización. El punto de captura condiciona qué tráfico puede verse.

## 10.2. RENDIMIENTO Y MÉTRICAS

| Métrica | Qué indica |
| --- | --- |
| **Ancho de banda** | Capacidad disponible de transmisión |
| **Caudal o throughput** | Datos transferidos realmente durante un periodo |
| **Latencia** | Tiempo que tarda una comunicación o respuesta |
| **Pérdida de paquetes** | Paquetes que no llegan a su destino esperado |
| **Disponibilidad** | Tiempo durante el que un servicio está operativo |
| **Uso de CPU y memoria** | Carga de los dispositivos monitorizados |

El rendimiento puede verse afectado por saturación, errores de enlace, interferencias, configuración o capacidad insuficiente de algún dispositivo.

### UMBRALES Y ALERTAS

Un sistema de monitorización puede comparar las medidas con valores de referencia y generar avisos cuando se supera un umbral. Una alerta indica que hay que investigar; no siempre identifica por sí sola la causa.

## 10.3. COMPROBACIONES PERIÓDICAS

- Revisar disponibilidad de equipos y servicios.
- Consultar consumo de recursos, tráfico y errores.
- Comparar las medidas con el comportamiento habitual.
- Investigar anomalías, aplicar correcciones y verificar el resultado.
- Registrar incidencias y mantener actualizada la documentación.

## 10.4. PROBLEMAS DE SEGURIDAD

La observación de registros y alertas puede ayudar a identificar intentos de acceso no autorizados, servicios expuestos o comportamientos anómalos.

Las medidas incluyen mantener equipos actualizados, gestionar permisos, revisar configuraciones y formar a los usuarios. La monitorización complementa estas medidas; no sustituye las copias de seguridad ni garantiza la ausencia de ataques.

## 10.5. HERRAMIENTAS Y SNMP

**SNMP** es un protocolo utilizado para consultar y gestionar información de dispositivos de red compatibles.

- **Gestor:** sistema que consulta y procesa información de los equipos.
- **Agente:** componente del dispositivo que proporciona información al gestor.
- **MIB:** conjunto estructurado de definiciones de información que puede consultarse.
- **Consulta y respuesta:** el gestor solicita un dato y el agente responde.
- **Trap:** notificación que un agente puede enviar al gestor ante un evento.

El manual menciona herramientas como **Nagios**, **Cacti** y **Munin** para observar servicios o métricas. La configuración concreta depende del programa y los dispositivos utilizados.

> [!important]
> La elección de versión y configuración de SNMP afecta a la seguridad; debe limitarse el acceso de gestión a los equipos autorizados.
