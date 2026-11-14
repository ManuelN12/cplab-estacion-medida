# Tabla de variables (`Simulador_2_Medida`)

Entradas y salidas que intercambia el PLC con el simulador CIROS de la estación de Medida. El script de CIROS de esta estación escribe y lee a partir del **byte 20** (bytes 20 a 33), así que ningún módulo físico debe ocupar esas direcciones. Al compilar, TIA Portal avisa de que hay entradas y salidas que no existen en el hardware configurado: es normal, porque las escribe y las lee CIROS por PUT/GET.

Los nombres son los mismos que en la estación manual, para que `FB_Modos`, `FB_Estacion`, `FB_Cinta` y `FB_RFID` funcionen sin cambios. Solo cambian las direcciones (+20 bytes) y se añaden las señales propias de la medida. La tabla se puede importar en TIA Portal desde un Excel con el formato de exportación de *Variables PLC*.

El paro y la seta son contactos normalmente cerrados (NC): valen 1 en reposo y 0 al pulsarlos.

## Entradas

| Nombre | Tipo | Dirección | Comentario |
| --- | --- | --- | --- |
| iPiezaEnPosicion | Bool | %I20.0 | BG1, fibra óptica: palet en posición bajo los medidores |
| iBG2_EnRango | Bool | %I20.3 | BG2.Q2: objeto en el rango de medida (no se usa) |
| iBG3_EnRango | Bool | %I20.5 | BG3.Q2: objeto en el rango de medida (no se usa) |
| iMarcha | Bool | %I21.0 | Botón de marcha |
| iParo | Bool | %I21.1 | Botón de paro (NC: 0 = pulsado) |
| iAutoMan | Bool | %I21.2 | Selector: 0 = Manual, 1 = Auto |
| iRearme | Bool | %I21.3 | Botón de rearme |
| iPaletPosicionado | Bool | %I21.4 | Palet en el stopper (inductivo 0) |
| iSeta | Bool | %I21.5 | Seta de emergencia (NC: 0 = pulsada) |
| iPaletIzq | Bool | %I21.6 | Palet en el extremo izquierdo (entrada) |
| iPaletDer | Bool | %I21.7 | Palet en el extremo derecho (salida) |
| iInd_0 | Bool | %I22.0 | Inductivo 0 (stopper) |
| iInd_1 | Bool | %I22.1 | Inductivo 1 |
| iInd_2 | Bool | %I22.2 | Inductivo 2 |
| iInd_3 | Bool | %I22.3 | Inductivo 3 |
| iStopperAbajo | Bool | %I22.7 | Stopper abajo |
| iRF_Escrito | Bool | %I24.0 | RFID: datos escritos (pulso) |
| iRF_Leido | Bool | %I24.1 | RFID: datos leídos (pulso) |
| iRF_AntenaOff | Bool | %I24.4 | RFID: antena apagada |
| iRF_TagPresente | Bool | %I24.5 | RFID: tag detectado |
| iRF_Error | Bool | %I24.6 | RFID: error |
| iRF_Listo | Bool | %I24.7 | RFID: lector libre |
| iRF_CodError | Byte | %IB25 | RFID: código de error |
| iRF_DirConf | Word | %IW26 | RFID: dirección confirmada |
| iRF_Datos | Word | %IW28 | RFID: dato leído o escrito |
| iwBG2 | Word | %IW30 | Medidor de altura BG2, valor RAW |
| iwBG3 | Word | %IW32 | Medidor de altura BG3, valor RAW |

`iWorkDone` (pulsador del operario de la estación manual) no existe en esta estación.

En la lista de señales del curso también aparecen %I20.6 y %I20.7 (`iPaletOK`, `iFrontOk`) y salidas en %Q20.3 a %Q20.7, pero en el modelo de CIROS de Medida no están conectadas, así que no se usan.

## Salidas

| Nombre | Tipo | Dirección | Comentario |
| --- | --- | --- | --- |
| oLuzRoja | Bool | %Q20.0 | Piloto rojo PF1: pieza mal (parpadea) |
| oLuzAmarilla | Bool | %Q20.1 | Piloto amarillo PF2: midiendo |
| oLuzVerde | Bool | %Q20.2 | Piloto verde PF3: pieza bien |
| oMarchaLuz | Bool | %Q21.0 | Luz del botón de marcha |
| oRearmeLuz | Bool | %Q21.1 | Luz del botón de rearme |
| oQ1 | Bool | %Q21.2 | Luz Q1: ciclo automático |
| oQ2 | Bool | %Q21.3 | Luz Q2: emergencia |
| oCintaDer | Bool | %Q21.4 | Cinta hacia la derecha |
| oCintaIzq | Bool | %Q21.5 | Cinta hacia la izquierda (no se usa) |
| oCintaLenta | Bool | %Q21.6 | Velocidad baja (no se usa) |
| oStopperAbajo | Bool | %Q21.7 | Bajar el stopper |
| oRF_Escribir | Bool | %Q24.0 | RFID: orden de escribir |
| oRF_Leer | Bool | %Q24.1 | RFID: orden de leer |
| oRF_AntenaOff | Bool | %Q24.4 | RFID: apagar la antena |
| oRF_Dir | Word | %QW26 | RFID: dirección del tag (0) |
| oRF_DatosEscribir | Word | %QW28 | RFID: dato a escribir |

## Marcas de sistema y de ciclo (`Tabla de variables estándar`)

Activadas en las propiedades de la CPU. Solo se usa una:

| Nombre | Dirección | Uso |
| --- | --- | --- |
| Clock_1Hz | %M0.5 | Hace parpadear el piloto rojo |

## Señales internas (`DB_Senales`)

Es el mismo DB que en la estación manual, sin cambios. Lo único distinto es quién escribe `DatoEscribir`: antes lo calculaba la Estación (`DatoLeido + 2`) y ahora lo calcula Medida.

| Nombre | Tipo | Quién la escribe → quién la lee |
| --- | --- | --- |
| Emergencia | Bool | Modos → todos |
| CicloManual | Bool | Modos → Estación |
| CicloAuto | Bool | Modos → Estación |
| FinCiclo | Bool | Estación → Modos |
| Posicionar | Bool | Estación → Cinta |
| PaletPosicionado | Bool | Cinta → Estación |
| Evacuar | Bool | Estación → Cinta |
| PaletEvacuado | Bool | Cinta → Estación |
| Leer | Bool | Estación → RFID |
| Leido | Bool | RFID → Estación |
| Escribir | Bool | Estación → RFID |
| Escrito | Bool | RFID → Estación |
| ErrorRFID | Bool | RFID → Estación |
| CodigoError | Byte | RFID (código del lector) |
| DatoLeido | Word | RFID → (no se usa en Medida) |
| DatoEscribir | Word | **Medida** → RFID |
| Trabajar | Bool | Estación → Medida (la orden de medir) |
| TrabajoHecho | Bool | Medida → Estación |

## Variables de `FB_Medida` (Static)

| Nombre | Tipo | Para qué |
| --- | --- | --- |
| Etapa | Int | Etapa activa del GRAFCET |
| T_Estable | TON_TIME | 400 ms en la etapa 1 para que la medida sea estable |
| AlturaBG2 | Real | Altura medida por BG2 |
| AlturaBG3 | Real | Altura medida por BG3 |
| Dif | Real | AlturaBG3 − AlturaBG2 |
| PiezaOK | Bool | Resultado guardado: pieza bien |
| PiezaMal | Bool | Resultado guardado: pieza mal |
| Codigo | Int | Dato para el tag antes de pasarlo a Word |
