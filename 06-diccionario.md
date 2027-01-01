# Openlore — Diccionario de propiedades

*Actualizado: 2027-01-01. Lo fija D-089; 04-decisiones.md prevalece sobre este documento.*

Lista común a toda la bóveda de una saga: fija el nombre, el tipo y el formato de cada propiedad del frontmatter, sea cual sea el módulo (D-053), y los encabezados fijos del cuerpo de cada tipo de nota. Mythos escribe el diccionario efectivo (núcleo y extensiones) en `.obsidian/types.json` de cada bóveda.

## Reglas (D-089)

- **Núcleo y extensiones.** El núcleo lo fija Openlore. Las extensiones las declaran los paquetes de reglas para las hojas mecánicas de `codex/sheets/` y para el estado de la campaña en la nota de sistema (D-072). Una extensión no puede usar un nombre del núcleo; dos extensiones con el mismo nombre en la pila de una campaña deben tener el mismo tipo (D-147).
- **Nombres**: inglés, minúsculas ASCII, `snake_case`, sin prefijos; singular para un valor, plural para una lista (excepciones admitidas: `when`, `where`, `about`, `conceals`, `known_by`, `public_in`, `avoided`, `exalts`, `condemns`). Nunca `level` ni las claves reservadas de Obsidian para otro fin.
- **Un nombre, un tipo, un sentido** en toda la bóveda, también en las columnas de las tablas del cuerpo.
- **Unidades**: las magnitudes van en unidades del SI (metros, litros…); nunca en píxeles ni en unidades de una vista (D-118).
- **Coordenadas**: el origen de un plano es la esquina inferior izquierda, con `y` hacia arriba; en un muro o un objeto se mide desde la izquierda, visto de frente, y un valor negativo mide desde el extremo contrario (D-121).
- **Valores de enumeración**: inglés, minúsculas, `snake_case`; nunca `true`, `false`, `yes`, `no` ni `null` como texto.
- Una propiedad opcional vacía se omite.
- El tipo de entidad no es una propiedad: se deduce de la ruta.
- **Subcarpetas**: solo por tipo de entidad, nunca por propiedades editables, porque el `id` es la ruta. Nexus: `nexus/relations/` y `nexus/types/`. Pharos: `pharos/places/`, `pharos/connections/` y `pharos/areas/`. Inventarium: `inventarium/inventories/` e `inventarium/objects/`. Census: `census/characteristics/`, `census/households/`, `census/populations/`, `census/roles/`, `census/creatures/` y `census/agendas/` (D-132). Vigil: ninguna. Gens: `gens/characters/` y `gens/badges/<personaje>/`, excepción por personaje (D-125). Codex: `codex/sheets/`, plana, `codex/scenes/` y `codex/rolls/`, con la nota `system` en `codex/` (D-154, D-160, D-166). Semillas: `seminarium/<rama>/` y `seminarium/<rama>/<semilla>/` (D-110).

## Tipos y formatos

| Tipo | En `types.json` | Formato |
|---|---|---|
| texto | `text` | Cadena. |
| lista | `multitext` | Lista de cadenas. |
| número | `number` | Entero salvo indicación. |
| casilla | `checkbox` | `true` o `false`. |
| fecha | `date` | `AAAA-MM-DD`. Solo calendario real (`date` de la sesión). |
| enlace | `text` | `"[[ruta/sin/extension]]"`, ruta desde la raíz de la bóveda, entre comillas; en el frontmatter, sin alias ni anclas (D-053). |
| lista de enlaces | `multitext` | Lista de enlaces con el formato anterior. |
| vectum | `number` | Entero, con negativos, sin separadores de miles (D-060). |
| identificador | `text` | Ruta de la nota sin extensión y sin corchetes (D-017). |

## Propiedades comunes

