---
title: Tema 3
tags:
  - Ofimática
  - HojasDeCalculo
  - GoogleSheets
  - Formulas
  - Datos
---
# Tema 3 - Elaboración de documentos y plantillas mediante hojas de cálculo

Una **hoja de cálculo** permite organizar datos en una cuadrícula, realizar operaciones automáticas y representar información mediante tablas y gráficos.

El material utiliza **Google Sheets**, una herramienta integrada con Google Drive que permite compartir y editar documentos en línea.

## 3.1. INTRODUCCIÓN A LAS HOJAS DE CÁLCULO

### CONCEPTOS BÁSICOS

- **Archivo o libro:** documento que puede contener varias hojas o pestañas.
- **Hoja:** cuadrícula en la que se introducen y organizan datos.
- **Fila:** conjunto horizontal identificado mediante números.
- **Columna:** conjunto vertical identificado mediante letras.
- **Celda:** intersección de una fila y una columna, por ejemplo `B3`.
- **Rango:** conjunto de celdas, por ejemplo `A1:A10`.
- **Barra de fórmulas:** muestra o permite editar el contenido de la celda seleccionada.

Una hoja puede emplearse para presupuestos, facturas, inventarios, horarios o análisis de datos.

### GOOGLE SHEETS

- Permite crear y editar archivos desde el navegador.
- Guarda los cambios en Drive y permite consultar versiones anteriores.
- Facilita la colaboración y los comentarios.
- Permite importar o descargar archivos en formatos compatibles.

El acceso, la sincronización y algunas funciones dependen de la conexión, los permisos y la configuración del servicio.

## 3.2. GESTIÓN DE DATOS

### TIPOS DE DATOS

- **Texto:** nombres, descripciones o identificadores.
- **Números:** cantidades que pueden utilizarse en cálculos.
- **Fechas y horas:** datos temporales que admiten operaciones y formatos.
- **Fórmulas:** expresiones que empiezan por `=` y producen un resultado.

### EDICIÓN Y ORGANIZACIÓN

- Seleccionar una celda e introducir o modificar su contenido.
- Copiar, cortar y pegar celdas o rangos.
- **Autocompletar:** extender valores, fórmulas o series arrastrando el controlador de relleno.
- Insertar, eliminar, ocultar o mover filas y columnas.
- Ordenar datos por uno o varios criterios y utilizar filtros para mostrar solo los registros deseados.

> [!important]
> Al ordenar una tabla, selecciona el conjunto de datos relacionado para que cada fila mantenga unidos sus valores.

### VALIDACIÓN DE DATOS

Permite establecer reglas para los valores de una celda, por ejemplo una lista de estados o un rango numérico admitido. Ayuda a reducir errores, pero no sustituye la revisión de la información.

## 3.3. FORMATO Y DISEÑO

- **Formato de celda:** determina cómo se muestra un valor, como número, fecha, moneda o porcentaje.
- **Estilos:** colores, bordes, tipografía y alineación para mejorar la lectura.
- **Formato condicional:** aplica un aspecto automáticamente cuando se cumple una regla.
- **Filas y columnas:** pueden ajustarse, ocultarse o inmovilizarse para mantener información visible.
- **Pestañas:** permiten separar y organizar diferentes hojas dentro del archivo.
- **Temas y diseño:** ayudan a mantener una presentación visual coherente.

> [!example] Ejemplo
> En un inventario, se puede aplicar formato condicional para destacar los productos cuyo stock sea inferior a un límite.

Un cambio de formato puede modificar la **apariencia** sin cambiar el valor almacenado: por ejemplo, `0,25` mostrado como porcentaje se verá como `25 %`.

## 3.4. FÓRMULAS Y FUNCIONES BÁSICAS

Una **fórmula** comienza por `=`. Puede combinar valores, referencias, operadores y funciones.

| Operación | Ejemplo | Función |
| --- | --- | --- |
| Suma | `=A1+B1` | Suma dos valores |
| Resta | `=A1-B1` | Calcula la diferencia |
| Multiplicación | `=A1*B1` | Multiplica dos valores |
| División | `=A1/B1` | Divide A1 entre B1 |
| Comparación | `=A1>B1` | Devuelve verdadero o falso |
| Concatenación | `=A1&B1` | Une contenidos de texto |

### FUNCIONES HABITUALES

- **`SUMA`:** suma valores de un rango. Ejemplo: `=SUMA(B2:B10)`.
- **`PROMEDIO`:** calcula la media de los valores numéricos.
- **`MAX` y `MIN`:** devuelven el valor máximo o mínimo.
- **`CONTAR`:** cuenta celdas que contienen números dentro de un rango.

### REFERENCIAS RELATIVAS, ABSOLUTAS Y MIXTAS

| Tipo | Ejemplo | Comportamiento al copiar |
| --- | --- | --- |
| **Relativa** | `A1` | Cambian fila y columna según el desplazamiento |
| **Absoluta** | `$A$1` | Mantiene fijas fila y columna |
| **Mixta** | `$A1` | Mantiene fija la columna |
| **Mixta** | `A$1` | Mantiene fija la fila |

