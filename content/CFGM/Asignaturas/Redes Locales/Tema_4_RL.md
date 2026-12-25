---
title: Tema 4
tags:
  - RedesLocales
  - Hardware
  - Switch
  - Router
---
# Tema 4 - Interconexión de la red

Los equipos se conectan mediante adaptadores, medios de transmisión y dispositivos de interconexión. Cada elemento cumple una función distinta.

## 4.1. MÓDEM

Un **módem** modula y demodula señales para permitir la comunicación por un medio concreto.

- **Módem ADSL:** utiliza la línea telefónica compatible con el servicio.
- **Cablemódem:** se conecta a una red de cable coaxial.
- **Adaptadores RDSI:** corresponden a una tecnología de acceso anterior.

En fibra hasta el hogar se utiliza una **ONT** para terminar la conexión óptica; puede estar integrada en el router.

## 4.2. TARJETA DE RED

La **tarjeta o adaptador de red** conecta un equipo a una red cableada o inalámbrica.

- **Interfaz:** medio por el que el sistema utiliza la conexión.
- **Dirección MAC:** identificador de la interfaz utilizado en la red local.
- **Buffer:** almacena temporalmente datos durante la comunicación.
- **Indicadores LED:** muestran el estado del enlace o actividad según el dispositivo.
- **Velocidad del enlace:** depende del adaptador, el otro extremo y el medio utilizado.

**Wake-on-LAN** es una función que permite activar determinados equipos a través de la red cuando están configurados para ello; no es el nombre del conector RJ-45.

## 4.3. REPETIDORES Y AMPLIFICADORES

La **atenuación** es la pérdida de intensidad de una señal al propagarse.

- **Repetidor:** recibe y regenera o retransmite una señal para ampliar el alcance.
- **Amplificador:** aumenta la potencia de una señal; también puede amplificar el ruido.

La distancia admisible depende del medio, la tecnología y sus especificaciones.

## 4.4. CONCENTRADORES Y DISPOSITIVOS DE INTERCONEXIÓN

| Dispositivo | Función principal | Dato utilizado |
| --- | --- | --- |
| **Hub** | Repite la señal recibida hacia los demás puertos | No selecciona el destino por MAC |
| **Switch** | Conmuta tramas dentro de la red local | Direcciones MAC |
| **Router** | Encaminan paquetes entre redes diferentes | Direcciones IP y tabla de rutas |

### HUB

Es un repetidor multipuerto. Los equipos comparten el medio, por lo que pueden producirse colisiones. Actualmente ha sido sustituido en la mayoría de redes Ethernet por el switch.

### SWITCH

Aprende qué direcciones MAC se encuentran en cada puerto y utiliza esa información para reenviar las tramas. Si desconoce el destino, puede difundir la trama por otros puertos de la misma VLAN.

Un **switch gestionable** permite configurar funciones adicionales, como VLAN, según el modelo.

### ROUTER

Conecta redes diferentes y selecciona rutas para entregar los paquetes. En una red doméstica suele actuar como **puerta de enlace** hacia Internet.

> [!example] Ejemplo
> Un portátil y una televisión pueden conectarse al mismo switch. Para comunicarse con Internet utilizan el router como puerta de enlace.

## 4.5. RED TRONCAL O BACKBONE

Una **red troncal** interconecta partes de una red o varias redes. Suele diseñarse con capacidad suficiente para transportar el tráfico agregado de los segmentos conectados.

La selección de cable, conectores y estándares de cableado estructurado se explica en el [[Tema_2_RL|tema 2]].
