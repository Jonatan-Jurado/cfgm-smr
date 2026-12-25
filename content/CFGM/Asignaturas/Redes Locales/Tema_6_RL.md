---
title: Tema 6
tags:
  - RedesLocales
  - WiFi
  - VLAN
  - Router
  - Seguridad
---
# Tema 6 - Configuración de dispositivos de redes

## 6.1. CARACTERÍSTICAS DE LAS REDES INALÁMBRICAS

Una red inalámbrica transmite información mediante ondas electromagnéticas y permite conectar dispositivos sin un cable de datos entre cada cliente y el punto de acceso.

| Tipo     | Alcance habitual             | Ejemplo                           |
| -------- | ---------------------------- | --------------------------------- |
| **WPAN** | Entorno personal             | Bluetooth                         |
| **WLAN** | Vivienda, oficina o edificio | Wi-Fi                             |
| **WMAN** | Entorno metropolitano        | Redes inalámbricas metropolitanas |
| **WWAN** | Área extensa                 | Redes móviles                     |

### VENTAJAS Y LIMITACIONES

- **Movilidad:** los equipos pueden desplazarse dentro de la cobertura.
- **Instalación flexible:** reduce el cableado necesario hasta cada cliente.
- **Cobertura variable:** paredes, distancia, interferencias y ubicación afectan a la señal.
- **Medio compartido:** varios dispositivos compiten por utilizar el canal.
- **Seguridad:** requiere configurar autenticación y protección adecuadas.

## 6.2. ARQUITECTURA INALÁMBRICA

La familia **IEEE 802.11** define estándares para redes WLAN. La **Wi-Fi Alliance** certifica la interoperabilidad de productos que cumplen sus programas de certificación.

> [!important]
> No todas las versiones utilizan las mismas bandas o funciones. Para conectarse, cliente y punto de acceso necesitan compatibilidad en banda, modo y seguridad.

### ELEMENTOS

- **Estación (STA):** dispositivo con interfaz Wi-Fi, como un portátil o un móvil.
- **Punto de acceso (AP):** proporciona acceso inalámbrico y normalmente conecta los clientes con la red cableada.
- **SSID:** nombre de la red inalámbrica que selecciona el usuario.
- **BSS:** conjunto básico de estaciones que se comunican en una WLAN.
- **ESS:** conjunto de BSS conectados que pueden proporcionar una red más amplia.

### MODOS DE FUNCIONAMIENTO

- **Infraestructura:** los clientes se conectan mediante uno o varios puntos de acceso.
- **Ad hoc:** los equipos se comunican directamente sin un AP central; no implica necesariamente que actúen como routers.

## 6.3. INSTALACIÓN Y CONFIGURACIÓN

Los adaptadores inalámbricos pueden estar integrados en el equipo, instalarse internamente o conectarse por USB. El manual también menciona tarjetas PCMCIA, presentes en equipos más antiguos.

### PASOS BÁSICOS

1. Comprobar la compatibilidad del adaptador con el equipo y las bandas de la red.
2. Instalar o verificar el controlador adecuado.
3. Seleccionar el SSID de la red.
4. Introducir las credenciales y configurar la seguridad correspondiente.
5. Comprobar dirección IP, puerta de enlace, DNS y conectividad.

## 6.4. ANTENAS Y CONECTIVIDAD

- **Omnidireccional:** reparte la cobertura principalmente alrededor de la antena, según su patrón.
- **Direccional:** concentra más energía en una dirección concreta.
- **Sectorial:** concentra la cobertura en un sector determinado.
- **Isotrópica:** antena ideal de referencia que radiaría por igual en todas las direcciones.

La **ganancia** describe cómo se concentra la radiación respecto a una referencia; una antena pasiva no crea energía. La ubicación y orientación influyen en la cobertura.

## 6.5. SOFTWARE Y CONTROLADORES

El **controlador** permite que el sistema operativo utilice el adaptador. El sistema también gestiona perfiles inalámbricos con datos como SSID, seguridad y configuración IP.

Si el adaptador no se reconoce, conviene comprobar compatibilidad y consultar las instrucciones del fabricante.