> [!example] Ejemplo
> Si `B2` contiene una base y `E1` un porcentaje común, `=B2*$E$1` permite copiar la fórmula hacia abajo manteniendo la referencia al porcentaje.

### ERRORES FRECUENTES

- **`#DIV/0!`:** división por cero o por una celda vacía interpretada como cero.
- **`#REF!`:** referencia no válida.
- **`#N/A`:** no se encuentra o no está disponible un valor requerido.
- **`#¡VALOR!`:** tipo de dato o argumento incompatible.

## 3.5. VISUALIZACIÓN Y ANÁLISIS

- **Gráfico de barras o columnas:** compara categorías.
- **Gráfico de líneas:** muestra evolución a lo largo del tiempo.
- **Gráfico circular:** representa partes de un total cuando tiene sentido comparar proporciones.
- **Tabla dinámica:** resume y reorganiza datos por categorías, valores y filtros.
- **Mapa de calor:** utiliza colores para resaltar diferencias entre valores.

Los títulos, unidades, ejes y leyendas deben permitir interpretar correctamente los datos. Conviene evitar colores excesivos y gráficos que distorsionen la comparación.

## 3.6. COLABORACIÓN E INTEGRACIÓN

Al compartir una hoja se pueden asignar permisos de **lector**, **comentador** o **editor**, según la configuración disponible.

- **Comentarios:** permiten proponer cambios o conversar sobre una celda.
- **Notas:** añaden aclaraciones a la hoja.
- **Historial de versiones:** permite revisar cambios y recuperar una versión anterior cuando se dispone de permiso.
- **Protección de hojas o rangos:** restringe quién puede editar determinadas zonas.
- **Integración:** Sheets puede trabajar con archivos y servicios como Drive, Docs y Forms.

> [!important]
> Un enlace abierto a cualquier persona que lo tenga puede circular fuera del grupo previsto. Selecciona el acceso y los permisos según la información compartida.

## 3.7. FUNCIONES AVANZADAS Y AUTOMATIZACIÓN

### CONDICIONES Y BÚSQUEDAS

- **`SI`:** devuelve un resultado si una condición se cumple y otro si no.
- **`CONTAR.SI`:** cuenta las celdas que cumplen un criterio.
- **Funciones de búsqueda:** localizan valores en una tabla o rango, teniendo en cuenta sus requisitos.
- **Funciones de texto y fechas:** permiten transformar cadenas y trabajar con valores temporales.
- **`QUERY`:** consulta y reorganiza datos mediante una expresión de consulta.

Ejemplos con configuración que utiliza punto y coma como separador:

```text
=SI(B2>=5; "Aprobado"; "Suspenso")
=CONTAR.SI(C2:C20; "Pendiente")
```

La configuración regional puede cambiar los separadores de argumentos, decimales y nombres de funciones. Conviene comprobar la configuración de la hoja antes de copiar una fórmula.

### MACROS Y AUTOMATIZACIÓN

Una **macro** permite automatizar una secuencia de acciones repetitivas. Antes de utilizarla sobre información importante conviene probarla y revisar los permisos que solicita.

## 3.8. ATAJOS Y BUENAS PRÁCTICAS

### ATAJOS QUE APARECEN EN EL MATERIAL

| Atajo | Acción |
| --- | --- |
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | Copiar, cortar y pegar |
| `Ctrl + Z` / `Ctrl + Y` | Deshacer / rehacer |
| `Ctrl + flechas` | Desplazarse por la zona de datos |
| `Ctrl + espacio` | Seleccionar una columna |
| `Mayús + espacio` | Seleccionar una fila |
| `Ctrl + B` / `Ctrl + I` / `Ctrl + U` | Negrita / cursiva / subrayado |
| `F2` | Editar la celda seleccionada |
| `Ctrl + D` / `Ctrl + R` | Rellenar hacia abajo / hacia la derecha |
| `Ctrl + Mayús + 5` | Aplicar formato de porcentaje |
| `Ctrl + Alt + Mayús + =` | Insertar filas o columnas |
| `Ctrl + Alt + -` | Eliminar filas o columnas seleccionadas |
| `Ctrl + Mayús + Enter` | Introducir una fórmula matricial |
| `Ctrl + 1` | El manual lo indica para formato de celdas |

> [!important]
> Estos son los atajos indicados en el libro. Algunos pueden variar según el sistema, el navegador, el idioma o la distribución del teclado; por ejemplo, el navegador puede reservar `Ctrl + 1` para cambiar de pestaña. Consulta la ayuda de atajos de la aplicación si alguno no funciona.

### BUENAS PRÁCTICAS

- Mantener encabezados claros y tipos de datos consistentes.
- Revisar fórmulas, permisos y formatos antes de compartir o imprimir.
- Guardar una copia o consultar el historial antes de cambios importantes.
