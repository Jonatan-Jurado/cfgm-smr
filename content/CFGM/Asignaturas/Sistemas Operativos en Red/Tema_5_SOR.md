---
title: Tema 5
tags:
  - LDAP
  - OpenLDAP
  - Dominios
  - Linux
  - Usuarios
---
# Tema 5 - Gestión de dominios en Linux

## 5.1. SERVICIOS DE DIRECTORIO Y LDAP

Un **servicio de directorio** almacena y organiza información sobre usuarios, grupos y otros recursos para consultarla y administrarla de forma centralizada.

**LDAP** es un protocolo de acceso a servicios de directorio. **OpenLDAP** es una implementación de software que incluye un servidor LDAP.

- Los datos se organizan de forma **jerárquica** en entradas y atributos.
- El directorio está orientado especialmente a consultas y búsquedas.
- La **replicación** permite mantener copias de información entre servidores configurados para ello.
- Puede utilizarse como fuente de identidades o como libreta de direcciones para aplicaciones compatibles.

> [!important]
> LDAP es un protocolo y OpenLDAP es una implementación. Un directorio LDAP por sí solo no proporciona automáticamente todas las funciones de un dominio Active Directory.

### ESTRUCTURA DEL DIRECTORIO

- **Entrada:** objeto que contiene atributos, por ejemplo un usuario.
- **Atributo:** dato de una entrada, como su nombre o correo.
- **DN:** nombre distintivo que identifica una entrada en el árbol.
- **Base del directorio:** punto de partida de las búsquedas, por ejemplo `dc=empresa,dc=example`.
- **OU:** unidad organizativa para agrupar entradas.

## 5.2. INSTALACIÓN Y CONFIGURACIÓN BÁSICA

En un sistema basado en Debian o Ubuntu pueden instalarse los paquetes siguientes:

```bash
sudo apt install slapd ldap-utils
```

- **slapd:** servidor de directorio OpenLDAP.
- **ldap-utils:** herramientas de consulta y administración desde terminal.

La configuración incluye definir el nombre y la base del directorio, comprobar la resolución del servidor y crear la estructura de usuarios y grupos. Después deben configurarse los clientes para utilizar el servicio.

Para realizar una consulta, `ldapsearch` necesita los parámetros adecuados para la conexión y la base del directorio. El acceso debe protegerse y ajustarse a las necesidades de la red.

### LDAP Y DOMINIOS

La creación de relaciones de confianza depende de la solución de dominio utilizada. OpenLDAP almacena información de directorio; para funciones compatibles con un dominio Windows pueden utilizarse otras herramientas, como Samba configurado como controlador de dominio.

## 5.3. USUARIOS Y PERFILES

- **Usuario local:** se crea en el propio equipo.
- **Usuario de directorio:** su información se mantiene en un servicio centralizado; los clientes deben estar configurados para consultarlo y autenticarlo.
- **Perfil:** reúne configuraciones y datos personales, dependiendo del sistema y la solución utilizada.

El administrador da de alta y baja cuentas, gestiona credenciales, grupos y permisos. En Linux, una cuenta local puede crearse con `adduser` o `useradd`, según la distribución y las opciones elegidas.

### ARCHIVOS LOCALES

- **`/etc/passwd`:** información de las cuentas locales, como nombre, identificadores, directorio personal y shell.
- **`/etc/shadow`:** resúmenes de contraseñas e información sobre su vigencia; su acceso está restringido.
- **`/etc/group`:** información de grupos locales y sus integrantes.

## 5.4. GRUPOS Y PERMISOS

Un **grupo** reúne cuentas para facilitar la asignación de permisos sobre recursos.

- Cada usuario tiene un **grupo principal** y puede pertenecer a varios **grupos suplementarios**.
- El **UID** identifica al usuario y el **GID** identifica al grupo.
- La cuenta **root** tiene privilegios de administración; `sudo` permite ejecutar acciones autorizadas con privilegios elevados.
- Los nombres y funciones de los grupos predeterminados pueden variar entre distribuciones.

El comando `id usuario` permite consultar los identificadores y grupos de una cuenta.

## 5.5. DIRECTRICES Y GESTIÓN DEL DOMINIO

Las directrices permiten aplicar criterios comunes de configuración y seguridad. Su disponibilidad y forma de aplicación dependen del servicio de directorio y de las herramientas utilizadas.

**Samba** implementa servicios basados en SMB y, cuando se configura específicamente para ello, puede actuar como controlador de dominio compatible con Active Directory. También puede utilizarse únicamente para compartir archivos e impresoras.

## 5.6. DOCUMENTACIÓN E INCIDENCIAS

Registrar la configuración, estructura del directorio, paquetes, pruebas y soluciones facilita el mantenimiento. Las credenciales deben guardarse de forma segura y separada de los apuntes accesibles.