| Propiedad | Tipo | Valores o formato | Dónde | Origen |
|---|---|---|---|---|
| `id` | identificador | Ruta de la nota. Obligatoria. | Toda nota | D-017, D-053 |
| `aliases` | lista (`aliases`) | El primero es el nombre real, igual que el título. Obligatoria. | Toda nota | D-053 |
| `detail` | texto | Pharos: `topological`, `schematic`, `cartographic`. Census: `basic`, `behavioral`, `agentive`. Inventarium: `singular`, `interactive` (el nivel 1 no es nota). Gens: `recognized`, `distinguished`, `immortal`. | Lugar, criatura, objeto, personaje | D-029, D-034, D-035 |
| `label_detail` | texto | `identity`, `impressionist`, `realist` | Lugar, criatura, objeto, personaje, relación de Nexus | D-029, D-030 |
| `labels` | lista | Etiquetas estáticas. Las dinámicas, en Labels y History. | Lugar, conexión y área de Pharos, criatura, objeto, personaje, relación de Nexus | D-030, D-093, D-094 |
| `type` | texto | Vocabulario libre de subtipo, con sugerencia de los ya usados. | Relación de Nexus, lugar, área, insignia | D-014, D-040, D-093, D-125 |
| `kind` | texto | Enumeración cerrada propia de cada tipo de entidad (ver más abajo). | Trama, relación de Nexus, agenda, personaje | D-039, D-080, D-082, D-127 |
| `parent` | enlace | Entidad del mismo tipo de la que deriva. | Cultura, idioma, religión, rol | D-051 |
| `container` | enlace | Contenedor del mismo tipo. | Lugar, escena, trama | D-065 |

## Propiedades por módulo

### Nota de saga (Mythos)

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `format_version` | texto | Versión del formato de la bóveda. | Nota de saga | D-096 |
| `license` | texto | `cc_by_sa_4_0` (por defecto), `cc_by_4_0`, `cc_by_nc_sa_4_0`. Obligatoria si la saga se publica. | Nota de saga | D-096, D-169 |

### Semillas (`seminarium/`)

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `seed` | texto | Código de la semilla, entre comillas (ilustrativo: `"345"`). | Nota de semilla | D-110 |
| `discarded` | casilla | La semilla se ha descartado. | Nota de semilla | D-110 |

En la zona de preparación, cada nota lleva las propiedades de su tipo de entidad y su `id` es la ruta de destino (D-053, D-110).

### Pharos

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `container` | enlace | Lugar que lo contiene; solo la raíz, única, no lo tiene. Jerarquía solo geográfica física. | Lugar | D-028, D-065, D-093 |
| `type` | texto | Vocabulario libre (ilustrativo: `town`, `forest`, `hall`; `kingdom`, `coast`). | Lugar, área | D-093 |
| `ends` | lista de enlaces | Los dos lugares que une, nunca un lugar y uno de sus contenedores; el orden cuenta si `one_way`. | Conexión | D-094, D-095 |
| `one_way` | casilla | Solo del primer extremo al segundo. | Conexión | D-094 |
| `barriers` | lista de enlaces | Objetos de Inventarium (puertas, cierres). | Conexión | D-094 |
| `default_modes` | lista | Modos de viaje por defecto del enrutador. | Ajustes de Pharos | D-095, D-096 |

Lo que abarca un área no es una propiedad: es la relación estructural de Nexus `area_extent`, con las posiciones `area` y `component` (D-093, D-164).

### Gens

