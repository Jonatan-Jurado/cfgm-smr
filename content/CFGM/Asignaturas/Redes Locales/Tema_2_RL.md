---
title: Tema 2
tags:
  - Redes
  - RedesLocales
---
# Tema 2 - Montaje físico de la red

El montaje físico de una red consiste en instalar y conectar los elementos necesarios para que los equipos puedan comunicarse.

Los principales elementos son:

- **Tarjetas de red:** conectan los equipos con la red.
- **Medios de transmisión:** transportan la información.
- **Conectores:** permiten unir cables y dispositivos.
- **Canalizaciones:** organizan y protegen el cableado.
- **Rosetas y paneles de parcheo:** permiten distribuir las conexiones.
- **Armarios de telecomunicaciones:** concentran y organizan los elementos de red.


## 2.1. TIPOS DE TARJETAS DE RED Y CONFIGURACIÓN

La **tarjeta de red** actúa como intermediaria entre el ordenador y la red.

- **Recepción:** recibe las señales de la red y las transforma en información que puede procesar el ordenador.
- **Envío:** recibe los datos procedentes de la CPU y los prepara para transmitirlos.
- **Buffer:** memoria temporal de la tarjeta donde se almacenan datos antes de enviarlos.
- **Conexión cableada:** los datos pueden salir mediante un puerto RJ-45.
- **Conexión inalámbrica:** utiliza una antena.


## 2.2. TIPOS DE CABLES

Los tres medios guiados principales  son:

1. Cable coaxial.
2. Cable de par trenzado.
3. Fibra óptica.


### CABLE COAXIAL

<iframe width="560" height="315" src="https://www.youtube.com/embed/1p8qILJW11E?si=sTMmpKzRAjjEj7dN" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Está formado principalmente por:

- **Núcleo:** conductor central de cobre.
- **Aislante:** separa y protege el núcleo.
- **Blindaje:** malla que reduce las interferencias.
- **Cubierta exterior:** protege el conjunto.

![[Pasted image 20261009155755.png]]
### TIPOS DE COAXIAL

#### BANDA ANCHA

- **Impedancia:** 75 Ω.
- **Señal:** analógica de alta frecuencia.
- **Uso:** televisión y telefonía.

#### BANDA BASE

- **Impedancia:** 50 Ω.
- **Uso:** redes de equipos.

Se divide en:

- **Coaxial delgado:** más flexible y alcanza aproximadamente 185 m. **10BASE2**
- **Coaxial grueso:** menos flexible y alcanza aproximadamente 500 m. **10BASE5**


### CONECTORES BNC

El cable coaxial utiliza conectores **BNC**.

- **BNC final:** conecta el cable al dispositivo.
- **BNC en T:** permite unir conexiones.
- **Prolongador BNC:** une dos partes de cable.
- **Terminador BNC:** cierra un extremo de la red para evitar problemas de señal.

![[Pasted image 20261009155841.png]]
### VERIFICACIÓN

Puede comprobarse mediante:

- **`ping`:** verifica si existe comunicación entre equipos.
- **Multímetro:** permite medir parámetros eléctricos.
- **Comprobador de cables:** verifica la continuidad del cable.



### CABLE DE PAR TRENZADO

<iframe width="560" height="315" src="https://www.youtube.com/embed/wBIpD92MQak?si=YXOQhJ9wh8_IN41C" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


Está formado por pares de hilos trenzados.
El trenzado permite reducir las **interferencias electromagnéticas**.
En redes LAN se utilizan habitualmente **cuatro pares**, es decir, ocho hilos.

### TIPOS DE PAR TRENZADO

![[Pasted image 20261009155703.png]]

#### UNSHIELDED TWISTED PAIR (UTP)

- **Protección:** no posee apantallamiento.
- **Ventajas:** económico, flexible y sencillo de instalar.
- **Impedancia:** 100 Ω.
#### SHIELDED TWISTED PAIR (STP)

- **Protección:** cada par está protegido y además existe una protección general.
- **Ventaja:** mayor resistencia frente a interferencias.
- **Inconvenientes:** menos flexible y más caro.
- **Impedancia:** 150 Ω .
#### FOILED TWISTED PAIR (FTP)

