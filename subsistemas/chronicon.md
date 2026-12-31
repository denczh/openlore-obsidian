# Chronicon — Tramas, escenas y eventos

*Antes llamado Nexus (D-013).*

*Estado: guion y crónica, campaña como rama de la saga (D-059); modelo de tiempo (D-060); trama y conflicto (D-061); escena y evento (D-062); determinismo narrativo (D-063); campos del evento (D-064); referencias de pertenencia en la parte hija (D-065); campos de la escena y subescenas (D-079); campos de la trama (D-080); prioridad entre tramas (D-081); efecto de los eventos sobre las agendas (D-082); catálogo MCP (D-084); encuentros por agenda (D-085); notas de campaña y de sesión (D-086); ramas con Git en Mythos (D-087); nombres de propiedades (D-089); pruebas de la escena (D-151) y formato de Rolls (D-156).*

## Propósito

El guion del director de cine: ordena la línea temporal para que el DJ no tenga que recordar qué viene a continuación, quién y dónde. Con Openlore hay muchos más personajes, subtramas, testigos y secretos que en el rol tradicional, y el DJ es humano; una IA que dirija de forma autónoma lo necesita todavía más (D-063). Capa abstracta.

**No fuerza nada, sugiere.**

## Guion y crónica (D-059)

- **Guion**: lo que puede ocurrir (tramas, escenas y eventos programados). No es canónico.
- **Crónica**: lo que ha ocurrido. Canónica; solo se añade.
- Cuando un elemento del guion ocurre, pasa a la crónica (puede cambiar al ocurrir); si no ocurre, se cancela. Los historiales de los demás servidores solo referencian eventos de la crónica.
- La **saga** es la rama canónica: mundo, estado inicial, tramas e historia previa. La **campaña** es una rama de la saga, al estilo de Git, que puede divergir tanto como dicten los jugadores. Guion y crónica existen en todas las ramas.

## Tiempo de juego (D-060)

- Un **entero** en **vectums**, agnóstico del calendario de ficción, sobre **un único eje por saga**. El 0 lo fija el creador de la saga; los negativos son la historia previa.
- Cada campaña registra su inicio (`start`) en ese eje (por defecto, 0) y tiene su propio «ahora». Mythos puede mostrar los vectums relativos al inicio de la campaña (`t − start`). Al ramificar o devolver contenido a la saga no se convierte nada.
- Un día tiene **1000 vectums**, también en mundos cuyos días duran distinto: 0 medianoche, 250 amanecer (~6:00), 333 desayuno (~8:00), 500 mediodía, 750 atardecer (~18:00), 792 cena (~19:00).
- En una saga con varios planetas se usa un tiempo universal.
- Precisión variable: un vectum exacto, un intervalo o solo el orden respecto a otro evento.
- **Sin calendario** por ahora: el tiempo se muestra en vectums crudos. Los calendarios y festividades de las culturas son rasgos descriptivos de Cultus (D-042, D-046).
- Un momento impreciso es un intervalo (`when_from`, `when_to`) o un orden relativo (`after`, `before`).
- Cada **sesión real** registra el intervalo de vectums que se jugó en ella.
- El tiempo salta entre escenas.

## Trama (D-061)

- Entidad jerárquica: la trama central de la saga (D-054) se ramifica en subtramas. Tantas en paralelo como se quiera, cada una con su conflicto. Los retos opcionales (D-045) y los planes de los antagonistas son tramas. Los hilos abiertos son las tramas sin resolver.
- Ciclo de vida: `latent` → `active` → `resolved`, o abortada. Se calcula a partir de sus escenas; solo abortarla lo decide y guarda el DJ (D-080).
- **Tronco principal** (`kind: trunk`): la trama raíz de la saga, sin madre ni conflicto; la trama central cuelga de él y la campaña lo hereda (D-080).
- **Reparto**: personajes, lugares, objetos, relaciones e `intel` implicados, enlazados; las entidades siguen en su servidor.
- **Grafo**: nodos (escenas, que contienen los eventos), aristas (transiciones con condiciones) y bifurcaciones según las acciones de los personajes. Las aristas viven en las condiciones de cada nodo; la trama no guarda la lista de sus nodos y su grafo se calcula (D-065). Fases:
  - **Planteamiento**: una o varias escenas con `phase: setup`; sus condiciones activan la trama y sus eventos llevan los efectos que desequilibran el sistema.
  - **Desarrollo**: escenas y eventos condicionados por las acciones de los PJs.
  - **Clímax**: nodos marcados como punto de no retorno (`phase`).
  - **Desenlace**: nodos finales, uno por final posible, con el nuevo equilibrio.