El personaje lleva, además, las comunes (`detail`, `label_detail`, `labels`).

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `kind` | texto | `pc`, `npc`. Obligatoria. | Personaje | D-127 |
| `holder` | enlace | El personaje. | Insignia | D-065, D-125 |
| `type` | texto | `experience`, `achievement`, `merit`, `champion`, `work`, `talent`, `community`, `speciality`, `venture`, `cause`, `partnership`, `mastery`, `business`, `leadership`, `legacy`, `prologue`, `epilogue`; en el MVP, solo estos. | Insignia | D-036, D-125, D-129 |
| `grade` | número | Nivel: 1, 2 o 3, según el tipo; lo escribe Gens. `prologue` y `epilogue` no lo llevan. | Insignia | D-036, D-125, D-129 |
| `when` | vectum | Momento vivido. | Insignia | D-060, D-125 |
| `when_from`, `when_to` | vectum | Intervalo, si es impreciso. | Insignia | D-060, D-125 |
| `consumes` | lista de enlaces | Insignias que gastó; opcional. | Insignia | D-036, D-125 |
| `about` | lista de enlaces | Entidades de las que trata, incluido el evento vivido; opcional. | Insignia | D-125 |

### Census

La criatura lleva, además, las comunes: `detail` y `label_detail`, obligatorias, y `labels` (D-132).

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `parent` | enlace | Rol superior. | Rol | D-051 |
| `place` | enlace | Lugar de Pharos que describe. Obligatoria. | Población | D-134 |
| `residents` | número | Estimación de la gente que vive allí y no tiene nota propia; opcional. Los habitantes actuales se calculan. | Población | D-134 |
| `roles` | lista de enlaces | Sus roles, por orden: el primero es el principal. | Criatura | D-132, D-135 |
| `quantity` | número | Cuántos seres representa, si es un conjunto. | Criatura | D-132 |
| `holder` | enlace | Titular: criatura o rol de Census, o lugar de Pharos; nunca la nota de Gens. | Agenda | D-082, D-137 |
| `kind` | texto | `base`, `eventual` | Agenda | D-082 |

### Inventarium

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `inventory` | enlace | Su único inventario. | Objeto de nivel 2 o 3 | D-034, D-065 |

### Codex

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `rules_packages` | lista | Pila de paquetes de reglas, en orden: `id@versión`; el primero es el base. | Nota de sistema | D-147 |
| `holder` | enlace | Titular: criatura de Census u objeto de Inventarium; nunca la nota de Gens. Obligatoria. | Hoja mecánica | D-154 |
| `sheet_type` | texto | Tipo de hoja, de los que declara el paquete. Obligatoria. | Hoja mecánica | D-154 |
| `entry` | texto | Ficha del catálogo del paquete de la que parte; opcional. | Hoja mecánica | D-154 |
| `scene` | enlace | Escena cuyo estado mecánico guarda. | Estado mecánico de la escena | D-072, D-160 |
| `event` | enlace | Evento de la resolución. Obligatoria. | Registro de la resolución | D-165 |
| *(extensión)* | según el paquete | Estadísticas planas; en la nota de sistema, estado de la campaña. | Hoja mecánica, nota de sistema | D-072 |

### Chronicon

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `status` | texto | `planned`, `occurred`, `registered`, `cancelled` | Escena, evento | D-064, D-079 |
| `scene` | enlace | Obligatoria. | Evento | D-064 |
| `when` | vectum | Instante. | Escena, evento | D-060, D-064, D-079 |
| `when_from`, `when_to` | vectum | Intervalo. | Escena, evento, sesión | D-060, D-079, D-086 |
| `after`, `before` | lista de enlaces | Orden relativo. | Escena, evento | D-060, D-064 |
| `where` | lista de enlaces | Lugares de Pharos. | Escena, evento | D-064, D-079 |
| `plot` | enlace | Una sola trama; sin ella, el tronco principal. | Escena | D-079 |
| `container` | enlace | Escena contenedora / trama madre. | Subescena, subtrama | D-079, D-080 |
| `participants` | lista de enlaces | Previstos. | Escena | D-079 |
| `attended` | lista de enlaces | Asistentes, una vez jugada. | Escena | D-079 |
| `outcome` | texto | Nombre del resultado que se dio. | Escena | D-079 |
| `phase` | texto | `setup`, `development`, `climax`, `resolution` | Escena | D-061, D-079 |
| `session` | enlace | | Escena | D-079 |
| `kind` | texto | `trunk`, `plot`, `challenge` | Trama | D-080 |
| `conflict` | enlace | Relación de Nexus. | Trama | D-061, D-080 |
| `cast` | lista de enlaces | Reparto. | Trama | D-080 |
| `aborted` | casilla | Motivo en la sección Aborted. | Trama | D-080 |
| `priority` | número | Gana la mayor. | Trama | D-081 |
| `start` | vectum | Inicio en el eje de la saga; por defecto, 0. | Campaña | D-060, D-086 |
| `now` | vectum | El «ahora». | Campaña | D-086 |
| `current_scene` | enlace | Escena en curso del tronco principal. | Campaña | D-079, D-086 |
| `branch` | texto | Código de la rama, entre comillas (ilustrativo: `"01"`); lo escribe Mythos. | Campaña | D-086, D-110 |
| `number` | número | Número de sesión. | Sesión | D-086 |
| `date` | fecha | Fecha real. | Sesión | D-086 |