- **Protección:** pantalla global alrededor de los pares.
- **Impedancia:** 120 Ω 
- **Drenaje:** incluye un hilo conductor relacionado con la protección frente al ruido.

### CATEGORÍAS

| Categoría | Velocidad |
|---|---:|
| **3** | 10 Mbps |
| **4** | 16 Mbps |
| **5** | 100 Mbps |
| **5e** | 1 Gbps |

El tema también menciona las categorías **6, 6a, 7 y 7a** para velocidades superiores.

### CONECTORES

- **RJ-45 macho:** utilizado en cable UTP.
- **RJ-49 macho:** Relacionado con cables FTP y STP.
- **RJ-45 hembra:** se instala en rosetas o paneles de parcheo.

![[Pasted image 20261009160143.png]]


### CABLE DIRECTO Y CABLE CRUZADO

#### CABLE DIRECTO

Tiene la **misma combinación de colores en ambos extremos**.
Para conectar dispositivos de diferente naturaleza.

> [!example] Ejemplo
> - Ordenador → roseta.
> - Ordenador → hub.
> - Hub → switch.

#### CABLE CRUZADO

Los pines se cruzan entre ambos extremos.

Se utiliza tradicionalmente para dispositivos de la misma naturaleza.

> [!example] Ejemplo
> - Ordenador → ordenador.
> - Router → router.

![[Pasted image 20261009160407.png]]

### VERIFICACIÓN

Para comprobar un cable de par trenzado se utiliza un **tester de cables**.

El dispositivo comprueba los pines de ambos extremos y permite verificar si el cableado es correcto.


### FIBRA ÓPTICA

La fibra óptica transmite información mediante **pulsos de luz**.

Sus principales ventajas son:

- **Velocidad:** permite transmisiones muy rápidas.
- **Distancia:** alcanza mayores distancias.
- **Interferencias:** no se ve afectada por interferencias electromagnéticas o de radiofrecuencia.

### ESTRUCTURA

- **Núcleo:** fibra de vidrio por donde viaja la luz.
- **Revestimiento:** rodea el núcleo.
- **Protección:** amortigua y protege la fibra.
- **Cubierta exterior:** protege todo el cable.

### EMISOR Y RECEPTOR

- **Light Emitting Diode (LED):** fuente de luz utilizada en determinadas fibras multimodo.
- **Injection Laser Diode (ILD):** genera un haz más intenso.
- **Fotodiodo:** recibe la luz y genera señales eléctricas.


### TIPOS DE FIBRA

<iframe width="560" height="315" src="https://www.youtube.com/embed/ssxR5tpo0Wk?si=R3wHTE9eeSnMo1Ij" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


#### MULTIMODO

- **Haces:** circulan múltiples haces de luz.
- **Núcleo:** mayor diámetro.
- **Ventaja:** económica y relativamente sencilla de instalar.
- **Inconveniente:** los haces pueden desfasarse, limitando la distancia.

#### MULTIMODO DE ÍNDICE GRADUADO

- **Núcleo:** formado por capas con distintos índices de refracción.
- **Haces:** circulan menos haces.
- **Ventaja:** reduce el desfase y permite mayores distancias.

#### MONOMODO

- **Haz:** transmite un único haz.
- **Núcleo:** diámetro menor.
- **Ventajas:** mayor ancho de banda, velocidad y distancia.
- **Velocidad indicada en el tema:** hasta 10 Gbps.

### CONECTORES DE FIBRA

- **FC:** conexión mediante rosca.
- **SC:** conexión de tipo push-pull.
- **LC:** similar al SC pero de menor tamaño.
- **MT-RJ:** permite conexiones dúplex en fibra multimodo.

![[Pasted image 20261009160224.png]]
### VERIFICACIÓN

Puede realizarse mediante:

- Microscopio.
- Puntero láser.
- Verificador de fibra óptica.

### EMPALME

El empalme de fibra es complejo y debe evitar pérdidas.

- **Fusión:** une las fibras mediante calor.
- **Fusionadora:** máquina utilizada para realizar el empalme.


