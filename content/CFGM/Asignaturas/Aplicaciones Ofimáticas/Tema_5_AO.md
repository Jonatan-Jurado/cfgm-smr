---
title: Tema 5
tags:
  - Ofimática
  - ImagenDigital
  - GIMP
  - Edicion
---
# Tema 5 - Manipulación de imágenes digitales

**GIMP** es un programa libre y gratuito para editar imágenes de mapa de bits. Permite recortar, cambiar tamaños y colores, trabajar con capas y exportar imágenes.

## 5.1. FORMATOS Y RESOLUCIÓN

Una imagen de **mapa de bits** está formada por píxeles. Sus dimensiones se expresan como ancho × alto, por ejemplo `1920 × 1080 píxeles`.

La densidad **ppp** o píxeles por pulgada relaciona los píxeles con el tamaño de impresión. No es lo mismo que las dimensiones en píxeles de la imagen.

| Formato | Uso habitual | Característica |
| --- | --- | --- |
| **XCF** | Proyecto editable de GIMP | Conserva capas y elementos del proyecto |
| **JPEG / JPG** | Fotografías | Compresión con pérdida; no admite transparencia |
| **PNG** | Capturas, gráficos y transparencias | Compresión sin pérdida y soporte de transparencia |
| **GIF** | Gráficos o animaciones sencillas | Paleta de colores limitada |
| **TIFF** | Intercambio o conservación de imágenes | Puede utilizar distintas opciones de compresión |

### HERRAMIENTAS BÁSICAS DE GIMP

- **Selección rectangular, elíptica o libre:** delimita una zona de trabajo.
- **Selección difusa o varita:** selecciona zonas contiguas de color similar.
- **Cuentagotas:** obtiene un color de la imagen.
- **Mover, rotar y escalar:** transforman capas o elementos.
- **Pincel, lápiz y borrador:** pintan o eliminan contenido.
- **Zoom:** cambia la ampliación con la que se visualiza el trabajo.

## 5.2. SELECCIONES, CAPAS Y MÁSCARAS

### CAPAS

Las **capas** funcionan como superficies superpuestas. Permiten editar una parte de la composición sin modificar directamente las demás.

- Crear, duplicar o eliminar capas.
- Cambiar su orden y opacidad.
- Mostrar, ocultar o bloquear capas.

Una capa opaca situada encima puede tapar el contenido de las inferiores.

### SELECCIONES Y TRAZADOS

Una **selección** limita la zona sobre la que se aplica una acción. Para contornos más precisos, se puede crear un **trazado** con puntos y curvas y convertirlo en selección.

### MÁSCARAS DE CAPA

Una **máscara** controla qué partes de una capa se ven sin borrar directamente sus píxeles.

- **Blanco:** muestra la capa.
- **Negro:** oculta la capa.
- **Grises:** producen transparencia parcial.

> [!example] Pasos básicos
> 1. Seleccionar una capa.
> 2. Elegir **Capa → Máscara → Añadir máscara de capa**.
> 3. Seleccionar la miniatura de la máscara.
> 4. Pintar en negro para ocultar o en blanco para recuperar zonas visibles.

## 5.3. RETOQUE Y AJUSTES DE COLOR

El modelo **RGB** combina canales rojo, verde y azul para representar colores en pantallas.

- **Balance de color:** ajusta la relación entre colores.
- **Tono y saturación:** modifica el tono o la intensidad del color.
- **Brillo y contraste:** aclara u oscurece y modifica la diferencia entre zonas claras y oscuras.
- **Niveles y curvas:** permiten ajustar tonos y canales con más control.
- **Clonado:** copia contenido de una zona para retocar otra.

### LIENZO Y ESCALADO

- **Tamaño del lienzo:** cambia el área de trabajo sin tener necesariamente que escalar el contenido.
- **Escalar imagen:** cambia las dimensiones de la imagen y adapta su contenido.
- **Recortar:** elimina las partes exteriores al área elegida.

Ampliar una imagen pequeña no recupera automáticamente detalle que no existía.

## 5.4. FILTROS Y EFECTOS

Los filtros aplican efectos como desenfoque, enfoque o distorsión. Se accede a ellos desde el menú **Filtros**. Es recomendable probar los cambios en una copia o capa duplicada.

## 5.5. CAPTURA E IMPORTACIÓN

Las imágenes pueden proceder de cámaras, móviles, escáneres o capturas de pantalla.

- **Archivo → Abrir:** abre una imagen en un documento nuevo.
- **Archivo → Abrir como capas:** incorpora una imagen como capa en la composición actual.

## 5.6. GUARDAR Y EXPORTAR

1. **Guardar el proyecto en XCF** para conservar la edición por capas.
2. Elegir **Archivo → Exportar como** para generar una copia en PNG, JPG u otro formato.
3. Seleccionar las opciones adecuadas y revisar el archivo exportado.

> [!important]
> Exportar una imagen final no sustituye al proyecto editable: formatos como JPG no conservan las capas de GIMP.

## 5.7. TEXTOS Y PUBLICACIONES

La herramienta de texto permite añadir y modificar rótulos. Para que una publicación sea fácil de leer, conviene cuidar el contraste, la tipografía, el tamaño, la alineación y la resolución de salida.