### Nexus

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `type` | texto | Vocabulario libre. | Relación | D-014, D-040 |
| `kind` | texto | `structural`, `narrative` | Relación | D-039 |
| `participants` | lista de enlaces | Participantes actuales; posición en la sección Participants. | Relación | D-039, D-040 |
| `positions` | lista | Posiciones del tipo. | Plantilla de tipo | D-040 |
| `suggested_labels` | lista | Etiquetas sugeridas. Los sinónimos van en `aliases`. | Plantilla de tipo | D-040 |

### Vigil

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `accuracy` | texto | `accurate`, `partial`, `inaccurate` | Intel | D-052 |
| `restricted` | casilla | | Intel | D-052 |
| `about` | lista de enlaces | | Intel | D-052 |
| `conceals` | lista de enlaces | | Intel | D-052 |
| `public_in` | lista de enlaces | Lugares de Pharos. | Intel | D-052 |
| `known_by` | lista de enlaces | Conocedores; detalle en Known by. | Intel | D-052 |

### Cultus

| Propiedad | Tipo | Valores o formato | Entidad | Origen |
|---|---|---|---|---|
| `endonym` | texto | | Cultura | D-042 |
| `exonyms` | lista | | Cultura | D-042 |
| `languages` | lista de enlaces | Función en la sección Languages. | Cultura | D-041, D-042 |
| `religions` | lista de enlaces | Reconocimiento en la sección Religions. | Cultura | D-041, D-042 |
| `invariants` | lista de enlaces | Adopción en la sección Invariants. | Cultura | D-042, D-043 |
| `kinship`, `stratification` | lista de enlaces | Rasgos. | Cultura | D-042, D-046 |
| `gender_roles`, `rites_of_passage`, `values`, `taboos`, `aesthetics`, `calendar` | lista de enlaces | Rasgos, opcionales. | Cultura | D-042, D-046 |
| `sonority` | lista | Uno o dos adjetivos. | Idioma | D-049 |
| `sounds`, `avoided` | lista | | Idioma | D-049 |
| `syllables` | lista | Formas de sílaba. | Idioma | D-049 |
| `naming` | texto | Estructura del nombre completo. | Idioma | D-049 |
| `inspiration` | texto | Lengua real de referencia. | Idioma | D-049 |
| `ethos` | lista | Uno o dos adjetivos. | Religión | D-050 |
| `structure` | texto | `monotheistic`, `polytheistic`, `animistic`, `ancestral`, `godless`… (lista abierta) | Religión | D-050 |
| `exalts`, `condemns`, `practices` | lista | | Religión | D-050 |
| `symbol` | texto | | Religión | D-050 |
| `liturgical_language` | enlace | | Religión | D-050 |

## Valores de enumeración en el cuerpo

