# Estación CP-Lab · Medida (TIA Portal)

Programa para un PLC **SIMATIC S7-1500** (CPU 1516-3 PN/DP) que controla la **estación de Medida** de la CP-Lab de Festo: una cinta con stopper, un lector RFID y dos sensores de altura que comprueban si la tapa que lleva cada palet está bien colocada. Se ha programado en **TIA Portal V20**, en lenguaje **SCL**, y se ha probado contra el simulador **CIROS** conectado a **S7-PLCSIM Advanced V7.0**.

Proyecto de la asignatura de Automatización (Universidad de Deusto, semestre 1). Es la segunda parte del proyecto; la primera es la [estación manual con RFID](https://github.com/ManuelN12/cplab-estacion-manual).

## Qué hace la estación

Cada palet que llega a la estación:

1. Entra por la izquierda de la cinta y la cinta lo lleva hasta el **stopper**, debajo de los dos medidores.
2. Se **lee su tag RFID**.
3. Se **mide la tapa** durante 400 ms con el piloto **amarillo** encendido. Cada sensor (BG2 y BG3) mide la altura en un punto de la tapa y se calcula la diferencia `BG3 − BG2`.
4. Se **decide** si la tapa está bien puesta (diferencia entre 1,0 y 2,2): piloto **verde** si está bien, **rojo parpadeando** si está mal.
5. Se **escribe en el tag** la diferencia (con 2 decimales) y si la pieza está bien o mal, para que las estaciones siguientes lo sepan.
6. Baja el stopper y el palet **sale** por la derecha.

Igual que en la primera parte, la estación trabaja en **modo manual** (un ciclo por cada marcha) o en **modo automático** (sin parar hasta que se pulsa paro), y la **seta de emergencia** detiene todo y obliga a rearmar.

## Qué se ha reutilizado de la primera parte

El programa está dividido en 5 GRAFCET, uno por bloque de función (FB), que se comunican a través del DB global `DB_Senales`. La **Estación** da las órdenes y los demás bloques responden cuando terminan.

![Cómo se comunican los GRAFCET](docs/grafcet/00_vision_general.png)

| Bloque | Qué hace | Respecto a la estación manual |
| --- | --- | --- |
| `FB_Modos` | Rearme, manual/automático, paro, emergencia y luces | Sin cambios |
| `FB_Estacion` | Da las órdenes en orden: posicionar → leer → medir → escribir → evacuar | Quitado el cálculo `DatoLeido + 2` |
| `FB_Cinta` | Lleva el palet al stopper y lo evacua | Sin cambios |
| `FB_RFID` | Lee y escribe el tag; trata los errores del lector | Sin cambios |
| **`FB_Medida`** | Mide, decide bien o mal, prepara el dato del tag y enciende los pilotos | **Nuevo** (sustituye a `FB_Aplicacion`) |
| `DB_Senales` | Órdenes y respuestas entre bloques | Sin cambios |

Como Modos, Cinta y RFID no dependen de qué hace la estación, se han reutilizado tal cual: solo ha cambiado la **tabla de variables**, con los mismos nombres y las direcciones de la estación de Medida (todo desplazado 20 bytes: `iMarcha` pasa de %I1.0 a %I21.0, etc.). El único bloque que cambia de una estación a otra es el de la aplicación.

`Main [OB1]` llama a los cinco FB en este orden: Modos → Estación → Cinta → RFID → Medida. Todos siguen el mismo esquema: **forzado** (emergencia → etapa 0), un **`CASE #Etapa`** con las transiciones y, al final, las **acciones** (`salida := (#Etapa = X)`).

## La medida, en resumen

```
Altura = 8,08 + (RAW − 780) · (altura_max − 8,08) / (RAW_max − 780)      (recta por dos puntos)
Dif    = AlturaBG3 − AlturaBG2
Pieza bien  ⇔  1,0 ≤ Dif ≤ 2,2
Tag (Word)  =  Dif·100 + 10000,   + bit 15 a 1 si la pieza está mal
```

Ejemplos de las pruebas: un palet bueno da `Dif = +1,66` → se graba **16#27B6** (10166); un palet malo da `Dif = −0,31` → se graba **16#A6F1** (bit 15 a 1). La explicación completa está en [docs/logica.md](docs/logica.md#medida-fb_medida).

## Contenido del repositorio

```
cplab-estacion-medida/
├── README.md                     este archivo
├── tia/Proyecto_estacion_medida/ proyecto de TIA Portal V20 (abrir el .ap20)
├── src/                          código de los bloques exportado como texto (.scl)
└── docs/
    ├── logica.md                 lógica de cada GRAFCET, regla a regla, y cálculo de la medida
    ├── senales.md                tabla de variables (entradas y salidas de Medida)
    └── grafcet/                  GRAFCET pasados a limpio (imágenes)
```

- **GRAFCET:** [Modos](docs/grafcet/01_modos.png) · [Estación](docs/grafcet/02_estacion.png) · [Cinta](docs/grafcet/03_cinta.png) · [RFID](docs/grafcet/04_rfid.png) · [Medida](docs/grafcet/05_medida.png)
- **Lógica explicada:** [docs/logica.md](docs/logica.md)
- **Entradas y salidas:** [docs/senales.md](docs/senales.md)

## Cómo abrir el proyecto

1. Instala **TIA Portal V20** (con una versión anterior no se puede abrir).
2. En TIA Portal: **Proyecto → Abrir** → selecciona `tia/Proyecto_estacion_medida/Proyecto_estacion_medida.ap20`.

## Cómo probarlo con CIROS y PLCSIM Advanced

El modelo de CIROS de la estación de Medida lo proporciona el profesor y **no está en este repositorio**.

1. En **S7-PLCSIM Advanced V7.0**: *Online Access* en **TCP/IP Single Adapter**, *TCP/IP communication with* `<Local>`, y una instancia nueva con IP `192.168.0.1` y máscara `255.255.255.0`. Si el nombre de la instancia ya existe en ese ordenador, PLCSIM bloquea los campos de IP: usa un nombre nuevo.
2. En el proyecto de TIA Portal deben estar activados **PUT/GET** (CPU → *Protección y seguridad → Mecanismos de conexión*) y **«Permitir simulación al compilar bloques»** (propiedades del proyecto → *Protección*).
3. Carga el programa en la instancia (*Siemens PLCSIM Virtual Ethernet Adapter*) y pon la CPU en RUN.
4. En la carpeta del modelo de CIROS, escribe en `IP_PLC.txt` la IP de la instancia y arranca la simulación. En la consola debe salir `Conexion: True`.
5. En CIROS, el botón **PALET** crea un palet con la tapa bien y **PALET NO OK** uno con la tapa mal. Si los botones no responden, pulsa Ctrl+E.
6. Para seguir el programa, crea una tabla de observación con las etapas (`"FB_Modos_DB".Etapa`, …, `"FB_Medida_DB".Etapa`), `iwBG2`, `iwBG3`, `"FB_Medida_DB".Dif`, `PiezaOK`, `PiezaMal` y `"DB_Senales".DatoEscribir` en hexadecimal.

## Pruebas realizadas

| Prueba | Resultado |
| --- | --- |
| Manual, palet bueno | Amarillo al medir, verde después; CIROS da `Diferencia alturas: 1.6584` y el PLC graba 16#27B6 ✅ |
| Manual, palet NO OK | Rojo parpadeando; CIROS da `-0.3093` y el PLC graba 16#A6F1 ✅ |
| Automático con varios palets buenos y malos | Cada palet se mide, se marca y sale; entra el siguiente sin pulsar nada ✅ |
| Paro en automático | Termina el palet en curso y se para ✅ |
| Seta durante la medida | Todo a etapa 0 y Q2 encendida; tras soltar y rearmar vuelve a funcionar ✅ |

**Limitación del simulador:** si se pulsa *PALET* antes de que el palet anterior haya salido de la zona de entrada, CIROS crea los dos palets uno dentro del otro y no los mueve. El programa se queda correctamente en la etapa 1 de la Cinta, con el motor en marcha, esperando a que llegue el palet. En la línea real no ocurre, porque la estación anterior entrega los palets de uno en uno. Para desatascarlo: *Reset* y *Start* en CIROS, y volver a rearmar.

## Créditos y material no incluido

- Los GRAFCET comunes (Modos, Estación, Cinta y RFID) vienen de la primera parte, cuya estructura se basó en el diseño de una compañera de clase (revisado por el profesor), adaptada a las variables de este proyecto.
- **No se incluye** el material entregado por el profesor ni el de terceros: documentación de la estación, modelos y scripts de CIROS, listas de señales, librerías y archivos de dispositivos.
