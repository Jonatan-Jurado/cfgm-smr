---
title: Tema 7
tags:
  - RedesLocales
  - Conectividad
  - Diagnostico
  - Herramientas
---
# Tema 7 - Verificación y prueba de la conectividad

Verificar una red consiste en comprobar que la instalación y la configuración funcionan de acuerdo con los requisitos previstos. Deben registrarse las pruebas y sus resultados.

## 7.1. PROCEDIMIENTOS DE VERIFICACIÓN

### INSPECCIÓN FÍSICA

- Comprobar alimentación, cables, conectores, puertos y luces de enlace.
- Revisar etiquetado, estado de canalizaciones y conexiones en paneles de parcheo.
- Utilizar los instrumentos adecuados para comprobar el cableado.

### HERRAMIENTAS DE CABLEADO

- **Comprobador de cable:** detecta problemas como hilos abiertos, cruzados o conexiones incorrectas, según el modelo.
- **Analizador o certificador:** realiza medidas adicionales y, cuando corresponde, comprueba los resultados frente a un estándar.
- **Instrumentos para fibra:** permiten comprobar el enlace o localizar incidencias utilizando los procedimientos y medidas de protección correspondientes.

> [!important]
> Una prueba sencilla de continuidad no demuestra por sí sola que un enlace cumpla todos los requisitos de certificación.

### COMANDOS DE CONFIGURACIÓN Y CONECTIVIDAD

| Tarea | Windows | Linux |
| --- | --- | --- |
| Consultar direcciones | `ipconfig /all` | `ip address` |
| Comprobar respuesta de un destino | `ping dirección` | `ping dirección` |
| Consultar el recorrido | `tracert destino` | `traceroute destino` |
| Consultar DNS | `nslookup nombre` | `nslookup nombre` |
| Consultar vecinos IPv4 | `arp -a` | `ip neigh` |
| Consultar rutas | `route print` | `ip route` |

Las herramientas disponibles dependen del sistema y de los paquetes instalados.

### PING Y TRACEROUTE

- **Ping:** envía solicitudes ICMP y permite comprobar si se recibe respuesta y medir tiempos aproximados.
- **Tracert / traceroute:** muestra los saltos que responden durante el recorrido hacia un destino.
- **Nslookup:** consulta información DNS para investigar la resolución de nombres.

> [!important]
> Que un `ping` no reciba respuesta no demuestra por sí solo que el equipo esté apagado: un cortafuegos puede bloquear ICMP. Los saltos que no responden a `traceroute` tampoco demuestran necesariamente una avería.

### ORDEN PRÁCTICO DE COMPROBACIÓN

1. Revisar el estado físico o la conexión Wi-Fi.
2. Consultar IP, máscara, puerta de enlace y DNS.
3. Probar la comunicación con la puerta de enlace.
4. Probar un destino externo por IP y después por nombre.
5. Si es necesario, consultar rutas, DNS y dispositivos intermedios.

Si una dirección IP externa responde pero su nombre no se resuelve, conviene investigar **DNS**. El resultado debe interpretarse junto al resto de pruebas.

## 7.2. MANTENIMIENTO Y VERIFICACIONES

El mantenimiento preventivo incluye inspecciones periódicas, revisión de incidencias, comprobación del estado de los dispositivos y actualización de la documentación.

Las conexiones remotas pueden gestionarse mediante **SSH** cuando está configurado. A diferencia de SSH, Telnet no cifra la sesión y no es adecuado para administrar credenciales a través de redes no protegidas.

## 7.3. COMPROBACIÓN DE UN CABLE

1. Preparar el cable, conectores y herramientas adecuados.
2. Ordenar los hilos según el esquema elegido y montar los conectores.
3. Conectar ambos extremos al comprobador.
4. Revisar la correspondencia de los hilos y corregir cualquier fallo.
5. Registrar la identificación del cable y el resultado.

Los detalles de montaje y esquemas de cableado están en el [[Tema_2_RL|tema 2]].