## 2.3. SISTEMA DE CABLEADO ESTRUCTURADO

El **Sistema de Cableado Estructurado (SCE)** organiza de forma planificada todo el cableado y los dispositivos de comunicación de un edificio.


<iframe width="560" height="315" src="https://www.youtube.com/embed/bawaoMyjik8?si=wOMwSJCTjTKnZ9GD" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


Puede incluir:

- Estaciones de trabajo.
- Armarios de comunicaciones.
- Rosetas.
- Canalizaciones.
- Paneles de parcheo.
- Routers.
- Switches.
- Hubs.

### ESTRUCTURA BÁSICA

El recorrido habitual es:

**Host → roseta → canalización → panel de parcheo → equipo de red**

> [!important] Importante
> 
>
> - **Latiguillos de parcheo:** no deben superar los 5 m.
> - **Recorrido total indicado:** no debe superar los 100 m.

El SCE busca:

- Facilitar la organización.
- Detectar rápidamente problemas.
- Facilitar ampliaciones.
- Simplificar modificaciones.


### CANALIZACIONES

Permiten transportar y proteger el cableado.
Pueden instalarse mediante:

- Canaletas en paredes o suelo.
- Bandejas.
- Falso techo.
- Falso suelo.

### REGLAS IMPORTANTES

- **Capacidad:** deben poder albergar aproximadamente el doble del cable inicialmente instalado para permitir ampliaciones.
- **Curvas:** deben evitarse o realizarse con el mayor radio posible.
- **Interferencias:** deben alejarse de dispositivos que generen interferencias electromagnéticas.

### INSTALACIÓN

1. Medir y determinar el recorrido.
2. Fijar la canalización.
3. Pasar los cables.
4. Cerrar la canaleta.


### ROSETAS Y TOMAS DE RED

Una roseta está formada por:
- **Caja:** soporte físico.
- **Toma de red:** elemento donde se realiza la conexión.

Se recomienda **al menos dos tomas de red por roseta**.

#### PAR TRENZADO
- **Frontal:** RJ-45 hembra.
- **Posterior:** normalmente IDC 110.
- **Cableado:** puede utilizar los esquemas T568A o T568B.

#### COAXIAL
- BNC hembra.
- BNC en T.

#### FIBRA ÓPTICA
- ST.
- SC.
- MT-RJ.
- LC.

### ARMARIOS DE TELECOMUNICACIONES

Permiten organizar los elementos de comunicaciones.
Aspectos importantes:
- **Espacio:** aproximadamente 1,2 m despejados.
- **Peso:** hay que comprobar que el suelo pueda soportarlo.
- **Toma de tierra:** el armario debe disponer de ella.
- **Cableado:** debe mantenerse organizado e identificable.


### PANELES DE PARCHEO

El **patch panel o panel de parcheo** concentra las terminaciones del cableado.

Ventajas:
- Organización.
- Administración sencilla.
- Identificación mediante etiquetas.
- Separación entre parte fija y variable.

Tipos:

- **Modular:** se instalan las tomas necesarias.
- **No modular:** incorpora las tomas de forma fija.

### FORMAS DE CONEXIÓN

- **Interconexión:** conexión directa.
- **Conexión cruzada:** utiliza una conexión intermedia según la estructura descrita en el tema.

## 2.4. ETIQUETADO DE CABLES

Los componentes del cableado deben estar claramente identificados.

Una etiqueta debe ser:

- **Clara:** fácil de interpretar.
- **Breve:** nomenclatura sencilla.
- **Identificable:** debe permitir localizar rápidamente el elemento.
- **Duradera:** debe mantenerse durante la vida útil del sistema.

## 2.5. SEGURIDAD Y VERIFICACIÓN DE LA INSTALACIÓN

Después de instalar el cableado hay que comprobar que cumple los requisitos.

### CERTIFICACIÓN

La certificación comprueba que:

- El montaje es correcto.
- No existen problemas importantes de instalación.
- Se cumplen los requisitos técnicos.
- Se respetan las normas de seguridad.

Para ello se utilizan **certificadores o testers de red**. 


### ENLACE Y CANAL

