# Código fuente

Código de los bloques exportado desde TIA Portal V20 (*Generar fuente a partir de bloques*). Es el mismo código que hay dentro del proyecto de `tia/`, pero en texto, para poder leerlo en GitHub sin abrir TIA Portal.

| Archivo | Contenido | Respecto a la estación manual |
| --- | --- | --- |
| `FB_Modos.scl` | GRAFCET de Modos | Igual |
| `FB_Estacion.scl` | GRAFCET de Estación | Sin el cálculo `DatoLeido + 2` |
| `FB_Cinta.scl` | GRAFCET de Cinta | Igual |
| `FB_RFID.scl` | GRAFCET de RFID | Igual |
| `FB_Medida.scl` | GRAFCET de Medida | Nuevo |
| `DB_Senales.db` | DB global con las señales entre bloques | Igual |

Para volver a crear los bloques en otro proyecto: *Fuentes externas* → *Agregar nuevo archivo externo* → elegir el archivo → clic derecho → *Generar bloques a partir de la fuente*. Hacen falta las variables de [docs/senales.md](../docs/senales.md) y, para `FB_Medida`, las marcas de ciclo de la CPU (`Clock_1Hz`).
