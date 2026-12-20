# ola-k-asee
texto descriptivo
# Survivor — Entrega para el diseñador (19-12-2026)

Este documento reúne en un solo archivo los seis informes de la carpeta `entrega_diseñador`; su contenido es el mismo. Los datos crudos de las partidas están en la carpeta `datos`. Las referencias a archivos (`data/...`, `scripts/...`, `docs/...`) son rutas dentro del proyecto de desarrollo; los números de línea de la Biblia se refieren a `docs/renovacion/biblia/biblia.txt`.

## Resumen: lo que tiene que decidir diseño

Cada punto remite a la parte del documento donde está el detalle.

1. **110 nodos del árbol sin efecto** (Parte 2). Ninguno se puede programar con la Biblia actual. Para cada uno falta:
   - en 48, una cifra o la definición de un término;
   - en 27, la ficha de su variante de arma;
   - en 25, las reglas de una mecánica que el juego no tiene (derribado, armadura rota, marca quebradiza, domos, nidos…);
   - en 5, una decisión visual;
   - en 5, otros motivos: 3 son errores de código y 2 son contradicciones entre documentos.
2. **Las 7 variantes de arma** (Parte 3):
   - completar la ficha de 6 (Muñeco del Verdugo, Escopeta térmica, Bola de Fuego, Sombra Gemela, Látigo de Zarzas, Centella Errante);
   - decidir la migración de Carámbanos;
   - resolver las contradicciones de la Biblia sobre Bola de Fuego, Sombra Gemela y Muñeco del Verdugo;
   - decidir qué pasa con las armas antiguas, que hoy se pueden ofrecer sueltas.
3. **64 valores provisionales** (Parte 4), todos PENDIENTE DE DISEÑO: confirmar, cambiar o quitar cada uno. Hay que decidir también si se aplican los 9 topes de la Biblia (§12.5), que hoy no se aplican; por ejemplo, el crítico llega al 100 % y la Biblia lo limita al 60 %.
4. **Dificultad VI** (Parte 5). El piloto automático gana 1 de 24 partidas. Hay que decidir:
   - qué tasa de victoria se busca;
   - si hay un tope de daño por golpe;
   - qué tiempo para matar a un élite se quiere en las dificultades V y VI;
   - si la amenaza sube de golpe al abrir sector o poco a poco;
   - cuánta diferencia de vida entre héroes es intencionada.
5. **Arte** (Parte 6). 360 recursos siguen pareciendo fantasía medieval: los 5 héroes, la mayoría de iconos, criaturas, suelos y objetos. Para reemplazarlos sin inventar hace falta, por cada pieza, una descripción o referencia visual, el tamaño, la animación y la paleta. Hay que confirmar también quién compuso la música de la campaña.
6. **Progreso** (Parte 1): ≈90 % ponderado y 93,9 % de los nodos. Lo jugado por una persona está en 0 %.

## Índice

1. [Indicadores del proyecto](#parte-1)
2. [Los 110 nodos pendientes](#parte-2)
3. [Las 7 variantes de arma](#parte-3)
4. [Valores provisionales](#parte-4)
5. [Equilibrio en dificultad VI](#parte-5)
6. [Estado del arte](#parte-6)

---

<a id="parte-1"></a>

# Parte 1 · Indicadores del proyecto

*(archivo original: `INDICADORES_PROYECTO.md`)*

## Indicadores del proyecto: cómo se calcula el progreso (19-12-2026)

### 1. Corrección: el 96 % no salía de una fórmula

El 96 % que le di al dueño el 19-12 **no lo calculé con una fórmula fija**. Fue una estimación global.

**Cómo se llegó a esa cifra:**
- El 15-12 sí calculé una media ponderada por áreas, con pesos explícitos (sección 3), y salió **~47 %**.
- Después fui subiendo la cifra a medida que avanzaba el árbol: 86, 88, 90, 92, 94 y 96 %.
- No volví a medir las demás áreas con la misma regla.

Al recalcularla ahora, con datos que cualquiera puede comprobar, **sale entre un 90 % y un 94 %, según lo que se mida** (sección 2). El 96 % era **unos 2 a 6 puntos optimista**. La cifra que propongo usar es la ponderada, **≈90 %**.

### 2. Indicadores que se pueden comprobar

#### 2.1 Nodos del árbol con efecto: 1.690 de 1.800 = **93,9 %**

- **Fuente:** `docs/renovacion/TRAZABILIDAD_BIBLIA.csv`, generada por `herramientas/trazabilidad.py`.
- **Qué cuenta como «hecho»:** un nodo está hecho si `data/arboles.json` le da `perks`, `wmods` o `mods`, es decir, un efecto que el código aplica (`trazabilidad.py`, línea 47).
- **Comprobación:** contar las filas con `tipo` que empieza por `nodo` (nodo:estadistica, nodo:medio, nodo:mutacion, nodo:sinergia, nodo:notable/clave/firma) y `estado = hecho` de la matriz.
- **El generador dice 109 y son 110.** La consola de `herramientas/arbol_desde_biblia.py` muestra «con motor 1691 / sin motor 109», pero el recuento directo de la matriz y de `arboles.json` da 1.690 / 110. Es un fallo del contador de la consola; los datos no cambian.
- **Qué NO significa «hecho»:**
  - Algunos nodos usan valores provisionales nuestros (`data/provisional_arbol.json`, 64 entradas pendientes de diseño).
  - El equilibrio del árbol no está validado por una persona.

#### 2.2 Elementos de la Biblia con implementación: 1.826 de 1.936 filas = **94,3 %**

La matriz tiene una fila por cada elemento de diseño de la Biblia.

| Tipo | Filas | Con implementación | Qué dice el estado de la matriz | Qué queda abierto |
|---|---|---|---|---|
| Nodo | 1.800 | 1.690 | «hecho» | 110 sin efecto, que necesitan diseño |
| Arma | 25 | 25 | «hecho» (versión de la Biblia en `data/armas.json`) | 6 variantes sin ficha (ver VARIANTES_ARMAS.md) |
| Pasiva | 19 | 19 | «hecho» | — |
| Fusión | 6 | 6 | «fusión con comportamiento combinado de la Biblia» | — |
| Enemigo | 53 | 53 | «comportamiento de la Biblia» | — |
| Jefe | 16 | 16 | fases, ventana y rotación de la Biblia | algunas partes destruibles; la Biblia no las detalla |
| Misión | 8 | 8 | «jefes y objetivos principales; falta: nada (revisar duración)» | duración por revisar (la Biblia pide de 18 a 30 min) |
| Compañero | 9 | 9 | «acompaña y dispara (cifras DEFECTO TÉCNICO)» | las cifras de los compañeros son nuestras, no de la Biblia |
| **Total** | **1.936** | **1.826** | | |

- **Criterio:** una fila cuenta como implementada cuando el juego tiene datos, código y prueba automática para ese elemento. Cuenta aunque use cifras marcadas como DEFECTO TÉCNICO.
- **Qué deja fuera:** la matriz **no tiene filas** para la Dificultad (§12), el Simulador (§13) ni el arte y la interfaz (§14). Por eso este 94,3 % deja fuera partes del documento.

#### 2.3 Media ponderada por áreas (los pesos del 15-12, sin cambiar): **≈90 %**

| Área | Peso | % hoy | Puntos | De dónde sale el % |
|---|---|---|---|---|
| Nodos del árbol | 30 | 93,9 | 28,2 | sección 2.1 (medido) |
| Armas, evoluciones y fusiones | 20 | 100 | 20,0 | matriz: 25/25 armas y 6/6 fusiones. En `docs/renovacion/biblia/` las reglas pendientes (`reglas_pendientes*.csv`) están vacías (medido). No incluye las 6 variantes sin ficha: la Biblia no las define. |
| Pasivas | 5 | 100 | 5,0 | matriz, 19/19 (medido) |
| Campaña y misiones | 10 | 100 | 10,0 | matriz, 8/8. La duración está por revisar (medido, con esa salvedad). |
| Compañeros | 3 | 100 | 3,0 | matriz, 9/9, con cifras DEFECTO TÉCNICO (medido) |
| Enemigos | 7 | 100 | 7,0 | matriz, 53/53 (medido) |
| Jefes | 10 | 100 | 10,0 | matriz, 16/16 (medido) |
| Dificultad y maestría (§12) | 5 | 50 | 2,5 | **estimado**: ver abajo |
| Simulador (§13) | 5 | 60 | 3,0 | **estimado**: ver abajo |
| Arte e interfaz (§14) | 5 | 35 | 1,8 | **estimado**: ver abajo |
| **Total** | **100** | | **≈90,4** | |

**Justificación de las tres áreas estimadas.** No tienen filas en la matriz, así que su % es juicio mío.

- **§12, Dificultad y maestría: 50 %.**
  - Hecho:
    - la curva de maestría 1–100, que coincide con la fórmula de §12.1 (`scripts/meta/maestria_biblia.gd`, comprobado en AUDITORIA_94_VALORES.md);
    - el acceso a Pesadilla VI (§12.2, `Perfil.faltas_vi`).
  - No hecho:
    - los 9 topes de acumulación de §12.5; por ejemplo, el crítico llega a 100 % en lugar de 60 % (`data/estadisticas.json`);
    - los objetivos de equilibrio de §12.4: en dificultad III, 6 de 15 están fuera de rango.
  - No verificado: si cada dificultad tiene los cambios de juego de §12.3.
- **§13, Simulador: 60 %.**
  - Hecho: el modo existe y la estación de fusión se cierra sola a los 3 s (bitácora, 16-12).
  - No hecho: el piloto automático no apunta las 6 armas manuales; la Biblia pide un «modelo de intención».
  - No verificado: si los modos Rápido, Aleatorio, Reflejo y Pesadilla son compatibles con las armas manuales.
- **§14, Arte e interfaz: 35 %.**
  - Hecho: el mapa estelar, la colección con comparador, la escala de interfaz del 80 al 120 % y la paleta militar.
  - No hecho: los 5 héroes, 119 iconos, 86 criaturas, 73 suelos y 37 objetos siguen viéndose de fantasía medieval (ESTADO_ARTE.md).

### 3. Relación entre los porcentajes

- **93,9 %** mide solo el árbol (1.690 de 1.800).
- **94,3 %** mide todos los elementos de la Biblia que tienen fila en la matriz.
- **≈90 %** es la media ponderada del documento completo. Baja respecto a los otros dos porque incluye arte, simulador y dificultad, las áreas menos avanzadas.
- **Los 110 nodos pesan poco en la media.** Equivalen a unos 1,8 puntos: 110/1.800 × 30. Terminarlos, una vez el diseñador los defina, llevaría la media a ~92 %.
- **El arte pesa más de lo que parece.** Es lo que más se ve y está al 35 %.

### 4. Lo que NINGUNO de estos indicadores mide

- **Pruebas jugadas por una persona: 0 %.** Todo lo «hecho» está comprobado con pruebas automáticas (430 en la batería) y con el piloto automático, no con partidas humanas.
- **Calidad y diversión.** Que un nodo tenga efecto no quiere decir que esté bien equilibrado ni que sea divertido.
- **Los valores provisionales.** Las 64 entradas de `data/provisional_arbol.json` cuentan como implementadas, pero son PENDIENTE DE DISEÑO.
- **Lo que la Biblia no define.** Los 110 nodos y las 6 variantes no se pueden terminar sin el diseñador.
- **El Prompt 02** (editor Patch Studio, árbol no lineal, cambios de campaña, audio, experiencia): **0 %**. No ha empezado, por orden del dueño.

### 5. Cómo reproducir los números

```powershell
cd H:\wt\dev
$c = Import-Csv docs\renovacion\TRAZABILIDAD_BIBLIA.csv -Delimiter ';'
$c.Count                                                          # 1936
($c | ? { $_.tipo -like 'nodo*' -and $_.estado -eq 'hecho' }).Count  # 1690
($c | ? { $_.tipo -like 'nodo*' -and $_.estado -ne 'hecho' }).Count  # 110
$c | group tipo | select Count, Name
```

Para regenerar la matriz desde los datos del juego: `python -I -X utf8 herramientas/trazabilidad.py`.

---

<a id="parte-2"></a>

# Parte 2 · Los 110 nodos pendientes

*(archivo original: `INCIDENCIAS_BIBLIA.md`)*

## Incidencias de la Biblia: los 110 nodos pendientes

Documento para el diseñador. Rama `disenador-b` (desde desarrollo adc1171). **Solo documentación**: no se ha cambiado ningún efecto, valor, conexión ni posición del árbol.

Fuentes, todas en el repositorio:

- `docs/renovacion/biblia/biblia.txt` es el texto literal de la Biblia. Se cita con su número de línea.
- `docs/renovacion/biblia/nodos.json` recoge los 1.800 nodos estructurados.
- `data/arboles.json` es el árbol del juego (1.800 nodos más 5 raíces). Un nodo **sin motor** no tiene `perks`, `wmods` ni `mods`.
- `docs/auditoria_prompt01/catalogo_incidencias.json` (Prompt 01, fase 2) aporta la clasificación, el estado, el dato que falta y la dependencia de cada nodo.

Cómo se aplica un nodo: `Perfil.bonos()` (`scripts/meta/perfil.gd:247-262`) junta `mods`, `perks` y `wmods` de los nodos aprendidos; la partida los recibe en `scripts/partida/partida.gd:120`; los `wmods` los aplica `Arma.refrescar()` (`scripts/armas/arma.gd:47`) y los `perks`, `scripts/partida/perks.gd` y `scripts/partida/perks_heroe/<héroe>.gd`. Un nodo sin motor **se puede aprender y cuesta puntos, pero no hace nada**; el menú del árbol avisa con «Este efecto todavía no está programado.» (`scripts/interfaz/menu/arbol.gd:393`). Los datos de cada nodo los genera `herramientas/arbol_desde_biblia.py` a partir de `herramientas/arbol_heroes/<héroe>.py` (tablas `PERKS_NODO`, `SINERGIA_W`, `MUTACIONES`).

### Totales

**110 nodos**, cada uno con su propia sección más abajo. No se agrupa ninguno.

| Héroe | Nodos |
|---|---|
| Kaela | 34 |
| Vesna | 28 |
| Ignar | 26 |
| Morvan | 14 |
| Sylva | 8 |
| **Total** | **110** |

| Posición | Tipo de nodo | Nodos |
|---|---|---|
| N05 | Medio 7 | 7 |
| N06 | Medio 14 | 14 |
| N07 | Mutación de arma 16 | 16 |
| N08 | Sinergia 42 | 42 |
| N09 | Clave 6, Firma 5, Notable 20 | 31 |
| **Total** | | **110** |

| Clasificación | Nodos |
|---|---|
| cifra/terminología incompleta | 48 |
| variante sin ficha | 27 |
| mecánica inexistente | 25 |
| otra | 5 |
| visual/decisión de diseño | 5 |

| Estado | Nodos |
|---|---|
| requiere diseño | 105 |
| bug de código | 3 |
| contradicción entre documentos | 2 |

| Héroe | cifra/terminología incompleta | variante sin ficha | mecánica inexistente | otra | visual/decisión de diseño |
|---|---|---|---|---|---|
| Kaela | 14 | 4 | 16 | 0 | 0 |
| Vesna | 18 | 3 | 5 | 2 | 0 |
| Ignar | 12 | 7 | 4 | 1 | 2 |
| Morvan | 2 | 10 | 0 | 2 | 0 |
| Sylva | 2 | 3 | 0 | 0 | 3 |

La clase «otra» agrupa 5 nodos: 3 bugs de código (`MOR-ENJ-M02-N06`, `MOR-PLA-M04-N05`, `VES-EGI-M11-N05`) y 2 contradicciones entre documentos (`IGN-ART-M11-N09`, `VES-RED-M05-N06`). Cada sección lo explica.

### Índice (ID → clase → dato que falta)

| # | ID | Héroe | Pos. | Clase | Estado | Dato que falta |
|---|---|---|---|---|---|---|
| 1 | [`KAE-COL-M01-N08`](#kae-col-m01-n08) | Kaela | N08 | variante sin ficha | requiere diseño | Ficha de la transformación y cómo se obtiene. |
| 2 | [`KAE-COL-M02-N08`](#kae-col-m02-n08) | Kaela | N08 | cifra/terminología incompleta | requiere diseño | Parámetro acelerado (vuelo, giro o ritmo) y cuánto. |
| 3 | [`KAE-COL-M03-N06`](#kae-col-m03-n06) | Kaela | N06 | cifra/terminología incompleta | requiere diseño | Qué velocidad (movimiento o ataque) y duración. |
| 4 | [`KAE-COL-M04-N08`](#kae-col-m04-n08) | Kaela | N08 | cifra/terminología incompleta | requiere diseño | Efecto y duración de la marca de combo. |
| 5 | [`KAE-COL-M09-N08`](#kae-col-m09-n08) | Kaela | N08 | mecánica inexistente | requiere diseño | Cuándo pasa y cuánto dura el derribo. |
| 6 | [`KAE-COL-M11-N07`](#kae-col-m11-n07) | Kaela | N07 | variante sin ficha | requiere diseño | Ficha de la técnica y dónde vive (Proyector o Precisión/Acecho). |
| 7 | [`KAE-COL-M11-N08`](#kae-col-m11-n08) | Kaela | N08 | variante sin ficha | requiere diseño | Depende de KAE-COL-M11-N07. |
| 8 | [`KAE-COL-M11-N09`](#kae-col-m11-n09) | Kaela | N09 | variante sin ficha | requiere diseño | Depende de KAE-COL-M11-N07. |
| 9 | [`KAE-DEM-M02-N07`](#kae-dem-m02-n07) | Kaela | N07 | mecánica inexistente | requiere diseño | Qué estructuras y qué daño activa una mina. |
| 10 | [`KAE-DEM-M03-N09`](#kae-dem-m03-n09) | Kaela | N09 | mecánica inexistente | requiere diseño | Definir punto débil e interrupción de élites. |
| 11 | [`KAE-DEM-M04-N07`](#kae-dem-m04-n07) | Kaela | N07 | mecánica inexistente | requiere diseño | Qué es un dispositivo enemigo y qué hace la interrupción. |
| 12 | [`KAE-DEM-M04-N08`](#kae-dem-m04-n08) | Kaela | N08 | mecánica inexistente | requiere diseño | Depende de KAE-DEM-M04-N07. |
| 13 | [`KAE-DEM-M04-N09`](#kae-dem-m04-n09) | Kaela | N09 | mecánica inexistente | requiere diseño | Qué es interrumpir un jefe y qué abre. |
| 14 | [`KAE-DEM-M05-N07`](#kae-dem-m05-n07) | Kaela | N07 | mecánica inexistente | requiere diseño | Condición de choque con pared. |
| 15 | [`KAE-DEM-M05-N08`](#kae-dem-m05-n08) | Kaela | N08 | mecánica inexistente | requiere diseño | Depende de N07; regla de rebote en el disco. |
| 16 | [`KAE-DEM-M05-N09`](#kae-dem-m05-n09) | Kaela | N09 | cifra/terminología incompleta | requiere diseño | Cuándo un enemigo tiene la armadura rota. |
| 17 | [`KAE-DEM-M06-N08`](#kae-dem-m06-n08) | Kaela | N08 | mecánica inexistente | requiere diseño | Qué es revelar y a qué distancia activa la nube. |
| 18 | [`KAE-DEM-M07-N09`](#kae-dem-m07-n09) | Kaela | N09 | mecánica inexistente | requiere diseño | Qué es la grieta secundaria y qué hace. |
| 19 | [`KAE-DEM-M08-N09`](#kae-dem-m08-n09) | Kaela | N09 | mecánica inexistente | requiere diseño | Definir punto débil e interrupción. |
| 20 | [`KAE-DEM-M09-N08`](#kae-dem-m09-n08) | Kaela | N08 | cifra/terminología incompleta | requiere diseño | Qué hace el enlace (¿la púa detona la mina?) y su alcance. |
| 21 | [`KAE-DEM-M12-N09`](#kae-dem-m12-n09) | Kaela | N09 | cifra/terminología incompleta | requiere diseño | Tiempos de los dos anillos, fuerza y daño. |
| 22 | [`KAE-VAN-M02-N05`](#kae-van-m02-n05) | Kaela | N05 | cifra/terminología incompleta | requiere diseño | Si «barrera» es la guardia o la pared de KAE-VAN-M02-N09. |
| 23 | [`KAE-VAN-M02-N09`](#kae-van-m02-n09) | Kaela | N09 | mecánica inexistente | requiere diseño | Largo y posición de la pared; qué es «aliado cercano». |
| 24 | [`KAE-VAN-M04-N06`](#kae-van-m04-n06) | Kaela | N06 | cifra/terminología incompleta | requiere diseño | Vida de la barrera y qué la daña. |
| 25 | [`KAE-VAN-M05-N08`](#kae-van-m05-n08) | Kaela | N08 | mecánica inexistente | requiere diseño | Qué es el anillo y qué ralentiza a la embestida. |
| 26 | [`KAE-VAN-M06-N08`](#kae-van-m06-n08) | Kaela | N08 | mecánica inexistente | requiere diseño | Ventana de bloqueo perfecto y carga de púas. |
| 27 | [`KAE-VAN-M07-N06`](#kae-van-m07-n06) | Kaela | N06 | cifra/terminología incompleta | requiere diseño | De qué marca se alarga la duración. |
| 28 | [`KAE-VAN-M07-N08`](#kae-van-m07-n08) | Kaela | N08 | cifra/terminología incompleta | requiere diseño | Qué enlace cruzan los pulsos. |
| 29 | [`KAE-VAN-M08-N05`](#kae-van-m08-n05) | Kaela | N05 | mecánica inexistente | requiere diseño | Si existen botiquines y cómo aparecen. |
| 30 | [`KAE-VAN-M08-N07`](#kae-van-m08-n07) | Kaela | N07 | cifra/terminología incompleta | requiere diseño | Distancia de anclaje y radio que protege. |
| 31 | [`KAE-VAN-M08-N08`](#kae-van-m08-n08) | Kaela | N08 | cifra/terminología incompleta | requiere diseño | Qué protección se comparte y a qué distancia. |
| 32 | [`KAE-VAN-M08-N09`](#kae-van-m08-n09) | Kaela | N09 | cifra/terminología incompleta | requiere diseño | Definir ambos. |
| 33 | [`KAE-VAN-M11-N09`](#kae-van-m11-n09) | Kaela | N09 | mecánica inexistente | requiere diseño | Definir ambos. |
| 34 | [`KAE-VAN-M12-N06`](#kae-van-m12-n06) | Kaela | N06 | cifra/terminología incompleta | requiere diseño | Qué ataques enemigos son explosiones. |
| 35 | [`IGN-ART-M01-N08`](#ign-art-m01-n08) | Ignar | N08 | cifra/terminología incompleta | requiere diseño | Qué es «objetivo designado», qué marca recibe y su duración. |
| 36 | [`IGN-ART-M02-N09`](#ign-art-m02-n09) | Ignar | N09 | mecánica inexistente | requiere diseño | Cómo genera enemigos un nido y qué es «interrumpir su generación». |
| 37 | [`IGN-ART-M06-N09`](#ign-art-m06-n09) | Ignar | N09 | cifra/terminología incompleta | requiere diseño | Número de pulsos y ventana que forman una «ráfaga completa». |
| 38 | [`IGN-ART-M07-N08`](#ign-art-m07-n08) | Ignar | N08 | cifra/terminología incompleta | requiere diseño | Qué son los impactos laterales y cuántos atrae el marcador. |
| 39 | [`IGN-ART-M08-N09`](#ign-art-m08-n09) | Ignar | N09 | mecánica inexistente | requiere diseño | Condición exacta de «contra pared» (distancia o colisión durante el empuje). |
| 40 | [`IGN-ART-M09-N06`](#ign-art-m09-n06) | Ignar | N06 | cifra/terminología incompleta | requiere diseño | Qué parámetro mejora «+4 % precisión de impactos». |
| 41 | [`IGN-ART-M11-N07`](#ign-art-m11-n07) | Ignar | N07 | mecánica inexistente | requiere diseño | Qué estructuras cuentan y a qué distancia está «sobre». |
| 42 | [`IGN-ART-M11-N09`](#ign-art-m11-n09) | Ignar | N09 | otra | contradicción entre documentos | Qué es «recuperar una carga» en un arma de calor; depende de IGN-ART-M11-N07. |
| 43 | [`IGN-ART-M12-N09`](#ign-art-m12-n09) | Ignar | N09 | cifra/terminología incompleta | requiere diseño | Daño, radio y forma de la salva; qué botón la lanza (la secundaria ya es División). |
| 44 | [`IGN-FUS-M01-N08`](#ign-fus-m01-n08) | Ignar | N08 | cifra/terminología incompleta | requiere diseño | Qué es el salto de pulso y qué marca comparten pulso y cadena. |
| 45 | [`IGN-FUS-M02-N09`](#ign-fus-m02-n09) | Ignar | N09 | cifra/terminología incompleta | requiere diseño | Efecto y duración de la «marca distinta» de cada elemento. |
| 46 | [`IGN-FUS-M08-N09`](#ign-fus-m08-n09) | Ignar | N09 | cifra/terminología incompleta | requiere diseño | Ventana de tiempo, qué se dispara y qué explosión se evita. |
| 47 | [`IGN-FUS-M09-N09`](#ign-fus-m09-n09) | Ignar | N09 | cifra/terminología incompleta | requiere diseño | Qué es 1 % de recurso en cada arma y cuál es «el más bajo». |
| 48 | [`IGN-FUS-M12-N09`](#ign-fus-m12-n09) | Ignar | N09 | cifra/terminología incompleta | requiere diseño | Qué habilidad lo crea, duración, daño y duración de cada fase. |
| 49 | [`IGN-INC-M03-N06`](#ign-inc-m03-n06) | Ignar | N06 | cifra/terminología incompleta | requiere diseño | Qué brasas alarga (los Orbes no tienen duración). |
| 50 | [`IGN-INC-M05-N08`](#ign-inc-m05-n08) | Ignar | N08 | cifra/terminología incompleta | requiere diseño | Daño, radio de órbita y qué es la brasa (¿un orbe temporal?). |
| 51 | [`IGN-INC-M07-N07`](#ign-inc-m07-n07) | Ignar | N07 | variante sin ficha | requiere diseño | Ficha de la variante y cómo se selecciona. |
| 52 | [`IGN-INC-M07-N08`](#ign-inc-m07-n08) | Ignar | N08 | variante sin ficha | requiere diseño | La ficha de la variante térmica. |
| 53 | [`IGN-INC-M07-N09`](#ign-inc-m07-n09) | Ignar | N09 | variante sin ficha | requiere diseño | La ficha de la variante térmica. |
| 54 | [`IGN-INC-M08-N08`](#ign-inc-m08-n08) | Ignar | N08 | mecánica inexistente | requiere diseño | Qué nube de fuego queda, su duración y radio. |
| 55 | [`IGN-INC-M09-N08`](#ign-inc-m09-n08) | Ignar | N08 | visual/decisión de diseño | requiere diseño | Confirmar si es solo arte (brillo) o si hay minas ocultas. |
| 56 | [`IGN-INC-M11-N08`](#ign-inc-m11-n08) | Ignar | N08 | visual/decisión de diseño | requiere diseño | Confirmar que es arte y qué son «las minas del cráter». |
| 57 | [`IGN-INC-M12-N06`](#ign-inc-m12-n06) | Ignar | N06 | variante sin ficha | requiere diseño | «Área térmica» depende de la variante. |
| 58 | [`IGN-INC-M12-N07`](#ign-inc-m12-n07) | Ignar | N07 | variante sin ficha | requiere diseño | Ficha de la variante y su selección. |
| 59 | [`IGN-INC-M12-N08`](#ign-inc-m12-n08) | Ignar | N08 | variante sin ficha | requiere diseño | Depende de IGN-INC-M12-N07. |
| 60 | [`IGN-INC-M12-N09`](#ign-inc-m12-n09) | Ignar | N09 | variante sin ficha | requiere diseño | Radio y duración de los círculos; depende de la variante. |
| 61 | [`VES-EGI-M02-N09`](#ves-egi-m02-n09) | Vesna | N09 | cifra/terminología incompleta | requiere diseño | Qué es «dentro de la cúpula». |
| 62 | [`VES-EGI-M03-N07`](#ves-egi-m03-n07) | Vesna | N07 | cifra/terminología incompleta | requiere diseño | Distancia de anclaje y regla de desvío. |
| 63 | [`VES-EGI-M03-N08`](#ves-egi-m03-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Quién recibe el 5 % de escudo; depende de N07. |
| 64 | [`VES-EGI-M03-N09`](#ves-egi-m03-n09) | Vesna | N09 | cifra/terminología incompleta | requiere diseño | Depende de VES-EGI-M03-N07. |
| 65 | [`VES-EGI-M08-N08`](#ves-egi-m08-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Si ese paso cuenta y si el 0,5 % es escudo. |
| 66 | [`VES-EGI-M08-N09`](#ves-egi-m08-n09) | Vesna | N09 | mecánica inexistente | requiere diseño | Qué estados del héroe son menores. |
| 67 | [`VES-EGI-M09-N08`](#ves-egi-m09-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Forma y efecto del enlace. |
| 68 | [`VES-EGI-M11-N05`](#ves-egi-m11-n05) | Vesna | N05 | otra | bug de código | La misma decisión que MOR-ENJ-M02-N06. |
| 69 | [`VES-EGI-M11-N08`](#ves-egi-m11-n08) | Vesna | N08 | mecánica inexistente | requiere diseño | A quién sigue y a qué distancia. |
| 70 | [`VES-EGI-M12-N07`](#ves-egi-m12-n07) | Vesna | N07 | cifra/terminología incompleta | requiere diseño | Qué objetivo y qué protege (radio 160 y 3 s sí están). |
| 71 | [`VES-EGI-M12-N08`](#ves-egi-m12-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Depende de VES-EGI-M12-N07 y de que el ancla sea barrera. |
| 72 | [`VES-EST-M06-N09`](#ves-est-m06-n09) | Vesna | N09 | cifra/terminología incompleta | requiere diseño | Si el rastro es un objeto (forma y duración). |
| 73 | [`VES-EST-M07-N08`](#ves-est-m07-n08) | Vesna | N08 | mecánica inexistente | requiere diseño | Qué es «mantenerse en el borde del campo». |
| 74 | [`VES-EST-M08-N08`](#ves-est-m08-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Tras qué y si cuentan los ralentizados. |
| 75 | [`VES-EST-M09-N08`](#ves-est-m09-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Conexión, ancho y ralentización del corredor. |
| 76 | [`VES-EST-M10-N05`](#ves-est-m10-n05) | Vesna | N05 | cifra/terminología incompleta | requiere diseño | Qué mejora (¿la ventana de carga perfecta?). |
| 77 | [`VES-EST-M12-N08`](#ves-est-m12-n08) | Vesna | N08 | mecánica inexistente | requiere diseño | Efecto de la marca quebradiza. |
| 78 | [`VES-EST-M12-N09`](#ves-est-m12-n09) | Vesna | N09 | cifra/terminología incompleta | requiere diseño | Ralentización, daño y tiempo de cada pulso. |
| 79 | [`VES-RED-M02-N05`](#ves-red-m02-n05) | Vesna | N05 | cifra/terminología incompleta | requiere diseño | Qué duración alarga. |
| 80 | [`VES-RED-M04-N08`](#ves-red-m04-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Si el arco inicia una cadena y con qué daño. |
| 81 | [`VES-RED-M05-N06`](#ves-red-m05-n06) | Vesna | N06 | otra | contradicción entre documentos | Si el Bumerán tiene rebotes. |
| 82 | [`VES-RED-M05-N09`](#ves-red-m05-n09) | Vesna | N09 | cifra/terminología incompleta | requiere diseño | De qué arma es el recurso. |
| 83 | [`VES-RED-M06-N08`](#ves-red-m06-n08) | Vesna | N08 | mecánica inexistente | requiere diseño | Cómo se usa la línea como conductor. |
| 84 | [`VES-RED-M07-N06`](#ves-red-m07-n06) | Vesna | N06 | cifra/terminología incompleta | requiere diseño | Alcance del enlace. |
| 85 | [`VES-RED-M11-N08`](#ves-red-m11-n08) | Vesna | N08 | cifra/terminología incompleta | requiere diseño | Quién es el conductor y de qué salto se habla. |
| 86 | [`VES-RED-M12-N06`](#ves-red-m12-n06) | Vesna | N06 | variante sin ficha | requiere diseño | «Saltos de red» depende de la variante. |
| 87 | [`VES-RED-M12-N07`](#ves-red-m12-n07) | Vesna | N07 | variante sin ficha | requiere diseño | Ficha de la variante. |
| 88 | [`VES-RED-M12-N08`](#ves-red-m12-n08) | Vesna | N08 | variante sin ficha | requiere diseño | Depende de VES-RED-M12-N07. |
| 89 | [`MOR-ENJ-M02-N06`](#mor-enj-m02-n06) | Morvan | N06 | otra | bug de código | Si «tiempo de vida» es la duración de 7 s del Enjambre. |
| 90 | [`MOR-ENJ-M06-N07`](#mor-enj-m06-n07) | Morvan | N07 | variante sin ficha | requiere diseño | Cómo se elige y activa la variante. |
| 91 | [`MOR-ENJ-M06-N08`](#mor-enj-m06-n08) | Morvan | N08 | variante sin ficha | requiere diseño | Depende de MOR-ENJ-M06-N07. |
| 92 | [`MOR-ENJ-M06-N09`](#mor-enj-m06-n09) | Morvan | N09 | variante sin ficha | requiere diseño | Depende de MOR-ENJ-M06-N07. |
| 93 | [`MOR-PLA-M03-N06`](#mor-pla-m03-n06) | Morvan | N06 | variante sin ficha | requiere diseño | «Control cuerpo a cuerpo» y la ficha del Látigo. |
| 94 | [`MOR-PLA-M03-N07`](#mor-pla-m03-n07) | Morvan | N07 | variante sin ficha | requiere diseño | Ficha de la técnica. |
| 95 | [`MOR-PLA-M03-N09`](#mor-pla-m03-n09) | Morvan | N09 | variante sin ficha | requiere diseño | Depende de MOR-PLA-M03-N07. |
| 96 | [`MOR-PLA-M04-N05`](#mor-pla-m04-n05) | Morvan | N05 | otra | bug de código | La misma decisión que MOR-ENJ-M02-N06. |
| 97 | [`MOR-PLA-M09-N06`](#mor-pla-m09-n06) | Morvan | N06 | variante sin ficha | requiere diseño | «Duración de marca» depende de la técnica. |
| 98 | [`MOR-PLA-M09-N07`](#mor-pla-m09-n07) | Morvan | N07 | variante sin ficha | requiere diseño | Ficha de la técnica. |
| 99 | [`MOR-PLA-M09-N08`](#mor-pla-m09-n08) | Morvan | N08 | variante sin ficha | requiere diseño | Depende de MOR-PLA-M09-N07. |
| 100 | [`MOR-PLA-M09-N09`](#mor-pla-m09-n09) | Morvan | N09 | variante sin ficha | requiere diseño | Depende de MOR-PLA-M09-N07. |
| 101 | [`MOR-SAC-M04-N06`](#mor-sac-m04-n06) | Morvan | N06 | cifra/terminología incompleta | requiere diseño | De qué curación se habla. |
| 102 | [`MOR-SAC-M11-N08`](#mor-sac-m11-n08) | Morvan | N08 | cifra/terminología incompleta | requiere diseño | Qué bonus recibe el Lobo y qué es «primer». |
| 103 | [`SYL-ACE-M01-N08`](#syl-ace-m01-n08) | Sylva | N08 | visual/decisión de diseño | requiere diseño | Confirmar que es trabajo de arte. |
| 104 | [`SYL-ACE-M09-N07`](#syl-ace-m09-n07) | Sylva | N07 | visual/decisión de diseño | requiere diseño | Confirmar que es arte o qué hacen los enemigos al verlo. |
| 105 | [`SYL-HOS-M02-N05`](#syl-hos-m02-n05) | Sylva | N05 | cifra/terminología incompleta | requiere diseño | Si cambiar de arma tarda y cuánto. |
| 106 | [`SYL-HOS-M08-N08`](#syl-hos-m08-n08) | Sylva | N08 | visual/decisión de diseño | requiere diseño | Si las minas lejanas deben verse en la oscuridad. |
| 107 | [`SYL-PRE-M09-N08`](#syl-pre-m09-n08) | Sylva | N08 | cifra/terminología incompleta | requiere diseño | Qué cambia en el siguiente tiro. |
| 108 | [`SYL-PRE-M10-N07`](#syl-pre-m10-n07) | Sylva | N07 | variante sin ficha | requiere diseño | Ficha de la técnica. |
| 109 | [`SYL-PRE-M10-N08`](#syl-pre-m10-n08) | Sylva | N08 | variante sin ficha | requiere diseño | Depende de SYL-PRE-M10-N07. |
| 110 | [`SYL-PRE-M10-N09`](#syl-pre-m10-n09) | Sylva | N09 | variante sin ficha | requiere diseño | Depende de SYL-PRE-M10-N07; «ventana breve» sin cifra. |

### Fichas (una por nodo)

<a id="kae-col-m01-n08"></a>
#### 1. `KAE-COL-M01-N08` · Sinergia: Primer corte

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M01 · Primer corte |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 809):

> KAE-COL-M01-N08 | Sinergia: Primer corte | Sinergia | 2 | Si tienes Látigo/Zarza heredado, la apertura marca al objetivo para el siguiente latigazo. | M01-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 3107) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_latigo (arma antigua independiente).
- Lo que no existe: Látigo como transformación de Tajo.
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M01-N01` (mod `dmg_cuerpo`); `KAE-COL-M01-N02` (mod `dmg_cuerpo`); `KAE-COL-M01-N03` (mod `attack_speed_pct`); `KAE-COL-M01-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M01-N05` (perk `primer_golpe`); `KAE-COL-M01-N06` (perk `kae_crit_cerca`); `KAE-COL-M01-N07` (perk `kae_apertura`); `KAE-COL-M01-N09` (perk `kae_apertura_baja`); `KAE-COL-M01-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la transformación y cómo se obtiene.

**Dependencia que necesita.** nodo `KAE-COL-M01-N07` Mutación: Tajo Amplio / Primer corte (con motor); arma equipada: Látigo/Zarza heredado. Sistema afectado: Látigo de Zarzas heredado (transformación de Tajo Amplio).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 3107), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`); `wpn_latigo` (Látigo de Zarzas; `data/armas.json` l. 442; patrón `scripts/armas/patrones/latigo.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M01-N07` Mutación: Tajo Amplio / Primer corte (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M01-N07` Mutación: Tajo Amplio / Primer corte (con motor); `KAE-COL-M01-N09` Notable: Primer corte (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-COL-M01-N09` Notable: Primer corte (con motor).

<a id="kae-col-m02-n08"></a>
#### 2. `KAE-COL-M02-N08` · Sinergia: Cadencia carmesí

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M02 · Cadencia carmesí |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 819):

> KAE-COL-M02-N08 | Sinergia: Cadencia carmesí | Sinergia | 2 | Si tienes Tajo, cada tercer corte acelera el Disco 0,4 s. | M02-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 3350) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Disco de Plasma.
- Lo que no existe: Qué «acelera».
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M02-N01` (mod `dmg_cuerpo`); `KAE-COL-M02-N02` (mod `dmg_cuerpo`); `KAE-COL-M02-N03` (mod `attack_speed_pct`); `KAE-COL-M02-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M02-N05` (wmod `cuerpo.cooldown`); `KAE-COL-M02-N06` (wmod `wpn_sierra.duration`); `KAE-COL-M02-N07` (wmod `wpn_sierra.pulso_giro`); `KAE-COL-M02-N09` (perk `kae_sangrado_racha`); `KAE-COL-M02-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Parámetro acelerado (vuelo, giro o ritmo) y cuánto.

**Dependencia que necesita.** nodo `KAE-COL-M02-N07` Mutación: Disco de Plasma / Cadencia carmesí (con motor); arma equipada: Tajo. Sistema afectado: Tajo Amplio + Disco de Plasma.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 3350), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`); `wpn_sierra` (Disco de Plasma; `data/armas.json` l. 608; patrón `scripts/armas/patrones/sierra.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): wmod temporal sobre el parámetro que se indique.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M02-N07` Mutación: Disco de Plasma / Cadencia carmesí (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M02-N07` Mutación: Disco de Plasma / Cadencia carmesí (con motor); `KAE-COL-M02-N09` Notable: Cadencia carmesí (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-COL-M02-N09` Notable: Cadencia carmesí (con motor).

<a id="kae-col-m03-n06"></a>
#### 3. `KAE-COL-M03-N06` · Maestría: Sed de combate

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M03 · Sed de combate |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 827):

> KAE-COL-M03-N06 | Maestría: Sed de combate | Medio | 2 | +4 % velocidad tras una baja melee | M03-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 3540) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Bajas cuerpo a cuerpo.
- Lo que no existe: «Velocidad tras una baja melee».
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M03-N01` (mod `dmg_cuerpo`); `KAE-COL-M03-N02` (mod `dmg_cuerpo`); `KAE-COL-M03-N03` (mod `attack_speed_pct`); `KAE-COL-M03-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M03-N05` (perk `kae_dano_cond`); `KAE-COL-M03-N07` (perk `kae_giro_corte`); `KAE-COL-M03-N08` (perk `sinergia_dano`); `KAE-COL-M03-N09` (perk `kae_bajas_melee_cura`); `KAE-COL-M03-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué velocidad (movimiento o ataque) y duración.

**Dependencia que necesita.** nodo `KAE-COL-M03-N05` Técnica: Sed de combate (con motor). Sistema afectado: Héroe (cuerpo a cuerpo).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 3540), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Bono temporal en la hoja del héroe.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M03-N05` Técnica: Sed de combate (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M03-N05` Técnica: Sed de combate (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-col-m04-n08"></a>
#### 4. `KAE-COL-M04-N08` · Sinergia: Danza de acero

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M04 · Danza de acero |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 839):

> KAE-COL-M04-N08 | Sinergia: Danza de acero | Sinergia | 2 | Si tienes Tajo, su retorno activa una marca de combo. | M04-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 3832) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Retorno del Tajo.
- Lo que no existe: «Marca de combo».
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M04-N01` (mod `dmg_cuerpo`); `KAE-COL-M04-N02` (mod `dmg_cuerpo`); `KAE-COL-M04-N03` (mod `attack_speed_pct`); `KAE-COL-M04-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M04-N05` (wmod `wpn_bumeran.return_mult`); `KAE-COL-M04-N06` (perk `mov_atacar`); `KAE-COL-M04-N07` (perk `kae_bumeran_corte`); `KAE-COL-M04-N09` (perk `kae_remate`); `KAE-COL-M04-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Efecto y duración de la marca de combo.

**Dependencia que necesita.** nodo `KAE-COL-M04-N07` Mutación: Bumerán Lunar / Danza de acero (con motor); arma equipada: Tajo. Sistema afectado: Tajo Amplio (retorno).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 3832), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Marca en el enemigo cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M04-N07` Mutación: Bumerán Lunar / Danza de acero (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M04-N07` Mutación: Bumerán Lunar / Danza de acero (con motor); `KAE-COL-M04-N09` Clave: Danza de acero (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-COL-M04-N09` Clave: Danza de acero (con motor).

<a id="kae-col-m09-n08"></a>
#### 5. `KAE-COL-M09-N08` · Sinergia: Golpe de ruptura

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M09 · Golpe de ruptura |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 889):

> KAE-COL-M09-N08 | Sinergia: Golpe de ruptura | Sinergia | 2 | Si tienes Tajo, los enemigos derribados reciben +10 % daño cuerpo a cuerpo. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 5073) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Empujes.
- Lo que no existe: Estado «derribado».
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M09-N01` (mod `dmg_cuerpo`); `KAE-COL-M09-N02` (mod `dmg_cuerpo`); `KAE-COL-M09-N03` (mod `attack_speed_pct`); `KAE-COL-M09-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M09-N05` (mod `dmg_physical`); `KAE-COL-M09-N06` (wmod `wpn_onda.radius`); `KAE-COL-M09-N07` (wmod `wpn_onda.adelante`); `KAE-COL-M09-N09` (perk `kae_onda_escudos`); `KAE-COL-M09-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Cuándo pasa y cuánto dura el derribo.

**Dependencia que necesita.** nodo `KAE-COL-M09-N07` Mutación: Onda Sísmica / Golpe de ruptura (con motor); arma equipada: Tajo. Sistema afectado: Tajo Amplio.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 5073), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Estado nuevo en Enemigo cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M09-N07` Mutación: Onda Sísmica / Golpe de ruptura (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M09-N07` Mutación: Onda Sísmica / Golpe de ruptura (con motor); `KAE-COL-M09-N09` Notable: Golpe de ruptura (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-COL-M09-N09` Notable: Golpe de ruptura (con motor).

<a id="kae-col-m11-n07"></a>
#### 6. `KAE-COL-M11-N07` · Mutación: Muñeco del Verdugo (variante) / Ejecutora

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M11 · Ejecutora |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 908):

> KAE-COL-M11-N07 | Mutación: Muñeco del Verdugo (variante) / Ejecutora | Mutación de arma | 2 | La técnica Marca de Sentencia heredada se activa al golpear 4 veces al mismo enemigo; la marca tarda 0,7 s. [Arma objetivo: Muñeco del Verdugo (variante); grupo de exclusividad: Muñeco del Verdugo (variante) / patrón principal.] | M11-N05

Arma objetivo según la Biblia: «Muñeco del Verdugo (variante)»; grupo de exclusividad: «Muñeco del Verdugo (variante) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 5529) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Muñeco del Verdugo seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_marca (arma antigua independiente).
- Lo que no existe: Técnica Marca de Sentencia como módulo.
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M11-N01` (mod `dmg_cuerpo`); `KAE-COL-M11-N02` (mod `dmg_cuerpo`); `KAE-COL-M11-N03` (mod `attack_speed_pct`); `KAE-COL-M11-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M11-N05` (perk `kae_dano_cond`); `KAE-COL-M11-N06` (mod `dmg_vs_herido`); `KAE-COL-M11-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la técnica y dónde vive (Proyector o Precisión/Acecho).

**Dependencia que necesita.** nodo `KAE-COL-M11-N05` Técnica: Ejecutora (con motor). Sistema afectado: Muñeco del Verdugo (técnica Marca de Sentencia).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 5529), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M11-N05` Técnica: Ejecutora (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M11-N05` Técnica: Ejecutora (con motor); `KAE-COL-M11-N08` Sinergia: Ejecutora (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-COL-M11-N08` Sinergia: Ejecutora (sin motor).

<a id="kae-col-m11-n08"></a>
#### 7. `KAE-COL-M11-N08` · Sinergia: Ejecutora

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M11 · Ejecutora |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 909):

> KAE-COL-M11-N08 | Sinergia: Ejecutora | Sinergia | 2 | Si tienes Flecha, una marca puede fijarse con tiro preciso. | M11-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 5548) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica Marca de Sentencia.
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M11-N01` (mod `dmg_cuerpo`); `KAE-COL-M11-N02` (mod `dmg_cuerpo`); `KAE-COL-M11-N03` (mod `attack_speed_pct`); `KAE-COL-M11-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M11-N05` (perk `kae_dano_cond`); `KAE-COL-M11-N06` (mod `dmg_vs_herido`); `KAE-COL-M11-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de KAE-COL-M11-N07.

**Dependencia que necesita.** nodo `KAE-COL-M11-N07` Mutación: Muñeco del Verdugo (variante) / Ejecutora (sin motor); arma equipada: Flecha. Sistema afectado: Marca de Sentencia + Flecha Certera.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 5548), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_flecha` (Flecha Certera; `data/armas.json` l. 25; patrón `scripts/armas/patrones/proyectil.gd`); `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M11-N07` Mutación: Muñeco del Verdugo (variante) / Ejecutora (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M11-N07` Mutación: Muñeco del Verdugo (variante) / Ejecutora (sin motor); `KAE-COL-M11-N09` Notable: Ejecutora (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-COL-M11-N09` Notable: Ejecutora (sin motor).

<a id="kae-col-m11-n09"></a>
#### 8. `KAE-COL-M11-N09` · Notable: Ejecutora

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Cólera (`COL`) |
| Constelación | M11 · Ejecutora |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 910):

> KAE-COL-M11-N09 | Notable: Ejecutora | Notable | 2 | Los normales marcados que caen bajo 8 % vida explotan al 45 % de daño marcado; CD por objetivo 6 s. | M11-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 5565) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica Marca de Sentencia.
- Nodos de la misma constelación que sí tienen motor: `KAE-COL-M11-N01` (mod `dmg_cuerpo`); `KAE-COL-M11-N02` (mod `dmg_cuerpo`); `KAE-COL-M11-N03` (mod `attack_speed_pct`); `KAE-COL-M11-N04` (wmod `cuerpo.crit_chance`); `KAE-COL-M11-N05` (perk `kae_dano_cond`); `KAE-COL-M11-N06` (mod `dmg_vs_herido`); `KAE-COL-M11-N10` (mod `dmg_cuerpo`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de KAE-COL-M11-N07.

**Dependencia que necesita.** nodo `KAE-COL-M11-N08` Sinergia: Ejecutora (sin motor); KAE-COL-M11-N07 (mutación de la constelación). Sistema afectado: Marca de Sentencia.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 5565), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-COL-M11-N08` Sinergia: Ejecutora (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-COL-M11-N08` Sinergia: Ejecutora (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-dem-m02-n07"></a>
#### 9. `KAE-DEM-M02-N07` · Mutación: Minas Rúnicas / Carga de demolición

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M02 · Carga de demolición |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 941):

> KAE-DEM-M02-N07 | Mutación: Minas Rúnicas / Carga de demolición | Mutación de arma | 2 | La mina colocada cerca de una estructura gana +25 % radio y se activa al recibir daño; máximo 2 minas especiales. [Arma objetivo: Minas Rúnicas; grupo de exclusividad: Minas Rúnicas / patrón principal.] | M02-N05

Arma objetivo según la Biblia: «Minas Rúnicas»; grupo de exclusividad: «Minas Rúnicas / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6242) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas.
- Lo que no existe: Estructuras junto a las que colocar; minas que reciben daño.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M02-N01` (mod `dmg_area`); `KAE-DEM-M02-N02` (mod `dmg_area`); `KAE-DEM-M02-N03` (mod `dmg_physical`); `KAE-DEM-M02-N04` (mod `dmg_vs_nido`); `KAE-DEM-M02-N05` (wmod `wpn_minas.radius`); `KAE-DEM-M02-N06` (mod `dmg_vs_nido`); `KAE-DEM-M02-N08` (perk `kae_meteoro_mina`); `KAE-DEM-M02-N09` (perk `nido_pulso`); `KAE-DEM-M02-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué estructuras y qué daño activa una mina.

**Dependencia que necesita.** nodo `KAE-DEM-M02-N05` Técnica: Carga de demolición (con motor). Sistema afectado: Minas Rúnicas cerca de estructuras.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6242), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Detección de estructura cercana y vida de mina cuando se definan.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M02-N05` Técnica: Carga de demolición (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M02-N05` Técnica: Carga de demolición (con motor); `KAE-DEM-M02-N08` Sinergia: Carga de demolición (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M02-N08` Sinergia: Carga de demolición (con motor).

<a id="kae-dem-m03-n09"></a>
#### 10. `KAE-DEM-M03-N09` · Notable: Golpe de ariete

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M03 · Golpe de ariete |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 953):

> KAE-DEM-M03-N09 | Notable: Golpe de ariete | Notable | 2 | La embestida interrumpe cargas de élites solo si golpea su punto débil expuesto. | M03-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6529) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Embestida; élites.
- Lo que no existe: Punto débil expuesto de élites; cargas interrumpibles.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M03-N01` (mod `dmg_area`); `KAE-DEM-M03-N02` (mod `dmg_area`); `KAE-DEM-M03-N03` (mod `dmg_physical`); `KAE-DEM-M03-N04` (mod `dmg_vs_nido`); `KAE-DEM-M03-N05` (wmod `todas.knock`); `KAE-DEM-M03-N06` (wmod `wpn_lanza.range`); `KAE-DEM-M03-N07` (perk `kae_microonda`); `KAE-DEM-M03-N08` (perk `kae_microonda_onda`); `KAE-DEM-M03-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Definir punto débil e interrupción de élites.

**Dependencia que necesita.** nodo `KAE-DEM-M03-N08` Sinergia: Golpe de ariete (con motor); KAE-DEM-M03-N07 (mutación de la constelación). Sistema afectado: Lanza de Carga contra élites.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6529), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_lanza` (Lanza de Carga; `data/armas.json` l. 376; patrón `scripts/armas/patrones/estocada.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Estado «cargando» y zona débil en el élite cuando se definan.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M03-N08` Sinergia: Golpe de ariete (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M03-N08` Sinergia: Golpe de ariete (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-dem-m04-n07"></a>
#### 11. `KAE-DEM-M04-N07` · Mutación: Carabina de Pulsos / Disruptor

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M04 · Disruptor |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 961):

> KAE-DEM-M04-N07 | Mutación: Carabina de Pulsos / Disruptor | Mutación de arma | 2 | Cada pulso 8 aplica una carga EMP; 3 cargas interrumpen dispositivos enemigos/turretas durante 1 s. [Arma objetivo: Carabina de Pulsos; grupo de exclusividad: Carabina de Pulsos / patrón principal.] | M04-N05

Arma objetivo según la Biblia: «Carabina de Pulsos»; grupo de exclusividad: «Carabina de Pulsos / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6714) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Pulsos.
- Lo que no existe: Dispositivos y torretas enemigas que interrumpir.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M04-N01` (mod `dmg_area`); `KAE-DEM-M04-N02` (mod `dmg_area`); `KAE-DEM-M04-N03` (mod `dmg_physical`); `KAE-DEM-M04-N04` (mod `dmg_vs_nido`); `KAE-DEM-M04-N05` (mod `dmg_lightning`); `KAE-DEM-M04-N06` (mod `proj_speed_pct`); `KAE-DEM-M04-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué es un dispositivo enemigo y qué hace la interrupción.

**Dependencia que necesita.** nodo `KAE-DEM-M04-N05` Técnica: Disruptor (con motor). Sistema afectado: Carabina de Pulsos (EMP).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6714), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Contador de cargas EMP por objetivo cuando existan dispositivos.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M04-N05` Técnica: Disruptor (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M04-N05` Técnica: Disruptor (con motor); `KAE-DEM-M04-N08` Sinergia: Disruptor (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M04-N08` Sinergia: Disruptor (sin motor).

<a id="kae-dem-m04-n08"></a>
#### 12. `KAE-DEM-M04-N08` · Sinergia: Disruptor

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M04 · Disruptor |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 962):

> KAE-DEM-M04-N08 | Sinergia: Disruptor | Sinergia | 2 | Si tienes Chispa, el EMP salta a un dispositivo cercano. | M04-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6732) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cadena de la Chispa.
- Lo que no existe: Dispositivos enemigos.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M04-N01` (mod `dmg_area`); `KAE-DEM-M04-N02` (mod `dmg_area`); `KAE-DEM-M04-N03` (mod `dmg_physical`); `KAE-DEM-M04-N04` (mod `dmg_vs_nido`); `KAE-DEM-M04-N05` (mod `dmg_lightning`); `KAE-DEM-M04-N06` (mod `proj_speed_pct`); `KAE-DEM-M04-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Depende de KAE-DEM-M04-N07.

**Dependencia que necesita.** nodo `KAE-DEM-M04-N07` Mutación: Carabina de Pulsos / Disruptor (sin motor); arma equipada: Chispa. Sistema afectado: EMP + Chispa Encadenada.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6732), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Igual que N07.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M04-N07` Mutación: Carabina de Pulsos / Disruptor (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M04-N07` Mutación: Carabina de Pulsos / Disruptor (sin motor); `KAE-DEM-M04-N09` Clave: Disruptor (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M04-N09` Clave: Disruptor (sin motor).

<a id="kae-dem-m04-n09"></a>
#### 13. `KAE-DEM-M04-N09` · Clave: Disruptor

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M04 · Disruptor |
| Posición y tipo | N09 · Clave (Biblia: «Clave»); coste 4 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 963):

> KAE-DEM-M04-N09 | Clave: Disruptor | Clave | 4 | NODO CLAVE. CLAVE Demolición: la primera interrupción a un jefe abre su punto débil 1,2 s; CD 25 s. | M04-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6749) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 4 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Ventanas de daño de jefes.
- Lo que no existe: Punto débil de jefe abrible por interrupción.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M04-N01` (mod `dmg_area`); `KAE-DEM-M04-N02` (mod `dmg_area`); `KAE-DEM-M04-N03` (mod `dmg_physical`); `KAE-DEM-M04-N04` (mod `dmg_vs_nido`); `KAE-DEM-M04-N05` (mod `dmg_lightning`); `KAE-DEM-M04-N06` (mod `proj_speed_pct`); `KAE-DEM-M04-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué es interrumpir un jefe y qué abre.

**Dependencia que necesita.** nodo `KAE-DEM-M04-N08` Sinergia: Disruptor (sin motor); KAE-DEM-M04-N07 (mutación de la constelación). Sistema afectado: Jefes (interrupción) — clave Demolición.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6749), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Enlazar con la ventana de los jefes cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M04-N08` Sinergia: Disruptor (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M04-N08` Sinergia: Disruptor (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-dem-m05-n07"></a>
#### 14. `KAE-DEM-M05-N07` · Mutación: Escopeta Criogénica / Fragmentación

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M05 · Fragmentación |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 971):

> KAE-DEM-M05-N07 | Mutación: Escopeta Criogénica / Fragmentación | Mutación de arma | 2 | Cada esquirla crea fragmento secundario de 20 % daño al impactar pared o enemigo; máximo 3 fragmentos por disparo. [Arma objetivo: Escopeta Criogénica; grupo de exclusividad: Escopeta Criogénica / patrón principal.] | M05-N05

Arma objetivo según la Biblia: «Escopeta Criogénica»; grupo de exclusividad: «Escopeta Criogénica / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6937) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Esquirlas y fragmentos.
- Lo que no existe: Detección de choque de esquirla con pared.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M05-N01` (mod `dmg_area`); `KAE-DEM-M05-N02` (mod `dmg_area`); `KAE-DEM-M05-N03` (mod `dmg_physical`); `KAE-DEM-M05-N04` (mod `dmg_vs_nido`); `KAE-DEM-M05-N05` (perk `entero_pct`); `KAE-DEM-M05-N06` (perk `kae_dano_cond`); `KAE-DEM-M05-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Condición de choque con pared.

**Dependencia que necesita.** nodo `KAE-DEM-M05-N05` Técnica: Fragmentación (con motor). Sistema afectado: Escopeta Criogénica (esquirlas).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6937), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Colisión de proyectil con muro en proyectiles.gd.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M05-N05` Técnica: Fragmentación (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M05-N05` Técnica: Fragmentación (con motor); `KAE-DEM-M05-N08` Sinergia: Fragmentación (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M05-N08` Sinergia: Fragmentación (sin motor).

<a id="kae-dem-m05-n08"></a>
#### 15. `KAE-DEM-M05-N08` · Sinergia: Fragmentación

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M05 · Fragmentación |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 972):

> KAE-DEM-M05-N08 | Sinergia: Fragmentación | Sinergia | 2 | Si tienes Disco, los fragmentos rebotan una vez en su disco activo. | M05-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6955) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Disco Rebotador.
- Lo que no existe: Rebote contra un disco propio.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M05-N01` (mod `dmg_area`); `KAE-DEM-M05-N02` (mod `dmg_area`); `KAE-DEM-M05-N03` (mod `dmg_physical`); `KAE-DEM-M05-N04` (mod `dmg_vs_nido`); `KAE-DEM-M05-N05` (perk `entero_pct`); `KAE-DEM-M05-N06` (perk `kae_dano_cond`); `KAE-DEM-M05-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Depende de N07; regla de rebote en el disco.

**Dependencia que necesita.** nodo `KAE-DEM-M05-N07` Mutación: Escopeta Criogénica / Fragmentación (sin motor); arma equipada: Disco. Sistema afectado: Fragmentos + Disco Rebotador.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6955), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_disco` (Disco Rebotador; `data/armas.json` l. 227; patrón `scripts/armas/patrones/proyectil.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Reutilizar la regla provisional «reflejo» si diseño la aprueba.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M05-N07` Mutación: Escopeta Criogénica / Fragmentación (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M05-N07` Mutación: Escopeta Criogénica / Fragmentación (sin motor); `KAE-DEM-M05-N09` Notable: Fragmentación (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M05-N09` Notable: Fragmentación (sin motor).

<a id="kae-dem-m05-n09"></a>
#### 16. `KAE-DEM-M05-N09` · Notable: Fragmentación

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M05 · Fragmentación |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 973):

> KAE-DEM-M05-N09 | Notable: Fragmentación | Notable | 2 | Los enemigos con armadura rota reciben +10 % daño explosivo 3 s. | M05-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 6972) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Armadura y afijo acorazado.
- Lo que no existe: «Armadura rota».
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M05-N01` (mod `dmg_area`); `KAE-DEM-M05-N02` (mod `dmg_area`); `KAE-DEM-M05-N03` (mod `dmg_physical`); `KAE-DEM-M05-N04` (mod `dmg_vs_nido`); `KAE-DEM-M05-N05` (perk `entero_pct`); `KAE-DEM-M05-N06` (perk `kae_dano_cond`); `KAE-DEM-M05-N10` (mod `dmg_area`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Cuándo un enemigo tiene la armadura rota.

**Dependencia que necesita.** nodo `KAE-DEM-M05-N08` Sinergia: Fragmentación (sin motor); KAE-DEM-M05-N07 (mutación de la constelación). Sistema afectado: Explosiones contra armadura.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 6972), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Estado en Enemigo cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M05-N08` Sinergia: Fragmentación (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M05-N08` Sinergia: Fragmentación (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-dem-m06-n08"></a>
#### 17. `KAE-DEM-M06-N08` · Sinergia: Detonación en cadena

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M06 · Detonación en cadena |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 982):

> KAE-DEM-M06-N08 | Sinergia: Detonación en cadena | Sinergia | 2 | Si tienes Minas, la nube revela y activa minas a distancia. | M06-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 7185) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas.
- Lo que no existe: Minas ocultas; activación a distancia.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M06-N01` (mod `dmg_area`); `KAE-DEM-M06-N02` (mod `dmg_area`); `KAE-DEM-M06-N03` (mod `dmg_physical`); `KAE-DEM-M06-N04` (mod `dmg_vs_nido`); `KAE-DEM-M06-N05` (wmod `wpn_frasco.duration`); `KAE-DEM-M06-N06` (mod `dmg_vs_alterado`); `KAE-DEM-M06-N07` (perk `kae_frasco_minas`); `KAE-DEM-M06-N09` (perk `kae_nube_onda`); `KAE-DEM-M06-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué es revelar y a qué distancia activa la nube.

**Dependencia que necesita.** nodo `KAE-DEM-M06-N07` Mutación: Frasco de Ponzoña / Detonación en cadena (con motor); arma equipada: Minas. Sistema afectado: Frasco (nube) + Minas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 7185), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`); `wpn_frasco` (Frasco de Ponzoña; `data/armas.json` l. 206; patrón `scripts/armas/patrones/frasco.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Detonación de minas dentro del radio de nube cuando se dé la distancia.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M06-N07` Mutación: Frasco de Ponzoña / Detonación en cadena (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M06-N07` Mutación: Frasco de Ponzoña / Detonación en cadena (con motor); `KAE-DEM-M06-N09` Notable: Detonación en cadena (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M06-N09` Notable: Detonación en cadena (con motor).

<a id="kae-dem-m07-n09"></a>
#### 18. `KAE-DEM-M07-N09` · Notable: Impacto orbital

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M07 · Impacto orbital |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 993):

> KAE-DEM-M07-N09 | Notable: Impacto orbital | Notable | 2 | Meteorito contra nido añade una grieta secundaria, máximo 2 por misión. | M07-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 7445) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Nidos.
- Lo que no existe: «Grieta secundaria».
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M07-N01` (mod `dmg_area`); `KAE-DEM-M07-N02` (mod `dmg_area`); `KAE-DEM-M07-N03` (mod `dmg_physical`); `KAE-DEM-M07-N04` (mod `dmg_vs_nido`); `KAE-DEM-M07-N05` (wmod `wpn_meteoro.delay`); `KAE-DEM-M07-N06` (wmod `wpn_meteoro.radius`); `KAE-DEM-M07-N07` (perk `kae_meteoro_choque`); `KAE-DEM-M07-N08` (perk `kae_crater_onda`); `KAE-DEM-M07-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué es la grieta secundaria y qué hace.

**Dependencia que necesita.** nodo `KAE-DEM-M07-N08` Sinergia: Impacto orbital (con motor); KAE-DEM-M07-N07 (mutación de la constelación). Sistema afectado: Lluvia de Meteoros contra nidos.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 7445), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_meteoro` (Lluvia de Meteoros; `data/armas.json` l. 333; patrón `scripts/armas/patrones/impacto.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M07-N08` Sinergia: Impacto orbital (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M07-N08` Sinergia: Impacto orbital (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-dem-m08-n09"></a>
#### 19. `KAE-DEM-M08-N09` · Clave: Rompeblindaje

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M08 · Rompeblindaje |
| Posición y tipo | N09 · Clave (Biblia: «Clave»); coste 4 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1003):

> KAE-DEM-M08-N09 | Clave: Rompeblindaje | Clave | 4 | NODO CLAVE. CLAVE Demolición: dos cargas perfectas en el mismo punto débil interrumpen ataque de jefe y lo exponen 1 s. | M08-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 7685) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 4 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Carga perfecta; ventanas de jefe.
- Lo que no existe: Punto débil de jefe e interrupción de su ataque.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M08-N01` (mod `dmg_area`); `KAE-DEM-M08-N02` (mod `dmg_area`); `KAE-DEM-M08-N03` (mod `dmg_physical`); `KAE-DEM-M08-N04` (mod `dmg_vs_nido`); `KAE-DEM-M08-N05` (perk `kae_dano_cond`); `KAE-DEM-M08-N06` (wmod `wpn_foton.crit_chance`); `KAE-DEM-M08-N07` (perk `kae_foton_armadura`); `KAE-DEM-M08-N08` (perk `sinergia_dano`); `KAE-DEM-M08-N10` (mod `dmg_area`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Definir punto débil e interrupción.

**Dependencia que necesita.** nodo `KAE-DEM-M08-N08` Sinergia: Rompeblindaje (con motor); KAE-DEM-M08-N07 (mutación de la constelación). Sistema afectado: Lanza de Fotones contra jefes — clave Demolición.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 7685), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Igual que KAE-DEM-M04-N09.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M08-N08` Sinergia: Rompeblindaje (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M08-N08` Sinergia: Rompeblindaje (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-dem-m09-n08"></a>
#### 20. `KAE-DEM-M09-N08` · Sinergia: Mina de proximidad

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M09 · Mina de proximidad |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1012):

> KAE-DEM-M09-N08 | Sinergia: Mina de proximidad | Sinergia | 2 | Si tienes Minas, una púa puede enlazarse a la mina más próxima. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 7902) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Púas de la Égida y minas.
- Lo que no existe: Enlace púa-mina.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M09-N01` (mod `dmg_area`); `KAE-DEM-M09-N02` (mod `dmg_area`); `KAE-DEM-M09-N03` (mod `dmg_physical`); `KAE-DEM-M09-N04` (mod `dmg_vs_nido`); `KAE-DEM-M09-N05` (wmod `wpn_egida.absorbe`); `KAE-DEM-M09-N06` (perk `kae_puas_dano`); `KAE-DEM-M09-N07` (perk `kae_puas_egida`); `KAE-DEM-M09-N09` (perk `kae_puas_duran`); `KAE-DEM-M09-N10` (mod `dmg_area`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué hace el enlace (¿la púa detona la mina?) y su alcance.

**Dependencia que necesita.** nodo `KAE-DEM-M09-N07` Mutación: Égida de Espinas / Mina de proximidad (con motor); arma equipada: Minas. Sistema afectado: Égida (púas) + Minas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 7902), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`); `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M09-N07` Mutación: Égida de Espinas / Mina de proximidad (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M09-N07` Mutación: Égida de Espinas / Mina de proximidad (con motor); `KAE-DEM-M09-N09` Notable: Mina de proximidad (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-DEM-M09-N09` Notable: Mina de proximidad (con motor).

<a id="kae-dem-m12-n09"></a>
#### 21. `KAE-DEM-M12-N09` · Firma: Zona arrasada

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Demolición (`DEM`) |
| Constelación | M12 · Zona arrasada |
| Posición y tipo | N09 · Firma (Biblia: «Firma»); coste 5 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1043):

> KAE-DEM-M12-N09 | Firma: Zona arrasada | Firma | 5 | NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA de Demolición: Onda Sísmica crea una brecha de dos anillos: empuje al exterior, luego implosión débil al centro; CD y daño no se duplican. | M12-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 8661) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 5 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Onda Sísmica.
- Lo que no existe: Brecha de dos anillos.
- Nodos de la misma constelación que sí tienen motor: `KAE-DEM-M12-N01` (mod `dmg_area`); `KAE-DEM-M12-N02` (mod `dmg_area`); `KAE-DEM-M12-N03` (mod `dmg_physical`); `KAE-DEM-M12-N04` (mod `dmg_vs_nido`); `KAE-DEM-M12-N05` (mod `dmg_arcane`); `KAE-DEM-M12-N06` (wmod `wpn_graviton.burst_radius`); `KAE-DEM-M12-N07` (wmod `wpn_graviton.colapso_anillos`); `KAE-DEM-M12-N08` (perk `kae_colapso_meteoro`); `KAE-DEM-M12-N10` (mod `dmg_area`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Tiempos de los dos anillos, fuerza y daño.

**Dependencia que necesita.** nodo `KAE-DEM-M12-N08` Sinergia: Zona arrasada (con motor); KAE-DEM-M12-N07 (mutación de la constelación). Sistema afectado: Onda Sísmica — firma Demolición.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 8661), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_onda` (Onda Sísmica; `data/armas.json` l. 47; patrón `scripts/armas/patrones/nova.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Dos ondas con retardo cuando lleguen las cifras.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-DEM-M12-N08` Sinergia: Zona arrasada (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-DEM-M12-N08` Sinergia: Zona arrasada (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-van-m02-n05"></a>
#### 22. `KAE-VAN-M02-N05` · Técnica: Baluarte móvil

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M02 · Baluarte móvil |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 693):

> KAE-VAN-M02-N05 | Técnica: Baluarte móvil | Medio | 1 | +6 % duración de barrera | M02-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 393) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Guardia de la Égida (ventana de bloqueo).
- Lo que no existe: Barrera con duración.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M02-N01` (mod `max_hp`); `KAE-VAN-M02-N02` (mod `max_hp`); `KAE-VAN-M02-N03` (mod `armor`); `KAE-VAN-M02-N04` (mod `resist_physical`); `KAE-VAN-M02-N06` (perk `mov_bloquear`); `KAE-VAN-M02-N07` (perk `kae_baluarte`); `KAE-VAN-M02-N08` (perk `kae_parada_arco`); `KAE-VAN-M02-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Si «barrera» es la guardia o la pared de KAE-VAN-M02-N09.

**Dependencia que necesita.** nodo `KAE-VAN-M02-N01` Acceso: Baluarte móvil (con motor). Sistema afectado: Égida de Espinas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 393), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): wmod sobre la duración que se indique.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M02-N01` Acceso: Baluarte móvil (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M02-N01` Acceso: Baluarte móvil (con motor); `KAE-VAN-M02-N06` Maestría: Baluarte móvil (con motor); `KAE-VAN-M02-N07` Mutación: Égida de Espinas / Baluarte móvil (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M02-N06` Maestría: Baluarte móvil (con motor); `KAE-VAN-M02-N07` Mutación: Égida de Espinas / Baluarte móvil (con motor).

<a id="kae-van-m02-n09"></a>
#### 23. `KAE-VAN-M02-N09` · Notable: Baluarte móvil

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M02 · Baluarte móvil |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 697):

> KAE-VAN-M02-N09 | Notable: Baluarte móvil | Notable | 2 | Al bloquear 3 proyectiles, crea una pared de 1 s que protege también a un aliado cercano. | M02-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 483) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Bloqueo de proyectiles.
- Lo que no existe: Pared de 1 s.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M02-N01` (mod `max_hp`); `KAE-VAN-M02-N02` (mod `max_hp`); `KAE-VAN-M02-N03` (mod `armor`); `KAE-VAN-M02-N04` (mod `resist_physical`); `KAE-VAN-M02-N06` (perk `mov_bloquear`); `KAE-VAN-M02-N07` (perk `kae_baluarte`); `KAE-VAN-M02-N08` (perk `kae_parada_arco`); `KAE-VAN-M02-N10` (mod `max_hp`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Largo y posición de la pared; qué es «aliado cercano».

**Dependencia que necesita.** nodo `KAE-VAN-M02-N08` Sinergia: Baluarte móvil (con motor); KAE-VAN-M02-N07 (mutación de la constelación). Sistema afectado: Égida de Espinas (pared).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 483), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Barrera temporal reutilizando en_barrera() de torreta.gd.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M02-N08` Sinergia: Baluarte móvil (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M02-N08` Sinergia: Baluarte móvil (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-van-m04-n06"></a>
#### 24. `KAE-VAN-M04-N06` · Maestría: Formación cerrada

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M04 · Formación cerrada |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 714):

> KAE-VAN-M04-N06 | Maestría: Formación cerrada | Medio | 2 | +6 % vida de barrera | M04-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 906) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Barrera del Tótem (INC-07 «barrera_totem»).
- Lo que no existe: Vida de la barrera.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M04-N01` (mod `max_hp`); `KAE-VAN-M04-N02` (mod `max_hp`); `KAE-VAN-M04-N03` (mod `armor`); `KAE-VAN-M04-N04` (mod `resist_physical`); `KAE-VAN-M04-N05` (perk `kae_cond_stat`); `KAE-VAN-M04-N07` (wmod `wpn_totem.barrera`); `KAE-VAN-M04-N08` (perk `kae_barrera_pulsos`); `KAE-VAN-M04-N09` (wmod `wpn_totem.barrera_aliados`); `KAE-VAN-M04-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Vida de la barrera y qué la daña.

**Dependencia que necesita.** nodo `KAE-VAN-M04-N05` Técnica: Formación cerrada (con motor). Sistema afectado: Tótem de Tormenta (barrera provisional).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 906), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Vida en la barrera cuando se dé la cifra.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M04-N05` Técnica: Formación cerrada (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M04-N05` Técnica: Formación cerrada (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-van-m05-n08"></a>
#### 25. `KAE-VAN-M05-N08` · Sinergia: Paso imparable

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M05 · Paso imparable |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 726):

> KAE-VAN-M05-N08 | Sinergia: Paso imparable | Sinergia | 2 | Si tienes Onda Sísmica, la embestida dentro de su anillo no recibe ralentización. | M05-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1203) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Onda Sísmica; embestida.
- Lo que no existe: Anillo persistente de la Onda; ralentización de la embestida.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M05-N01` (mod `max_hp`); `KAE-VAN-M05-N02` (mod `max_hp`); `KAE-VAN-M05-N03` (mod `armor`); `KAE-VAN-M05-N04` (mod `resist_physical`); `KAE-VAN-M05-N05` (wmod `wpn_lanza.range`); `KAE-VAN-M05-N06` (perk `kae_cond_stat`); `KAE-VAN-M05-N07` (perk `kae_guardia_lanza`); `KAE-VAN-M05-N09` (perk `kae_lanza_elite`); `KAE-VAN-M05-N10` (mod `max_hp`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué es el anillo y qué ralentiza a la embestida.

**Dependencia que necesita.** nodo `KAE-VAN-M05-N07` Mutación: Lanza de Carga / Paso imparable (con motor); arma equipada: Onda Sísmica. Sistema afectado: Onda Sísmica + Lanza de Carga.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1203), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_onda` (Onda Sísmica; `data/armas.json` l. 47; patrón `scripts/armas/patrones/nova.gd`); `wpn_lanza` (Lanza de Carga; `data/armas.json` l. 376; patrón `scripts/armas/patrones/estocada.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M05-N07` Mutación: Lanza de Carga / Paso imparable (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M05-N07` Mutación: Lanza de Carga / Paso imparable (con motor); `KAE-VAN-M05-N09` Notable: Paso imparable (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M05-N09` Notable: Paso imparable (con motor).

<a id="kae-van-m06-n08"></a>
#### 26. `KAE-VAN-M06-N08` · Sinergia: Piel reforzada

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M06 · Piel reforzada |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 736):

> KAE-VAN-M06-N08 | Sinergia: Piel reforzada | Sinergia | 2 | Si tienes Égida, una escopeta durante bloqueo perfecto carga 1 púa extra. | M06-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1444) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Guardia de la Égida.
- Lo que no existe: «Bloqueo perfecto»; carga de púas.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M06-N01` (mod `max_hp`); `KAE-VAN-M06-N02` (mod `max_hp`); `KAE-VAN-M06-N03` (mod `armor`); `KAE-VAN-M06-N04` (mod `resist_physical`); `KAE-VAN-M06-N05` (mod `resist_proyectil`); `KAE-VAN-M06-N06` (mod `dmg_vs_agresor`); `KAE-VAN-M06-N07` (wmod `wpn_crio.cerca_empuja`); `KAE-VAN-M06-N09` (perk `kae_egida_marca`); `KAE-VAN-M06-N10` (mod `max_hp`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Ventana de bloqueo perfecto y carga de púas.

**Dependencia que necesita.** nodo `KAE-VAN-M06-N07` Mutación: Escopeta Criogénica / Piel reforzada (con motor); arma equipada: Égida. Sistema afectado: Égida + Escopeta Criogénica.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1444), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`); `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M06-N07` Mutación: Escopeta Criogénica / Piel reforzada (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M06-N07` Mutación: Escopeta Criogénica / Piel reforzada (con motor); `KAE-VAN-M06-N09` Notable: Piel reforzada (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M06-N09` Notable: Piel reforzada (con motor).

<a id="kae-van-m07-n06"></a>
#### 27. `KAE-VAN-M07-N06` · Maestría: Defensa escalonada

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M07 · Defensa escalonada |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 744):

> KAE-VAN-M07-N06 | Maestría: Defensa escalonada | Medio | 2 | +4 % duración de marcas | M07-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1632) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Carabina (no marca).
- Lo que no existe: Marcas de la Carabina.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M07-N01` (mod `max_hp`); `KAE-VAN-M07-N02` (mod `max_hp`); `KAE-VAN-M07-N03` (mod `armor`); `KAE-VAN-M07-N04` (mod `resist_physical`); `KAE-VAN-M07-N05` (wmod `wpn_pulsar.enfria`); `KAE-VAN-M07-N07` (wmod `wpn_pulsar.r_lento`, wmod `wpn_pulsar.r_lento_cada`); `KAE-VAN-M07-N09` (perk `kae_escudo_perfora`); `KAE-VAN-M07-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** De qué marca se alarga la duración.

**Dependencia que necesita.** nodo `KAE-VAN-M07-N05` Técnica: Defensa escalonada (con motor). Sistema afectado: Carabina de Pulsos.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1632), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): wmod sobre la marca que se indique.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M07-N05` Técnica: Defensa escalonada (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M07-N05` Técnica: Defensa escalonada (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-van-m07-n08"></a>
#### 28. `KAE-VAN-M07-N08` · Sinergia: Defensa escalonada

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M07 · Defensa escalonada |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 746):

> KAE-VAN-M07-N08 | Sinergia: Defensa escalonada | Sinergia | 2 | Si tienes Tótem, los pulsos que cruzan su enlace dan +1 % escudo (máx. 5 % por s). | M07-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1682) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Escudo del héroe; enlace del Tótem solo con su evolución.
- Lo que no existe: Enlace del Tótem en la base.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M07-N01` (mod `max_hp`); `KAE-VAN-M07-N02` (mod `max_hp`); `KAE-VAN-M07-N03` (mod `armor`); `KAE-VAN-M07-N04` (mod `resist_physical`); `KAE-VAN-M07-N05` (wmod `wpn_pulsar.enfria`); `KAE-VAN-M07-N07` (wmod `wpn_pulsar.r_lento`, wmod `wpn_pulsar.r_lento_cada`); `KAE-VAN-M07-N09` (perk `kae_escudo_perfora`); `KAE-VAN-M07-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué enlace cruzan los pulsos.

**Dependencia que necesita.** nodo `KAE-VAN-M07-N07` Mutación: Carabina de Pulsos / Defensa escalonada (con motor); arma equipada: Tótem. Sistema afectado: Carabina + Tótem (enlace).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1682), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`); `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M07-N07` Mutación: Carabina de Pulsos / Defensa escalonada (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M07-N07` Mutación: Carabina de Pulsos / Defensa escalonada (con motor); `KAE-VAN-M07-N09` Notable: Defensa escalonada (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M07-N09` Notable: Defensa escalonada (con motor).

<a id="kae-van-m08-n05"></a>
#### 29. `KAE-VAN-M08-N05` · Técnica: Rescate bajo fuego

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M08 · Rescate bajo fuego |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 753):

> KAE-VAN-M08-N05 | Técnica: Rescate bajo fuego | Medio | 1 | +10 % radio de recogida de botiquines | M08-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1843) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Radio de recogida de orbes/objetos.
- Lo que no existe: Botiquines.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M08-N01` (mod `max_hp`); `KAE-VAN-M08-N02` (mod `max_hp`); `KAE-VAN-M08-N03` (mod `armor`); `KAE-VAN-M08-N04` (mod `resist_physical`); `KAE-VAN-M08-N06` (mod `dmg_vs_agresor_npc`); `KAE-VAN-M08-N10` (mod `max_hp`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Si existen botiquines y cómo aparecen.

**Dependencia que necesita.** nodo `KAE-VAN-M08-N01` Acceso: Rescate bajo fuego (con motor). Sistema afectado: Héroe (recogida).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1843), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Objeto recogible nuevo cuando se decida.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M08-N01` Acceso: Rescate bajo fuego (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M08-N01` Acceso: Rescate bajo fuego (con motor); `KAE-VAN-M08-N06` Maestría: Rescate bajo fuego (con motor); `KAE-VAN-M08-N07` Mutación: Proyector de Singularidades / Rescate bajo fuego (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M08-N06` Maestría: Rescate bajo fuego (con motor); `KAE-VAN-M08-N07` Mutación: Proyector de Singularidades / Rescate bajo fuego (sin motor).

<a id="kae-van-m08-n07"></a>
#### 30. `KAE-VAN-M08-N07` · Mutación: Proyector de Singularidades / Rescate bajo fuego

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M08 · Rescate bajo fuego |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 755):

> KAE-VAN-M08-N07 | Mutación: Proyector de Singularidades / Rescate bajo fuego | Mutación de arma | 2 | El Proyector puede fijar un ancla junto a un NPC; atrae enemigos hacia fuera del radio del aliado en lugar de atraer al aliado. [Arma objetivo: Proyector de Singularidades; grupo de exclusividad: Proyector de Singularidades / patrón principal.] | M08-N05

Arma objetivo según la Biblia: «Proyector de Singularidades»; grupo de exclusividad: «Proyector de Singularidades / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1884) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Compañeros NPC; ancla del Proyector.
- Lo que no existe: Ancla junto a NPC; «radio del aliado».
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M08-N01` (mod `max_hp`); `KAE-VAN-M08-N02` (mod `max_hp`); `KAE-VAN-M08-N03` (mod `armor`); `KAE-VAN-M08-N04` (mod `resist_physical`); `KAE-VAN-M08-N06` (mod `dmg_vs_agresor_npc`); `KAE-VAN-M08-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Distancia de anclaje y radio que protege.

**Dependencia que necesita.** nodo `KAE-VAN-M08-N05` Técnica: Rescate bajo fuego (sin motor). Sistema afectado: Proyector de Singularidades + NPC.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1884), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de cifras.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M08-N05` Técnica: Rescate bajo fuego (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M08-N05` Técnica: Rescate bajo fuego (sin motor); `KAE-VAN-M08-N08` Sinergia: Rescate bajo fuego (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M08-N08` Sinergia: Rescate bajo fuego (sin motor).

<a id="kae-van-m08-n08"></a>
#### 31. `KAE-VAN-M08-N08` · Sinergia: Rescate bajo fuego

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M08 · Rescate bajo fuego |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 756):

> KAE-VAN-M08-N08 | Sinergia: Rescate bajo fuego | Sinergia | 2 | Si tienes Tótem, anclas próximas comparten 10 % de la protección del tótem. | M08-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1902) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Tótem y anclas.
- Lo que no existe: «Protección del tótem»; «anclas próximas».
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M08-N01` (mod `max_hp`); `KAE-VAN-M08-N02` (mod `max_hp`); `KAE-VAN-M08-N03` (mod `armor`); `KAE-VAN-M08-N04` (mod `resist_physical`); `KAE-VAN-M08-N06` (mod `dmg_vs_agresor_npc`); `KAE-VAN-M08-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué protección se comparte y a qué distancia.

**Dependencia que necesita.** nodo `KAE-VAN-M08-N07` Mutación: Proyector de Singularidades / Rescate bajo fuego (sin motor); arma equipada: Tótem. Sistema afectado: Proyector + Tótem.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1902), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`); `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M08-N07` Mutación: Proyector de Singularidades / Rescate bajo fuego (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M08-N07` Mutación: Proyector de Singularidades / Rescate bajo fuego (sin motor); `KAE-VAN-M08-N09` Clave: Rescate bajo fuego (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `KAE-VAN-M08-N09` Clave: Rescate bajo fuego (sin motor).

<a id="kae-van-m08-n09"></a>
#### 32. `KAE-VAN-M08-N09` · Clave: Rescate bajo fuego

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M08 · Rescate bajo fuego |
| Posición y tipo | N09 · Clave (Biblia: «Clave»); coste 4 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 757):

> KAE-VAN-M08-N09 | Clave: Rescate bajo fuego | Clave | 4 | NODO CLAVE. CLAVE Vanguardia: rescatar/interactuar bajo fuego reduce el daño recibido 25 % durante 4 s. | M08-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 1919) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 4 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Rescate de compañeros caídos.
- Lo que no existe: «Bajo fuego»; «rescatar/interactuar».
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M08-N01` (mod `max_hp`); `KAE-VAN-M08-N02` (mod `max_hp`); `KAE-VAN-M08-N03` (mod `armor`); `KAE-VAN-M08-N04` (mod `resist_physical`); `KAE-VAN-M08-N06` (mod `dmg_vs_agresor_npc`); `KAE-VAN-M08-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Definir ambos.

**Dependencia que necesita.** nodo `KAE-VAN-M08-N08` Sinergia: Rescate bajo fuego (sin motor); KAE-VAN-M08-N07 (mutación de la constelación). Sistema afectado: Héroe (rescate) — clave Vanguardia.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 1919), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Condición sobre el estado de reanimación cuando se defina «bajo fuego».

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M08-N08` Sinergia: Rescate bajo fuego (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M08-N08` Sinergia: Rescate bajo fuego (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-van-m11-n09"></a>
#### 33. `KAE-VAN-M11-N09` · Notable: Muralla de avance

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M11 · Muralla de avance |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 787):

> KAE-VAN-M11-N09 | Notable: Muralla de avance | Notable | 2 | Los normales empujados contra una pared quedan derribados 0,5 s; inmunidad interna 4 s. | M11-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 2654) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Empujes.
- Lo que no existe: Estado derribado; empuje contra pared.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M11-N01` (mod `max_hp`); `KAE-VAN-M11-N02` (mod `max_hp`); `KAE-VAN-M11-N03` (mod `armor`); `KAE-VAN-M11-N04` (mod `resist_physical`); `KAE-VAN-M11-N05` (mod `resist_arcane`); `KAE-VAN-M11-N06` (wmod `wpn_vortice.pull`); `KAE-VAN-M11-N07` (wmod `wpn_vortice.sigue_mov`); `KAE-VAN-M11-N08` (perk `kae_onda_vortice`); `KAE-VAN-M11-N10` (mod `max_hp`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Definir ambos.

**Dependencia que necesita.** nodo `KAE-VAN-M11-N08` Sinergia: Muralla de avance (con motor); KAE-VAN-M11-N07 (mutación de la constelación). Sistema afectado: Empujes de Kaela.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 2654), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Igual que KAE-COL-M09-N08 e IGN-ART-M08-N09.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M11-N08` Sinergia: Muralla de avance (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M11-N08` Sinergia: Muralla de avance (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="kae-van-m12-n06"></a>
#### 34. `KAE-VAN-M12-N06` · Maestría: Bastión final

| Campo | Dato |
|---|---|
| Héroe | Kaela (`hero_kaela`) |
| Especialización (zona) | Vanguardia (`VAN`) |
| Constelación | M12 · Bastión final |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 794):

> KAE-VAN-M12-N06 | Maestría: Bastión final | Medio | 2 | +4 % reducción de daño de explosiones | M12-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 2816) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Daño recibido.
- Lo que no existe: Ataques enemigos etiquetados como explosión.
- Nodos de la misma constelación que sí tienen motor: `KAE-VAN-M12-N01` (mod `max_hp`); `KAE-VAN-M12-N02` (mod `max_hp`); `KAE-VAN-M12-N03` (mod `armor`); `KAE-VAN-M12-N04` (mod `resist_physical`); `KAE-VAN-M12-N05` (mod `max_hp`); `KAE-VAN-M12-N07` (perk `kae_placa`); `KAE-VAN-M12-N08` (perk `kae_placa_totem`); `KAE-VAN-M12-N09` (perk `kae_muralla`); `KAE-VAN-M12-N10` (mod `max_hp`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué ataques enemigos son explosiones.

**Dependencia que necesita.** nodo `KAE-VAN-M12-N05` Técnica: Bastión final (con motor). Sistema afectado: Héroe (resistencias).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 2816), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/kaela.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/kaela.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Etiqueta en ataques de enemigos/jefes.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `KAE-VAN-M12-N05` Técnica: Bastión final (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `KAE-VAN-M12-N05` Técnica: Bastión final (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-art-m01-n08"></a>
#### 35. `IGN-ART-M01-N08` · Sinergia: Telémetro

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M01 · Telémetro |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1178):

> IGN-ART-M01-N08 | Sinergia: Telémetro | Sinergia | 2 | Si tienes Flecha, el objetivo designado queda marcado para ambas armas. | M01-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 11852) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Línea guía y +10 % de crítico del Telémetro (ign_telemetro).
- Lo que no existe: Marca compartida entre Flecha y Lanza; «objetivo designado».
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M01-N01` (mod `dmg_impacto`); `IGN-ART-M01-N02` (mod `dmg_area`); `IGN-ART-M01-N03` (mod `dmg_vs_elite`); `IGN-ART-M01-N04` (perk `vel_pesados`); `IGN-ART-M01-N05` (wmod `wpn_foton.range`); `IGN-ART-M01-N06` (wmod `wpn_foton.carga`); `IGN-ART-M01-N07` (perk `ign_telemetro`); `IGN-ART-M01-N09` (perk `jefe_expuesto`); `IGN-ART-M01-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué es «objetivo designado», qué marca recibe y su duración.

**Dependencia que necesita.** nodo `IGN-ART-M01-N07` Mutación: Lanza de Fotones / Telémetro (con motor); arma equipada: Flecha. Sistema afectado: Flecha Certera + Lanza de Fotones (mutación IGN-ART-M01-N07, Telémetro).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 11852), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_flecha` (Flecha Certera; `data/armas.json` l. 25; patrón `scripts/armas/patrones/proyectil.gd`); `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Reutilizar el sistema de marcas (Marca de Caza o meta del enemigo) cuando diseño defina la marca y la duración.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M01-N07` Mutación: Lanza de Fotones / Telémetro (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M01-N07` Mutación: Lanza de Fotones / Telémetro (con motor); `IGN-ART-M01-N09` Notable: Telémetro (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-ART-M01-N09` Notable: Telémetro (con motor).

<a id="ign-art-m02-n09"></a>
#### 36. `IGN-ART-M02-N09` · Notable: Cañón de brecha

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M02 · Cañón de brecha |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1189):

> IGN-ART-M02-N09 | Notable: Cañón de brecha | Notable | 2 | Meteorito impactando nido interrumpe su generación 2 s. | M02-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 12113) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Nidos destruibles en misiones (objetivos).
- Lo que no existe: Generación de enemigos por nido que se pueda pausar; impacto de meteoro sobre nido.
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M02-N01` (mod `dmg_impacto`); `IGN-ART-M02-N02` (mod `dmg_area`); `IGN-ART-M02-N03` (mod `dmg_vs_elite`); `IGN-ART-M02-N04` (perk `vel_pesados`); `IGN-ART-M02-N05` (wmod `wpn_meteoro.damage`); `IGN-ART-M02-N06` (mod `dmg_vs_nido`); `IGN-ART-M02-N07` (perk `ign_meteoro_concentra`); `IGN-ART-M02-N08` (wmod `wpn_meteoro.cae_en_pozo`); `IGN-ART-M02-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Cómo genera enemigos un nido y qué es «interrumpir su generación».

**Dependencia que necesita.** nodo `IGN-ART-M02-N08` Sinergia: Cañón de brecha (con motor); IGN-ART-M02-N07 (mutación de la constelación). Sistema afectado: Meteoros (Lluvia de Meteoros) contra nidos.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 12113), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_meteoro` (Lluvia de Meteoros; `data/armas.json` l. 333; patrón `scripts/armas/patrones/impacto.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Exponer en el nido un temporizador de generación con pausa(s) cuando exista la regla de generación.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M02-N08` Sinergia: Cañón de brecha (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M02-N08` Sinergia: Cañón de brecha (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-art-m06-n09"></a>
#### 37. `IGN-ART-M06-N09` · Notable: Fuego de saturación

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M06 · Fuego de saturación |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1229):

> IGN-ART-M06-N09 | Notable: Fuego de saturación | Notable | 2 | Una ráfaga completa sobre jefe marca su armadura +5 % daño recibido 2 s. | M06-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 13100) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Saturación provisional (INC-07 «saturacion»).
- Lo que no existe: «Ráfaga completa» (la Carabina dispara pulsos sueltos).
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M06-N01` (mod `dmg_impacto`); `IGN-ART-M06-N02` (mod `dmg_area`); `IGN-ART-M06-N03` (mod `dmg_vs_elite`); `IGN-ART-M06-N04` (perk `vel_pesados`); `IGN-ART-M06-N05` (wmod `wpn_pulsar.calor_max`); `IGN-ART-M06-N06` (wmod `wpn_pulsar.range`); `IGN-ART-M06-N07` (wmod `wpn_pulsar.saturacion`, wmod `wpn_pulsar.sat_perf_cada`); `IGN-ART-M06-N08` (wmod `wpn_pulsar.pulso_baliza`); `IGN-ART-M06-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Número de pulsos y ventana que forman una «ráfaga completa».

**Dependencia que necesita.** nodo `IGN-ART-M06-N08` Sinergia: Fuego de saturación (con motor); IGN-ART-M06-N07 (mutación de la constelación). Sistema afectado: Carabina de Pulsos (mutación Fuego de saturación).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 13100), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Contador de pulsos por objetivo en una ventana; aplicar la marca de armadura al completarlo.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M06-N08` Sinergia: Fuego de saturación (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M06-N08` Sinergia: Fuego de saturación (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-art-m07-n08"></a>
#### 38. `IGN-ART-M07-N08` · Sinergia: Artillería móvil

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M07 · Artillería móvil |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1238):

> IGN-ART-M07-N08 | Sinergia: Artillería móvil | Sinergia | 2 | Si tienes Meteoros, marcador puede atraer uno de sus impactos laterales. | M07-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 13318) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Marcador de la embestida (IGN-ART-M07-N07).
- Lo que no existe: «Impactos laterales» de los Meteoros (cada meteorito cae en un punto).
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M07-N01` (mod `dmg_impacto`); `IGN-ART-M07-N02` (mod `dmg_area`); `IGN-ART-M07-N03` (mod `dmg_vs_elite`); `IGN-ART-M07-N04` (perk `vel_pesados`); `IGN-ART-M07-N05` (perk `kae_hoja`); `IGN-ART-M07-N06` (perk `ign_marcador_dano`); `IGN-ART-M07-N07` (perk `ign_marcador`); `IGN-ART-M07-N09` (perk `ign_marcador_limpio`); `IGN-ART-M07-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué son los impactos laterales y cuántos atrae el marcador.

**Dependencia que necesita.** nodo `IGN-ART-M07-N07` Mutación: Lanza de Carga / Artillería móvil (con motor); arma equipada: Meteoros. Sistema afectado: Lanza de Carga (marcador) + Lluvia de Meteoros.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 13318), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_meteoro` (Lluvia de Meteoros; `data/armas.json` l. 333; patrón `scripts/armas/patrones/impacto.gd`); `wpn_lanza` (Lanza de Carga; `data/armas.json` l. 376; patrón `scripts/armas/patrones/estocada.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Desviar el punto de caída del meteoro hacia el marcador cuando se defina el impacto lateral.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M07-N07` Mutación: Lanza de Carga / Artillería móvil (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M07-N07` Mutación: Lanza de Carga / Artillería móvil (con motor); `IGN-ART-M07-N09` Notable: Artillería móvil (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-ART-M07-N09` Notable: Artillería móvil (con motor).

<a id="ign-art-m08-n09"></a>
#### 39. `IGN-ART-M08-N09` · Clave: Disparo de demolición

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M08 · Disparo de demolición |
| Posición y tipo | N09 · Clave (Biblia: «Clave»); coste 4 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1249):

> IGN-ART-M08-N09 | Clave: Disparo de demolición | Clave | 4 | NODO CLAVE. CLAVE Artillería: un objetivo empujado contra pared recibe +20 % daño de la siguiente explosión, CD 5 s. | M08-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 13578) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 4 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Empujes (impulso de enemigos) y explosiones.
- Lo que no existe: Detección de «empujado contra pared».
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M08-N01` (mod `dmg_impacto`); `IGN-ART-M08-N02` (mod `dmg_area`); `IGN-ART-M08-N03` (mod `dmg_vs_elite`); `IGN-ART-M08-N04` (perk `vel_pesados`); `IGN-ART-M08-N05` (wmod `wpn_crio.granada_r`); `IGN-ART-M08-N06` (mod `dmg_vs_elite`); `IGN-ART-M08-N07` (wmod `wpn_crio.choque`); `IGN-ART-M08-N08` (perk `ign_granada_onda`); `IGN-ART-M08-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Condición exacta de «contra pared» (distancia o colisión durante el empuje).

**Dependencia que necesita.** nodo `IGN-ART-M08-N08` Sinergia: Disparo de demolición (con motor); IGN-ART-M08-N07 (mutación de la constelación). Sistema afectado: Explosiones de Ignar (Artillería) y empujes.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 13578), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Detectar colisión con muro durante el impulso del enemigo y guardar una marca temporal.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M08-N08` Sinergia: Disparo de demolición (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M08-N08` Sinergia: Disparo de demolición (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-art-m09-n06"></a>
#### 40. `IGN-ART-M09-N06` · Maestría: Lente de impacto

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M09 · Lente de impacto |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1256):

> IGN-ART-M09-N06 | Maestría: Lente de impacto | Medio | 2 | +4 % precisión de impactos | M09-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 13741) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Proyector con pozo y núcleo.
- Lo que no existe: Apertura o dispersión del Proyector (no hay «precisión» que mejorar).
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M09-N01` (mod `dmg_impacto`); `IGN-ART-M09-N02` (mod `dmg_area`); `IGN-ART-M09-N03` (mod `dmg_vs_elite`); `IGN-ART-M09-N04` (perk `vel_pesados`); `IGN-ART-M09-N05` (wmod `wpn_graviton.duration`); `IGN-ART-M09-N07` (wmod `wpn_graviton.reticulo`); `IGN-ART-M09-N08` (perk `ign_foton_ancla`); `IGN-ART-M09-N09` (perk `ign_aclaracion`); `IGN-ART-M09-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué parámetro mejora «+4 % precisión de impactos».

**Dependencia que necesita.** nodo `IGN-ART-M09-N05` Técnica: Lente de impacto (con motor). Sistema afectado: Proyector de Singularidades.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 13741), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Asignar el % al parámetro que diseño indique (wmods).

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M09-N05` Técnica: Lente de impacto (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M09-N05` Técnica: Lente de impacto (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-art-m11-n07"></a>
#### 41. `IGN-ART-M11-N07` · Mutación: Tótem de Tormenta / Núcleo de asedio

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M11 · Núcleo de asedio |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1277):

> IGN-ART-M11-N07 | Mutación: Tótem de Tormenta / Núcleo de asedio | Mutación de arma | 2 | Tótem sobre estructura dispara a la estructura cada 1 s y causa 2× daño; daño a enemigos −10 %. [Arma objetivo: Tótem de Tormenta; grupo de exclusividad: Tótem de Tormenta / patrón principal.] | M11-N05

Arma objetivo según la Biblia: «Tótem de Tormenta»; grupo de exclusividad: «Tótem de Tormenta / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 14251) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Estructuras/nidos de misión.
- Lo que no existe: Estructuras como objetivo del Tótem; colocación «sobre estructura».
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M11-N01` (mod `dmg_impacto`); `IGN-ART-M11-N02` (mod `dmg_area`); `IGN-ART-M11-N03` (mod `dmg_vs_elite`); `IGN-ART-M11-N04` (perk `vel_pesados`); `IGN-ART-M11-N05` (wmod `wpn_totem.duration`); `IGN-ART-M11-N06` (mod `dmg_vs_nido`); `IGN-ART-M11-N08` (perk `ign_mina_totem`); `IGN-ART-M11-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué estructuras cuentan y a qué distancia está «sobre».

**Dependencia que necesita.** nodo `IGN-ART-M11-N05` Técnica: Núcleo de asedio (con motor). Sistema afectado: Tótem de Tormenta contra estructuras.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 14251), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Hacer de las estructuras objetivos del Tótem cuando se definan.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M11-N05` Técnica: Núcleo de asedio (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M11-N05` Técnica: Núcleo de asedio (con motor); `IGN-ART-M11-N08` Sinergia: Núcleo de asedio (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-ART-M11-N08` Sinergia: Núcleo de asedio (con motor).

<a id="ign-art-m11-n09"></a>
#### 42. `IGN-ART-M11-N09` · Notable: Núcleo de asedio

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M11 · Núcleo de asedio |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | otra (`O`) |
| Estado | contradicción entre documentos |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1279):

> IGN-ART-M11-N09 | Notable: Núcleo de asedio | Notable | 2 | Destruir nido con tótem recupera una carga de la Carabina. | M11-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 14293) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Calor de la Carabina.
- Lo que no existe: «Carga» de la Carabina: la Biblia le da calor (cargador térmico), no cargas.
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M11-N01` (mod `dmg_impacto`); `IGN-ART-M11-N02` (mod `dmg_area`); `IGN-ART-M11-N03` (mod `dmg_vs_elite`); `IGN-ART-M11-N04` (perk `vel_pesados`); `IGN-ART-M11-N05` (wmod `wpn_totem.duration`); `IGN-ART-M11-N06` (mod `dmg_vs_nido`); `IGN-ART-M11-N08` (perk `ign_mina_totem`); `IGN-ART-M11-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Dos documentos se contradicen. «Carga» de la Carabina: la Biblia le da calor (cargador térmico), no cargas.

**Dato que falta.** Qué es «recuperar una carga» en un arma de calor; depende de IGN-ART-M11-N07.

**Dependencia que necesita.** nodo `IGN-ART-M11-N08` Sinergia: Núcleo de asedio (con motor); IGN-ART-M11-N07 (mutación de la constelación). Sistema afectado: Tótem + Carabina de Pulsos.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 14293), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`); `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Traducir a enfriamiento cuando diseño lo confirme.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M11-N08` Sinergia: Núcleo de asedio (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M11-N08` Sinergia: Núcleo de asedio (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-art-m12-n09"></a>
#### 43. `IGN-ART-M12-N09` · Firma: Batería de artillería

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Artillería (`ART`) |
| Constelación | M12 · Batería de artillería |
| Posición y tipo | N09 · Firma (Biblia: «Firma»); coste 5 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1289):

> IGN-ART-M12-N09 | Firma: Batería de artillería | Firma | 5 | NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Artillería: una vez cada 30 s el ataque secundario designa una salva de 3 impactos; cada impacto tiene aviso mínimo de 0,8 s. | M12-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 14531) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 5 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Secundaria División del Rayo Prismático.
- Lo que no existe: Salva de 3 impactos; botón para lanzarla.
- Nodos de la misma constelación que sí tienen motor: `IGN-ART-M12-N01` (mod `dmg_impacto`); `IGN-ART-M12-N02` (mod `dmg_area`); `IGN-ART-M12-N03` (mod `dmg_vs_elite`); `IGN-ART-M12-N04` (perk `vel_pesados`); `IGN-ART-M12-N05` (wmod `wpn_rayo.damage`); `IGN-ART-M12-N06` (wmod `wpn_rayo.duration`); `IGN-ART-M12-N07` (perk `ign_haz_impacto`); `IGN-ART-M12-N08` (perk `ign_crater_haz`); `IGN-ART-M12-N10` (mod `dmg_impacto`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Daño, radio y forma de la salva; qué botón la lanza (la secundaria ya es División).

**Dependencia que necesita.** nodo `IGN-ART-M12-N08` Sinergia: Batería de artillería (con motor); IGN-ART-M12-N07 (mutación de la constelación). Sistema afectado: Rayo Prismático (secundaria) — firma Artillería.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 14531), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_rayo` (Rayo Prismático; `data/armas.json` l. 163; patrón `scripts/armas/patrones/haz.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Reutilizar caídas avisadas (patrón meteoro) con las cifras que dé diseño.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-ART-M12-N08` Sinergia: Batería de artillería (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-ART-M12-N08` Sinergia: Batería de artillería (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-fus-m01-n08"></a>
#### 44. `IGN-FUS-M01-N08` · Sinergia: Bobina híbrida

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Fusión (`FUS`) |
| Constelación | M01 · Bobina híbrida |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1301):

> IGN-FUS-M01-N08 | Sinergia: Bobina híbrida | Sinergia | 2 | Si tienes Chispa, salto de pulso y cadena comparten una marca, no daño. | M01-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 14756) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cadena de la Chispa.
- Lo que no existe: «Salto de pulso» (la Carabina no salta).
- Nodos de la misma constelación que sí tienen motor: `IGN-FUS-M01-N01` (mod `dmg_energia`); `IGN-FUS-M01-N02` (mod `dmg_lightning`, mod `dmg_arcane`); `IGN-FUS-M01-N03` (wmod `wpn_pulsar.enfria`); `IGN-FUS-M01-N04` (perk `kae_hoja`); `IGN-FUS-M01-N05` (wmod `wpn_pulsar.enfria`); `IGN-FUS-M01-N06` (mod `dmg_lightning`); `IGN-FUS-M01-N07` (perk `ign_pulso_rayo`); `IGN-FUS-M01-N09` (perk `ign_purga_escudo`); `IGN-FUS-M01-N10` (mod `dmg_energia`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué es el salto de pulso y qué marca comparten pulso y cadena.

**Dependencia que necesita.** nodo `IGN-FUS-M01-N07` Mutación: Carabina de Pulsos / Bobina híbrida (con motor); arma equipada: Chispa. Sistema afectado: Carabina de Pulsos + Chispa Encadenada.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 14756), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Marca compartida en el enemigo cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-FUS-M01-N07` Mutación: Carabina de Pulsos / Bobina híbrida (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-FUS-M01-N07` Mutación: Carabina de Pulsos / Bobina híbrida (con motor); `IGN-FUS-M01-N09` Notable: Bobina híbrida (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-FUS-M01-N09` Notable: Bobina híbrida (con motor).

<a id="ign-fus-m02-n09"></a>
#### 45. `IGN-FUS-M02-N09` · Notable: Núcleo prismático

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Fusión (`FUS`) |
| Constelación | M02 · Núcleo prismático |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1312):

> IGN-FUS-M02-N09 | Notable: Núcleo prismático | Notable | 2 | Al cambiar de elemento, el haz aplica una marca distinta, no pila doble. | M02-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 15032) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Mutación de elemento del haz (IGN-FUS-M02-N07).
- Lo que no existe: Marcas por elemento del haz.
- Nodos de la misma constelación que sí tienen motor: `IGN-FUS-M02-N01` (mod `dmg_energia`); `IGN-FUS-M02-N02` (mod `dmg_lightning`, mod `dmg_arcane`); `IGN-FUS-M02-N03` (wmod `wpn_pulsar.enfria`); `IGN-FUS-M02-N04` (perk `kae_hoja`); `IGN-FUS-M02-N05` (wmod `wpn_rayo.damage`); `IGN-FUS-M02-N06` (wmod `wpn_rayo.radius`); `IGN-FUS-M02-N07` (wmod `wpn_rayo.prisma_totem`); `IGN-FUS-M02-N08` (perk `ign_haz_baliza`); `IGN-FUS-M02-N10` (mod `dmg_energia`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Efecto y duración de la «marca distinta» de cada elemento.

**Dependencia que necesita.** nodo `IGN-FUS-M02-N08` Sinergia: Núcleo prismático (con motor); IGN-FUS-M02-N07 (mutación de la constelación). Sistema afectado: Rayo Prismático (cambio de elemento).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 15032), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_rayo` (Rayo Prismático; `data/armas.json` l. 163; patrón `scripts/armas/patrones/haz.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Tabla elemento → marca en datos.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-FUS-M02-N08` Sinergia: Núcleo prismático (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-FUS-M02-N08` Sinergia: Núcleo prismático (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-fus-m08-n09"></a>
#### 46. `IGN-FUS-M08-N09` · Clave: Plasma estable

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Fusión (`FUS`) |
| Constelación | M08 · Plasma estable |
| Posición y tipo | N09 · Clave (Biblia: «Clave»); coste 4 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1372):

> IGN-FUS-M08-N09 | Clave: Plasma estable | Clave | 4 | NODO CLAVE. CLAVE Fusión: sobrecarga del disco y Purga de Carabina pueden encadenarse; solo la primera activa explosión. | M08-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 16568) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 4 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Sobrecarga del Disco y Purga de la Carabina.
- Lo que no existe: Encadenado entre ambas.
- Nodos de la misma constelación que sí tienen motor: `IGN-FUS-M08-N01` (mod `dmg_energia`); `IGN-FUS-M08-N02` (mod `dmg_lightning`, mod `dmg_arcane`); `IGN-FUS-M08-N03` (wmod `wpn_pulsar.enfria`); `IGN-FUS-M08-N04` (perk `kae_hoja`); `IGN-FUS-M08-N05` (wmod `wpn_sierra.duration`); `IGN-FUS-M08-N06` (wmod `wpn_sierra.damage`); `IGN-FUS-M08-N07` (perk `ign_disco_energia`); `IGN-FUS-M08-N08` (wmod `wpn_pulsar.calor`); `IGN-FUS-M08-N10` (mod `dmg_energia`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Ventana de tiempo, qué se dispara y qué explosión se evita.

**Dependencia que necesita.** nodo `IGN-FUS-M08-N08` Sinergia: Plasma estable (con motor); IGN-FUS-M08-N07 (mutación de la constelación). Sistema afectado: Disco de Plasma (sobrecarga) + Carabina (Purga).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 16568), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_sierra` (Disco de Plasma; `data/armas.json` l. 608; patrón `scripts/armas/patrones/sierra.gd`); `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Evento compartido con ventana cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-FUS-M08-N08` Sinergia: Plasma estable (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-FUS-M08-N08` Sinergia: Plasma estable (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-fus-m09-n09"></a>
#### 47. `IGN-FUS-M09-N09` · Notable: Circuito de drones

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Fusión (`FUS`) |
| Constelación | M09 · Circuito de drones |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1382):

> IGN-FUS-M09-N09 | Notable: Circuito de drones | Notable | 2 | La muerte de un drone devuelve 1 % energía al arma con recurso más bajo, CD 6 s. | M09-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 16820) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Muerte de drones (vida provisional INC-07).
- Lo que no existe: Unidad común de «energía» entre calor, cargas, cartuchos y energía.
- Nodos de la misma constelación que sí tienen motor: `IGN-FUS-M09-N01` (mod `dmg_energia`); `IGN-FUS-M09-N02` (mod `dmg_lightning`, mod `dmg_arcane`); `IGN-FUS-M09-N03` (wmod `wpn_pulsar.enfria`); `IGN-FUS-M09-N04` (perk `kae_hoja`); `IGN-FUS-M09-N05` (wmod `wpn_enjambre.speed`); `IGN-FUS-M09-N06` (mod `duration_pct`); `IGN-FUS-M09-N07` (wmod `wpn_enjambre.triangulo`); `IGN-FUS-M09-N08` (wmod `wpn_enjambre.tot_vel`); `IGN-FUS-M09-N10` (mod `dmg_energia`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué es 1 % de recurso en cada arma y cuál es «el más bajo».

**Dependencia que necesita.** nodo `IGN-FUS-M09-N08` Sinergia: Circuito de drones (con motor); IGN-FUS-M09-N07 (mutación de la constelación). Sistema afectado: Enjambre (muerte de dron) y recursos de armas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 16820), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_enjambre` (Enjambre; `data/armas.json` l. 397; patrón `scripts/armas/patrones/enjambre.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Función de recurso normalizado por arma cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-FUS-M09-N08` Sinergia: Circuito de drones (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-FUS-M09-N08` Sinergia: Circuito de drones (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-fus-m12-n09"></a>
#### 48. `IGN-FUS-M12-N09` · Firma: Matriz de fusión

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Fusión (`FUS`) |
| Constelación | M12 · Matriz de fusión |
| Posición y tipo | N09 · Firma (Biblia: «Firma»); coste 5 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1412):

> IGN-FUS-M12-N09 | Firma: Matriz de fusión | Firma | 5 | NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Fusión: habilidad de Ignar crea un núcleo que alterna fuego/rayo/arcano; cada fase tiene un aviso visual y nunca aplica los tres estados a la vez. | M12-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 17573) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 5 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Habilidades de héroe.
- Lo que no existe: Núcleo de tres fases.
- Nodos de la misma constelación que sí tienen motor: `IGN-FUS-M12-N01` (mod `dmg_energia`); `IGN-FUS-M12-N02` (mod `dmg_lightning`, mod `dmg_arcane`); `IGN-FUS-M12-N03` (wmod `wpn_pulsar.enfria`); `IGN-FUS-M12-N04` (perk `kae_hoja`); `IGN-FUS-M12-N05` (mod `dmg_arcane`); `IGN-FUS-M12-N06` (wmod `zona.duration`); `IGN-FUS-M12-N07` (perk `ign_implosion`); `IGN-FUS-M12-N08` (perk `ign_implosion_crater`); `IGN-FUS-M12-N10` (mod `dmg_energia`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué habilidad lo crea, duración, daño y duración de cada fase.

**Dependencia que necesita.** nodo `IGN-FUS-M12-N08` Sinergia: Matriz de fusión (con motor); IGN-FUS-M12-N07 (mutación de la constelación). Sistema afectado: Habilidad de Ignar — firma Fusión.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 17573), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Zona con ciclo de elementos cuando lleguen las cifras.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-FUS-M12-N08` Sinergia: Matriz de fusión (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-FUS-M12-N08` Sinergia: Matriz de fusión (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-inc-m03-n06"></a>
#### 49. `IGN-INC-M03-N06` · Maestría: Corazón incandescente

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M03 · Corazón incandescente |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1073):

> IGN-INC-M03-N06 | Maestría: Corazón incandescente | Medio | 2 | +4 % duración de brasas | M03-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 9382) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Orbes (permanentes).
- Lo que no existe: «Duración de brasas».
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M03-N01` (mod `dmg_fire`); `IGN-INC-M03-N02` (mod `dmg_fire`); `IGN-INC-M03-N03` (mod `dur_burn`); `IGN-INC-M03-N04` (wmod `todas.burst_radius`); `IGN-INC-M03-N05` (wmod `wpn_orbes.damage`); `IGN-INC-M03-N07` (wmod `wpn_orbes.separa`); `IGN-INC-M03-N08` (perk `ign_orbe_chispa`); `IGN-INC-M03-N09` (perk `ign_marca_termica`); `IGN-INC-M03-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué brasas alarga (los Orbes no tienen duración).

**Dependencia que necesita.** nodo `IGN-INC-M03-N05` Técnica: Corazón incandescente (con motor). Sistema afectado: Orbes de Brasa.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 9382), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_orbes` (Orbes de Brasa; `data/armas.json` l. 113; patrón `scripts/armas/patrones/orbital.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Aplicar a la duración que diseño señale.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M03-N05` Técnica: Corazón incandescente (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M03-N05` Técnica: Corazón incandescente (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-inc-m05-n08"></a>
#### 50. `IGN-INC-M05-N08` · Sinergia: Núcleo de plasma

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M05 · Núcleo de plasma |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1095):

> IGN-INC-M05-N08 | Sinergia: Núcleo de plasma | Sinergia | 2 | Si tienes Orbes, el estallido genera una brasa orbital durante 1 s. | M05-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 9938) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Orbes y estallido de la mutación.
- Lo que no existe: «Brasa orbital».
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M05-N01` (mod `dmg_fire`); `IGN-INC-M05-N02` (mod `dmg_fire`); `IGN-INC-M05-N03` (mod `dur_burn`); `IGN-INC-M05-N04` (wmod `todas.burst_radius`); `IGN-INC-M05-N05` (wmod `wpn_foton.damage`); `IGN-INC-M05-N06` (wmod `wpn_saeta.crit_mult`, wmod `wpn_orbes.crit_mult`, wmod `wpn_bola.crit_mult`, wmod `wpn_meteoro.crit_mult`, wmod `wpn_foton.crit_mult`); `IGN-INC-M05-N07` (perk `ign_foton_plasma`); `IGN-INC-M05-N09` (perk `ign_foton_quema`); `IGN-INC-M05-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Daño, radio de órbita y qué es la brasa (¿un orbe temporal?).

**Dependencia que necesita.** nodo `IGN-INC-M05-N07` Mutación: Lanza de Fotones / Núcleo de plasma (con motor); arma equipada: Orbes. Sistema afectado: Orbes de Brasa (estallido).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 9938), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_orbes` (Orbes de Brasa; `data/armas.json` l. 113; patrón `scripts/armas/patrones/orbital.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Orbe temporal en orbital.gd cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M05-N07` Mutación: Lanza de Fotones / Núcleo de plasma (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M05-N07` Mutación: Lanza de Fotones / Núcleo de plasma (con motor); `IGN-INC-M05-N09` Notable: Núcleo de plasma (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M05-N09` Notable: Núcleo de plasma (con motor).

<a id="ign-inc-m07-n07"></a>
#### 51. `IGN-INC-M07-N07` · Mutación: Escopeta Criogénica (variante térmica) / Fuego de cobertura

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M07 · Fuego de cobertura |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1114):

> IGN-INC-M07-N07 | Mutación: Escopeta Criogénica (variante térmica) / Fuego de cobertura | Mutación de arma | 2 | Los nodos convierten 1 de cada 4 disparos en carga térmica: 4 esquirlas, sin congelación, 80 % daño. [Arma objetivo: Escopeta Criogénica (variante térmica); grupo de exclusividad: Escopeta Criogénica (variante térmica) / patrón principal.] | M07-N05

Arma objetivo según la Biblia: «Escopeta Criogénica (variante térmica)»; grupo de exclusividad: «Escopeta Criogénica (variante térmica) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 10397) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante térmica de la Escopeta Criogénica seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: Escopeta Criogénica.
- Lo que no existe: Variante térmica (sin ID antiguo ni fila en la tabla de migración §3).
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M07-N01` (mod `dmg_fire`); `IGN-INC-M07-N02` (mod `dmg_fire`); `IGN-INC-M07-N03` (mod `dur_burn`); `IGN-INC-M07-N04` (wmod `todas.burst_radius`); `IGN-INC-M07-N05` (wmod `wpn_crio.damage`); `IGN-INC-M07-N06` (mod `resist_fire`); `IGN-INC-M07-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la variante y cómo se selecciona.

**Dependencia que necesita.** nodo `IGN-INC-M07-N05` Técnica: Fuego de cobertura (con motor). Sistema afectado: Escopeta Criogénica (variante térmica).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 10397), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M07-N05` Técnica: Fuego de cobertura (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M07-N05` Técnica: Fuego de cobertura (con motor); `IGN-INC-M07-N08` Sinergia: Fuego de cobertura (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M07-N08` Sinergia: Fuego de cobertura (sin motor).

<a id="ign-inc-m07-n08"></a>
#### 52. `IGN-INC-M07-N08` · Sinergia: Fuego de cobertura

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M07 · Fuego de cobertura |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1115):

> IGN-INC-M07-N08 | Sinergia: Fuego de cobertura | Sinergia | 2 | Si tienes Saeta, la carga térmica deja una mecha al impactar. | M07-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 10416) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Mecha de la Saeta.
- Lo que no existe: Carga térmica (depende de IGN-INC-M07-N07).
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M07-N01` (mod `dmg_fire`); `IGN-INC-M07-N02` (mod `dmg_fire`); `IGN-INC-M07-N03` (mod `dur_burn`); `IGN-INC-M07-N04` (wmod `todas.burst_radius`); `IGN-INC-M07-N05` (wmod `wpn_crio.damage`); `IGN-INC-M07-N06` (mod `resist_fire`); `IGN-INC-M07-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** La ficha de la variante térmica.

**Dependencia que necesita.** nodo `IGN-INC-M07-N07` Mutación: Escopeta Criogénica (variante térmica) / Fuego de cobertura (sin motor); arma equipada: Saeta. Sistema afectado: Escopeta Criogénica (variante térmica) + Saeta Ígnea.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 10416), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_saeta` (Saeta Ígnea; `data/armas.json` l. 3; patrón `scripts/armas/patrones/proyectil.gd`); `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M07-N07` Mutación: Escopeta Criogénica (variante térmica) / Fuego de cobertura (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M07-N07` Mutación: Escopeta Criogénica (variante térmica) / Fuego de cobertura (sin motor); `IGN-INC-M07-N09` Notable: Fuego de cobertura (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M07-N09` Notable: Fuego de cobertura (sin motor).

<a id="ign-inc-m07-n09"></a>
#### 53. `IGN-INC-M07-N09` · Notable: Fuego de cobertura

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M07 · Fuego de cobertura |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1116):

> IGN-INC-M07-N09 | Notable: Fuego de cobertura | Notable | 2 | Alternar tiro criogénico y térmico aplica Expuesto +8 % daño durante 2 s. | M07-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 10433) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Estado Expuesto.
- Lo que no existe: Tiro térmico (depende de IGN-INC-M07-N07).
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M07-N01` (mod `dmg_fire`); `IGN-INC-M07-N02` (mod `dmg_fire`); `IGN-INC-M07-N03` (mod `dur_burn`); `IGN-INC-M07-N04` (wmod `todas.burst_radius`); `IGN-INC-M07-N05` (wmod `wpn_crio.damage`); `IGN-INC-M07-N06` (mod `resist_fire`); `IGN-INC-M07-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** La ficha de la variante térmica.

**Dependencia que necesita.** nodo `IGN-INC-M07-N08` Sinergia: Fuego de cobertura (sin motor); IGN-INC-M07-N07 (mutación de la constelación). Sistema afectado: Escopeta Criogénica (variante térmica).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 10433), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M07-N08` Sinergia: Fuego de cobertura (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M07-N08` Sinergia: Fuego de cobertura (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-inc-m08-n08"></a>
#### 54. `IGN-INC-M08-N08` · Sinergia: Llamarada orbital

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M08 · Llamarada orbital |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1125):

> IGN-INC-M08-N08 | Sinergia: Llamarada orbital | Sinergia | 2 | Si tienes Vórtice, el centro gravitatorio retiene la nube de fuego 0,5 s más. | M08-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 10647) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Colapso con detonación de quemaduras (IGN-INC-M08-N07).
- Lo que no existe: «Nube de fuego» persistente del Colapso (su explosión es instantánea).
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M08-N01` (mod `dmg_fire`); `IGN-INC-M08-N02` (mod `dmg_fire`); `IGN-INC-M08-N03` (mod `dur_burn`); `IGN-INC-M08-N04` (wmod `todas.burst_radius`); `IGN-INC-M08-N05` (wmod `wpn_graviton.burst_pct`); `IGN-INC-M08-N06` (wmod `zona.duration`); `IGN-INC-M08-N07` (perk `ign_colapso_quema`); `IGN-INC-M08-N09` (perk `ign_escoltas`); `IGN-INC-M08-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué nube de fuego queda, su duración y radio.

**Dependencia que necesita.** nodo `IGN-INC-M08-N07` Mutación: Proyector de Singularidades / Llamarada orbital (con motor); arma equipada: Vórtice. Sistema afectado: Proyector (Colapso) + Vórtice.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 10647), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_vortice` (Vórtice; `data/armas.json` l. 354; patrón `scripts/armas/patrones/vortice.gd`); `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Zona de fuego al colapsar cuando se defina; retención por el vórtice ya existe para nubes (vortice_nube).

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M08-N07` Mutación: Proyector de Singularidades / Llamarada orbital (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M08-N07` Mutación: Proyector de Singularidades / Llamarada orbital (con motor); `IGN-INC-M08-N09` Clave: Llamarada orbital (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M08-N09` Clave: Llamarada orbital (con motor).

<a id="ign-inc-m09-n08"></a>
#### 55. `IGN-INC-M09-N08` · Sinergia: Oxígeno robado

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M09 · Oxígeno robado |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | visual/decisión de diseño (`D`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1135):

> IGN-INC-M09-N08 | Sinergia: Oxígeno robado | Sinergia | 2 | Si tienes Minas, nube incendiaria revela minas con un brillo visible. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 10886) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas siempre visibles.
- Lo que no existe: Minas ocultas que revelar.
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M09-N01` (mod `dmg_fire`); `IGN-INC-M09-N02` (mod `dmg_fire`); `IGN-INC-M09-N03` (mod `dur_burn`); `IGN-INC-M09-N04` (wmod `todas.burst_radius`); `IGN-INC-M09-N05` (wmod `wpn_frasco.radius`); `IGN-INC-M09-N06` (perk `kae_dano_cond`); `IGN-INC-M09-N07` (perk `ign_humo`); `IGN-INC-M09-N09` (perk `ign_combustion`); `IGN-INC-M09-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Solo cambia lo que se ve, o depende de una decisión de diseño.

**Dato que falta.** Confirmar si es solo arte (brillo) o si hay minas ocultas.

**Dependencia que necesita.** nodo `IGN-INC-M09-N07` Mutación: Frasco de Ponzoña / Oxígeno robado (con motor); arma equipada: Minas. Sistema afectado: Frasco (nube incendiaria) + Minas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 10886), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`); `wpn_frasco` (Frasco de Ponzoña; `data/armas.json` l. 206; patrón `scripts/armas/patrones/frasco.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Efecto visual en la nube; sin cambio de reglas.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M09-N07` Mutación: Frasco de Ponzoña / Oxígeno robado (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M09-N07` Mutación: Frasco de Ponzoña / Oxígeno robado (con motor); `IGN-INC-M09-N09` Notable: Oxígeno robado (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M09-N09` Notable: Oxígeno robado (con motor).

<a id="ign-inc-m11-n08"></a>
#### 56. `IGN-INC-M11-N08` · Sinergia: Llama de asedio

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M11 · Llama de asedio |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | visual/decisión de diseño (`D`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1155):

> IGN-INC-M11-N08 | Sinergia: Llama de asedio | Sinergia | 2 | Si tienes Meteoros, las minas del cráter detonan con señal luminosa. | M11-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 11394) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas y cráteres.
- Lo que no existe: «Señal luminosa»; «minas del cráter».
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M11-N01` (mod `dmg_fire`); `IGN-INC-M11-N02` (mod `dmg_fire`); `IGN-INC-M11-N03` (mod `dur_burn`); `IGN-INC-M11-N04` (wmod `todas.burst_radius`); `IGN-INC-M11-N05` (mod `dmg_vs_nido`); `IGN-INC-M11-N06` (wmod `wpn_minas.armado_pct`); `IGN-INC-M11-N07` (wmod `wpn_minas.radius`, wmod `wpn_minas.damage`, wmod `wpn_minas.status`); `IGN-INC-M11-N09` (perk `ign_nido_llamarada`); `IGN-INC-M11-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Solo cambia lo que se ve, o depende de una decisión de diseño.

**Dato que falta.** Confirmar que es arte y qué son «las minas del cráter».

**Dependencia que necesita.** nodo `IGN-INC-M11-N07` Mutación: Minas Rúnicas / Llama de asedio (con motor); arma equipada: Meteoros. Sistema afectado: Minas + Lluvia de Meteoros.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 11394), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`); `wpn_meteoro` (Lluvia de Meteoros; `data/armas.json` l. 333; patrón `scripts/armas/patrones/impacto.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Efecto visual.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M11-N07` Mutación: Minas Rúnicas / Llama de asedio (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M11-N07` Mutación: Minas Rúnicas / Llama de asedio (con motor); `IGN-INC-M11-N09` Notable: Llama de asedio (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M11-N09` Notable: Llama de asedio (con motor).

<a id="ign-inc-m12-n06"></a>
#### 57. `IGN-INC-M12-N06` · Maestría: Sol de Vharos

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M12 · Sol de Vharos |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1163):

> IGN-INC-M12-N06 | Maestría: Sol de Vharos | Medio | 2 | +4 % área térmica | M12-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 11588) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_bola (arma antigua independiente).
- Lo que no existe: Variante seleccionable de la Saeta (Sol Moribundo).
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M12-N01` (mod `dmg_fire`); `IGN-INC-M12-N02` (mod `dmg_fire`); `IGN-INC-M12-N03` (mod `dur_burn`); `IGN-INC-M12-N04` (wmod `todas.burst_radius`); `IGN-INC-M12-N05` (perk `kae_hoja`); `IGN-INC-M12-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** «Área térmica» depende de la variante.

**Dependencia que necesita.** nodo `IGN-INC-M12-N05` Técnica: Sol de Vharos (con motor). Sistema afectado: Bola de Fuego (variante de Saeta Ígnea).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 11588), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_saeta` (Saeta Ígnea; `data/armas.json` l. 3; patrón `scripts/armas/patrones/proyectil.gd`); `wpn_bola` (Bola de Fuego; `data/armas.json` l. 136; patrón `scripts/armas/patrones/proyectil.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M12-N05` Técnica: Sol de Vharos (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M12-N05` Técnica: Sol de Vharos (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ign-inc-m12-n07"></a>
#### 58. `IGN-INC-M12-N07` · Mutación: Bola de Fuego (variante) / Sol de Vharos

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M12 · Sol de Vharos |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1164):

> IGN-INC-M12-N07 | Mutación: Bola de Fuego (variante) / Sol de Vharos | Mutación de arma | 2 | Saeta puede alternar a bola lenta de 150 % daño, radio 90 y CD +0,35 s. [Arma objetivo: Bola de Fuego (variante); grupo de exclusividad: Bola de Fuego (variante) / patrón principal.] | M12-N05

Arma objetivo según la Biblia: «Bola de Fuego (variante)»; grupo de exclusividad: «Bola de Fuego (variante) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 11604) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Bola de Fuego seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_bola.
- Lo que no existe: Variante seleccionable.
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M12-N01` (mod `dmg_fire`); `IGN-INC-M12-N02` (mod `dmg_fire`); `IGN-INC-M12-N03` (mod `dur_burn`); `IGN-INC-M12-N04` (wmod `todas.burst_radius`); `IGN-INC-M12-N05` (perk `kae_hoja`); `IGN-INC-M12-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la variante y su selección.

**Dependencia que necesita.** nodo `IGN-INC-M12-N05` Técnica: Sol de Vharos (con motor). Sistema afectado: Bola de Fuego (variante de Saeta Ígnea).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 11604), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_saeta` (Saeta Ígnea; `data/armas.json` l. 3; patrón `scripts/armas/patrones/proyectil.gd`); `wpn_bola` (Bola de Fuego; `data/armas.json` l. 136; patrón `scripts/armas/patrones/proyectil.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M12-N05` Técnica: Sol de Vharos (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M12-N05` Técnica: Sol de Vharos (con motor); `IGN-INC-M12-N08` Sinergia: Sol de Vharos (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M12-N08` Sinergia: Sol de Vharos (sin motor).

<a id="ign-inc-m12-n08"></a>
#### 59. `IGN-INC-M12-N08` · Sinergia: Sol de Vharos

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M12 · Sol de Vharos |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1165):

> IGN-INC-M12-N08 | Sinergia: Sol de Vharos | Sinergia | 2 | Si tienes Lanza de Fotones, bola puede ser perforada por el rayo y estallar al 80 %. | M12-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 11623) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_bola.
- Lo que no existe: Variante seleccionable.
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M12-N01` (mod `dmg_fire`); `IGN-INC-M12-N02` (mod `dmg_fire`); `IGN-INC-M12-N03` (mod `dur_burn`); `IGN-INC-M12-N04` (wmod `todas.burst_radius`); `IGN-INC-M12-N05` (perk `kae_hoja`); `IGN-INC-M12-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de IGN-INC-M12-N07.

**Dependencia que necesita.** nodo `IGN-INC-M12-N07` Mutación: Bola de Fuego (variante) / Sol de Vharos (sin motor); arma equipada: Lanza de Fotones. Sistema afectado: Bola de Fuego + Lanza de Fotones.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 11623), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_bola` (Bola de Fuego; `data/armas.json` l. 136; patrón `scripts/armas/patrones/proyectil.gd`); `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M12-N07` Mutación: Bola de Fuego (variante) / Sol de Vharos (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M12-N07` Mutación: Bola de Fuego (variante) / Sol de Vharos (sin motor); `IGN-INC-M12-N09` Firma: Sol de Vharos (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `IGN-INC-M12-N09` Firma: Sol de Vharos (sin motor).

<a id="ign-inc-m12-n09"></a>
#### 60. `IGN-INC-M12-N09` · Firma: Sol de Vharos

| Campo | Dato |
|---|---|
| Héroe | Ignar (`hero_ignar`) |
| Especialización (zona) | Incineración (`INC`) |
| Constelación | M12 · Sol de Vharos |
| Posición y tipo | N09 · Firma (Biblia: «Firma»); coste 5 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1166):

> IGN-INC-M12-N09 | Firma: Sol de Vharos | Firma | 5 | NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Incineración: habilidad Anillo de Llamas marca el suelo con 3 círculos de fuego seguro para el jugador; las bolas detonan todos los círculos al 60 %. | M12-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 11640) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 5 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Habilidades de héroe; wpn_bola.
- Lo que no existe: Habilidad «Anillo de Llamas» con círculos; variante Bola.
- Nodos de la misma constelación que sí tienen motor: `IGN-INC-M12-N01` (mod `dmg_fire`); `IGN-INC-M12-N02` (mod `dmg_fire`); `IGN-INC-M12-N03` (mod `dur_burn`); `IGN-INC-M12-N04` (wmod `todas.burst_radius`); `IGN-INC-M12-N05` (perk `kae_hoja`); `IGN-INC-M12-N10` (mod `dmg_fire`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Radio y duración de los círculos; depende de la variante.

**Dependencia que necesita.** nodo `IGN-INC-M12-N08` Sinergia: Sol de Vharos (sin motor); IGN-INC-M12-N07 (mutación de la constelación). Sistema afectado: Habilidad Anillo de Llamas + Bola de Fuego — firma Incineración.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 11640), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/ignar.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/ignar.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_bola` (Bola de Fuego; `data/armas.json` l. 136; patrón `scripts/armas/patrones/proyectil.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `IGN-INC-M12-N08` Sinergia: Sol de Vharos (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `IGN-INC-M12-N08` Sinergia: Sol de Vharos (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-egi-m02-n09"></a>
#### 61. `VES-EGI-M02-N09` · Notable: Cúpula fría

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M02 · Cúpula fría |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2173):

> VES-EGI-M02-N09 | Notable: Cúpula fría | Notable | 2 | Aliado/NPC dentro de cúpula recibe 8 % menos daño. | M02-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 35770) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cúpula como escudo del héroe.
- Lo que no existe: Cúpula como zona.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M02-N01` (mod `shield_pct`); `VES-EGI-M02-N02` (mod `shield_pct`); `VES-EGI-M02-N03` (mod `resist_proyectil`); `VES-EGI-M02-N04` (perk `ves_ajuste`); `VES-EGI-M02-N05` (wmod `wpn_aura.radius`); `VES-EGI-M02-N06` (perk `ves_ajuste`); `VES-EGI-M02-N07` (perk `ves_cupula`); `VES-EGI-M02-N08` (perk `ves_cupula_retroceso`); `VES-EGI-M02-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué es «dentro de la cúpula».

**Dependencia que necesita.** nodo `VES-EGI-M02-N08` Sinergia: Cúpula fría (con motor); VES-EGI-M02-N07 (mutación de la constelación). Sistema afectado: Cúpula fría (VES-EGI-M02-N07).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 35770), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M02-N08` Sinergia: Cúpula fría (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M02-N08` Sinergia: Cúpula fría (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-egi-m03-n07"></a>
#### 62. `VES-EGI-M03-N07` · Mutación: Proyector de Singularidades / Ancla protectora

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M03 · Ancla protectora |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2181):

> VES-EGI-M03-N07 | Mutación: Proyector de Singularidades / Ancla protectora | Mutación de arma | 2 | Ancla colocada sobre un aliado/NPC desvía proyectiles normales hacia su borde, no atrae al aliado. [Arma objetivo: Proyector de Singularidades; grupo de exclusividad: Proyector de Singularidades / patrón principal.] | M03-N05

Arma objetivo según la Biblia: «Proyector de Singularidades»; grupo de exclusividad: «Proyector de Singularidades / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 35958) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Ancla del Proyector; compañeros.
- Lo que no existe: Desvío de proyectiles al borde.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M03-N01` (mod `shield_pct`); `VES-EGI-M03-N02` (mod `shield_pct`); `VES-EGI-M03-N03` (mod `resist_proyectil`); `VES-EGI-M03-N04` (wmod `wpn_graviton.duration`); `VES-EGI-M03-N05` (perk `ves_ajuste`); `VES-EGI-M03-N06` (wmod `wpn_graviton.radius`); `VES-EGI-M03-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Distancia de anclaje y regla de desvío.

**Dependencia que necesita.** nodo `VES-EGI-M03-N05` Técnica: Ancla protectora (con motor). Sistema afectado: Proyector sobre aliado/NPC.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 35958), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M03-N05` Técnica: Ancla protectora (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M03-N05` Técnica: Ancla protectora (con motor); `VES-EGI-M03-N08` Sinergia: Ancla protectora (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M03-N08` Sinergia: Ancla protectora (sin motor).

<a id="ves-egi-m03-n08"></a>
#### 63. `VES-EGI-M03-N08` · Sinergia: Ancla protectora

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M03 · Ancla protectora |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2182):

> VES-EGI-M03-N08 | Sinergia: Ancla protectora | Sinergia | 2 | Si tienes Tótem, la baliza comparte 5 % de escudo. | M03-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 35976) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Tótem.
- Lo que no existe: Reparto de escudo.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M03-N01` (mod `shield_pct`); `VES-EGI-M03-N02` (mod `shield_pct`); `VES-EGI-M03-N03` (mod `resist_proyectil`); `VES-EGI-M03-N04` (wmod `wpn_graviton.duration`); `VES-EGI-M03-N05` (perk `ves_ajuste`); `VES-EGI-M03-N06` (wmod `wpn_graviton.radius`); `VES-EGI-M03-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Quién recibe el 5 % de escudo; depende de N07.

**Dependencia que necesita.** nodo `VES-EGI-M03-N07` Mutación: Proyector de Singularidades / Ancla protectora (sin motor); arma equipada: Tótem. Sistema afectado: Proyector + Tótem.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 35976), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`); `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M03-N07` Mutación: Proyector de Singularidades / Ancla protectora (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M03-N07` Mutación: Proyector de Singularidades / Ancla protectora (sin motor); `VES-EGI-M03-N09` Notable: Ancla protectora (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M03-N09` Notable: Ancla protectora (sin motor).

<a id="ves-egi-m03-n09"></a>
#### 64. `VES-EGI-M03-N09` · Notable: Ancla protectora

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M03 · Ancla protectora |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2183):

> VES-EGI-M03-N09 | Notable: Ancla protectora | Notable | 2 | El ancla protege como máximo a un aliado a la vez. | M03-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 35993) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Ancla.
- Lo que no existe: Protección de aliado.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M03-N01` (mod `shield_pct`); `VES-EGI-M03-N02` (mod `shield_pct`); `VES-EGI-M03-N03` (mod `resist_proyectil`); `VES-EGI-M03-N04` (wmod `wpn_graviton.duration`); `VES-EGI-M03-N05` (perk `ves_ajuste`); `VES-EGI-M03-N06` (wmod `wpn_graviton.radius`); `VES-EGI-M03-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Depende de VES-EGI-M03-N07.

**Dependencia que necesita.** nodo `VES-EGI-M03-N08` Sinergia: Ancla protectora (sin motor); VES-EGI-M03-N07 (mutación de la constelación). Sistema afectado: Proyector (aliado).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 35993), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M03-N08` Sinergia: Ancla protectora (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M03-N08` Sinergia: Ancla protectora (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-egi-m08-n08"></a>
#### 65. `VES-EGI-M08-N08` · Sinergia: Sobrecarga segura

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M08 · Sobrecarga segura |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2232):

> VES-EGI-M08-N08 | Sinergia: Sobrecarga segura | Sinergia | 2 | Si tienes Tótem, saltos a baliza restauran 0,5 % adicional. | M08-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 37184) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Paso de la Chispa por baliza (regla provisional).
- Lo que no existe: «Saltos a baliza» normales.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M08-N01` (mod `shield_pct`); `VES-EGI-M08-N02` (mod `shield_pct`); `VES-EGI-M08-N03` (mod `resist_proyectil`); `VES-EGI-M08-N04` (perk `ves_ajuste`); `VES-EGI-M08-N05` (mod `dmg_lightning`); `VES-EGI-M08-N06` (perk `entero_pct`); `VES-EGI-M08-N07` (perk `ves_chispa_escudo`); `VES-EGI-M08-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Si ese paso cuenta y si el 0,5 % es escudo.

**Dependencia que necesita.** nodo `VES-EGI-M08-N07` Mutación: Chispa Encadenada / Sobrecarga segura (con motor); arma equipada: Tótem. Sistema afectado: Chispa + Tótem (balizas).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 37184), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M08-N07` Mutación: Chispa Encadenada / Sobrecarga segura (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M08-N07` Mutación: Chispa Encadenada / Sobrecarga segura (con motor); `VES-EGI-M08-N09` Clave: Sobrecarga segura (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M08-N09` Clave: Sobrecarga segura (sin motor).

<a id="ves-egi-m08-n09"></a>
#### 66. `VES-EGI-M08-N09` · Clave: Sobrecarga segura

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M08 · Sobrecarga segura |
| Posición y tipo | N09 · Clave (Biblia: «Clave»); coste 4 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2233):

> VES-EGI-M08-N09 | Clave: Sobrecarga segura | Clave | 4 | NODO CLAVE. CLAVE Égida: una descarga cada 12 s puede limpiar un estado negativo menor del héroe. | M08-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 37201) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 4 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Estados del héroe.
- Lo que no existe: Estados negativos menores del héroe.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M08-N01` (mod `shield_pct`); `VES-EGI-M08-N02` (mod `shield_pct`); `VES-EGI-M08-N03` (mod `resist_proyectil`); `VES-EGI-M08-N04` (perk `ves_ajuste`); `VES-EGI-M08-N05` (mod `dmg_lightning`); `VES-EGI-M08-N06` (perk `entero_pct`); `VES-EGI-M08-N07` (perk `ves_chispa_escudo`); `VES-EGI-M08-N10` (mod `shield_pct`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué estados del héroe son menores.

**Dependencia que necesita.** nodo `VES-EGI-M08-N08` Sinergia: Sobrecarga segura (sin motor); VES-EGI-M08-N07 (mutación de la constelación). Sistema afectado: Héroe — clave Égida.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 37201), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M08-N08` Sinergia: Sobrecarga segura (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M08-N08` Sinergia: Sobrecarga segura (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-egi-m09-n08"></a>
#### 67. `VES-EGI-M09-N08` · Sinergia: Reserva de guardia

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M09 · Reserva de guardia |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2242):

> VES-EGI-M09-N08 | Sinergia: Reserva de guardia | Sinergia | 2 | Si tienes Aura, el círculo enlaza con el borde de la aura 0,5 s. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 37414) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Aura.
- Lo que no existe: Enlace círculo-aura.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M09-N01` (mod `shield_pct`); `VES-EGI-M09-N02` (mod `shield_pct`); `VES-EGI-M09-N03` (mod `resist_proyectil`); `VES-EGI-M09-N04` (perk `ves_ajuste`); `VES-EGI-M09-N05` (wmod `wpn_crio.granada_r`); `VES-EGI-M09-N06` (wmod `wpn_crio.recarga`); `VES-EGI-M09-N07` (perk `ves_hielo_granada`); `VES-EGI-M09-N09` (perk `ves_aclaracion`); `VES-EGI-M09-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Forma y efecto del enlace.

**Dependencia que necesita.** nodo `VES-EGI-M09-N07` Mutación: Escopeta Criogénica / Reserva de guardia (con motor); arma equipada: Aura. Sistema afectado: Aura + círculo.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 37414), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M09-N07` Mutación: Escopeta Criogénica / Reserva de guardia (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M09-N07` Mutación: Escopeta Criogénica / Reserva de guardia (con motor); `VES-EGI-M09-N09` Notable: Reserva de guardia (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M09-N09` Notable: Reserva de guardia (con motor).

<a id="ves-egi-m11-n05"></a>
#### 68. `VES-EGI-M11-N05` · Técnica: Protección de colmena

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M11 · Protección de colmena |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | otra (`O`) |
| Estado | bug de código |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2259):

> VES-EGI-M11-N05 | Técnica: Protección de colmena | Medio | 1 | +4 % duración de dron | M11-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 37819) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Drones permanentes (vida provisional).
- Lo que no existe: Duración de dron.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M11-N01` (mod `shield_pct`); `VES-EGI-M11-N02` (mod `shield_pct`); `VES-EGI-M11-N03` (mod `resist_proyectil`); `VES-EGI-M11-N04` (wmod `wpn_enjambre.duration`); `VES-EGI-M11-N06` (wmod `wpn_enjambre.escolta_vel`); `VES-EGI-M11-N07` (wmod `wpn_enjambre.escolta_aliado`); `VES-EGI-M11-N09` (wmod `wpn_enjambre.escolta_recarga`); `VES-EGI-M11-N10` (mod `shield_pct`).

**Por qué está incompleto.** Bug de código: el código contradice un dato explícito de la Biblia. Duración de dron.

**Dato que falta.** La misma decisión que MOR-ENJ-M02-N06.

**Dependencia que necesita.** nodo `VES-EGI-M11-N01` Acceso: Protección de colmena (con motor). Sistema afectado: Enjambre (drones).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 37819), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_enjambre` (Enjambre; `data/armas.json` l. 397; patrón `scripts/armas/patrones/enjambre.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Igual que MOR-ENJ-M02-N06.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M11-N01` Acceso: Protección de colmena (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M11-N01` Acceso: Protección de colmena (con motor); `VES-EGI-M11-N06` Maestría: Protección de colmena (con motor); `VES-EGI-M11-N07` Mutación: Enjambre / Protección de colmena (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M11-N06` Maestría: Protección de colmena (con motor); `VES-EGI-M11-N07` Mutación: Enjambre / Protección de colmena (con motor).

<a id="ves-egi-m11-n08"></a>
#### 69. `VES-EGI-M11-N08` · Sinergia: Protección de colmena

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M11 · Protección de colmena |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2262):

> VES-EGI-M11-N08 | Sinergia: Protección de colmena | Sinergia | 2 | Si tienes Lobo, el lobo escolta NPC cuando su vida <40 %. | M11-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 37887) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Lobo; compañeros.
- Lo que no existe: Modo escolta del Lobo.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M11-N01` (mod `shield_pct`); `VES-EGI-M11-N02` (mod `shield_pct`); `VES-EGI-M11-N03` (mod `resist_proyectil`); `VES-EGI-M11-N04` (wmod `wpn_enjambre.duration`); `VES-EGI-M11-N06` (wmod `wpn_enjambre.escolta_vel`); `VES-EGI-M11-N07` (wmod `wpn_enjambre.escolta_aliado`); `VES-EGI-M11-N09` (wmod `wpn_enjambre.escolta_recarga`); `VES-EGI-M11-N10` (mod `shield_pct`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** A quién sigue y a qué distancia.

**Dependencia que necesita.** nodo `VES-EGI-M11-N07` Mutación: Enjambre / Protección de colmena (con motor); arma equipada: Lobo. Sistema afectado: Espíritu Lobo (escolta).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 37887), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_lobo` (Espíritu Lobo; `data/armas.json` l. 269; patrón `scripts/armas/patrones/cazador.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M11-N07` Mutación: Enjambre / Protección de colmena (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M11-N07` Mutación: Enjambre / Protección de colmena (con motor); `VES-EGI-M11-N09` Notable: Protección de colmena (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M11-N09` Notable: Protección de colmena (con motor).

<a id="ves-egi-m12-n07"></a>
#### 70. `VES-EGI-M12-N07` · Mutación: Tótem de Tormenta / Égida absoluta

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M12 · Égida absoluta |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2271):

> VES-EGI-M12-N07 | Mutación: Tótem de Tormenta / Égida absoluta | Mutación de arma | 2 | El tótem proyecta una cúpula sobre objetivo de misión; su radio es 160 y duración 3 s. [Arma objetivo: Tótem de Tormenta; grupo de exclusividad: Tótem de Tormenta / patrón principal.] | M12-N05

Arma objetivo según la Biblia: «Tótem de Tormenta»; grupo de exclusividad: «Tótem de Tormenta / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 38099) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Objetivos de misión.
- Lo que no existe: Cúpula sobre objetivo de misión.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M12-N01` (mod `shield_pct`); `VES-EGI-M12-N02` (mod `shield_pct`); `VES-EGI-M12-N03` (mod `resist_proyectil`); `VES-EGI-M12-N04` (wmod `wpn_totem.duration`); `VES-EGI-M12-N05` (wmod `wpn_totem.duration`); `VES-EGI-M12-N06` (mod `shield_pct`); `VES-EGI-M12-N09` (perk `egida`); `VES-EGI-M12-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué objetivo y qué protege (radio 160 y 3 s sí están).

**Dependencia que necesita.** nodo `VES-EGI-M12-N05` Técnica: Égida absoluta (con motor). Sistema afectado: Tótem (cúpula de misión).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 38099), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`); `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M12-N05` Técnica: Égida absoluta (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M12-N05` Técnica: Égida absoluta (con motor); `VES-EGI-M12-N08` Sinergia: Égida absoluta (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M12-N08` Sinergia: Égida absoluta (sin motor).

<a id="ves-egi-m12-n08"></a>
#### 71. `VES-EGI-M12-N08` · Sinergia: Égida absoluta

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Égida (`EGI`) |
| Constelación | M12 · Égida absoluta |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2272):

> VES-EGI-M12-N08 | Sinergia: Égida absoluta | Sinergia | 2 | Si tienes Ancla, cúpula y ancla se combinan en una sola barrera más larga, no más fuerte. | M12-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 38117) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Ancla.
- Lo que no existe: Combinación cúpula-ancla.
- Nodos de la misma constelación que sí tienen motor: `VES-EGI-M12-N01` (mod `shield_pct`); `VES-EGI-M12-N02` (mod `shield_pct`); `VES-EGI-M12-N03` (mod `resist_proyectil`); `VES-EGI-M12-N04` (wmod `wpn_totem.duration`); `VES-EGI-M12-N05` (wmod `wpn_totem.duration`); `VES-EGI-M12-N06` (mod `shield_pct`); `VES-EGI-M12-N09` (perk `egida`); `VES-EGI-M12-N10` (mod `shield_pct`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Depende de VES-EGI-M12-N07 y de que el ancla sea barrera.

**Dependencia que necesita.** nodo `VES-EGI-M12-N07` Mutación: Tótem de Tormenta / Égida absoluta (sin motor); arma equipada: Ancla. Sistema afectado: Cúpula + Proyector.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 38117), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_egida` (Égida de Espinas; `data/armas.json` l. 420; patrón `scripts/armas/patrones/egida.gd`); `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EGI-M12-N07` Mutación: Tótem de Tormenta / Égida absoluta (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EGI-M12-N07` Mutación: Tótem de Tormenta / Égida absoluta (sin motor); `VES-EGI-M12-N09` Firma: Égida absoluta (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EGI-M12-N09` Firma: Égida absoluta (con motor).

<a id="ves-est-m06-n09"></a>
#### 72. `VES-EST-M06-N09` · Notable: Línea ralentizada

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M06 · Línea ralentizada |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2459):

> VES-EST-M06-N09 | Notable: Línea ralentizada | Notable | 2 | Máximo 2 rastros simultáneos. | M06-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 42466) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Ralentización al golpear.
- Lo que no existe: Rastro como objeto contable.
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M06-N01` (mod `dur_control`); `VES-EST-M06-N02` (mod `dur_slow`); `VES-EST-M06-N03` (mod `dmg_vs_lento`); `VES-EST-M06-N04` (mod `resist_frost`); `VES-EST-M06-N05` (wmod `todas.jump_range`); `VES-EST-M06-N06` (mod `dmg_vs_lento`); `VES-EST-M06-N07` (wmod `wpn_chispa.r_lento`); `VES-EST-M06-N08` (perk `ves_chispa_aura`); `VES-EST-M06-N10` (mod `dur_control`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Si el rastro es un objeto (forma y duración).

**Dependencia que necesita.** nodo `VES-EST-M06-N08` Sinergia: Línea ralentizada (con motor); VES-EST-M06-N07 (mutación de la constelación). Sistema afectado: Rastro de VES-EST-M06-N07.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 42466), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M06-N08` Sinergia: Línea ralentizada (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M06-N08` Sinergia: Línea ralentizada (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-est-m07-n08"></a>
#### 73. `VES-EST-M07-N08` · Sinergia: Campo de silencio

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M07 · Campo de silencio |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2468):

> VES-EST-M07-N08 | Sinergia: Campo de silencio | Sinergia | 2 | Si tienes Vórtice, la mina ralentizada se mantiene en borde del campo. | M07-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 42681) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas fijas.
- Lo que no existe: Minas que se mueven o se ralentizan.
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M07-N01` (mod `dur_control`); `VES-EST-M07-N02` (mod `dur_slow`); `VES-EST-M07-N03` (mod `dmg_vs_lento`); `VES-EST-M07-N04` (mod `resist_frost`); `VES-EST-M07-N05` (mod `area_pct`); `VES-EST-M07-N06` (wmod `wpn_minas.damage`); `VES-EST-M07-N07` (wmod `wpn_minas.silencio`); `VES-EST-M07-N09` (perk `ves_aclaracion`); `VES-EST-M07-N10` (mod `dur_control`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Qué es «mantenerse en el borde del campo».

**Dependencia que necesita.** nodo `VES-EST-M07-N07` Mutación: Minas Rúnicas / Campo de silencio (con motor); arma equipada: Vórtice. Sistema afectado: Minas + Vórtice.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 42681), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`); `wpn_vortice` (Vórtice; `data/armas.json` l. 354; patrón `scripts/armas/patrones/vortice.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M07-N07` Mutación: Minas Rúnicas / Campo de silencio (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M07-N07` Mutación: Minas Rúnicas / Campo de silencio (con motor); `VES-EST-M07-N09` Notable: Campo de silencio (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EST-M07-N09` Notable: Campo de silencio (con motor).

<a id="ves-est-m08-n08"></a>
#### 74. `VES-EST-M08-N08` · Sinergia: Ventana segura

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M08 · Ventana segura |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2478):

> VES-EST-M08-N08 | Sinergia: Ventana segura | Sinergia | 2 | Si tienes Escopeta, siguiente disparo a ralentizados gana +10 % fragmentos. | M08-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 42920) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Fragmentos al romper congelados.
- Lo que no existe: «Siguiente disparo».
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M08-N01` (mod `dur_control`); `VES-EST-M08-N02` (mod `dur_slow`); `VES-EST-M08-N03` (mod `dmg_vs_lento`); `VES-EST-M08-N04` (mod `resist_frost`); `VES-EST-M08-N05` (wmod `wpn_egida.ventana_pct`); `VES-EST-M08-N06` (mod `dur_slow`); `VES-EST-M08-N07` (wmod `wpn_egida.r_lento`); `VES-EST-M08-N09` (perk `ventana_defensa`); `VES-EST-M08-N10` (mod `dur_control`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Tras qué y si cuentan los ralentizados.

**Dependencia que necesita.** nodo `VES-EST-M08-N07` Mutación: Égida de Espinas / Ventana segura (con motor); arma equipada: Escopeta. Sistema afectado: Escopeta Criogénica.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 42920), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M08-N07` Mutación: Égida de Espinas / Ventana segura (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M08-N07` Mutación: Égida de Espinas / Ventana segura (con motor); `VES-EST-M08-N09` Clave: Ventana segura (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EST-M08-N09` Clave: Ventana segura (con motor).

<a id="ves-est-m09-n08"></a>
#### 75. `VES-EST-M09-N08` · Sinergia: Frío profundo

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M09 · Frío profundo |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2488):

> VES-EST-M09-N08 | Sinergia: Frío profundo | Sinergia | 2 | Si tienes Aura, nubes conectadas crean corredor frío 1 s. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 43163) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Nubes y Aura.
- Lo que no existe: «Nubes conectadas» y «corredor frío».
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M09-N01` (mod `dur_control`); `VES-EST-M09-N02` (mod `dur_slow`); `VES-EST-M09-N03` (mod `dmg_vs_lento`); `VES-EST-M09-N04` (mod `resist_frost`); `VES-EST-M09-N05` (wmod `wpn_frasco.duration`); `VES-EST-M09-N06` (wmod `wpn_frasco.slow_pct`); `VES-EST-M09-N07` (wmod `wpn_frasco.escarcha`); `VES-EST-M09-N09` (perk `ves_aclaracion`); `VES-EST-M09-N10` (mod `dur_control`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Conexión, ancho y ralentización del corredor.

**Dependencia que necesita.** nodo `VES-EST-M09-N07` Mutación: Frasco de Ponzoña / Frío profundo (con motor); arma equipada: Aura. Sistema afectado: Frasco + Aura.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 43163), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_frasco` (Frasco de Ponzoña; `data/armas.json` l. 206; patrón `scripts/armas/patrones/frasco.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M09-N07` Mutación: Frasco de Ponzoña / Frío profundo (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M09-N07` Mutación: Frasco de Ponzoña / Frío profundo (con motor); `VES-EST-M09-N09` Notable: Frío profundo (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EST-M09-N09` Notable: Frío profundo (con motor).

<a id="ves-est-m10-n05"></a>
#### 76. `VES-EST-M10-N05` · Técnica: Segundo suspendido

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M10 · Segundo suspendido |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2495):

> VES-EST-M10-N05 | Técnica: Segundo suspendido | Medio | 1 | +4 % precisión de carga | M10-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 43324) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Carga de la Lanza.
- Lo que no existe: «Precisión de carga».
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M10-N01` (mod `dur_control`); `VES-EST-M10-N02` (mod `dur_slow`); `VES-EST-M10-N03` (mod `dmg_vs_lento`); `VES-EST-M10-N04` (mod `resist_frost`); `VES-EST-M10-N06` (perk `ves_vs_estado`); `VES-EST-M10-N07` (wmod `wpn_foton.r_lento`); `VES-EST-M10-N08` (perk `ves_foton_fragmento`); `VES-EST-M10-N09` (perk `ves_aclaracion`); `VES-EST-M10-N10` (mod `dur_control`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué mejora (¿la ventana de carga perfecta?).

**Dependencia que necesita.** nodo `VES-EST-M10-N01` Acceso: Segundo suspendido (con motor). Sistema afectado: Lanza de Fotones.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 43324), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): wmod sobre el parámetro que se indique.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M10-N01` Acceso: Segundo suspendido (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M10-N01` Acceso: Segundo suspendido (con motor); `VES-EST-M10-N06` Maestría: Segundo suspendido (con motor); `VES-EST-M10-N07` Mutación: Lanza de Fotones / Segundo suspendido (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EST-M10-N06` Maestría: Segundo suspendido (con motor); `VES-EST-M10-N07` Mutación: Lanza de Fotones / Segundo suspendido (con motor).

<a id="ves-est-m12-n08"></a>
#### 77. `VES-EST-M12-N08` · Sinergia: Instante detenido

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M12 · Instante detenido |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2518):

> VES-EST-M12-N08 | Sinergia: Instante detenido | Sinergia | 2 | Si tienes Aura, los enemigos salen con marca quebradiza 2 s. | M12-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 43889) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Estados de enemigo.
- Lo que no existe: «Marca quebradiza».
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M12-N01` (mod `dur_control`); `VES-EST-M12-N02` (mod `dur_slow`); `VES-EST-M12-N03` (mod `dmg_vs_lento`); `VES-EST-M12-N04` (mod `resist_frost`); `VES-EST-M12-N05` (wmod `wpn_vortice.duration`); `VES-EST-M12-N06` (mod `dmg_frost`, mod `dmg_arcane`); `VES-EST-M12-N07` (perk `ves_vortice_detiene`); `VES-EST-M12-N10` (mod `dur_control`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Efecto de la marca quebradiza.

**Dependencia que necesita.** nodo `VES-EST-M12-N07` Mutación: Vórtice / Instante detenido (con motor); arma equipada: Aura. Sistema afectado: Aura.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 43889), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Estado nuevo cuando se defina.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M12-N07` Mutación: Vórtice / Instante detenido (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M12-N07` Mutación: Vórtice / Instante detenido (con motor); `VES-EST-M12-N09` Firma: Instante detenido (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-EST-M12-N09` Firma: Instante detenido (sin motor).

<a id="ves-est-m12-n09"></a>
#### 78. `VES-EST-M12-N09` · Firma: Instante detenido

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Estasis (`EST`) |
| Constelación | M12 · Instante detenido |
| Posición y tipo | N09 · Firma (Biblia: «Firma»); coste 5 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2519):

> VES-EST-M12-N09 | Firma: Instante detenido | Firma | 5 | NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Estasis: habilidad Instante Quieto crea tres pulsos visibles: slow inicial, descarga y liberación; duración total no puede exceder 5 s. | M12-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 43906) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 5 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Habilidad Instante Quieto.
- Lo que no existe: Tres pulsos.
- Nodos de la misma constelación que sí tienen motor: `VES-EST-M12-N01` (mod `dur_control`); `VES-EST-M12-N02` (mod `dur_slow`); `VES-EST-M12-N03` (mod `dmg_vs_lento`); `VES-EST-M12-N04` (mod `resist_frost`); `VES-EST-M12-N05` (wmod `wpn_vortice.duration`); `VES-EST-M12-N06` (mod `dmg_frost`, mod `dmg_arcane`); `VES-EST-M12-N07` (perk `ves_vortice_detiene`); `VES-EST-M12-N10` (mod `dur_control`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Ralentización, daño y tiempo de cada pulso.

**Dependencia que necesita.** nodo `VES-EST-M12-N08` Sinergia: Instante detenido (sin motor); VES-EST-M12-N07 (mutación de la constelación). Sistema afectado: Habilidad Instante Quieto — firma Estasis.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 43906), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de cifras.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-EST-M12-N08` Sinergia: Instante detenido (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-EST-M12-N08` Sinergia: Instante detenido (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-red-m02-n05"></a>
#### 79. `VES-RED-M02-N05` · Técnica: Baliza de arco

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M02 · Baliza de arco |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2292):

> VES-RED-M02-N05 | Técnica: Baliza de arco | Medio | 1 | +4 % duración del arco | M02-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 38524) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Arco de la mutación VES-RED-M02-N07.
- Lo que no existe: Duración propia del arco (dura lo que el tótem).
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M02-N01` (mod `dmg_lightning`); `VES-RED-M02-N02` (mod `dmg_lightning`); `VES-RED-M02-N03` (wmod `todas.jump_range`); `VES-RED-M02-N04` (perk `ves_dano_conductor`); `VES-RED-M02-N06` (wmod `wpn_totem.damage`); `VES-RED-M02-N07` (perk `ves_arco_totem`); `VES-RED-M02-N08` (perk `ves_arco_chispa`); `VES-RED-M02-N09` (perk `ves_aclaracion`); `VES-RED-M02-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué duración alarga.

**Dependencia que necesita.** nodo `VES-RED-M02-N01` Acceso: Baliza de arco (con motor). Sistema afectado: Tótem (Baliza de arco).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 38524), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M02-N01` Acceso: Baliza de arco (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M02-N01` Acceso: Baliza de arco (con motor); `VES-RED-M02-N06` Maestría: Baliza de arco (con motor); `VES-RED-M02-N07` Mutación: Tótem de Tormenta / Baliza de arco (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-RED-M02-N06` Maestría: Baliza de arco (con motor); `VES-RED-M02-N07` Mutación: Tótem de Tormenta / Baliza de arco (con motor).

<a id="ves-red-m04-n08"></a>
#### 80. `VES-RED-M04-N08` · Sinergia: Pulso de tormenta

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M04 · Pulso de tormenta |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2315):

> VES-RED-M04-N08 | Sinergia: Pulso de tormenta | Sinergia | 2 | Si tienes Chispa, arco se convierte en su primer salto. | M04-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 39081) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cadena de la Chispa.
- Lo que no existe: «El arco se convierte en su primer salto».
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M04-N01` (mod `dmg_lightning`); `VES-RED-M04-N02` (mod `dmg_lightning`); `VES-RED-M04-N03` (wmod `todas.jump_range`); `VES-RED-M04-N04` (perk `ves_dano_conductor`); `VES-RED-M04-N05` (wmod `wpn_pulsar.speed`); `VES-RED-M04-N06` (mod `dmg_lightning`); `VES-RED-M04-N07` (perk `ves_carabina_conductor`); `VES-RED-M04-N09` (perk `ves_red_descarga`); `VES-RED-M04-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Si el arco inicia una cadena y con qué daño.

**Dependencia que necesita.** nodo `VES-RED-M04-N07` Mutación: Carabina de Pulsos / Pulso de tormenta (con motor); arma equipada: Chispa. Sistema afectado: Carabina (arco) + Chispa.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 39081), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_pulsar` (Carabina de Pulsos; `data/armas.json` l. 520; patrón `scripts/armas/patrones/pulsar.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M04-N07` Mutación: Carabina de Pulsos / Pulso de tormenta (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M04-N07` Mutación: Carabina de Pulsos / Pulso de tormenta (con motor); `VES-RED-M04-N09` Clave: Pulso de tormenta (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-RED-M04-N09` Clave: Pulso de tormenta (con motor).

<a id="ves-red-m05-n06"></a>
#### 81. `VES-RED-M05-N06` · Maestría: Cadena de balizas

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M05 · Cadena de balizas |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | otra (`O`) |
| Estado | contradicción entre documentos |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2323):

> VES-RED-M05-N06 | Maestría: Cadena de balizas | Medio | 2 | +3 % rebotes | M05-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 39272) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Bumerán (vuelve a la mano).
- Lo que no existe: Rebotes del Bumerán (la ficha del arma no los tiene).
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M05-N01` (mod `dmg_lightning`); `VES-RED-M05-N02` (mod `dmg_lightning`); `VES-RED-M05-N03` (wmod `todas.jump_range`); `VES-RED-M05-N04` (perk `ves_dano_conductor`); `VES-RED-M05-N05` (wmod `wpn_bumeran.speed`); `VES-RED-M05-N07` (perk `ves_bumeran_baliza`); `VES-RED-M05-N08` (perk `ves_aclaracion`); `VES-RED-M05-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Dos documentos se contradicen. Rebotes del Bumerán (la ficha del arma no los tiene).

**Dato que falta.** Si el Bumerán tiene rebotes.

**Dependencia que necesita.** nodo `VES-RED-M05-N05` Técnica: Cadena de balizas (con motor). Sistema afectado: Bumerán Lunar.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 39272), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_bumeran` (Bumerán Lunar; `data/armas.json` l. 248; patrón `scripts/armas/patrones/proyectil.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de decisión.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M05-N05` Técnica: Cadena de balizas (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M05-N05` Técnica: Cadena de balizas (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-red-m05-n09"></a>
#### 82. `VES-RED-M05-N09` · Notable: Cadena de balizas

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M05 · Cadena de balizas |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2326):

> VES-RED-M05-N09 | Notable: Cadena de balizas | Notable | 2 | El retorno carga 1 % de recurso eléctrico, máximo 2 % por s. | M05-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 39337) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Recursos de armas.
- Lo que no existe: «Recurso eléctrico».
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M05-N01` (mod `dmg_lightning`); `VES-RED-M05-N02` (mod `dmg_lightning`); `VES-RED-M05-N03` (wmod `todas.jump_range`); `VES-RED-M05-N04` (perk `ves_dano_conductor`); `VES-RED-M05-N05` (wmod `wpn_bumeran.speed`); `VES-RED-M05-N07` (perk `ves_bumeran_baliza`); `VES-RED-M05-N08` (perk `ves_aclaracion`); `VES-RED-M05-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** De qué arma es el recurso.

**Dependencia que necesita.** nodo `VES-RED-M05-N08` Sinergia: Cadena de balizas (con motor); VES-RED-M05-N07 (mutación de la constelación). Sistema afectado: Bumerán + recurso eléctrico.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 39337), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_bumeran` (Bumerán Lunar; `data/armas.json` l. 248; patrón `scripts/armas/patrones/proyectil.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M05-N08` Sinergia: Cadena de balizas (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M05-N08` Sinergia: Cadena de balizas (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-red-m06-n08"></a>
#### 83. `VES-RED-M06-N08` · Sinergia: Rayos cruzados

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M06 · Rayos cruzados |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | mecánica inexistente (`M`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2335):

> VES-RED-M06-N08 | Sinergia: Rayos cruzados | Sinergia | 2 | Si tienes Chispa, los saltos pueden usar la línea como conductor. | M06-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 39550) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cadena de la Chispa.
- Lo que no existe: Línea del haz como conductor.
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M06-N01` (mod `dmg_lightning`); `VES-RED-M06-N02` (mod `dmg_lightning`); `VES-RED-M06-N03` (wmod `todas.jump_range`); `VES-RED-M06-N04` (perk `ves_dano_conductor`); `VES-RED-M06-N05` (wmod `wpn_rayo.radius`); `VES-RED-M06-N06` (mod `duration_pct`); `VES-RED-M06-N07` (perk `ves_haz_cadena`); `VES-RED-M06-N09` (perk `ves_haz_cruces`); `VES-RED-M06-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Necesita una mecánica que el juego todavía no tiene.

**Dato que falta.** Cómo se usa la línea como conductor.

**Dependencia que necesita.** nodo `VES-RED-M06-N07` Mutación: Rayo Prismático / Rayos cruzados (con motor); arma equipada: Chispa. Sistema afectado: Rayo Prismático (línea) + Chispa.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 39550), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_rayo` (Rayo Prismático; `data/armas.json` l. 163; patrón `scripts/armas/patrones/haz.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M06-N07` Mutación: Rayo Prismático / Rayos cruzados (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M06-N07` Mutación: Rayo Prismático / Rayos cruzados (con motor); `VES-RED-M06-N09` Notable: Rayos cruzados (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-RED-M06-N09` Notable: Rayos cruzados (con motor).

<a id="ves-red-m07-n06"></a>
#### 84. `VES-RED-M07-N06` · Maestría: Sobrecarga de zona

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M07 · Sobrecarga de zona |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2343):

> VES-RED-M07-N06 | Maestría: Sobrecarga de zona | Medio | 2 | +3 % alcance de enlace | M07-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 39738) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Enlace a la bobina más cercana.
- Lo que no existe: Alcance del enlace.
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M07-N01` (mod `dmg_lightning`); `VES-RED-M07-N02` (mod `dmg_lightning`); `VES-RED-M07-N03` (wmod `todas.jump_range`); `VES-RED-M07-N04` (perk `ves_dano_conductor`); `VES-RED-M07-N05` (wmod `wpn_minas.damage`); `VES-RED-M07-N07` (perk `ves_bobinas`); `VES-RED-M07-N08` (perk `ves_bobina_totem`); `VES-RED-M07-N09` (perk `ves_aclaracion`); `VES-RED-M07-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Alcance del enlace.

**Dependencia que necesita.** nodo `VES-RED-M07-N05` Técnica: Sobrecarga de zona (con motor). Sistema afectado: Minas (bobinas).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 39738), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): wmod cuando se dé la cifra base.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M07-N05` Técnica: Sobrecarga de zona (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M07-N05` Técnica: Sobrecarga de zona (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-red-m11-n08"></a>
#### 85. `VES-RED-M11-N08` · Sinergia: Convergencia de tormenta

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M11 · Convergencia de tormenta |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2385):

> VES-RED-M11-N08 | Sinergia: Convergencia de tormenta | Sinergia | 2 | Si tienes Chispa, 1 enemigo conductor recibe el salto inicial. | M11-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 40754) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cadena de la Chispa.
- Lo que no existe: «Enemigo conductor» de los Meteoros.
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M11-N01` (mod `dmg_lightning`); `VES-RED-M11-N02` (mod `dmg_lightning`); `VES-RED-M11-N03` (wmod `todas.jump_range`); `VES-RED-M11-N04` (perk `ves_dano_conductor`); `VES-RED-M11-N05` (wmod `wpn_meteoro.damage`); `VES-RED-M11-N06` (wmod `wpn_meteoro.radius`); `VES-RED-M11-N07` (perk `ves_meteoro_baliza`); `VES-RED-M11-N09` (perk `ves_meteoro_descarga`); `VES-RED-M11-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Quién es el conductor y de qué salto se habla.

**Dependencia que necesita.** nodo `VES-RED-M11-N07` Mutación: Lluvia de Meteoros / Convergencia de tormenta (con motor); arma equipada: Chispa. Sistema afectado: Lluvia de Meteoros + Chispa.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 40754), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_meteoro` (Lluvia de Meteoros; `data/armas.json` l. 333; patrón `scripts/armas/patrones/impacto.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M11-N07` Mutación: Lluvia de Meteoros / Convergencia de tormenta (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M11-N07` Mutación: Lluvia de Meteoros / Convergencia de tormenta (con motor); `VES-RED-M11-N09` Notable: Convergencia de tormenta (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-RED-M11-N09` Notable: Convergencia de tormenta (con motor).

<a id="ves-red-m12-n06"></a>
#### 86. `VES-RED-M12-N06` · Maestría: Trueno de la red

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M12 · Trueno de la red |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2393):

> VES-RED-M12-N06 | Maestría: Trueno de la red | Medio | 2 | +3 % saltos de red | M12-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 40942) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_centella.
- Lo que no existe: Variante.
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M12-N01` (mod `dmg_lightning`); `VES-RED-M12-N02` (mod `dmg_lightning`); `VES-RED-M12-N03` (wmod `todas.jump_range`); `VES-RED-M12-N04` (perk `ves_dano_conductor`); `VES-RED-M12-N05` (wmod `wpn_centella.damage`); `VES-RED-M12-N09` (perk `trueno_red`); `VES-RED-M12-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** «Saltos de red» depende de la variante.

**Dependencia que necesita.** nodo `VES-RED-M12-N05` Técnica: Trueno de la red (con motor). Sistema afectado: Centella Errante (variante de Chispa).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 40942), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_centella` (Centella Errante; `data/armas.json` l. 507; patrón `scripts/armas/patrones/centella.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M12-N05` Técnica: Trueno de la red (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M12-N05` Técnica: Trueno de la red (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="ves-red-m12-n07"></a>
#### 87. `VES-RED-M12-N07` · Mutación: Centella Errante (variante) / Trueno de la red

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M12 · Trueno de la red |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2394):

> VES-RED-M12-N07 | Mutación: Centella Errante (variante) / Trueno de la red | Mutación de arma | 2 | Chispa puede transformarse en centella móvil que orbita punto marcado 2 s y golpea cada 0,5 s. [Arma objetivo: Centella Errante (variante); grupo de exclusividad: Centella Errante (variante) / patrón principal.] | M12-N05

Arma objetivo según la Biblia: «Centella Errante (variante)»; grupo de exclusividad: «Centella Errante (variante) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 40958) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Centella Errante seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_centella.
- Lo que no existe: Variante.
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M12-N01` (mod `dmg_lightning`); `VES-RED-M12-N02` (mod `dmg_lightning`); `VES-RED-M12-N03` (wmod `todas.jump_range`); `VES-RED-M12-N04` (perk `ves_dano_conductor`); `VES-RED-M12-N05` (wmod `wpn_centella.damage`); `VES-RED-M12-N09` (perk `trueno_red`); `VES-RED-M12-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la variante.

**Dependencia que necesita.** nodo `VES-RED-M12-N05` Técnica: Trueno de la red (con motor). Sistema afectado: Centella Errante (variante de Chispa).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 40958), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`); `wpn_centella` (Centella Errante; `data/armas.json` l. 507; patrón `scripts/armas/patrones/centella.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M12-N05` Técnica: Trueno de la red (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M12-N05` Técnica: Trueno de la red (con motor); `VES-RED-M12-N08` Sinergia: Trueno de la red (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-RED-M12-N08` Sinergia: Trueno de la red (sin motor).

<a id="ves-red-m12-n08"></a>
#### 88. `VES-RED-M12-N08` · Sinergia: Trueno de la red

| Campo | Dato |
|---|---|
| Héroe | Vesna (`hero_vesna`) |
| Especialización (zona) | Red de Tormenta (`RED`) |
| Constelación | M12 · Trueno de la red |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2395):

> VES-RED-M12-N08 | Sinergia: Trueno de la red | Sinergia | 2 | Si tienes Tótem, centella circula entre balizas enlazadas. | M12-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 40977) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_centella.
- Lo que no existe: Variante.
- Nodos de la misma constelación que sí tienen motor: `VES-RED-M12-N01` (mod `dmg_lightning`); `VES-RED-M12-N02` (mod `dmg_lightning`); `VES-RED-M12-N03` (wmod `todas.jump_range`); `VES-RED-M12-N04` (perk `ves_dano_conductor`); `VES-RED-M12-N05` (wmod `wpn_centella.damage`); `VES-RED-M12-N09` (perk `trueno_red`); `VES-RED-M12-N10` (mod `dmg_lightning`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de VES-RED-M12-N07.

**Dependencia que necesita.** nodo `VES-RED-M12-N07` Mutación: Centella Errante (variante) / Trueno de la red (sin motor); arma equipada: Tótem. Sistema afectado: Centella Errante + Tótem.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 40977), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/vesna.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/vesna.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`); `wpn_centella` (Centella Errante; `data/armas.json` l. 507; patrón `scripts/armas/patrones/centella.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `VES-RED-M12-N07` Mutación: Centella Errante (variante) / Trueno de la red (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `VES-RED-M12-N07` Mutación: Centella Errante (variante) / Trueno de la red (sin motor); `VES-RED-M12-N09` Firma: Trueno de la red (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `VES-RED-M12-N09` Firma: Trueno de la red (con motor).

<a id="mor-enj-m02-n06"></a>
#### 89. `MOR-ENJ-M02-N06` · Maestría: Núcleo de drones

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Enjambre (`ENJ`) |
| Constelación | M02 · Núcleo de drones |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | otra (`O`) |
| Estado | bug de código |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1801):

> MOR-ENJ-M02-N06 | Maestría: Núcleo de drones | Medio | 2 | +4 % tiempo de vida | M02-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 26886) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Drones con vida provisional (mueren y vuelven).
- Lo que no existe: Duración de dron (la Biblia da 7 s; el código los hace permanentes).
- Nodos de la misma constelación que sí tienen motor: `MOR-ENJ-M02-N01` (mod `dmg_invocacion`); `MOR-ENJ-M02-N02` (mod `dmg_invocacion`); `MOR-ENJ-M02-N03` (wmod `invocacion.duration`); `MOR-ENJ-M02-N04` (wmod `invocacion.speed`); `MOR-ENJ-M02-N05` (wmod `wpn_enjambre.count`, wmod `wpn_enjambre.damage`); `MOR-ENJ-M02-N07` (wmod `wpn_enjambre.escuadras`); `MOR-ENJ-M02-N08` (wmod `wpn_enjambre.escolta_totem`); `MOR-ENJ-M02-N09` (wmod `wpn_enjambre.escolta`); `MOR-ENJ-M02-N10` (mod `dmg_invocacion`).

**Por qué está incompleto.** Bug de código: el código contradice un dato explícito de la Biblia. Duración de dron (la Biblia da 7 s; el código los hace permanentes).

**Dato que falta.** Si «tiempo de vida» es la duración de 7 s del Enjambre.

**Dependencia que necesita.** nodo `MOR-ENJ-M02-N05` Técnica: Núcleo de drones (con motor). Sistema afectado: Enjambre (drones).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 26886), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_enjambre` (Enjambre; `data/armas.json` l. 397; patrón `scripts/armas/patrones/enjambre.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): wmod sobre la duración cuando el dron caduque.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-ENJ-M02-N05` Técnica: Núcleo de drones (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-ENJ-M02-N05` Técnica: Núcleo de drones (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-enj-m06-n07"></a>
#### 90. `MOR-ENJ-M06-N07` · Mutación: Sombra Gemela (variante) / Manada espectral

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Enjambre (`ENJ`) |
| Constelación | M06 · Manada espectral |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1842):

> MOR-ENJ-M06-N07 | Mutación: Sombra Gemela (variante) / Manada espectral | Mutación de arma | 2 | El Lobo crea una sombra que repite la última mordida al 45 % con retraso 0,65 s. [Arma objetivo: Sombra Gemela (variante); grupo de exclusividad: Sombra Gemela (variante) / patrón principal.] | M06-N05

Arma objetivo según la Biblia: «Sombra Gemela (variante)»; grupo de exclusividad: «Sombra Gemela (variante) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 27886) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Sombra Gemela seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_sombra (arma antigua independiente).
- Lo que no existe: Variante visual de la evolución Jauría.
- Nodos de la misma constelación que sí tienen motor: `MOR-ENJ-M06-N01` (mod `dmg_invocacion`); `MOR-ENJ-M06-N02` (mod `dmg_invocacion`); `MOR-ENJ-M06-N03` (wmod `invocacion.duration`); `MOR-ENJ-M06-N04` (wmod `invocacion.speed`); `MOR-ENJ-M06-N05` (wmod `invocacion.duration`); `MOR-ENJ-M06-N06` (wmod `wpn_sombra.damage`); `MOR-ENJ-M06-N10` (mod `dmg_invocacion`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Cómo se elige y activa la variante.

**Dependencia que necesita.** nodo `MOR-ENJ-M06-N05` Técnica: Manada espectral (con motor). Sistema afectado: Sombra Gemela (variante de Espíritu Lobo).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 27886), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_lobo` (Espíritu Lobo; `data/armas.json` l. 269; patrón `scripts/armas/patrones/cazador.gd`); `wpn_sombra` (Sombra Gemela; `data/armas.json` l. 481; patrón `scripts/armas/patrones/sombra.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-ENJ-M06-N05` Técnica: Manada espectral (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-ENJ-M06-N05` Técnica: Manada espectral (con motor); `MOR-ENJ-M06-N08` Sinergia: Manada espectral (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-ENJ-M06-N08` Sinergia: Manada espectral (sin motor).

<a id="mor-enj-m06-n08"></a>
#### 91. `MOR-ENJ-M06-N08` · Sinergia: Manada espectral

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Enjambre (`ENJ`) |
| Constelación | M06 · Manada espectral |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1843):

> MOR-ENJ-M06-N08 | Sinergia: Manada espectral | Sinergia | 2 | Si tienes Enjambre, sombra fija la presa para los drones. | M06-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 27905) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_sombra.
- Lo que no existe: Variante.
- Nodos de la misma constelación que sí tienen motor: `MOR-ENJ-M06-N01` (mod `dmg_invocacion`); `MOR-ENJ-M06-N02` (mod `dmg_invocacion`); `MOR-ENJ-M06-N03` (wmod `invocacion.duration`); `MOR-ENJ-M06-N04` (wmod `invocacion.speed`); `MOR-ENJ-M06-N05` (wmod `invocacion.duration`); `MOR-ENJ-M06-N06` (wmod `wpn_sombra.damage`); `MOR-ENJ-M06-N10` (mod `dmg_invocacion`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de MOR-ENJ-M06-N07.

**Dependencia que necesita.** nodo `MOR-ENJ-M06-N07` Mutación: Sombra Gemela (variante) / Manada espectral (sin motor); arma equipada: Enjambre. Sistema afectado: Sombra Gemela + Enjambre.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 27905), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_enjambre` (Enjambre; `data/armas.json` l. 397; patrón `scripts/armas/patrones/enjambre.gd`); `wpn_sombra` (Sombra Gemela; `data/armas.json` l. 481; patrón `scripts/armas/patrones/sombra.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-ENJ-M06-N07` Mutación: Sombra Gemela (variante) / Manada espectral (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-ENJ-M06-N07` Mutación: Sombra Gemela (variante) / Manada espectral (sin motor); `MOR-ENJ-M06-N09` Notable: Manada espectral (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-ENJ-M06-N09` Notable: Manada espectral (sin motor).

<a id="mor-enj-m06-n09"></a>
#### 92. `MOR-ENJ-M06-N09` · Notable: Manada espectral

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Enjambre (`ENJ`) |
| Constelación | M06 · Manada espectral |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1844):

> MOR-ENJ-M06-N09 | Notable: Manada espectral | Notable | 2 | La sombra no cuenta como invocación independiente para límites. | M06-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 27922) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_sombra.
- Lo que no existe: Variante.
- Nodos de la misma constelación que sí tienen motor: `MOR-ENJ-M06-N01` (mod `dmg_invocacion`); `MOR-ENJ-M06-N02` (mod `dmg_invocacion`); `MOR-ENJ-M06-N03` (wmod `invocacion.duration`); `MOR-ENJ-M06-N04` (wmod `invocacion.speed`); `MOR-ENJ-M06-N05` (wmod `invocacion.duration`); `MOR-ENJ-M06-N06` (wmod `wpn_sombra.damage`); `MOR-ENJ-M06-N10` (mod `dmg_invocacion`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de MOR-ENJ-M06-N07.

**Dependencia que necesita.** nodo `MOR-ENJ-M06-N08` Sinergia: Manada espectral (sin motor); MOR-ENJ-M06-N07 (mutación de la constelación). Sistema afectado: Sombra Gemela.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 27922), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_sombra` (Sombra Gemela; `data/armas.json` l. 481; patrón `scripts/armas/patrones/sombra.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-ENJ-M06-N08` Sinergia: Manada espectral (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-ENJ-M06-N08` Sinergia: Manada espectral (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-pla-m03-n06"></a>
#### 93. `MOR-PLA-M03-N06` · Maestría: Toxina debilitante

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M03 · Toxina debilitante |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1934):

> MOR-PLA-M03-N06 | Maestría: Toxina debilitante | Medio | 2 | +3 % control cuerpo a cuerpo | M03-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 30051) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_latigo.
- Lo que no existe: Transformación de Tajo.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M03-N01` (mod `dmg_poison`); `MOR-PLA-M03-N02` (mod `dmg_poison`); `MOR-PLA-M03-N03` (mod `dur_poison`); `MOR-PLA-M03-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M03-N05` (perk `mor_vs_estado`); `MOR-PLA-M03-N08` (perk `sinergia_dano`); `MOR-PLA-M03-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** «Control cuerpo a cuerpo» y la ficha del Látigo.

**Dependencia que necesita.** nodo `MOR-PLA-M03-N05` Técnica: Toxina debilitante (con motor). Sistema afectado: Látigo de Zarzas (técnica).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 30051), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_latigo` (Látigo de Zarzas; `data/armas.json` l. 442; patrón `scripts/armas/patrones/latigo.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M03-N05` Técnica: Toxina debilitante (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M03-N05` Técnica: Toxina debilitante (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-pla-m03-n07"></a>
#### 94. `MOR-PLA-M03-N07` · Mutación: Látigo de Zarzas (técnica) / Toxina debilitante

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M03 · Toxina debilitante |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1935):

> MOR-PLA-M03-N07 | Mutación: Látigo de Zarzas (técnica) / Toxina debilitante | Mutación de arma | 2 | Tajo/Látigo heredado aplica debilidad: el objetivo causa 8 % menos daño durante 2 s. [Arma objetivo: Látigo de Zarzas (técnica); grupo de exclusividad: Látigo de Zarzas (técnica) / patrón principal.] | M03-N05

Arma objetivo según la Biblia: «Látigo de Zarzas (técnica)»; grupo de exclusividad: «Látigo de Zarzas (técnica) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 30067) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Látigo de Zarzas seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_latigo.
- Lo que no existe: Transformación de Tajo.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M03-N01` (mod `dmg_poison`); `MOR-PLA-M03-N02` (mod `dmg_poison`); `MOR-PLA-M03-N03` (mod `dur_poison`); `MOR-PLA-M03-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M03-N05` (perk `mor_vs_estado`); `MOR-PLA-M03-N08` (perk `sinergia_dano`); `MOR-PLA-M03-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la técnica.

**Dependencia que necesita.** nodo `MOR-PLA-M03-N05` Técnica: Toxina debilitante (con motor). Sistema afectado: Látigo de Zarzas (técnica).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 30067), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`); `wpn_latigo` (Látigo de Zarzas; `data/armas.json` l. 442; patrón `scripts/armas/patrones/latigo.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M03-N05` Técnica: Toxina debilitante (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M03-N05` Técnica: Toxina debilitante (con motor); `MOR-PLA-M03-N08` Sinergia: Toxina debilitante (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-PLA-M03-N08` Sinergia: Toxina debilitante (con motor).

<a id="mor-pla-m03-n09"></a>
#### 95. `MOR-PLA-M03-N09` · Notable: Toxina debilitante

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M03 · Toxina debilitante |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1937):

> MOR-PLA-M03-N09 | Notable: Toxina debilitante | Notable | 2 | El efecto de reducción de daño no se aplica a jefes; en jefe reduce 3 % durante 1 s. | M03-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 30112) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_latigo.
- Lo que no existe: Transformación de Tajo.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M03-N01` (mod `dmg_poison`); `MOR-PLA-M03-N02` (mod `dmg_poison`); `MOR-PLA-M03-N03` (mod `dur_poison`); `MOR-PLA-M03-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M03-N05` (perk `mor_vs_estado`); `MOR-PLA-M03-N08` (perk `sinergia_dano`); `MOR-PLA-M03-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de MOR-PLA-M03-N07.

**Dependencia que necesita.** nodo `MOR-PLA-M03-N08` Sinergia: Toxina debilitante (con motor); MOR-PLA-M03-N07 (mutación de la constelación). Sistema afectado: Látigo de Zarzas (técnica).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 30112), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_latigo` (Látigo de Zarzas; `data/armas.json` l. 442; patrón `scripts/armas/patrones/latigo.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M03-N08` Sinergia: Toxina debilitante (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M03-N08` Sinergia: Toxina debilitante (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-pla-m04-n05"></a>
#### 96. `MOR-PLA-M04-N05` · Técnica: Cultivo tóxico

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M04 · Cultivo tóxico |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | otra (`O`) |
| Estado | bug de código |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1943):

> MOR-PLA-M04-N05 | Técnica: Cultivo tóxico | Medio | 1 | +4 % duración de drones | M04-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 30249) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Drones permanentes.
- Lo que no existe: Duración de dron.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M04-N01` (mod `dmg_poison`); `MOR-PLA-M04-N02` (mod `dmg_poison`); `MOR-PLA-M04-N03` (mod `dur_poison`); `MOR-PLA-M04-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M04-N06` (wmod `wpn_enjambre.r_veneno_pct`); `MOR-PLA-M04-N07` (wmod `wpn_enjambre.r_veneno`); `MOR-PLA-M04-N08` (perk `mor_dron_nube`); `MOR-PLA-M04-N09` (perk `mor_cultivo`); `MOR-PLA-M04-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Bug de código: el código contradice un dato explícito de la Biblia. Duración de dron.

**Dato que falta.** La misma decisión que MOR-ENJ-M02-N06.

**Dependencia que necesita.** nodo `MOR-PLA-M04-N01` Acceso: Cultivo tóxico (con motor). Sistema afectado: Enjambre (drones).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 30249), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_enjambre` (Enjambre; `data/armas.json` l. 397; patrón `scripts/armas/patrones/enjambre.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Igual que MOR-ENJ-M02-N06.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M04-N01` Acceso: Cultivo tóxico (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M04-N01` Acceso: Cultivo tóxico (con motor); `MOR-PLA-M04-N06` Maestría: Cultivo tóxico (con motor); `MOR-PLA-M04-N07` Mutación: Enjambre / Cultivo tóxico (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-PLA-M04-N06` Maestría: Cultivo tóxico (con motor); `MOR-PLA-M04-N07` Mutación: Enjambre / Cultivo tóxico (con motor).

<a id="mor-pla-m09-n06"></a>
#### 97. `MOR-PLA-M09-N06` · Maestría: Parásito de élite

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M09 · Parásito de élite |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1994):

> MOR-PLA-M09-N06 | Maestría: Parásito de élite | Medio | 2 | +3 % duración de marca | M09-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 31504) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica Marca de Sentencia.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M09-N01` (mod `dmg_poison`); `MOR-PLA-M09-N02` (mod `dmg_poison`); `MOR-PLA-M09-N03` (mod `dur_poison`); `MOR-PLA-M09-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M09-N05` (perk `mor_vs_estado`); `MOR-PLA-M09-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** «Duración de marca» depende de la técnica.

**Dependencia que necesita.** nodo `MOR-PLA-M09-N05` Técnica: Parásito de élite (con motor). Sistema afectado: Muñeco del Verdugo (marca).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 31504), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M09-N05` Técnica: Parásito de élite (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M09-N05` Técnica: Parásito de élite (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-pla-m09-n07"></a>
#### 98. `MOR-PLA-M09-N07` · Mutación: Muñeco del Verdugo (marca) / Parásito de élite

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M09 · Parásito de élite |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1995):

> MOR-PLA-M09-N07 | Mutación: Muñeco del Verdugo (marca) / Parásito de élite | Mutación de arma | 2 | La marca de sentencia puede aplicarse con 5 marcas de Nanitos y detona al terminar veneno restante. [Arma objetivo: Muñeco del Verdugo (marca); grupo de exclusividad: Muñeco del Verdugo (marca) / patrón principal.] | M09-N05

Arma objetivo según la Biblia: «Muñeco del Verdugo (marca)»; grupo de exclusividad: «Muñeco del Verdugo (marca) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 31520) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Muñeco del Verdugo seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_marca; marcas de Nanitos.
- Lo que no existe: Técnica Marca de Sentencia.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M09-N01` (mod `dmg_poison`); `MOR-PLA-M09-N02` (mod `dmg_poison`); `MOR-PLA-M09-N03` (mod `dur_poison`); `MOR-PLA-M09-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M09-N05` (perk `mor_vs_estado`); `MOR-PLA-M09-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la técnica.

**Dependencia que necesita.** nodo `MOR-PLA-M09-N05` Técnica: Parásito de élite (con motor). Sistema afectado: Muñeco del Verdugo (marca) + Nanitos.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 31520), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`); `wpn_nanos` (Inyector de Nanitos; `data/armas.json` l. 630; patrón `scripts/armas/patrones/nanos.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M09-N05` Técnica: Parásito de élite (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M09-N05` Técnica: Parásito de élite (con motor); `MOR-PLA-M09-N08` Sinergia: Parásito de élite (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-PLA-M09-N08` Sinergia: Parásito de élite (sin motor).

<a id="mor-pla-m09-n08"></a>
#### 99. `MOR-PLA-M09-N08` · Sinergia: Parásito de élite

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M09 · Parásito de élite |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1996):

> MOR-PLA-M09-N08 | Sinergia: Parásito de élite | Sinergia | 2 | Si tienes Fotones, tiro cargado activa la detonación de marca. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 31539) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M09-N01` (mod `dmg_poison`); `MOR-PLA-M09-N02` (mod `dmg_poison`); `MOR-PLA-M09-N03` (mod `dur_poison`); `MOR-PLA-M09-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M09-N05` (perk `mor_vs_estado`); `MOR-PLA-M09-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de MOR-PLA-M09-N07.

**Dependencia que necesita.** nodo `MOR-PLA-M09-N07` Mutación: Muñeco del Verdugo (marca) / Parásito de élite (sin motor); arma equipada: Fotones. Sistema afectado: Marca de Sentencia + Lanza de Fotones.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 31539), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`); `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M09-N07` Mutación: Muñeco del Verdugo (marca) / Parásito de élite (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M09-N07` Mutación: Muñeco del Verdugo (marca) / Parásito de élite (sin motor); `MOR-PLA-M09-N09` Notable: Parásito de élite (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-PLA-M09-N09` Notable: Parásito de élite (sin motor).

<a id="mor-pla-m09-n09"></a>
#### 100. `MOR-PLA-M09-N09` · Notable: Parásito de élite

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Plaga (`PLA`) |
| Constelación | M09 · Parásito de élite |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1997):

> MOR-PLA-M09-N09 | Notable: Parásito de élite | Notable | 2 | La detonación usa el menor entre 20 % vida faltante y 120 daño base, para no escalar sin límite. | M09-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 31556) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica.
- Nodos de la misma constelación que sí tienen motor: `MOR-PLA-M09-N01` (mod `dmg_poison`); `MOR-PLA-M09-N02` (mod `dmg_poison`); `MOR-PLA-M09-N03` (mod `dur_poison`); `MOR-PLA-M09-N04` (mod `dmg_vs_alterado`); `MOR-PLA-M09-N05` (perk `mor_vs_estado`); `MOR-PLA-M09-N10` (mod `dmg_poison`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de MOR-PLA-M09-N07.

**Dependencia que necesita.** nodo `MOR-PLA-M09-N08` Sinergia: Parásito de élite (sin motor); MOR-PLA-M09-N07 (mutación de la constelación). Sistema afectado: Marca de Sentencia.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 31556), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-PLA-M09-N08` Sinergia: Parásito de élite (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-PLA-M09-N08` Sinergia: Parásito de élite (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-sac-m04-n06"></a>
#### 101. `MOR-SAC-M04-N06` · Maestría: Precio de la carne

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Sacrificio (`SAC`) |
| Constelación | M04 · Precio de la carne |
| Posición y tipo | N06 · Medio (Biblia: «Medio»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2067):

> MOR-SAC-M04-N06 | Maestría: Precio de la carne | Medio | 2 | +3 % curación por bajas | M04-N05

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 33193) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Curación del héroe.
- Lo que no existe: Curación por bajas.
- Nodos de la misma constelación que sí tienen motor: `MOR-SAC-M04-N01` (mod `dmg_expl_invocacion`); `MOR-SAC-M04-N02` (mod `dmg_invocacion`); `MOR-SAC-M04-N03` (wmod `todas.burst_pct`); `MOR-SAC-M04-N04` (mod `lifesteal`); `MOR-SAC-M04-N05` (wmod `wpn_nanos.sec_dano`); `MOR-SAC-M04-N07` (wmod `wpn_nanos.eclosion_vida`, wmod `wpn_nanos.duplica`); `MOR-SAC-M04-N08` (perk `mor_colmillo_cura`); `MOR-SAC-M04-N09` (perk `mor_precio`); `MOR-SAC-M04-N10` (mod `dmg_expl_invocacion`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** De qué curación se habla.

**Dependencia que necesita.** nodo `MOR-SAC-M04-N05` Técnica: Precio de la carne (con motor). Sistema afectado: Héroe (curación).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 33193), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-SAC-M04-N05` Técnica: Precio de la carne (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-SAC-M04-N05` Técnica: Precio de la carne (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

<a id="mor-sac-m11-n08"></a>
#### 102. `MOR-SAC-M11-N08` · Sinergia: Sacrificio colectivo

| Campo | Dato |
|---|---|
| Héroe | Morvan (`hero_morvan`) |
| Especialización (zona) | Sacrificio (`SAC`) |
| Constelación | M11 · Sacrificio colectivo |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 2139):

> MOR-SAC-M11-N08 | Sinergia: Sacrificio colectivo | Sinergia | 2 | Si tienes Lobo, el espíritu recibe primer bonus. | M11-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 34968) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Lobo y tótem.
- Lo que no existe: «Primer bonus».
- Nodos de la misma constelación que sí tienen motor: `MOR-SAC-M11-N01` (mod `dmg_expl_invocacion`); `MOR-SAC-M11-N02` (mod `dmg_invocacion`); `MOR-SAC-M11-N03` (wmod `todas.burst_pct`); `MOR-SAC-M11-N04` (mod `lifesteal`); `MOR-SAC-M11-N05` (wmod `wpn_totem.vida_inv`); `MOR-SAC-M11-N06` (mod `dmg_invocacion`); `MOR-SAC-M11-N07` (perk `mor_totem_caido`); `MOR-SAC-M11-N09` (perk `mor_aclaracion`); `MOR-SAC-M11-N10` (mod `dmg_expl_invocacion`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué bonus recibe el Lobo y qué es «primer».

**Dependencia que necesita.** nodo `MOR-SAC-M11-N07` Mutación: Tótem de Tormenta / Sacrificio colectivo (con motor); arma equipada: Lobo. Sistema afectado: Espíritu Lobo + Tótem.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 34968), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/morvan.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/morvan.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_lobo` (Espíritu Lobo; `data/armas.json` l. 269; patrón `scripts/armas/patrones/cazador.gd`); `wpn_totem` (Tótem de Tormenta; `data/armas.json` l. 290; patrón `scripts/armas/patrones/torreta.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `MOR-SAC-M11-N07` Mutación: Tótem de Tormenta / Sacrificio colectivo (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `MOR-SAC-M11-N07` Mutación: Tótem de Tormenta / Sacrificio colectivo (con motor); `MOR-SAC-M11-N09` Notable: Sacrificio colectivo (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `MOR-SAC-M11-N09` Notable: Sacrificio colectivo (con motor).

<a id="syl-ace-m01-n08"></a>
#### 103. `SYL-ACE-M01-N08` · Sinergia: Camuflaje táctico

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Acecho (`ACE`) |
| Constelación | M01 · Camuflaje táctico |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | visual/decisión de diseño (`D`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1670):

> SYL-ACE-M01-N08 | Sinergia: Camuflaje táctico | Sinergia | 2 | Si tienes Frasco, nube oculta visualmente el brillo de la mina, pero conserva señal al jugador. | M01-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 23695) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas visibles para el jugador; los enemigos no reaccionan al brillo.
- Lo que no existe: Ocultación visual.
- Nodos de la misma constelación que sí tienen motor: `SYL-ACE-M01-N01` (mod `dmg_vs_marcado`); `SYL-ACE-M01-N02` (mod `dmg_vs_marcado`); `SYL-ACE-M01-N03` (wmod `trampa.duration`); `SYL-ACE-M01-N04` (perk `syl_prob_estado`); `SYL-ACE-M01-N05` (wmod `wpn_minas.duration`); `SYL-ACE-M01-N06` (perk `syl_emboscada`); `SYL-ACE-M01-N07` (perk `syl_mina_oculta`); `SYL-ACE-M01-N09` (perk `syl_mina_expone`); `SYL-ACE-M01-N10` (mod `dmg_vs_marcado`).

**Por qué está incompleto.** Solo cambia lo que se ve, o depende de una decisión de diseño.

**Dato que falta.** Confirmar que es trabajo de arte.

**Dependencia que necesita.** nodo `SYL-ACE-M01-N07` Mutación: Minas Rúnicas / Camuflaje táctico (con motor); arma equipada: Frasco. Sistema afectado: Frasco + Minas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 23695), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`); `wpn_frasco` (Frasco de Ponzoña; `data/armas.json` l. 206; patrón `scripts/armas/patrones/frasco.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Efecto visual.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-ACE-M01-N07` Mutación: Minas Rúnicas / Camuflaje táctico (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-ACE-M01-N07` Mutación: Minas Rúnicas / Camuflaje táctico (con motor); `SYL-ACE-M01-N09` Notable: Camuflaje táctico (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-ACE-M01-N09` Notable: Camuflaje táctico (con motor).

<a id="syl-ace-m09-n07"></a>
#### 104. `SYL-ACE-M09-N07` · Mutación: Lanza de Fotones / Emboscada de precisión

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Acecho (`ACE`) |
| Constelación | M09 · Emboscada de precisión |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | visual/decisión de diseño (`D`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1749):

> SYL-ACE-M09-N07 | Mutación: Lanza de Fotones / Emboscada de precisión | Mutación de arma | 2 | La carga no emite el brillo de aviso hasta los últimos 0,2 s, pero mantiene sonido de carga para el jugador. [Arma objetivo: Lanza de Fotones; grupo de exclusividad: Lanza de Fotones / patrón principal.] | M09-N05

Arma objetivo según la Biblia: «Lanza de Fotones»; grupo de exclusividad: «Lanza de Fotones / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 25630) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Carga de la Lanza.
- Lo que no existe: Reacción enemiga al brillo.
- Nodos de la misma constelación que sí tienen motor: `SYL-ACE-M09-N01` (mod `dmg_vs_marcado`); `SYL-ACE-M09-N02` (mod `dmg_vs_marcado`); `SYL-ACE-M09-N03` (wmod `trampa.duration`); `SYL-ACE-M09-N04` (perk `syl_prob_estado`); `SYL-ACE-M09-N05` (wmod `wpn_foton.carga`); `SYL-ACE-M09-N06` (perk `syl_dormido`); `SYL-ACE-M09-N08` (perk `syl_foton_mina`); `SYL-ACE-M09-N09` (perk `syl_primer_sala`); `SYL-ACE-M09-N10` (mod `dmg_vs_marcado`).

**Por qué está incompleto.** Solo cambia lo que se ve, o depende de una decisión de diseño.

**Dato que falta.** Confirmar que es arte o qué hacen los enemigos al verlo.

**Dependencia que necesita.** nodo `SYL-ACE-M09-N05` Técnica: Emboscada de precisión (con motor). Sistema afectado: Lanza de Fotones (brillo de carga).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 25630), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Efecto visual.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-ACE-M09-N05` Técnica: Emboscada de precisión (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-ACE-M09-N05` Técnica: Emboscada de precisión (con motor); `SYL-ACE-M09-N08` Sinergia: Emboscada de precisión (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-ACE-M09-N08` Sinergia: Emboscada de precisión (con motor).

<a id="syl-hos-m02-n05"></a>
#### 105. `SYL-HOS-M02-N05` · Técnica: Ráfaga de salida

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Hostigamiento (`HOS`) |
| Constelación | M02 · Ráfaga de salida |
| Posición y tipo | N05 · Medio (Biblia: «Medio»); coste 1 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1554):

> SYL-HOS-M02-N05 | Técnica: Ráfaga de salida | Medio | 1 | +4 % velocidad de cambio | M02-N01

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 20924) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 1 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Cambio de arma instantáneo.
- Lo que no existe: Tiempo de cambio.
- Nodos de la misma constelación que sí tienen motor: `SYL-HOS-M02-N01` (mod `move_speed`); `SYL-HOS-M02-N02` (mod `move_speed`); `SYL-HOS-M02-N03` (mod `proj_speed_pct`); `SYL-HOS-M02-N04` (perk `en_movimiento`); `SYL-HOS-M02-N06` (mod `attack_speed_pct`); `SYL-HOS-M02-N07` (perk `syl_rafaga_salida`); `SYL-HOS-M02-N08` (perk `syl_cambio_critico`); `SYL-HOS-M02-N09` (perk `syl_cambio_sec`); `SYL-HOS-M02-N10` (mod `move_speed`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Si cambiar de arma tarda y cuánto.

**Dependencia que necesita.** nodo `SYL-HOS-M02-N01` Acceso: Ráfaga de salida (con motor). Sistema afectado: Cambio de arma.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 20924), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-HOS-M02-N01` Acceso: Ráfaga de salida (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-HOS-M02-N01` Acceso: Ráfaga de salida (con motor); `SYL-HOS-M02-N06` Maestría: Ráfaga de salida (con motor); `SYL-HOS-M02-N07` Mutación: Carabina de Pulsos / Ráfaga de salida (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-HOS-M02-N06` Maestría: Ráfaga de salida (con motor); `SYL-HOS-M02-N07` Mutación: Carabina de Pulsos / Ráfaga de salida (con motor).

<a id="syl-hos-m08-n08"></a>
#### 106. `SYL-HOS-M08-N08` · Sinergia: Rastro de caza

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Hostigamiento (`HOS`) |
| Constelación | M08 · Rastro de caza |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | visual/decisión de diseño (`D`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1617):

> SYL-HOS-M08-N08 | Sinergia: Rastro de caza | Sinergia | 2 | Si tienes Minas, los microdardos revelan minas cercanas. | M08-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 22468) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Minas siempre dibujadas; oscuridad limita la vista.
- Lo que no existe: Revelado de minas.
- Nodos de la misma constelación que sí tienen motor: `SYL-HOS-M08-N01` (mod `move_speed`); `SYL-HOS-M08-N02` (mod `move_speed`); `SYL-HOS-M08-N03` (mod `proj_speed_pct`); `SYL-HOS-M08-N04` (perk `en_movimiento`); `SYL-HOS-M08-N05` (perk `entero_pct`); `SYL-HOS-M08-N06` (wmod `wpn_nanos.marca_dur`); `SYL-HOS-M08-N07` (perk `syl_microdardos`); `SYL-HOS-M08-N09` (perk `syl_limite`); `SYL-HOS-M08-N10` (mod `move_speed`).

**Por qué está incompleto.** Solo cambia lo que se ve, o depende de una decisión de diseño.

**Dato que falta.** Si las minas lejanas deben verse en la oscuridad.

**Dependencia que necesita.** nodo `SYL-HOS-M08-N07` Mutación: Inyector de Nanitos / Rastro de caza (con motor); arma equipada: Minas. Sistema afectado: Microdardos + Minas.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 22468), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_minas` (Minas Rúnicas; `data/armas.json` l. 185; patrón `scripts/armas/patrones/mina.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de decisión.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-HOS-M08-N07` Mutación: Inyector de Nanitos / Rastro de caza (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-HOS-M08-N07` Mutación: Inyector de Nanitos / Rastro de caza (con motor); `SYL-HOS-M08-N09` Clave: Rastro de caza (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-HOS-M08-N09` Clave: Rastro de caza (con motor).

<a id="syl-pre-m09-n08"></a>
#### 107. `SYL-PRE-M09-N08` · Sinergia: Doble confirmación

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Precisión (`PRE`) |
| Constelación | M09 · Doble confirmación |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | cifra/terminología incompleta (`T`) |
| Estado | requiere diseño |
| Incidencias | INC-07 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1504):

> SYL-PRE-M09-N08 | Sinergia: Doble confirmación | Sinergia | 2 | Si tienes Tajo, el retroceso de escopeta permite reposicionar el siguiente tiro. | M09-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 19810) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: Retroceso de la Escopeta.
- Lo que no existe: «Reposicionar el siguiente tiro».
- Nodos de la misma constelación que sí tienen motor: `SYL-PRE-M09-N01` (mod `dmg_precision`); `SYL-PRE-M09-N02` (mod `dmg_proyectil`); `SYL-PRE-M09-N03` (mod `crit_chance`); `SYL-PRE-M09-N04` (mod `dmg_vs_marcado`); `SYL-PRE-M09-N05` (wmod `wpn_crio.damage`); `SYL-PRE-M09-N06` (wmod `wpn_crio.spread`); `SYL-PRE-M09-N07` (perk `syl_esquirlas_flecha`); `SYL-PRE-M09-N09` (perk `syl_limite`); `SYL-PRE-M09-N10` (mod `dmg_precision`).

**Por qué está incompleto.** Usa un término o una cifra que la Biblia no define o no da completa. El sistema base existe.

**Dato que falta.** Qué cambia en el siguiente tiro.

**Dependencia que necesita.** nodo `SYL-PRE-M09-N07` Mutación: Escopeta Criogénica / Doble confirmación (con motor); arma equipada: Tajo. Sistema afectado: Escopeta + Tajo.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 19810), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`); `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Pendiente de definición.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-PRE-M09-N07` Mutación: Escopeta Criogénica / Doble confirmación (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-PRE-M09-N07` Mutación: Escopeta Criogénica / Doble confirmación (con motor); `SYL-PRE-M09-N09` Notable: Doble confirmación (con motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-PRE-M09-N09` Notable: Doble confirmación (con motor).

<a id="syl-pre-m10-n07"></a>
#### 108. `SYL-PRE-M10-N07` · Mutación: Muñeco del Verdugo (variante) / Ejecución limpia

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Precisión (`PRE`) |
| Constelación | M10 · Ejecución limpia |
| Posición y tipo | N07 · Mutación de arma (Biblia: «Mutación de arma»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1513):

> SYL-PRE-M10-N07 | Mutación: Muñeco del Verdugo (variante) / Ejecución limpia | Mutación de arma | 2 | Marca de Sentencia se coloca con tiro preciso y explota antes si recibe un crítico. [Arma objetivo: Muñeco del Verdugo (variante); grupo de exclusividad: Muñeco del Verdugo (variante) / patrón principal.] | M10-N05

Arma objetivo según la Biblia: «Muñeco del Verdugo (variante)»; grupo de exclusividad: «Muñeco del Verdugo (variante) / patrón principal» (`nodos.json`).

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 20020) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»
Además lleva el aviso de datos «Mutación de variante (INC-02): se aprende, pero solo actúa con la variante Muñeco del Verdugo seleccionada y activa.» (`herramientas/arbol_desde_biblia.py:81-88`, que la interfaz muestra en `arbol.gd:392`).

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica Marca de Sentencia.
- Nodos de la misma constelación que sí tienen motor: `SYL-PRE-M10-N01` (mod `dmg_precision`); `SYL-PRE-M10-N02` (mod `dmg_proyectil`); `SYL-PRE-M10-N03` (mod `crit_chance`); `SYL-PRE-M10-N04` (mod `dmg_vs_marcado`); `SYL-PRE-M10-N05` (perk `syl_bajo_vida`); `SYL-PRE-M10-N06` (mod `crit_mult_bonus`); `SYL-PRE-M10-N10` (mod `dmg_precision`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Ficha de la técnica.

**Dependencia que necesita.** nodo `SYL-PRE-M10-N05` Técnica: Ejecución limpia (con motor). Sistema afectado: Muñeco del Verdugo (técnica Marca de Sentencia).

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 20020), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-PRE-M10-N05` Técnica: Ejecución limpia (con motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-PRE-M10-N05` Técnica: Ejecución limpia (con motor); `SYL-PRE-M10-N08` Sinergia: Ejecución limpia (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-PRE-M10-N08` Sinergia: Ejecución limpia (sin motor).

<a id="syl-pre-m10-n08"></a>
#### 109. `SYL-PRE-M10-N08` · Sinergia: Ejecución limpia

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Precisión (`PRE`) |
| Constelación | M10 · Ejecución limpia |
| Posición y tipo | N08 · Sinergia (Biblia: «Sinergia»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1514):

> SYL-PRE-M10-N08 | Sinergia: Ejecución limpia | Sinergia | 2 | Si tienes Lanza Fotones, un tiro perfecto detona la marca con +20 %. | M10-N07

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 20039) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica.
- Nodos de la misma constelación que sí tienen motor: `SYL-PRE-M10-N01` (mod `dmg_precision`); `SYL-PRE-M10-N02` (mod `dmg_proyectil`); `SYL-PRE-M10-N03` (mod `crit_chance`); `SYL-PRE-M10-N04` (mod `dmg_vs_marcado`); `SYL-PRE-M10-N05` (perk `syl_bajo_vida`); `SYL-PRE-M10-N06` (mod `crit_mult_bonus`); `SYL-PRE-M10-N10` (mod `dmg_precision`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de SYL-PRE-M10-N07.

**Dependencia que necesita.** nodo `SYL-PRE-M10-N07` Mutación: Muñeco del Verdugo (variante) / Ejecución limpia (sin motor); arma equipada: Lanza Fotones. Sistema afectado: Marca de Sentencia + Lanza de Fotones.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 20039), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`); `wpn_foton` (Lanza de Fotones; `data/armas.json` l. 564; patrón `scripts/armas/patrones/foton.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-PRE-M10-N07` Mutación: Muñeco del Verdugo (variante) / Ejecución limpia (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-PRE-M10-N07` Mutación: Muñeco del Verdugo (variante) / Ejecución limpia (sin motor); `SYL-PRE-M10-N09` Notable: Ejecución limpia (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: `SYL-PRE-M10-N09` Notable: Ejecución limpia (sin motor).

<a id="syl-pre-m10-n09"></a>
#### 110. `SYL-PRE-M10-N09` · Notable: Ejecución limpia

| Campo | Dato |
|---|---|
| Héroe | Sylva (`hero_sylva`) |
| Especialización (zona) | Precisión (`PRE`) |
| Constelación | M10 · Ejecución limpia |
| Posición y tipo | N09 · Notable (Biblia: «Notable»); coste 2 |
| Clasificación | variante sin ficha (`V`) |
| Estado | requiere diseño |
| Incidencias | INC-07, INC-02 |

**Texto literal de la Biblia** (`biblia.txt`, línea 1515):

> SYL-PRE-M10-N09 | Notable: Ejecución limpia | Notable | 2 | La marca no mata jefes automáticamente; causa daño calculado y abre ventana breve. | M10-N08

**Efecto actual en el juego.** Ninguno. En `data/arboles.json` (línea 20056) el nodo no tiene `perks`, `wmods` ni `mods`. Se puede aprender y gasta 2 punto(s), pero `Perfil.bonos()` no le saca nada y el árbol muestra «Este efecto todavía no está programado.»

- Código parcial o relacionado que ya existe: wpn_marca.
- Lo que no existe: Técnica.
- Nodos de la misma constelación que sí tienen motor: `SYL-PRE-M10-N01` (mod `dmg_precision`); `SYL-PRE-M10-N02` (mod `dmg_proyectil`); `SYL-PRE-M10-N03` (mod `crit_chance`); `SYL-PRE-M10-N04` (mod `dmg_vs_marcado`); `SYL-PRE-M10-N05` (perk `syl_bajo_vida`); `SYL-PRE-M10-N06` (mod `crit_mult_bonus`); `SYL-PRE-M10-N10` (mod `dmg_precision`).

**Por qué está incompleto.** Depende de una variante de un arma antigua (INC-02). La Biblia no da la ficha de la variante y el juego no tiene forma de elegirla ni activarla.

**Dato que falta.** Depende de SYL-PRE-M10-N07; «ventana breve» sin cifra.

**Dependencia que necesita.** nodo `SYL-PRE-M10-N08` Sinergia: Ejecución limpia (sin motor); SYL-PRE-M10-N07 (mutación de la constelación). Sistema afectado: Marca de Sentencia contra jefes.

**Archivos y sistemas que tocaría.**

- Dato del nodo: `data/arboles.json` (línea 20056), generado por `herramientas/arbol_desde_biblia.py` desde `herramientas/arbol_heroes/sylva.py`.
- Efectos propios del héroe: `scripts/partida/perks_heroe/sylva.gd`; reglas genéricas en `scripts/partida/perks.gd`.
- Armas nombradas (búsqueda por nombre en el texto de la Biblia y en el catálogo): `wpn_marca` (Muñeco del Verdugo; `data/armas.json` l. 468; patrón `scripts/armas/patrones/marca.gd`).
- Variantes (INC-02): ver `docs/para_disenador/VARIANTES_ARMAS.md`.
- Propuesta técnica del catálogo (orientativa, **no es diseño**): Decidir cómo se elige y activa la variante (INC-02) y dar su ficha.

**Requisitos en el árbol.**

- Prerrequisito en la Biblia (`requiere` en `nodos.json`): `SYL-PRE-M10-N08` Sinergia: Ejecución limpia (sin motor).
- Conexiones en `data/arboles.json` (`enlaces`, en los dos sentidos): `SYL-PRE-M10-N08` Sinergia: Ejecución limpia (sin motor). El nodo se puede aprender si está unido a uno ya aprendido (`scripts/meta/perfil.gd:148-150`).
- Requisito duro (`pide`, `perfil.gd:152-153`): ninguno.
- Nodos que lo piden en la Biblia: ninguno.

---

<a id="parte-3"></a>

# Parte 3 · Las 7 variantes de arma

*(archivo original: `VARIANTES_ARMAS.md`)*

## Variantes de armas antiguas (INC-02)

Documento para el diseñador. Rama `disenador-b` (desde desarrollo adc1171). **Solo documentación**: no se ha cambiado ningún arma, nodo ni oferta.

### Cuántas son

El dueño pide «las siete variantes pendientes». El recuento real es este:

- **7 identidades** en total: Muñeco del Verdugo, Escopeta Criogénica térmica, Bola de Fuego, Sombra Gemela, Látigo de Zarzas, Centella Errante y Carámbanos.
- **6 tienen ID antiguo** en `data/armas.json`: `wpn_marca`, `wpn_bola`, `wpn_sombra`, `wpn_latigo`, `wpn_centella` y `wpn_carambano`. La variante térmica no tiene ni ID antiguo ni fila en la tabla de migración de la Biblia (l. 491–504).
- **6 tienen nodos del árbol que dependen de ellas** y necesitan una ficha completa para que esos nodos funcionen: todas menos Carámbanos. En total son **27 nodos**, la clase «variante sin ficha» del catálogo.
- **Carámbanos no necesita ficha para el árbol**, porque ningún nodo depende de ella. Solo hace falta decidir su migración (evolución alternativa Ventisca) para la colección.

INC-02 (`docs/renovacion/INCIDENCIAS_BIBLIA.md:25-44`) también hablaba de «7 identidades», pero contaba la variante térmica y no Carámbanos: 8 filas de mutación, porque el Muñeco sale en tres. Aquí aparecen las 7 que nombra el dueño, con Carámbanos incluido. Otras armas antiguas de `armas.json` no son variantes: Baraja del Destino pasa a ser reliquia (l. 502), Abanico de Dagas pasa a ser un modo de la Flecha (l. 495), y Disco Rebotador y Lanza de Fotones se mantienen como familias propias (l. 496–497).

### Lo que vale para todas

- **Regla de la Biblia.** «Cada arma tiene una evolución principal y, cuando se indica en la migración, una variante alternativa heredada (no ambas a la vez)» (l. 608). §3 añade: «No borrar los datos ni los iconos de las armas legadas antes de ejecutar esta tabla» (l. 492).
- **Regla de INC-02.** Una mutación dirigida a una variante solo actúa si la variante está «seleccionada y activa» (`INCIDENCIAS_BIBLIA.md:30`). Los 8 N07 de variante llevan un aviso en los datos (`herramientas/arbol_desde_biblia.py:81-85`).
- **No hay selector.** El juego no tiene ningún mecanismo para elegir una variante o una evolución alternativa. La función `evolucion_alternativa` de `scripts/partida/partida.gd:424-431` es otra cosa: da oro, niveles o material cuando no hay evolución elegible.
- **Hallazgo: las armas antiguas siguen saliendo como armas independientes.** `scripts/partida/ofertas.gd:15-20` ofrece como «arma nueva» cualquier arma de `Datos.t.armas` que no lleves, si hay hueco y `Perfil.contenido_libre(id)` es verdadero. Las de apuntar (`control: manual`) se saltan sin mira (línea 18). `contenido_libre` (`scripts/meta/perfil.gd:283-286`) devuelve verdadero si el arma no tiene `bloqueo`, y ninguna de las seis armas antiguas lo tiene. Además ninguna es manual. **Por tanto se pueden ofrecer en cualquier partida**, lo que contradice §3 («no se crean espacios de arma nuevos ni familias independientes», INC-02). La auditoría del Prompt 01 decía «si un perfil las tiene libres»; con los datos actuales lo están siempre. No se ha cambiado nada.
- **Las pruebas de equilibrio las usan como armas sueltas.** `tests/perfiles_equilibrio.json` (líneas 4–7) incluye `wpn_marca`, `wpn_bola`, `wpn_carambano` y `wpn_sombra` en sus perfiles, así que los resultados de equilibrio medidos cuentan con ellas.

| Variante | ID antiguo | Arma de origen (Biblia) | Fila de migración | Nodos que dependen | Se ofrece suelta |
|---|---|---|---|---|---|
| Muñeco del Verdugo → técnica «Marca de Sentencia» | `wpn_marca` (l. 468) | `wpn_graviton` | l. 500 | 10 | sí (`ofertas.gd:15-20`) |
| Escopeta Criogénica (variante térmica) | — (no existe) | `wpn_crio` | no hay | 3 | no (no existe) |
| Bola de Fuego / Sol Moribundo | `wpn_bola` (l. 136) | `wpn_saeta` | l. 494 | 4 | sí (`ofertas.gd:15-20`) |
| Sombra Gemela / Corte de las Sombras | `wpn_sombra` (l. 481) | `wpn_lobo` | l. 501 | 3 | sí (`ofertas.gd:15-20`) |
| Látigo de Zarzas / Zarza Devoradora | `wpn_latigo` (l. 442) | `wpn_tajo` | l. 499 | 4 | sí (`ofertas.gd:15-20`) |
| Centella Errante / Corazón de Tormenta | `wpn_centella` (l. 507) | `wpn_chispa` | l. 503 | 3 | sí (`ofertas.gd:15-20`) |
| Carámbanos / Ventisca | `wpn_carambano` (l. 455) | `wpn_crio` | l. 498 | 0 | sí (`ofertas.gd:15-20`) |

### 1. Muñeco del Verdugo → técnica «Marca de Sentencia»

#### Arma de origen según la Biblia

La tabla de migración da **dos destinos posibles**: «Módulo de ejecución de Proyector de Singularidades» (`wpn_graviton`, ficha en l. 83) **o** «nodo especial de Precisión/Acecho». El progreso de la antigua arma se convierte en «el desbloqueo de la técnica Marca de Sentencia». Los nodos que la usan están en Kaela·Cólera, Sylva·Precisión y Morvan·Plaga. Ninguno está en una constelación del Proyector, así que el destino real sigue abierto.

> l. 500: Muñeco del Verdugo / Sentencia Final | Módulo de ejecución de Proyector de Singularidades o nodo especial de Precisión/Acecho. | Migrar progreso al desbloqueo de la técnica Marca de Sentencia.

Arma de origen en los datos: `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`). Su evolución principal es «Horizonte de Sucesos» (requisitos: pas_lente 3, colapsados 30).

#### ID antiguo y comportamiento actual

`wpn_marca` está en `data/armas.json` (línea 468) y usa el patrón `scripts/armas/patrones/marca.gd` (56 líneas). Elemento `arcane`, etiquetas `maldicion`, icono `sello`.

Descripción en los datos: «Maldice al enemigo con más vida. Cuanto más herido esté al cumplirse el plazo, más daña.»

| Nivel | Parámetros (los niveles 2–8 se acumulan; `data/armas.json`, contrato D-030) |
|---|---|
| 1 (base) | damage 130, cooldown 2.6, crit_chance 0.05, crit_mult 2, range 600, count 1, delay 1.0, falta 1.0 |
| 2 | damage 175 |
| 3 | count 2 |
| 4 | cooldown 2.1 |
| 5 | salta 2. «Si la presa muere antes, la maldición salta a otra» |
| 6 | damage 250 |
| 7 | burst_radius 110, burst_pct 0.5. «La maldición estalla al cumplirse» |
| 8 | count 3, damage 320, delay 0.7 |
| Evolución | Sentencia Final: Seis condenas a la vez, implacables con los heridos. Requisito: pas_mascara nivel 1. Parámetros: damage 400, count 6, falta 2.0, cooldown 1.6, burst_radius 150 |

**¿Se ofrece como arma independiente?** Sí. No tiene `bloqueo` ni `control: manual`, así que `ofertas.gd:15-20` la puede ofrecer como arma nueva en cualquier partida en la que quede hueco.

#### Nodos del árbol que dependen de ella

| Nodo | Tipo | Texto de la Biblia (línea) | Grupo de exclusividad (N07) | Motor |
|---|---|---|---|---|
| `KAE-COL-M11-N07` Mutación: Muñeco del Verdugo (variante) / Ejecutora | Mutación de arma | «La técnica Marca de Sentencia heredada se activa al golpear 4 veces al mismo enemigo; la marca tarda 0,7 s.» (l. 908) | Muñeco del Verdugo (variante) / patrón principal | sin motor |
| `KAE-COL-M11-N08` Sinergia: Ejecutora | Sinergia | «Si tienes Flecha, una marca puede fijarse con tiro preciso.» (l. 909) | — | sin motor |
| `KAE-COL-M11-N09` Notable: Ejecutora | Notable | «Los normales marcados que caen bajo 8 % vida explotan al 45 % de daño marcado; CD por objetivo 6 s.» (l. 910) | — | sin motor |
| `SYL-PRE-M10-N07` Mutación: Muñeco del Verdugo (variante) / Ejecución limpia | Mutación de arma | «Marca de Sentencia se coloca con tiro preciso y explota antes si recibe un crítico.» (l. 1513) | Muñeco del Verdugo (variante) / patrón principal | sin motor |
| `SYL-PRE-M10-N08` Sinergia: Ejecución limpia | Sinergia | «Si tienes Lanza Fotones, un tiro perfecto detona la marca con +20 %.» (l. 1514) | — | sin motor |
| `SYL-PRE-M10-N09` Notable: Ejecución limpia | Notable | «La marca no mata jefes automáticamente; causa daño calculado y abre ventana breve.» (l. 1515) | — | sin motor |
| `MOR-PLA-M09-N06` Maestría: Parásito de élite | Medio | «+3 % duración de marca» (l. 1994) | — | sin motor |
| `MOR-PLA-M09-N07` Mutación: Muñeco del Verdugo (marca) / Parásito de élite | Mutación de arma | «La marca de sentencia puede aplicarse con 5 marcas de Nanitos y detona al terminar veneno restante.» (l. 1995) | Muñeco del Verdugo (marca) / patrón principal | sin motor |
| `MOR-PLA-M09-N08` Sinergia: Parásito de élite | Sinergia | «Si tienes Fotones, tiro cargado activa la detonación de marca.» (l. 1996) | — | sin motor |
| `MOR-PLA-M09-N09` Notable: Parásito de élite | Notable | «La detonación usa el menor entre 20 % vida faltante y 120 daño base, para no escalar sin límite.» (l. 1997) | — | sin motor |

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | La Biblia da **tres activaciones distintas**, una por nodo: «al golpear 4 veces al mismo enemigo; la marca tarda 0,7 s» (KAE-COL-M11-N07, l. 908); «se coloca con tiro preciso y explota antes si recibe un crítico» (SYL-PRE-M10-N07, l. 1513); «puede aplicarse con 5 marcas de Nanitos y detona al terminar veneno restante» (MOR-PLA-M09-N07, l. 1995). **Falta** la técnica base común a las tres. | Marca a los enemigos con más vida dentro del alcance y, cuando se cumple la espera (`delay`), golpea según la vida que les falta (`marca.gd:1-14`). |
| Daño | **Falta.** | Base 130; L6 250; L8 320. El multiplicador por vida que falta (`falta`) vale 1,0. |
| Cadencia | **Falta.** | CD 2,6 s; 2,1 s desde L4. |
| Alcance | **Falta.** | 600 px. |
| Niveles | **Falta:** ¿una técnica tiene niveles propios o hereda los del arma de origen? | 7 mejoras (L2–L8); ver tabla. |
| Evolución | **Falta.** | Sentencia Final (requiere `pas_mascara` nivel 1). |
| Interacción con las mutaciones del arma de origen | **Falta.** Si es módulo del Proyector, no se sabe cómo convive con el grupo de exclusividad de sus N07. Los N07 de la técnica tienen su propio grupo (ver tabla de nodos). | — |
| Jefes | SYL-PRE-M10-N09 («contra jefes») habla de una «ventana breve» sin cifra. | Sin regla especial. |
| Selección y activación | INC-02 exige que la variante esté «seleccionada y activa». **Falta** el mecanismo: el juego no tiene ningún selector de variantes. | — |
| Visual | La Biblia no describe el aspecto. | Iconos `assets/sprites/iconos/sello.png` y `sentencia.png`. |
| Sonido | La Biblia no lo describe. | `Audio.sfx("sello")` en `scripts/armas/patrones/marca.gd:45` (`assets/audio/sonidos/sello.wav`). |

#### Archivos y patrones

- Datos: `data/armas.json` (línea 468).
- Patrón: `scripts/armas/patrones/marca.gd`, que hereda de `scripts/armas/patron_arma.gd`.
- Iconos: `assets/sprites/iconos/sello.png`, `assets/sprites/iconos/sentencia.png`.
- Sonido: `Audio.sfx("sello")` en `scripts/armas/patrones/marca.gd:45` (`assets/audio/sonidos/sello.wav`).
- Pasivas que la nombran como sinergia: `pas_mascara` (Máscara Temeraria; `data/pasivas.json` l. 37).
- Arma de origen: `wpn_graviton` (Proyector de Singularidades; `data/armas.json` l. 542; patrón `scripts/armas/patrones/graviton.gd`).
- Nodos: `data/arboles.json` (líneas 5529, 5548, 5565, 20020, 20039, 20056, 31504, 31520, 31539, 31556), generados desde `herramientas/arbol_heroes/<héroe>.py`.

### 2. Escopeta Criogénica (variante térmica)

#### Arma de origen según la Biblia

La tabla de migración (l. 491–504) **no tiene ninguna fila** para la variante térmica, y no existe ningún ID antiguo. Solo aparece en la constelación IGN-INC-M07 (Fuego de cobertura). El arma de la que colgaría es la Escopeta Criogénica (`wpn_crio`, ficha en l. 117). La única variante criogénica de §3 es otra: Carámbanos/Ventisca (l. 498).

Arma de origen en los datos: `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`). Su evolución principal es «Cero Absoluto Portátil» (requisitos: pas_placa 3, freeze 50).

#### ID antiguo y comportamiento actual

No existe. No hay ID antiguo, ni datos, ni patrón, ni icono, ni sonido. No se ofrece.

#### Nodos del árbol que dependen de ella

| Nodo | Tipo | Texto de la Biblia (línea) | Grupo de exclusividad (N07) | Motor |
|---|---|---|---|---|
| `IGN-INC-M07-N07` Mutación: Escopeta Criogénica (variante térmica) / Fuego de cobertura | Mutación de arma | «Los nodos convierten 1 de cada 4 disparos en carga térmica: 4 esquirlas, sin congelación, 80 % daño.» (l. 1114) | Escopeta Criogénica (variante térmica) / patrón principal | sin motor |
| `IGN-INC-M07-N08` Sinergia: Fuego de cobertura | Sinergia | «Si tienes Saeta, la carga térmica deja una mecha al impactar.» (l. 1115) | — | sin motor |
| `IGN-INC-M07-N09` Notable: Fuego de cobertura | Notable | «Alternar tiro criogénico y térmico aplica Expuesto +8 % daño durante 2 s.» (l. 1116) | — | sin motor |

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | IGN-INC-M07-N07 (l. 1114): «Los nodos convierten 1 de cada 4 disparos en carga térmica: 4 esquirlas, sin congelación, 80 % daño». **Falta** saber si es una variante que se elige o una mutación fija, y qué «nodos» la activan. | No existe. |
| Daño | El 80 % del daño de la Escopeta (Biblia, mismo nodo). **Falta** el elemento (¿fuego?) y si aplica quemadura. | — |
| Cadencia | 1 de cada 4 disparos (Biblia). El resto sigue el ritmo de la Escopeta. | La Escopeta: CD 0,42 s, cargador de 6 (`data/armas.json`, `wpn_crio`). |
| Alcance | **Falta** (¿el mismo que la Escopeta?). | Escopeta: 400 px. |
| Niveles | **Falta.** | No hay arma antigua. |
| Evolución | **Falta.** La Escopeta evoluciona a Cero Absoluto Portátil (l. 615); Ventisca es la alternativa heredada de Carámbanos (l. 498). | — |
| Interacción con las mutaciones del arma de origen | «Sin congelación» choca con las mutaciones de congelación y añicos de la Escopeta. **Falta** decidir qué pasa con ellas en los disparos térmicos. | — |
| Términos | IGN-INC-M07-N08: «la carga térmica deja una mecha al impactar». Falta definir «mecha» en este contexto. | — |
| Selección y activación | La misma regla de INC-02; no hay selector. | — |
| Visual | **Falta** todo. | No hay icono propio. |
| Sonido | **Falta.** | La Escopeta usa `Audio.sfx("disparo")` (`crio.gd:88`). |

#### Archivos y patrones

- No existen. La Escopeta de origen usa `scripts/armas/patrones/crio.gd` y `data/armas.json` (línea 586).
- Arma de origen: `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).
- Nodos: `data/arboles.json` (líneas 10397, 10416, 10433), generados desde `herramientas/arbol_heroes/<héroe>.py`.

### 3. Bola de Fuego / Sol Moribundo

#### Arma de origen según la Biblia

Según la migración, es una «Evolución alternativa de Saeta Ígnea: Sol Moribundo» (`wpn_saeta`, ficha en l. 185). Hay que «Conservar descubrimiento y estadísticas de colección como variante de evolución». La regla de la l. 608 permite «una variante alternativa heredada (no ambas a la vez)».

> l. 494: Bola de Fuego / Sol Moribundo | Evolución alternativa de Saeta Ígnea: Sol Moribundo. | Conservar descubrimiento y estadísticas de colección como variante de evolución.

Arma de origen en los datos: `wpn_saeta` (Saeta Ígnea; `data/armas.json` l. 3; patrón `scripts/armas/patrones/proyectil.gd`). Su evolución principal es «Infierno Guiado» (requisitos: pas_furia 3, bajas_arma 100).

#### ID antiguo y comportamiento actual

`wpn_bola` está en `data/armas.json` (línea 136) y usa el patrón `scripts/armas/patrones/proyectil.gd` (98 líneas). Elemento `fire`, etiquetas `proyectil`, `area`, icono `bola_fuego`.

Descripción en los datos: «Proyectil dirigido que explota en un área grande.»

| Nivel | Parámetros (los niveles 2–8 se acumulan; `data/armas.json`, contrato D-030) |
|---|---|
| 1 (base) | damage 30, cooldown 1.8, crit_chance 0.1, crit_mult 2, range 630, speed 560, radius 18, count 1, spread 30, pierce 0, homing 4, burst_radius 154, burst_pct 0.6, target cercano, forma bola |
| 2 | burst_radius 196 |
| 3 | burst_radius 238, burst_pct 0.8 |
| 4 | damage 50 |
| 5 | cooldown 1.4 |
| 6 | burst_pct 1.0 |
| 7 | zone {'damage': 8, 'radius': 90, 'duration': 3, 'hit_interval': 0.5, 'element': 'fire'}. «La explosión deja el suelo en llamas» |
| 8 | count 2, damage 75 |
| Evolución | Sol Moribundo: Un sol lento que lo atraviesa todo y estalla una y otra vez. Requisito: pas_furia nivel 5. Parámetros: damage 150, speed 170, radius 60, pierce 9999, homing 0, count 1, cooldown 2.4, life 5.0, pulse 0.6 |

**¿Se ofrece como arma independiente?** Sí. No tiene `bloqueo` ni `control: manual`, así que `ofertas.gd:15-20` la puede ofrecer como arma nueva en cualquier partida en la que quede hueco.

#### Nodos del árbol que dependen de ella

| Nodo | Tipo | Texto de la Biblia (línea) | Grupo de exclusividad (N07) | Motor |
|---|---|---|---|---|
| `IGN-INC-M12-N06` Maestría: Sol de Vharos | Medio | «+4 % área térmica» (l. 1163) | — | sin motor |
| `IGN-INC-M12-N07` Mutación: Bola de Fuego (variante) / Sol de Vharos | Mutación de arma | «Saeta puede alternar a bola lenta de 150 % daño, radio 90 y CD +0,35 s.» (l. 1164) | Bola de Fuego (variante) / patrón principal | sin motor |
| `IGN-INC-M12-N08` Sinergia: Sol de Vharos | Sinergia | «Si tienes Lanza de Fotones, bola puede ser perforada por el rayo y estallar al 80 %.» (l. 1165) | — | sin motor |
| `IGN-INC-M12-N09` Firma: Sol de Vharos | Firma | «NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Incineración: habilidad Anillo de Llamas marca el suelo con 3 círculos de fuego seguro para el jugador; las bolas detonan todos los círculos al 60 %.» (l. 1166) | — | sin motor |

Nodos **con motor** que ya apuntan al ID antiguo (fuera de los 110): `IGN-INC-M05-N06` Maestría: Núcleo de plasma (wmod `wpn_saeta.crit_mult`, wmod `wpn_orbes.crit_mult`, wmod `wpn_bola.crit_mult`, wmod `wpn_meteoro.crit_mult`, wmod `wpn_foton.crit_mult`, l. 1093 de la Biblia). Estos nodos funcionan ahora porque el arma antigua existe suelta.

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | **Contradicción.** La migración la trata como evolución alternativa (l. 494). El nodo IGN-INC-M12-N07 la describe como un modo alternable: «Saeta puede alternar a bola lenta de 150 % daño, radio 90 y CD +0,35 s». **Falta** decidir cuál de las dos vale y cuál es el disparador de «alternar». | Proyectil dirigido (`homing` 4) que explota en área (154 px, 60 %). |
| Daño | El 150 % de la Saeta (nodo). | Base 30; L4 50; L8 75. |
| Cadencia | CD +0,35 s (nodo). | CD 1,8 s; 1,4 s desde L5. |
| Alcance / área | Radio 90 (nodo). | Alcance 630 px; explosión de 154 a 238 px. |
| Niveles | **Falta.** | 7 mejoras (L2–L8). |
| Evolución | **Falta** Sol Moribundo en el sistema nuevo: requisito y efecto. La evolución principal de la Saeta es Infierno Guiado (`wpn_saeta`, `evo`). | Sol Moribundo (requiere `pas_furia` nivel 5): proyectil lento que lo atraviesa todo y pulsa. |
| Interacción con las mutaciones del arma de origen | **Falta:** cómo encaja con el grupo de exclusividad de los N07 de la Saeta. | — |
| Selección y activación | No hay selector de evolución alternativa. La única «evolución alternativa» del código es la recompensa de oro, nivel o material cuando no hay nada elegible (`scripts/partida/partida.gd:424-431`), y no tiene relación con esto. | — |
| Visual | La Biblia no lo describe. | Iconos `bola_fuego.png` y `sol.png`. |
| Sonido | La Biblia no lo describe. | `Audio.sfx("disparo")` en `scripts/armas/patrones/proyectil.gd:28` (elemento no físico). |

#### Archivos y patrones

- Datos: `data/armas.json` (línea 136).
- Patrón: `scripts/armas/patrones/proyectil.gd`, que hereda de `scripts/armas/patron_arma.gd`.
- Iconos: `assets/sprites/iconos/bola_fuego.png`, `assets/sprites/iconos/sol.png`.
- Sonido: `Audio.sfx("disparo")` en `scripts/armas/patrones/proyectil.gd:28` (elemento no físico).
- Pasivas que la nombran como sinergia: `pas_furia` (Colgante de Furia; `data/pasivas.json` l. 3).
- Arma de origen: `wpn_saeta` (Saeta Ígnea; `data/armas.json` l. 3; patrón `scripts/armas/patrones/proyectil.gd`).
- Nodos: `data/arboles.json` (líneas 11588, 11604, 11623, 11640), generados desde `herramientas/arbol_heroes/<héroe>.py`.

### 4. Sombra Gemela / Corte de las Sombras

#### Arma de origen según la Biblia

Según la migración, es una «Variante de evolución de Espíritu Lobo: Sombra Gemela» (`wpn_lobo`, ficha en l. 355), con la regla «Conservar descubrimiento y habilitar aspecto/ataque espejo». La ficha del Lobo (l. 371) dice además: «Sombra Gemela es una variante visual desbloqueable de esta evolución» (Jauría Espectral).

> l. 501: Sombra Gemela / Corte de las Sombras | Variante de evolución de Espíritu Lobo: Sombra Gemela. | Conservar descubrimiento y habilitar aspecto/ataque espejo.

Arma de origen en los datos: `wpn_lobo` (Espíritu Lobo; `data/armas.json` l. 269; patrón `scripts/armas/patrones/cazador.gd`). Su evolución principal es «Jauría Espectral» (requisitos: pas_corazon 3, bajas_arma 120).

#### ID antiguo y comportamiento actual

`wpn_sombra` está en `data/armas.json` (línea 481) y usa el patrón `scripts/armas/patrones/sombra.gd` (42 líneas). Elemento `arcane`, etiquetas `invocacion`, `cuerpo`, icono `sombra`.

Descripción en los datos: «Una sombra repite tus pasos con retraso y corta a quien encuentra.»

| Nivel | Parámetros (los niveles 2–8 se acumulan; `data/armas.json`, contrato D-030) |
|---|---|
| 1 (base) | damage 26, cooldown 1, crit_chance 0.1, crit_mult 2, radius 90, count 1, hit_interval 0.6, retardo 0.8 |
| 2 | damage 35 |
| 3 | radius 115 |
| 4 | hit_interval 0.48 |
| 5 | count 2 |
| 6 | damage 48 |
| 7 | slow 0.35. «Sus cortes frenan al enemigo» |
| 8 | count 3, damage 62 |
| Evolución | Corte de las Sombras: Cuatro sombras que además arrojan lanzas oscuras. Requisito: pas_capa nivel 1. Parámetros: damage 80, count 4, radius 140, hit_interval 0.38, lanza True |

**¿Se ofrece como arma independiente?** Sí. No tiene `bloqueo` ni `control: manual`, así que `ofertas.gd:15-20` la puede ofrecer como arma nueva en cualquier partida en la que quede hueco.

#### Nodos del árbol que dependen de ella

| Nodo | Tipo | Texto de la Biblia (línea) | Grupo de exclusividad (N07) | Motor |
|---|---|---|---|---|
| `MOR-ENJ-M06-N07` Mutación: Sombra Gemela (variante) / Manada espectral | Mutación de arma | «El Lobo crea una sombra que repite la última mordida al 45 % con retraso 0,65 s.» (l. 1842) | Sombra Gemela (variante) / patrón principal | sin motor |
| `MOR-ENJ-M06-N08` Sinergia: Manada espectral | Sinergia | «Si tienes Enjambre, sombra fija la presa para los drones.» (l. 1843) | — | sin motor |
| `MOR-ENJ-M06-N09` Notable: Manada espectral | Notable | «La sombra no cuenta como invocación independiente para límites.» (l. 1844) | — | sin motor |

Nodos **con motor** que ya apuntan al ID antiguo (fuera de los 110): `MOR-ENJ-M06-N06` Maestría: Manada espectral (wmod `wpn_sombra.damage`, l. 1841 de la Biblia). Estos nodos funcionan ahora porque el arma antigua existe suelta.

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | MOR-ENJ-M06-N07: «El Lobo crea una sombra que repite la última mordida al 45 % con retraso 0,65 s». **Contradicción:** según la l. 371 es solo visual, y según la l. 501 y el nodo es un ataque espejo. | Sombras que repiten los pasos del héroe con retraso y cortan a quien tienen cerca (`sombra.gd:1-14`). |
| Daño | El 45 % de la mordida (nodo). | Base 26; L8 62. |
| Cadencia | Repite la última mordida (el Lobo muerde cada 0,6 s, l. 359), con 0,65 s de retraso. | `hit_interval` 0,6 s; 0,48 s desde L4. |
| Alcance | **Falta.** | Radio 90 px; 115 desde L3. |
| Niveles | **Falta.** | 7 mejoras. |
| Evolución | **Falta:** ¿exige Jauría Espectral, como dice la l. 371? El nodo no lo dice. | Corte de las Sombras (requiere `pas_capa` nivel 1). |
| Límites | MOR-ENJ-M06-N09: «La sombra no cuenta como invocación independiente para límites». | — |
| Interacción con las mutaciones del arma de origen | **Falta** su relación con los N07 del Lobo. | — |
| Selección y activación | Regla de INC-02; no hay selector. | — |
| Visual | l. 371: «variante visual»; no se describe. | Iconos `sombra.png` y `corte_sombras.png`. |
| Sonido | La Biblia no lo describe. | Ninguno: `scripts/armas/patrones/sombra.gd` no llama a `Audio.sfx`. |

#### Archivos y patrones

- Datos: `data/armas.json` (línea 481).
- Patrón: `scripts/armas/patrones/sombra.gd`, que hereda de `scripts/armas/patron_arma.gd`.
- Iconos: `assets/sprites/iconos/sombra.png`, `assets/sprites/iconos/corte_sombras.png`.
- Sonido: Ninguno: `scripts/armas/patrones/sombra.gd` no llama a `Audio.sfx`.
- Pasivas que la nombran como sinergia: `pas_capa` (Capa de Sombras; `data/pasivas.json` l. 33).
- Arma de origen: `wpn_lobo` (Espíritu Lobo; `data/armas.json` l. 269; patrón `scripts/armas/patrones/cazador.gd`).
- Nodos: `data/arboles.json` (líneas 27886, 27905, 27922), generados desde `herramientas/arbol_heroes/<héroe>.py`.

### 5. Látigo de Zarzas / Zarza Devoradora

#### Arma de origen según la Biblia

Según la migración, es una «Transformación de Tajo Amplio desde árbol de Cólera y evolución opcional Rompeolas» (`wpn_tajo`, ficha en l. 168). La regla dice: «El arma antigua queda como patrón de látigo desbloqueable, no se elimina del bestiario/colección».

> l. 499: Látigo de Zarzas / Zarza Devoradora | Transformación de Tajo Amplio desde árbol de Cólera y evolución opcional Rompeolas. | El arma antigua queda como patrón de látigo desbloqueable, no se elimina del bestiario/colección.

Arma de origen en los datos: `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`). Su evolución principal es «Rompeolas» (requisitos: pas_guante 3, paradas 15).

#### ID antiguo y comportamiento actual

`wpn_latigo` está en `data/armas.json` (línea 442) y usa el patrón `scripts/armas/patrones/latigo.gd` (42 líneas). Elemento `poison`, etiquetas `cuerpo`, icono `latigo`.

Descripción en los datos: «Azota en línea recta hacia el lado donde tengas más cerca un enemigo.»

| Nivel | Parámetros (los niveles 2–8 se acumulan; `data/armas.json`, contrato D-030) |
|---|---|
| 1 (base) | damage 42, cooldown 1.25, crit_chance 0.1, crit_mult 2, range 260, radius 34, count 1, knock 80 |
| 2 | range 310 |
| 3 | damage 58 |
| 4 | count 2 |
| 5 | punta 2.0. «La punta del látigo hace el doble de daño» |
| 6 | cooldown 1.0 |
| 7 | damage 78, status poison. «Envenena» |
| 8 | range 370, radius 46, damage 125 |
| Evolución | Zarza Devoradora: Cuatro látigos en cruz que se alimentan de lo que golpean. Requisito: pas_guante nivel 1. Parámetros: damage 145, count 4, cooldown 0.75, range 420, heal_hit 0.2 |

**¿Se ofrece como arma independiente?** Sí. No tiene `bloqueo` ni `control: manual`, así que `ofertas.gd:15-20` la puede ofrecer como arma nueva en cualquier partida en la que quede hueco.

#### Nodos del árbol que dependen de ella

| Nodo | Tipo | Texto de la Biblia (línea) | Grupo de exclusividad (N07) | Motor |
|---|---|---|---|---|
| `KAE-COL-M01-N08` Sinergia: Primer corte | Sinergia | «Si tienes Látigo/Zarza heredado, la apertura marca al objetivo para el siguiente latigazo.» (l. 809) | — | sin motor |
| `MOR-PLA-M03-N06` Maestría: Toxina debilitante | Medio | «+3 % control cuerpo a cuerpo» (l. 1934) | — | sin motor |
| `MOR-PLA-M03-N07` Mutación: Látigo de Zarzas (técnica) / Toxina debilitante | Mutación de arma | «Tajo/Látigo heredado aplica debilidad: el objetivo causa 8 % menos daño durante 2 s.» (l. 1935) | Látigo de Zarzas (técnica) / patrón principal | sin motor |
| `MOR-PLA-M03-N09` Notable: Toxina debilitante | Notable | «El efecto de reducción de daño no se aplica a jefes; en jefe reduce 3 % durante 1 s.» (l. 1937) | — | sin motor |

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | **Falta** qué nodo de Cólera hace la transformación: ningún N07 de Cólera la describe. KAE-COL-M01-N08 solo dice «Si tienes Látigo/Zarza heredado». MOR-PLA-M03-N07 está en Morvan·Plaga, no en Cólera: «Tajo/Látigo heredado aplica debilidad: el objetivo causa 8 % menos daño durante 2 s». | Azota en línea recta hacia el lado del enemigo más cercano (`latigo.gd:1-14`). |
| Daño | **Falta.** | Base 42; L8 125; la punta hace ×2 desde L5. |
| Cadencia | **Falta.** | CD 1,25 s; 1,0 s desde L6. |
| Alcance | **Falta.** | De 260 a 370 px. |
| Niveles | **Falta.** | 7 mejoras. |
| Evolución | «evolución opcional Rompeolas». Rompeolas es la evolución del Tajo (l. 183 y 618). **Falta** decidir si el Látigo evoluciona a Rompeolas o conserva Zarza Devoradora. | Zarza Devoradora (requiere `pas_guante` nivel 1). |
| Interacción con las mutaciones del arma de origen | **Falta:** ¿la transformación sustituye al Tajo y a sus mutaciones N07? | — |
| Términos | MOR-PLA-M03-N06: «control cuerpo a cuerpo» sin definir. | — |
| Selección y activación | Regla de INC-02; no hay selector. | — |
| Visual | La Biblia no lo describe. | Iconos `latigo.png` y `zarza.png`. |
| Sonido | La Biblia no lo describe. | `Audio.sfx("tajo")` en `scripts/armas/patrones/latigo.gd:13` (el mismo sonido que el Tajo). |

#### Archivos y patrones

- Datos: `data/armas.json` (línea 442).
- Patrón: `scripts/armas/patrones/latigo.gd`, que hereda de `scripts/armas/patron_arma.gd`.
- Iconos: `assets/sprites/iconos/latigo.png`, `assets/sprites/iconos/zarza.png`.
- Sonido: `Audio.sfx("tajo")` en `scripts/armas/patrones/latigo.gd:13` (el mismo sonido que el Tajo).
- Pasivas que la nombran como sinergia: `pas_guante` (Guante del Titán; `data/pasivas.json` l. 39).
- Arma de origen: `wpn_tajo` (Tajo Amplio; `data/armas.json` l. 69; patrón `scripts/armas/patrones/arco.gd`).
- Nodos: `data/arboles.json` (líneas 3107, 30051, 30067, 30112), generados desde `herramientas/arbol_heroes/<héroe>.py`.

### 6. Centella Errante / Corazón de Tormenta

#### Arma de origen según la Biblia

Según la migración, es una «Variante de evolución de Chispa Encadenada: Centella Errante» (`wpn_chispa`, ficha en l. 236), con la regla «Conservar logro de colección y habilitar variante eléctrica». La ficha de la Chispa (l. 252) dice: «Centella Errante queda preservada como variante visual/ataque final de esta evolución» (Tempestad).

> l. 503: Centella Errante / Corazón de Tormenta | Variante de evolución de Chispa Encadenada: Centella Errante. | Conservar logro de colección y habilitar variante eléctrica.

Arma de origen en los datos: `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`). Su evolución principal es «Tempestad» (requisitos: pas_reloj 3, cadenas6 20).

#### ID antiguo y comportamiento actual

`wpn_centella` está en `data/armas.json` (línea 507) y usa el patrón `scripts/armas/patrones/centella.gd` (49 líneas). Elemento `lightning`, etiquetas `rayo`, icono `centella`.

Descripción en los datos: «Una esfera eléctrica que rebota sin parar por la pantalla.»

| Nivel | Parámetros (los niveles 2–8 se acumulan; `data/armas.json`, contrato D-030) |
|---|---|
| 1 (base) | damage 42, cooldown 1, crit_chance 0.05, crit_mult 2, speed 430, radius 32, count 1, hit_interval 0.5, jumps 0, jump_range 200 |
| 2 | damage 54 |
| 3 | speed 540 |
| 4 | radius 42 |
| 5 | jumps 1 |
| 6 | count 2 |
| 7 | damage 64, jumps 2 |
| 8 | count 3, damage 80 |
| Evolución | Corazón de Tormenta: Cinco centellas que saltan de enemigo en enemigo. Requisito: pas_grimorio nivel 1. Parámetros: damage 105, count 5, jumps 4, radius 56, speed 640 |

**¿Se ofrece como arma independiente?** Sí. No tiene `bloqueo` ni `control: manual`, así que `ofertas.gd:15-20` la puede ofrecer como arma nueva en cualquier partida en la que quede hueco.

#### Nodos del árbol que dependen de ella

| Nodo | Tipo | Texto de la Biblia (línea) | Grupo de exclusividad (N07) | Motor |
|---|---|---|---|---|
| `VES-RED-M12-N06` Maestría: Trueno de la red | Medio | «+3 % saltos de red» (l. 2393) | — | sin motor |
| `VES-RED-M12-N07` Mutación: Centella Errante (variante) / Trueno de la red | Mutación de arma | «Chispa puede transformarse en centella móvil que orbita punto marcado 2 s y golpea cada 0,5 s.» (l. 2394) | Centella Errante (variante) / patrón principal | sin motor |
| `VES-RED-M12-N08` Sinergia: Trueno de la red | Sinergia | «Si tienes Tótem, centella circula entre balizas enlazadas.» (l. 2395) | — | sin motor |

Nodos **con motor** que ya apuntan al ID antiguo (fuera de los 110): `VES-RED-M12-N05` Técnica: Trueno de la red (wmod `wpn_centella.damage`, l. 2392 de la Biblia). Estos nodos funcionan ahora porque el arma antigua existe suelta.

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | VES-RED-M12-N07: «Chispa puede transformarse en centella móvil que orbita punto marcado 2 s y golpea cada 0,5 s». **Falta** el disparador de «puede transformarse» y qué es el «punto marcado». | Esferas eléctricas que rebotan contra los bordes de la pantalla y contra los muros (`centella.gd:1-14`). |
| Daño | **Falta.** | Base 42; L8 80. |
| Cadencia | Golpea cada 0,5 s y dura 2 s (nodo). | `hit_interval` 0,5 s. |
| Alcance | **Falta.** | Velocidad 430; radio 32 px. |
| Niveles | **Falta.** | 7 mejoras. |
| Evolución | **Falta:** ¿solo es la «variante visual/ataque final» de Tempestad (l. 252)? | Corazón de Tormenta (requiere `pas_grimorio` nivel 1). |
| Interacción con las mutaciones del arma de origen | **Falta.** VES-RED-M12-N06 da «+3 % saltos de red» y N08 dice «circula entre balizas enlazadas». | — |
| Selección y activación | Regla de INC-02; no hay selector. | — |
| Visual | l. 252: «variante visual»; no se describe. | Iconos `centella.png` y `corazon_tormenta.png`. |
| Sonido | La Biblia no lo describe. | Ninguno: `scripts/armas/patrones/centella.gd` no llama a `Audio.sfx`. |

#### Archivos y patrones

- Datos: `data/armas.json` (línea 507).
- Patrón: `scripts/armas/patrones/centella.gd`, que hereda de `scripts/armas/patron_arma.gd`.
- Iconos: `assets/sprites/iconos/centella.png`, `assets/sprites/iconos/corazon_tormenta.png`.
- Sonido: Ninguno: `scripts/armas/patrones/centella.gd` no llama a `Audio.sfx`.
- Pasivas que la nombran como sinergia: `pas_grimorio` (Grimorio del Héroe; `data/pasivas.json` l. 35).
- Arma de origen: `wpn_chispa` (Chispa Encadenada; `data/armas.json` l. 91; patrón `scripts/armas/patrones/cadena.gd`).
- Nodos: `data/arboles.json` (líneas 40942, 40958, 40977), generados desde `herramientas/arbol_heroes/<héroe>.py`.

### 7. Carámbanos / Ventisca

#### Arma de origen según la Biblia

Según la migración, es una «Evolución alternativa de Escopeta Criogénica: Ventisca» (`wpn_crio`, ficha en l. 117), con la regla «Conservar hallazgo como variante criogénica». **Ningún nodo del árbol depende de ella.**

> l. 498: Carámbanos / Ventisca | Evolución alternativa de Escopeta Criogénica: Ventisca. | Conservar hallazgo como variante criogénica.

Arma de origen en los datos: `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`). Su evolución principal es «Cero Absoluto Portátil» (requisitos: pas_placa 3, freeze 50).

#### ID antiguo y comportamiento actual

`wpn_carambano` está en `data/armas.json` (línea 455) y usa el patrón `scripts/armas/patrones/proyectil.gd` (98 líneas). Elemento `frost`, etiquetas `proyectil`, icono `carambano`.

Descripción en los datos: «Agujas de hielo que ralentizan y se astillan.»

| Nivel | Parámetros (los niveles 2–8 se acumulan; `data/armas.json`, contrato D-030) |
|---|---|
| 1 (base) | damage 28, cooldown 1.0, crit_chance 0.05, crit_mult 2, range 600, speed 760, radius 14, count 2, spread 24, pierce 0, status slow, target azar, forma carambano |
| 2 | damage 38 |
| 3 | pierce 1 |
| 4 | count 3 |
| 5 | split 2. «Se astilla en 2 al impactar» |
| 6 | cooldown 0.8 |
| 7 | status freeze. «En vez de ralentizar, puede congelar» |
| 8 | count 4, damage 64 |
| Evolución | Ventisca: Una corona de hielo que gira hacia fuera y lo atraviesa todo. Requisito: pas_carcaj nivel 3. Parámetros: damage 66, count 14, spread 360, spiral 110, pierce 5, cooldown 0.9 |

**¿Se ofrece como arma independiente?** Sí. No tiene `bloqueo` ni `control: manual`, así que `ofertas.gd:15-20` la puede ofrecer como arma nueva en cualquier partida en la que quede hueco.

#### Nodos del árbol que dependen de ella

Ninguno.

#### Qué dice la Biblia y qué falta definir

| Aspecto | Biblia (lo que da o lo que falta) | Arma antigua hoy (`data/armas.json`) |
|---|---|---|
| Disparo / activación | La Biblia no describe Ventisca en el sistema nuevo. **Falta.** | Agujas de hielo que ralentizan y se astillan (`proyectil.gd`, forma `carambano`). |
| Daño, cadencia, alcance, niveles | **Falta** (solo es necesario para la colección y la migración, no para el árbol). | Base 28; CD 1,0 s; alcance 600; 7 mejoras. |
| Evolución | **Falta:** cómo se elige frente a Cero Absoluto Portátil (l. 608: no ambas). | Ventisca (requiere `pas_carcaj` nivel 3). |
| Visual | La Biblia no lo describe. | Iconos `carambano.png` y `ventisca.png`. |
| Sonido | La Biblia no lo describe. | `Audio.sfx("disparo")` en `scripts/armas/patrones/proyectil.gd:28` (elemento no físico). |

#### Archivos y patrones

- Datos: `data/armas.json` (línea 455).
- Patrón: `scripts/armas/patrones/proyectil.gd`, que hereda de `scripts/armas/patron_arma.gd`.
- Iconos: `assets/sprites/iconos/carambano.png`, `assets/sprites/iconos/ventisca.png`.
- Sonido: `Audio.sfx("disparo")` en `scripts/armas/patrones/proyectil.gd:28` (elemento no físico).
- Arma de origen: `wpn_crio` (Escopeta Criogénica; `data/armas.json` l. 586; patrón `scripts/armas/patrones/crio.gd`).

---

<a id="parte-4"></a>

# Parte 4 · Valores provisionales

*(archivo original: `VALORES_PROVISIONALES.md`)*

## Valores provisionales del árbol (`data/provisional_arbol.json`)

Documento para el diseñador. Rama `disenador-b` (desde desarrollo adc1171). **Solo documentación**: no se ha cambiado ningún valor.

### Los «65 valores»: el recuento real

- `data/provisional_arbol.json` tiene **65 claves de primer nivel**: una nota (`_nota`, línea 2) y **64 entradas**. Las 64 entradas son lo que hay que revisar, y cada una tiene su sección abajo.
- Son lecturas **nuestras**, no de la Biblia. La propia nota del archivo lo dice: «valores PROVISIONALES, pendientes de revisión del diseñador. La Biblia no los define». Todas llevan la etiqueta **PENDIENTE DE DISEÑO**.
- Una entrada puede tener varias cifras: por ejemplo `reflejo` tiene 4. Otras son solo una regla en texto (`_regla`): la clave `_regla` cuenta como regla, no como cifra.
- En total hay **56 campos con valor** en 32 entradas. Las otras **32 entradas son solo regla**: la cifra, si existe, está en un script o en un generador, y su sección lo indica.
- Aparte están los **30 valores que la propia Biblia marca como propuestos o iniciales**. Van en el anexo A, y el anexo B recoge los 9 topes de §12.5 que no se aplican.

Cómo se leen: `Datos.t.provisional_arbol` (tabla cargada por `scripts/nucleo/datos.gd:4`), `PatronArma.provisional()` (`scripts/armas/patron_arma.gd:304-306`), `_prov()` y `_gasto_prov()` (`scripts/partida/perks_heroe/morvan.gd:679` y `:480`). Pruebas: `tests/casos/revision_provisional.gd`.

### Resumen

| Clasificación (auditoría del Prompt 01, fase 3) | Entradas |
|---|---|
| coherente | 43 |
| sin uso | 7 |
| ambiguo | 6 |
| potencialmente desbalanceado | 5 |
| duplicado | 2 |
| contradicho por otra tabla | 1 |

| Clave | Valor actual | Clasificación | Nodos que la usan | En la versión jugable |
|---|---|---|---|---|
| [`entero_pct`](#entero-pct) | {"modo": "acumular"} | ambiguo | 18 | sí |
| [`modos_puede`](#modos-puede) | (solo regla) | ambiguo | 1 | sí |
| [`invocaciones`](#invocaciones) | {"vida_pct_heroe": 0.5, "reaparece_s": 6.0, "reaparece_dron_s": 1.2} | potencialmente desbalanceado | 3 | sí |
| [`topes`](#topes) | (solo regla) | duplicado | 1 | no |
| [`flechas_clavadas`](#flechas-clavadas) | {"detona_s": 1.5, "cono_angulo": 60.0, "cono_radio": 140.0} | coherente | 3 | no |
| [`saturacion`](#saturacion) | {"dispersion_grados": 6.0} | coherente | 1 | no |
| [`tiempo_pct`](#tiempo-pct) | {"modo": "alarga"} | ambiguo | 3 | no |
| [`reflejo`](#reflejo) | {"alcance": 400.0, "ancho": 16.0, "toque": 24.0, "pct_defecto": 0.5} | coherente | 6 | no |
| [`elemento_mina`](#elemento-mina) | {"radio_impacto": 60.0} | coherente | 1 | no |
| [`cristales`](#cristales) | {"dura_s": 2.0, "radio": 120.0, "conduce_pct": 0.5} | coherente | 3 | no |
| [`nube_absorbe`](#nube-absorbe) | (solo regla) | coherente | 2 | no |
| [`arma_pesada`](#arma-pesada) | (solo regla) | potencialmente desbalanceado | 1 | no |
| [`orbe_aliado`](#orbe-aliado) | {"radio": 300.0, "orbita": 50.0} | coherente | 3 | no |
| [`escolta`](#escolta) | {"radio": 200.0, "menor": 0.1} | coherente | 4 | no |
| [`proyectiles_pesados`](#proyectiles-pesados) | {"dano_min": 40.0, "velocidad_max": 600.0} | sin uso | 13 | sí |
| [`probabilidad_estado`](#probabilidad-estado) | {"exceso_a_duracion": true} | ambiguo | 12 | sí |
| [`ordenes`](#ordenes) | (solo regla) | contradicho por otra tabla | 7 | no |
| [`invocacion_marcada`](#invocacion-marcada) | (solo regla) | coherente | 2 | no |
| [`gasto_duracion`](#gasto-duracion) | {"cada_s": 2.0, "radio_pulso_totem": 120.0} | coherente | 4 | no |
| [`estadisticas`](#estadisticas) | (solo regla) | ambiguo | 5 | no |
| [`senuelo`](#senuelo) | {"radio_px": 260.0} | coherente | 4 | no |
| [`marcador`](#marcador) | {"dura_s": 5.0, "radio_px": 24.0, "senalado_s": 2.0} | coherente | 3 | no |
| [`chispa_invocaciones`](#chispa-invocaciones) | {"paso_px": 32.0} | coherente | 2 | no |
| [`brasas`](#brasas) | {"radio_px": 60.0} | coherente | 3 | no |
| [`vortice_nube`](#vortice-nube) | (solo regla) | potencialmente desbalanceado | 3 | no |
| [`marca_quimica`](#marca-quimica) | {"pct": 0.1, "seg": 3.0} | coherente | 3 | no |
| [`orbita_aliados`](#orbita-aliados) | {"turno_s": 3.0} | coherente | 1 | no |
| [`arco_lateral`](#arco-lateral) | {"radio_px": 80.0, "angulo_min": 45.0} | coherente | 1 | no |
| [`bumeran_vuelta`](#bumeran-vuelta) | {"radio_px": 90.0} | coherente | 1 | no |
| [`laser`](#laser) | (solo regla) | coherente | 1 | no |
| [`consumir_invocacion`](#consumir-invocacion) | (solo regla) | coherente | 1 | no |
| [`nube_prende`](#nube-prende) | (solo regla) | coherente | 1 | no |
| [`cambio_direccion`](#cambio-direccion) | (solo regla) | sin uso | 1 | no |
| [`giro_heroe`](#giro-heroe) | (solo regla) | sin uso | 2 | no |
| [`precision_critica`](#precision-critica) | (solo regla) | ambiguo | 3 | no |
| [`retroceso`](#retroceso) | (solo regla) | sin uso | 1 | no |
| [`dano_armadura`](#dano-armadura) | (solo regla) | coherente | 1 | no |
| [`dano_sostenido`](#dano-sostenido) | (solo regla) | coherente | 1 | no |
| [`velocidad_ataque_drones`](#velocidad-ataque-drones) | (solo regla) | coherente | 1 | no |
| [`carga_eclosion`](#carga-eclosion) | (solo regla) | coherente | 1 | no |
| [`ancla`](#ancla) | {"orden_s": 1.0, "nucleo_pct": 0.2} | coherente | 2 | no |
| [`egida_invocacion`](#egida-invocacion) | (solo regla) | coherente | 2 | no |
| [`sobrecarga`](#sobrecarga) | (solo regla) | coherente | 1 | no |
| [`cultivo`](#cultivo) | {"radio_px": 60.0} | coherente | 1 | no |
| [`minas_juntas`](#minas-juntas) | {"seg": 0.5, "px": 150.0, "amplia": 2.0} | coherente | 1 | no |
| [`nube_protectora`](#nube-protectora) | {"radio_px": 90.0, "dur_s": 3.0, "slow": 0.3, "cd_s": 1.0} | potencialmente desbalanceado | 1 | no |
| [`reina`](#reina) | {"radio_px": 160.0, "pct": 1.0} | coherente | 1 | no |
| [`escudo_curacion`](#escudo-curacion) | {"tope_pct": 0.2} | coherente | 1 | no |
| [`perseguido`](#perseguido) | {"angulo": 45.0} | coherente | 1 | no |
| [`retroceso_tajo`](#retroceso-tajo) | {"seg": 1.0} | coherente | 3 | no |
| [`tajo_impulso`](#tajo-impulso) | {"px": 40.0} | coherente | 1 | no |
| [`saeta_orbe`](#saeta-orbe) | {"seg": 0.5} | coherente | 1 | no |
| [`disco_rayo`](#disco-rayo) | {"px": 40.0} | coherente | 1 | no |
| [`implosion_vortice`](#implosion-vortice) | (solo regla) | coherente | 2 | no |
| [`absorcion_ancla`](#absorcion-ancla) | (solo regla) | coherente | 2 | no |
| [`triangulo`](#triangulo) | (solo regla) | sin uso | 1 | no |
| [`linea_minas`](#linea-minas) | (solo regla) | sin uso | 2 | no |
| [`marca_clavadas`](#marca-clavadas) | (solo regla) | coherente | 1 | no |
| [`combustion_quimica`](#combustion-quimica) | (solo regla) | coherente | 1 | no |
| [`escoltas`](#escoltas) | (solo regla) | duplicado | 1 | no |
| [`barrera_totem`](#barrera-totem) | (solo regla) | potencialmente desbalanceado | 3 | no |
| [`furia`](#furia) | (solo regla) | coherente | 1 | no |
| [`colapso_anillos`](#colapso-anillos) | (solo regla) | sin uso | 1 | no |
| [`velocidad_proteccion`](#velocidad-proteccion) | (solo regla) | coherente | 1 | no |

**Corrección a la auditoría anterior (proyectiles pesados).** `docs/auditoria_prompt01/AUDITORIA_94_VALORES.md` decía que ningún arma de proyectil cumple los umbrales. Con los datos por nivel de `data/armas.json` sí hay casos. La comprobación es `scripts/partida/perks.gd:642-648`: mira el daño y la velocidad propios del arma en su nivel actual, sin los bonos del héroe. Cumplen `wpn_bola` desde el nivel 4 (50 de daño / 560 de velocidad) y en su evolución, y `wpn_bumeran` en el nivel 8 (46 / 570) y en su evolución (115 / 570). Ninguna cumple en el nivel 1, y `wpn_bola` es un arma antigua pendiente de pasar a variante. Por tanto los 12 nodos «+2 % velocidad de proyectiles pesados» solo actúan con esas armas a esos niveles. El archivo anterior no se ha tocado.

### Fichas (una por clave)

<a id="entero-pct"></a>
#### 1. `entero_pct`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"modo": "acumular"} |
| Unidad | fracción acumulada → +1 entero |
| Archivo de origen | `data/provisional_arbol.json`, línea 3 |
| Clasificación (auditoría) | ambiguo |
| Revisión del 19-12-2026 | clase a: Sin cifra en la Biblia («+N % rebotes/saltos…» sobre enteros). Cambio: — |
| Versión jugable (ae023dd) | sí; entonces valía {"modo": "acumular"} |

- `_regla`: «Un % sobre un número entero (rebotes, saltos, perforación, marcas, cargas, fragmentos, proyectiles) acumula la fracción por arma y suma 1 cada vez que la fracción cruza un entero.»
- `_regla_marcas`: «Nanitos: un % de «marcas máximas» suma 1 al tope de marcas de un enemigo cuando la fracción cruza un entero (como mucho 1 más por enemigo); un % de «marcas» suma 1 marca a ese dardo.»

**Qué hace en el juego.** Acum += base × pct; suma floor(acum) y guarda el resto por arma. Se aplica en cada disparo/colocación/marca. Límite: ninguno (máx. 1 más por enemigo en marcas).

**Dónde se lee.**

- `scripts/armas/patrones/nanos.gd:128`: `## Tope de marcas de un enemigo. Árbol (INC-07, PROVISIONAL «entero_pct»): un % de «marcas máximas» suma 1 a su tope`
- `scripts/partida/perks.gd:624`: `## PROVISIONAL (INC-07, «entero_pct»): un % sobre un número entero (rebotes, saltos, perforación...) acumula la`
- `scripts/partida/perks.gd:629`: `if str((Datos.t.provisional_arbol.entero_pct as Dictionary).get("modo", "")) != "acumular": return 0`
- `herramientas/arbol_heroes/sylva.py:122`: `# ---- Ronda 6 (INC-07, PROVISIONAL: data/provisional_arbol.json «entero_pct») ----`

**Nodos que la usan** (18). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M04-N05` Técnica: Cargas enlazadas: «+4 % cargas máximas» (Biblia l. 1205; con motor)
- `IGN-ART-M05-N05` Técnica: Fragmento orbital: «+4 % rebotes» (Biblia l. 1215; con motor)
- `IGN-ART-M10-N05` Técnica: Cortina de metralla: «+4 % perforación» (Biblia l. 1265; con motor)
- `IGN-FUS-M04-N05` Técnica: Tormenta ionizada: «+4 % saltos» (Biblia l. 1328; con motor)
- `IGN-INC-M10-N06` Maestría: Cascada ígnea: «+4 % saltos» (Biblia l. 1143; con motor)
- `KAE-DEM-M05-N05` Técnica: Fragmentación: «+5 % fragmentos» (Biblia l. 969; con motor)
- `KAE-DEM-M10-N05` Técnica: Pulso de fragmentos: «+4 % rebotes» (Biblia l. 1019; con motor)
- `MOR-ENJ-M07-N06` Maestría: Coro de tormenta: «+4 % saltos» (Biblia l. 1851; con motor)
- `MOR-ENJ-M11-N05` Técnica: Reserva biológica: «+4 % marcas» (Biblia l. 1890; con motor)
- `MOR-PLA-M01-N06` Maestría: Aguja infectada: «+3 % marcas máximas» (Biblia l. 1914; con motor)
- `MOR-PLA-M06-N06` Maestría: Sangre contaminada: «+3 % perforación» (Biblia l. 1964; con motor)
- `MOR-PLA-M10-N05` Técnica: Contagio cruzado: «+4 % saltos de cadena» (Biblia l. 2003; con motor)
- `SYL-ACE-M02-N05` Técnica: Marcador de presa: «+4 % marcas máximas» (Biblia l. 1677; con motor)
- `SYL-ACE-M12-N05` Técnica: Predadora invisible: «+4 % rebotes» (Biblia l. 1777; con motor)
- `SYL-HOS-M08-N05` Técnica: Rastro de caza: «+4 % proyectil» (Biblia l. 1614; con motor)
- `SYL-PRE-M05-N05` Técnica: Disparo penetrante: «+4 % perforación» (Biblia l. 1461; con motor)
- `VES-EGI-M08-N06` Maestría: Sobrecarga segura: «+3 % saltos» (Biblia l. 2230; con motor)
- `VES-EST-M05-N06` Maestría: Hielo quebradizo: «+3 % perforación» (Biblia l. 2446; con motor)

Armas afectadas: `wpn_minas` (Minas Rúnicas), `wpn_disco` (Disco Rebotador), `wpn_flecha` (Flecha Certera), `wpn_chispa` (Chispa Encadenada), `wpn_crio` (Escopeta Criogénica), `wpn_nanos` (Inyector de Nanitos), `wpn_bumeran` (Bumerán Lunar).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Cambiar a «redondear» haría que un +3 % sobre 1–4 rebotes no diera nunca nada (redondeo a 0) y que valores ≥ 50 % de fracción dieran +1 siempre.
- A la baja (o con la regla actual): Cambiar a «tirada de probabilidad» mantiene la media pero añade varianza por disparo; con «acumular» (actual) la media es exacta y el reparto es regular pero depende del orden de disparo.
- Riesgo anotado en la auditoría: Media correcta a largo plazo pero desigual entre disparos; depende del orden.
- Cómo probarlo: Prueba de 1000 disparos: media de extras = base × pct ± 1.

<a id="modos-puede"></a>
#### 2. `modos_puede`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 8 |
| Clasificación (auditoría) | ambiguo |
| Revisión del 19-12-2026 | clase a: Línea 35 (armas manuales salvo invocaciones/torretas): las órdenes «puede…» con secundaria natural van en ella (p. ej. MOR-SAC-M02-N07, autodestrucción = secundaria del Enjambre). Cambio: Quitado el campo «modo» (nadie lo leía). |
| Versión jugable (ae023dd) | sí; entonces valía {"modo": "automatico"} (**distinto** del actual) |

- `_regla`: «Los modos «puede…» de un nodo son automáticos, salvo que el arma ya tenga una secundaria natural que encaje; entonces van en la secundaria.»

**Qué hace en el juego.** Los «puede…» son automáticos salvo secundaria natural. Se aplica cuando se cumple la condición del nodo. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/ignar.gd:592`: `# ---------- modos «puede…» (PROVISIONAL, INC-07; data/provisional_arbol.json «modos_puede») ----------`
- `scripts/partida/perks_heroe/kaela.gd:830`: `# ---------- modos «puede…» (PROVISIONAL, INC-07: automáticos; data/provisional_arbol.json «modos_puede») ----------`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-SAC-M02-N07` Mutación: Enjambre / Drones suicidas: «El jugador puede ordenar autodestrucción de drones: 55 % de daño restante en área 65.» (Biblia l. 2048; con motor)

Armas afectadas: `wpn_enjambre` (Enjambre).

**Biblia relacionada.** l. 35: «Todas las armas se activan manualmente. No hay armas principales que disparen autónomamente sin decisión del jugador, salvo invocaciones/torretas que son el comportamiento explícito de esa arma.» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): Pasar los «puede…» a una tecla o a la secundaria da decisión al jugador (Biblia l. 35) pero exige un disparador por nodo y ocupa la secundaria de armas que ya la usan.
- A la baja (o con la regla actual): Dejarlos automáticos (actual) quita la decisión; en nodos con coste o desventaja el jugador no puede evitarla.
- Riesgo anotado en la auditoría: Quita decisión al jugador (Biblia línea 35: armas manuales).
- Cómo probarlo: Revisión de cada nodo «puede» con el disparador elegido.

<a id="invocaciones"></a>
#### 3. `invocaciones`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"vida_pct_heroe": 0.5, "reaparece_s": 6.0, "reaparece_dron_s": 1.2} |
| Unidad | fracción de vida del héroe; s |
| Archivo de origen | `data/provisional_arbol.json`, línea 11 |
| Clasificación (auditoría) | potencialmente desbalanceado |
| Revisión del 19-12-2026 | clase b: Enjambre: «al expirar recupera una carga cada 1,2 s» (contra la vuelta a los 6 s de los drones). Vida y vuelta del Lobo: sin cifra. Cambio: Drones: nuevo «reaparece_dron_s» = 1,2 (patron_arma.gd). Lobo, 6 s. |
| Versión jugable (ae023dd) | sí; entonces valía {"vida_pct_heroe": 0.5, "reaparece_s": 6.0} (**distinto** del actual) |

- `_regla`: «Lobo, drones y tótems tienen vida finita y pueden morir; reaparecen según la regla del nodo o la recarga del arma. El Lobo vuelve a los «reaparece_s» s. Los drones del Enjambre, a los «reaparece_dron_s» s (Biblia, Enjambre: «al expirar recupera una carga cada 1,2 s»).»

**Qué hace en el juego.** Vida = max_hp × 0,5 × (1 + vida_inv); vuelta Lobo 6 s, drones 1,2 s. Se aplica al recibir contacto; al morir. Límite: tótem: desaparece al morir.

**Dónde se lee.**

- `scripts/armas/patron_arma.gd:294`: `# ---------- vida de las invocaciones (INC-07, PROVISIONAL: data/provisional_arbol.json «invocaciones») ----------`
- `scripts/armas/patron_arma.gd:309`: `return p.jug.hoja.v("max_hp") * float(provisional().invocaciones.vida_pct_heroe) * (1.0 + float(a.p.get("vida_inv", 0.0)))`
- `scripts/armas/patron_arma.gd:359`: `var prov: Dictionary = provisional().invocaciones`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M11-N06` Maestría: Reserva biológica: «+3 % vida de invocación» (Biblia l. 1891; con motor)
- `MOR-SAC-M11-N05` Técnica: Sacrificio colectivo: «+4 % vida del tótem» (Biblia l. 2136; con motor)
- `SYL-ACE-M04-N05` Técnica: Señuelo de sombra: «+4 % vida de invocación» (Biblia l. 1697; con motor)

Armas afectadas: `wpn_totem` (Tótem de Tormenta), `wpn_lobo` (Espíritu Lobo), `wpn_enjambre` (Enjambre).

**Biblia relacionada.** l. 461: «4 microdrones; 9 daño cada 0,4 s por dron; duración 7 s; radio de búsqueda 500; veneno 2/s por 2 s. | Vínculo de enjambre. Hasta 4 drones activos; al expirar recupera una carga cada 1,2 s. | Ordena al enjambre atacar el punto bajo la retícu…» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): Más vida (vida_pct_heroe) o vuelta más rápida (reaparece_s, reaparece_dron_s) acerca las invocaciones a ser inmortales: los nodos «al morir la invocación» casi no se activan y la presión de daño sobre el héroe baja.
- A la baja (o con la regla actual): Menos vida o vuelta más lenta: más tiempo sin Lobo/drones (menos DPS) y más activaciones de los nodos «al morir/reaparecer». Con reaparece_dron_s = 1,2 s (cifra de la Biblia, l. 461) los drones casi no se notan muertos.
- Riesgo anotado en la auditoría: Drones a 1,2 s casi inmortales; la Biblia da duración 7 s al Enjambre que el código no aplica.
- Cómo probarlo: Simular 5 min en dificultad V con Lobo/Enjambre: muertes/min y DPS perdido.

<a id="topes"></a>
#### 4. `topes`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 17 |
| Clasificación (auditoría) | duplicado |
| Revisión del 19-12-2026 | clase a: Sin cifra. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Un % sobre un tope entero (minas vivas a la vez, fragmentos por esquirla) usa la misma acumulación de entero_pct: en cada colocación o disparo el tope es la base más lo que la fracción acumulada haya cruzado.»

**Qué hace en el juego.** Tope entero + entero_pct acumulado. Se aplica en cada colocación/disparo. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/mina.gd:17`: `# Árbol de Ignar (INC-07, «topes»): +N % cargas máximas; el tope de esta colocación suma lo acumulado.`
- Cifra o regla fuera del JSON: Reutiliza entero_pct (mina.gd, nanos.gd).

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M04-N05` Técnica: Cargas enlazadas: «+4 % cargas máximas» (Biblia l. 1205; con motor)

Armas afectadas: `wpn_minas` (Minas Rúnicas).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Es la misma regla que entero_pct aplicada a topes (minas vivas, fragmentos).
- A la baja (o con la regla actual): Cambiar una de las dos claves sin la otra deja dos lecturas distintas de «+N %» sobre enteros.
- Riesgo anotado en la auditoría: Igual que entero_pct.
- Cómo probarlo: Prueba de colocaciones con +N % de tope.

<a id="flechas-clavadas"></a>
#### 5. `flechas_clavadas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"detona_s": 1.5, "cono_angulo": 60.0, "cono_radio": 140.0} |
| Unidad | s; grados; px |
| Archivo de origen | `data/provisional_arbol.json`, línea 20 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-ART-M10-N07 no da tiempo ni cono (los 0,35 s de la línea 201 son de la Saeta). Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Flechas que quedan clavadas (en un enemigo, en un muro o al final del vuelo) y detonan solas pasado un tiempo, en un cono hacia donde volaban.»

**Qué hace en el juego.** Detonan a 1,5 s en cono de 60° y 140 px. Se aplica al clavarse. Límite: 5 flechas por Abanico (Biblia).

**Dónde se lee.**

- `scripts/combate/proyectiles.gd:434`: `var k: Dictionary = Datos.t.provisional_arbol.flechas_clavadas`
- `scripts/combate/proyectiles.gd:443`: `var k: Dictionary = Datos.t.provisional_arbol.flechas_clavadas`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M10-N07` Mutación: Flecha Certera / Cortina de metralla: «La secundaria Abanico dispara 5 flechas que quedan clavadas; al detonar, hacen 25 % daño en cono.» (Biblia l. 1267; con motor)
- `IGN-ART-M10-N08` Sinergia: Cortina de metralla: «Si tienes Disco Rebotador, las flechas clavadas alteran un rebote hacia el objetivo.» (Biblia l. 1268; con motor)
- `IGN-ART-M10-N09` Notable: Cortina de metralla: «Las clavadas marcan enemigos durante 2 s, no bloquean navegación.» (Biblia l. 1269; con motor)

Armas afectadas: `wpn_flecha` (Flecha Certera), `wpn_disco` (Disco Rebotador).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): detona_s mayor: más tiempo para agrupar enemigos, pero más flechas que no llegan a explotar si el enemigo muere. cono_angulo/cono_radio mayores: más área por flecha (25 % del daño, IGN-ART-M10-N07).
- A la baja (o con la regla actual): Valores menores: explosión casi inmediata y muy localizada; el nodo se parece a un simple +daño.
- Riesgo anotado en la auditoría: Cono grande para el 25 % de daño: bajo riesgo.
- Cómo probarlo: Prueba de daño en cono y tiempo de detonación.

<a id="saturacion"></a>
#### 6. `saturacion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"dispersion_grados": 6.0} |
| Unidad | grados |
| Archivo de origen | `data/provisional_arbol.json`, línea 26 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-ART-M06-N07: «dispersión aumenta», sin cifra. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Modo «mantener clic» automático: tras disparar sin pausa el tiempo del nodo, el arma entra en saturación; la dispersión pasa a ser una desviación al azar de hasta ± estos grados.»

**Qué hace en el juego.** Desviación al azar ±6°. Se aplica tras disparar sin pausa el tiempo del nodo. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/pulsar.gd:35`: `# Árbol de Ignar (Fuego de saturación, PROVISIONAL INC-07: «mantener clic» automático): tras «saturacion» s`
- `scripts/armas/patrones/pulsar.gd:43`: `var g := float(Datos.t.provisional_arbol.saturacion.dispersion_grados)`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M06-N07` Mutación: Carabina de Pulsos / Fuego de saturación: «Mantener clic 1,5 s permite fijar una línea de saturación; dispersión aumenta, cada 5.º pulso perfora.» (Biblia l. 1227; con motor)

Armas afectadas: `wpn_pulsar` (Carabina de Pulsos).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Más grados: la saturación castiga más el disparo continuo (menos aciertos a distancia).
- A la baja (o con la regla actual): Menos grados: la saturación apenas se nota; el modo «mantener clic» pierde su coste.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Medir aciertos a 400 px con y sin saturación.

<a id="tiempo-pct"></a>
#### 7. `tiempo_pct`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"modo": "alarga"} |
| Unidad | signo (+1/−1) |
| Archivo de origen | `data/provisional_arbol.json`, línea 30 |
| Clasificación (auditoría) | ambiguo |
| Revisión del 19-12-2026 | clase a: IGN-INC-M11-N06 y demás «+N % tiempo de…», sin sentido explícito. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: ««+N % de tiempo de X» (o de CD) alarga ese tiempo, salvo que el contexto de la Biblia diga que es un beneficio que lo acorta. El «tiempo de mecha» de las minas es su tiempo de armado: no tienen otra mecha.»

**Qué hace en el juego.** «+N % de tiempo» alarga. Se aplica al aplicar el nodo. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/egida.gd:44`: `## Recarga; «cd_pct»: árbol de Vesna (PROVISIONAL INC-07, «tiempo_pct»: +N % CD de Égida).`
- `scripts/armas/patrones/mina.gd:70`: `elif m.t > 0.6 * (1.0 + Perks.signo_tiempo() * float(a.p.get("armado_pct", 0.0))):   # armado_pct: árbol de Ignar (INC-07, «tiempo_pct»)`
- `scripts/partida/perks.gd:663`: `## PROVISIONAL (INC-07, «tiempo_pct»): signo con que un «+N % de tiempo de X» cambia ese tiempo (+1 alarga, −1 acorta).`
- `scripts/partida/perks.gd:665`: `return 1.0 if str((Datos.t.provisional_arbol.tiempo_pct as Dictionary).get("modo", "alarga")) == "alarga" else -1.0`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M07-N06` Maestría: Reactores gemelos: «+4 % tiempo de armado» (Biblia l. 1359; con motor)
- `IGN-INC-M11-N06` Maestría: Llama de asedio: «+4 % tiempo de mecha» (Biblia l. 1153; con motor)
- `VES-EGI-M04-N06` Maestría: Placas resonantes: «+3 % CD de Égida» (Biblia l. 2190; con motor)

Armas afectadas: `wpn_minas` (Minas Rúnicas), `wpn_egida` (Égida de Espinas).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): «alarga» (actual): un «+N % tiempo» siempre alarga; en tiempos que son coste (armado de minas, CD) el nodo empeora el arma.
- A la baja (o con la regla actual): «acorta»: el mismo nodo sería beneficio en CD/armado, pero contradice la lectura literal de «+N % tiempo».
- Riesgo anotado en la auditoría: En CD alargar puede ser un castigo no buscado.
- Cómo probarlo: Revisar cada nodo «tiempo» con el signo elegido.

<a id="reflejo"></a>
#### 8. `reflejo`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"alcance": 400.0, "ancho": 16.0, "toque": 24.0, "pct_defecto": 0.5} |
| Unidad | px; fracción |
| Archivo de origen | `data/provisional_arbol.json`, línea 34 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-ART-M05-N08 (30 %), SYL-PRE-M07-N08 (25 %) y IGN-FUS-M02-N08 (sin %): el «pct_defecto» solo cubre el último. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Un rayo o haz que toca un reflector (disco, baliza) sale reflejado una vez desde ese punto hacia el enemigo vivo más cercano a menos de «alcance» px, como una línea de «ancho» px; «toque»: distancia del haz a la baliza para contar que la cruza; «pct_defecto»: daño si el nodo no lo da.»

**Qué hace en el juego.** Reflejo hacia el enemigo más cercano a ≤400 px, línea de 16 px; toque 24 px; 50 % sin cifra. Se aplica al tocar disco o baliza. Límite: una vez por rayo.

**Dónde se lee.**

- `scripts/armas/patrones/haz.gd:56`: `# ---------- árbol de Ignar (Núcleo prismático, PROVISIONAL INC-07: modo «puede» automático; «reflejo»: una baliza`
- `scripts/armas/patrones/haz.gd:63`: `var toque := float(Datos.t.provisional_arbol.reflejo.toque)`
- `scripts/armas/patrones/pulsar.gd:93`: `# Árbol de Ignar (Fuego de saturación, sinergia con Tótem; PROVISIONAL INC-07 «reflejo»: una baliza cuenta como`
- `scripts/partida/perks.gd:650`: `## PROVISIONAL (INC-07, «reflejo»): un rayo o haz que toca un reflector (disco, baliza) sale reflejado desde ese punto`
- `scripts/partida/perks.gd:654`: `var q: Dictionary = Datos.t.provisional_arbol.reflejo`
- `scripts/partida/perks_heroe/ignar.gd:641`: `# ---------- séptima tanda (PROVISIONAL INC-07: «reflejo» en data/provisional_arbol.json) ----------`
- `scripts/partida/perks_heroe/ignar.gd:680`: `## (regla «reflejo»), con su ritmo de golpe y al «pct_defecto».`
- `scripts/partida/perks_heroe/ignar.gd:684`: `var q: Dictionary = Datos.t.provisional_arbol.reflejo`
- `scripts/partida/perks_heroe/ignar.gd:771`: `# Sinergia Aislante de fase: con Rayo Prismático, el haz que atraviesa un cristal se divide una vez (regla «reflejo»).`
- `scripts/partida/perks_heroe/ignar.gd:826`: `## Sinergia Fuego de saturación (PROVISIONAL INC-07 «reflejo»: una baliza cuenta como cruzada a «toque» px): con Tótem,`
- … y 1 líneas más.

**Nodos que la usan** (6). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M05-N08` Sinergia: Fragmento orbital: «Si tienes Fotones, el disco puede reflejar el primer rayo al 30 %.» (Biblia l. 1218; con motor)
- `IGN-ART-M06-N08` Sinergia: Fuego de saturación: «Si tienes Tótem, los pulsos sobre baliza cambian a daño de rayo.» (Biblia l. 1228; con motor)
- `IGN-FUS-M02-N07` Mutación: Rayo Prismático / Núcleo prismático: «El haz puede cambiar su tipo de fuego a rayo al cruzar un tótem; daño −10 %, saltos +1.» (Biblia l. 1310; con motor)
- `IGN-FUS-M02-N08` Sinergia: Núcleo prismático: «Si tienes Tótem, el haz refleja 1 vez en su baliza.» (Biblia l. 1311; con motor)
- `IGN-FUS-M10-N08` Sinergia: Aislante de fase: «Si tienes Rayo Prismático, el haz que atraviesa cristal se divide una vez.» (Biblia l. 1391; con motor)
- `SYL-PRE-M07-N08` Sinergia: Calibre pesado: «Si tienes Lanza Fotones, el disco puede reflejar un rayo a 25 %.» (Biblia l. 1484; con motor)

Armas afectadas: `wpn_pulsar` (Carabina de Pulsos), `wpn_rayo` (Rayo Prismático).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): alcance/ancho mayores: el reflejo encuentra objetivo casi siempre y toca más enemigos; pct_defecto mayor sube el daño de IGN-FUS-M02-N08 (el único reflejo sin % en la Biblia).
- A la baja (o con la regla actual): Valores menores: el reflejo falla más a menudo (sin enemigo a ≤ alcance); toque menor hace difícil «cruzar» una baliza.
- Riesgo anotado en la auditoría: Alcance 400 px amplía mucho los haces.
- Cómo probarlo: Prueba de daño reflejado por segundo con Disco/Tótem.

<a id="elemento-mina"></a>
#### 9. `elemento_mina`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_impacto": 60.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 41 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M07-N07, sin radio. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Mina cargada (IGN-FUS-M07): el golpe de rayo o fuego de otra arma sobre un enemigo a menos de «radio_impacto» px de la mina le da ese elemento; su explosión es de ese elemento.»

**Qué hace en el juego.** Golpe a ≤60 px de una mina le da su elemento. Se aplica al golpe de otra arma. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/ignar.gd:710`: `var r := float(Datos.t.provisional_arbol.elemento_mina.radio_impacto)`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M07-N07` Mutación: Minas Rúnicas / Reactores gemelos: «Las minas pueden cargarse con rayo o fuego según el último elemento que las impactó.» (Biblia l. 1360; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: casi cualquier golpe cercano cambia el elemento de la mina (efecto más frecuente, menos control).
- A la baja (o con la regla actual): Radio menor: hace falta golpear justo encima de la mina; el nodo se activa poco.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de cambio de elemento.

<a id="cristales"></a>
#### 10. `cristales`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"dura_s": 2.0, "radio": 120.0, "conduce_pct": 0.5} |
| Unidad | s; px; fracción |
| Archivo de origen | `data/provisional_arbol.json`, línea 45 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase d: IGN-FUS-M10-N09: «Los cristales expiran 2 s». Cambio: «dura_s» = 2 citado como cifra de la Biblia; «radio» y «conduce_pct» siguen provisionales. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Cristal de la Granada Glacial (IGN-FUS-M10): uno en el centro de la granada durante «dura_s»; el golpe de rayo sobre un enemigo a menos de «radio» px salta una vez al enemigo más cercano al cristal al «conduce_pct»; el salto no vuelve a conducir. «dura_s»: Biblia (IGN-FUS-M10-N09, «Los cristales expiran 2 s»).»

**Qué hace en el juego.** Cristal 2 s (Biblia); salto a ≤120 px al 50 %. Se aplica al explotar la granada. Límite: el salto no conduce.

**Dónde se lee.**

- `scripts/armas/patrones/crio.gd:148`: `if a.p.get("cristales", false): cristales.append({"pos": pos, "t": float(Datos.t.provisional_arbol.cristales.dura_s)})`
- `scripts/partida/perks_heroe/ignar.gd:727`: `var q: Dictionary = Datos.t.provisional_arbol.cristales`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M10-N07` Mutación: Escopeta Criogénica / Aislante de fase: «La granada glacial crea cristales que conducen un rayo; no congela a jefes, solo enlentece.» (Biblia l. 1390; con motor)
- `IGN-FUS-M10-N08` Sinergia: Aislante de fase: «Si tienes Rayo Prismático, el haz que atraviesa cristal se divide una vez.» (Biblia l. 1391; con motor)
- `IGN-FUS-M10-N09` Notable: Aislante de fase: «Los cristales expiran 2 s; no forman cadenas infinitas.» (Biblia l. 1392; con motor)

Armas afectadas: `wpn_crio` (Escopeta Criogénica).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): radio/conduce_pct mayores: el salto de rayo llega a más enemigos y hace más daño. dura_s es cifra de la Biblia (IGN-FUS-M10-N09: 2 s).
- A la baja (o con la regla actual): Menores: la conducción casi no ocurre.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de conducción.

<a id="nube-absorbe"></a>
#### 11. `nube_absorbe`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 51 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M11-N07/N09 (30 %, una descarga por nube y segundo): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Nube que absorbe rayo (IGN-FUS-M11): el golpe de rayo sobre un enemigo dentro de una nube del Frasco se suma a la nube al % del nodo; la nube lo suelta en una descarga a todos los de dentro en el paso siguiente (o cuando el notable lo permita).»

**Qué hace en el juego.** Lo absorbido se suelta al paso siguiente. Se aplica al golpe de rayo en nube. Límite: 1 descarga por nube y segundo (Biblia).

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: ignar.gd (sin cifra propia).

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M11-N07` Mutación: Frasco de Ponzoña / Reacción controlada: «Nube tóxica absorbe rayo y genera descarga al 30 % del daño del rayo absorbido.» (Biblia l. 1400; con motor)
- `IGN-FUS-M11-N09` Notable: Reacción controlada: «Máximo 1 descarga por nube y segundo.» (Biblia l. 1402; con motor)

Armas afectadas: `wpn_frasco` (Frasco de Ponzoña).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Sin cifra propia (regla de momento). Soltar la descarga más tarde acumula más daño en una sola descarga.
- A la baja (o con la regla actual): Soltarla antes la reparte en descargas pequeñas.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de descarga.

<a id="arma-pesada"></a>
#### 12. `arma_pesada`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 54 |
| Clasificación (auditoría) | potencialmente desbalanceado |
| Revisión del 19-12-2026 | clase a: IGN-ART-M09-N07, sin umbral; usa el de proyectiles_pesados (sin conflicto). Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Arma pesada (IGN-ART-M09) = arma con daño propio ≥ proyectiles_pesados.dano_min, sea o no de proyectil.»

**Qué hace en el juego.** Daño propio ≥ proyectiles_pesados.dano_min. Se aplica al impacto sobre el ancla. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: Reutiliza proyectiles_pesados.dano_min.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M09-N07` Mutación: Proyector de Singularidades / Lente de impacto: «El orbe crea un pequeño retículo; el siguiente impacto de arma pesada sobre el ancla gana +12 % daño.» (Biblia l. 1257; con motor)

Armas afectadas: `wpn_graviton` (Proyector de Singularidades).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Reutiliza proyectiles_pesados.dano_min (40). Subir el umbral deja menos armas «pesadas» para el retículo de IGN-ART-M09-N07.
- A la baja (o con la regla actual): Bajarlo hace pesada casi cualquier arma y el retículo se gasta con cualquier golpe.
- Riesgo anotado en la auditoría: Con 40 de umbral entran Flecha, Onda, Tajo, Minas, Meteoros, Lanza, Égida, Fotones: casi todo.
- Cómo probarlo: Listado de armas que cumplen el umbral.

<a id="orbe-aliado"></a>
#### 13. `orbe_aliado`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio": 300.0, "orbita": 50.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 57 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase c: VES-EGI-M06-N07/N09, sin radio ni órbita. Misma idea que «orbita_aliados» con otra órbita (50 frente a 40 px). Cambio: Pasa a ser la única cifra: radio 300, órbita 50. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Orbe que protege a un aliado (VES-EGI-M06): el primer orbe pasa a orbitar al compañero en pie más cercano a menos de «radio» px del héroe, a «orbita» px de él, y se queda con él mientras siga en pie. Las mismas cifras sirven a las invocaciones de «orbita_aliados».»

**Qué hace en el juego.** Orbe al compañero/invocación a ≤300 px, órbita 50 px. Se aplica cada paso de los Orbes. Límite: un orbe.

**Dónde se lee.**

- `scripts/armas/patrones/orbital.gd:65`: `if not _aliado.is_empty(): r[0] = (_aliado.pos as Vector2) + Vector2.from_angle(ang * 2.0) * float(Datos.t.provisional_arbol.orbe_aliado.orbita)`
- `scripts/armas/patrones/orbital.gd:82`: `## Notable («orbita_uno»): solo un aliado recibe órbita secundaria a la vez. Radio y órbita: los de «orbe_aliado».`
- `scripts/armas/patrones/orbital.gd:84`: `var prov: Dictionary = Datos.t.provisional_arbol.orbe_aliado`
- `scripts/armas/patrones/orbital.gd:119`: `var r := float(Datos.t.provisional_arbol.orbe_aliado.radio)`
- `scripts/armas/patrones/orbital.gd:125`: `## Refugio orbital: el compañero con orbe recibe «orbe_aliado» menos daño.`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `VES-EGI-M06-N07` Mutación: Orbes de Brasa / Refugio orbital: «Un orbe puede quedarse orbitando a un NPC/aliado cercano, reduciendo 4 % daño que recibe.» (Biblia l. 2211; con motor)
- `VES-EGI-M06-N09` Notable: Refugio orbital: «El orbe vuelve al jugador al separarse más de 500 px.» (Biblia l. 2213; con motor)
- `MOR-ENJ-M05-N07` Mutación: Orbes de Brasa / Órbita defensiva: «Los orbes giran alrededor del héroe y de la invocación cercana por turnos; cada objetivo recibe 1 orbe.» (Biblia l. 1832; con motor)

Armas afectadas: `wpn_orbes` (Orbes de Brasa).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: el orbe se va a compañeros lejanos (menos defensa del héroe). Órbita mayor: protege un área más amplia alrededor del aliado.
- A la baja (o con la regla actual): Menores: el orbe solo actúa con el aliado pegado al héroe; la mutación casi no cambia nada.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de órbita.

<a id="escolta"></a>
#### 14. `escolta`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio": 200.0, "menor": 0.1} |
| Unidad | px; fracción de vida |
| Archivo de origen | `data/provisional_arbol.json`, línea 62 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: VES-EGI-M11-N07/N09, sin radio ni «impacto menor». Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Drones escolta (VES-EGI-M11): los dos primeros drones guardan al compañero con menos vida (fracción) a «radio» px; «impacto menor» = golpe de hasta «menor» de su vida máxima.»

**Qué hace en el juego.** Dos drones a 200 px del compañero; impacto menor ≤10 % de su vida. Se aplica cada paso del Enjambre. Límite: 1 impacto por recarga de 8 s (Biblia).

**Dónde se lee.**

- `scripts/armas/patrones/enjambre.gd:53`: `var puesto: Array = [al.pos, float(Datos.t.provisional_arbol.escolta.radio)] if not al.is_empty() else (_puesto() if escolta else [])`
- `scripts/armas/patrones/enjambre.gd:113`: `if x > float(c.vida_max) * float(Datos.t.provisional_arbol.escolta.menor): return false`
- `scripts/partida/perks_heroe/ignar.gd:486`: `var rr := float(Datos.t.provisional_arbol.escolta.radio)`

**Nodos que la usan** (4). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `VES-EGI-M11-N07` Mutación: Enjambre / Protección de colmena: «Dos drones pueden escoltar al compañero con menos vida y absorber el primer impacto menor.» (Biblia l. 2261; con motor)
- `VES-EGI-M11-N09` Notable: Protección de colmena: «Cada dron protector absorbe un solo impacto por recarga de 8 s.» (Biblia l. 2263; con motor)
- `MOR-ENJ-M02-N09` Notable: Núcleo de drones: «El escuadrón protector ataca al enemigo más cercano a 130 px.» (Biblia l. 1804; con motor)
- `IGN-INC-M08-N09` Clave: Llamarada orbital: «NODO CLAVE. CLAVE Incineración: explotar quemaduras en un élite aplica 20 % daño de quemadura a sus escoltas.» (Biblia l. 1126; con motor)

Armas afectadas: `wpn_enjambre` (Enjambre).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: drones más lejos del compañero (menos cobertura). «menor» mayor: los drones absorben impactos más grandes.
- A la baja (o con la regla actual): Menores: escolta muy pegada; casi ningún impacto cuenta como «menor».
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de absorción.

<a id="proyectiles-pesados"></a>
#### 15. `proyectiles_pesados`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"dano_min": 40.0, "velocidad_max": 600.0} |
| Unidad | daño; px/s |
| Archivo de origen | `data/provisional_arbol.json`, línea 67 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: «+2 % velocidad de proyectiles pesados» (IGN-ART-M01…M08-N04), sin definición. Cambio: — |
| Versión jugable (ae023dd) | sí; entonces valía {"dano_min": 40.0, "velocidad_max": 600.0} |

- `_regla`: «Proyectil pesado = proyectil con daño base alto y velocidad baja.»

**Qué hace en el juego.** Proyectil con daño base ≥40 y velocidad ≤600. Se aplica al calcular la velocidad del arma. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks.gd:640`: `## PROVISIONAL (INC-07, «proyectiles_pesados»): proyectil pesado = arma de proyectil cuyo daño propio (sin bonos del`
- `scripts/partida/perks.gd:644`: `var q: Dictionary = Datos.t.provisional_arbol.proyectiles_pesados`
- `scripts/partida/perks_heroe/ignar.gd:749`: `## ≥ dano_min de «proyectiles_pesados») sobre un enemigo dentro del pozo gana «reticulo» y gasta el retículo.`
- `scripts/partida/perks_heroe/ignar.gd:753`: `if float(a.p.get("damage", 0.0)) < float(Datos.t.provisional_arbol.proyectiles_pesados.dano_min): return 1.0`

**Nodos que la usan** (13). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M01-N04` Refuerzo III: Telémetro: «+2 % velocidad de proyectiles pesados» (Biblia l. 1174; con motor)
- `IGN-ART-M02-N04` Refuerzo III: Cañón de brecha: «+2 % velocidad de proyectiles pesados» (Biblia l. 1184; con motor)
- `IGN-ART-M03-N04` Refuerzo III: Granada de línea: «+2 % velocidad de proyectiles pesados» (Biblia l. 1194; con motor)
- `IGN-ART-M04-N04` Refuerzo III: Cargas enlazadas: «+2 % velocidad de proyectiles pesados» (Biblia l. 1204; con motor)
- `IGN-ART-M05-N04` Refuerzo III: Fragmento orbital: «+2 % velocidad de proyectiles pesados» (Biblia l. 1214; con motor)
- `IGN-ART-M06-N04` Refuerzo III: Fuego de saturación: «+2 % velocidad de proyectiles pesados» (Biblia l. 1224; con motor)
- `IGN-ART-M07-N04` Refuerzo III: Artillería móvil: «+2 % velocidad de proyectiles pesados» (Biblia l. 1234; con motor)
- `IGN-ART-M08-N04` Refuerzo III: Disparo de demolición: «+2 % velocidad de proyectiles pesados» (Biblia l. 1244; con motor)
- `IGN-ART-M09-N04` Refuerzo III: Lente de impacto: «+2 % velocidad de proyectiles pesados» (Biblia l. 1254; con motor)
- `IGN-ART-M10-N04` Refuerzo III: Cortina de metralla: «+2 % velocidad de proyectiles pesados» (Biblia l. 1264; con motor)
- `IGN-ART-M11-N04` Refuerzo III: Núcleo de asedio: «+2 % velocidad de proyectiles pesados» (Biblia l. 1274; con motor)
- `IGN-ART-M12-N04` Refuerzo III: Batería de artillería: «+2 % velocidad de proyectiles pesados» (Biblia l. 1284; con motor)
- `IGN-ART-M09-N07` Mutación: Proyector de Singularidades / Lente de impacto: «El orbe crea un pequeño retículo; el siguiente impacto de arma pesada sobre el ancla gana +12 % daño.» (Biblia l. 1257; con motor)

Armas afectadas: `wpn_graviton` (Proyector de Singularidades).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Subir dano_min o bajar velocidad_max deja aún menos armas pesadas; hoy, con los datos de nivel, solo entran Bola de Fuego desde nivel 4 y Bumerán en nivel 8 (y sus evoluciones).
- A la baja (o con la regla actual): Bajar dano_min o subir velocidad_max mete más armas (Saeta L8 42/805, Disco Rebotador L8 52/700, Flecha 52/980…) y activa los 12 nodos «+2 % velocidad de proyectiles pesados».
- Riesgo anotado en la auditoría: Ningún arma de proyectil actual cumple ambas condiciones: los 12 nodos «velocidad de proyectiles pesados» no hacen nada.
- Cómo probarlo: Listado de armas que cumplen (hoy: ninguna).

<a id="probabilidad-estado"></a>
#### 16. `probabilidad_estado`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"exceso_a_duracion": true} |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 72 |
| Clasificación (auditoría) | ambiguo |
| Revisión del 19-12-2026 | clase a: SYL-ACE-Mxx-N04, sin definición. Cambio: — |
| Versión jugable (ae023dd) | sí; entonces valía {"exceso_a_duracion": true} |

- `_regla`: «Probabilidad de aplicar el estado del arma por impacto. Si el arma aplica su estado con probabilidad o cada N golpes, el nodo suma a esa probabilidad; si ya lo aplica siempre, el exceso alarga la duración del estado en la misma proporción.»

**Qué hace en el juego.** Suma a la probabilidad; el exceso alarga la duración. Se aplica al impacto. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:988`: `## «Probabilidad de estado» (INC-07, PROVISIONAL: «probabilidad_estado»). El estado propio del arma («status») se aplica`
- `scripts/partida/perks_heroe/sylva.gd:993`: `if q.has("status") and bool(PatronArma.provisional().probabilidad_estado.exceso_a_duracion):`

**Nodos que la usan** (12). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-ACE-M01-N04` Refuerzo III: Camuflaje táctico: «+2 % probabilidad de estado» (Biblia l. 1666; con motor)
- `SYL-ACE-M02-N04` Refuerzo III: Marcador de presa: «+2 % probabilidad de estado» (Biblia l. 1676; con motor)
- `SYL-ACE-M03-N04` Refuerzo III: Tóxico silencioso: «+2 % probabilidad de estado» (Biblia l. 1686; con motor)
- `SYL-ACE-M04-N04` Refuerzo III: Señuelo de sombra: «+2 % probabilidad de estado» (Biblia l. 1696; con motor)
- `SYL-ACE-M05-N04` Refuerzo III: Punto de ejecución: «+2 % probabilidad de estado» (Biblia l. 1706; con motor)
- `SYL-ACE-M06-N04` Refuerzo III: Trampa de impulso: «+2 % probabilidad de estado» (Biblia l. 1716; con motor)
- `SYL-ACE-M07-N04` Refuerzo III: Cebo eléctrico: «+2 % probabilidad de estado» (Biblia l. 1726; con motor)
- `SYL-ACE-M08-N04` Refuerzo III: Rastro venenoso: «+2 % probabilidad de estado» (Biblia l. 1736; con motor)
- `SYL-ACE-M09-N04` Refuerzo III: Emboscada de precisión: «+2 % probabilidad de estado» (Biblia l. 1746; con motor)
- `SYL-ACE-M10-N04` Refuerzo III: Jaula de caza: «+2 % probabilidad de estado» (Biblia l. 1756; con motor)
- `SYL-ACE-M11-N04` Refuerzo III: Sentencia fría: «+2 % probabilidad de estado» (Biblia l. 1766; con motor)
- `SYL-ACE-M12-N04` Refuerzo III: Predadora invisible: «+2 % probabilidad de estado» (Biblia l. 1776; con motor)

Armas afectadas: `wpn_minas` (Minas Rúnicas), `wpn_nanos` (Inyector de Nanitos), `wpn_frasco` (Frasco de Ponzoña), `wpn_lobo` (Espíritu Lobo), `wpn_flecha` (Flecha Certera), `wpn_lanza` (Lanza de Carga), `wpn_totem` (Tótem de Tormenta), `wpn_bumeran` (Bumerán Lunar), `wpn_foton` (Lanza de Fotones), `wpn_graviton` (Proyector de Singularidades), `wpn_crio` (Escopeta Criogénica), `wpn_disco` (Disco Rebotador).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): exceso_a_duracion = true (actual): en armas que siempre aplican el estado, los 12 nodos «+2 % probabilidad de estado» alargan la duración.
- A la baja (o con la regla actual): = false: esos nodos no harían nada en armas de estado garantizado.
- Riesgo anotado en la auditoría: Ambiguo para armas que siempre aplican estado.
- Cómo probarlo: Prueba de frecuencia de estados.

<a id="ordenes"></a>
#### 17. `ordenes`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 76 |
| Clasificación (auditoría) | contradicho por otra tabla |
| Revisión del 19-12-2026 | clase b: Línea 359 (Espíritu Lobo): «El jugador ordena ataque con clic y puede designar objetivo»; aquí la orden es automática. «_lobo_detona» (70 %, radio 90) sí es de la Biblia (MOR-SAC-M01-N07). Cambio: PENDIENTE: el Lobo no es arma de apuntar (control no manual en data/armas.json); darle clic de orden cambia el arma base y su lugar en la barra. Se deja documentado. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Las órdenes a las invocaciones son automáticas (regla de los modos «puede…»): el Lobo recibe una orden de ataque cada vez que elige un objetivo nuevo; el foco total se da solo cada vez que su recarga lo permite y elige al enemigo con más vida al alcance del Enjambre.»
- `_designacion`: «Con «Comandante de la colmena» el objetivo del primer meteoro queda designado para las invocaciones hasta que cae; mientras, salen de los radios de impacto pendientes (o van a la baliza más cercana fuera de peligro) y vuelven al caer.»
- `_velocidad`: ««Velocidad de órdenes» = la recarga del foco total corre ese % más rápido.»
- `_presa_fija`: «Nanitos fija sola su presa: el enemigo de su alcance más cercano a la mira; la cambia al morir o salir del alcance.»
- `_carga_mina`: ««1 carga de mina» = la recarga de las Minas termina al momento.»
- `_lobo_detona`: «El lobo que alcanza a la presa dentro del vórtice detona con las cifras del Pacto de sangre (70 %, radio 90); una vez por vórtice.»

**Qué hace en el juego.** Órdenes automáticas al cambiar de objetivo. Se aplica al elegir objetivo el Lobo. Límite: —.

**Dónde se lee.**

- `scripts/armas/patron_arma.gd:201`: `# ---------- órdenes a las invocaciones (INC-07, PROVISIONAL: data/provisional_arbol.json «ordenes») ----------`
- `scripts/armas/patrones/cazador.gd:52`: `# Órdenes automáticas (INC-07, PROVISIONAL «ordenes»): elegir un objetivo nuevo es una orden de ataque.`
- `scripts/partida/perks_heroe/morvan.gd:459`: `# ---------- órdenes automáticas (INC-07, PROVISIONAL: data/provisional_arbol.json «ordenes») ----------`
- `scripts/partida/perks_heroe/morvan.gd:548`: `# ---------- órdenes con recarga (INC-07, PROVISIONAL «ordenes») ----------`
- `herramientas/arbol_heroes/morvan.py:111`: `# ---- Ronda 7 (INC-07, PROVISIONAL: data/provisional_arbol.json «ordenes») ----`

**Nodos que la usan** (7). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M01-N07` Mutación: Espíritu Lobo / Llamada de manada: «El Lobo al recibir la orden de ataque emite un aullido menor que hace 25 % daño en radio 70.» (Biblia l. 1792; con motor)
- `MOR-ENJ-M04-N09` Clave: Cazadores coordinados: «NODO CLAVE. CLAVE Enjambre: al matar una presa marcada, la siguiente orden de invocación tiene 25 % CD reducido.» (Biblia l. 1824; con motor)
- `MOR-ENJ-M12-N05` Técnica: Comandante de la colmena: «+4 % velocidad de órdenes» (Biblia l. 1900; con motor)
- `MOR-ENJ-M12-N07` Mutación: Lluvia de Meteoros / Comandante de la colmena: «Morvan designa un objetivo; las invocaciones salen del radio del impacto y vuelven al terminar.» (Biblia l. 1902; con motor)
- `MOR-ENJ-M12-N08` Sinergia: Comandante de la colmena: «Si tienes Tótem, baliza señala zona segura para invocaciones.» (Biblia l. 1903; con motor)
- `MOR-ENJ-M12-N09` Firma: Comandante de la colmena: «NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Enjambre: una vez cada 25 s puedes ordenar foco total: invocaciones atacan mismo objetivo 3 s, +20 % daño, no aumenta su cantidad.» (Biblia l. 1904; con motor)
- `MOR-SAC-M05-N08` Sinergia: Sangre por tiempo: «Si tienes Lobo, el vórtice atrae a la presa y el lobo detona si la alcanza.» (Biblia l. 2079; con motor)

Armas afectadas: `wpn_meteoro` (Lluvia de Meteoros), `wpn_lobo` (Espíritu Lobo), `wpn_enjambre` (Enjambre).

**Biblia relacionada.** l. 359: «1 espíritu; 28 daño cada 0,6 s; velocidad 380; radio de búsqueda 600; duración indefinida mientras el arma esté seleccionada. | Vínculo: 1 espíritu activo; recarga de mordida 0,6 s. El jugador ordena ataque con clic y puede designar objetiv…» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): Órdenes automáticas (actual): el jugador no decide; contradice la Biblia l. 359 («El jugador ordena ataque con clic»).
- A la baja (o con la regla actual): Pasar a clic: cambia el control del Lobo (hoy no es arma manual) y su sitio en la barra; los 7 nodos de órdenes dependerían del clic.
- Riesgo anotado en la auditoría: Biblia línea 359: «El jugador ordena ataque con clic».
- Cómo probarlo: Prueba de órdenes con clic cuando exista.

<a id="invocacion-marcada"></a>
#### 18. `invocacion_marcada`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 84 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-ENJ-M09-N07, sin definición. Cambio: Quitado el campo «regla» (nadie lo leía). |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Invocación marcada = la invocación viva (Lobo, dron o tótem) con menos vida en proporción a su máximo.»

**Qué hace en el juego.** La invocación con menos vida relativa. Se aplica al buscar la marcada. Límite: —.

**Dónde se lee.**

- `scripts/armas/patron_arma.gd:276`: `## INC-07 PROVISIONAL «invocacion_marcada»: la invocación viva (Lobo, dron o tótem) con menos vida en proporción.`
- Cifra o regla fuera del JSON: patron_arma.gd (inv_marcada).

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M09-N07` Mutación: Égida de Espinas / Guardia animal: «Égida puede proteger una invocación marcada en lugar del héroe; absorbe 50 % del daño del compañero.» (Biblia l. 1872; con motor)
- `MOR-ENJ-M10-N07` Mutación: Proyector de Singularidades / Convergencia de presa: «Ancla sobre presa marcada: invocaciones atacan desde fuera del centro y no entran en zona peligrosa.» (Biblia l. 1882; con motor)

Armas afectadas: `wpn_lobo` (Espíritu Lobo).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): «Menos vida relativa» (actual) protege a la invocación en peligro.
- A la baja (o con la regla actual): Otra lectura (la última invocada, la más cercana) cambia a quién protegen MOR-ENJ-M09 y MOR-ENJ-M10.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de elección.

<a id="gasto-duracion"></a>
#### 19. `gasto_duracion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"cada_s": 2.0, "radio_pulso_totem": 120.0} |
| Unidad | s; px |
| Archivo de origen | `data/provisional_arbol.json`, línea 87 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-SAC-M03-N07 y M05-N07 dan el gasto (10 %, 0,5 s), no el ritmo ni el radio del pulso. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «El Tótem y el Vórtice gastan su duración solos cada «cada_s» s mientras hay enemigos en su radio; el pulso del tótem alcanza «radio_pulso_totem» px.»

**Qué hace en el juego.** Cada 2 s con enemigos; pulso del tótem 120 px. Se aplica en cada paso de Tótem/Vórtice. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:477`: `# ---------- gasto de duración de Tótem y Vórtice (INC-07, PROVISIONAL: «gasto_duracion») ----------`
- `scripts/partida/perks_heroe/morvan.gd:480`: `func _gasto_prov() -> Dictionary: return Datos.t.provisional_arbol.gasto_duracion`
- `scripts/partida/perks_heroe/morvan.gd:490`: `if toca: _gasto_t = float(_gasto_prov().cada_s)`
- `scripts/partida/perks_heroe/morvan.gd:504`: `var r := float(_gasto_prov().radio_pulso_totem)`
- `scripts/partida/perks_heroe/morvan.gd:513`: `_pulso_totem(to, t.pos, float(k.dano) * float(k.pct), float(_gasto_prov().radio_pulso_totem))`

**Nodos que la usan** (4). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-SAC-M03-N07` Mutación: Tótem de Tormenta / Tótem de sacrificio: «El tótem consume 10 % de su duración para liberar pulso de 90 daño; no se destruye.» (Biblia l. 2058; con motor)
- `MOR-SAC-M03-N08` Sinergia: Tótem de sacrificio: «Si tienes Chispa, pulso se convierte en cadena de 2 saltos.» (Biblia l. 2059; con motor)
- `MOR-SAC-M03-N09` Notable: Tótem de sacrificio: «Si el tótem expira con 1 s o menos, da último pulso reducido al 35 %.» (Biblia l. 2060; con motor)
- `MOR-SAC-M05-N07` Mutación: Vórtice / Sangre por tiempo: «Vórtice pierde 0,5 s de duración para causar 35 % daño acumulado instantáneo.» (Biblia l. 2078; con motor)

Armas afectadas: `wpn_totem` (Tótem de Tormenta), `wpn_vortice` (Vórtice).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): cada_s mayor: el tótem/vórtice gasta duración menos a menudo (dura más, menos pulsos). radio_pulso_totem mayor: más enemigos por pulso.
- A la baja (o con la regla actual): cada_s menor: el gasto automático vacía el tótem antes; radio menor: pulsos casi sin objetivos.
- Riesgo anotado en la auditoría: El gasto automático puede vaciar el tótem pronto.
- Cómo probarlo: Medir duración efectiva del tótem con enemigos.

<a id="estadisticas"></a>
#### 20. `estadisticas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 92 |
| Clasificación (auditoría) | ambiguo |
| Revisión del 19-12-2026 | clase b: Línea 359: «radio de búsqueda 600» (L3: «búsqueda 700 px»); la regla decía 260 px. Cambio: MOR-ENJ-M01-N06 (+3 % búsqueda) suma ahora al alcance del Lobo («range»); cazador.gd ya no amplía los 260 px. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: ««Búsqueda» del Lobo = su radio de búsqueda, su alcance (Biblia: «radio de búsqueda 600», 700 px en L3); «precisión» = −% de apertura del arma; «estabilidad» = −% de apertura; «velocidad» de los Meteoros = velocidad de caída (espera ÷ (1 + %)).»

**Qué hace en el juego.** Búsqueda = alcance del Lobo (600 px, Biblia); precisión/estabilidad = −% apertura; velocidad de Meteoros = de caída. Se aplica al aplicar el nodo. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: cazador.gd 260 px (DEFECTO TÉCNICO) para el primer objetivo.

**Nodos que la usan** (5). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M01-N06` Maestría: Llamada de manada: «+3 % búsqueda» (Biblia l. 1791; con motor)
- `SYL-HOS-M12-N05` Técnica: Hostigadora suprema: «+4 % velocidad» (Biblia l. 1654; con motor)
- `SYL-PRE-M02-N05` Técnica: Línea de tiro: «+4 % estabilidad» (Biblia l. 1431; con motor)
- `SYL-PRE-M03-N06` Maestría: Punto débil: «+3 % duración de exposición» (Biblia l. 1442; con motor)
- `SYL-PRE-M04-N08` Sinergia: Visor térmico: «Si tienes Inyector Nanitos, el visor prioriza objetivos con más marcas.» (Biblia l. 1454; con motor)

Armas afectadas: `wpn_lobo` (Espíritu Lobo), `wpn_meteoro` (Lluvia de Meteoros), `wpn_pulsar` (Carabina de Pulsos), `wpn_saeta` (Saeta Ígnea).

**Biblia relacionada.** l. 359: «1 espíritu; 28 daño cada 0,6 s; velocidad 380; radio de búsqueda 600; duración indefinida mientras el arma esté seleccionada. | Vínculo: 1 espíritu activo; recarga de mordida 0,6 s. El jugador ordena ataque con clic y puede designar objetiv…» l. 363: «3 | L3: búsqueda 700 px.» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): Es una tabla de equivalencias (búsqueda = alcance del Lobo 600 px de la Biblia l. 359; precisión/estabilidad = −% apertura; velocidad de Meteoros = de caída).
- A la baja (o con la regla actual): Cambiar una equivalencia cambia a qué estadística suman varios nodos; no tiene cifra propia.
- Riesgo anotado en la auditoría: Varias lecturas en una clave.
- Cómo probarlo: Prueba de cada estadística.

<a id="senuelo"></a>
#### 21. `senuelo`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 260.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 95 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase b: Su regla decía que 260 px es «el radio de búsqueda del lobo»; la Biblia fija ese radio en 600 (línea 359). Cambio: Se mantiene 260 como radio propio del señuelo (la Biblia no lo da) y se corrige el texto. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «El señuelo del Lobo atrae a los enemigos normales a menos de «radio_px» (radio propio del señuelo; la Biblia no lo da y no es el radio de búsqueda del Lobo, que es 600 px). Objetivo distraído = el que va hacia un señuelo.»

**Qué hace en el juego.** Atrae normales a ≤260 px. Se aplica al cambiar de objetivo el Lobo. Límite: señuelo 1,2 s, CD 8 s (Biblia).

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:167`: `# Maestría Señuelo de sombra (INC-07 PROVISIONAL «senuelo»): distraído = va hacia un señuelo.`
- `scripts/partida/perks_heroe/sylva.gd:273`: `# ---------- señuelo del Lobo (INC-07, PROVISIONAL «senuelo») ----------`
- `scripts/partida/perks_heroe/sylva.gd:294`: `var r := float(Datos.t.provisional_arbol.senuelo.radio_px)`
- `herramientas/arbol_heroes/sylva.py:139`: `# ---- Ronda 8 (INC-07, PROVISIONAL: data/provisional_arbol.json «senuelo», «marcador») ----`

**Nodos que la usan** (4). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-ACE-M04-N06` Maestría: Señuelo de sombra: «+3 % daño a objetivo distraído» (Biblia l. 1698; con motor)
- `SYL-ACE-M04-N07` Mutación: Espíritu Lobo / Señuelo de sombra: «Lobo deja un señuelo tras cambiar de objetivo; enemigos normales lo persiguen 0,5 s.» (Biblia l. 1699; con motor)
- `SYL-ACE-M04-N08` Sinergia: Señuelo de sombra: «Si tienes Minas, enemigos atraídos al señuelo pisan minas con prioridad.» (Biblia l. 1700; con motor)
- `SYL-ACE-M04-N09` Clave: Señuelo de sombra: «NODO CLAVE. Señuelo dura 1,2 s; CD 8 s; jefes no cambian objetivo.» (Biblia l. 1701; con motor)

Armas afectadas: `wpn_lobo` (Espíritu Lobo).

**Biblia relacionada.** l. 359: «1 espíritu; 28 daño cada 0,6 s; velocidad 380; radio de búsqueda 600; duración indefinida mientras el arma esté seleccionada. | Vínculo: 1 espíritu activo; recarga de mordida 0,6 s. El jugador ordena ataque con clic y puede designar objetiv…» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: el señuelo arrastra a más normales (más control, más seguridad).
- A la baja (o con la regla actual): Radio menor: el señuelo solo atrae a los que ya están junto al Lobo.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de enemigos atraídos.

<a id="marcador"></a>
#### 22. `marcador`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"dura_s": 5.0, "radio_px": 24.0, "senalado_s": 2.0} |
| Unidad | s; px |
| Archivo de origen | `data/provisional_arbol.json`, línea 99 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-ACE-M05-N07/N09, sin radio ni duración. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «La flecha que se pierde sin tocar a nadie deja un marcador de «radio_px» que dura «dura_s» s; señalado = marcado «senalado_s» s.»
- `_rebote`: «Las marcas de rebote y retorno (SYL-PRE-M05-N08) usan «senalado_s».»

**Qué hace en el juego.** Marcador 24 px, 5 s; señalado 2 s. Se aplica al fallar la Flecha. Límite: solo uno activo (Biblia).

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:316`: `# ---------- marcador de suelo de la Flecha (INC-07, PROVISIONAL «marcador») ----------`
- `scripts/partida/perks_heroe/sylva.gd:331`: `var prov: Dictionary = Datos.t.provisional_arbol.marcador`
- `scripts/partida/perks_heroe/sylva.gd:352`: `# ---------- marcas de rebote y retorno (INC-07, PROVISIONAL: «marcador».senalado_s) ----------`
- `scripts/partida/perks_heroe/sylva.gd:372`: `e.vulnerable_t = maxf(e.vulnerable_t, float(Datos.t.provisional_arbol.marcador.senalado_s))`
- `herramientas/arbol_heroes/sylva.py:139`: `# ---- Ronda 8 (INC-07, PROVISIONAL: data/provisional_arbol.json «senuelo», «marcador») ----`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-ACE-M05-N07` Mutación: Flecha Certera / Punto de ejecución: «La Flecha puede clavarse en el suelo como marcador al fallar; enemigos que lo cruzan reciben 25 daño y quedan señalados.» (Biblia l. 1709; con motor)
- `SYL-ACE-M05-N08` Sinergia: Punto de ejecución: «Si tienes Lanza Fotones, el marcador revela punto débil durante 0,6 s.» (Biblia l. 1710; con motor)
- `SYL-ACE-M05-N09` Notable: Punto de ejecución: «Solo un marcador de suelo activo.» (Biblia l. 1711; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): dura_s/radio_px mayores: el marcador de suelo es más fácil de usar; senalado_s mayor alarga el estado «señalado».
- A la baja (o con la regla actual): Menores: hay que acertar casi encima y rápido.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de marcador.

<a id="chispa-invocaciones"></a>
#### 23. `chispa_invocaciones`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"paso_px": 32.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 106 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-ENJ-M07-N07/N08, sin distancia. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Un salto de la Chispa pasa por una invocación si esta queda a menos de «paso_px» del tramo; con Tótem, sin enemigo al alcance salta por una baliza o un lobo que vea (sin gastar salto).»

**Qué hace en el juego.** Salto pasa por invocación a ≤32 px. Se aplica en cada salto. Límite: —.

**Dónde se lee.**

- `scripts/combate/combate.gd:219`: `# ---------- Chispa e invocaciones (árbol de Morvan; INC-07, PROVISIONAL «chispa_invocaciones») ----------`
- `scripts/combate/combate.gd:232`: `var r := float(Datos.t.provisional_arbol.chispa_invocaciones.paso_px)`

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M07-N07` Mutación: Chispa Encadenada / Coro de tormenta: «Cuando Chispa salta por una invocación, el daño del salto aumenta 12 % y la invocación queda cargada.» (Biblia l. 1852; con motor)
- `MOR-ENJ-M07-N08` Sinergia: Coro de tormenta: «Si tienes Tótem, Chispa usa baliza y lobo como conductor si hay línea de visión.» (Biblia l. 1853; con motor)

Armas afectadas: `wpn_chispa` (Chispa Encadenada), `wpn_totem` (Tótem de Tormenta).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Distancia mayor: los saltos «pasan» por invocaciones casi siempre.
- A la baja (o con la regla actual): Menor: el nodo solo actúa si la invocación está en la línea exacta del salto.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de paso.

<a id="brasas"></a>
#### 24. `brasas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 60.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 110 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-SAC-M09-N07 (50 %, máx. 3), sin radio. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «La brasa guardada se gasta en el siguiente golpe de un orbe: explota en «radio_px». La baja de dron cuenta doble una vez por brasa.»

**Qué hace en el juego.** Explosión de 60 px. Se aplica al siguiente golpe de orbe. Límite: máx. 3 brasas (Biblia).

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:598`: `# ---------- brasas de invocación (INC-07, PROVISIONAL «brasas») ----------`
- `scripts/partida/perks_heroe/morvan.gd:612`: `var r := float(Datos.t.provisional_arbol.brasas.radio_px)`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-SAC-M09-N07` Mutación: Orbes de Brasa / Almas devoradas: «Cada 8 bajas de invocación genera una brasa que explota al 50 %; máximo 3 brasas guardadas.» (Biblia l. 2118; con motor)
- `MOR-SAC-M09-N08` Sinergia: Almas devoradas: «Si tienes Enjambre, baja de drone cuenta doble solo una vez.» (Biblia l. 2119; con motor)
- `MOR-SAC-M09-N09` Notable: Almas devoradas: «Las brasas caducan a los 20 s.» (Biblia l. 2120; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: cada brasa es una explosión de área notable (más daño de zona).
- A la baja (o con la regla actual): Radio menor: la brasa es casi un golpe individual.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de explosión.

<a id="vortice-nube"></a>
#### 25. `vortice_nube`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 114 |
| Clasificación (auditoría) | potencialmente desbalanceado |
| Revisión del 19-12-2026 | clase a: MOR-PLA-M11-N07/N08 (0,5 s, 10 %): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «La nube retenida sigue al centro del vórtice y usa su radio; la densidad suma su % de daño por segundo dentro del vórtice (sin el notable no tiene tope ni se pierde).»

**Qué hace en el juego.** Nube sigue al vórtice; densidad = % de daño/s. Se aplica mientras dura el vórtice. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:626`: `# ---------- nube retenida por el vórtice (INC-07, PROVISIONAL «vortice_nube») ----------`
- Cifra o regla fuera del JSON: morvan.gd.

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-PLA-M11-N07` Mutación: Vórtice / Cámara de gas: «El Vórtice retiene la nube 0,5 s y reparte el veneno en su radio; atracción a jefes no aumenta.» (Biblia l. 2015; con motor)
- `MOR-PLA-M11-N08` Sinergia: Cámara de gas: «Si tienes Frasco, una nube dentro vórtice gana densidad al 10 %.» (Biblia l. 2016; con motor)
- `MOR-PLA-M11-N09` Notable: Cámara de gas: «La densidad se limita a +20 % y se pierde al salir.» (Biblia l. 2017; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Sin cifra propia; la densidad no tiene tope sin el notable (MOR-PLA-M11-N09): una nube retenida largo tiempo acumula mucho daño.
- A la baja (o con la regla actual): Poner tope o soltar la nube antes reduce ese riesgo.
- Riesgo anotado en la auditoría: Sin tope sin el notable.
- Cómo probarlo: Medir daño acumulado 10 s.

<a id="marca-quimica"></a>
#### 26. `marca_quimica`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"pct": 0.1, "seg": 3.0} |
| Unidad | fracción; s |
| Archivo de origen | `data/provisional_arbol.json`, línea 117 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase d: SYL-ACE-M03-N07: «marca química que aumenta veneno recibido 10 %». Cambio: «pct» citado como cifra de la Biblia; «seg» sigue provisional. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Marca química = Vulnerable químico (más daño de veneno recibido) con duración; no cambia las pilas de veneno. «pct»: Biblia (SYL-ACE-M03-N07, «aumenta veneno recibido 10 %»); «seg» es provisional.»

**Qué hace en el juego.** +10 % veneno recibido (Biblia) durante 3 s. Se aplica al aplicar la nube. Límite: —.

**Dónde se lee.**

- `scripts/combate/proyectiles.gd:328`: `# Árbol de Morvan (Plaga, Bumerán; INC-07 PROVISIONAL «marca_quimica»): el retorno aplica una marca química`
- `scripts/combate/proyectiles.gd:331`: `var mq: Dictionary = Datos.t.provisional_arbol.marca_quimica`
- `scripts/combate/zonas.gd:79`: `# recibido; duración PROVISIONAL INC-07 «marca_quimica»).`
- `scripts/combate/zonas.gd:81`: `if not e.muerto: p.combate.marcar_el(e, "poison", float(z.q.calma_quim[1]), float(Datos.t.provisional_arbol.marca_quimica.seg))`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-ACE-M03-N07` Mutación: Frasco de Ponzoña / Tóxico silencioso: «La nube no daña durante primeros 0,3 s pero aplica marca química que aumenta veneno recibido 10 %.» (Biblia l. 1689; con motor)
- `MOR-PLA-M06-N07` Mutación: Bumerán Lunar / Sangre contaminada: «El retorno aplica una marca química adicional a objetivos ya envenenados.» (Biblia l. 1965; con motor)
- `MOR-PLA-M06-N09` Notable: Sangre contaminada: «Marca adicional dura 2 s, no aumenta pila de daño base.» (Biblia l. 1967; con motor)

Armas afectadas: `wpn_frasco` (Frasco de Ponzoña), `wpn_bumeran` (Bumerán Lunar).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): pct (10 %) es cifra de la Biblia (SYL-ACE-M03-N07). seg mayor: la marca dura más y casi siempre está activa.
- A la baja (o con la regla actual): seg menor: hay que encadenar los golpes de veneno muy rápido.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de daño de veneno.

<a id="orbita-aliados"></a>
#### 27. `orbita_aliados`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"turno_s": 3.0} |
| Unidad | s |
| Archivo de origen | `data/provisional_arbol.json`, línea 122 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase c: MOR-ENJ-M05-N07, sin cifras; duplicaba el radio y la órbita de «orbe_aliado». Cambio: Quitados «radio_px» y «orbita_px»: orbital.gd usa los de «orbe_aliado» (la órbita pasa de 40 a 50 px). |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Invocación cercana = a menos de orbe_aliado.radio px del héroe; su orbe gira a orbe_aliado.orbita px (las mismas cifras que el orbe de un compañero); el turno cambia cada «turno_s» s.»

**Qué hace en el juego.** Turno cada 3 s; radio y órbita de orbe_aliado. Se aplica cada paso de los Orbes. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/orbital.gd:30`: `if _turno_t >= float(Datos.t.provisional_arbol.orbita_aliados.turno_s):`
- `scripts/armas/patrones/orbital.gd:76`: `# ---------- órbita de aliados (árbol de Morvan; INC-07, PROVISIONAL «orbita_aliados») ----------`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M05-N07` Mutación: Orbes de Brasa / Órbita defensiva: «Los orbes giran alrededor del héroe y de la invocación cercana por turnos; cada objetivo recibe 1 orbe.» (Biblia l. 1832; con motor)

Armas afectadas: `wpn_orbes` (Orbes de Brasa).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): turno_s mayor: los orbes cambian de aliado menos veces (protección más estable).
- A la baja (o con la regla actual): Menor: rotación muy rápida; cada aliado recibe poco tiempo de orbe.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de turnos.

<a id="arco-lateral"></a>
#### 28. `arco_lateral`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 80.0, "angulo_min": 45.0} |
| Unidad | px; grados |
| Archivo de origen | `data/provisional_arbol.json`, línea 126 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-HOS-M01-N07, sin cifras. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Moverse de lado = la velocidad del héroe forma al menos «angulo_min» grados con la dirección a la mira; el disco gira entonces a «radio_px» de la mira.»

**Qué hace en el juego.** Moverse a ≥45° de la mira; disco a 80 px. Se aplica cada paso del Disco. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/sierra.gd:76`: `# Árbol de Sylva (INC-07, PROVISIONAL «arco_lateral»): al moverse de lado respecto a la mira, el disco acompaña`
- `scripts/armas/patrones/sierra.gd:79`: `obj = meta + Vector2.from_angle(_giro * 0.5 + TAU * i / n) * float(Datos.t.provisional_arbol.arco_lateral.radio_px)`
- `scripts/armas/patrones/sierra.gd:101`: `return absf(absf(v.angle_to(meta - o)) - PI / 2.0) <= deg_to_rad(90.0 - float(Datos.t.provisional_arbol.arco_lateral.angulo_min))`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-HOS-M01-N07` Mutación: Disco de Plasma / Paso lateral: «Al moverse lateralmente, el disco acompaña la mira con un arco mayor; daño se mantiene.» (Biblia l. 1546; con motor)

Armas afectadas: `wpn_sierra` (Disco de Plasma).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): angulo_min mayor: hace falta moverse más de lado para activar el arco. radio_px mayor: el disco gira más lejos de la mira.
- A la baja (o con la regla actual): Menores: el arco se activa casi con cualquier movimiento y gira pegado a la mira.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de arco.

<a id="bumeran-vuelta"></a>
#### 29. `bumeran_vuelta`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 90.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 131 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-HOS-M05-N07 (empuje 35 px), sin radio de giro. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Al volver a la mano, el bumerán da un giro de «radio_px» alrededor de Sylva.»

**Qué hace en el juego.** Giro de 90 px alrededor de Sylva. Se aplica al volver. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:409`: `# ---------- vuelta del Bumerán (INC-07, PROVISIONAL «bumeran_vuelta») ----------`
- `scripts/partida/perks_heroe/sylva.gd:429`: `var r := float(Datos.t.provisional_arbol.bumeran_vuelta.radio_px)`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-HOS-M05-N07` Mutación: Bumerán Lunar / Disco de escape: «Bumerán al retorno gira alrededor de Sylva y empuja normales 35 px.» (Biblia l. 1586; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: el giro de vuelta cubre más área alrededor de Sylva.
- A la baja (o con la regla actual): Menor: el giro solo toca a enemigos pegados.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de giro.

<a id="laser"></a>
#### 30. `laser`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 135 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-PRE-M11-N07, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «El Tótem designa al enemigo más cercano a él; tras un rebote, vuelve a designar al cabo de su intervalo de golpe. Siguiente tiro = siguiente golpe de otra arma de Sylva.»

**Qué hace en el juego.** Designa al más cercano al tótem. Se aplica cada intervalo del tótem. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:377`: `# ---------- láser de designación del Tótem (INC-07, PROVISIONAL «laser») ----------`
- Cifra o regla fuera del JSON: sylva.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-PRE-M11-N07` Mutación: Tótem de Tormenta / Óptica de rebote: «Tótem proyecta un láser de designación; el siguiente tiro de Sylva rebota al enemigo marcado al 45 %.» (Biblia l. 1523; con motor)

Armas afectadas: `wpn_totem` (Tótem de Tormenta).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla sin cifra: designar «al más cercano al tótem».
- A la baja (o con la regla actual): Otra lectura (el de más vida, el marcado) cambia a quién apunta SYL-PRE-M11.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de designación.

<a id="consumir-invocacion"></a>
#### 31. `consumir_invocacion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 138 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: Sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Automático, sin confirmación: el Colapso consume la invocación menor (lobo o dron) más dañada; la consumida cae y reaparece como las demás.»

**Qué hace en el juego.** Consume la invocación menor más dañada. Se aplica al Colapso. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/graviton.gd:162`: `## Árbol de Morvan (Sacrificio; INC-07, PROVISIONAL «consumir_invocacion»: automático, sin confirmación): el Colapso`
- Cifra o regla fuera del JSON: graviton.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-SAC-M12-N07` Mutación: Proyector de Singularidades / Pacto irreversible: «Colapso puede consumir una invocación menor para añadir 45 % de daño; pregunta confirmación en HUD.» (Biblia l. 2148; con motor)

Armas afectadas: `wpn_graviton` (Proyector de Singularidades).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Consumo automático (actual): el jugador puede perder una invocación sin querer.
- A la baja (o con la regla actual): Con confirmación: hace falta un disparador (ver modos_puede).
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de consumo.

<a id="nube-prende"></a>
#### 32. `nube_prende`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 141 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-INC-M01-N08: «prende durante 1 s sin subir su daño»: coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Nube prendida (IGN-INC-M01-N08): la Saeta que entra en una nube del Frasco la prende el tiempo del nodo; hace el mismo daño por tick, pero de fuego, y se ve en llamas. No se vuelve a prender mientras arde.»

**Qué hace en el juego.** La nube arde el tiempo del nodo, mismo daño de fuego. Se aplica al entrar la Saeta. Límite: no se vuelve a prender.

**Dónde se lee.**

- `scripts/combate/zonas.gd:83`: `# Árbol de Ignar (Mecha viva, PROVISIONAL INC-07 «nube_prende»): la nube prendida hace el mismo daño, pero de fuego.`
- `scripts/partida/perks_heroe/ignar.gd:490`: `## Sinergia Mecha viva (PROVISIONAL INC-07 «nube_prende»): con Frasco, la Saeta que entra en una nube del Frasco`
- Cifra o regla fuera del JSON: zonas.gd, ignar.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-INC-M01-N08` Sinergia: Mecha viva: «Si tienes Frasco, la nube prende durante 1 s sin subir su daño.» (Biblia l. 1055; con motor)

Armas afectadas: `wpn_saeta` (Saeta Ígnea), `wpn_frasco` (Frasco de Ponzoña).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con la cifra de la Biblia (1 s, IGN-INC-M01-N08). Permitir volver a prender una nube ya prendida aumentaría mucho el daño de fuego.
- A la baja (o con la regla actual): —
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de ignición.

<a id="cambio-direccion"></a>
#### 33. `cambio_direccion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | grados; s |
| Archivo de origen | `data/provisional_arbol.json`, línea 144 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: KAE-COL-M02-N07, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Cambio de dirección (KAE-COL-M02-N07): el del disco, cuando su vuelo gira 90° o más entre dos pasos (también al soltar y volver); como mucho un pulso cada 0,5 s por disco (DEFECTO TÉCNICO).»

**Qué hace en el juego.** Giro ≥90°; un pulso cada 0,5 s; radio 1,5× el disco. Se aplica cada paso del disco. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/sierra.gd:103`: `## Árbol de Kaela (Cadencia carmesí, PROVISIONAL INC-07 «cambio_direccion»): cuando el vuelo del disco gira`
- Cifra o regla fuera del JSON: sierra.gd (0,5 s y 1,5× sin pasar por el JSON).

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-COL-M02-N07` Mutación: Disco de Plasma / Cadencia carmesí: «El Disco gana un pulso de retorno corto al cambiar de dirección; el retorno hace 45 % daño.» (Biblia l. 818; con motor)

Armas afectadas: `wpn_sierra` (Disco de Plasma).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Las cifras (90°, un pulso cada 0,5 s, radio 1,5×) están en scripts/armas/patrones/sierra.gd, no en el JSON. Menos grados o menos espera: más pulsos por segundo.
- A la baja (o con la regla actual): Más grados o más espera: el pulso casi no sale.
- Riesgo anotado en la auditoría: Cifras solo en código.
- Cómo probarlo: Prueba de pulsos por segundo.

<a id="giro-heroe"></a>
#### 34. `giro_heroe`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | px; s |
| Archivo de origen | `data/provisional_arbol.json`, línea 147 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: KAE-COL-M06-N07 (0,5 s), sin radio. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Proyectil que gira alrededor del héroe al volver (KAE-COL-M06-N07): da una vuelta a 60 px (DEFECTO TÉCNICO) en el tiempo del nodo y corta una vez a cada enemigo que toca; luego vuelve a la mano. «Devolver 1 proyectil pequeño» (N08): la primera bala enemiga de radio ≤ 12 px que toca el disco en el giro sale como fragmento al 30 % hacia el enemigo más cercano (DEFECTO TÉCNICO).»

**Qué hace en el juego.** Una vuelta a 60 px en 0,5 s (Biblia: 0,5 s). Se aplica al volver el disco. Límite: 1 bala devuelta.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: herramientas/arbol_heroes/kaela.py (60 px).

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-COL-M06-N07` Mutación: Disco Rebotador / Filo giratorio: «Al retornar, Disco Rebotador gira alrededor del héroe 0,5 s antes de volver a mano.» (Biblia l. 858; con motor)
- `KAE-COL-M06-N08` Sinergia: Filo giratorio: «Si tienes Tajo, el giro devuelve 1 proyectil pequeño.» (Biblia l. 859; con motor)

Armas afectadas: `wpn_disco` (Disco Rebotador).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): La cifra (60 px) está en el generador herramientas/arbol_heroes/kaela.py. Radio mayor: el giro corta a más enemigos.
- A la baja (o con la regla actual): Menor: solo los pegados.
- Riesgo anotado en la auditoría: Cifra solo en el generador.
- Cómo probarlo: Prueba de giro.

<a id="precision-critica"></a>
#### 35. `precision_critica`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | fracción |
| Archivo de origen | `data/provisional_arbol.json`, línea 150 |
| Clasificación (auditoría) | ambiguo |
| Revisión del 19-12-2026 | clase a: IGN-ART-M01-N07, KAE-DEM-M08-N06, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: ««Precisión crítica» (IGN-ART-M01-N07, KAE-DEM-M08-N06) = probabilidad de crítico. «Apuntar quieto» = el héroe no se mueve mientras carga la Lanza de Fotones; moverse quita la línea guía.»

**Qué hace en el juego.** = probabilidad de crítico. Se aplica al impacto. Límite: tope de crítico de la Biblia 60 % no aplicado.

**Dónde se lee.**

- `scripts/partida/perks_heroe/ignar.gd:503`: `## Mutación Telémetro (PROVISIONAL INC-07 «precision_critica»: probabilidad de crítico): con k.quieto s quieto mientras`
- `scripts/partida/perks_heroe/kaela.gd:915`: `## Maestría Primer corte (PROVISIONAL INC-07 «precision_critica»: «crítico» = probabilidad de crítico): +k.pct de`
- Cifra o regla fuera del JSON: ignar.py, kaela.py.

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M01-N07` Mutación: Lanza de Fotones / Telémetro: «Al apuntar quieto 0,4 s, aparece línea guía; primer impacto gana +10 % precisión crítica.» (Biblia l. 1177; con motor)
- `KAE-DEM-M08-N06` Maestría: Rompeblindaje: «+4 % precisión crítica» (Biblia l. 1000; con motor)
- `KAE-COL-M01-N06` Maestría: Primer corte: «+4 % crítico en enemigos a menos de 140 px» (Biblia l. 807; con motor)

Armas afectadas: `wpn_foton` (Lanza de Fotones), `wpn_tajo` (Tajo Amplio).

**Biblia relacionada.** l. 2761: «Probabilidad crítica | 60 % | Los nodos pueden dar más puntos nominales, pero el cálculo aplica límite final.» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): Equivale a probabilidad de crítico: suma sin el tope del 60 % de la Biblia (§12.5, l. 2761), que no se aplica.
- A la baja (o con la regla actual): Leerla como otra cosa (p. ej. menos dispersión) cambia el efecto de los nodos de la lista.
- Riesgo anotado en la auditoría: Suma al crítico sin el tope de §12.5.
- Cómo probarlo: Medir crítico efectivo con nodos.

<a id="retroceso"></a>
#### 36. `retroceso`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 153 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: KAE-VAN-M06-N07, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «El retroceso que sufre Kaela (KAE-VAN-M06-N07) es el de la Escopeta; «objetivo principal» = el enemigo más cercano.»

**Qué hace en el juego.** Retroceso de Kaela = el de la Escopeta; empuje 80 px. Se aplica al disparar. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: kaela.py / crio.gd (80 px).

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-VAN-M06-N07` Mutación: Escopeta Criogénica / Piel reforzada: «Disparar a menos de 180 px empuja al objetivo principal y reduce el retroceso sufrido por Kaela 20 % durante 0,4 s.» (Biblia l. 735; con motor)

Armas afectadas: `wpn_crio` (Escopeta Criogénica).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Cifra (80 px) en el generador/crio.gd. Más empuje: más separación, menos golpes cuerpo a cuerpo de vuelta.
- A la baja (o con la regla actual): Menos: el nodo casi no se nota.
- Riesgo anotado en la auditoría: Cifra solo en código.
- Cómo probarlo: Prueba de empuje.

<a id="dano-armadura"></a>
#### 37. `dano_armadura`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 156 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: KAE-DEM-M08-N05, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: ««Daño a armadura» (KAE-DEM-M08-N05) = daño contra enemigos con armadura (afijo acorazado o armadura > 0).»

**Qué hace en el juego.** Contra enemigos con armadura. Se aplica al impacto. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: kaela.py.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-DEM-M08-N05` Técnica: Rompeblindaje: «+5 % daño a armadura» (Biblia l. 999; con motor)

Armas afectadas: `wpn_foton` (Lanza de Fotones).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla sin cifra: «contra enemigos con armadura».
- A la baja (o con la regla actual): Leerla como «ignora armadura» cambiaría mucho el daño contra acorazados.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de daño a acorazados.

<a id="dano-sostenido"></a>
#### 38. `dano_sostenido`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 159 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M08-N06, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: ««Daño sostenido» del Disco de Plasma (IGN-FUS-M08-N06) = su daño por tick.»

**Qué hace en el juego.** = daño por tick del Disco. Se aplica al tick. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: ignar.py.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M08-N06` Maestría: Plasma estable: «+3 % daño sostenido» (Biblia l. 1369; con motor)

Armas afectadas: `wpn_sierra` (Disco de Plasma).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla sin cifra: = daño por tick del Disco de Plasma.
- A la baja (o con la regla actual): Otra lectura cambia a qué arma afecta IGN-FUS-M08-N06.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de daño por tick.

<a id="velocidad-ataque-drones"></a>
#### 39. `velocidad_ataque_drones`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 162 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M09-N08, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: ««Velocidad de ataque» de los drones (IGN-FUS-M09-N08) = su recarga entre embestidas; radio del tótem = su alcance.»

**Qué hace en el juego.** = recarga entre embestidas. Se aplica en el radio del tótem. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: ignar.py, enjambre.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M09-N08` Sinergia: Circuito de drones: «Si tienes Tótem, los drones dentro de radio reciben +10 % velocidad de ataque.» (Biblia l. 1381; con motor)

Armas afectadas: `wpn_enjambre` (Enjambre).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla sin cifra: = recarga entre embestidas de los drones.
- A la baja (o con la regla actual): Otra lectura (velocidad de vuelo) cambia el efecto de IGN-FUS-M09-N08.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de ritmo.

<a id="carga-eclosion"></a>
#### 40. `carga_eclosion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 165 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase b: KAE-DEM-M11-N07: «el jugador puede detonarla antes con segundo clic»; la regla decía que no se aplicaba. Cambio: PatronManual.secundaria_en_recarga(): pedir la secundaria de Nanitos mientras recarga detona las cargas. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Carga de la Eclosión (KAE-DEM-M11-N07): una por enemigo marcado (hasta 12). Biblia: «el jugador puede detonarla antes con segundo clic»: pedir la secundaria otra vez mientras recarga detona las cargas pendientes.»

**Qué hace en el juego.** Una carga por marcado (máx. 12); segundo clic la detona. Se aplica al usar Eclosión. Límite: 12 cargas.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: kaela.py (radio 60 px, DEFECTO TÉCNICO).

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-DEM-M11-N07` Mutación: Inyector de Nanitos / Demolición química: «Eclosión deja una carga que explota después de 0,6 s; el jugador puede detonarla antes con segundo clic.» (Biblia l. 1031; con motor)

Armas afectadas: `wpn_nanos` (Inyector de Nanitos).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Tope de 12 cargas (una por marcado) y radio 60 (DEFECTO TÉCNICO en kaela.py). Más cargas o radio: la detonación anticipada es más fuerte.
- A la baja (o con la regla actual): Menos: la detonación anticipada vale poco.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba revision_provisional.gd.

<a id="ancla"></a>
#### 41. `ancla`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"orden_s": 1.0, "nucleo_pct": 0.2} |
| Unidad | s; fracción del radio |
| Archivo de origen | `data/provisional_arbol.json`, línea 168 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-ENJ-M10-N07/N09 (4 s del notable): coincide; 1 s y 20 % sin cifra. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Convergencia de presa: el pozo del Proyector que cae sobre una presa marcada la hace orden de las invocaciones «orden_s» s (el notable, 4 s); el centro del pozo (su radio × «nucleo_pct») es zona peligrosa: las invocaciones no entran y atacan desde el borde si alcanzan.»

**Qué hace en el juego.** Orden 1 s (notable 4 s, Biblia); núcleo 20 % del radio. Se aplica al caer el pozo. Límite: —.

**Dónde se lee.**

- `scripts/armas/patron_arma.gd:220`: `## Árbol de Morvan (Convergencia de presa; INC-07 PROVISIONAL «ancla»): el centro de los pozos del Proyector es zona`
- `scripts/armas/patron_arma.gd:227`: `var f := float(Datos.t.provisional_arbol.ancla.nucleo_pct)`
- `scripts/armas/patron_arma.gd:269`: `## Árbol de Morvan (Convergencia de presa; INC-07 PROVISIONAL «ancla»): con el ancla, la invocación que ya alcanza a`
- `scripts/partida/perks_heroe/morvan.gd:704`: `## Mutación Convergencia de presa (Proyector; INC-07 PROVISIONAL «ancla»): el pozo que cae sobre una presa marcada la`
- `scripts/partida/perks_heroe/morvan.gd:710`: `var seg := float(_prov().ancla.orden_s)`

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M10-N07` Mutación: Proyector de Singularidades / Convergencia de presa: «Ancla sobre presa marcada: invocaciones atacan desde fuera del centro y no entran en zona peligrosa.» (Biblia l. 1882; con motor)
- `MOR-ENJ-M10-N09` Notable: Convergencia de presa: «La orden tiene prioridad sobre la IA de proximidad 4 s.» (Biblia l. 1884; con motor)

Armas afectadas: `wpn_graviton` (Proyector de Singularidades).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): orden_s mayor: las invocaciones se quedan más tiempo atadas a la presa del pozo; nucleo_pct mayor: zona prohibida más grande (atacan más desde el borde).
- A la baja (o con la regla actual): Menores: la orden casi no dura y el núcleo deja de molestar.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de orden.

<a id="egida-invocacion"></a>
#### 42. `egida_invocacion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 173 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-ENJ-M09-N07 (50 %): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Guardia animal: cuando la invocación marcada recibe daño y la Égida tiene carga, la Égida se alza sola por ella (gasta la carga; dura su guardia) y absorbe el % del nodo de lo que le hacen.»

**Qué hace en el juego.** La Égida se alza por la invocación marcada (50 %, Biblia). Se aplica al recibir daño. Límite: una carga.

**Dónde se lee.**

- `scripts/armas/patron_arma.gd:334`: `# Árbol de Morvan (Guardia animal; INC-07 PROVISIONAL «egida_invocacion»): la Égida protege a la invocación marcada.`
- Cifra o regla fuera del JSON: patron_arma.gd.

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M09-N07` Mutación: Égida de Espinas / Guardia animal: «Égida puede proteger una invocación marcada en lugar del héroe; absorbe 50 % del daño del compañero.» (Biblia l. 1872; con motor)
- `MOR-ENJ-M09-N09` Notable: Guardia animal: «La Égida no puede proteger simultáneamente héroe y mascota.» (Biblia l. 1874; con motor)

Armas afectadas: `wpn_egida` (Égida de Espinas).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con la cifra de la Biblia (50 %). Alzar la Égida automáticamente gasta su carga aunque el héroe la necesite después.
- A la baja (o con la regla actual): Con disparador manual: hace falta tecla/secundaria (ver modos_puede).
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de absorción.

<a id="sobrecarga"></a>
#### 43. `sobrecarga`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 176 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: Sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «El aullido del Lobo (orden de ataque) que alcanza a un tótem lo sobrecarga: su siguiente descarga sale al momento.»

**Qué hace en el juego.** Aullido que alcanza un tótem: siguiente descarga al momento. Se aplica al aullido. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:469`: `# Sinergia Baliza de reunión (con Lobo; INC-07 PROVISIONAL «sobrecarga»): el aullido que alcanza a un tótem lo`
- Cifra o regla fuera del JSON: morvan.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-ENJ-M03-N08` Sinergia: Baliza de reunión: «Si tienes Lobo, su aullido puede sobrecargar el tótem.» (Biblia l. 1813; con motor)

Armas afectadas: `wpn_lobo` (Espíritu Lobo).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla sin cifra: el aullido que alcanza un tótem adelanta su descarga.
- A la baja (o con la regla actual): Otra lectura cambia MOR-ENJ-M03-N08.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de descarga.

<a id="cultivo"></a>
#### 44. `cultivo`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 60.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 179 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-PLA-M04-N09 (5.º, 30 %, CD 2 s), sin radio. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Cultivo tóxico: cuenta los enemigos distintos envenenados dentro de cada nube del Frasco; cada 5.º libera una espora (explosión del Enjambre) de «radio_px».»

**Qué hace en el juego.** Espora de 60 px al 5.º envenenado (Biblia: 30 %, CD 2 s). Se aplica al contar envenenados. Límite: CD 2 s.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:721`: `## Clave Cultivo tóxico (INC-07 PROVISIONAL «cultivo»): cada N.º enemigo envenenado dentro de una misma nube del`
- `scripts/partida/perks_heroe/morvan.gd:741`: `var r := float(_prov().cultivo.radio_px)`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-PLA-M04-N09` Clave: Cultivo tóxico: «NODO CLAVE. CLAVE Plaga: cada 5.º enemigo envenenado dentro de la misma nube libera una espora al 30 % daño; CD 2 s.» (Biblia l. 1947; con motor)

Armas afectadas: `wpn_frasco` (Frasco de Ponzoña), `wpn_enjambre` (Enjambre).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Radio mayor: la espora alcanza a más enemigos.
- A la baja (o con la regla actual): Menor: espora casi individual.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de esporas.

<a id="minas-juntas"></a>
#### 45. `minas_juntas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"seg": 0.5, "px": 150.0, "amplia": 2.0} |
| Unidad | s; px; factor |
| Archivo de origen | `data/provisional_arbol.json`, línea 183 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-PLA-M07-N09, sin definición de «juntas». Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Minas «juntas» = estallan en «seg» s y a menos de «px» px; la espora amplia tiene el radio de la mina × «amplia».»

**Qué hace en el juego.** Juntas = en 0,5 s y a ≤150 px; espora × 2 radio. Se aplica al detonar minas. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:745`: `## Notable Espora de ruptura (INC-07 PROVISIONAL «minas_juntas»): si estallan N minas juntas (en «seg» s y a menos`
- `scripts/partida/perks_heroe/morvan.gd:753`: `var c: Dictionary = _prov().minas_juntas`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-PLA-M07-N09` Notable: Espora de ruptura: «Al detonar 3 minas juntas, la tercera libera una espora amplia al 25 %.» (Biblia l. 1977; con motor)

Armas afectadas: `wpn_minas` (Minas Rúnicas).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): seg/px mayores: más detonaciones cuentan como «juntas» (el nodo se activa casi siempre); amplia mayor: espora más grande.
- A la baja (o con la regla actual): Menores: hace falta detonar casi a la vez y en el mismo sitio.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de detonaciones.

<a id="nube-protectora"></a>
#### 46. `nube_protectora`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 90.0, "dur_s": 3.0, "slow": 0.3, "cd_s": 1.0} |
| Unidad | px; s; fracción; s |
| Archivo de origen | `data/provisional_arbol.json`, línea 189 |
| Clasificación (auditoría) | potencialmente desbalanceado |
| Revisión del 19-12-2026 | clase a: MOR-PLA-M08-N09, sin cifras. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Antídoto inverso: la curación que sobra crea junto al héroe una nube sin daño que ralentiza («slow») a los que entran; como mucho una cada «cd_s» s.»

**Qué hace en el juego.** Nube 90 px, 3 s, −30 %, CD 1 s. Se aplica al curar de más. Límite: 1 por segundo.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:816`: `## Clave Antídoto inverso (INC-07 PROVISIONAL «nube_protectora»): la curación que sobra crea una nube junto al héroe`
- `scripts/partida/perks_heroe/morvan.gd:820`: `var c: Dictionary = _prov().nube_protectora`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-PLA-M08-N09` Clave: Antídoto inverso: «NODO CLAVE. CLAVE Plaga: exceso de curación se convierte en nube protectora que ralentiza enemigos que entran; no daña al héroe.» (Biblia l. 1987; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): radio/dur_s/slow mayores o cd_s menor: con mucha curación la nube puede estar activa casi siempre (riesgo señalado en la auditoría).
- A la baja (o con la regla actual): Valores menores: nube rara y débil.
- Riesgo anotado en la auditoría: Con mucha curación puede haber nube casi permanente.
- Cómo probarlo: Medir tiempo con nube activa.

<a id="reina"></a>
#### 47. `reina`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"radio_px": 160.0, "pct": 1.0} |
| Unidad | px; fracción |
| Archivo de origen | `data/provisional_arbol.json`, línea 196 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: MOR-PLA-M12-N09 (nube de 2 s, daño repartido), sin radio. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Reina de la infección: la Eclosión de Nanitos (detonar las marcas) deja la nube grande donde estaba el más marcado; daño total por tick = daño de Nanitos × «pct», repartido entre los de dentro.»

**Qué hace en el juego.** Nube 160 px; daño total = daño de Nanitos × 1,0, repartido. Se aplica al detonar marcas. Límite: 1 cada 30 s (Biblia).

**Dónde se lee.**

- `scripts/armas/patrones/graviton.gd:164`: `## nunca la reina (el primer dron con «reina») ni la única invocación.`
- `scripts/partida/perks_heroe/morvan.gd:764`: `## Firma Reina de la infección (INC-07 PROVISIONAL «reina»): una vez cada N s, la Eclosión de Nanitos (detonar las`
- `scripts/partida/perks_heroe/morvan.gd:773`: `var c: Dictionary = _prov().reina`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-PLA-M12-N09` Firma: Reina de la infección: «NODO FIRMA, máximo una firma elegida entre las tres zonas del héroe. FIRMA Plaga: una vez cada 30 s, detonar todas las marcas de un área genera una nube grande de 2 s; el daño total se reparte entre objetivos.» (Biblia l. 2027; con motor)

Armas afectadas: `wpn_nanos` (Inyector de Nanitos).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): radio_px mayor: el daño total se reparte entre más enemigos (menos por enemigo). pct mayor: más daño total.
- A la baja (o con la regla actual): Menores: nube muy concentrada.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de reparto.

<a id="escudo-curacion"></a>
#### 48. `escudo_curacion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"tope_pct": 0.2} |
| Unidad | fracción de vida |
| Archivo de origen | `data/provisional_arbol.json`, línea 201 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase d: Savia Eterna: «El exceso de curación se convierte en escudo hasta 20 % de vida máxima» (el único tope de escudo por curación que da la Biblia). Cambio: «tope_pct» 0,10 → 0,20. |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Escudo por curación: cada curación da el % del nodo de lo curado como escudo, hasta «tope_pct» de la vida máxima. «tope_pct»: Biblia (Savia Eterna, el único tope de escudo por curación que da: «hasta 20 % de vida máxima»).»

**Qué hace en el juego.** Escudo = % de lo curado, hasta 20 % (Savia Eterna). Se aplica al curar. Límite: 20 % de vida.

**Dónde se lee.**

- `scripts/partida/perks_heroe/morvan.gd:804`: `# Maestría Recuperación cruel (INC-07 PROVISIONAL «escudo_curacion»): cada curación da un % de lo curado como escudo.`
- `scripts/partida/perks_heroe/morvan.gd:806`: `p.jug.escudo = minf(p.jug.escudo + x * float(k.pct), maxf(p.jug.escudo, p.jug.hoja.v("max_hp") * float(_prov().escudo_curacion.tope_pct)))`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `MOR-SAC-M10-N06` Maestría: Recuperación cruel: «+3 % escudo por curación» (Biblia l. 2127; con motor)

**Biblia relacionada.** l. 571: «Efecto de la evolución: El exceso de curación se convierte en escudo hasta 20 % de vida máxima; el escudo se degrada 2 % por segundo fuera de combate.» Además, las líneas de los nodos de la lista.

**Si se cambia.**

- Al alza (o con la regla alternativa): tope_pct = 20 % es cifra de la Biblia (Savia Eterna, l. 571). Subirlo hace al héroe mucho más resistente con curación alta.
- A la baja (o con la regla actual): Bajarlo contradice la Biblia. Nota: data/pasivas.json dice «hasta el 30 %» en la descripción de Savia Eterna.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba revision_provisional.gd.

<a id="perseguido"></a>
#### 49. `perseguido`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"angulo": 45.0} |
| Unidad | grados |
| Archivo de origen | `data/provisional_arbol.json`, línea 205 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-HOS-M12-N06, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Enemigo perseguido = Sylva se mueve hacia él (a menos de «angulo» grados de su dirección de movimiento).»

**Qué hace en el juego.** Sylva va hacia él a <45°. Se aplica al impacto. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:170`: `# Maestría Hostigadora suprema (INC-07 PROVISIONAL «perseguido»): Sylva se mueve hacia él.`
- `scripts/partida/perks_heroe/sylva.gd:173`: `if mv.length() >= 0.1 and absf(rad_to_deg(mv.angle_to(e.position - p.jug.position))) <= float(Datos.t.provisional_arbol.perseguido.angulo): m *= 1.0 + float(k.p`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-HOS-M12-N06` Maestría: Hostigadora suprema: «+4 % daño a enemigos perseguidos» (Biblia l. 1655; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Ángulo mayor: casi cualquier enemigo hacia el que se mueve Sylva cuenta como «perseguido».
- A la baja (o con la regla actual): Menor: hay que ir recto hacia él.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de condición.

<a id="retroceso-tajo"></a>
#### 50. `retroceso_tajo`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"seg": 1.0} |
| Unidad | s |
| Archivo de origen | `data/provisional_arbol.json`, línea 209 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-HOS-M04-N08 (+10 % radio), sin ventana. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Tiro de cobertura con Tajo: tras el retroceso de la Escopeta, el siguiente Tajo en «seg» s tiene +10 % de radio.»

**Qué hace en el juego.** Tajo en 1 s tras el retroceso, +10 % radio. Se aplica tras disparar la Escopeta. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:801`: `# Sinergia (con Tajo; INC-07 PROVISIONAL «retroceso_tajo»): el siguiente Tajo en «seg» s tiene +N % radio.`
- `scripts/partida/perks_heroe/sylva.gd:804`: `if t: t.set_meta("radio_extra", [float(c.pct), p.tiempo + float(Datos.t.provisional_arbol.retroceso_tajo.seg)])`

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-HOS-M04-N05` Técnica: Tiro de cobertura: «+4 % retroceso de arma» (Biblia l. 1574; con motor)
- `SYL-HOS-M04-N07` Mutación: Escopeta Criogénica / Tiro de cobertura: «Al disparar, la escopeta empuja también a Sylva 40 px hacia atrás sin daño.» (Biblia l. 1576; con motor)
- `SYL-HOS-M04-N08` Sinergia: Tiro de cobertura: «Si tienes Tajo, el retroceso permite ataque melee con +10 % radio.» (Biblia l. 1577; con motor)

Armas afectadas: `wpn_tajo` (Tajo Amplio), `wpn_crio` (Escopeta Criogénica).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Ventana mayor: es fácil encadenar Escopeta → Tajo con +10 % de radio.
- A la baja (o con la regla actual): Menor: hace falta encadenar casi al instante.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de ventana.

<a id="tajo-impulso"></a>
#### 51. `tajo_impulso`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"px": 40.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 213 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-HOS-M07-N08 («impulso corto»), sin cifra. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Giro de evasión con Lanza de Carga: cada Tajo lleva a Sylva «px» px hacia el enemigo más cercano (o hacia donde mira).»

**Qué hace en el juego.** Cada Tajo lleva a Sylva 40 px. Se aplica al Tajo. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:1003`: `## Sinergia Giro de evasión (con Lanza de Carga; INC-07 PROVISIONAL «tajo_impulso»): cada Tajo encadena un impulso`
- `scripts/partida/perks_heroe/sylva.gd:1009`: `p.jug.position = p.mundo.tope(o, o + dir * float(Datos.t.provisional_arbol.tajo_impulso.px))`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-HOS-M07-N08` Sinergia: Giro de evasión: «Si tienes Lanza de Carga, el tajo encadena a un impulso corto.» (Biblia l. 1607; con motor)

Armas afectadas: `wpn_tajo` (Tajo Amplio), `wpn_lanza` (Lanza de Carga).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): px mayor: cada Tajo mete más a Sylva entre los enemigos (más riesgo).
- A la baja (o con la regla actual): Menor: el impulso apenas se nota.
- Riesgo anotado en la auditoría: Puede meter a Sylva en peligro.
- Cómo probarlo: Prueba de desplazamiento.

<a id="saeta-orbe"></a>
#### 52. `saeta_orbe`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"seg": 0.5} |
| Unidad | s |
| Archivo de origen | `data/provisional_arbol.json`, línea 217 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-HOS-M10-N08, sin cifra. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Ráfaga dispersa con Orbes: cada saeta lateral acelera los orbes (la aceleración de su ataque) «seg» s.»

**Qué hace en el juego.** Saeta lateral acelera los orbes 0,5 s. Se aplica al disparo lateral. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:788`: `# Sinergia (con Orbes; INC-07 PROVISIONAL «saeta_orbe»): la saeta lateral acelera los orbes (la aceleración`
- `scripts/partida/perks_heroe/sylva.gd:792`: `ob.patron.set("acel", maxf(float(ob.patron.get("acel")), float(Datos.t.provisional_arbol.saeta_orbe.seg)))`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-HOS-M10-N08` Sinergia: Ráfaga dispersa: «Si tienes Orbes, saeta lateral acelera orbe cercano.» (Biblia l. 1637; con motor)

Armas afectadas: `wpn_orbes` (Orbes de Brasa).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): seg mayor: los orbes van acelerados casi siempre.
- A la baja (o con la regla actual): Menor: aceleración muy corta.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de aceleración.

<a id="disco-rayo"></a>
#### 53. `disco_rayo`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | {"px": 40.0} |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 221 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: SYL-PRE-M07-N08 (25 %), sin distancia. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Calibre pesado: el disco en vuelo a menos de «px» px de la línea del tiro de la Lanza de Fotones lo refleja (uno por tiro) hacia el enemigo más cercano.»

**Qué hace en el juego.** Disco a ≤40 px de la línea refleja el tiro. Se aplica al disparar la Lanza. Límite: uno por tiro.

**Dónde se lee.**

- `scripts/partida/perks_heroe/sylva.gd:1011`: `## Sinergia Calibre pesado (con Lanza de Fotones; INC-07 PROVISIONAL «disco_rayo»): el disco en vuelo que cruza el tiro`
- `scripts/partida/perks_heroe/sylva.gd:1020`: `if Geometry2D.get_closest_point_to_segment(x.pos, o, fin).distance_to(x.pos) > float(Datos.t.provisional_arbol.disco_rayo.px): continue`

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `SYL-PRE-M07-N08` Sinergia: Calibre pesado: «Si tienes Lanza Fotones, el disco puede reflejar un rayo a 25 %.» (Biblia l. 1484; con motor)

Armas afectadas: `wpn_foton` (Lanza de Fotones).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): px mayor: el disco refleja el tiro de la Lanza aunque esté lejos de la línea.
- A la baja (o con la regla actual): Menor: hay que alinear casi exactamente.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de reflejo.

<a id="implosion-vortice"></a>
#### 54. `implosion_vortice`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 225 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M12-N07/N08 (45 %): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Matriz de fusión (IGN-FUS-M12): el último golpe de otra arma sobre un enemigo dentro del vórtice le da su elemento; al acabar o colapsar implosiona en su radio con ese elemento. Con Meteoros, el meteorito lo deja en fuego y ya no cambia.»

**Qué hace en el juego.** Último elemento sobre el vórtice; implosión al 45 % (Biblia). Se aplica al acabar el vórtice. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: ignar.py.

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M12-N07` Mutación: Vórtice / Matriz de fusión: «Vórtice convierte el elemento del último ataque que lo tocó en una implosión de ese tipo al 45 %.» (Biblia l. 1410; con motor)
- `IGN-FUS-M12-N08` Sinergia: Matriz de fusión: «Si tienes Meteoros, el último impacto del cráter cambia la implosión a fuego.» (Biblia l. 1411; con motor)

Armas afectadas: `wpn_meteoro` (Lluvia de Meteoros).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con la cifra de la Biblia (45 %).
- A la baja (o con la regla actual): Cambiar qué elemento cuenta («el último golpe») cambia la sinergia con Meteoros (IGN-FUS-M12-N08).
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de elemento.

<a id="absorcion-ancla"></a>
#### 55. `absorcion_ancla`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 228 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M03-N07/N09 (50 %; sin daño al héroe): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Fusión de campo (IGN-FUS-M03): cada pozo absorbe el primer proyectil propio de otra arma que entra en él y suelta un pulso en su radio; el pulso nunca daña al héroe.»

**Qué hace en el juego.** El pozo absorbe el primer proyectil propio; pulso al 50 % (Biblia). Se aplica al entrar el proyectil. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/graviton.gd:67`: `## Árbol de Ignar (Fusión de campo, PROVISIONAL INC-07 «absorcion_ancla»): cada pozo absorbe el primer proyectil`
- Cifra o regla fuera del JSON: graviton.gd.

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M03-N07` Mutación: Proyector de Singularidades / Fusión de campo: «El ancla absorbe un proyectil propio y lo convierte en pulso de retorno al 50 % daño.» (Biblia l. 1320; con motor)
- `IGN-FUS-M03-N09` Notable: Fusión de campo: «El primer proyectil absorbido cada 4 s no causa daño al héroe.» (Biblia l. 1322; con motor)

Armas afectadas: `wpn_graviton` (Proyector de Singularidades).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con la cifra de la Biblia (50 %).
- A la baja (o con la regla actual): Absorber más de un proyectil por pozo multiplicaría el daño.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de pulso.

<a id="triangulo"></a>
#### 56. `triangulo`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | px |
| Archivo de origen | `data/provisional_arbol.json`, línea 231 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: IGN-FUS-M09-N07 (40 %), sin tamaño. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Circuito de drones (IGN-FUS-M09): sin objetivo, los drones forman un triángulo de 60 px (DEFECTO TÉCNICO) alrededor del héroe; pasar energía = el siguiente golpe del siguiente dron gana el % del nodo.»

**Qué hace en el juego.** Triángulo de 60 px; +40 % (Biblia). Se aplica sin objetivo. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/enjambre.gd:65`: `# Árbol de Ignar (Circuito de drones, PROVISIONAL INC-07 «triangulo»): sin objetivo, los drones forman un triángulo`
- Cifra o regla fuera del JSON: enjambre.gd (60 px).

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-FUS-M09-N07` Mutación: Enjambre / Circuito de drones: «Los drones se ordenan en triángulo; cada tercer golpe pasa energía al siguiente drone al 40 %.» (Biblia l. 1380; con motor)

Armas afectadas: `wpn_enjambre` (Enjambre).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Cifra (60 px) solo en scripts/armas/patrones/enjambre.gd. Mayor: formación más abierta.
- A la baja (o con la regla actual): Menor: drones casi juntos.
- Riesgo anotado en la auditoría: Cifra solo en código.
- Cómo probarlo: Prueba de formación.

<a id="linea-minas"></a>
#### 57. `linea_minas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla; px |
| Archivo de origen | `data/provisional_arbol.json`, línea 234 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: IGN-ART-M04-N07/N08: coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Cargas enlazadas (IGN-ART-M04): la primera mina de cada colocación se enlaza con la mina más cercana que ya estaba; un enemigo que toca la línea detona las dos (ya armadas). Con Vórtice, los enemigos dentro de él no la activan.»

**Qué hace en el juego.** Primera mina enlaza con la más cercana; línea de 18 px. Se aplica al colocar. Límite: —.

**Dónde se lee.**

- `scripts/armas/patrones/mina.gd:21`: `# Árbol de Ignar (Cargas enlazadas, PROVISIONAL INC-07 «linea_minas»): la primera mina de cada colocación se`
- Cifra o regla fuera del JSON: mina.gd (18 px).

**Nodos que la usan** (2). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M04-N07` Mutación: Minas Rúnicas / Cargas enlazadas: «La primera mina de cada colocación conecta a la segunda más cercana por una línea detonable.» (Biblia l. 1207; con motor)
- `IGN-ART-M04-N08` Sinergia: Cargas enlazadas: «Si tienes Vórtice, la línea puede pasar por el vórtice sin activar la mina.» (Biblia l. 1208; con motor)

Armas afectadas: `wpn_minas` (Minas Rúnicas), `wpn_vortice` (Vórtice).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Ancho de línea (18 px) solo en scripts/armas/patrones/mina.gd. Mayor: la línea se activa con más facilidad.
- A la baja (o con la regla actual): Menor: los enemigos la cruzan sin activarla.
- Riesgo anotado en la auditoría: Cifra solo en código.
- Cómo probarlo: Prueba de línea.

<a id="marca-clavadas"></a>
#### 58. `marca_clavadas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 237 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-ART-M10-N09 (2 s): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Cortina de metralla (IGN-ART-M10-N09): «marcar» = Marca de Caza.»

**Qué hace en el juego.** «marcar» = Marca de Caza 2 s (Biblia). Se aplica al clavarse. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: ignar.py.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-ART-M10-N09` Notable: Cortina de metralla: «Las clavadas marcan enemigos durante 2 s, no bloquean navegación.» (Biblia l. 1269; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con la cifra de la Biblia (2 s).
- A la baja (o con la regla actual): —
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de marca.

<a id="combustion-quimica"></a>
#### 59. `combustion_quimica`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 240 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: IGN-INC-M09-N09 (50 %, cada 5 s): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Oxígeno robado (IGN-INC-M09-N09): el 50 % es del golpe que alterna fuego y veneno; el CD es por enemigo.»

**Qué hace en el juego.** 50 % del golpe que alterna, cada 5 s por enemigo (Biblia). Se aplica al alternar fuego/veneno. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: ignar.py.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-INC-M09-N09` Notable: Oxígeno robado: «Alternar fuego/veneno en un mismo objetivo activa combustión química al 50 % una vez cada 5 s.» (Biblia l. 1136; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con las cifras de la Biblia (50 %, cada 5 s).
- A la baja (o con la regla actual): —
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de combustión.

<a id="escoltas"></a>
#### 60. `escoltas`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 243 |
| Clasificación (auditoría) | duplicado |
| Revisión del 19-12-2026 | clase a: IGN-INC-M08-N09, sin definición; usa el radio de «escolta» (sin conflicto). Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Escoltas de un élite (IGN-INC-M08-N09) = normales a menos de escolta.radio px de él.»

**Qué hace en el juego.** Normales a ≤ escolta.radio (200 px) del élite. Se aplica al explotar quemaduras. Límite: —.

**Dónde se lee.**

- `scripts/partida/perks_heroe/ignar.gd:482`: `# Clave Llamarada orbital (PROVISIONAL INC-07 «escoltas»): explotar las quemaduras de un élite aplica el k2.pct`
- Cifra o regla fuera del JSON: ignar.gd (escolta.radio).

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `IGN-INC-M08-N09` Clave: Llamarada orbital: «NODO CLAVE. CLAVE Incineración: explotar quemaduras en un élite aplica 20 % daño de quemadura a sus escoltas.» (Biblia l. 1126; con motor)

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Reutiliza escolta.radio (200 px). Subirlo hace «escolta» a más enemigos alrededor del élite.
- A la baja (o con la regla actual): Bajarlo: casi ningún normal cuenta como escolta.
- Riesgo anotado en la auditoría: Reutiliza un radio de otro sistema.
- Cómo probarlo: Prueba de escoltas.

<a id="barrera-totem"></a>
#### 61. `barrera_totem`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 246 |
| Clasificación (auditoría) | potencialmente desbalanceado |
| Revisión del 19-12-2026 | clase a: KAE-VAN-M04-N07 (160 px, −15 %): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Formación cerrada (KAE-VAN-M04): escudo semicircular hacia el héroe en cada tótem; para balas enemigas, sin vida, dura lo que el tótem.»

**Qué hace en el juego.** Escudo semicircular de 160 px (Biblia) para balas. Se aplica mientras dura el tótem. Límite: sin vida.

**Dónde se lee.**

- `scripts/armas/patrones/torreta.gd:93`: `## Árbol de Kaela (Formación cerrada, PROVISIONAL INC-07 «barrera_totem»): cada tótem despliega un escudo semicircular`
- Cifra o regla fuera del JSON: kaela.py, torreta.gd.

**Nodos que la usan** (3). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-VAN-M04-N07` Mutación: Tótem de Tormenta / Formación cerrada: «El Tótem despliega un escudo semicircular hacia el héroe; su daño baja 15 %, pero protege una zona de 160 px.» (Biblia l. 715; con motor)
- `KAE-VAN-M04-N08` Sinergia: Formación cerrada: «Si tienes Carabina de Pulsos, disparar a través de la barrera añade 1 perforación cada 8 pulsos.» (Biblia l. 716; con motor)
- `KAE-VAN-M04-N09` Clave: Formación cerrada: «NODO CLAVE. CLAVE Vanguardia: los aliados/NPC dentro de la barrera reciben 15 % menos daño.» (Biblia l. 717; con motor)

Armas afectadas: `wpn_totem` (Tótem de Tormenta).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): La barrera no tiene vida: bloquea balas sin límite mientras dura el tótem (riesgo señalado).
- A la baja (o con la regla actual): Darle vida limita el bloqueo; hace falta la cifra (ver KAE-VAN-M04-N06).
- Riesgo anotado en la auditoría: Sin vida: barrera ilimitada.
- Cómo probarlo: Medir balas bloqueadas/min.

<a id="furia"></a>
#### 62. `furia`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 249 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: KAE-COL-M07-N07 (70 %): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Furia controlada (KAE-COL-M07-N07): pulso cargado de la Carabina (×2) al % del nodo; la cuenta empieza en cada golpe cuerpo a cuerpo.»

**Qué hace en el juego.** Pulso cargado (×2) al 70 % (Biblia). Se aplica tras golpe melee. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: pulsar.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-COL-M07-N07` Mutación: Carabina de Pulsos / Furia controlada: «Cada 5 pulsos disparados después de un golpe melee añade un pulso cargado al 70 %; el calor también sube.» (Biblia l. 868; con motor)

Armas afectadas: `wpn_pulsar` (Carabina de Pulsos).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla con la cifra de la Biblia (70 %).
- A la baja (o con la regla actual): —
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de pulso.

<a id="colapso-anillos"></a>
#### 63. `colapso_anillos`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla; px |
| Archivo de origen | `data/provisional_arbol.json`, línea 252 |
| Clasificación (auditoría) | sin uso |
| Revisión del 19-12-2026 | clase a: KAE-DEM-M12-N07 («no se suman fuerzas opuestas»): coincide. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Zona arrasada (KAE-DEM-M12-N07): a cada enemigo solo le toca una fuerza; gana la del centro.»

**Qué hace en el juego.** Centro 50 % del radio; anillo hasta 150 %, empuje 120 px. Se aplica al Colapso. Límite: una fuerza por enemigo.

**Dónde se lee.**

- `scripts/armas/patrones/graviton.gd:79`: `## Árbol de Kaela (Zona arrasada, PROVISIONAL INC-07 «colapso_anillos»): el Colapso atrae a los del centro (hasta`
- Cifra o regla fuera del JSON: graviton.gd.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `KAE-DEM-M12-N07` Mutación: Proyector de Singularidades / Zona arrasada: «Colapso crea un anillo exterior que empuja y un centro que atrae; no se suman fuerzas opuestas sobre el mismo objetivo.» (Biblia l. 1041; con motor)

Armas afectadas: `wpn_graviton` (Proyector de Singularidades).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Empuje (120 px) y anillos (50 %/150 %) solo en scripts/armas/patrones/graviton.gd. Más empuje: el anillo exterior despeja más.
- A la baja (o con la regla actual): Menos: el anillo casi no separa.
- Riesgo anotado en la auditoría: Cifras solo en código.
- Cómo probarlo: Prueba de fuerzas.

<a id="velocidad-proteccion"></a>
#### 64. `velocidad_proteccion`

| Campo | Dato |
|---|---|
| Etiqueta | PENDIENTE DE DISEÑO |
| Valor actual | (solo regla, sin cifra en el JSON) |
| Unidad | regla |
| Archivo de origen | `data/provisional_arbol.json`, línea 255 |
| Clasificación (auditoría) | coherente |
| Revisión del 19-12-2026 | clase a: VES-EGI-M11-N06, sin definición. Cambio: — |
| Versión jugable (ae023dd) | no (se añadió después) |

- `_regla`: «Protección de colmena (VES-EGI-M11-N06): velocidad de los drones que escoltan a un compañero.»

**Qué hace en el juego.** = velocidad de los drones escolta. Se aplica en escolta. Límite: —.

**Dónde se lee.**

- Ningún script lee la clave por su nombre.
- Cifra o regla fuera del JSON: vesna.py.

**Nodos que la usan** (1). La lista sale de los comentarios PROVISIONAL de los generadores, del `perk` o `wmod` de `data/arboles.json` y de las tablas de `INCIDENCIAS_BIBLIA.md`:

- `VES-EGI-M11-N06` Maestría: Protección de colmena: «+3 % velocidad de protección» (Biblia l. 2260; con motor)

Armas afectadas: `wpn_enjambre` (Enjambre).

**Biblia relacionada.** Las líneas de los nodos de la lista. La Biblia no tiene ninguna línea propia sobre esta regla.

**Si se cambia.**

- Al alza (o con la regla alternativa): Regla sin cifra: = velocidad de los drones escolta.
- A la baja (o con la regla actual): Otra lectura cambia VES-EGI-M11-N06.
- Riesgo anotado en la auditoría: Bajo.
- Cómo probarlo: Prueba de velocidad.

### Anexo A. Los 30 valores que la Biblia marca como propuestos o iniciales

Fuente: `docs/auditoria_prompt01/AUDITORIA_94_VALORES.md`, parte A, donde está cada fila con su riesgo y su método de prueba. Además, la Biblia dice en general que todas sus cifras son V1.0 sujetas a simulación (l. 23, 53 y 2918), pero eso no es una lista de valores.

| # | Valor (sección, línea de la Biblia) | Valor de la Biblia | Valor actual en el proyecto | Clasificación |
|---|---|---|---|---|
| B01 | §12.1 Curva de XP de maestría (l. 2731) | XP_siguiente(L) = redondear(80 + 5·L + 0,45·L²), L 1–99; total ≈178.000 | la misma fórmula | coherente |
| B02 | §12.5 Probabilidad crítica (l. 2761) | 60 % | max 1,0 | contradicho por otra tabla |
| B03 | §12.5 Multiplicador crítico (l. 2762) | ×4,0 | max 10 (bono) | contradicho por otra tabla |
| B04 | §12.5 Reducción de daño total (l. 2763) | 65 % | min −0,6 (solo esa estadística); resistencias hasta 0,9 | contradicho por otra tabla |
| B05 | §12.5 Esquiva (l. 2764) | 30 % | max 0,4 | contradicho por otra tabla |
| B06 | §12.5 Reducción de recarga de habilidad (l. 2765) | 50 % | max 0,6 | contradicho por otra tabla |
| B07 | §12.5 Velocidad de ataque efectiva (l. 2766) | +150 %; CD mínimo 0,08 s | max 5,0; hit_interval mínimo 0,08 s | contradicho por otra tabla |
| B08 | §12.5 Resistencia elemental (l. 2767) | 75 %; vulnerabilidad hasta −50 % | max 0,9; min −1,0 | contradicho por otra tabla |
| B09 | §12.5 Daño global aditivo (l. 2768) | +300 % | max 10 | contradicho por otra tabla |
| B10 | §12.5 Área (l. 2769) | +100 % nominal | max 1,5 | contradicho por otra tabla |
| B11 | §12.4 Enemigo básico (l. 2751) | TTK 0,4–1,2 s | no medido | sin uso |
| B12 | §12.4 Corredor (l. 2752) | TTK 0,25–0,9 s | no medido | sin uso |
| B13 | §12.4 Bruto (l. 2753) | TTK 2,5–5 s | no medido | sin uso |
| B14 | §12.4 Élite (l. 2754) | 6–14 s en dificultad III | no medido | sin uso |
| B15 | §12.4 Comandante (l. 2755) | 35–65 s en dificultad III | no medido | sin uso |
| B16 | §12.4 Jefe final (l. 2756) | 90–150 s en dificultad III | no medido | sin uso |
| B17 | §12.4 Daño enemigo normal (l. 2757) | 8–13 % de vida por error | no medido | sin uso |
| B18 | §12.4 Golpe pesado/jefe (l. 2758) | 20–30 % de vida | no medido | sin uso |
| B19 | §8.2 Ritmo temporal propuesto: Inserción (l. 2589) | 0–10 % | — | sin uso |
| B20 | §8.2 Ritmo temporal propuesto: Exploración 1 (l. 2590) | 10–30 % | — | sin uso |
| B21 | §8.2 Ritmo temporal propuesto: Objetivo principal (l. 2591) | 30–50 % | — | sin uso |
| B22 | §8.2 Ritmo temporal propuesto: Complicación (l. 2592) | 50–65 % | — | sin uso |
| B23 | §8.2 Ritmo temporal propuesto: Comandante (l. 2593) | 65–75 % | — | sin uso |
| B24 | §8.2 Ritmo temporal propuesto: Jefe final (l. 2594) | 75–92 % | — | sin uso |
| B25 | §8.2 Ritmo temporal propuesto: Extracción (l. 2595) | 92–100 % | — | sin uso |
| B26 | §10.1 Composición inicial: Cuerpo a cuerpo / perseguidores (l. 2620) | 65–75 % | — | sin uso |
| B27 | §10.1 Composición inicial: Tiradores / proyectiles (l. 2621) | 15–20 % | — | sin uso |
| B28 | §10.1 Composición inicial: Brutos / escudos / cargadores (l. 2622) | 5–8 % | — | sin uso |
| B29 | §10.1 Composición inicial: Soporte / sanadores / invocadores (l. 2623) | 2–5 % | — | sin uso |
| B30 | §10.1 Composición inicial: Élite (l. 2624) | 0–2 activos por grupo grande | — | sin uso |

### Anexo B. Los 9 topes de §12.5 que no se aplican

La Biblia propone estos topes como «objetivos V1.0» (l. 2759–2770) y pide que, antes de aplicarlos, se entregue un informe de impacto y no se recorten nodos en silencio (l. 2770). Ninguno se aplica. Los límites reales del juego están en `data/estadisticas.json`:

| Tope (Biblia) | Línea | Valor de la Biblia | Estadística | Límite actual (`data/estadisticas.json`) |
|---|---|---|---|---|
| Probabilidad crítica | 2761 | 60 % | `crit_chance` (línea 5) | max 1 (100 %) |
| Multiplicador crítico | 2762 | ×4,0 | `crit_mult_bonus` (línea 6) | max 10 (bono) |
| Reducción de daño total | 2763 | 65 % | `dmg_taken_pct` (línea 39) | min −0,6 solo para esa estadística; no hay tope combinado |
| Esquiva | 2764 | 30 % | `dodge` (línea 36) | max 0,4 |
| Reducción de recarga de habilidad | 2765 | 50 % | `skill_cdr` (línea 40) | max 0,6 |
| Velocidad de ataque efectiva | 2766 | +150 %; CD mínimo 0,08 s | `attack_speed_pct` (línea 4) | max 5 (+500 %); el mínimo de 0,08 s solo existe para `hit_interval` (`scripts/armas/arma.gd:86`) |
| Resistencia elemental | 2767 | 75 %; vulnerabilidad hasta −50 % | `resist_fire` (línea 9) | max 0,9; min −1 (igual en las otras resistencias elementales; `resist_proyectil`, línea 62, tiene max 0,75 y min 0) |
| Daño global aditivo | 2768 | +300 % | `damage_pct` (línea 3) | max 10 (+1000 %) |
| Área | 2769 | +100 % nominal | `area_pct` (línea 18) | max 1,5 (+150 %); además existe `area_tope` (`scripts/armas/arma.gd:66`) |

---

<a id="parte-5"></a>

# Parte 5 · Equilibrio en dificultad VI

*(archivo original: `BALANCE_DIFICULTAD_VI.md`)*

## Balance en dificultad VI (Pesadilla): resultados completos para el diseñador

Fecha: 19-12-2026. Rama `disenador-a` (desde `desarrollo` adc1171).

Este documento es **solo análisis**: no se ha cambiado código ni datos del juego. Las sugerencias del final no están aplicadas.

### Fuentes de los datos

- **Partidas.** `docs/auditoria_prompt01/datos_balance/medidas_perfiles_III_V_VI.jsonl`: una medida JSON por línea. Las 24 de dificultad VI se citan por su clave y su número de línea. Las produjo `tests/medir_equilibrio.tscn` en la ronda anterior (entregable E, `docs/auditoria_prompt01/BALANCE_DIFICULTAD_V_VI.md`).
- **Repetición de diagnóstico.** `docs/para_disenador/datos/diag_vi.jsonl`: las mismas 24 partidas, repetidas con la misma semilla y el mismo perfil para registrar lo que la medida original no guardaba:
  - cada golpe de los últimos 60 s con su elemento o fuente;
  - el enemigo que tocó al héroe;
  - los jefes vivos y los enemigos cercanos;
  - la sala y el sector;
  - una línea por minuto con la amenaza, los enemigos vivos, el DPS y la vida.

  **Las 24 reproducen exactamente el resultado y el minuto final de la medida original** (columna «¿Reproduce?»): el juego es determinista con la semilla.
  - El script usado está copiado en `docs/para_disenador/datos/causa_muerte.gd.txt`. Lleva la extensión .txt para que Godot no lo importe; no forma parte del proyecto.
- **Datos del juego citados:**

  | Archivo:línea | Contenido |
  |---|---|
  | `data/campana.json:4` | `tope_vivos` 160 |
  | `data/campana.json:6` | `amenaza_por_sector` {1: 3,5; 2: 10; 3: 14} |
  | `data/campana.json:10` | `sector_minuto` {2: 8, 3: 16}; `dano_enemigos` 0,65; `vida_por_amenaza` 0,08; `amenaza_por_planeta` 0,45; `asedio` |
  | `data/campana.json:30` | dificultad V |
  | `data/campana.json:32` | dificultad VI: `hp` 2,4, `dano` 1,25, `vel` 1,05, `aparicion` 1,6 y rasgos |
  | `data/enemigos.json:6` | `base_elite`: `hp` 1.200, `dano` 23, `ritmo` 1,4 |
  | `data/reglas.json:5` | `armor_k` 50 |
  | `data/reglas.json:28` | `damage_growth_per_min` 0,15 |
  | `data/reglas.json:30` | `director_prov`: `gracia_seg` 120 |

- **Código citado:**

  | Archivo:línea | Qué hace |
  |---|---|
  | `scripts/enemigos/gestor_enemigos.gd:32` | daño de un enemigo de campaña |
  | `scripts/enemigos/gestor_enemigos.gd:111-123` | afijos de élite |
  | `scripts/nucleo/calculo.gd:18` | armadura |
  | `scripts/nucleo/calculo.gd:43` | `dano_por_tiempo` |
  | `scripts/partida/modificadores.gd:7` | aplica la dificultad de campaña |
  | `scripts/campana/expedicion.gd:82-86` | amenaza por sala |

### Resumen

**Hechos medidos:**
1. **Resultados:** 1 victoria de 24 (#12, Kaela defensiva, Vharos, semilla 11); 1 partida llega al límite de 25 min con el jefe final vivo (#11, la misma construcción con la semilla 7); **22 muertes**.
2. **Las muertes llegan justo después de abrirse un sector:**
   - 14 de las 22 entre los minutos 8,26 y 11,05: el sector 2 se abre en el minuto 8.
   - 6 entre los minutos 16,37 y 18,62: el sector 3 se abre en el 16.
   - Las otras dos, en los minutos 3,59 (#21) y 20,42 (#16).
   - Entre el minuto 3 y el 8 no hay enemigos vivos (mediana 0 en la línea temporal): el héroe limpia el sector 1 en unos 2–3 minutos y espera.
   - Al abrirse el sector 2, la amenaza de las salas nuevas pasa de ~4,9 a ~10 y llegan los enemigos de golpe.
3. **La causa principal es el golpe de contacto de los élites.**
   - En 14 de las 22 muertes, el contacto de un élite es la mayor fuente de daño de los últimos 10 s (empatada en #4).
   - Mediana del golpe de contacto de élite en la VI, en % de la vida máxima (medida original):

     | Perfil | Mediana | Máximo |
     |---|---|---|
     | defensivo | 11,6 % | 17,7 % |
     | objetivo único | 25,4 % | 50,0 % |
     | antihordas | 18,3 % | 43,3 % |
     | control | 22,6 % | 46,4 % |
     | invocaciones | 28,5 % | 34,4 % |
     | híbrido | 23,6 % | 29,2 % |

   - Otras causas:
     - **Jefes:** comandante o jefe final como única fuente (#6, #7, #16);
     - **daño elemental a distancia:** fuego o hielo de más del 75 % en 10 s (#8, #17, #24).
4. **La construcción defensiva aguanta lo mismo con 2,5 veces la vida:**
   - Vida máxima: mediana de 320, frente a 120–168 en el resto.
   - Armadura: 18,8 frente a 2–8.
   - Regeneración: 1,2/s.
   - Daño recibido: 35,5 % de su vida por minuto, el más bajo, empatado con el híbrido.
   - Es la única construcción que pasa la apertura del sector 2 en sus 4 partidas: su primera muerte llega en el minuto 16,8, ya abierto el sector 3.
   - Aun así solo gana 1 de 4: muere 2 veces en el sector 3 y una vez se queda sin tiempo contra el jefe final (229 s de combate sin acabarlo).
5. **No hay enemigos con vida infinita** ni ataques inevitables en general.
   - Se miden 31 avisos sin tiempo para salir de 3.878 (0,8 %).
   - Un 2 % de los golpes de bala vienen de balas nacidas fuera de la pantalla.
   - Detalle en el entregable E.

**Hipótesis (no medidas directamente; se dice cómo comprobarlas):** están en la sección «Por qué solo ganó una construcción», separadas de los hechos.

### Construcciones probadas

Definidas en `tests/perfiles_equilibrio.json`.
- Solo usan armas automáticas: el piloto no apunta las 6 armas manuales.
- Pasivas existentes y nodos del árbol **con motor** (los que tienen `mods`, `perks` o `wmods`), en la rama de cada perfil.
- Mejoras al máximo y maestría 100.
- El héroe empieza con las 4 armas y 3 pasivas del perfil. El piloto elige el resto de ofertas.

| Perfil | Héroe | Rama | Armas al empezar | Pasivas al empezar |
|---|---|---|---|---|
| defensivo | Kaela | Vanguardia (0) | Tajo Amplio, Égida de Espinas, Onda Sísmica, Aura Gélida | Placa de Hierro, Corazón de Roble, Raíz Sanadora |
| objetivo_unico | Sylva | Precisión (0) | Flecha Certera, Muñeco del Verdugo, Lanza de Carga, Bumerán Lunar | Ojo de Halcón, Colmillo Afilado, Colgante de Furia |
| antihordas | Ignar | Incineración (0) | Saeta Ígnea, Lluvia de Meteoros, Bola de Fuego, Disco Rebotador | Lente de Aumento, Prisma Elemental, Colgante de Furia |
| control | Vesna | Estasis (2) | Chispa Encadenada, Aura Gélida, Vórtice, Carámbanos | Reloj de Arena, Prisma Elemental, Lente de Aumento |
| invocaciones | Morvan | Enjambre (0) | Espíritu Lobo, Enjambre, Tótem de Tormenta, Sombra Gemela | Reliquia del Pacto, Grimorio del Héroe, Reloj de Arena |
| hibrido | Vesna | Égida (0) | Chispa Encadenada, Orbes de Brasa, Minas Rúnicas, Frasco de Ponzoña | Corazón de Roble, Colgante de Furia, Lente de Aumento |

#### Nodos del árbol por construcción

Son los mismos en las 4 partidas de cada perfil (campo `nodos_lista` del jsonl). Los «inertes» son nodos pendientes (INC-07) que quedan en el camino hacia un nodo con motor: no tienen efecto en el código.

- **defensivo** (65 nodos; sin motor en el camino, inertes: KAE-VAN-M02-N05, KAE-VAN-M05-N08, KAE-VAN-M06-N08, KAE-VAN-M07-N08): KAE-VAN-M01-N01, KAE-VAN-M01-N02, KAE-VAN-M01-N05, KAE-VAN-M01-N07, KAE-VAN-M01-N08, KAE-VAN-M01-N09, KAE-VAN-M01-N10, KAE-VAN-M02-N01, KAE-VAN-M02-N05, KAE-VAN-M02-N07, KAE-VAN-M02-N08, KAE-VAN-M02-N10, KAE-VAN-M03-N01, KAE-VAN-M03-N05, KAE-VAN-M03-N07, KAE-VAN-M03-N08, KAE-VAN-M03-N09, KAE-VAN-M03-N10, KAE-VAN-M04-N01, KAE-VAN-M04-N05, KAE-VAN-M04-N07, KAE-VAN-M04-N08, KAE-VAN-M04-N09, KAE-VAN-M04-N10, KAE-VAN-M05-N01, KAE-VAN-M05-N05, KAE-VAN-M05-N07, KAE-VAN-M05-N08, KAE-VAN-M05-N09, KAE-VAN-M05-N10, KAE-VAN-M06-N01, KAE-VAN-M06-N05, KAE-VAN-M06-N07, KAE-VAN-M06-N08, KAE-VAN-M06-N09, KAE-VAN-M06-N10, KAE-VAN-M07-N01, KAE-VAN-M07-N05, KAE-VAN-M07-N07, KAE-VAN-M07-N08, KAE-VAN-M07-N09, KAE-VAN-M07-N10, KAE-VAN-M08-N01, KAE-VAN-M08-N10, KAE-VAN-M09-N01, KAE-VAN-M09-N05, KAE-VAN-M09-N07, KAE-VAN-M09-N08, KAE-VAN-M09-N09, KAE-VAN-M09-N10, KAE-VAN-M10-N01, KAE-VAN-M10-N05, KAE-VAN-M10-N07, KAE-VAN-M10-N08, KAE-VAN-M10-N09, KAE-VAN-M10-N10, KAE-VAN-M11-N01, KAE-VAN-M11-N05, KAE-VAN-M11-N07, KAE-VAN-M11-N10, KAE-VAN-M12-N01, KAE-VAN-M12-N05, KAE-VAN-M12-N07, KAE-VAN-M12-N08, KAE-VAN-M12-N09
- **objetivo_unico** (63 nodos; sin motor en el camino, inertes: SYL-PRE-M09-N08): SYL-PRE-M01-N01, SYL-PRE-M01-N05, SYL-PRE-M01-N07, SYL-PRE-M01-N08, SYL-PRE-M01-N09, SYL-PRE-M01-N10, SYL-PRE-M02-N01, SYL-PRE-M02-N05, SYL-PRE-M02-N07, SYL-PRE-M02-N08, SYL-PRE-M02-N09, SYL-PRE-M02-N10, SYL-PRE-M03-N01, SYL-PRE-M03-N05, SYL-PRE-M03-N07, SYL-PRE-M03-N08, SYL-PRE-M03-N09, SYL-PRE-M03-N10, SYL-PRE-M04-N01, SYL-PRE-M04-N05, SYL-PRE-M04-N07, SYL-PRE-M04-N08, SYL-PRE-M04-N09, SYL-PRE-M04-N10, SYL-PRE-M05-N01, SYL-PRE-M05-N05, SYL-PRE-M05-N07, SYL-PRE-M05-N08, SYL-PRE-M05-N09, SYL-PRE-M05-N10, SYL-PRE-M06-N01, SYL-PRE-M06-N05, SYL-PRE-M06-N07, SYL-PRE-M06-N08, SYL-PRE-M06-N09, SYL-PRE-M06-N10, SYL-PRE-M07-N01, SYL-PRE-M07-N05, SYL-PRE-M07-N07, SYL-PRE-M07-N08, SYL-PRE-M07-N09, SYL-PRE-M07-N10, SYL-PRE-M08-N01, SYL-PRE-M08-N05, SYL-PRE-M08-N07, SYL-PRE-M08-N08, SYL-PRE-M08-N09, SYL-PRE-M08-N10, SYL-PRE-M09-N01, SYL-PRE-M09-N05, SYL-PRE-M09-N07, SYL-PRE-M09-N08, SYL-PRE-M09-N09, SYL-PRE-M09-N10, SYL-PRE-M10-N01, SYL-PRE-M10-N10, SYL-PRE-M11-N01, SYL-PRE-M11-N10, SYL-PRE-M12-N01, SYL-PRE-M12-N05, SYL-PRE-M12-N07, SYL-PRE-M12-N08, SYL-PRE-M12-N09
- **antihordas** (64 nodos; sin motor en el camino, inertes: IGN-INC-M05-N08, IGN-INC-M08-N08, IGN-INC-M09-N08, IGN-INC-M11-N08): IGN-INC-M01-N01, IGN-INC-M01-N05, IGN-INC-M01-N06, IGN-INC-M01-N07, IGN-INC-M01-N08, IGN-INC-M01-N09, IGN-INC-M01-N10, IGN-INC-M02-N01, IGN-INC-M02-N05, IGN-INC-M02-N06, IGN-INC-M02-N07, IGN-INC-M02-N08, IGN-INC-M02-N09, IGN-INC-M02-N10, IGN-INC-M03-N01, IGN-INC-M03-N05, IGN-INC-M03-N07, IGN-INC-M03-N08, IGN-INC-M03-N09, IGN-INC-M03-N10, IGN-INC-M04-N01, IGN-INC-M04-N05, IGN-INC-M04-N07, IGN-INC-M04-N08, IGN-INC-M04-N09, IGN-INC-M04-N10, IGN-INC-M05-N01, IGN-INC-M05-N05, IGN-INC-M05-N07, IGN-INC-M05-N08, IGN-INC-M05-N09, IGN-INC-M05-N10, IGN-INC-M06-N01, IGN-INC-M06-N05, IGN-INC-M06-N07, IGN-INC-M06-N08, IGN-INC-M06-N09, IGN-INC-M06-N10, IGN-INC-M07-N01, IGN-INC-M07-N05, IGN-INC-M07-N10, IGN-INC-M08-N01, IGN-INC-M08-N05, IGN-INC-M08-N07, IGN-INC-M08-N08, IGN-INC-M08-N09, IGN-INC-M08-N10, IGN-INC-M09-N01, IGN-INC-M09-N05, IGN-INC-M09-N07, IGN-INC-M09-N08, IGN-INC-M09-N09, IGN-INC-M09-N10, IGN-INC-M10-N01, IGN-INC-M10-N05, IGN-INC-M10-N07, IGN-INC-M10-N08, IGN-INC-M10-N09, IGN-INC-M10-N10, IGN-INC-M11-N01, IGN-INC-M11-N05, IGN-INC-M11-N07, IGN-INC-M11-N08, IGN-INC-M11-N09
- **control** (64 nodos; sin motor en el camino, inertes: VES-EST-M07-N08, VES-EST-M08-N08, VES-EST-M09-N08, VES-EST-M10-N05): VES-EST-M01-N01, VES-EST-M01-N05, VES-EST-M01-N07, VES-EST-M01-N08, VES-EST-M01-N09, VES-EST-M01-N10, VES-EST-M02-N01, VES-EST-M02-N05, VES-EST-M02-N07, VES-EST-M02-N08, VES-EST-M02-N09, VES-EST-M02-N10, VES-EST-M03-N01, VES-EST-M03-N05, VES-EST-M03-N07, VES-EST-M03-N08, VES-EST-M03-N09, VES-EST-M03-N10, VES-EST-M04-N01, VES-EST-M04-N05, VES-EST-M04-N07, VES-EST-M04-N08, VES-EST-M04-N09, VES-EST-M04-N10, VES-EST-M05-N01, VES-EST-M05-N05, VES-EST-M05-N07, VES-EST-M05-N08, VES-EST-M05-N09, VES-EST-M05-N10, VES-EST-M06-N01, VES-EST-M06-N05, VES-EST-M06-N07, VES-EST-M06-N08, VES-EST-M06-N10, VES-EST-M07-N01, VES-EST-M07-N05, VES-EST-M07-N07, VES-EST-M07-N08, VES-EST-M07-N09, VES-EST-M07-N10, VES-EST-M08-N01, VES-EST-M08-N05, VES-EST-M08-N07, VES-EST-M08-N08, VES-EST-M08-N09, VES-EST-M08-N10, VES-EST-M09-N01, VES-EST-M09-N05, VES-EST-M09-N07, VES-EST-M09-N08, VES-EST-M09-N09, VES-EST-M09-N10, VES-EST-M10-N01, VES-EST-M10-N05, VES-EST-M10-N07, VES-EST-M10-N08, VES-EST-M10-N09, VES-EST-M10-N10, VES-EST-M11-N01, VES-EST-M11-N05, VES-EST-M11-N07, VES-EST-M11-N08, VES-EST-M11-N09
- **invocaciones** (63 nodos; sin motor en el camino, inertes: ninguno): MOR-ENJ-M01-N01, MOR-ENJ-M01-N05, MOR-ENJ-M01-N07, MOR-ENJ-M01-N08, MOR-ENJ-M01-N09, MOR-ENJ-M01-N10, MOR-ENJ-M02-N01, MOR-ENJ-M02-N05, MOR-ENJ-M02-N07, MOR-ENJ-M02-N08, MOR-ENJ-M02-N09, MOR-ENJ-M02-N10, MOR-ENJ-M03-N01, MOR-ENJ-M03-N05, MOR-ENJ-M03-N07, MOR-ENJ-M03-N08, MOR-ENJ-M03-N09, MOR-ENJ-M03-N10, MOR-ENJ-M04-N01, MOR-ENJ-M04-N05, MOR-ENJ-M04-N07, MOR-ENJ-M04-N08, MOR-ENJ-M04-N09, MOR-ENJ-M04-N10, MOR-ENJ-M05-N01, MOR-ENJ-M05-N05, MOR-ENJ-M05-N07, MOR-ENJ-M05-N08, MOR-ENJ-M05-N09, MOR-ENJ-M05-N10, MOR-ENJ-M06-N01, MOR-ENJ-M06-N10, MOR-ENJ-M07-N01, MOR-ENJ-M07-N05, MOR-ENJ-M07-N07, MOR-ENJ-M07-N08, MOR-ENJ-M07-N09, MOR-ENJ-M07-N10, MOR-ENJ-M08-N01, MOR-ENJ-M08-N05, MOR-ENJ-M08-N07, MOR-ENJ-M08-N08, MOR-ENJ-M08-N09, MOR-ENJ-M08-N10, MOR-ENJ-M09-N01, MOR-ENJ-M09-N05, MOR-ENJ-M09-N07, MOR-ENJ-M09-N08, MOR-ENJ-M09-N09, MOR-ENJ-M09-N10, MOR-ENJ-M10-N01, MOR-ENJ-M10-N05, MOR-ENJ-M10-N07, MOR-ENJ-M10-N08, MOR-ENJ-M10-N09, MOR-ENJ-M10-N10, MOR-ENJ-M11-N01, MOR-ENJ-M11-N10, MOR-ENJ-M12-N01, MOR-ENJ-M12-N05, MOR-ENJ-M12-N07, MOR-ENJ-M12-N08, MOR-ENJ-M12-N09
- **hibrido** (65 nodos; sin motor en el camino, inertes: VES-EGI-M09-N08, VES-EGI-M11-N05, VES-EGI-M11-N08, VES-EGI-M12-N07, VES-EGI-M12-N08): VES-EGI-M01-N01, VES-EGI-M01-N05, VES-EGI-M01-N07, VES-EGI-M01-N08, VES-EGI-M01-N09, VES-EGI-M01-N10, VES-EGI-M02-N01, VES-EGI-M02-N05, VES-EGI-M02-N07, VES-EGI-M02-N08, VES-EGI-M02-N10, VES-EGI-M03-N01, VES-EGI-M03-N05, VES-EGI-M03-N10, VES-EGI-M04-N01, VES-EGI-M04-N05, VES-EGI-M04-N07, VES-EGI-M04-N08, VES-EGI-M04-N09, VES-EGI-M04-N10, VES-EGI-M05-N01, VES-EGI-M05-N05, VES-EGI-M05-N07, VES-EGI-M05-N08, VES-EGI-M05-N09, VES-EGI-M05-N10, VES-EGI-M06-N01, VES-EGI-M06-N05, VES-EGI-M06-N07, VES-EGI-M06-N08, VES-EGI-M06-N09, VES-EGI-M06-N10, VES-EGI-M07-N01, VES-EGI-M07-N05, VES-EGI-M07-N07, VES-EGI-M07-N08, VES-EGI-M07-N09, VES-EGI-M07-N10, VES-EGI-M08-N01, VES-EGI-M08-N05, VES-EGI-M08-N07, VES-EGI-M08-N10, VES-EGI-M09-N01, VES-EGI-M09-N05, VES-EGI-M09-N07, VES-EGI-M09-N08, VES-EGI-M09-N09, VES-EGI-M09-N10, VES-EGI-M10-N01, VES-EGI-M10-N05, VES-EGI-M10-N07, VES-EGI-M10-N08, VES-EGI-M10-N09, VES-EGI-M10-N10, VES-EGI-M11-N01, VES-EGI-M11-N05, VES-EGI-M11-N07, VES-EGI-M11-N08, VES-EGI-M11-N09, VES-EGI-M11-N10, VES-EGI-M12-N01, VES-EGI-M12-N05, VES-EGI-M12-N07, VES-EGI-M12-N08, VES-EGI-M12-N09

### Resultados de las 24 partidas de dificultad VI

Numeración (#) usada en todo el documento. Ordenadas por perfil, planeta y semilla. La línea es la del jsonl de la medida original.

| # | Clave de la partida (línea del jsonl) | Semilla | Planeta | Héroe / rama | Maestría | Nodos (inertes) | Resultado | Min | Sector al final (sala) | Vida máx. | DPS | Daño recibido %vida/min | Curación %vida/min | Escudo %vida/min | Vida mínima % |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `perfil:antihordas:plt_ashkar:6` (2) | 7 | ashkar | ignar / Incineración (0) | 100 | 65 (4) | muere | 8,9 | 1 (R2) | 120 | 374 | 43,3 | 31,2 | 0,0 | 0 |
| 2 | `perfil:antihordas:plt_ashkar:6:11` (3) | 11 | ashkar | ignar / Incineración (0) | 100 | 65 (4) | muere | 9,6 | 2 (R3) | 120 | 463 | 59,6 | 44,6 | 0,0 | 0 |
| 3 | `perfil:antihordas:plt_lodara:6` (5) | 7 | lodara | ignar / Incineración (0) | 100 | 65 (4) | muere | 8,5 | 2 (R5) | 120 | 477 | 34,7 | 18,4 | 0,0 | 0 |
| 4 | `perfil:antihordas:plt_vharos:6` (9) | 7 | vharos | ignar / Incineración (0) | 100 | 65 (4) | muere | 16,4 | 3 (R7) | 120 | 236 | 26,9 | 17,9 | 0,0 | 0 |
| 5 | `perfil:control:plt_nemora:6` (12) | 7 | nemora | vesna / Estasis (2) | 100 | 65 (4) | muere | 10,6 | 2 (R4) | 140 | 612 | 48,6 | 37,5 | 0,0 | 0 |
| 6 | `perfil:control:plt_osaria:6` (15) | 7 | osaria | vesna / Estasis (2) | 100 | 65 (4) | muere | 16,9 | 3 (R4) | 178 | 559 | 30,8 | 24,4 | 0,0 | 0 |
| 7 | `perfil:control:plt_osaria:6:11` (16) | 11 | osaria | vesna / Estasis (2) | 100 | 65 (4) | muere | 18,6 | 3 (R7) | 140 | 626 | 63,6 | 56,1 | 0,0 | 0 |
| 8 | `perfil:control:plt_pirrax:6` (18) | 7 | pirrax | vesna / Estasis (2) | 100 | 65 (4) | muere | 10,1 | 2 (R4) | 140 | 606 | 50,8 | 36,7 | 3,2 | 0 |
| 9 | `perfil:defensivo:plt_osaria:6` (22) | 7 | osaria | kaela / Vanguardia (0) | 100 | 66 (4) | muere | 17,3 | 2 (R5) | 328 | 568 | 40,1 | 34,5 | 5,2 | 0 |
| 10 | `perfil:defensivo:plt_pirrax:6` (24) | 7 | pirrax | kaela / Vanguardia (0) | 100 | 66 (4) | muere | 16,8 | 3 (R7) | 283 | 637 | 30,9 | 24,6 | 10,6 | 0 |
| 11 | `perfil:defensivo:plt_vharos:6` (26) | 7 | vharos | kaela / Vanguardia (0) | 100 | 66 (4) | límite 25 min | 25,0 | 3 (R9) | 328 | 444 | 55,2 | 52,3 | 0,7 | 0 |
| 12 | `perfil:defensivo:plt_vharos:6:11` (27) | 11 | vharos | kaela / Vanguardia (0) | 100 | 66 (4) | gana | 24,2 | 1 (R1) | 313 | 490 | 19,4 | 20,0 | 14,6 | 59 |
| 13 | `perfil:hibrido:plt_lodara:6` (29) | 7 | lodara | vesna / Égida (0) | 100 | 66 (5) | muere | 11,0 | 2 (R4) | 174 | 537 | 42,5 | 31,3 | 18,0 | 0 |
| 14 | `perfil:hibrido:plt_lodara:6:11` (30) | 11 | lodara | vesna / Égida (0) | 100 | 66 (5) | muere | 10,0 | 2 (R4) | 162 | 564 | 47,4 | 34,6 | 21,6 | 0 |
| 15 | `perfil:hibrido:plt_osaria:6` (33) | 7 | osaria | vesna / Égida (0) | 100 | 66 (5) | muere | 10,1 | 2 (R3) | 151 | 303 | 26,7 | 13,9 | 16,7 | 0 |
| 16 | `perfil:hibrido:plt_vharos:6` (36) | 7 | vharos | vesna / Égida (0) | 100 | 66 (5) | muere | 20,4 | 3 (p78) | 209 | 408 | 28,6 | 24,1 | 27,7 | 0 |
| 17 | `perfil:invocaciones:plt_ashkar:6` (38) | 7 | ashkar | morvan / Enjambre (0) | 100 | 64 (0) | muere | 9,9 | 2 (R4) | 151 | 426 | 45,6 | 34,7 | 0,0 | 0 |
| 18 | `perfil:invocaciones:plt_kerion:6` (40) | 7 | kerion | morvan / Enjambre (0) | 100 | 64 (0) | muere | 9,8 | 2 (R6) | 140 | 420 | 45,2 | 30,9 | 4,4 | 0 |
| 19 | `perfil:invocaciones:plt_kerion:6:11` (41) | 11 | kerion | morvan / Enjambre (0) | 100 | 64 (0) | muere | 16,4 | 3 (R7) | 151 | 404 | 31,0 | 23,6 | 8,3 | 0 |
| 20 | `perfil:invocaciones:plt_nivara:6` (44) | 7 | nivara | morvan / Enjambre (0) | 100 | 64 (0) | muere | 8,4 | 1 (R3) | 151 | 329 | 44,0 | 27,1 | 0,0 | 0 |
| 21 | `perfil:objetivo_unico:plt_kerion:6` (48) | 7 | kerion | sylva / Precisión (0) | 100 | 64 (1) | muere | 3,6 | 1 (p1_4) | 130 | 409 | 59,2 | 23,3 | 0,0 | 0 |
| 22 | `perfil:objetivo_unico:plt_nemora:6` (51) | 7 | nemora | sylva / Precisión (0) | 100 | 64 (1) | muere | 9,0 | 1 (p2_4) | 130 | 716 | 52,8 | 35,7 | 0,0 | 0 |
| 23 | `perfil:objetivo_unico:plt_nemora:6:11` (52) | 11 | nemora | sylva / Precisión (0) | 100 | 64 (1) | muere | 9,1 | 2 (R5) | 130 | 496 | 39,0 | 22,4 | 0,0 | 0 |
| 24 | `perfil:objetivo_unico:plt_nivara:6` (54) | 7 | nivara | sylva / Precisión (0) | 100 | 64 (1) | muere | 8,3 | 2 (R4) | 130 | 379 | 62,0 | 41,7 | 0,0 | 0 |

#### Armas, pasivas y DPS por arma

| # | Armas al empezar | Armas al final (nivel; E = evolucionada) y DPS de cada una | Pasivas al final (nivel; E = evolucionada) | Usos de habilidad |
|---|---|---|---|---|
| 1 | saeta, meteoro, bola, disco + lente, prisma, furia | saeta 6 (48), meteoro 2 (170), bola 3 (43), disco 3 (33), centella 5 (46) | lente:3, prisma:2, furia:3, grimorio:3, botas:1, ojo:1 | 7 |
| 2 | saeta, meteoro, bola, disco + lente, prisma, furia | saeta 5 (53), meteoro 5 (232), bola 5 (77), disco 7 (42), marca 1 (22) | lente:3, prisma:3, furia:2, botas:1, mascara:2, reloj:2 | 9 |
| 3 | saeta, meteoro, bola, disco + lente, prisma, furia | saeta 6 (56), meteoro 3 (221), bola 1 (54), disco 6 (34), centella 6 (51) | lente:1, prisma:2, furia:2, botas:1, grimorio:1, iman:2 | 10 |
| 4 | saeta, meteoro, bola, disco + lente, prisma, furia | saeta 4 (26), meteoro 7 (83), bola 6 (63), disco 6 (19), flecha 2 (24) | lente:2, prisma:2, furia:1, botas:4, grimorio:1, mascara:1 | 8 |
| 5 | chispa, aura, vortice, carambano + reloj, prisma, lente | chispa 5 (55), aura 8 (72), vortice 6 (181), carambano 6 (85), lanza 1 (97), onda 1 (27) | reloj:2, prisma:2, lente:2, mascara:2, guante:1, placa:1 | 13 |
| 6 | chispa, aura, vortice, carambano + reloj, prisma, lente | chispa 2 (54), aura 7 (49), vortice 8 (129), carambano 2 (36), frasco 8 (161), flecha 5 (61) | reloj:3, prisma:3, lente:2, corazon:3, botas:1, raiz:2 | 20 |
| 7 | chispa, aura, vortice, carambano + reloj, prisma, lente | chispa 6 (74), aura 8 (87), vortice 8E (223), carambano 3 (62), marca 4 (90), latigo 1 (7) | reloj:1, prisma:4, lente:5E, guante:2, raiz:4, carcaj:2 | 25 |
| 8 | chispa, aura, vortice, carambano + reloj, prisma, lente | chispa 8 (70), aura 5 (54), vortice 4 (122), carambano 5 (91), flecha 8 (102), baraja 2 (87) | reloj:2, prisma:1, lente:4, grimorio:2, placa:1, raiz:2 | 12 |
| 9 | tajo, egida, onda, aura + placa, corazon, raiz | tajo 3 (211), egida 8 (41), onda 6 (58), aura 8 (123), flecha 2 (76) | placa:2, corazon:4, raiz:3, guante:4, trebol:3, furia:2 | 27 |
| 10 | tajo, egida, onda, aura + placa, corazon, raiz | tajo 8 (182), egida 8 (43), onda 8 (71), aura 5 (70), bumeran 8 (47), lanza 2 (135) | placa:1, corazon:5E, raiz:3, guante:2, mascara:1, iman:1 | 19 |
| 11 | tajo, egida, onda, aura + placa, corazon, raiz | tajo 8 (209), egida 4 (38), onda 7 (65), aura 8 (65), lobo 4 (16), chispa 1 (26) | placa:4, corazon:5E, raiz:4, carcaj:2, guante:1, lente:2 | 44 |
| 12 | tajo, egida, onda, aura + placa, corazon, raiz | tajo 8 (173), egida 3 (26), onda 8 (54), aura 6 (31), marca 8 (161), frasco 1 (21) | placa:5E, corazon:4, raiz:2, capa:3, lente:1, guante:1 | 38 |
| 13 | chispa, orbes, minas, frasco + corazon, furia, lente | chispa 3 (49), orbes 6 (88), minas 8 (243), frasco 2 (95) | corazon:3, furia:5E, lente:3, raiz:4, reloj:1, placa:3 | 12 |
| 14 | chispa, orbes, minas, frasco + corazon, furia, lente | chispa 5 (54), orbes 3 (81), minas 7 (194), frasco 3 (123), aura 1 (34) | corazon:2, furia:1, lente:3, raiz:4, reloj:3, ojo:5E | 13 |
| 15 | chispa, orbes, minas, frasco + corazon, furia, lente | chispa 5 (45), orbes 2 (31), minas 7 (100), frasco 5 (62), disco 2 (12), bumeran 2 (6) | corazon:1, furia:1, lente:1, placa:1, reloj:2, iman:1 | 9 |
| 16 | chispa, orbes, minas, frasco + corazon, furia, lente | chispa 8 (82), orbes 7 (40), minas 6 (85), frasco 3 (77), latigo 4 (38), bumeran 8 (44) | corazon:2, furia:2, lente:1, iman:1, guante:2, reloj:2 | 19 |
| 17 | lobo, enjambre, totem, sombra + reliquia, grimorio, reloj | lobo 3 (64), enjambre 8 (34), totem 7 (118), sombra 6 (103), onda 1 (23) | reliquia:3, grimorio:3, reloj:2, corazon:1, colmillo:2, capa:1 | 10 |
| 18 | lobo, enjambre, totem, sombra + reliquia, grimorio, reloj | lobo 5 (66), enjambre 5 (51), totem 2 (75), sombra 5 (59), tajo 3 (24), bola 1 (2) | reliquia:2, grimorio:1, reloj:3, guante:2, capa:4, botas:1 | 12 |
| 19 | lobo, enjambre, totem, sombra + reliquia, grimorio, reloj | lobo 8 (41), enjambre 8 (39), totem 6 (77), sombra 7 (51), lanza 1 (38), latigo 2 (11) | reliquia:1, grimorio:2, reloj:1, guante:2, corazon:1, placa:1 | 14 |
| 20 | lobo, enjambre, totem, sombra + reliquia, grimorio, reloj | lobo 1 (13), enjambre 5 (25), totem 3 (78), sombra 2 (66), meteoro 4 (80), saeta 2 (14) | reliquia:3, grimorio:2, reloj:2, raiz:1, corazon:1, placa:1 | 6 |
| 21 | flecha, marca, lanza, bumeran + ojo, colmillo, furia | flecha 3 (113), marca 2 (45), lanza 1 (123), bumeran 3 (44), saeta 1 (34) | ojo:2, colmillo:3, furia:1, carcaj:1, mascara:1, botas:2 | 7 |
| 22 | flecha, marca, lanza, bumeran + ojo, colmillo, furia | flecha 6 (132), marca 6 (78), lanza 3 (431), bumeran 1 (45) | ojo:2, colmillo:5E, furia:3, carcaj:1, grimorio:5E, botas:1 | 24 |
| 23 | flecha, marca, lanza, bumeran + ojo, colmillo, furia | flecha 1 (78), marca 4 (54), lanza 7 (224), bumeran 2 (38), bola 3 (77), onda 1 (9) | ojo:3, colmillo:2, furia:2, botas:1, iman:1, mascara:1 | 14 |
| 24 | flecha, marca, lanza, bumeran + ojo, colmillo, furia | flecha 4 (94), marca 2 (34), lanza 5 (199), bumeran 2 (37) | ojo:2, colmillo:2, furia:3, mascara:3, carcaj:2, iman:2 | 12 |

#### TTK por familia (mediana, s) y golpes problemáticos

| # | Básico | Corredor | Bruto | Élite | Nido | Comandante (aparición→muerte) | Jefe final | Golpes recibidos | Golpes de balas nacidas fuera de pantalla (% vida) | Avisos sin tiempo para salir | Mayor golpe (% vida, origen, familia) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1,93 | 0,58 | — | 13,50 | — | — | — | 99 | 0 (0,0) | 0 | 36,7, contacto, elite |
| 2 | 1,58 | 0,45 | 7,23 | 19,40 | — | — | — | 110 | 0 (0,0) | 0 | 37,5, contacto, elite |
| 3 | 2,10 | 0,50 | 10,02 | 13,23 | — | — | — | 32 | 0 (0,0) | 0 | 23,3, bala, distancia |
| 4 | 1,97 | 0,25 | — | 34,69 | — | — | — | 38 | 0 (0,0) | 0 | 43,3, distancia, distancia |
| 5 | 4,44 | 1,00 | 4,62 | 28,08 | 49,47 | — | — | 57 | 0 (0,0) | 1 | 40,7, contacto, elite |
| 6 | 2,62 | 1,20 | 9,12 | 46,86 | 57,83 | — | — | 35 | 0 (0,0) | 0 | 30,9, contacto, elite |
| 7 | 2,90 | 1,10 | 8,66 | 37,63 | 76,25 | 66,1 | — | 62 | 0 (0,0) | 0 | 47,9, distancia, pelea_jefe_final |
| 8 | 2,00 | 0,85 | 6,37 | 34,23 | — | — | — | 16 | 0 (0,0) | 0 | 48,6, distancia, distancia |
| 9 | 1,75 | 0,58 | 8,12 | 53,85 | 75,43 | — | — | 77 | 0 (0,0) | 0 | 13,4, contacto, elite |
| 10 | 1,18 | 0,67 | 5,10 | 26,57 | — | — | — | 65 | 0 (0,0) | 4 | 23,3, distancia, pelea_comandante |
| 11 | 3,00 | 0,65 | 4,62 | 58,71 | — | 111,5 | — | 186 | 1 (7,3) | 13 | 18,6, distancia, pelea_jefe_final |
| 12 | 3,82 | 0,67 | 3,82 | 52,17 | — | 51,9 | 149,2 | 158 | 6 (3,5) | 2 | 19,5, distancia, pelea_jefe_final |
| 13 | 2,58 | 1,22 | 9,70 | 48,92 | — | — | — | 80 | 0 (0,0) | 0 | 26,5, distancia, distancia |
| 14 | 2,36 | 1,27 | 9,44 | 45,55 | — | — | — | 85 | 0 (0,0) | 0 | 29,0, distancia, distancia |
| 15 | 3,33 | 1,20 | 6,80 | 45,31 | — | — | — | 54 | 0 (0,0) | 0 | 28,5, contacto, elite |
| 16 | 4,03 | 0,78 | 7,50 | 37,66 | — | — | — | 136 | 2 (1,4) | 0 | 29,2, contacto, elite |
| 17 | 1,75 | 0,45 | 3,87 | 7,54 | — | — | — | 114 | 0 (0,0) | 0 | 29,1, contacto, elite |
| 18 | 1,14 | 0,42 | 4,69 | 9,02 | — | — | — | 38 | 3 (12,9) | 0 | 37,1, distancia, distancia |
| 19 | 1,25 | 0,42 | 4,18 | 7,39 | — | — | — | 76 | 0 (0,0) | 0 | 34,4, contacto, elite |
| 20 | 1,58 | 0,55 | 9,73 | 14,38 | — | — | — | 64 | 0 (0,0) | 5 | 37,1, bala, distancia |
| 21 | 0,93 | 0,00 | — | — | — | — | — | 22 | 0 (0,0) | 0 | 26,1, distancia, distancia |
| 22 | 2,92 | 0,00 | 8,18 | 36,45 | 37,57 | — | — | 68 | 0 (0,0) | 0 | 50,0, contacto, basico |
| 23 | 2,29 | 0,30 | — | 14,95 | — | — | — | 42 | 0 (0,0) | 2 | 50,0, contacto, elite |
| 24 | 0,98 | 0,00 | 10,12 | 33,80 | — | — | — | 72 | 0 (0,0) | 4 | 54,6, bala, distancia |

#### Causa de la derrota: últimos 10 s

Fuente: repetición de diagnóstico de la misma partida (`diag_vi.jsonl`, ver metodología). «Contacto» = golpe cuerpo a cuerpo de un enemigo de esa familia; «a distancia» = bala, aviso, anillo o haz; «continuo» = charcos, lava, frío, derrumbe y similares. Los % son de la vida máxima.

| # | ¿Reproduce el resultado? | Min final | Vida quitada en los últimos 10 s por origen (% vida) | Jefes vivos en esos 10 s (vida %) | Enemigos a menos de 400 px en el último golpe |
|---|---|---|---|---|---|
| 1 | sí | 8,90 | contacto elite 73,3; contacto corredor 15,0; a distancia fire 14,2; a distancia physical 2,5 | ninguno | basico 5, elite 1 |
| 2 | sí | 9,55 | contacto elite 75,0; contacto bruto 57,5 | ninguno | basico 22, bruto 2, elite 1 |
| 3 | sí | 8,45 | a distancia fire 29,2; contacto bruto 20,8; contacto corredor 15,0; a distancia poison 10,0; a distancia physical 4,2 | ninguno | basico 16, corredor 10 |
| 4 | sí | 16,37 | a distancia physical 86,7; contacto elite 86,7; a distancia fire 6,7; contacto corredor 5,8 | ninguno | corredor 8, elite 1 |
| 5 | sí | 10,63 | a distancia poison 21,4; a distancia fire 17,1; continuo zona_eli_zarza 10,0; contacto basico 9,3; contacto corredor 5,7; a distancia physical 5,7 | ninguno | basico 36, corredor 3 |
| 6 | sí | 16,91 | a distancia frost 75,3 | intermedio:alm_archivero:53%, intermedio:alm_archivero:56%, intermedio:alm_archivero:62%, intermedio:alm_archivero:63% | comandante 1 |
| 7 | sí | 18,62 | a distancia arcane 107,1 | final:alm_silencio:24%, final:alm_silencio:28%, final:alm_silencio:30% | basico 2, corredor 1, jefe_final 1 |
| 8 | sí | 10,10 | a distancia fire 104,4; continuo zona_eli_brasa 73,0 | ninguno | corredor 4, basico 2, elite 1 |
| 9 | sí | 17,32 | contacto elite 40,2; a distancia frost 14,6; contacto bruto 1,5 | intermedio:alm_archivero:100% | basico 6, bruto 1, elite 1 |
| 10 | sí | 16,80 | contacto elite 47,4; continuo zona_eli_brasa 14,8; continuo lava 14,2; continuo grieta 10,6; contacto comandante 7,5; continuo zona_pir_ascua 2,8 | intermedio:alm_verdugo:55%, intermedio:alm_verdugo:56%, intermedio:alm_verdugo:58%, intermedio:alm_verdugo:63%, intermedio:alm_verdugo:64%, intermedio:alm_verdugo:65%, intermedio:alm_verdugo:66%, intermedio:alm_verdugo:68%, intermedio:alm_verdugo:69%, intermedio:alm_verdugo:71%, intermedio:alm_verdugo:73%, intermedio:alm_verdugo:74%, intermedio:alm_verdugo:77% | bruto 16, basico 13, corredor 4, comandante 1, elite 1 |
| 11 | sí | 25,00 | (no muere) | | |
| 12 | sí | 24,20 | (no muere) | | |
| 13 | sí | 11,05 | contacto elite 47,1; a distancia physical 44,3; contacto corredor 5,7 | ninguno | basico 3, corredor 1, elite 1 |
| 14 | sí | 9,96 | contacto elite 53,9; a distancia physical 29,0; contacto corredor 2,3 | ninguno | basico 4, elite 2, corredor 1 |
| 15 | sí | 10,13 | contacto elite 55,2; continuo sombra 13,2; a distancia fire 7,3 | ninguno | basico 6, corredor 2, elite 1 |
| 16 | sí | 20,42 | a distancia poison 28,5 | intermedio:alm_vigia:1%, intermedio:alm_vigia:11% | comandante 1 |
| 17 | sí | 9,85 | a distancia fire 87,4; a distancia physical 6,6 | ninguno | basico 56, bruto 6, elite 1 |
| 18 | sí | 9,79 | contacto elite 84,4; a distancia lightning 37,1 | ninguno | basico 26, corredor 2, elite 1 |
| 19 | sí | 16,44 | contacto elite 34,4; a distancia physical 29,1; a distancia arcane 17,2; continuo grieta 14,5; contacto basico 8,6; contacto corredor 4,6 | ninguno | basico 42, corredor 5, elite 1 |
| 20 | sí | 8,37 | contacto elite 62,3; a distancia frost 37,1 | ninguno | basico 15, bruto 10, elite 2 |
| 21 | sí | 3,59 | contacto elite 76,1; a distancia fire 5,4 | ninguno | basico 3, elite 2 |
| 22 | sí | 8,96 | contacto elite 50,0; continuo zona_eli_zarza 24,6; a distancia fire 13,8; a distancia poison 11,5; contacto corredor 6,2 | ninguno | corredor 28, basico 13, elite 1 |
| 23 | sí | 9,13 | contacto elite 50,0; contacto basico 32,3; continuo zona_eli_zarza 24,6; a distancia poison 11,5 | ninguno | basico 95, bruto 26, elite 1 |
| 24 | sí | 8,26 | a distancia frost 100,8; contacto basico 34,6 | ninguno | basico 24, bruto 12, elite 2 |

#### Resumen por perfil

| Perfil | Partidas | Ganadas | Min hasta el final (mediana) | Vida máx. (mediana) | Armadura | Regeneración/s | Esquiva | Curación %vida/min | Escudo %vida/min | Daño recibido %vida/min | DPS | Muertes en sector 1 / 2 / 3 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| defensivo | 4 | 1 | 20,8 | 320 | 18,8 | 1,20 | 0,00 | 29,5 | 7,9 | 35,5 | 529 | 0 / 1 / 1 |
| objetivo_unico | 4 | 0 | 8,7 | 130 | 2,0 | 0,45 | 0,00 | 29,5 | 0,0 | 56,0 | 452 | 2 / 2 / 0 |
| antihordas | 4 | 0 | 9,2 | 120 | 6,0 | 0,45 | 0,00 | 24,8 | 0,0 | 39,0 | 419 | 1 / 2 / 1 |
| control | 4 | 0 | 13,8 | 140 | 7,5 | 0,95 | 0,00 | 37,1 | 0,0 | 49,7 | 609 | 0 / 2 / 2 |
| invocaciones | 4 | 0 | 9,9 | 151 | 8,0 | 0,85 | 0,01 | 29,0 | 2,2 | 44,6 | 412 | 1 / 2 / 1 |
| hibrido | 4 | 0 | 10,6 | 168 | 7,5 | 0,95 | 0,00 | 27,7 | 19,8 | 35,5 | 472 | 0 / 3 / 1 |

#### Línea temporal (mediana de las 24 partidas vivas en cada minuto)

| Minuto | Partidas vivas | Sector (moda) | Amenaza | Enemigos vivos en el mapa | DPS del héroe en ese minuto | Vida del héroe % |
|---|---|---|---|---|---|---|
| 1 | 24 | 1 | 4,85 | 6 | 757 | 100 |
| 2 | 24 | 1 | 4,85 | 0 | 357 | 100 |
| 3 | 24 | 1 | 4,85 | 0 | 33 | 100 |
| 4 | 23 | 1 | 4,85 | 0 | 0 | 100 |
| 5 | 23 | 1 | 4,85 | 0 | 0 | 100 |
| 6 | 23 | 1 | 4,85 | 0 | 0 | 100 |
| 7 | 23 | 1 | 4,85 | 0 | 0 | 100 |
| 8 | 23 | 1 | 4,85 | 0 | 0 | 100 |
| 9 | 18 | 1 | 5,53 | 9 | 1235 | 79 |
| 10 | 13 | 2 | 10,45 | 8 | 1148 | 100 |
| 11 | 10 | 2 | 10,00 | 6 | 768 | 100 |
| 12 | 9 | 2 | 10,00 | 1 | 512 | 100 |
| 13 | 9 | 2 | 10,00 | 0 | 89 | 100 |
| 14 | 9 | 2 | 10,00 | 0 | 0 | 100 |
| 15 | 9 | 2 | 10,00 | 0 | 0 | 100 |
| 16 | 9 | 2 | 10,00 | 0 | 0 | 100 |
| 17 | 5 | 3 | 14,00 | 27 | 781 | 46 |
| 18 | 4 | 3 | 14,00 | 36 | 1156 | 67 |
| 19 | 3 | 3 | 14,00 | 37 | 1525 | 100 |
| 20 | 3 | 3 | 14,00 | 5 | 778 | 35 |
| 21 | 2 | 3 | 14,00 | 7 | 1251 | 61 |
| 22 | 2 | 3 | 14,00 | 3 | 766 | 68 |
| 23 | 2 | 3 | 14,00 | 16 | 694 | 56 |
| 24 | 2 | 2 | 12,00 | 2 | 671 | 68 |
| 25 | 1 | 3 | 14,00 | 4 | 618 | 23 |


### Por qué solo ganó una construcción

#### Hechos medidos

1. **La vida y la mitigación de la construcción defensiva son muy superiores.** Fuente: «Resumen por perfil»; `stats_fin` en `diag_vi.jsonl`.
   - Vida máxima: Kaela defensiva 320 (mediana), frente a 120–168 en el resto (2,0–2,7 veces).
   - Armadura: 18,8 frente a 2,0–8,0.
   - Regeneración: 1,2/s frente a 0,45–0,95/s.
   - Escudo: 7,9 % de vida por minuto. Solo el híbrido genera más (19,8 %), pero sobre una vida de 168.
   - La curación por minuto es parecida en todos: 25–37 % de la vida.
2. **El golpe de un élite le quita la mitad de vida que a los demás.** Contacto de élite en la VI (medida original, `golpes` con `fam = elite` y `origen = contacto`):
   - defensivo: mediana 11,6 %, máximo 17,7 %, en 81 golpes;
   - resto de perfiles: mediana 18,3–28,5 % y máximos de 29–50 %.
   - Con 3 o 4 golpes de élite, una construcción no defensiva muere.
   - Además, el contacto de élite es la mayor fuente de daño en los 10 s previos a 14 de las 22 muertes.
3. **Los momentos peligrosos son la apertura de los sectores 2 y 3, no un desgaste continuo.** Fuente: «Línea temporal».
   - Del minuto 3 al 8 la mediana de enemigos vivos es 0 y la vida está al 100 %.
   - En el minuto 9 hay 9 enemigos vivos, el DPS sube de 0 a 1.235 y la vida baja al 79 %.
   - En el minuto 17 hay 27 enemigos vivos y la vida baja al 46 %.
   - Las muertes se agrupan en esas dos ventanas: 14 en 8,26–11,05 min y 6 en 16,37–18,62 min.
4. **La amenaza de las salas sube por saltos.** Columna «Amenaza»:
   - mediana de 4,85 en el sector 1;
   - 10,0 en el sector 2 (`amenaza_por_sector`, `campana.json:6`);
   - 14,0 en el sector 3.
   - El valor del sector 1 incluye `amenaza_por_planeta` 0,45 × (orden del planeta − 1).
5. **El DPS no separa a la construcción ganadora:**
   - defensivo 529;
   - control 609, el más alto, y gana 0 de 4;
   - objetivo único 452, antihordas 419, invocaciones 412, híbrido 472.
6. **La ganadora también falla:**
   - #11 llega al límite de 25 min contra el jefe final de Vharos: 229 s de combate y 5.584 de 52.099 de vida restante, según la medida original.
   - #9 y #10 mueren en el sector 3, contra élites y el comandante.
   - Su única victoria (#12) llega en el minuto 24,2.

#### Cálculo con los datos del juego (comprobable a mano)

Daño de contacto de un élite de campaña (`gestor_enemigos.gd:32`):

`dano` de `base_elite` (23) × `dano_por_tiempo(amenaza)` (1 + 0,15 × amenaza) × `dano` de la dificultad (1,25 en la VI) × `gracia` (1 tras 120 s) × `dano_enemigos` (0,65).

Después, armadura del héroe: × 50 / (50 + armadura) (`calculo.gd:18`, `armor_k` 50).

| Situación | Daño bruto por golpe | Kaela defensiva (armadura 18,8; vida 320) | Sylva (armadura 2; vida 130) | Ignar (armadura 6; vida 120) |
|---|---|---|---|---|
| Sector 1, amenaza 4,85 | 23 × 1,73 × 1,25 × 0,65 = 32,3 | 23,5 → 7,3 % | 31,1 → 23,9 % | 28,8 → 24,0 % |
| Sector 2, amenaza 10 | 23 × 2,5 × 1,25 × 0,65 = 46,7 | 34,0 → 10,6 % | 44,9 → 34,6 % | 41,7 → 34,8 % |
| Sector 3, amenaza 14 | 23 × 3,1 × 1,25 × 0,65 = 57,9 | 42,1 → 13,2 % | 55,7 → 42,8 % | 51,7 → 43,1 % |

El cálculo coincide con lo medido: medianas de 11,6 % (defensivo) y 25,4 % (Sylva), con golpes en los sectores 1 y 2. Con el ritmo de golpe de un élite (1,4 s, `enemigos.json:6`), una construcción de 120–130 de vida en el sector 2 muere en unos 3 golpes, es decir, unos 4 s de contacto.

Vida de un élite en el sector 2 de la VI: 1.200 × (1 + 0,08 × 10) × 2,4 = 5.184 (`vida_por_amenaza` 0,08, `campana.json:10`; `hp` 2,4, `campana.json:32`), más la armadura base 20 y los afijos (`gestor_enemigos.gd:111-123`: «acorazado» +25 de armadura y escudo 12; «veloz» ×1,5 de velocidad). El TTK de élite medido en la VI va de 7,9 a 50,3 s de mediana según el perfil: durante ese tiempo, el élite sigue golpeando si alcanza al héroe.

#### Hipótesis (no medidas directamente)

- **H1. La VI se decide por cuántos golpes de élite aguanta el héroe al abrirse un sector, no por el DPS.**
  - Apoyo: hechos 2, 3 y 5 y el cálculo.
  - Cómo comprobarlo: repetir las 24 partidas dando a cada héroe la vida y la armadura de Kaela defensiva, como prueba y sin cambiar datos. Si ganan más, la hipótesis se confirma.
- **H2. El salto de amenaza 4,85 → 10 llega a la vez que la oleada de las salas nuevas.** El héroe pasa de 0 enemigos a muchos con un 45 % más de daño por golpe (1 + 0,15 × amenaza: 1,73 → 2,5) y un 30 % más de vida enemiga (1 + 0,08 × amenaza: 1,39 → 1,80).
  - Cómo comprobarlo: la línea temporal por minuto ya lo muestra. Para separar ambos efectos, medir con `sector_minuto` adelantado o con la amenaza del sector 2 más baja, como prueba.
- **H3. El afijo «veloz» de los élites (rasgo `elites_afijos`) hace que alcancen a héroes que huyen.** 168 × 1,05 (vel. de la VI) × 1,5 = 265, igual o más que Sylva (265–285) y Kaela.
  - No se registró el afijo del élite que golpea. Cómo comprobarlo: añadir `afijo` al registro de golpes en la repetición de diagnóstico.
- **H4. El piloto no huye ni prioriza al élite como lo haría una persona.**
  - Esta hipótesis rebaja las conclusiones absolutas («1 de 24»), pero no las comparaciones entre construcciones.
  - Cómo comprobarlo: partidas humanas con la misma semilla.
- **H5. Parte del daño elemental a distancia viene de habilidades de élite** (`zona_eli_brasa` y `zona_eli_zarza` aparecen como fuente continua en #5, #8, #10, #22 y #23).
  - Los golpes «a distancia» no guardan su autor (enganche 3 del entregable E).

### Metodología y limitaciones

- **Piloto automático** (`scripts/partida/piloto.gd`, el mismo de todas las pruebas):
  - Se mueve solo, recoge, abre salas y usa la habilidad.
  - **No apunta:** las 6 armas manuales (`control: manual` en `data/armas.json`: Carabina, Proyector, Lanza de Fotones, Escopeta Criogénica, Disco de Plasma, Inyector) quedan fuera.
  - Su habilidad no es la de una persona: no esquiva con intención ni elige mejoras como un jugador.
  - Los resultados absolutos son una cota inferior; las comparaciones entre construcciones, con el mismo piloto, sí son válidas.
- **Muestra:** 24 partidas, 4 por construcción (3 planetas con la semilla 7 y uno repetido con la semilla 11). Es una muestra pequeña: una diferencia de una partida no es significativa.
- **Lo que no se mide:**
  - el autor de cada aviso, bala, anillo o haz;
  - el afijo del élite que golpea;
  - el control del terreno sobre el héroe;
  - la precisión de las armas que no son proyectiles;
  - las ventanas vulnerables de los jefes;
  - los 110 nodos pendientes y las variantes INC-02, que no se simulan.
- **Reproducción (desde `H:\wt\arbolA`):**

  Medida original de una partida:
  ```
  godot --headless --path . res://tests/medir_equilibrio.tscn -- perfil:<perfil>:<planeta>:6[:semilla]
  ```
  Ejemplo: `perfil:defensivo:plt_vharos:6:11`. La línea `MEDIDA {json}` de la salida es la del jsonl.

  Repetición de diagnóstico:
  1. Copiar `docs/para_disenador/datos/causa_muerte.gd.txt` fuera del proyecto como `causa_muerte.gd`.
  2. Crear junto a él una escena `causa_muerte.tscn` con un nodo `Node` que use ese script.
  3. Ejecutar `godot --headless --path . <ruta absoluta de causa_muerte.tscn> -- perfil:<perfil>:<planeta>:6[:semilla]`. La línea `DIAG {json}` de la salida es la de `diag_vi.jsonl`.

  Tablas:
  ```
  python -I herramientas/balance_dificultad.py docs/auditoria_prompt01/datos_balance/medidas_perfiles_III_V_VI.jsonl
  ```

  Todas las partidas se ejecutaron con un Godot por partida, sin ventana, en prioridad BelowNormal, como mucho 6 a la vez, con Godot 4.7.2.

### Preguntas abiertas de diseño

Solo preguntas: ninguna está decidida y no se ha ajustado nada.

1. ¿Qué tasa de victoria se espera en la dificultad VI (y en la V) para un jugador con el árbol completo? ¿Debe ganarse con cualquier construcción o solo con algunas?
2. ¿Debe haber un tope de daño por golpe (por ejemplo, un % de la vida máxima del héroe)? Si lo hay, ¿cuánto vale y a qué golpes se aplica (contacto, jefes, élites)?
3. ¿Qué TTK de élite se quiere en las dificultades V y VI? La Biblia solo da 6–14 s para la III; en la VI se miden 8–50 s.
4. ¿Debe un élite poder matar a un héroe de poca vida (Sylva, Ignar) en 3 golpes en el sector 2 de la VI? ¿Se compensa con la velocidad o la esquiva de esos héroes?
5. ¿Debe la amenaza subir de golpe al abrirse un sector (3,5 → 10 → 14), o de forma gradual? ¿Es intencionado el tiempo de espera sin enemigos entre el minuto 3 y el 8 (provisional INC-05)?
6. ¿Qué parte de la dificultad VI deben aportar sus rasgos propios (mutaciones, grietas vivas, fase oscura, jefes espejo) y qué parte los multiplicadores (`hp` 2,4, `dano` 1,25, `aparicion` 1,6)?
7. ¿Deben los afijos de élite (veloz, acorazado, explosivo) apilarse con el resto de multiplicadores de la VI?
8. ¿Cuánto puede durar como máximo el combate contra el jefe final en la VI? Una construcción defensiva tardó más de 229 s sin acabarlo.
9. ¿Qué diferencia de vida máxima entre héroes es intencionada? Kaela tiene 320 y el resto 120–168 con el árbol completo; esto decide la supervivencia en la VI.

### Sugerencias no aplicadas

Son las 7 propuestas del entregable E. **No están aplicadas**: son palancas para que el diseñador decida.

1. **Pico de muertes al abrirse el sector 2.**
   - Parámetro: `amenaza_por_sector` del sector 2 (`campana.json:6`), de 10 a 7.
   - Prueba: repetir las 24 partidas y comparar el histograma de minutos de muerte.
2. **VI casi imposible (1/24).**
   - Parámetros: `dificultades[5].dano` 1,25 → 1,0 o `aparicion` 1,6 → 1,4, cada uno por separado (`campana.json:32`).
   - Prueba: las 24 partidas por cada cambio (victorias, daño recibido por minuto, minuto de muerte).
3. **Golpes de más del 30 % de la vida.**
   - Opciones: un tope por golpe (regla nueva: requiere diseño), o bajar `jefes.json` `_tipos.final.dano` 30 → 20 y revisar `base_elite.dano` 23.
   - Prueba: p90 y máximo de los golpes en la VI ≤ 30 %.
4. **Avisos sin margen** (31 de 3.878).
   - Primero, registrar el autor de cada aviso.
   - Después, espera mínima = (radio + radio del héroe) / velocidad del héroe + 0,2 s.
   - Prueba: 0 avisos sin tiempo para salir.
5. **Balas desde fuera de la pantalla** (2 % de los golpes de bala).
   - Opción: que un tirador no dispare fuera de la media pantalla visible del héroe.
   - Prueba: 0 golpes de balas nacidas fuera.
6. **Élites largos en la V y la VI.**
   - Parámetros: `base_elite.hp` 1.200 → 600 (`enemigos.json:6`), o revisar el afijo «acorazado».
   - Prueba: mediana del TTK de élite por perfil.
7. **Diferencias de DPS entre armas.**
   - Medir antes con `tests/dps.tscn` al mismo nivel; no cambiar números solo con estas partidas.

---

<a id="parte-6"></a>

# Parte 6 · Estado del arte

*(archivo original: `ESTADO_ARTE.md`)*

## Estado del arte (para el diseñador) — 19-12-2026

Fuente de los datos: `docs/auditoria_prompt01/inventario_assets.csv` (generado por `herramientas/inventario_assets.py`), licencias de `docs/ASSET_CREDITS.md` y los datos del juego en `data/*.json`. **Este documento solo informa: no se ha reemplazado ni borrado ningún recurso.**

Criterio de cada columna:
- **Estilo**: la Biblia (§14) pide ciencia ficción militar retro. «Fantasía medieval» = piezas del paquete *Dungeon Crawl Stone Soup* que representan espadas, magos, monstruos de mazmorra, suelos de mazmorra, etc. «Neutro» = sirve para cualquier ambientación (rocas, agua, sonidos sintéticos).
- **Decisión**: REEMPLAZAR (rompe la identidad visual), REUTILIZABLE (encaja y tiene licencia clara), REVISAR (sin uso aparente o licencia por confirmar).
- **Usado por**: entradas de `data/*.json` que nombran el archivo (primeras tres). Un recurso puede usarse además desde código con un nombre construido en tiempo de ejecución; la columna `referencias_en_codigo` del CSV cuenta todas las menciones.

### 1. Resumen

| Carpeta | REEMPLAZAR | REUTILIZABLE | REUTILIZABLE (provisional) | REUTILIZABLE si se confirma la licencia | REVISAR (sin uso aparente) | Total |
|---|---|---|---|---|---|---|
| `.gitkeep` | 1 | 0 | 0 | 0 | 0 | 1 |
| `campana` | 0 | 1 | 0 | 0 | 0 | 1 |
| `capas` | 39 | 0 | 0 | 0 | 0 | 39 |
| `criaturas` | 86 | 56 | 0 | 0 | 0 | 142 |
| `heroes` | 5 | 0 | 0 | 0 | 0 | 5 |
| `iconos` | 119 | 0 | 12 | 0 | 0 | 131 |
| `muro` | 0 | 20 | 0 | 0 | 0 | 20 |
| `musica` | 0 | 11 | 0 | 5 | 0 | 16 |
| `objetos` | 37 | 18 | 0 | 0 | 1 | 56 |
| `sonidos` | 0 | 33 | 0 | 0 | 0 | 33 |
| `suelo` | 73 | 6 | 0 | 0 | 0 | 79 |
| **Total** | **360** | **145** | **12** | **5** | **1** | **523** |

### 2. Lo que más se ve y sigue siendo fantasía (prioridad para el diseñador)

1. **Los 5 héroes** (`assets/sprites/heroes/`, compuestos con `assets/sprites/capas/`): figuras de mazmorra con capa, espada y armadura. La Biblia los describe como soldados/operadores de ciencia ficción. Se ven el 100 % del tiempo.
2. **Iconos de armas, pasivas, habilidades y tesoros** (`assets/sprites/iconos/`): los nombres ya son de ciencia ficción, los dibujos no (espada, grimorio, cáliz, carcaj…). Se ven en cada mejora y en la pausa.
3. **Criaturas de los planetas 2 a 8** (`assets/sprites/criaturas/`, las que no empiezan por `aln_` o `ext_`): monstruos de mazmorra teñidos por planeta.
4. **Suelos y objetos de mazmorra** (`assets/sprites/suelo/`, `assets/sprites/objetos/`).

Para reemplazarlos sin inventar, el diseñador necesita entregar (o aprobar) por cada pieza: descripción visual o referencia, tamaño (hoy 32×32 px casi todo), si lleva animación y cuántos fotogramas, y paleta. La regla de licencias es: CC0 preferente; CC-BY/OGA-BY con atribución en `ASSET_CREDITS.md`; nada de juegos comerciales ni de licencia desconocida.

### 3. Lo que ya se puede reutilizar

- Alienígenas de Redshrike (CC-BY 3.0), Gendgi (CC0) y The_Scientist___ (CC0): `assets/sprites/criaturas/aln_*`, `ext_*`.
- Suelo de Vharos de ZiNGOT (CC-BY): `assets/sprites/campana/losas.png`.
- Objetos de nave de Rawdanitsu (CC0): `assets/sprites/objetos/nave_*`; cristales y rocas (CC0).
- Muros de metal, roca, colmena y piedra; agua y ácido (CC0).
- Los 12 iconos `arm_*` dibujados por código (provisionales, del proyecto).
- Los 33 sonidos y 11 músicas sintetizados por el proyecto.
- **Pendiente de confirmar**: la música `assets/audio/musica/campana_*.ogg` (copia de `musica/metal_apocaliptico`, del dueño, sin autor registrado).

### 4. Listado completo, archivo por archivo

#### REEMPLAZAR (360)

| Archivo | Medida | Fotogr. | Autor | Licencia | Usado por |
|---|---|---|---|---|---|
| `assets/sprites/.gitkeep` | — | — | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/base/deep_elf_female.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/base/deep_elf_male.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/base/elf_female.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/base/human_female.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/base/human_male.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/body/leather_green.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/body/plate_and_cloth.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/body/robe_black_gold.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/body/robe_blue_white.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/body/robe_red_gold.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/boots/long_white.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/boots/mesh_black.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/boots/middle_brown.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/boots/middle_gray.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/boots/short_red.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/cloak/black.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/cloak/blue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/cloak/cyan.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/cloak/green.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/cloak/red.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hair/elf_red.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hair/fem_white.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hair/fem_yellow.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hair/long_white.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hair/short_red.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hand_left/shield_knight_blue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hand_right/bow.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hand_right/long_sword.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hand_right/staff_ring_blue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hand_right/staff_ruby.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/hand_right/staff_skull.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/head/fhelm_gray_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/head/hood_black_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/head/hood_green.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/legs/leg_armor_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/legs/pants_black.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/legs/pants_red.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/legs/skirt_blue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/capas/legs/trouser_green.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/criaturas/abomination_large.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_abominacion (Abominación) |
| `assets/sprites/criaturas/acid_blob.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:lod_gota (Gota); data/enemigos.json:enm_gota (Gota Ácida) |
| `assets/sprites/criaturas/alligator.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:lod_fauces (Fauces); data/enemigos.json:enm_caiman (Caimán) |
| `assets/sprites/criaturas/ancient_lich_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_silencio (El Portador del Silencio); data/jefes.json:fin_segador (El Segador del Panteón) |
| `assets/sprites/criaturas/apocalypse_crab.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_cangrejo (Cangrejo del Apocalipsis) |
| `assets/sprites/criaturas/azure_jelly_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:lod_gelatina (Gelatina Madre); data/enemigos.json:enm_gelatina (Gelatina) |
| `assets/sprites/criaturas/balrug_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_brasa (Capataz de Brasas); data/enemigos.json:eli_balrog (Señor de las Brasas) |
| `assets/sprites/criaturas/basilisk.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_basilisco (Basilisco) |
| `assets/sprites/criaturas/blink_frog_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:sec_rana_dorada (Rana Dorada) |
| `assets/sprites/criaturas/blizzard_demon.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:niv_ventisca (Lanzahielo); data/enemigos.json:enm_ventisca (Demonio de Ventisca) |
| `assets/sprites/criaturas/bumblebee.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:nem_zumbo (Zumbador Verde); data/enemigos.json:enm_abejorro (Abejorro) |
| `assets/sprites/criaturas/chaos_spawn.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_caos (Engendro del Caos) |
| `assets/sprites/criaturas/crawling_corpse.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:osa_larva (Resto Reptante); data/enemigos.json:enm_larva (Carne Reptante) |
| `assets/sprites/criaturas/crystal_golem.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_cristal (Gólem de Cobalto); data/enemigos.json:eli_golem (Gólem de Cristal) |
| `assets/sprites/criaturas/death_knight.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_calaveras (Jinete de Huesos) |
| `assets/sprites/criaturas/death_yak_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_vibora (Yak Maldito) |
| `assets/sprites/criaturas/deep_troll.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_troll (Trol de la Ciénaga) |
| `assets/sprites/criaturas/dragon.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_devorador (El Devorador de Magma); data/jefes.json:fin_dragon (Dragón del Cráter) |
| `assets/sprites/criaturas/dryad.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_dosel (La Voz del Dosel); data/jefes.json:med_driada (Dríada Marchita) |
| `assets/sprites/criaturas/efreet.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ash_prisma (Prisma Ardiente); data/enemigos.json:enm_efrit (Efrit) |
| `assets/sprites/criaturas/emperor_scorpion.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_escorpion (Emperatriz Escorpión) |
| `assets/sprites/criaturas/ettin_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_ettin (Ettin de Dos Mentes) |
| `assets/sprites/criaturas/executioner.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_verdugo (El Verdugo de Ceniza); data/jefes.json:med_demonio (Verdugo de Ceniza) |
| `assets/sprites/criaturas/eye_of_devastation_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_ojo (Ojo Devastador) |
| `assets/sprites/criaturas/fire_elemental_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:pir_ascua (Ascua Viva); data/enemigos.json:enm_elemental (Elemental de Fuego) |
| `assets/sprites/criaturas/fire_giant_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_gigante (Gigante de Fuego) |
| `assets/sprites/criaturas/flying_skull.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:osa_craneo (Cráneo Errante); data/enemigos.json:enm_calavera (Calavera Voladora) |
| `assets/sprites/criaturas/freezing_wraith.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:niv_espectro (Espectro de Ventisca); data/enemigos.json:enm_espectro (Espectro Helado) |
| `assets/sprites/criaturas/frost_giant_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_yeti (Gigante de Escarcha) |
| `assets/sprites/criaturas/gargoyle.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ker_gargola (Vigilante Pétreo); data/enemigos.json:enm_gargola (Gárgola) |
| `assets/sprites/criaturas/ghost_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:osa_eco (Eco); data/enemigos.json:enm_fantasma (Fantasma) |
| `assets/sprites/criaturas/giant_beetle.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ash_blindado (Blindado de Duna); data/enemigos.json:enm_escarabajo (Escarabajo) |
| `assets/sprites/criaturas/giant_frog.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:lod_saltador (Saltador del Lodo); data/enemigos.json:enm_rana (Rana Gigante) |
| `assets/sprites/criaturas/giant_mosquito.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:lod_mosca (Mosca de Agua); data/enemigos.json:enm_mosquito (Mosquito) |
| `assets/sprites/criaturas/gnoll_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ker_mastin (Mastín Cantor); data/enemigos.json:enm_gnoll (Gnoll) |
| `assets/sprites/criaturas/goblin_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_trasgo (Trasgo Saqueador) |
| `assets/sprites/criaturas/greater_mummy.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_soberano (El Soberano Seco); data/jefes.json:fin_faraon (Faraón Olvidado) |
| `assets/sprites/criaturas/grey_rat.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_rata (Rata de las Ruinas) |
| `assets/sprites/criaturas/grizzly_bear.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_oso (Oso Ancestral) |
| `assets/sprites/criaturas/guardian_golem.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_centinela (El Centinela); data/jefes.json:med_coloso (Coloso Rúnico) |
| `assets/sprites/criaturas/guardian_mummy.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_custodio (Custodio Seco); data/enemigos.json:eli_guardian (Guardián de la Tumba) |
| `assets/sprites/criaturas/hell_hound_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_sabueso (Sabueso Infernal) |
| `assets/sprites/criaturas/hydra_5_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_cinco (La Madre de Cinco); data/jefes.json:fin_hidra (Hidra de la Ciénaga Madre) |
| `assets/sprites/criaturas/ice_beast.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:niv_bestia (Bestia de Escarcha); data/enemigos.json:enm_bestia (Bestia de Hielo) |
| `assets/sprites/criaturas/ice_devil.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_glaciar (Cazador Glacial); data/enemigos.json:eli_glacial (Diablo Glacial) |
| `assets/sprites/criaturas/ice_dragon_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_leviatan (El Leviatán Blanco); data/jefes.json:fin_dragon_hielo (Dragón del Invierno Eterno) |
| `assets/sprites/criaturas/ice_statue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_reina (La Reina de Escarcha); data/jefes.json:med_reina (Estatua de la Reina Blanca) |
| `assets/sprites/criaturas/imp.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_diablillo (Diablillo) |
| `assets/sprites/criaturas/kraken_head_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_fauce (La Fauce Hundida); data/jefes.json:med_kraken (Cabeza del Kraken) |
| `assets/sprites/criaturas/leshy.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_raiz (La Raíz Primordial); data/jefes.json:fin_leshy (Rey de las Raíces) |
| `assets/sprites/criaturas/lich.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_archivero (El Archivero); data/jefes.json:med_liche (Liche Carcelero) |
| `assets/sprites/criaturas/lurking_horror.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_fiera (Horror Acechante) |
| `assets/sprites/criaturas/manticore.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_manticora (Mantícora) |
| `assets/sprites/criaturas/minotaur.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_minotauro (Minotauro del Laberinto) |
| `assets/sprites/criaturas/molten_gargoyle.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:pir_coraza (Coraza Fundida); data/enemigos.json:enm_fundido (Gárgola Fundida) |
| `assets/sprites/criaturas/mummy.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ash_seco (Seco); data/enemigos.json:enm_momia (Momia) |
| `assets/sprites/criaturas/necrophage_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:osa_mole (Mole de Restos); data/enemigos.json:enm_necrofago (Necrófago) |
| `assets/sprites/criaturas/neqoxec_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_neqoxec (Sanador Corrupto) |
| `assets/sprites/criaturas/oklob_plant.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:nem_dardo (Lanzadardos); data/enemigos.json:enm_flor (Flor Escupidora) |
| `assets/sprites/criaturas/orc_wizard_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ker_oficiante (Oficiante); data/enemigos.json:enm_hechicero (Hechicero Orco) |
| `assets/sprites/criaturas/polar_bear.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:niv_oso (Coloso Polar); data/enemigos.json:enm_oso (Oso Polar) |
| `assets/sprites/criaturas/reaper_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:sec_sepulturero (El Sepulturero) |
| `assets/sprites/criaturas/red_devil_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:pir_cornudo (Cornudo de Ceniza); data/enemigos.json:enm_demonio (Demonio Rojo) |
| `assets/sprites/criaturas/red_wasp.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ash_avispa (Avispa de Vidrio); data/enemigos.json:enm_avispa (Avispa Roja) |
| `assets/sprites/criaturas/revenant.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_aparecido (Aparecido de Osaria); data/enemigos.json:eli_revenant (Aparecido) |
| `assets/sprites/criaturas/rotting_hulk_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_mole (Mole Putrefacta) |
| `assets/sprites/criaturas/salamander_firebrand.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:pir_lanzallamas (Escupefuego); data/enemigos.json:enm_salamandra (Salamandra) |
| `assets/sprites/criaturas/satyr.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:mini_cierva (Sátiro de las Zarzas) |
| `assets/sprites/criaturas/scorpion_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:ash_aguijon (Aguijón); data/enemigos.json:enm_escorpion (Escorpión) |
| `assets/sprites/criaturas/shadow_fiend_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:sec_eco (Eco del Abismo) |
| `assets/sprites/criaturas/skeletal_warrior_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:osa_osamenta (Osamenta); data/enemigos.json:enm_esqueleto (Esqueleto) |
| `assets/sprites/criaturas/sphinx_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_oraculo (El Oráculo de Vidrio); data/jefes.json:med_esfinge (Esfinge Sin Rostro) |
| `assets/sprites/criaturas/starcursed_mass.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_masa (Masa Estelar) |
| `assets/sprites/criaturas/swamp_drake.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:lod_escupidor (Escupidor); data/enemigos.json:enm_draco (Draco del Pantano) |
| `assets/sprites/criaturas/swamp_worm_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_gusano_l (Gusano de la Ciénaga); data/enemigos.json:eli_gusano (Gusano del Fango) |
| `assets/sprites/criaturas/tentacled_monstrosity.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:fin_abismo (La Monstruosidad Sin Nombre) |
| `assets/sprites/criaturas/tentacled_starspawn.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_engendro (Engendro Estelar) |
| `assets/sprites/criaturas/thorn_hunter.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:eli_zarza (Cazador de Zarza); data/enemigos.json:eli_espino (Cazador de Espinas) |
| `assets/sprites/criaturas/titan_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:alm_arquitecto (El Arquitecto); data/jefes.json:fin_titan (Titán de Mármol) |
| `assets/sprites/criaturas/treant.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:nem_coraza (Coraza Leñosa); data/enemigos.json:enm_treant (Ent Joven) |
| `assets/sprites/criaturas/unseen_horror_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_horror (Horror Invisible) |
| `assets/sprites/criaturas/vampire_mage_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:osa_tejedora (Tejedora de Ecos); data/enemigos.json:enm_vampira (Maga Vampírica) |
| `assets/sprites/criaturas/wandering_mushroom_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:nem_espora (Esporón); data/enemigos.json:enm_seta (Seta Andante) |
| `assets/sprites/criaturas/white_imp.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:niv_duende (Duende Blanco); data/enemigos.json:enm_blanco (Diablillo Blanco) |
| `assets/sprites/criaturas/wolf.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/enemigos.json:enm_lobo (Lobo Gris) |
| `assets/sprites/criaturas/worldbinder.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/jefes.json:med_tejedor (Tejedor de Mundos) |
| `assets/sprites/heroes/hero_ignar.png` | 32×32 | 1 | composición propia sobre DCSS | CC0 | — |
| `assets/sprites/heroes/hero_kaela.png` | 32×32 | 1 | composición propia sobre DCSS | CC0 | — |
| `assets/sprites/heroes/hero_morvan.png` | 32×32 | 1 | composición propia sobre DCSS | CC0 | — |
| `assets/sprites/heroes/hero_sylva.png` | 32×32 | 1 | composición propia sobre DCSS | CC0 | — |
| `assets/sprites/heroes/hero_vesna.png` | 32×32 | 1 | composición propia sobre DCSS | CC0 | — |
| `assets/sprites/iconos/abeja.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_enjambre (Enjambre) |
| `assets/sprites/iconos/baraja.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_baraja (Baraja del Destino) |
| `assets/sprites/iconos/bastion.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N08 (Sinergia: Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N09 (Notable: Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M02-N08 (Sinergia: Baluarte móvil) (+332) |
| `assets/sprites/iconos/berserker.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_26 (Ira acumulada); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_25 (Furia de la Guardiana); data/arboles_antiguo.json:hero_kaela.nodos.kae_z2_14 (Furor del muro) (+1) |
| `assets/sprites/iconos/bola_fuego.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_z2_09 (Tajo explosivo); data/arboles_antiguo.json:hero_ignar.nodos.ign_t0_2 (Pólvora negra); data/arboles_antiguo.json:hero_ignar.nodos.ign_b22_2 (Impacto explosivo) (+3) |
| `assets/sprites/iconos/botas.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_23 (Zancada); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_20 (Zancada); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_29 (Zancada) (+34) |
| `assets/sprites/iconos/bumeran.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_11a (Sobrepresión); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_1a (Ligereza); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_3a (Ligereza) (+6) |
| `assets/sprites/iconos/campo_estelar.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_minas.evo (Campo Estelar) |
| `assets/sprites/iconos/candado.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b22_4 (Ganzúa) |
| `assets/sprites/iconos/caos.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b22_7 (Todo o nada); data/arboles_antiguo.json:hero_ignar.nodos.ign_z1_16 (Reactivo); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp0p4 (Catalizador) (+1) |
| `assets/sprites/iconos/capa.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_03 (Resistencias de asedio); data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_01 (Aislante); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_05 (Aislante) (+18) |
| `assets/sprites/iconos/carambano.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1p0 (Escarcha); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1p3 (Escarcha); data/arboles_antiguo.json:hero_morvan.nodos.mor_pn2p6 (Escarcha) (+17) |
| `assets/sprites/iconos/carcaj.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b21_2 (Doble disparo); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_2b (Cargador doble); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_6a (Disparo reflejo) (+1) |
| `assets/sprites/iconos/carcaj_estelar.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_3m (Flecha Doble); data/pasivas.json:pas_carcaj.evo (Carcaj Estelar) |
| `assets/sprites/iconos/cataclismo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_12 (Golpe sísmico); data/arboles_antiguo.json:hero_kaela.nodos.kae_z1_12 (Terremoto); data/arboles_antiguo.json:hero_ignar.nodos.ign_b00_7 (Artificiero) (+3) |
| `assets/sprites/iconos/centella.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pn1p4 (Chispa errante); data/arboles_antiguo.json:hero_vesna.nodos.ves_z1_18 (Rayo globular); data/armas.json:wpn_centella (Centella Errante) |
| `assets/sprites/iconos/cero_absoluto.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_c1_9a (Sangre fría); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1p5 (Congelación breve); data/arboles_antiguo.json:hero_vesna.nodos.ves_e2a_04 (Congelar el Instante) (+2) |
| `assets/sprites/iconos/codice.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_04 (Voluntad); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_08 (Voluntad); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_02 (Voluntad) (+23) |
| `assets/sprites/iconos/colgante.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m1_20 (Fuerza); data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_23 (Fuerza); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_22 (Fuerza) (+20) |
| `assets/sprites/iconos/colmillo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_22 (Saña); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_27 (Saña); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_20 (Saña) (+14) |
| `assets/sprites/iconos/coloso.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.KAE-VAN-M04-N09 (Clave: Formación cerrada); data/arboles.json:hero_kaela.nodos.KAE-VAN-M08-N09 (Clave: Rescate bajo fuego); data/arboles.json:hero_kaela.nodos.KAE-COL-M04-N09 (Clave: Danza de acero) (+49) |
| `assets/sprites/iconos/corazon.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N01 (Acceso: Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N02 (Refuerzo I: Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N03 (Refuerzo II: Guardia de acero) (+924) |
| `assets/sprites/iconos/corazon_tormenta.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp5p1 (Tormenta interior); data/arboles_antiguo.json:hero_vesna.nodos.ves_e0c_11 (Coraza de rayos); data/arboles_antiguo.json:hero_vesna.nodos.ves_e1a_08 (Rayo triple) (+2) |
| `assets/sprites/iconos/corona_solar.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.KAE-VAN-M12-N09 (Firma: Bastión final); data/arboles.json:hero_kaela.nodos.KAE-COL-M12-N09 (Firma: Reina del duelo); data/arboles.json:hero_kaela.nodos.KAE-DEM-M12-N09 (Firma: Zona arrasada) (+15) |
| `assets/sprites/iconos/corte_sombras.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_28 (Danza sin fin); data/armas.json:wpn_sombra.evo (Corte de las Sombras) |
| `assets/sprites/iconos/curacion.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_00 (Segundo Aliento); data/arboles_antiguo.json:hero_kaela.nodos.kae_z0_06 (Venda rápida); data/arboles_antiguo.json:hero_ignar.nodos.ign_b12_4 (Antídoto) (+4) |
| `assets/sprites/iconos/daga.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_4 (Punta untada); data/arboles_antiguo.json:hero_ignar.nodos.ign_t2_2 (Cuchillo de zapador); data/armas.json:wpn_dagas (Abanico de Dagas) |
| `assets/sprites/iconos/disco.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_disco (Disco Rebotador) |
| `assets/sprites/iconos/egida.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_z0_11 (Égida de guerra); data/arboles_antiguo.json:hero_kaela.nodos.kae_z0_09 (Reserva de hierro); data/arboles_antiguo.json:hero_ignar.nodos.ign_z1_00 (Escudo de costra) (+10) |
| `assets/sprites/iconos/espada.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N07 (Mutación: Tajo Amplio / Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M02-N07 (Mutación: Égida de Espinas / Baluarte móvil); data/arboles.json:hero_kaela.nodos.KAE-VAN-M03-N07 (Mutación: Onda Sísmica / Muro de choque) (+196) |
| `assets/sprites/iconos/espada_roja.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_15 (Tajo sangrante); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_11 (Filo triple); data/arboles_antiguo.json:hero_kaela.nodos.kae_m1_10 (Filo) (+4) |
| `assets/sprites/iconos/espinas.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_01 (Contragolpe); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_20 (Represalia); data/arboles_antiguo.json:hero_kaela.nodos.kae_z0_19 (Escarmiento) (+8) |
| `assets/sprites/iconos/esquirla.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/iconos/fenix.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_z0_14 (Último muro); data/arboles_antiguo.json:hero_morvan.nodos.mor_pn5p0 (Última voluntad); data/arboles_antiguo.json:hero_morvan.nodos.mor_pn4p0 (No muerto) (+2) |
| `assets/sprites/iconos/fin_dias.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b02_7 (Reacción en cadena); data/armas.json:wpn_meteoro.evo (Fin de los Días) |
| `assets/sprites/iconos/flecha.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_02 (Pólvora fina); data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_08 (Pólvora fina); data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_14 (Pólvora fina) (+17) |
| `assets/sprites/iconos/flecha_estelar.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_6b (Flecha triple); data/arboles_antiguo.json:hero_sylva.nodos.syl_z1_03 (Tiro mortal); data/armas.json:wpn_flecha.evo (Constelación) |
| `assets/sprites/iconos/frasco.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_h0_2 (Gas inflamable); data/arboles_antiguo.json:hero_ignar.nodos.ign_t1_0 (Toxina); data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_0 (Salpicadura) (+25) |
| `assets/sprites/iconos/fuego_flecha.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b02_4 (Saeta gruesa); data/arboles_antiguo.json:hero_ignar.nodos.ign_t0_0 (Ascua); data/arboles_antiguo.json:hero_ignar.nodos.ign_b02_1 (Ascua) (+15) |
| `assets/sprites/iconos/grimorio.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_12 (Poder); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_17 (Poder); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_10 (Poder) (+22) |
| `assets/sprites/iconos/grimorio_prohibido.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_grimorio.evo (Grimorio Prohibido) |
| `assets/sprites/iconos/guante.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_guante (Guante del Titán) |
| `assets/sprites/iconos/hab_instante.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_vesna.nodos.ves_raiz (Origen); data/arboles_antiguo.json:hero_vesna.nodos.ves_e0b_10 (Instante seguro); data/arboles_antiguo.json:hero_vesna.nodos.ves_h1_8 (Relámpagos) (+6) |
| `assets/sprites/iconos/hab_llamas.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_raiz (Origen); data/arboles_antiguo.json:hero_ignar.nodos.ign_b00_4 (Suelo ardiente); data/arboles_antiguo.json:hero_ignar.nodos.ign_b01_5 (Doble andanada) (+4) |
| `assets/sprites/iconos/hab_muro.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.kae_raiz (Origen); data/arboles.json:hero_ignar.nodos.ign_raiz (Origen); data/arboles.json:hero_sylva.nodos.syl_raiz (Origen) (+10) |
| `assets/sprites/iconos/hab_pacto.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_raiz (Origen); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp0n5 (Más almas); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp5n4 (Pacto largo) (+5) |
| `assets/sprites/iconos/hab_salto.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_raiz (Origen); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_8b (Salva nutrida); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_11m (Salva Mayor) (+8) |
| `assets/sprites/iconos/halo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_vesna.nodos.ves_e0b_04 (Desbordar); data/armas.json:wpn_disco.evo (Halo Infinito) |
| `assets/sprites/iconos/helice.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_bumeran.evo (Hélice Lunar) |
| `assets/sprites/iconos/hielo_aura.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp6n4 (Aliento frío); data/arboles_antiguo.json:hero_morvan.nodos.mor_z1_13 (Frío en los huesos); data/arboles_antiguo.json:hero_vesna.nodos.ves_e2a_08 (Toque helado) (+5) |
| `assets/sprites/iconos/huella.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_19 (Marcha triunfal); data/arboles_antiguo.json:hero_kaela.nodos.kae_z1_02 (Rompefilas); data/arboles_antiguo.json:hero_ignar.nodos.ign_x2_2 (Golpe y fuga) (+7) |
| `assets/sprites/iconos/iman.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_1 (Olfato); data/arboles_antiguo.json:hero_ignar.nodos.ign_l12_2 (Olfato); data/arboles_antiguo.json:hero_ignar.nodos.ign_b11_6 (Olfato) (+11) |
| `assets/sprites/iconos/jauria.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_10 (Cuarteadora); data/arboles_antiguo.json:hero_morvan.nodos.mor_pn1n1 (Lazo fuerte); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1n2 (Zarpas) (+3) |
| `assets/sprites/iconos/lanza.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_10 (Brazo largo); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_11 (Brazo largo); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_15 (Brazo largo) (+13) |
| `assets/sprites/iconos/lanza_alba.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_c1_10b (Un solo tiro); data/arboles_antiguo.json:hero_sylva.nodos.syl_c1_11m (Aguja Ancla); data/arboles_antiguo.json:hero_sylva.nodos.syl_c1_11m.firma (Aguja Ancla) (+1) |
| `assets/sprites/iconos/latigo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_latigo (Látigo de Zarzas) |
| `assets/sprites/iconos/lente.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m1_11 (Amplitud); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_13 (Amplitud); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_17 (Amplitud) (+18) |
| `assets/sprites/iconos/lobo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp2n5 (Manada veloz); data/arboles_antiguo.json:hero_morvan.nodos.mor_pn2n2 (Uno más); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp0n1 (Vínculo) (+14) |
| `assets/sprites/iconos/magnetico.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_iman.evo (Corazón Magnético) |
| `assets/sprites/iconos/mano_ganadora.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_11 (Titán); data/armas.json:wpn_baraja.evo (Mano Ganadora) |
| `assets/sprites/iconos/manto.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_20 (Reflejos); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_21 (Reflejos); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_25 (Reflejos) (+23) |
| `assets/sprites/iconos/mascara.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_00 (Filtro); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_01 (Filtro); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_05 (Filtro) (+12) |
| `assets/sprites/iconos/mascara_demonio.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_21 (Berserker); data/pasivas.json:pas_mascara.evo (Máscara del Dragón) |
| `assets/sprites/iconos/mat_reliquia.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/iconos/meteoro.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b02_2 (Saetas explosivas); data/armas.json:wpn_meteoro (Lluvia de Meteoros) |
| `assets/sprites/iconos/mil_dagas.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_h1_2 (Daga untada); data/arboles_antiguo.json:hero_ignar.nodos.ign_b20_2 (Puñalada); data/arboles_antiguo.json:hero_sylva.nodos.syl_c0_9a (Tormenta de agujas) (+1) |
| `assets/sprites/iconos/mina.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_h0_5 (Barril mixto); data/arboles_antiguo.json:hero_ignar.nodos.ign_b00_2 (Minas al paso); data/arboles_antiguo.json:hero_ignar.nodos.ign_h2_2 (Cebo) (+5) |
| `assets/sprites/iconos/mirada.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_12 (Fuego cruzado); data/arboles_antiguo.json:hero_ignar.nodos.ign_z2_10 (Distancia segura); data/arboles_antiguo.json:hero_sylva.nodos.syl_c1_8b (Blanco herido) (+8) |
| `assets/sprites/iconos/nucleo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/iconos/obelisco.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_vesna.nodos.ves_e1b_13 (Poste Vivo); data/arboles_antiguo.json:hero_vesna.nodos.ves_e1b_13.firma (Poste Vivo); data/armas.json:wpn_totem.evo (Obelisco de Guerra) |
| `assets/sprites/iconos/ojo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_23 (Ojo asesino); data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_20 (Precisión); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_22 (Precisión) (+32) |
| `assets/sprites/iconos/ojo_titan.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_08 (Coloso); data/pasivas.json:pas_lente.evo (Ojo del Titán) |
| `assets/sprites/iconos/orbe_fuego.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_orbes (Orbes de Brasa) |
| `assets/sprites/iconos/oro.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b20_1 (Botín); data/arboles_antiguo.json:hero_ignar.nodos.ign_l22_2 (Botín); data/arboles_antiguo.json:hero_ignar.nodos.ign_b21_6 (Botín) (+7) |
| `assets/sprites/iconos/pacto.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_reliquia.evo (Pacto Eterno) |
| `assets/sprites/iconos/placa.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N05 (Técnica: Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M01-N06 (Maestría: Guardia de acero); data/arboles.json:hero_kaela.nodos.KAE-VAN-M02-N05 (Técnica: Baluarte móvil) (+401) |
| `assets/sprites/iconos/plaga.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_t1_2 (Dosis doble); data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_2 (Contagio); data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_7 (Peste) (+8) |
| `assets/sprites/iconos/prisma.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp2p0 (Mezcla); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1p2 (Arcano); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp4n1 (Arcano) (+6) |
| `assets/sprites/iconos/prisma_eterno.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_rayo.evo (Prisma Eterno) |
| `assets/sprites/iconos/prisma_rayo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_vesna.nodos.ves_e1a_02 (Conductora); data/arboles_antiguo.json:hero_vesna.nodos.ves_e1a_04 (Cadena larga); data/armas.json:wpn_rayo (Rayo Prismático) |
| `assets/sprites/iconos/raiz.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_00 (Savia); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_02 (Savia); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_06 (Savia) (+33) |
| `assets/sprites/iconos/rayo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_sylva.nodos.syl_z0_12 (Flechas cargadas); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp3n2 (Bestias cargadas); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1p1 (Voltaje) (+30) |
| `assets/sprites/iconos/reina.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp6n5 (Señor de la manada); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp5n3 (Colmena Muda); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp5n3.firma (Colmena Muda) (+1) |
| `assets/sprites/iconos/reliquia.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_reliquia (Reliquia del Pacto) |
| `assets/sprites/iconos/reloj.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_03 (Formación); data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_21 (Frenesí contenido); data/arboles_antiguo.json:hero_kaela.nodos.kae_m1_21 (Ritmo) (+39) |
| `assets/sprites/iconos/savia.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_raiz.evo (Savia Eterna) |
| `assets/sprites/iconos/segundero.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_14 (Constancia); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_18 (Constancia); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_12 (Constancia) (+21) |
| `assets/sprites/iconos/seismo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_14 (Ondas de choque); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_18 (Epicentro); data/arboles_antiguo.json:hero_kaela.nodos.kae_m2_10 (Onda) (+16) |
| `assets/sprites/iconos/sello.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/armas.json:wpn_marca (Muñeco del Verdugo) |
| `assets/sprites/iconos/sentencia.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_23 (Ejecutora); data/arboles_antiguo.json:hero_ignar.nodos.ign_b21_7 (Ejecución); data/arboles_antiguo.json:hero_sylva.nodos.syl_c1_6a (Ejecutora) (+3) |
| `assets/sprites/iconos/singularidad.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp6n3 (Inestable); data/arboles_antiguo.json:hero_morvan.nodos.mor_z1_02 (Implosión); data/arboles_antiguo.json:hero_vesna.nodos.ves_e2a_12 (Fuera del Tiempo) (+1) |
| `assets/sprites/iconos/sol.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b01_7 (Mecha); data/arboles_antiguo.json:hero_ignar.nodos.ign_b01_7.firma (Mecha); data/armas.json:wpn_bola.evo (Sol Moribundo) |
| `assets/sprites/iconos/sombra.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_21 (Doble filo); data/arboles_antiguo.json:hero_ignar.nodos.ign_b20_7 (Fantasma); data/arboles_antiguo.json:hero_ignar.nodos.ign_z2_00 (Sombra veloz) (+4) |
| `assets/sprites/iconos/tes_ancla.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_ancla (Bola de Preso) |
| `assets/sprites/iconos/tes_calavera.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pn5n1 (Cadáveres inestables); data/tesoros.json:tes_calavera (Calavera Hambrienta) |
| `assets/sprites/iconos/tes_caliz.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_caliz (Puñal Sediento) |
| `assets/sprites/iconos/tes_caracola.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_caracola (Abanico del Trueno) |
| `assets/sprites/iconos/tes_corona.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_corona (Coraza del Cazarreyes) |
| `assets/sprites/iconos/tes_cuerno.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_cuerno (Cuerno de Caza) |
| `assets/sprites/iconos/tes_escama.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_escama (Escama de Dragón) |
| `assets/sprites/iconos/tes_espejo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_06 (Rebote); data/tesoros.json:tes_espejo (Espejo Quebrado) |
| `assets/sprites/iconos/tes_fortuna.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_fortuna (Anillo de la Fortuna) |
| `assets/sprites/iconos/tes_fruta.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_fruta (Manzana de la Vida) |
| `assets/sprites/iconos/tes_gong.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_13 (Quebrantahuesos); data/arboles_antiguo.json:hero_vesna.nodos.ves_e2b_13 (Punto muerto); data/tesoros.json:tes_gong (Gong de Guerra) |
| `assets/sprites/iconos/tes_guante.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_guante (Guantes de Ladrón) |
| `assets/sprites/iconos/tes_lagrima.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_lagrima (Lágrima de Invierno) |
| `assets/sprites/iconos/tes_linterna.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_z2_07 (Almas en pena); data/tesoros.json:tes_linterna (Linterna de Almas) |
| `assets/sprites/iconos/tes_mapa.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_mapa (Mapa Estelar) |
| `assets/sprites/iconos/tes_vendaje.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/tesoros.json:tes_vendaje (Túnica Eterna) |
| `assets/sprites/iconos/tomo.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_24 (Saber); data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_28 (Saber); data/arboles_antiguo.json:hero_kaela.nodos.kae_m6_22 (Saber) (+16) |
| `assets/sprites/iconos/tormenta.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pp3p3 (Cielo roto); data/arboles_antiguo.json:hero_vesna.nodos.ves_e1b_04 (Descarga doble); data/arboles_antiguo.json:hero_vesna.nodos.ves_e1a_12 (Tormenta perpetua) (+5) |
| `assets/sprites/iconos/tormenta_fuego.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b01_2 (Carga triple); data/arboles_antiguo.json:hero_ignar.nodos.ign_b11_7 (Estela química); data/armas.json:wpn_saeta.evo (Infierno Guiado) |
| `assets/sprites/iconos/totem.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_vesna.nodos.ves_e1a_10 (Torretas); data/armas.json:wpn_totem (Tótem de Tormenta) |
| `assets/sprites/iconos/trebol.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b11_1 (Suerte); data/arboles_antiguo.json:hero_ignar.nodos.ign_b11_4 (Suerte); data/arboles_antiguo.json:hero_ignar.nodos.ign_b12_6 (Suerte) (+10) |
| `assets/sprites/iconos/trebol_dorado.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/pasivas.json:pas_trebol.evo (Amuleto Dorado) |
| `assets/sprites/iconos/vampiro.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_24 (Sangre caliente); data/arboles_antiguo.json:hero_kaela.nodos.kae_m3_21 (Sed); data/arboles_antiguo.json:hero_kaela.nodos.kae_m4_25 (Sed) (+15) |
| `assets/sprites/iconos/ventisca.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_vesna.nodos.ves_e2a_10 (Escarcha viva); data/arboles_antiguo.json:hero_vesna.nodos.ves_e2c_11 (Ojo del huracán); data/arboles_antiguo.json:hero_vesna.nodos.ves_z2_13 (Ventisca breve) (+1) |
| `assets/sprites/iconos/vortice.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_morvan.nodos.mor_pn1p5 (Onda arcana); data/arboles_antiguo.json:hero_morvan.nodos.mor_z1_07 (Nova arcana); data/armas.json:wpn_vortice (Vórtice) (+16) |
| `assets/sprites/iconos/zarza.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/arboles_antiguo.json:hero_ignar.nodos.ign_b11_5 (Cosecha amarga); data/arboles_antiguo.json:hero_morvan.nodos.mor_pn4n2 (Carroña); data/armas.json:wpn_latigo.evo (Zarza Devoradora) |
| `assets/sprites/objetos/altar_fedhas.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.secreto (El santuario de las mariposas) |
| `assets/sprites/objetos/altar_makhleb_flame_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar.secreto (Los faros helados) |
| `assets/sprites/objetos/altar_vehumet.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.secreto (Los cuatro sellos) |
| `assets/sprites/objetos/block_of_ice.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.pieza.sprites[0]; data/lugares.json:plt_nivara.pieza.bajos[0]; data/mapas.json:map_glaciar.obstaculos[0] (+1) |
| `assets/sprites/objetos/block_of_ice_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.pieza.sprites[1]; data/mapas.json:map_glaciar.obstaculos[2]; data/planetas.json:plt_nivara.tema.adornos[1] |
| `assets/sprites/objetos/boulder.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.pieza.sprites[3]; data/lugares.json:plt_ashkar.pieza.bajos[0]; data/lugares.json:plt_pirrax.vista.sprites[0] (+5) |
| `assets/sprites/objetos/bush_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.bajos[0]; data/lugares.json:plt_nemora.pieza.bajos[0]; data/mapas.json:map_bosque.adorno[0] (+1) |
| `assets/sprites/objetos/bush_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.bajos[1]; data/mapas.json:map_bosque.adorno[1]; data/planetas.json:plt_nemora.tema.adornos[3] |
| `assets/sprites/objetos/bush_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.bajos[2]; data/lugares.json:plt_nemora.pieza.bajos[1]; data/mapas.json:map_pantano.adorno[0] |
| `assets/sprites/objetos/butterfly_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/objetos/chest_2_closed.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/objetos/chilling_statue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar.obstaculos[1]; data/planetas.json:plt_nivara.tema.adornos[2] |
| `assets/sprites/objetos/crumbled_column_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.pieza.sprites[0]; data/mapas.json:map_desierto.obstaculos[0]; data/planetas.json:plt_ashkar.tema.adornos[0] |
| `assets/sprites/objetos/crumbled_column_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.obstaculos[0]; data/planetas.json:plt_kerion.tema.adornos[0] |
| `assets/sprites/objetos/crumbled_column_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.pieza.sprites[1]; data/mapas.json:map_desierto.obstaculos[1]; data/planetas.json:plt_ashkar.tema.adornos[1] |
| `assets/sprites/objetos/crumbled_column_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.obstaculos[1]; data/planetas.json:plt_kerion.tema.adornos[1] |
| `assets/sprites/objetos/deathcap.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_lodara.pieza.bajos[0]; data/mapas.json:map_pantano.adorno[1]; data/planetas.json:plt_nemora.tema.adornos[4] (+1) |
| `assets/sprites/objetos/dry_fountain.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.adorno[0] |
| `assets/sprites/objetos/granite_statue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.obstaculos[1]; data/planetas.json:plt_osaria.tema.adornos[2] |
| `assets/sprites/objetos/granite_stump_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.obstaculos[2] |
| `assets/sprites/objetos/granite_stump_old.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.pieza.sprites[2]; data/mapas.json:map_volcan.obstaculos[1] |
| `assets/sprites/objetos/mangrove_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.sprites[0]; data/lugares.json:plt_lodara.vista.sprites[0]; data/lugares.json:plt_lodara.pieza.sprites[0] (+2) |
| `assets/sprites/objetos/mangrove_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.sprites[2]; data/lugares.json:plt_lodara.vista.sprites[1]; data/lugares.json:plt_lodara.pieza.sprites[1] (+2) |
| `assets/sprites/objetos/mangrove_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.sprites[1]; data/lugares.json:plt_nemora.pieza.sprites[1]; data/lugares.json:plt_lodara.vista.sprites[2] (+4) |
| `assets/sprites/objetos/obelisk.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.pieza.sprites[2]; data/mapas.json:map_abismo.obstaculos[1]; data/planetas.json:plt_kerion.tema.adornos[3] |
| `assets/sprites/objetos/pillar_of_salt.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.pieza.bajos[1]; data/mapas.json:map_glaciar.adorno[0] |
| `assets/sprites/objetos/sarcophagus_open.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.adorno[0]; data/planetas.json:plt_osaria.tema.adornos[3] |
| `assets/sprites/objetos/spooky_statue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.adorno[0] |
| `assets/sprites/objetos/statue_angel.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.obstaculos[0]; data/planetas.json:plt_osaria.tema.adornos[0] |
| `assets/sprites/objetos/statue_demonic_bust.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.adorno[0]; data/planetas.json:plt_pirrax.tema.adornos[1] |
| `assets/sprites/objetos/statue_orb.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.obstaculos[2]; data/planetas.json:plt_kerion.tema.adornos[4] |
| `assets/sprites/objetos/statue_sword.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.obstaculos[2]; data/planetas.json:plt_kerion.tema.adornos[2] |
| `assets/sprites/objetos/statue_wraith.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.obstaculos[2]; data/planetas.json:plt_osaria.tema.adornos[1] |
| `assets/sprites/objetos/tree_1_lightred.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.pieza.sprites[0]; data/mapas.json:map_bosque.obstaculos[2]; data/planetas.json:plt_nemora.tema.adornos[1] |
| `assets/sprites/objetos/tree_1_yellow.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.vista.sprites[3]; data/mapas.json:map_bosque.obstaculos[0]; data/planetas.json:plt_nemora.tema.adornos[0] |
| `assets/sprites/objetos/tree_2_yellow.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.obstaculos[1] |
| `assets/sprites/objetos/zot_pillar.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.obstaculos[0] |
| `assets/sprites/suelo/black_cobalt_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_kerion.suelo.b.t[0]; data/mapas.json:map_abismo.suelo_alt[0]; data/planetas.json:plt_kerion.tema.suelo.b.t[0] |
| `assets/sprites/suelo/black_cobalt_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_kerion.suelo.b.t[1]; data/mapas.json:map_abismo.suelo_alt[1]; data/planetas.json:plt_kerion.tema.suelo.b.t[1] |
| `assets/sprites/suelo/black_cobalt_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_kerion.suelo.b.t[2]; data/mapas.json:map_abismo.suelo_alt[2]; data/planetas.json:plt_kerion.tema.suelo.b.t[2] |
| `assets/sprites/suelo/black_cobalt_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.suelo_alt[3]; data/planetas.json:plt_kerion.tema.suelo.b.t[3] |
| `assets/sprites/suelo/bog_green_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_pantano.detalle[0] |
| `assets/sprites/suelo/cobble_blood_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.suelo[0] |
| `assets/sprites/suelo/cobble_blood_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.suelo[1] |
| `assets/sprites/suelo/cobble_blood_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.suelo[2] |
| `assets/sprites/suelo/cobble_blood_4_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.suelo[3] |
| `assets/sprites/suelo/demonic_red_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.detalle[0] |
| `assets/sprites/suelo/demonic_red_5.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.detalle[1] |
| `assets/sprites/suelo/etched_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.detalle[1] |
| `assets/sprites/suelo/floor_nerves_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.suelo[0] |
| `assets/sprites/suelo/floor_nerves_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.suelo[1] |
| `assets/sprites/suelo/floor_nerves_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.suelo[2] |
| `assets/sprites/suelo/floor_nerves_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo.suelo[3] |
| `assets/sprites/suelo/floor_sand_rock_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.detalle[0] |
| `assets/sprites/suelo/floor_sand_stone_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.detalle[1] |
| `assets/sprites/suelo/floor_sand_stone_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.detalle[2] |
| `assets/sprites/suelo/frozen_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.fondo.t[0]; data/mapas.json:map_glaciar.detalle[0]; data/planetas.json:plt_nivara.tema.suelo.pasillo.t[0] |
| `assets/sprites/suelo/frozen_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar.detalle[1]; data/planetas.json:plt_nivara.tema.suelo.pasillo.t[1] |
| `assets/sprites/suelo/frozen_8.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar.detalle[2]; data/planetas.json:plt_nivara.tema.suelo.pasillo.t[2] |
| `assets/sprites/suelo/grass0-dirt-mix_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.suelo.pasillo.t[0]; data/planetas.json:plt_nemora.tema.suelo.pasillo.t[0] |
| `assets/sprites/suelo/grass0-dirt-mix_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.suelo.pasillo.t[1]; data/planetas.json:plt_nemora.tema.suelo.pasillo.t[1] |
| `assets/sprites/suelo/grass_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.fondo.t[0]; data/mapas.json:map_bosque.suelo[0]; data/planetas.json:plt_nemora.tema.suelo.a.t[0] (+1) |
| `assets/sprites/suelo/grass_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.suelo[1]; data/planetas.json:plt_nemora.tema.suelo.a.t[1] |
| `assets/sprites/suelo/grass_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.suelo[2]; data/planetas.json:plt_nemora.tema.suelo.a.t[2] |
| `assets/sprites/suelo/grass_flowers_blue_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.detalle[0] |
| `assets/sprites/suelo/grass_flowers_red_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.detalle[1] |
| `assets/sprites/suelo/grass_flowers_yellow_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque.detalle[2] |
| `assets/sprites/suelo/green_bones_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.detalle[0] |
| `assets/sprites/suelo/green_bones_5.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.detalle[1] |
| `assets/sprites/suelo/grey_dirt_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.suelo.a.t[0]; data/mapas.json:map_cementerio.suelo[0]; data/planetas.json:plt_osaria.tema.suelo.a.t[0] (+1) |
| `assets/sprites/suelo/grey_dirt_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.suelo.a.t[1]; data/mapas.json:map_cementerio.suelo[1]; data/planetas.json:plt_osaria.tema.suelo.a.t[1] |
| `assets/sprites/suelo/grey_dirt_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.suelo.a.t[2]; data/mapas.json:map_cementerio.suelo[2]; data/planetas.json:plt_osaria.tema.suelo.a.t[2] (+1) |
| `assets/sprites/suelo/grey_dirt_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio.suelo[3]; data/planetas.json:plt_osaria.tema.suelo.a.t[3] |
| `assets/sprites/suelo/ice_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.suelo.pasillo.t[0]; data/mapas.json:map_glaciar.suelo[0]; data/planetas.json:plt_nivara.tema.suelo.a.t[0] |
| `assets/sprites/suelo/ice_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.suelo.pasillo.t[1]; data/mapas.json:map_glaciar.suelo[1]; data/planetas.json:plt_nivara.tema.suelo.a.t[1] |
| `assets/sprites/suelo/ice_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar.suelo[2]; data/planetas.json:plt_nivara.tema.suelo.a.t[2] |
| `assets/sprites/suelo/ice_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar.suelo[3]; data/planetas.json:plt_nivara.tema.suelo.a.t[3] |
| `assets/sprites/suelo/lava_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.fondo.t[0]; data/lugares.json:plt_pirrax.charca.t[0] |
| `assets/sprites/suelo/lava_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.charca.t[1] |
| `assets/sprites/suelo/lava_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/suelo/lava_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/suelo/moss_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_lodara.suelo.a.t[0]; data/mapas.json:map_pantano.suelo_alt[0]; data/planetas.json:plt_lodara.tema.suelo.a.t[0] |
| `assets/sprites/suelo/moss_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_lodara.suelo.a.t[1]; data/mapas.json:map_pantano.suelo_alt[1]; data/mapas.json:map_pantano.detalle[1] (+1) |
| `assets/sprites/suelo/moss_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_lodara.suelo.a.t[2]; data/mapas.json:map_pantano.suelo_alt[2]; data/planetas.json:plt_lodara.tema.suelo.a.t[2] |
| `assets/sprites/suelo/moss_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_lodara.suelo.a.t[3]; data/mapas.json:map_pantano.suelo_alt[3]; data/planetas.json:plt_lodara.tema.suelo.a.t[3] |
| `assets/sprites/suelo/mud_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_pantano.suelo[0]; data/mapas.json:map_pantano.detalle[2]; data/planetas.json:plt_lodara.tema.suelo.a.t[4] (+1) |
| `assets/sprites/suelo/mud_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_pantano.suelo[1]; data/planetas.json:plt_lodara.tema.suelo.pasillo.t[1] |
| `assets/sprites/suelo/mud_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_pantano.suelo[2]; data/planetas.json:plt_lodara.tema.suelo.pasillo.t[2] |
| `assets/sprites/suelo/mud_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_pantano.suelo[3]; data/planetas.json:plt_lodara.tema.suelo.pasillo.t[3] |
| `assets/sprites/suelo/rect_gray_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_osaria.suelo.a.t[0]; data/lugares.json:plt_osaria.suelo.pasillo.t[0]; data/lugares.json:plt_kerion.suelo.a.t[0] (+9) |
| `assets/sprites/suelo/rect_gray_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_osaria.suelo.a.t[1]; data/lugares.json:plt_kerion.suelo.a.t[1]; data/lugares.json:plt_pirrax.suelo.b.t[1] (+8) |
| `assets/sprites/suelo/rect_gray_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_kerion.suelo.pasillo.t[0]; data/mapas.json:map_ruinas.suelo_alt[2]; data/planetas.json:plt_nemora.tema.suelo.b.t[2] (+6) |
| `assets/sprites/suelo/rect_gray_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_osaria.suelo.a.t[2]; data/mapas.json:map_ruinas.suelo_alt[3]; data/planetas.json:plt_ashkar.tema.suelo.b.t[2] (+3) |
| `assets/sprites/suelo/rough_red_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.detalle[0]; data/planetas.json:plt_pirrax.tema.suelo.pasillo.t[0] |
| `assets/sprites/suelo/rough_red_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.detalle[1]; data/planetas.json:plt_pirrax.tema.suelo.pasillo.t[1] |
| `assets/sprites/suelo/sand_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.fondo.t[0]; data/mapas.json:map_desierto.suelo[0]; data/planetas.json:plt_ashkar.tema.suelo.a.t[0] |
| `assets/sprites/suelo/sand_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.suelo[1]; data/planetas.json:plt_ashkar.tema.suelo.a.t[1]; data/planetas.json:plt_ashkar.tema.suelo.pasillo.t[1] |
| `assets/sprites/suelo/sand_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.suelo[2]; data/planetas.json:plt_ashkar.tema.suelo.a.t[2] |
| `assets/sprites/suelo/sand_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto.suelo[3]; data/planetas.json:plt_ashkar.tema.suelo.a.t[3] |
| `assets/sprites/suelo/sand_5.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.charca.t[0]; data/mapas.json:map_desierto.suelo[4]; data/planetas.json:plt_ashkar.tema.suelo.pasillo.t[0] |
| `assets/sprites/suelo/sigil_circle.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas.detalle[0] |
| `assets/sprites/suelo/swamp_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/suelo/swamp_1_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/suelo/swamp_2_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/suelo/swamp_3_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | — |
| `assets/sprites/suelo/volcanic_floor_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.suelo[0]; data/planetas.json:plt_pirrax.tema.suelo.a.t[0] |
| `assets/sprites/suelo/volcanic_floor_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.suelo[1]; data/planetas.json:plt_pirrax.tema.suelo.a.t[1] |
| `assets/sprites/suelo/volcanic_floor_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.suelo[2]; data/planetas.json:plt_pirrax.tema.suelo.a.t[2] |
| `assets/sprites/suelo/volcanic_floor_3.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.suelo[3]; data/planetas.json:plt_pirrax.tema.suelo.a.t[3] |
| `assets/sprites/suelo/volcanic_floor_4.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_volcan.suelo[4] |

#### REUTILIZABLE (145)

| Archivo | Medida | Fotogr. | Autor | Licencia | Usado por |
|---|---|---|---|---|---|
| `assets/audio/musica/.gitkeep` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/abismo.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/bosque.wav` | — | — | propio (síntesis) | del proyecto | data/jefes.json:fin_leshy.fases[0].patrones[0][0]; data/jefes.json:fin_leshy.fases[1].patrones[0][0]; data/jefes.json:fin_leshy.fases[2].patrones[0][0] |
| `assets/audio/musica/cementerio.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/desierto.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/glaciar.wav` | — | — | propio (síntesis) | del proyecto | data/jefes.json:fin_dragon_hielo.fases[0].patrones[0][0]; data/jefes.json:fin_dragon_hielo.fases[1].patrones[0][0]; data/jefes.json:fin_dragon_hielo.fases[2].patrones[0][0] |
| `assets/audio/musica/jefe.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/menu.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/pantano.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/ruinas.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/musica/volcan.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/.gitkeep` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/boton.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/comprar.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/curacion.wav` | — | — | propio (síntesis) | del proyecto | data/arboles_antiguo.json:hero_kaela.nodos.kae_m5_00 (Segundo Aliento); data/arboles_antiguo.json:hero_kaela.nodos.kae_z0_06 (Venda rápida); data/arboles_antiguo.json:hero_ignar.nodos.ign_b12_4 (Antídoto) (+4) |
| `assets/audio/sonidos/derrota.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/disparo.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/disparo_enemigo.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/elegir.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/escudo.wav` | — | — | propio (síntesis) | del proyecto | data/filtros_arbol.json:Escudo.hab[0] |
| `assets/audio/sonidos/evolucion.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/explosion.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/flecha.wav` | — | — | propio (síntesis) | del proyecto | data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_02 (Pólvora fina); data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_08 (Pólvora fina); data/arboles_antiguo.json:hero_ignar.nodos.ign_z0_14 (Pólvora fina) (+17) |
| `assets/audio/sonidos/frasco.wav` | — | — | propio (síntesis) | del proyecto | data/arboles_antiguo.json:hero_ignar.nodos.ign_h0_2 (Gas inflamable); data/arboles_antiguo.json:hero_ignar.nodos.ign_t1_0 (Toxina); data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_0 (Salpicadura) (+25) |
| `assets/audio/sonidos/gema.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/golpe_jugador.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/golpe_suelo.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/habilidad.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/haz.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/iman.wav` | — | — | propio (síntesis) | del proyecto | data/arboles_antiguo.json:hero_ignar.nodos.ign_b10_1 (Olfato); data/arboles_antiguo.json:hero_ignar.nodos.ign_l12_2 (Olfato); data/arboles_antiguo.json:hero_ignar.nodos.ign_b11_6 (Olfato) (+11) |
| `assets/audio/sonidos/impacto.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/jefe_muere.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/lanzar.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/laser.wav` | — | — | propio (síntesis) | del proyecto | data/jefes.json:alm_madre.extra[0][0]; data/jefes.json:alm_oraculo.extra[0][0]; data/jefes.json:alm_silencio.extra[0][0] (+14) |
| `assets/audio/sonidos/muerte.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/nivel.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/rayo.wav` | — | — | propio (síntesis) | del proyecto | data/arboles_antiguo.json:hero_sylva.nodos.syl_z0_12 (Flechas cargadas); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp3n2 (Bestias cargadas); data/arboles_antiguo.json:hero_morvan.nodos.mor_pp1p1 (Voltaje) (+30) |
| `assets/audio/sonidos/rugido.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/secreto.wav` | — | — | propio (síntesis) | del proyecto | data/dificultades.json:dificultades[3].rasgos[3]; data/dificultades.json:dificultades[4].rasgos[3] |
| `assets/audio/sonidos/sello.wav` | — | — | propio (síntesis) | del proyecto | data/armas.json:wpn_marca (Muñeco del Verdugo) |
| `assets/audio/sonidos/tajo.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/victoria.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/viento.wav` | — | — | propio (síntesis) | del proyecto | — |
| `assets/audio/sonidos/vortice.wav` | — | — | propio (síntesis) | del proyecto | data/arboles_antiguo.json:hero_morvan.nodos.mor_pn1p5 (Onda arcana); data/arboles_antiguo.json:hero_morvan.nodos.mor_z1_07 (Nova arcana); data/armas.json:wpn_vortice (Vórtice) (+16) |
| `assets/sprites/campana/losas.png` | 640×704 | 1 | ZiNGOT | CC-BY 3.0/4.0 | — |
| `assets/sprites/criaturas/aln_avispa.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_avispa (Avispa Violeta); data/planetas.json:plt_vharos.persecucion.grupo[1][0]; data/planetas.json:plt_vharos.salas.R3.residentes[0][0] (+7) |
| `assets/sprites/criaturas/aln_avispa_1.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_avispa (Avispa Violeta); data/planetas.json:plt_vharos.persecucion.grupo[1][0]; data/planetas.json:plt_vharos.salas.R3.residentes[0][0] (+7) |
| `assets/sprites/criaturas/aln_avispa_2.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_avispa (Avispa Violeta); data/planetas.json:plt_vharos.persecucion.grupo[1][0]; data/planetas.json:plt_vharos.salas.R3.residentes[0][0] (+7) |
| `assets/sprites/criaturas/aln_avispa_3.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_avispa (Avispa Violeta); data/planetas.json:plt_vharos.persecucion.grupo[1][0]; data/planetas.json:plt_vharos.salas.R3.residentes[0][0] (+7) |
| `assets/sprites/criaturas/aln_cieno.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_cieno (Cieno Pensante); data/planetas.json:plt_vharos.salas.R5.residentes[2][0]; data/planetas.json:plt_vharos.salas.R7.encuentro.oleadas[2][2][0] |
| `assets/sprites/criaturas/aln_cieno_1.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_cieno (Cieno Pensante); data/planetas.json:plt_vharos.salas.R5.residentes[2][0]; data/planetas.json:plt_vharos.salas.R7.encuentro.oleadas[2][2][0] |
| `assets/sprites/criaturas/aln_cieno_2.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_cieno (Cieno Pensante); data/planetas.json:plt_vharos.salas.R5.residentes[2][0]; data/planetas.json:plt_vharos.salas.R7.encuentro.oleadas[2][2][0] |
| `assets/sprites/criaturas/aln_colono.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_colono (Colono Vacío); data/planetas.json:plt_vharos.persecucion.grupo[2][0]; data/planetas.json:plt_vharos.salas.R1.segunda[1][0] (+6) |
| `assets/sprites/criaturas/aln_colono_1.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_colono (Colono Vacío); data/planetas.json:plt_vharos.persecucion.grupo[2][0]; data/planetas.json:plt_vharos.salas.R1.segunda[1][0] (+6) |
| `assets/sprites/criaturas/aln_colono_2.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_colono (Colono Vacío); data/planetas.json:plt_vharos.persecucion.grupo[2][0]; data/planetas.json:plt_vharos.salas.R1.segunda[1][0] (+6) |
| `assets/sprites/criaturas/aln_larva.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_larva (Larva de Vharos); data/planetas.json:plt_vharos.mecanica.oleada[0]; data/planetas.json:plt_vharos.persecucion.grupo[0][0] (+9) |
| `assets/sprites/criaturas/aln_larva_1.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_larva (Larva de Vharos); data/planetas.json:plt_vharos.mecanica.oleada[0]; data/planetas.json:plt_vharos.persecucion.grupo[0][0] (+9) |
| `assets/sprites/criaturas/aln_larva_2.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_larva (Larva de Vharos); data/planetas.json:plt_vharos.mecanica.oleada[0]; data/planetas.json:plt_vharos.persecucion.grupo[0][0] (+9) |
| `assets/sprites/criaturas/aln_lombriz.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_lombriz (Lombriz Escupidora); data/planetas.json:plt_vharos.salas.R4.residentes[1][0]; data/planetas.json:plt_vharos.salas.R4.segunda[1][0] (+1) |
| `assets/sprites/criaturas/aln_lombriz_1.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_lombriz (Lombriz Escupidora); data/planetas.json:plt_vharos.salas.R4.residentes[1][0]; data/planetas.json:plt_vharos.salas.R4.segunda[1][0] (+1) |
| `assets/sprites/criaturas/aln_lombriz_2.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_lombriz (Lombriz Escupidora); data/planetas.json:plt_vharos.salas.R4.residentes[1][0]; data/planetas.json:plt_vharos.salas.R4.segunda[1][0] (+1) |
| `assets/sprites/criaturas/aln_lombriz_3.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_lombriz (Lombriz Escupidora); data/planetas.json:plt_vharos.salas.R4.residentes[1][0]; data/planetas.json:plt_vharos.salas.R4.segunda[1][0] (+1) |
| `assets/sprites/criaturas/aln_madre.png` | 32×32 | 1 | Gendgi | CC0 | data/jefes.json:alm_madre (La Madre de la Colmena) |
| `assets/sprites/criaturas/aln_madre_1.png` | 32×32 | 1 | Gendgi | CC0 | data/jefes.json:alm_madre (La Madre de la Colmena) |
| `assets/sprites/criaturas/aln_madre_2.png` | 32×32 | 1 | Gendgi | CC0 | data/jefes.json:alm_madre (La Madre de la Colmena) |
| `assets/sprites/criaturas/aln_madre_3.png` | 32×32 | 1 | Gendgi | CC0 | data/jefes.json:alm_madre (La Madre de la Colmena) |
| `assets/sprites/criaturas/aln_madre_4.png` | 32×32 | 1 | Gendgi | CC0 | data/jefes.json:alm_madre (La Madre de la Colmena) |
| `assets/sprites/criaturas/aln_nido.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:nid_vharos (Nido de Vharos); data/enemigos.json:jefe_parte (Parte del jefe); data/enemigos.json:nid_raiz (Raíz Viva) (+4) |
| `assets/sprites/criaturas/aln_nido_1.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:nid_vharos (Nido de Vharos); data/enemigos.json:jefe_parte (Parte del jefe); data/enemigos.json:nid_raiz (Raíz Viva) (+4) |
| `assets/sprites/criaturas/aln_nido_2.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:nid_vharos (Nido de Vharos); data/enemigos.json:jefe_parte (Parte del jefe); data/enemigos.json:nid_raiz (Raíz Viva) (+4) |
| `assets/sprites/criaturas/aln_nido_3.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:nid_vharos (Nido de Vharos); data/enemigos.json:jefe_parte (Parte del jefe); data/enemigos.json:nid_raiz (Raíz Viva) (+4) |
| `assets/sprites/criaturas/aln_ojo.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_ojo (Ojo Centinela); data/planetas.json:plt_vharos.salas.R5.residentes[1][0]; data/planetas.json:plt_vharos.salas.R5.segunda[1][0] (+2) |
| `assets/sprites/criaturas/aln_ojo_1.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_ojo (Ojo Centinela); data/planetas.json:plt_vharos.salas.R5.residentes[1][0]; data/planetas.json:plt_vharos.salas.R5.segunda[1][0] (+2) |
| `assets/sprites/criaturas/aln_ojo_2.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:aln_ojo (Ojo Centinela); data/planetas.json:plt_vharos.salas.R5.residentes[1][0]; data/planetas.json:plt_vharos.salas.R5.segunda[1][0] (+2) |
| `assets/sprites/criaturas/aln_palido.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:eli_palido (Cazador Pálido) |
| `assets/sprites/criaturas/aln_palido_1.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:eli_palido (Cazador Pálido) |
| `assets/sprites/criaturas/aln_palido_2.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/enemigos.json:eli_palido (Cazador Pálido) |
| `assets/sprites/criaturas/aln_rastrero.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_rastrero (Rastrero); data/planetas.json:plt_vharos.salas.R4.residentes[2][0]; data/planetas.json:plt_vharos.salas.R4.segunda[0][0] (+4) |
| `assets/sprites/criaturas/aln_rastrero_1.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_rastrero (Rastrero); data/planetas.json:plt_vharos.salas.R4.residentes[2][0]; data/planetas.json:plt_vharos.salas.R4.segunda[0][0] (+4) |
| `assets/sprites/criaturas/aln_rastrero_2.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_rastrero (Rastrero); data/planetas.json:plt_vharos.salas.R4.residentes[2][0]; data/planetas.json:plt_vharos.salas.R4.segunda[0][0] (+4) |
| `assets/sprites/criaturas/aln_rastrero_3.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_rastrero (Rastrero); data/planetas.json:plt_vharos.salas.R4.residentes[2][0]; data/planetas.json:plt_vharos.salas.R4.segunda[0][0] (+4) |
| `assets/sprites/criaturas/aln_rastrero_4.png` | 32×32 | 1 | Gendgi | CC0 | data/enemigos.json:aln_rastrero (Rastrero); data/planetas.json:plt_vharos.salas.R4.residentes[2][0]; data/planetas.json:plt_vharos.salas.R4.segunda[0][0] (+4) |
| `assets/sprites/criaturas/aln_vigia.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/jefes.json:alm_vigia (El Vigía) |
| `assets/sprites/criaturas/aln_vigia_1.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/jefes.json:alm_vigia (El Vigía) |
| `assets/sprites/criaturas/aln_vigia_2.png` | 32×32 | 1 | Redshrike | CC-BY 3.0 | data/jefes.json:alm_vigia (El Vigía) |
| `assets/sprites/criaturas/ext_medusa.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:pir_chispa (Chispa) |
| `assets/sprites/criaturas/ext_medusa_1.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:pir_chispa (Chispa) |
| `assets/sprites/criaturas/ext_medusa_2.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:pir_chispa (Chispa) |
| `assets/sprites/criaturas/ext_medusa_3.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:pir_chispa (Chispa) |
| `assets/sprites/criaturas/ext_mordedor_g.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:nem_sabueso (Sabueso de Savia) |
| `assets/sprites/criaturas/ext_mordedor_g_1.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:nem_sabueso (Sabueso de Savia) |
| `assets/sprites/criaturas/ext_mordedor_g_2.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:nem_sabueso (Sabueso de Savia) |
| `assets/sprites/criaturas/ext_mordedor_g_3.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:nem_sabueso (Sabueso de Savia) |
| `assets/sprites/criaturas/ext_mordedor_p.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_rata (Mordisco) |
| `assets/sprites/criaturas/ext_mordedor_p_1.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_rata (Mordisco) |
| `assets/sprites/criaturas/ext_mordedor_p_2.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_rata (Mordisco) |
| `assets/sprites/criaturas/ext_mordedor_p_3.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_rata (Mordisco) |
| `assets/sprites/criaturas/ext_orbe.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_saqueador (Orbe Cantor) |
| `assets/sprites/criaturas/ext_orbe_1.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_saqueador (Orbe Cantor) |
| `assets/sprites/criaturas/ext_orbe_2.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_saqueador (Orbe Cantor) |
| `assets/sprites/criaturas/ext_orbe_3.png` | 32×32 | 1 | The_Scientist___ | CC0 | data/enemigos.json:ker_saqueador (Orbe Cantor) |
| `assets/sprites/muro/crystal_wall_lightblue.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_glaciar (Paso del Glaciar) |
| `assets/sprites/muro/hive_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_vharos.por_estilo.colmena.vista.tex[0] |
| `assets/sprites/muro/hive_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_vharos.por_estilo.colmena.vista.tex[1] |
| `assets/sprites/muro/hive_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_vharos.por_estilo.colmena.vista.tex[2] |
| `assets/sprites/muro/lab-metal_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_vharos.pieza.tex[0] |
| `assets/sprites/muro/lair_0_new.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_pantano (Pantano Susurrante) |
| `assets/sprites/muro/metal_wall.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_osaria.pieza.tex[1] |
| `assets/sprites/muro/metal_wall_cracked.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_osaria.pieza.tex[0] |
| `assets/sprites/muro/sandstone_wall_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_desierto (Desierto Olvidado) |
| `assets/sprites/muro/stone_2_gray_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_kerion.vista.tex[0]; data/lugares.json:plt_kerion.pieza.tex[0] |
| `assets/sprites/muro/stone_brick_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_ruinas (Ruinas del Laberinto) |
| `assets/sprites/muro/stone_dark_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_cementerio (Cementerio Maldito) |
| `assets/sprites/muro/volcanic_wall_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.pieza.tex[0]; data/mapas.json:map_volcan (Corazón del Volcán) |
| `assets/sprites/muro/volcanic_wall_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.pieza.tex[1] |
| `assets/sprites/muro/volcanic_wall_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_pirrax.pieza.tex[2] |
| `assets/sprites/muro/wall_flesh_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_abismo (Dimensión Corrupta) |
| `assets/sprites/muro/wall_vines_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/mapas.json:map_bosque (Bosque de las Flores) |
| `assets/sprites/muro/wall_yellow_rock_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.vista.tex[0]; data/lugares.json:plt_nivara.vista.tex[0] |
| `assets/sprites/muro/wall_yellow_rock_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.vista.tex[1]; data/lugares.json:plt_nivara.vista.tex[1] |
| `assets/sprites/muro/wall_yellow_rock_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_ashkar.vista.tex[2]; data/lugares.json:plt_nivara.vista.tex[2] |
| `assets/sprites/objetos/cristal_blue.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/lugares.json:plt_nivara.pieza.sprites[3]; data/planetas.json:plt_nivara.tema.adornos[5] |
| `assets/sprites/objetos/cristal_gold.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_ashkar.tema.adornos[4] |
| `assets/sprites/objetos/cristal_green.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_nemora.tema.adornos[6]; data/planetas.json:plt_lodara.tema.adornos[6] |
| `assets/sprites/objetos/cristal_icy.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/lugares.json:plt_nivara.pieza.sprites[2]; data/planetas.json:plt_osaria.tema.adornos[5]; data/planetas.json:plt_nivara.tema.adornos[3] |
| `assets/sprites/objetos/cristal_purple.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_kerion.tema.adornos[5] |
| `assets/sprites/objetos/cristal_red.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_pirrax.tema.adornos[3] |
| `assets/sprites/objetos/nave_barril_bio.png` | 64×64 | 1 | Rawdanitsu | CC0 | data/planetas.json:plt_lodara.tema.adornos[4] |
| `assets/sprites/objetos/nave_barril_rad.png` | 64×64 | 1 | Rawdanitsu | CC0 | data/planetas.json:plt_ashkar.tema.adornos[6]; data/planetas.json:plt_pirrax.tema.adornos[4] |
| `assets/sprites/objetos/nave_capsula.png` | 128×64 | 2 | Rawdanitsu | CC0 | data/planetas.json:plt_osaria.tema.adornos[4] |
| `assets/sprites/objetos/nave_capsula_b.png` | 128×64 | 2 | Rawdanitsu | CC0 | data/planetas.json:plt_nemora.tema.adornos[7]; data/planetas.json:plt_lodara.tema.adornos[5] |
| `assets/sprites/objetos/nave_consola.png` | 64×64 | 1 | Rawdanitsu | CC0 | data/planetas.json:plt_kerion.tema.adornos[7]; data/planetas.json:plt_nivara.tema.adornos[6] |
| `assets/sprites/objetos/nave_radar.png` | 128×128 | 1 | Rawdanitsu | CC0 | data/planetas.json:plt_ashkar.tema.adornos[5] |
| `assets/sprites/objetos/nave_rejilla.png` | 64×64 | 1 | Rawdanitsu | CC0 | data/planetas.json:plt_pirrax.tema.adornos[5] |
| `assets/sprites/objetos/roca_gold.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_ashkar.tema.adornos[3] |
| `assets/sprites/objetos/roca_green.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_nemora.tema.adornos[5] |
| `assets/sprites/objetos/roca_icy.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/lugares.json:plt_nivara.pieza.bajos[1]; data/planetas.json:plt_nivara.tema.adornos[4] |
| `assets/sprites/objetos/roca_purple.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_kerion.tema.adornos[6] |
| `assets/sprites/objetos/roca_red.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | data/planetas.json:plt_pirrax.tema.adornos[2] |
| `assets/sprites/suelo/acidic_floor_0.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_vharos.charca.t[0] |
| `assets/sprites/suelo/acidic_floor_1.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_vharos.charca.t[1] |
| `assets/sprites/suelo/deep_water.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.charca.t[0] |
| `assets/sprites/suelo/deep_water_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nivara.charca.t[1] |
| `assets/sprites/suelo/shallow_water.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.charca.t[0]; data/lugares.json:plt_lodara.fondo.t[0]; data/lugares.json:plt_lodara.charca.t[0] |
| `assets/sprites/suelo/shallow_water_2.png` | 32×32 | 1 | Dungeon Crawl Stone Soup | CC0 | data/lugares.json:plt_nemora.charca.t[1]; data/lugares.json:plt_lodara.charca.t[1] |

#### REUTILIZABLE (provisional) (12)

| Archivo | Medida | Fotogr. | Autor | Licencia | Usado por |
|---|---|---|---|---|---|
| `assets/sprites/iconos/arm_crio.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_crio (Escopeta Criogénica); data/fusiones.json:fus_bastioncero (Bastión de Cero) |
| `assets/sprites/iconos/arm_crio_evo.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_crio.evo (Cero Absoluto Portátil) |
| `assets/sprites/iconos/arm_foton.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_foton (Lanza de Fotones) |
| `assets/sprites/iconos/arm_foton_evo.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_foton.evo (Lanza Solar) |
| `assets/sprites/iconos/arm_graviton.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_graviton (Proyector de Singularidades); data/fusiones.json:fus_colapsoorbital (Colapso Orbital) |
| `assets/sprites/iconos/arm_graviton_evo.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_graviton.evo (Horizonte de Sucesos) |
| `assets/sprites/iconos/arm_nanos.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_nanos (Inyector de Nanitos) |
| `assets/sprites/iconos/arm_nanos_evo.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_nanos.evo (Colmena Nanítica) |
| `assets/sprites/iconos/arm_pulsar.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_pulsar (Carabina de Pulsos); data/fusiones.json:fus_reactorcontencion (Reactor de Contención) |
| `assets/sprites/iconos/arm_pulsar_evo.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_pulsar.evo (Tempestad de Pulsos) |
| `assets/sprites/iconos/arm_sierra.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_sierra (Disco de Plasma) |
| `assets/sprites/iconos/arm_sierra_evo.png` | 32×32 | 1 | propio (código) | del proyecto | data/armas.json:wpn_sierra.evo (Sierra Estelar) |

#### REUTILIZABLE si se confirma la licencia (5)

| Archivo | Medida | Fotogr. | Autor | Licencia | Usado por |
|---|---|---|---|---|---|
| `assets/audio/musica/campana_huida.ogg` | — | — | música del dueño (metal_apocaliptico) | SIN CONFIRMAR | — |
| `assets/audio/musica/campana_jefe.ogg` | — | — | música del dueño (metal_apocaliptico) | SIN CONFIRMAR | — |
| `assets/audio/musica/campana_menu.ogg` | — | — | música del dueño (metal_apocaliptico) | SIN CONFIRMAR | — |
| `assets/audio/musica/campana_mision.ogg` | — | — | música del dueño (metal_apocaliptico) | SIN CONFIRMAR | — |
| `assets/audio/musica/campana_oleada.ogg` | — | — | música del dueño (metal_apocaliptico) | SIN CONFIRMAR | — |

#### REVISAR (sin uso aparente) (1)

| Archivo | Medida | Fotogr. | Autor | Licencia | Usado por |
|---|---|---|---|---|---|
| `assets/sprites/objetos/roca_blue.png` | 64×128 | 1 | AntumDeluge y otros | CC0 | — |