- **Conflicto**: relación de Nexus entre las partes enfrentadas; su estado son sus etiquetas dinámicas (ilustrativo: `tension`). El desenlace la cierra (`lifecycle: ended`) o cambia sus etiquetas. Contra una fuerza sin entidad o contra uno mismo, el conflicto tiene un solo participante y la fuerza contraria va en su descripción y sus etiquetas (D-039).
- Las tramas son hilos paralelos a las acciones de los PJs, que pueden influir en ellas.

### Campos (D-080)

- **Mínimo**: `id` y nombre real; descripción (premisa); `kind` (`trunk`, `plot`, `challenge`).
- **Opcionales**: `container` (trama madre; sin ella, cuelga del tronco), `conflict` (relación de Nexus), `cast` (reparto), `aborted` (casilla, con el motivo en la sección **Aborted**), `priority` (entero; gana la mayor en un conflicto, D-081).
- Sin condiciones, resultados ni efectos: están en sus escenas.

Ejemplo ilustrativo (nombres inventados; propiedades según el diccionario, D-089):

```markdown
---
id: chronicon/plots/sucesion
aliases:
  - La sucesión
kind: plot
conflict: "[[nexus/relations/disputa_por_el_trono]]"
cast:
  - "[[gens/characters/el_rey]]"
  - "[[gens/characters/la_regente]]"
  - "[[gens/characters/el_principe]]"
  - "[[pharos/places/palacio_real]]"
  - "[[vigil/testamento_oculto]]"
---
# La sucesión

El rey agoniza sin haber proclamado heredero. La regente y el príncipe se disputan el trono.
```

## Escena (D-062, D-079)

- Unidad de juego con lugar, momento y participantes. Todo evento ocurre dentro de una escena y toda escena, dentro de una trama: guarda **una sola** (`plot`); las de juego libre, el **tronco principal** (la trama raíz de la saga, que la campaña hereda). Si de una escena surge un conflicto, nace una trama que se ramifica desde ella.
- **Participantes** `required` u `optional`, por identidad (Gens) o por rol (Census), con su condición de asistencia.
- Si falta un `required`: espera, sustituto o rama alternativa. Si falta un `optional`: la escena sigue; no es testigo ni le afectan los efectos.
- **En cámara** (con PJs entre los asistentes): se resuelve jugando. **Fuera de cámara** (sin PJs): resultado por defecto, salvo que los PJs intervengan antes.
- Asistir a una escena hace canónica una presencia que era una posición calculada (D-032).
- Toda **batalla** es una escena; Mythos facilita crear escenas sobre la marcha. Mythos mantiene siempre una **escena en curso** en el tronco principal para registrar eventos; la historia previa va en escenas fuera de cámara del tronco.
- **Pruebas** (D-151): la escena declara en **Checks** lo que se puede lograr en ella, con las intenciones sugeridas del vocabulario neutral (D-150), el oponente o la dificultad, y los efectos de cada resultado. Usa el resultado común, `success` o `failure`, con un matiz opcional (`benefit`, `cost`), no el propio del juego. Lo que la trama necesita depende solo de `success` o `failure`. Con DJ humano, los efectos siempre los aprueba él (D-068). El guion nunca consulta valores de Codex (D-153). En los efectos, `actor` es quien intenta la prueba, sin los que ayudan (D-083).
- Codex valida las acciones por la pertenencia a la escena. Los movimientos en el plano los guarda la escena (**Moves**), sin evento; el orden de actuación y las posiciones propias de un juego son de Codex (D-067, D-160).

### Subescenas (D-079)