| Columna | Valores | Sección | Origen |
|---|---|---|---|
| `result` | `success`, `failure` | Check results | D-151, D-165 |
| `nuance` | `benefit`, `cost`; opcional | Check results | D-151, D-165 |
| `origin` | `view`, `manual`, `codex` | Rolls (registro de la resolución) | D-156, D-165 |
| `attendance` | `required`, `optional` | Participants (escena) | D-079 |
| `match` | `identity`, `role` | Participants (escena) | D-079 |
| `if_missing` | `wait`, `substitute`, `branch` | Participants (escena) | D-079 |
| `how` | `witnessed`, `told`, `rumor`, `document`, `deduced` | Known by | D-052 |
| `function` | `primary`, `trade`… (lista abierta) | Languages | D-042 |
| `recognition` | `official`, `majority`, `tolerated`, `persecuted` | Religions | D-042 |
| `source` | `custom`, `law`, `religion` | Invariants | D-043 |
| `prevalence` | `unheard_of` (0), `exceptional` (1/1000), `rare` (1/100), `uncommon` (1/20), `common` (1/5); escala cerrada | Invariants | D-043 |
| `visibility` | `open`, `discreet`, `secret` | Invariants | D-043 |
| `severity` | `none`, `mild`, `serious`, `severe`; escala común: Codex usa las tres últimas en `codex.harm` y `codex.recover` (D-150) | Invariants | D-043, D-150 |
| `placement` | `prefix`, `suffix`, `second_name` (este último solo en Name elements) | Name elements, Affixes | D-049, D-050 |
| `name_kind` | `person`, `place` | Affixes | D-049 |
| `lifecycle` (etiqueta reservada) | `latent`, `ongoing`, `ended` | Labels (relación de Nexus) | D-040 |
| `blocks` | `passage`, `sight`, `sound` (por defecto, en Walls los tres; en States, ninguno) | Walls, States | D-119, D-120 |
| `one_side` | `left`, `right` | Walls | D-119 |
| `access` (etiqueta reservada) | `open`, `blocked` | Labels (lugar y conexión de Pharos) | D-094, D-098 |
| `condition` (etiqueta reservada) | `intact`, `damaged`, `ruined` | Labels (lugar y conexión de Pharos) | D-098 |
| `light` (etiqueta reservada) | `dark`, `dim`, `moderate`, `bright`: luz ambiental | Labels (lugar de Pharos) | D-098, D-122 |
| `light` | `dim`, `moderate`, `bright`: luz que da el estado | States | D-120, D-122 |
| `life` (etiqueta reservada) | `alive`, `dead`; sin ella, `alive` | Labels (personaje; criatura sin entrada en Gens, salvo un conjunto) | D-130, D-139 |
| `purpose` | `emergency`, `commitment`, `work`, `rest`, `family`, `community`, `leisure`, de mayor a menor prioridad; escala cerrada | Slots | D-137 |
| `merge` | `insert`, `replace` | Activations | D-137 |
| `state` (etiqueta reservada) | Nombre de uno de los estados de States (vocabulario libre) | Labels (objeto de nivel 3) | D-120 |
| modo de la ubicación (inicio de la línea) | `held`, `worn` (en uso), `attached`, `in`, `on`, `under` | Spot | D-121, D-162 |
| `part` (vocabulario sugerido; las manos, fijas) | `right_hand`, `left_hand`, `both_hands`, `head`, `neck`, `torso`, `back`, `waist`, `arms`, `legs`, `feet`, `finger`; otras en texto libre | Spot | D-162 |

## Cuerpo de la nota

- `#` es el nombre real; la descripción es el texto entre el título y la primera sección.
- Secciones `##` con encabezado fijo en inglés, en tipo oración, solo letras ASCII y espacios.
- Columnas de tabla con nombres del diccionario; condiciones, efectos y resultados en listas, una línea por elemento (D-083).
- Una celda con varios valores los separa con comas; los enlaces se escriben completos (ilustrativo: `applies_to` y `exemptions` de Invariants, D-043). Los grupos de una característica se escriben `característica: grupo`, también en `requires` (D-133).

### Secciones comunes

