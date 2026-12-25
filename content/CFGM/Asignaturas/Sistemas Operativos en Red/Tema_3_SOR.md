---
title: Tema 3
tags:
  - Dominios
  - ActiveDirectory
  - Usuarios
  - Servidores
---
# Tema 3 - Gestión de dominios en Windows

## 3.1. SERVICIO DE DIRECTORIO Y DOMINIO

Un **servicio de directorio** organiza información sobre usuarios, equipos, grupos y otros recursos de una red. Permite administrarlos de forma centralizada.

- **Directorio:** almacén organizado de objetos y sus características.
- **Objeto:** elemento del directorio, como una cuenta o un equipo.
- **Dominio:** conjunto de objetos administrados mediante una base de datos y unas políticas comunes.
- **Controlador de dominio:** servidor que mantiene información del dominio y atiende peticiones de autenticación.

> [!important]
> En un dominio, una cuenta puede utilizarse para acceder a equipos y recursos autorizados sin crearla por separado en cada ordenador.

### ACTIVE DIRECTORY

**Active Directory Domain Services (AD DS)** es el servicio de directorio de Windows Server. Entre sus funciones destacan:

- Almacenar y organizar objetos de forma jerárquica.
- Autenticar usuarios y facilitar la autorización de acceso.
- Replicar información entre controladores de dominio.
- Integrarse con **DNS** para localizar dominios y servicios.

**Kerberos** se utiliza para la autenticación; la sincronización de hora entre equipos es importante para su funcionamiento.

### ESTRUCTURA LÓGICA

- **Unidad organizativa (OU):** contenedor para organizar objetos, delegar administración y aplicar directivas.
- **Dominio:** agrupa y administra objetos de una red.
- **Árbol:** uno o más dominios que comparten un espacio de nombres DNS continuo.
- **Bosque:** uno o más árboles que comparten, entre otros elementos, el esquema y el catálogo global.

Ejemplo: `empresa.example` puede tener un dominio hijo como `ventas.empresa.example`.

### NOMENCLATURA

- **Nombre distintivo (DN):** identifica un objeto y su ubicación en el directorio, por ejemplo `CN=Ana,OU=Ventas,DC=empresa,DC=example`.
- **Nombre principal de usuario (UPN):** nombre de inicio de sesión, por ejemplo `ana@empresa.example`.
- **GUID:** identificador único del objeto.
- **SID:** identificador de seguridad utilizado para reconocer una cuenta o grupo al comprobar permisos.

### ESTRUCTURA FÍSICA Y REPLICACIÓN

Un **sitio** agrupa subredes relacionadas por buenas conexiones. Ayuda a los clientes a localizar controladores cercanos y permite organizar la replicación entre ubicaciones.

La **replicación** sincroniza la información del directorio entre controladores. Conviene planificarla según la conectividad disponible.

### RELACIONES DE CONFIANZA

Una relación de confianza permite que un dominio reconozca identidades de otro. El acceso a cada recurso sigue dependiendo de los permisos asignados.

- **Unidireccional o bidireccional:** indica en qué sentido se confía.
- **Transitiva o no transitiva:** indica si la confianza puede extenderse a otros dominios relacionados.
- **De acceso directo:** puede reducir el recorrido de autenticación entre dominios.
- **Externa o de bosque:** conecta dominios o bosques según la configuración.

Los **niveles funcionales** determinan las funciones disponibles y la compatibilidad de los controladores de dominio. Deben elegirse teniendo en cuenta las versiones utilizadas.

## 3.2. INSTALACIÓN Y CONFIGURACIÓN

Antes de instalar el servicio se planifican los nombres, dominios, DNS, controladores y unidades organizativas.

1. Instalar el rol **Servicios de dominio de Active Directory** en Windows Server.
2. Promover el servidor a controlador de dominio.
3. Crear un bosque y dominio nuevos o agregar el controlador a un dominio existente.
4. Configurar DNS y las opciones solicitadas por el asistente.
5. Comprobar el inicio del servicio, la resolución de nombres y el acceso desde un cliente unido al dominio.

## 3.3. HERRAMIENTAS GRÁFICAS

- **Usuarios y equipos de Active Directory:** administra usuarios, grupos, equipos y OU.
- **Dominios y confianzas de Active Directory:** gestiona relaciones de confianza y dominios.
- **Sitios y servicios de Active Directory:** administra sitios y aspectos de la replicación.
- **Administración de directivas de grupo:** permite administrar directivas asociadas al dominio y a las OU.

## 3.4. ADMINISTRACIÓN DE USUARIOS

- **Usuario local:** cuenta creada en un equipo concreto.
- **Usuario de dominio:** cuenta almacenada en el directorio, utilizable en equipos del dominio cuando las políticas lo permiten.

El administrador crea, modifica, deshabilita o elimina cuentas; gestiona contraseñas y pertenencia a grupos y controla el acceso a los recursos.

## 3.5. GRUPOS DE USUARIOS

Los grupos permiten asignar permisos a varias cuentas a la vez.

- **Grupo global:** agrupa principalmente cuentas de su propio dominio; puede recibir permisos en otros dominios de confianza.
- **Grupo local de dominio:** se utiliza para asignar permisos a recursos de su dominio y puede incluir cuentas y grupos de otros dominios de confianza.
- **Grupo universal:** puede agrupar cuentas y grupos de distintos dominios del mismo bosque.
- **Grupo local del equipo:** se administra en un ordenador y sus permisos se aplican en ese equipo.

Los grupos de **seguridad** sirven para asignar permisos; los de **distribución** se emplean para listas de correo y no para conceder permisos.

## 3.6. PERFILES DE USUARIO

El **perfil** conserva configuraciones personales del usuario, como determinadas opciones de escritorio.

- **Local:** se guarda en el equipo donde se inicia sesión.
- **Móvil o itinerante:** se almacena en red y puede acompañar al usuario entre equipos configurados para ello.
- **Obligatorio:** el administrador establece una configuración cuyos cambios no se conservan al cerrar sesión.

## 3.7. DOCUMENTACIÓN E INCIDENCIAS

Es conveniente registrar la estructura, nombres, controladores, cambios, pruebas e incidencias con sus soluciones. Las contraseñas deben almacenarse de forma segura, no en documentación accesible.