- Una escena puede contener subescenas, sin ciclos. La subescena enlaza a su contenedora y hereda `when`, `where` y `session`, que puede sobrescribir; tiene sus propios participantes, asistentes, condiciones, resultados y trama.
- Solo está activa mientras lo está su contenedora y su `when` cae dentro del intervalo de esta (la validación avisa, sin bloquear).
- Lo que sigue a una subescena continúa en una **escena encadenada**, cuyas condiciones se refieren a su resultado (ilustrativo: el espía sale del salón del trono y empieza su huida del castillo).
- Una subescena puede ir fuera de cámara dentro de una escena en cámara: los PJs que no asisten a ella no son testigos.
- Los participantes de la contenedora no pertenecen a sus subescenas, pero pueden intervenir: **de forma discreta**, incorporándose a la subescena sin afectar a la contenedora (ilustrativo: un PJ amenaza al espía con una daga para que le entregue la copa), o **de forma pública**, y entonces la subescena se reabsorbe en la contenedora (ilustrativo: el PJ descubre públicamente al espía). Con un PJ dentro, la subescena pasa a estar en cámara. Una subescena reabsorbida termina (`occurred`) con un resultado propio que lo indica; sus asistentes pasan a la contenedora y sus eventos pendientes se cancelan, salvo que el DJ los traslade.
- Para la validación de Codex, un personaje pertenece a la subescena si es su participante o se ha incorporado a ella (D-067).
- Una escena contenedora pertenece además a las tramas de sus subescenas, y eso se calcula: así se cruzan dos tramas (ilustrativo: una segunda trama añade subescenas a la muerte del rey).

### Campos (D-079)

- **Mínimo**: `id` y nombre real; descripción (cuerpo); `status` (como el evento); `when` (normalmente `when_from`/`when_to`); `where` (uno o varios lugares); `plot` (una sola trama; sin ella, tronco principal).
- **Opcionales**: `container`, `participants`, `attended`, `outcome`, `phase` (`setup`, `development`, `climax`, `resolution`), `session`.
- **Cuerpo**: descripción y secciones **Participants** (`attendance`, `match`, `condition`, `if_missing`), **Conditions** (cuándo se activa; aquí están las aristas del grafo), **Outcomes** (resultados con nombre, los eventos programados que ocurren con cada uno y el resultado por defecto) y **Checks** (D-151) y **Moves** (`seq`, `character`, `x`, `y`, en metros del plano; D-160).
- Sin resultados de pruebas y sin efectos propios: el estado lo cambian sus eventos.

Ejemplo ilustrativo (nombres inventados; propiedades según el diccionario, D-089):

```markdown
---
id: chronicon/scenes/audiencia_en_palacio
aliases:
  - Audiencia en palacio
status: planned
when_from: 40500
when_to: 40600
where:
  - "[[pharos/places/salon_del_trono]]"
plot: "[[chronicon/plots/sucesion]]"
participants:
  - "[[gens/characters/el_rey]]"
  - "[[gens/characters/la_regente]]"
  - "[[census/roles/guardia_de_palacio]]"
---
# Audiencia en palacio

El rey, ya enfermo, recibe en audiencia. La regente intenta que firme un decreto.

## Participants

| participant | attendance | match | condition | if_missing |
|---|---|---|---|---|
| [[gens/characters/el_rey]] | required | identity | `gens.alive([[gens/characters/el_rey]])` | branch |
| [[gens/characters/la_regente]] | required | identity | en palacio | wait |
| [[census/roles/guardia_de_palacio]] | optional | role | de servicio | |

## Conditions

- La trama de la sucesión está `active`.

## Outcomes

- `decree_signed` (**default**): ocurre [[chronicon/events/firma_del_decreto]].
- `decree_refused`: ocurre [[chronicon/events/destitucion_de_la_regente]].

## Checks

- `notice_the_illness`: notice | difficulty: moderate
  - success: `vigil.grant_knowledge([[vigil/enfermedad_del_rey]], actor, witnessed)`
```

## Evento (D-062, D-064)