| Sección | Contenido | Origen |
|---|---|---|
| **Labels** | Tabla `label` · `value`: valor vigente de las etiquetas dinámicas. | D-030 |
| **History** | Tabla `event` · `change`, solo se añade; el momento es el del evento. Una por nota. | D-030, D-062, D-088 |
| **Removed** | Tabla `field` · `key`: en una entidad derivada, lo heredado que se quita; `key` vacía anula el campo entero. | D-051 |

### Secciones por tipo de entidad

| Entidad | Secciones | Origen |
|---|---|---|
| Lugar | **Plane** (`image`, `size` en metros: si es Schematic); **Shape** (`polygon`, `hole`, `point`, con coordenadas `x,y` en el plano de su contenedor; una línea por elemento); **Placement** (`anchor`, dos líneas: punto de su plano y punto correspondiente en el del contenedor; opcional); **Walls** (`wall`, `door`, `passage`: una línea por tramo, puntos `x,y` en metros del plano y propiedades `name`, `material`, `labels`, `thickness`, `height`, `blocks`, `one_side`, `connection`; si es Schematic); **Labels**; **History** | D-030, D-093, D-099, D-111, D-118, D-119 |
| Conexión | **Travel** (`mode` · `duration` · `duration_back`; duración en vectums; `mode` es un vocabulario libre de la saga); **Path** (`line`, opcional); **Labels**; **History** | D-094, D-099 |
| Área | **Labels**; **History** | D-093 |
| Evento | **Declaration**, **Circumstances** (texto); **Effects** (lista); **Check results** (`check` · `result` · `nuance`) | D-064, D-165 |
| Registro de la resolución (Codex) | **Rolls** (lista: `rules`, `step`, `roll`, `choice`, `modifiers`, `game_result`, `override`) | D-156, D-165 |
| Escena | **Participants** (`participant` · `attendance` · `match` · `condition` · `if_missing`); **Conditions**, **Outcomes** (listas); **Checks** (lista: nombre, intenciones y `against` o `difficulty`; debajo, líneas `success`, `failure`, `benefit` y `cost` con sus efectos); **Moves** (`seq` · `character` · `x` · `y`, en metros del plano del lugar, D-160) | D-079, D-151, D-160 |
| Trama | **Aborted** (texto) | D-080 |
| Nota de saga | **Epoch** (texto): qué representa el vectum 0 | D-060, D-096 |
| Campaña | **Frame** (texto): el marco, tono, temas y sensaciones; **Acknowledged** (`member` · `invariant`): transgresiones marcadas como conocidas; la escribe Mythos | D-043, D-054, D-086 |
| Sesión | **Summary**, **Journal** (texto) | D-086 |
| Intel | **Known by** (`holder` · `how` · `by` · `via` · `event`); **History** | D-052, D-088 |
| Relación de Nexus | **Participants** (`participant` · `position`); **Spot** (solo en `location`, opcional; una línea: modo y `part`, `wall`, `x`, `y`, `z`, en metros); **Labels**; **History** | D-039, D-040, D-121 |
| Plantilla de tipo de Nexus | **Chains** (lista): en un tipo derivado, una cadena de pasos por línea, alternativas entre sí | D-092 |
| Cultura | **Languages** (`language` · `function`); **Religions** (`religion` · `recognition`); **Invariants** (`invariant` · `source` · `religion` · `prevalence` · `visibility` · `severity` · `applies_to` · `exemptions`) | D-042, D-043 |
| Idioma | **Affixes** (`affix` · `placement` · `name_kind` · `sex` · `weight`; varias filas por caso, afijo vacío = sin afijo); **Lexicon** (`word` · `meaning` · `event` opcional, solo se añade) | D-049 |
| Religión | **Figures** (`name` · `domain`); **Clergy** (texto); **Name elements** (`element` · `placement`) | D-050 |
| Invariante | **Constrains** (lista, lenguaje común) | D-043, D-083 |
| Característica | **Groups** (`group` · `description` · `requires`) | D-133 |
| Hogar | **Members** (`member_kind` · `min` · `max` · `requires`); **Bonds** (`type` · `position` · `member_kind`) | D-133 |
| Población | **Characteristics** (`characteristic` · `group` · `weight` · `requires`); **Invariants** (`culture` · `invariant` · `prevalence`): cambio local de `prevalence`; **History** | D-043, D-134 |
| Rol | **Conditions** (lista, lenguaje común); **Profile**; **Removed** | D-051, D-135, D-152 |
| Criatura | **Characteristics** (`characteristic` · `group`); **Profile**; **Labels**; **History** | D-030, D-132, D-152 |
| Agenda | **Slots** (`from` · `to` · `duration` · `purpose` · `place` · `activity` · `mode`; `place` es un enlace, el nombre de un tipo de relación de Nexus o vacío; `duration` y `mode`, opcionales; `mode`, modos de viaje separados por comas); **Activations** (solo en una eventual: `event` · `merge` · `until` · `until_event`); **History** | D-082, D-095, D-137 |
| Inventario | **Items** (`name` · `quantity`); **History** | D-034 |
| Objeto de nivel 3 | **States** (una línea por estado: nombre y propiedades `light`, `blocks`); **Transitions** (opcional; una línea por transición: nombre, origen `→` destino, con varios orígenes separados por comas o `any`; debajo, líneas `if` y `do`); **Labels**; **History** | D-034, D-120, D-123 |
| Personaje | **Labels**; **History** | D-030, D-127 |
| Insignia | **History** (una sola línea: el evento de concesión); la descripción es obligatoria | D-125 |
| Objeto | **Profile**, en los de nivel 2 y 3 | D-152 |
| Hoja mecánica | Secciones del paquete; **Active effects** (`effect` · `event`); **Changes** (`field` · `value`), en una hoja con `entry`; **History**. Hoja mínima de objeto: `holder`, `entry` y, si hace falta, Changes e History | D-072, D-154, D-163 |
| Nota de sistema (Codex) | Secciones del paquete; **Marks** (`entity` · `mark` · `event`); **Supplies** (`name` · `entry`); **History** | D-072, D-167, D-168 |
| Estado mecánico de la escena | **Order** (formato del paquete), si el juego tiene orden de actuación; **Positions** (`character` · `game_position`), si tiene posiciones propias; **Tracks** (`track` · `value`), si tiene pistas de escena | D-072, D-146, D-157, D-160, D-167 |