> [!important] Importante
> ### ENLACE ≠ CANAL
>
> - **Enlace:** parte fija del SCE entre los puntos correspondientes.
> - **Canal:** incluye además los elementos utilizados para realizar las interconexiones.


### PARÁMETROS DE CERTIFICACIÓN EN COBRE

- **Longitud:** debe respetar los límites establecidos.
- **Mapeo:** comprueba que los hilos estén conectados correctamente.
- **Pérdidas de retorno:** pérdidas producidas por reflexiones de la señal.
- **Atenuación:** pérdida de intensidad de la señal mientras se propaga.
- **Diafonía:** interferencia entre hilos del mismo cable.
- **Impedancia y resistencia:** características eléctricas del cable.
- **Retardo de propagación:** tiempo que tarda la señal en llegar.
- **Retardo diferencial:** diferencia de tiempo entre distintos pares.

> [!important] Importante
> Tres conceptos especialmente preguntables:
>
> - **Atenuación:** la señal pierde intensidad.
> - **Diafonía:** un hilo interfiere sobre otro.
> - **Retardo:** la señal tarda en llegar.

### FIBRA ÓPTICA

Se comprueban principalmente:

- Longitud.
- Retardo de propagación.
- Atenuación.

### CERTIFICADOR

El resultado final puede indicar:

**APTO / NO APTO**


## 2.6. DOCUMENTACIÓN DE LOS PROCEDIMIENTOS

Después de realizar la instalación se debe documentar el sistema. 

La documentación sirve para:

- Resolver incidencias.
- Realizar mantenimiento.
- Planificar ampliaciones.
- Identificar conexiones.
- Consultar la estructura de la red.

Puede contener:

- Base de datos de los elementos.
- Diagramas.
- Planos.
- Ubicación de dispositivos.
- Registros.
- Informes.

> [!important] Importante
> La documentación debe estar **actualizada y disponible**.


### MANTENIMIENTO

Existen dos tipos principales.

#### MANTENIMIENTO REACTIVO

- **Cuándo:** después de que aparezca un fallo.
- **Objetivo:** solucionar una incidencia existente.
- **Origen:** normalmente comienza cuando el usuario comunica el problema.

#### MANTENIMIENTO PREVENTIVO

- **Cuándo:** se realiza periódicamente antes de que exista una avería.
- **Objetivo:** reducir la posibilidad de fallos.

Puede incluir:

- Limpieza.
- Comprobaciones.
- Sustituciones.
- Ampliaciones necesarias.


## 2.7. NORMATIVA DEL SCE

El cableado estructurado debe seguir estándares para garantizar compatibilidad, organización y calidad. 

### NORMATIVA ESTADOUNIDENSE

**EIA/TIA 568**

Su objetivo es regular aspectos como:

- Cables.
- Conectores.
- Arquitecturas.
- Verificación.

También enumera:

- **ANSI/TIA/EIA 569-B:** caminos y espacios de cableado.
- **ANSI/TIA/EIA 570-B:** telecomunicaciones en edificios residenciales.
- **ANSI/TIA/EIA 598-A:** código de colores de fibra óptica.
- **ANSI/TIA/EIA 606:** administración de infraestructuras.
- **ANSI/TIA/EIA 607-A:** toma de tierra.
- **ANSI/TIA/EIA 758:** cableado exterior.



### NORMATIVA INTERNACIONAL

- **ISO/IEC 11801:** estándar de cableado genérico.
- **ISO/IEC 14763-1:** administración.
- **ISO/IEC 14763-2:** planificación e instalación.
- **ISO/IEC 14763-3:** pruebas.



### NORMATIVA EUROPEA

El estándar indicado es:

**EN 50173**

- **50173-1:** requisitos generales.
- **50173-2:** oficinas.
- **50173-3:** instalaciones industriales.
- **50173-4:** viviendas.
- **50173-5:** centros de datos.



### NORMATIVA ESPAÑOLA

La normativa española adapta los estándares europeos mediante normas **UNE EN**.
- **UNE EN 50173**
- **UNE EN 50174**
- **UNE EN 50346**
- **UNE EN 50310**