- Registro atómico de un hecho; su contenido principal es la descripción. Ocurre siempre dentro de una escena; lo que sucede «fuera de escena» va en una escena fuera de cámara.
- **Programado** (`planned`; ocurre si se da el resultado de su escena que lo incluye) o **registrado** (lo añade el DJ, también los triviales).
- **El estado del sistema solo cambia a través de eventos.** Chronicon registra el evento; cada servidor guarda el cambio con referencia a él: Nexus las relaciones (D-014), el servidor de la entidad las etiquetas dinámicas (D-030), Inventarium los cambios de inventario (D-034). Excepción: los movimientos y el orden de actuación del tablero referencian la escena y el turno, no un evento (D-067, D-146).
- Puede activar **agendas eventuales** de Census, con `insert`, que compite con la rutina según la prioridad de sus franjas, o `replace`, que la sustituye, hasta un vectum o hasta otro evento; el titular de la agenda es el objetivo (D-082, D-137).
- Afecta a varias tramas, que se calculan: la de su escena, las de las escenas que la contienen y las de las escenas que lo usan en sus condiciones.
- Quién conoce un evento lo registra Vigil (D-052).

### Campos (D-064)

- **Mínimo**: `id` y nombre real; descripción (cuerpo); `status` (`planned` en el guion; `occurred` o `registered` en la crónica; `cancelled`); `scene` (obligatorio).
- **Hereda de su escena** el momento, el lugar, la sesión y la trama. **Opcionales** para sobrescribirlos: `when` (dentro del intervalo de la escena) y `where` (dentro o fuera del espacio de la escena; ilustrativo: una habitación contigua).
- **Cuerpo**: descripción y secciones **Declaration** (narración del jugador, D-068), **Circumstances** (D-068), **Effects** y **Check results** (`check`, `result`, `nuance`): el resultado común de las pruebas. El registro mecánico de la resolución lo guarda Codex, enlazado al evento (D-165). En una acción resuelta en sesión, la descripción es la narración del resultado, si el DJ la ha registrado.
- Sin condiciones propias, sin participantes ni tramas, sin campo de causas (si hace falta, en la descripción) y sin `status` de propuesta (la propuesta es la rama, D-059).

Ejemplo ilustrativo:

```markdown
---
id: chronicon/events/muerte_del_rey
aliases:
  - Muerte del rey
status: planned
scene: "[[chronicon/scenes/agonia_del_rey]]"
where:
  - "[[pharos/places/aposentos_del_rey]]"
---
# Muerte del rey

El rey muere de su larga enfermedad.

## Effects

- Nexus: se cierra la relación de vasallaje del rey (`lifecycle: ended`).
- Vigil: `grant_knowledge` para los asistentes de la escena, `how: witnessed`.
```

## Referencias de pertenencia (D-065)

- La guarda la parte hija: el evento enlaza su escena; la subescena, su contenedora; la escena, su trama. La inversa se calcula (`events_of(scene)`, `plot_graph(plot)`) y Obsidian la muestra con los *backlinks*.

## Condiciones, efectos y determinismo (D-062, D-063)

- **Lenguaje común** (D-083): las condiciones son expresiones booleanas en el lenguaje de Codex extendido, sobre consultas de solo lectura de cada servidor (ilustrativo: `chronicon.outcome([[escena]]) == decree_refused`, `nexus.label([[relación]], tension) >= hostile`), combinadas con `and`, `or` y `not`. Los efectos son llamadas declaradas a las herramientas de escritura de cada servidor (ilustrativo: `vigil.grant_knowledge([[intel]], scene.attended, witnessed)`). Referencias de contexto: `scene.attended`, `event.when`, `now`. Una línea por condición o efecto; una línea ilegible es una nota para el DJ.
- Condiciones evaluables, no prosa; efectos declarados en el guion o, en las acciones no previstas, decididos por el DJ, o por la IA en el juego desatendido (D-068); el azar del juego, solo con tiradas de Codex registradas, enlazadas al evento (D-063).
- Testigos: un efecto `grant_knowledge` declarado por el autor para los presentes; Vigil no deduce (D-052).
- **Prioridad entre tramas** (D-081): hay conflicto cuando un personaje participa en dos escenas que se solapan y ambas pueden activarse (no las anidadas, ni la agenda de Census). Criterios en cascada:
  1. La escena en curso gana.
  2. En cámara gana a fuera de cámara.
  3. `required` gana a `optional`.
  4. Mayor `priority` de la trama.
  5. Fase más avanzada: `resolution`, `climax`, `development`, `setup`.
  6. La trama activada antes; si empatan, `id` menor.
  La escena que pierde aplica lo que declara para ese participante (`wait`, `substitute`, `branch`, o sigue sin él si es `optional`). Con DJ humano es una sugerencia; en el juego desatendido se aplica directamente.