## Vocabulario neutral (D-150)

Lista cerrada, común a todas las sagas, que cada paquete base traduce a su juego. El paquete tiene que traducir las familias, aunque sea para responder que su juego no la tiene; las intenciones, solo si su juego las distingue. Una escena puede usar una familia o una intención.

### Intenciones

| Familia | Intenciones |
|---|---|
| `move` | `chase`, `climb`, `leap`, `swim`, `balance`, `fly`, `steer`, `escape` |
| `force` | `lift`, `break` |
| `fight` | `attack`, `grapple`, `defend`, `protect` |
| `stealth` | `sneak`, `hide`, `shadow`, `steal`, `stash` |
| `notice` | `spot`, `search`, `track`, `read_person`, `forage` |
| `reason` | `recall`, `investigate`, `decipher`, `appraise`, `navigate`, `plan` |
| `influence` | `persuade`, `deceive`, `disguise`, `charm`, `intimidate`, `bargain`, `command`, `perform`, `interrogate`, `socialize`, `tame` |
| `make` | `craft`, `repair`, `operate`, `bypass`, `concoct` |
| `care` | `heal`, `stabilize`, `comfort` |
| `endure` | `withstand`, `resist_fear`, `resist_influence`, `weather` |
| `channel` | `invoke`, `ward`, `dispel`, `commune`, `summon`, `transform` |