## 6.6. SEGURIDAD INALÁMBRICA

- **Autenticación:** comprueba que el dispositivo o usuario puede conectarse.
- **PSK:** clave compartida utilizada en determinadas configuraciones personales.
- **802.1X:** marco de control de acceso utilizado, por ejemplo, en redes empresariales con autenticación individual.
- **Cifrado:** protege la información transmitida según el protocolo y la configuración utilizados.
- **Portal cautivo:** solicita una acción o identificación antes de permitir determinados accesos; no sustituye por sí solo el cifrado Wi-Fi.

El manual menciona **WEP** y mecanismos antiguos. WEP está obsoleto y no debe elegirse para proteger una red actual. Es preferible utilizar WPA3 cuando los equipos lo permitan o WPA2-AES si se necesita compatibilidad.

## 6.7. MEDIDAS BÁSICAS DE SEGURIDAD

- Cambiar la contraseña de administración predeterminada.
- Utilizar una contraseña Wi-Fi robusta y una configuración de seguridad compatible y actual.
- Mantener actualizado el dispositivo cuando el fabricante facilite actualizaciones.
- Desactivar funciones innecesarias y revisar los dispositivos conectados.
- Separar una red de invitados cuando el equipo lo permita.

El **filtrado MAC** puede servir como control adicional, pero no debe considerarse una protección suficiente por sí solo.

## 6.8. REDES LOCALES VIRTUALES: VLAN

Una **VLAN** divide lógicamente una infraestructura de red en segmentos independientes a nivel de enlace.

### EJEMPLO DE SEGMENTACIÓN

| VLAN | Dispositivos | Propósito |
| --- | --- | --- |
| VLAN 10 | Ordenadores personales | Red principal |
| VLAN 20 | Televisiones y dispositivos inteligentes | Separar dispositivos IoT |
| VLAN 30 | Invitados | Acceso para visitas |

Cada VLAN forma un dominio de difusión separado. Para comunicar VLAN diferentes se necesita **enrutamiento entre VLAN** mediante un router o un switch de capa 3, además de reglas de acceso adecuadas.

```mermaid
flowchart TD
    R["Router o switch de capa 3"] -->|"Enlace troncal"| S["Switch gestionable"]
    S -->|"VLAN 10"| P["Ordenadores"]
    S -->|"VLAN 20"| I["Dispositivos IoT"]
    S -->|"VLAN 30"| G["Invitados"]
```

El router puede permitir o bloquear la comunicación entre las VLAN según las reglas configuradas.

### PUERTOS DE UN SWITCH GESTIONABLE

- **Puerto de acceso:** normalmente conecta un dispositivo final a una VLAN.
- **Puerto troncal o trunk:** transporta tráfico de varias VLAN entre dispositivos compatibles, normalmente mediante etiquetas **802.1Q**.
- **Asignación estática:** se configura la VLAN del puerto manualmente.
- **Asignación dinámica:** puede depender de políticas o identificación, según el equipamiento.

> [!important]
> Un trunk transporta varias VLAN; no realiza por sí solo el enrutamiento entre ellas. La separación efectiva también depende de la configuración del router y del cortafuegos.

## 6.9. DOCUMENTACIÓN

El plan lógico debe recoger dispositivos, interfaces, direcciones IP, subredes, VLAN, puertas de enlace y configuraciones relevantes. Conviene prever ampliaciones y actualizar el plano después de cada cambio.

## 6.10. ENRUTADORES EN UNA RED LOCAL

El router consulta su **tabla de rutas** para decidir por dónde enviar un paquete destinado a otra red.

- **Misma subred:** los equipos pueden comunicarse directamente en el enlace, si la configuración lo permite.
- **Otra subred:** el equipo utiliza la ruta correspondiente, a menudo a través de su puerta de enlace.
- **ARP:** en IPv4 permite averiguar la dirección MAC asociada a una dirección IP del enlace local.

### COMPROBACIONES BÁSICAS

Verificar IP, máscara, puerta de enlace, DNS, rutas y conectividad. En una instalación con VLAN hay que comprobar también los puertos, etiquetas y reglas de acceso.
