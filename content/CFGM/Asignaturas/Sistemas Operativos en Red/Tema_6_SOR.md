---
title: Tema 6
tags:
  - RecursosCompartidos
  - Permisos
  - Seguridad
  - Impresoras
  - Redes
---
# Tema 6 - Compartición y seguridad en sistemas operativos en red

## 6.1. PERMISOS Y DERECHOS

- **Permiso:** determina qué acciones puede realizar un usuario o grupo sobre un recurso, como leer o modificar un archivo.
- **Derecho o privilegio:** permite realizar una acción en el sistema, como iniciar sesión o administrar determinados componentes.

> [!important]
> Tener permiso sobre una carpeta no garantiza el acceso si el usuario no puede conectarse o iniciar sesión de la manera necesaria.

## 6.2. RECURSOS COMPARTIDOS

Un **recurso compartido** es un elemento al que otros equipos pueden acceder a través de la red. Pueden compartirse archivos, carpetas, impresoras y otros servicios o capacidades.

### COMPARTIR CARPETAS EN WINDOWS

Desde las propiedades de una carpeta se accede a las opciones de **compartición**, donde pueden seleccionarse usuarios y permisos.

Un cliente puede acceder utilizando una ruta UNC:

```text
\\Servidor\Carpeta
```

También puede utilizarse la dirección IP del servidor en lugar de su nombre.

### PERMISOS

- **Lectura:** consultar contenido.
- **Escritura o modificación:** crear o cambiar información según los permisos concedidos.
- **Ejecución:** ejecutar un archivo o, en directorios Linux, permitir atravesarlos.
- **Eliminación:** borrar elementos cuando los permisos aplicables lo permiten.
- **Control total:** administrar el recurso con amplias facultades.

En Windows, los permisos de **compartición** y los del sistema de archivos, como **NTFS**, se combinan cuando se accede por red. El acceso efectivo depende de ambos.

Un recurso terminado en **`$`** puede quedar oculto en los listados habituales, pero sigue siendo accesible para quien conozca la ruta y tenga permisos: ocultarlo no lo protege por sí solo.

### CUOTAS DE DISCO

Las **cuotas** permiten controlar el espacio de almacenamiento asignado. Pueden establecerse un límite y un nivel de advertencia para avisar antes de alcanzarlo.

## 6.3. IMPRESORAS EN RED

Una impresora puede compartirse de diferentes formas:

1. **Conectada a un equipo:** el ordenador la comparte; debe permanecer encendido para atender a los clientes.
2. **Servidor de impresión:** centraliza impresoras, permisos y colas de trabajos.
3. **Conectada directamente a la red:** dispone de conexión de red y puede recibir trabajos de los clientes o de un servidor de impresión.

La **cola de impresión** almacena y organiza los trabajos pendientes. En Linux puede utilizarse **CUPS** para gestionar impresoras y colas.

## 6.4. COMPARTICIÓN DESDE EL ENTORNO GRÁFICO

Los entornos gráficos permiten seleccionar carpetas o impresoras y configurar sus opciones de compartición. Las opciones concretas dependen del sistema y del servicio instalado.

**NFS** es un protocolo de compartición de archivos utilizado frecuentemente en entornos Unix y Linux:

- **Servidor NFS:** exporta directorios.
- **Cliente NFS:** monta y utiliza los directorios exportados.
- **`/etc/exports`:** archivo habitual para definir exportaciones y opciones de acceso del servidor.

## 6.5. SEGURIDAD Y CONTROL DE ACCESO

- Conceder a cada usuario o grupo solo los permisos que necesita.
- Comprobar tanto los permisos de red como los del sistema de archivos.
- En Linux, distinguir permisos de **propietario**, **grupo** y **otros**, con lectura, escritura y ejecución.
- Utilizar cuentas identificadas y limitar el acceso a invitados cuando no sea necesario.
- Mantener copias de seguridad y comprobar que pueden recuperarse.

## 6.6. COMPROBACIÓN DEL FUNCIONAMIENTO

Desde un equipo cliente autorizado, comprobar la conexión y realizar operaciones acordes con sus permisos: abrir, modificar o imprimir. También hay que verificar que un usuario sin autorización no pueda acceder.

## 6.7. DOCUMENTACIÓN

Registrar el recurso, ubicación, usuarios y grupos autorizados, permisos, configuración, pruebas e incidencias. Esta información ayuda a mantener la red y resolver problemas futuros.
