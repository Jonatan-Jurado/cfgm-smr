---
title: Tema 9
tags:
  - RedesLocales
  - Diagnostico
  - Incidencias
  - Mantenimiento
---
# Tema 9 - Detección y diagnóstico de incidencias en redes locales

Una **incidencia** es un problema que afecta o puede afectar al funcionamiento esperado de la red. Puede detectarla una persona usuaria o una herramienta de monitorización.

## 9.1. PROCEDIMIENTO DE DIAGNÓSTICO

1. **Identificar:** describir el síntoma y a quién afecta.
2. **Recopilar información:** consultar cambios recientes, configuración y registros.
3. **Formular hipótesis:** plantear posibles causas y priorizarlas.
4. **Comprobar:** realizar pruebas para confirmar o descartar cada hipótesis.
5. **Resolver:** aplicar la solución adecuada.
6. **Verificar:** comprobar que el servicio vuelve a funcionar y que no se han generado otros problemas.
7. **Documentar:** registrar causa, pruebas, acciones y resultado.

Si las pruebas contradicen la hipótesis, hay que replantearla y continuar el diagnóstico.

```mermaid
flowchart TD
    A["Detectar síntomas"] --> B["Recopilar datos"]
    B --> C["Plantear y probar hipótesis"]
    C --> D{"¿Causa confirmada?"}
    D -->|"No"| C
    D -->|"Sí"| E["Reparar y verificar"]
    E --> F["Documentar"]
```

## 9.2. HERRAMIENTAS DE DIAGNÓSTICO

- **Herramientas físicas:** comprobadores de cable, certificadores y equipos de medida adecuados al medio.
- **Herramientas del sistema:** `ipconfig`, `ping`, `arp`, `tracert`, `route`, `netstat` y `nslookup`, o sus equivalentes en Linux.
- **Analizadores de protocolos:** por ejemplo, Wireshark permite examinar tráfico capturado.
- **Mapas de red y documentación:** ayudan a identificar equipos, conexiones y subredes.
- **Simuladores:** Packet Tracer permite practicar configuraciones y averías en un entorno simulado.

## 9.3. TIPOS DE INCIDENCIAS

- **Hardware:** cable dañado, puerto defectuoso, fallo de alimentación o adaptador averiado.
- **Software o configuración:** controlador incorrecto, dirección IP duplicada, puerta de enlace errónea o servicio DNS inaccesible.
- **Conectividad externa:** incidencia en el proveedor o en una conexión fuera de la red local.

### DATOS DE APERTURA

Una solicitud de incidencia puede incluir persona que informa, fecha y hora, ubicación, equipo afectado, síntomas, alcance y persona que recibe el aviso.

## 9.4. RESOLUCIÓN DE INCIDENCIAS

### MÉTODOS DE DIAGNÓSTICO

- **Diagnóstico diferencial:** comparar y descartar distintas causas posibles mediante pruebas.
- **Enfoque ascendente:** empezar por el medio físico y avanzar hacia la configuración y las aplicaciones.
- **Enfoque descendente:** comenzar por el servicio o aplicación y revisar progresivamente las capas inferiores.
- **Sustitución controlada:** probar un elemento por otro que se sabe que funciona, siempre que sea compatible.
- **Simulación:** reproducir un escenario para estudiar el comportamiento sin intervenir directamente en la red de producción.

### EJEMPLO: SIN ACCESO POR NOMBRE

Un ordenador puede comunicarse con un destino por IP, pero no por su nombre.

1. Revisar la configuración DNS del cliente.
2. Consultar el nombre mediante `nslookup`.
3. Comprobar que el servidor DNS configurado está disponible.
4. Corregir la causa identificada y repetir la prueba.

## 9.5. VERIFICACIÓN POSTERIOR

Después de reparar o sustituir un elemento, comprobar la conectividad, la configuración, el servicio afectado y otros equipos que pudieran haber quedado afectados.

## 9.6. INFORMES Y DOCUMENTACIÓN

El informe debe identificar la incidencia, sus fechas, síntomas, diagnóstico, pruebas, solución aplicada y resultado. Los mapas físicos y lógicos deben actualizarse si se ha modificado la red.

## 9.7. SIMULACIÓN DE AVERÍAS

En un entorno de prácticas se puede reproducir una configuración incorrecta, identificar síntomas, proponer hipótesis, aplicar una solución y documentar las comprobaciones realizadas.
