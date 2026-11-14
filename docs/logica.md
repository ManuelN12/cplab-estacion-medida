# Lógica de la estación, GRAFCET a GRAFCET

En las condiciones, `·` es Y, `+` es O, `¬` es NO y `↑` es el flanco de subida (el instante en que se pulsa).

**Cómo leer las tablas:** cada fila es una regla. *Si* estás en esa etapa *y* se cumple la condición, *entonces* pasas a la etapa indicada. La columna «Mientras está activa» dice lo que hace la etapa: lo que enciende o la orden que da.

Modos, Cinta y RFID son **idénticos** a los de la estación manual. Estación solo cambia una acción (ya no calcula el dato del tag). Medida es nuevo y sustituye a Aplicación.

![Cómo se comunican los GRAFCET](grafcet/00_vision_general.png)

## Qué tiene que hacer el palet

1. Entra por la izquierda de la cinta, con una tapa encima. Lo detecta `iPaletIzq`.
2. La cinta lo lleva hacia la derecha hasta el stopper. Lo detecta `iInd_0`, y la cinta sigue 250 ms más para que se apoye bien.
3. Se queda quieto en el stopper, justo debajo de los dos medidores de altura, mientras:
   - se lee el tag (`DatoLeido`);
   - se mide la tapa durante 400 ms con el piloto amarillo encendido;
   - se decide si la tapa está bien o mal (piloto verde o rojo parpadeando);
   - se graba en el tag la diferencia de alturas y si la pieza está bien o mal.
4. Baja el stopper (lo confirma `iStopperAbajo`) y la cinta lo lleva a la salida: lo ve `iPaletDer` y después deja de verlo. Ha salido.

## Qué comprueba el programa

| Qué se comprueba | Señal | Para qué |
| --- | --- | --- |
| La seta no está pulsada | `iSeta` = 1 (contacto NC) | Si vale 0 es emergencia: todo se para y vuelve a reposo |
| El operario ha rearmado | flanco de `iRearme` con `iSeta` = 1 | Que nada se mueva al encender o tras una emergencia sin que alguien lo confirme |
| Hay palet para trabajar | `iPaletIzq` o `iInd_0` / `iPaletPosicionado` | En manual no se arranca sin palet; en automático se espera a que llegue uno |
| El palet ha llegado al stopper | `iInd_0` | Saber cuándo dejar de moverlo |
| El palet está bien apoyado | 250 ms desde `iInd_0` | Que el lector y los medidores trabajen con el palet en su sitio |
| El tag está delante del lector | `iRF_TagPresente` = 1 | No leer ni escribir «al aire» |
| El lector está libre | `iRF_Listo` = 1 | No dar una orden mientras está ocupado |
| El lector ha aceptado la orden | `iRF_Listo` baja a 0 | Saber que ya está leyendo o escribiendo, y quitar la orden |
| El lector ha terminado bien | `iRF_Listo` vuelve a 1 y `iRF_DirConf` = `oRF_Dir` | Confirmar que ha terminado y en la dirección del tag que se pidió |
| El lector no tiene error | `iRF_Error` = 0 | Si hay error: rearmar el lector y sacar el palet sin medir |
| El palet está bajo los medidores | `iPiezaEnPosicion` (fibra óptica BG1) | No medir si el palet no está en su sitio |
| La medida es estable | 400 ms en la etapa de medida | Que el valor de los sensores no esté cambiando todavía |
| La tapa está bien puesta | `1,0 ≤ Dif ≤ 2,2` | Decidir pieza bien o mal |
| El stopper está realmente abajo | `iStopperAbajo` = 1 | No empujar el palet contra el stopper |
| El palet ha salido | `iPaletDer` = 1 y después 0 | Dar el ciclo por terminado |
| Se ha pulsado paro | `iParo` = 0 (contacto NC) | En automático: acabar el palet en curso y parar |

## Modos (`FB_Modos`)

