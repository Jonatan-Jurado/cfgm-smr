---
title: Tema 5
tags:
  - RedesLocales
  - DireccionesIP
  - IPv4
  - IPv6
---
# Tema 5 - Configuración lógica de dispositivos en redes

## 5.1. CONFIGURACIÓN LÓGICA

Una vez conectados físicamente los dispositivos, hay que configurar los parámetros que necesitan para comunicarse.

- **Dirección IP:** identifica una interfaz dentro de una red IP.
- **Máscara o prefijo:** indica qué parte de la dirección corresponde a la red.
- **Puerta de enlace:** router al que se envía tráfico destinado a otras redes cuando corresponde.
- **DNS:** servicio que permite resolver nombres como `ejemplo.com` a direcciones IP.
- **DHCP:** servicio que puede proporcionar automáticamente direcciones y otros parámetros.

La **MAC** se utiliza en la comunicación local de enlace. La **IP** proporciona direccionamiento lógico y permite encaminar tráfico entre redes.

<iframe width="560" height="315" src="https://www.youtube.com/embed/_JNPvSxG6oM?si=r7Asx_WNleT4xqHh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


## 5.2. DIRECCIONES IPv4

Una dirección **IPv4** tiene **32 bits**, divididos en cuatro grupos de ocho bits u **octetos**.

Cada octeto se expresa normalmente en decimal, con valores de **0 a 255**.

> [!example] Ejemplo de una red doméstica
> - Dirección del equipo: `192.168.0.200`
> - Prefijo: `/24`, equivalente a la máscara `255.255.255.0`.
> - Dirección de red: `192.168.0.0`.
> - Broadcast: `192.168.0.255`.
> - Posibles direcciones de host: `192.168.0.1` a `192.168.0.254`.
>
> La puerta de enlace debe comprobarse en cada red; por ejemplo, podría ser `192.168.0.1`.

### ASIGNACIÓN DE DIRECCIONES

- **Estática:** se configura manualmente.
- **Dinámica:** un servidor DHCP asigna la dirección durante un tiempo determinado.
- **Reserva DHCP:** el servidor entrega una dirección prevista para un dispositivo identificado.

Dos equipos no deben utilizar simultáneamente la misma dirección IPv4 dentro de la misma red.

## 5.3. CLASES DE DIRECCIONES

El manual explica la clasificación histórica por clases:

| Clase | Primer octeto | Máscara histórica | Uso histórico                  |
| ----- | ------------- | ----------------- | ------------------------------ |
| A     | 1–126         | `/8`              | Redes con muchos hosts         |
| B     | 128–191       | `/16`             | Redes de tamaño intermedio     |
| C     | 192–223       | `/24`             | Redes con menos hosts          |
| D     | 224–239       | No aplica         | Multidifusión o multicast      |
| E     | 240–255       | No aplica         | Reservada para usos especiales |

El bloque `127.0.0.0/8` se reserva para **loopback**, como `127.0.0.1`.

> [!important]
> Las clases son útiles para entender el material, pero actualmente se usa **CIDR**: la máscara o el prefijo configurado determina la red, no la clase histórica.

### DIRECCIONES PRIVADAS IPv4

- `10.0.0.0/8`: de `10.0.0.0` a `10.255.255.255`.
- `172.16.0.0/12`: de `172.16.0.0` a `172.31.255.255`.
- `192.168.0.0/16`: de `192.168.0.0` a `192.168.255.255`.

Las direcciones privadas no se enrutan directamente por Internet. Una red privada puede acceder a Internet mediante un router que utilice, por ejemplo, **NAT**.

### IPv6

**IPv6** utiliza direcciones de **128 bits**, expresadas en hexadecimal en ocho grupos de hasta cuatro dígitos, separados por dos puntos. Algunos ceros pueden abreviarse siguiendo sus reglas.

Ejemplo: `2001:db8:0:0:0:0:0:1` puede escribirse `2001:db8::1`.

> [!important]
> Aunque el manual habla de ocho octetos, en IPv6 son ocho grupos de **16 bits**, no ocho grupos de 8 bits.