- Tras cada evento se reevalúan las tramas activas → **hoja del director** (`what_next`): qué viene a continuación, quién y dónde. Mythos la presenta.
- Lo imprevisto se registra como eventos libres. Determinista no significa dirigista.
- Un programa no garantiza su ejecución: si una trama se interrumpe o cambia, sus escenas dependientes dejan de cumplir sus condiciones. Lo ideal es prever los caminos como condiciones; si surge uno no previsto, decide el DJ. Chronicon le señala las escenas que ya no pueden activarse (D-063).

## Herramientas MCP (D-084)

Nombres provisionales.

- **Consultas para condiciones** (D-083): `now`, `chronicon.status(x)`, `chronicon.occurred(x)`, `chronicon.active(x)`, `chronicon.outcome(scene)`, `chronicon.check(scene, name)` (D-151), `chronicon.attended(scene, character)`, `chronicon.when(x)`.
- **Escritura usable como efecto**: solo `chronicon.cancel(x)` y `chronicon.abort(plot, reason)`.
- **Operación** (Mythos y el DJ): `create_plot`, `create_scene`, `create_event`, `record_event`; `start_scene`, `end_scene(scene, outcome)`, `join_subscene(scene, character)`, `reabsorb(subscene)`; `advance_time(to)`, `start_session`, `end_session`; `record_move(scene, character, x, y)` (D-160).
- **Lectura** (Mythos y la IA): `events_of(scene)`, `subscenes_of(scene)`, `scenes_of(plot)`, `plot_graph(plot)`; `timeline(entity | place | range)`; `what_next(context)`; `stalled_scenes()`, `conflicts(range)`.

## Otras responsabilidades

- **Encuentros por agenda** (D-012, D-085): si la ruta o la posición calculada de un PNJ con agenda coincide con la de los PJs, Chronicon crea una escena `registered` en la trama en curso o en el tronco principal. Sin azar; con DJ humano, es una sugerencia. Los encuentros por tabla con azar quedan fuera por ahora.
- **Nota de campaña** (D-086), una por rama de campaña (ilustrativo: `chronicon/campaign.md`): `id` y nombre, `start` (vectum de inicio en el eje de la saga), `now` (el «ahora») y `current_scene` (la escena en curso del tronco principal); en el cuerpo, **Frame**, el marco de la campaña: tono, temas y sensaciones (D-054). Excepción a que solo guarde lo de Chronicon: la sección **Acknowledged**, con las transgresiones que el DJ marca como conocidas en esta campaña, la escribe Mythos (D-043).
- **Nota de sesión** (D-086), una por sesión real (ilustrativo: `chronicon/sessions/sesion_012.md`): `id` y número (`number`), `date` (fecha real, tipo fecha de Obsidian), `when_from` y `when_to` (vectums al empezar y al terminar); en el cuerpo, **Summary** (resumen de la IA para el DJ, D-076) y **Journal**, el **diario del director**, que Mythos presenta y edita. Lo jugado en una sesión se calcula a partir de las escenas que la enlazan.

## Qué NO hace

- Guardar los cambios de estado de otros servidores: solo los referencian (D-014, D-030, D-034).
- Quién conoce qué → **Vigil** (D-052).
- Rutinas de los PNJs → **Census** (D-032); Chronicon solo declara qué agendas eventuales activan los eventos (D-082).
- Calendarios y festividades de las culturas, como rasgos descriptivos → **Cultus** (D-042).
- Asociación de los retos a lugares → **Nexus**; su información pública → **Vigil** (D-045).
- Presentar la hoja del director → **Mythos**.

## Preguntas abiertas

- Plataforma por la que se distribuyen las sagas y las contribuciones (D-087).
- Clima: subsistema por definir; ¿Chronicon solo registra los eventos climáticos con peso narrativo?
- Visualización de la hoja del director en Mythos (más adelante).
- Cómo pasa un personaje de una campaña a la siguiente con sus insignias: cada campaña es una rama de la saga (D-059) y lo jugado solo vuelve como contribución (D-056, D-087). Posible vía: que una campaña parta de otra (D-129).
