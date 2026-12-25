---
title: Tema 4
tags:
  - Ofimática
  - BasesDeDatos
  - AppSheet
  - Automatizacion
---
# Tema 4 - Elaboración de documentos con bases de datos

Una **base de datos** organiza información para facilitar su consulta, modificación y análisis. El material utiliza **AppSheet**, una plataforma *no-code* con la que se pueden crear aplicaciones a partir de datos.

> [!important]
> AppSheet es una plataforma para crear aplicaciones; no es lo mismo que la base de datos. Sus datos pueden proceder de una hoja de cálculo u otra fuente compatible.

## 4.1. CONCEPTOS BÁSICOS

| Concepto | Qué significa | Ejemplo |
| --- | --- | --- |
| **Tabla** | Conjunto de datos del mismo tipo | Clientes |
| **Registro** | Información de un elemento; suele representarse en una fila | Un cliente |
| **Campo** | Característica registrada; suele representarse en una columna | Nombre o teléfono |
| **Clave primaria** | Identificador único de un registro | ID del cliente |
| **Clave externa** | Campo que relaciona un registro con otra tabla | ID del cliente en un pedido |

### TIPOS Y HERRAMIENTAS

- **Base de datos relacional:** organiza información en tablas relacionadas.
- **Aplicación no-code:** permite crear funcionalidades mediante configuración visual y expresiones, sin programar todo desde cero.
- **AppSheet:** permite construir vistas, formularios y automatizaciones conectadas a datos compatibles.

Las capacidades, límites y opciones pueden variar según el servicio, la cuenta y la configuración.

## 4.2. PRIMEROS PASOS CON APPSHEET

### CREAR UNA APLICACIÓN BÁSICA

1. Preparar una hoja con encabezados claros y una fila por registro.
2. Acceder a AppSheet con una cuenta autorizada.
3. Crear una aplicación a partir de datos existentes y seleccionar la fuente.
4. Comprobar que AppSheet identifica las tablas y columnas.
5. Revisar los tipos de datos y la columna que identificará cada registro.
6. Probar las vistas y formularios con datos de ejemplo.

Los nombres y ubicación de las opciones pueden variar según la versión de la interfaz.

### TIPOS DE COLUMNAS

Se pueden definir columnas de texto, números, fechas, correo, imágenes o referencias, entre otras. Elegir el tipo correcto facilita la entrada y validación de datos.

## 4.3. DISEÑO DE LA ESTRUCTURA DE DATOS

### CLAVES Y RELACIONES

Una **clave primaria** debe identificar cada fila de forma única y estable. Una relación permite vincular registros de tablas distintas.

> [!example] Ejemplo: clientes y pedidos
> - **Clientes:** `IDCliente`, `Nombre` y `Teléfono`.
> - **Pedidos:** `IDPedido`, `Fecha` e `IDCliente`.
> - `IDCliente` identifica al cliente en su tabla y permite relacionar cada pedido con él.

En AppSheet puede configurarse una columna como **Ref** para referenciar otra tabla.

### NORMALIZACIÓN

Consiste en organizar los datos para reducir duplicaciones e inconsistencias.

Por ejemplo, los datos de un proveedor se guardan en la tabla **Proveedores**, mientras que la tabla **Productos** conserva una referencia al proveedor correspondiente. Así no hace falta repetir sus datos de contacto en cada producto.

### BUENAS PRÁCTICAS

- Utilizar encabezados descriptivos y tipos de datos adecuados.
- Evitar identificadores duplicados o cambiantes.
- Revisar valores obligatorios y reglas de validación.
- Probar relaciones antes de poner la aplicación en uso.

## 4.4. VISTAS Y FORMULARIOS

Una **vista** determina cómo se presentan o utilizan los datos. Según el caso pueden mostrarse como tabla, lista, detalle, gráfico o formulario.

- **Tabla o lista:** permite consultar varios registros.
- **Detalle:** muestra los datos de un registro concreto.
- **Formulario:** facilita introducir o editar información.
- **Gráfico:** resume datos visualmente.
- **Búsqueda y filtros:** ayudan a localizar registros.
- **Acciones o botones:** ejecutan operaciones configuradas sobre los datos.

Una vista debe ser clara y mostrar la información relevante para la tarea.

## 4.5. AUTOMATIZACIÓN DE FLUJOS

Un **bot** puede iniciar un proceso automáticamente al ocurrir un evento o cumplirse una programación, según su configuración.

| Elemento | Función |
| --- | --- |
| **Evento** | Indica cuándo se inicia, por ejemplo al cambiar un registro |
| **Condición** | Limita cuándo debe ejecutarse |
| **Proceso o tarea** | Define qué acciones se realizan |

### EJEMPLO DE AUTOMATIZACIÓN

1. Se añade o actualiza una factura.
2. Se comprueba si el estado es «Pendiente».
3. Si se cumple la condición, el proceso prepara la notificación configurada.
4. Se prueba con datos de ejemplo y se comprueba el resultado.

Los procesos pueden utilizar plantillas para generar informes o integrarse con otros servicios. Antes de activar correos u otras acciones reales, comprueba los destinatarios y permisos.

## 4.6. FUNCIONES AVANZADAS

- **Expresiones:** calculan valores, establecen condiciones o filtran datos.
- **Datos multimedia:** pueden incluir imágenes y otros archivos admitidos.
- **Sincronización:** permite actualizar cambios entre la aplicación y la fuente de datos.
- **Trabajo sin conexión:** depende de la configuración y las funciones admitidas; los cambios pueden requerir una sincronización posterior.
- **Optimización:** limitar datos innecesarios y revisar expresiones puede mejorar el rendimiento.

Ejemplo de cálculo entre columnas: `[Cantidad] * [Precio]`.

## 4.7. SEGURIDAD Y COPIAS

- Dar a cada persona únicamente el acceso necesario.
- Comprobar los permisos de la aplicación **y** de la fuente de datos.
- Revisar qué información muestra cada vista y qué operaciones permite.
- Mantener copias de seguridad y comprobar que pueden recuperarse.
- Probar las automatizaciones antes de aplicarlas a datos reales.

> [!important]
> Ocultar un campo o una vista no equivale por sí solo a proteger los datos. La seguridad depende de las reglas de acceso y de la configuración de las fuentes.

## 4.8. APLICACIONES PRÁCTICAS

- **Inventario:** productos, cantidades, proveedores y alertas de stock.
- **Tareas:** responsables, fechas, estados y seguimiento.
- **Citas:** personas, fechas, disponibilidad y recordatorios.

En todos los casos conviene definir primero las tablas, sus campos y sus relaciones, y después diseñar las vistas y automatizaciones.
