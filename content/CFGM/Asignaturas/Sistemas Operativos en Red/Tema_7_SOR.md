---
title: Tema 7
tags:
  - Samba
  - SMB
  - Linux
  - Windows
  - RecursosCompartidos
---
# Tema 7 - Servicios para compartir recursos en escenarios heterogéneos

## 7.1. REDES HETEROGÉNEAS

Una **red heterogénea** conecta dispositivos con diferentes sistemas operativos, como Windows y Linux. Para compartir recursos necesitan servicios y protocolos compatibles.

- **Conexión:** los equipos deben poder comunicarse mediante la red y protocolos como TCP/IP.
- **Información:** necesitan un protocolo compatible para compartir archivos.
- **Servicios:** los clientes deben poder utilizar los recursos ofrecidos por el servidor.

## 7.2. SAMBA Y SMB

**SMB** es un protocolo utilizado para compartir recursos en red. **Samba** es una implementación que permite, entre otras funciones, compartir archivos e impresoras desde Linux con clientes Windows y otros sistemas compatibles.

### INSTALACIÓN EN DEBIAN O UBUNTU

```bash
sudo apt install samba samba-common-bin
```

Comprobación de versión y estado:

```bash
smbd --version
systemctl status smbd
```

El servicio **smbd** atiende las funciones principales de compartición SMB. La necesidad de otros servicios, como `nmbd`, depende de la configuración y del entorno.

### ARCHIVO DE CONFIGURACIÓN

La configuración habitual se encuentra en **`/etc/samba/smb.conf`**. Conviene hacer una copia antes de modificarlo.

- **`[global]`:** opciones generales del servidor.
- **`[homes]`:** configuración especial para directorios personales.
- **`[printers]`:** opciones relacionadas con impresoras compartidas.
- **Secciones de recursos:** definen carpetas compartidas y sus opciones de acceso.

Para revisar la sintaxis y aplicar cambios en el servicio:

```bash
testparm
sudo systemctl restart smbd
```

## 7.3. HERRAMIENTAS GRÁFICAS

Algunos entornos de escritorio permiten compartir carpetas mediante sus propiedades. La disponibilidad de interfaces gráficas depende de la distribución; el manual menciona `system-config-samba`, que puede no estar disponible en versiones actuales.

## 7.4. ARCHIVOS COMPARTIDOS Y USUARIOS

Para utilizar una cuenta local con Samba puede añadirse al servicio después de crearla en Linux:

```bash
sudo adduser demousuario
sudo smbpasswd -a demousuario
```

Después se configura la carpeta compartida y sus permisos. Desde Windows puede accederse, por ejemplo, mediante `\\servidor\recurso`.

> [!important]
> El acceso efectivo depende tanto de la configuración de Samba como de los permisos de la carpeta en Linux. Una opción de escritura en Samba no elimina las restricciones del sistema de archivos.

Las **ACL** permiten ajustar permisos a usuarios o grupos adicionales. Deben aplicarse solo a las rutas y cuentas necesarias.

## 7.5. IMPRESORAS EN ENTORNOS HETEROGÉNEOS

Una impresora configurada en Linux puede compartirse con otros equipos mediante **CUPS** y Samba, si el servidor y los clientes están configurados para ello.

1. Instalar y comprobar la impresora en el servidor.
2. Activar la compartición y revisar las opciones correspondientes en CUPS y Samba.
3. Agregar la impresora desde el equipo cliente.
4. Instalar o seleccionar el controlador adecuado para el cliente cuando sea necesario.
5. Realizar una impresión de prueba.

## 7.6. SEGURIDAD DE LOS RECURSOS

- **`valid users`:** limita qué usuarios o grupos pueden acceder a un recurso.
- **`read only`:** controla si el recurso se ofrece en modo de solo lectura.
- **`guest ok`:** permite acceso de invitado cuando está habilitado; debe evitarse si no es necesario.
- **`hosts allow`:** puede restringir los clientes admitidos según la configuración.
- **`create mask` y `directory mask`:** limitan permisos al crear archivos y directorios.

También pueden restringirse las interfaces de red utilizadas y deshabilitar el acceso interactivo de cuentas de servicio cuando corresponda.

## 7.7. COMPROBACIÓN

- Verificar que el servicio está activo y la configuración es válida.
- Acceder al recurso desde un sistema diferente con una cuenta autorizada.
- Comprobar lectura y escritura según los permisos previstos.
- Confirmar que un usuario no autorizado no tiene acceso.
- Enviar una página de prueba a la impresora compartida.

## 7.8. DOCUMENTACIÓN DE INCIDENCIAS

Registrar paquetes, equipos, rutas compartidas, permisos, configuraciones, pruebas y errores con sus soluciones. La documentación facilita la administración y futuras ampliaciones.