![GRAFCET de Modos](grafcet/01_modos.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Sin rearmar | Enciende la luz de rearme (`oRearmeLuz`) | Pulsas rearme y la seta no está pulsada (`↑iRearme · iSeta`) | 1 |
| 1 Preparado | Enciende la luz de marcha si el selector está en Auto o hay palet (`iAutoMan + iPaletIzq + iPaletPosicionado`) | Pulsas marcha, el selector está en Manual y hay palet (`↑iMarcha · ¬iAutoMan · (iPaletIzq + iPaletPosicionado)`) | 2 |
| 1 Preparado | (la misma) | Pulsas marcha y el selector está en Auto (`↑iMarcha · iAutoMan`) | 3 |
| 2 Ciclo manual | Da la orden `CicloManual` a la Estación | La Estación avisa de que ha terminado (`FinCiclo`) | 1 |
| 3 Ciclo automático | Da la orden `CicloAuto` y enciende Q1 | Pulsas paro (`¬iParo`) | 4 |
| 4 Parando | Mantiene Q1 encendida; ya no da `CicloAuto` | La Estación avisa de que está en reposo (`FinCiclo`) | 1 |
| 5 Emergencia | Enciende Q2 y lleva a su etapa 0 a Estación, Cinta, RFID y Medida | Sueltas la seta (`iSeta`) | 0 |
| Cualquiera | — | Pulsas la seta (`¬iSeta`) | 5 |

Sin rearme no se puede hacer nada. En manual, cada marcha es un solo ciclo y solo arranca si hay palet. En automático, la estación trabaja sola hasta que pulsas paro, y entonces termina el palet que tiene antes de pararse. La seta gana siempre.

## Estación (`FB_Estacion`)

![GRAFCET de Estación](grafcet/02_estacion.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | Avisa `FinCiclo` si no hay ciclo manual | Hay ciclo (manual o automático) y hay palet en la entrada o en el stopper (`(CicloManual + CicloAuto) · (iPaletIzq + iInd_0)`) | 1 |
| 0 Reposo | (lo mismo) | Hay ciclo manual pero no hay palet (`CicloManual · ¬iPaletIzq · ¬iInd_0`) | 6 |
| 1 Posicionar | Da la orden `Posicionar` a la Cinta | La Cinta responde `PaletPosicionado` | 2 |
| 2 Leer | Da la orden `Leer` al RFID | El RFID responde `Leido` | 3 |
| 2 Leer | (lo mismo) | El RFID responde `ErrorRFID` | 5 |
| 3 Trabajar | Da la orden `Trabajar` a Medida (medir) | Medida responde `TrabajoHecho` | 4 |
| 4 Escribir | Da la orden `Escribir` al RFID. El dato (`DatoEscribir`) ya lo ha dejado preparado Medida | El RFID responde `Escrito` | 5 |
| 4 Escribir | (lo mismo) | El RFID responde `ErrorRFID` | 5 |
| 5 Evacuar | Da la orden `Evacuar` a la Cinta | La Cinta responde `PaletEvacuado` | 6 |
| 6 Fin de ciclo | Avisa `FinCiclo` a Modos | Modos ha quitado el ciclo manual (`¬CicloManual`) | 0 |
| Cualquiera | — | Emergencia (etapa 5 de Modos) | 0 |

La Estación no toca ninguna salida física: da una orden cada vez y no pasa a la siguiente hasta recibir la respuesta. Si el RFID falla, el palet se saca sin medirlo.

**Único cambio respecto a la estación manual:** se han quitado las líneas que calculaban `DatoEscribir := DatoLeido + 2` en la etapa 4. Las etapas y las transiciones son las mismas, y la señal entre Estación y Medida se sigue llamando `Trabajar` / `TrabajoHecho` para no tocar el DB.

## Cinta (`FB_Cinta`)

![GRAFCET de Cinta](grafcet/03_cinta.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | Cinta parada, stopper arriba | La Estación ordena `Posicionar` | 1 |
| 1 Hacia el stopper | Cinta hacia la derecha (`oCintaDer`) | El inductivo ve el palet (`iInd_0`) | 2 |
| 2 Asentar palet | Sigue la cinta (`oCintaDer`) | Han pasado 250 ms en esta etapa (`250 ms/X2`) | 3 |
| 3 Palet en posición | Cinta parada; responde `PaletPosicionado` | La Estación ordena `Evacuar` | 4 |
| 4 Bajar stopper | Baja el stopper (`oStopperAbajo`) | El sensor confirma el stopper abajo (`iStopperAbajo`) | 5 |
| 5 Pasar el stopper | `oCintaDer` + `oStopperAbajo` | El palet ya no está en el stopper (`¬iInd_0`) | 6 |
| 6 Stopper arriba | `oCintaDer` (el stopper sube y para al palet siguiente) | El palet llega a la salida (`iPaletDer`) | 7 |
| 7 Saliendo | `oCintaDer` | El palet deja de verse en la salida (`¬iPaletDer`) | 8 |
| 8 Palet fuera | Cinta parada; responde `PaletEvacuado` | La Estación quita la orden `Evacuar` | 0 |
| Cualquiera | — | Emergencia | 0 |

El stopper solo está abajo mientras el palet lo pasa (etapas 4 y 5). En cuanto el palet lo ha dejado atrás, el stopper sube y la cinta sigue hasta que el palet sale. Así, si había un segundo palet detrás, se queda esperando en el stopper en vez de salir sin medir.

## RFID (`FB_RFID`)

![GRAFCET de RFID](grafcet/04_rfid.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | — | Hay orden `Leer`, antena encendida, tag delante y lector libre (`Leer · ¬iRF_AntenaOff · iRF_TagPresente · iRF_Listo`) | 1 |
| 1 Orden leer | Da la orden al lector (`oRF_Leer`) | El lector la ha aceptado (`¬iRF_Listo · iRF_TagPresente`) | 2 |
| 2 Leyendo | Copia el dato en `DatoLeido` mientras el lector está ocupado | El lector vuelve a estar libre y confirma la dirección (`iRF_Listo · (iRF_DirConf = oRF_Dir)`) | 3 |
| 3 Leído | Responde `Leido` a la Estación | Hay orden `Escribir` y el lector está libre (`Escribir · iRF_Listo`) | 4 |
| 4 Orden escribir | `oRF_DatosEscribir := DatoEscribir` y orden `oRF_Escribir` | El lector la ha aceptado (`¬iRF_Listo · iRF_TagPresente`) | 5 |
| 5 Escribiendo | — (espera) | El lector vuelve a estar libre y confirma la dirección | 6 |
| 6 Escrito | Responde `Escrito` a la Estación | La Estación quita la orden `Escribir` | 0 |
| 7 Error | Apaga la antena (`oRF_AntenaOff`), responde `ErrorRFID`, guarda `CodigoError` | Antena apagada y sin error (`iRF_AntenaOff · ¬iRF_Error`) | 8 |
| 8 Esperar rearme | Sigue respondiendo `ErrorRFID` | Antena encendida y sin órdenes (`¬iRF_AntenaOff · ¬Leer · ¬Escribir`) | 0 |
| Cualquiera menos la 7 | — | El lector da error (`iRF_Error`) | 7 |
| Cualquiera | — | Emergencia | 0 |

El bloque no sabe en qué estación está: lee el tag en `DatoLeido` y escribe lo que haya en `DatoEscribir`. Por eso no ha hecho falta tocarlo. El final se detecta con `iRF_Listo` y no con el pulso `iRF_Leido`/`iRF_Escrito`, porque ese pulso es tan corto que el PLC podría no verlo. En el simulador solo existe la dirección 0 del tag (`oRF_Dir := 16#0000`).

## Medida (`FB_Medida`)

![GRAFCET de Medida](grafcet/05_medida.png)

| Etapa | Mientras está activa | Si se cumple… | …pasa a |
| --- | --- | --- | --- |
| 0 Reposo | — | La Estación ordena `Trabajar` y la fibra óptica ve el palet bajo los medidores (`Trabajar · iPiezaEnPosicion`) | 1 |
| 1 Midiendo | Piloto amarillo (`oLuzAmarilla`); borra el resultado anterior; convierte BG2 y BG3 a altura y calcula `Dif = AlturaBG3 − AlturaBG2` | Han pasado 400 ms en la etapa (`400 ms/X1`) | 2 |
| 2 Medida hecha | Guarda `PiezaOK` / `PiezaMal`, prepara `DatoEscribir` y responde `TrabajoHecho` | La Estación quita la orden (`¬Trabajar`) | 0 |
| Cualquiera | — | Emergencia (y se borran `PiezaOK` y `PiezaMal`) | 0 |

Los pilotos verde y rojo no dependen de la etapa sino del resultado guardado: `oLuzVerde = PiezaOK` y `oLuzRoja = PiezaMal · Clock_1Hz` (parpadea a 1 Hz). Así el color se mantiene mientras el palet sale, hasta que el siguiente palet entra en la etapa 1.

### De valor RAW a altura

Los medidores llegan al PLC como un entero (RAW) por IO-Link, sin la escala típica de 27648. La documentación de la estación da varias medidas de ejemplo; con dos de ellas se saca la recta de cada sensor:

| Punto | BG2 RAW → altura | BG3 RAW → altura |
| --- | --- | --- |
| Solo palet | 780 → 8,08 | 780 → 8,08 |
| Palet + doble tapa | 2541 → 26,40 | 2551 → 26,78 |

```
AlturaBG2 = 8,08 + (RAW_BG2 − 780) · (26,40 − 8,08) / (2541 − 780)
AlturaBG3 = 8,08 + (RAW_BG3 − 780) · (26,78 − 8,08) / (2551 − 780)
```

En SCL hay que pasar el `Word` a `Int` y luego a `Real` (`INT_TO_REAL(WORD_TO_INT(...))`) para no perder los decimales. El script de CIROS usa la misma recta para escribir en su consola la «Diferencia alturas», lo que permitió comprobar el cálculo durante las pruebas.

### Bien o mal

Con la tapa bien puesta, BG3 mide más alto que BG2 y la diferencia es positiva, en torno a +1,5 a +1,7. Con la tapa al revés o mal colocada la diferencia es negativa o casi cero, y con doble tapa o sin tapa también queda lejos de ese valor. Por eso basta un solo rango:

```
PiezaOK  := (Dif ≥ 1,0) · (Dif ≤ 2,2)
PiezaMal := ¬PiezaOK
```

### Dato que se graba en el tag

En CIROS solo hay un Word (16 bits) para escribir en el tag, y tiene que llevar la diferencia con 2 decimales y el estado de la pieza:

```
Codigo       := REAL_TO_INT(Dif · 100) + 10000
DatoEscribir := INT_TO_WORD(Codigo)
si PiezaMal:    DatoEscribir := DatoEscribir OR 16#8000      (bit 15 = pieza mal)
```

- **× 100** guarda 2 decimales como entero (1,58 → 158).
- **+ 10000** evita números negativos: con diferencias entre −25 y +25 el código va de 7500 a 12500, siempre por debajo del bit 15.
- **Bit 15** a 1 = pieza mal. Las estaciones siguientes pueden saber si deben desechar la pieza mirando solo ese bit.

Para leerlo desde otra estación:

```
pieza mal = bit 15 de DatoLeido
Dif       = ((DatoLeido AND 16#7FFF) − 10000) / 100
```

| Ejemplo (pruebas en CIROS) | Dif | Código | DatoEscribir |
| --- | --- | --- | --- |
| Palet bueno | +1,66 | 10166 | 16#27B6 |
| Palet bueno | +1,53 | 10153 | 16#27A9 |
| Palet NO OK | −0,31 | 9969 | 16#A6F1 (16#26F1 + bit 15) |