Precisiones: `chase` es perseguir o huir; `fly` incluye la ingravidez; `steer`, gobernar cualquier montura o vehículo; `escape`, soltarse; `break`, romper o inutilizar, también un sabotaje; `attack` y `defend` admiten alcance, `attack(far)`; `protect`, a otro; `shadow`, seguir a alguien; `stash`, ocultar algo; `spot`, percibir con cualquier sentido o instrumento; `forage`, encontrar comida, agua o refugio; `investigate`, sacar conclusiones de pruebas o fuentes; `command`, dirigir o alentar a otros; `socialize`, contactos y rumores; `tame`, calmar, adiestrar o dirigir animales; `operate`, conseguir que algo haga su función; `bypass`, anular o sortear una protección (cerradura, trampa, alarma, sistema informático); `concoct`, química, alquimia o cocina; `comfort`, aliviar el miedo o la angustia; `withstand`, dolor, cansancio, veneno y enfermedad; `weather`, un entorno hostil; `invoke`, producir un efecto sobrenatural; `commune`, obtener información por medios sobrenaturales, también presagios.

### Otras listas

| Lista | Valores |
|---|---|
| `difficulty` | `easy`, `moderate`, `hard`, `extreme` |
| `severity` | `mild`, `serious`, `severe`, de la escala común `severity` (ver «Valores de enumeración en el cuerpo») |
| `threat` | `harmless`, `ordinary`, `capable`, `dangerous`, `deadly`, `legendary` |
| `tactic` | `close_in`, `keep_distance`, `ambush`, `command`, `support`, `manipulate`; uno o dos, el primero es el principal |
| `scale` | `tiny`, `small`, `medium`, `large`, `huge`, `colossal`; seres y objetos. Ilustrativo: rata, gato, persona, caballo, elefante, ballena; llave, cofre pequeño, puerta, carro, camión, barco |
| `senses` | `darkness`, `scent`, `sound`, `vibration`, `heat`, `supernatural` |
| `use` | `weapon`, `protection`, `tool`, `vehicle`, `remedy`, `toxin` |
| `quality` | `poor`, `ordinary`, `fine`, `exceptional` |
| `burden` | `low`, `medium`, `high` |
| `nature` | `physical` (`cut`, `pierce`, `crush`), `energy` (`fire`, `cold`, `electricity`, `acid`, `radiation`, `sound`), `toxic` (`poison`, `disease`), `mental` (`fear`, `psychic`), `supernatural` (`sacred`, `profane`) |
| `reach` | `touch`, `near`, `far` |
| `affects` | `self`, `one`, `several`, `area` (objetivo de un poder) |
| `frequency` | `always` (sin límite), `limited`, `rare` (frecuencia de un poder) |
| Impedimentos | `restrained`, `prone`, `blinded`, `deafened`, `stunned`, `unconscious`, `exhausted`, `weakened`, `frightened`, `controlled`, `exposed` |

### Sección Profile (D-152)

Una línea por campo; todos son opcionales.

- **Seres**: `threat` (respecto a una persona corriente de ese mundo), `tactic`, `scale`, `modes` (modos de viaje de la saga, D-094), `senses`, `strong` y `weak` (intenciones o familias), `resists`, `immune` y `vulnerable` (`nature`), y `power`, que se puede repetir: `name`, `intention`, `reach`, `affects`, `nature` y `frequency`.
- **Objetos**: `use`, `quality`, `burden`, `scale`, `aids` (intenciones a las que ayuda), `reach`, `nature` y `power`.

## Adjuntos (D-100)

Carpeta común `attachments/` en la raíz; la ruta refleja el `id` del dueño y el uso (ilustrativo: `attachments/pharos/places/villa_del_puerto_plane.webp`). Solo imágenes `webp`: fondos de plano hasta 2048 px de lado largo; retratos e imágenes de entidad hasta 1024 px.

## Pendiente

- Tipo de `labels` si la jerarquía de etiquetas hace de ellas entidades.
