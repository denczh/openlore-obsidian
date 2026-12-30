# Gens — Personajes

## Propósito

Memoria narrativa de los **personajes con nombre** de una saga a los que se hace seguimiento (D-025), PJs y PNJs, sean de la especie que sean, con capacidad de establecer relaciones complejas (D-010). Guarda lo que no depende de las reglas del juego: su identidad y su recorrido vital, descrito en insignias (D-127). Capa de mundo físico, agnóstico de reglas (D-011). Gens es una especialización de Census (D-025), pero tiene su propio eje de niveles: no hereda el de Census (D-029).

## Quién entra en Gens (D-025)

- Personajes que forman parte de la historia desde el comienzo.
- PNJs que han interactuado con los PJs.
- Al ponerse el **foco** en un PNJ de Census: recibe un nombre, que propone Cultus y el DJ puede cambiar, se crea su entrada en Gens y se crea en Nexus la relación entre su entrada de Census y la de Gens. Recibe las etiquetas que tenía en Census, incluida `life` (D-139).
- El foco lo pone el DJ, humano o IA. El nombre lo genera Cultus a partir de la cultura del PNJ (D-026).
- Todo personaje de Gens tiene también entrada en Census, incluidos los presentes desde el comienzo (D-026).
- La creación la dirige el DJ y la orquesta Mythos en un mismo evento: entrada de Census si no existe, nota de Gens y relación `same_being` de Nexus. Lo relevante del trasfondo de la hoja de Codex se convierte en `intel` de Vigil, tramas de Chronicon, relaciones de Nexus e insignias Experience (D-128).
- Las características y los roles de un personaje son los de su entrada en Census. Su pertenencia a una cultura, a una religión y a organizaciones son relaciones de Nexus (D-023, D-039, D-050). Por eso las normas de su cultura le afectan igual que a cualquier miembro de Census (D-027, D-043).

## Niveles (D-029, D-035)

En la nota, el nivel va en `detail` (`recognized`, `distinguished`, `immortal`; D-089).

- **1 · Recognized**: el personaje recibe un nombre. Los PJs y los PNJs de Census que reciben el foco tienen nombre en Gens y se hace seguimiento de su historia: son susceptibles de recibir insignias.
- **2 · Distinguished**: recibe insignias por su historia y sus logros (D-036). Las de la familia Arc no cuentan (D-129).
- **3 · Immortal**: el personaje (NFT principal) y sus insignias (SBT vinculados a él) se llevan a blockchain, como servicio bajo demanda. Puede ser un PJ, ligado a su jugador, o un PNJ, a iniciativa del DJ. Excepción a D-029: no mide detalle, sino perdurabilidad y propiedad. Como en todos los ejes, exige haber pasado por los niveles 1 y 2. A la cadena van hechos e insignias, no la geografía de Pharos. Las insignias registran momentos, así que ninguna queda invalidada por cambios posteriores en la bóveda. El personaje inmortalizado queda vinculado a su saga, en su salón de la fama, y da a su jugador participación en los derechos de la saga (D-057). Fuera del MVP (D-008).

## Nota del personaje (D-127)

- En `gens/characters/`. Propiedades: `kind` (`pc` o `npc`, obligatoria), `detail`, `label_detail` y `labels`.
- Descripción libre y opcional; en un PNJ, lo que ayude a interpretarlo con cualquier sistema. Secciones: solo **Labels** e **History**.
- El **recorrido vital** son sus insignias ordenadas por su momento: se calcula y no se guarda. Un momento anterior a la campaña es una insignia con un `when` anterior.

## Insignias (D-036, D-125, D-126, D-129)

- Los personajes se construyen a base de experiencias, descritas en insignias: batallas, lugares visitados, relaciones, cualquier momento que el jugador decida registrar, también negativo. En una línea de tiempo, cuentan quién fue el personaje.
- Registran un momento, no un estado vigente; el estado vive donde corresponde (Nexus, etiquetas, Codex).
- Sin catálogo de insignias concretas: se crean ad hoc a partir de los tipos. El DJ las pone a disposición al inicio o al final de la partida, también como resultado de retos opcionales (D-037).
- Flexibles, siempre bajo la dirección del DJ: las reglas son para él, y Mythos avisa si no se cumplen, sin bloquear. «A discreción» significa siempre que el jugador propone y el DJ concede.
- Opcionales. Las pueden tener PJs y PNJs.
- **Consumo**: una insignia de nivel superior consume las de nivel inferior que indica la tabla. Cada una se consume una sola vez, y no cambia ni desaparece.
- **Fin de partida**: al terminar una partida corta o un capítulo de campaña, los jugadores reciben una Achievement. Merit y Champion no se reciben por terminar.

| Familia | Tipo (`type`) | `grade` | Consume | Exige además |
|---|---|---|---|---|
| Prowess | Experience | 1 | | |
| Prowess | Achievement | 1 | | |
| Prowess | Merit | 2 | Experience + Achievement | Una misión, o una situación única de supervivencia o heroísmo |
| Prowess | Champion | 3 | Merit | Una misión de dificultad notable |
| Standing | Work | 1 | | |
| Standing | Talent | 1 | | |
| Standing | Community | 1 | | |
| Standing | Speciality | 2 | Work + Talent | La misma habilidad |
| Standing | Venture | 2 | Talent | Recursos |
| Standing | Cause | 2 | Community | Recursos |
| Standing | Partnership | 2 | Community | Recursos |
| Standing | Mastery | 3 | Speciality | Obra maestra |
| Standing | Business | 3 | Venture | Inversión de capital |
| Standing | Leadership | 3 | Cause | Acto relevante por la causa |
| Standing | Legacy | 3 | Partnership | Propiedad en común |

### Nota de la insignia (D-125)

- Una nota por insignia, en `gens/badges/<personaje>/`; las de los personajes, en `gens/characters/`. Su nombre es único dentro del personaje.
- Propiedades: `holder`, `type`, `grade`, `when` (o `when_from` y `when_to`), `consumes` y `about`.
- La descripción es obligatoria y se entiende sin abrir los enlaces. **History** tiene una sola línea, con el evento de concesión; el evento vivido va en `about`.
- `consumes` va en la insignia nueva; cuáles están gastadas se calcula. Una vez concedida, no cambia, salvo erratas.

### Concesión (D-126)

- El DJ concede en Mythos, mediante un evento en la escena en curso.
- Coherencia con Codex cuando hay conexión lógica, a discreción del DJ: Mythos ofrece el cambio en la hoja al conceder una insignia, y la insignia al mejorar una habilidad, a partir de las intenciones que Codex dice que han mejorado (D-155).
- El jugador la recibe por Telegram, sin enlaces.

### Prowess (de logro)

- **Experience**: hechos que el jugador quiere que se recuerden de su personaje (una visita a un lugar destacado, una reunión, un trayecto, una herida). Se crean a discreción y no exigen superar una dificultad: son registro, histórico. Siempre será el grupo más numeroso.
- **Achievement**: superar alguna de las pequeñas pruebas o puzles secretos (información restringida de Vigil, D-052) que el DJ incluye al inicio de cada partida (no obligatorias: no superarlas no compromete la partida), o salir victorioso de un conflicto con riesgo. Se recomienda que el DJ sea generoso y reparta varias por sesión entre todos o casi todos los PJs.
- **Merit**: cumplir una misión sencilla, que puede coincidir o no con el objetivo de la partida (una misión secundaria, o a sugerencia del jugador, por ejemplo ligada a su trasfondo). También registra situaciones únicas de supervivencia o heroísmo, sin misión, y puede otorgarse a todos los que participaron.
- **Champion**: como Merit, pero solo por una misión, que entraña una dificultad notable. Se recomienda dedicar una o varias sesiones en exclusiva al personaje candidato.

### Standing (de rango)

Reflejan la relación del personaje con la sociedad en la que vive, así que exigen una sociedad suficientemente compleja.

- **Work**: un trabajo realizado. El pago lo decide el DJ aparte.
- **Talent**: práctica o entrenamiento de una habilidad, por experiencia, con un maestro o de forma autodidacta.
- **Community**: el personaje es activo socialmente y suma contactos de distintos ámbitos, desarrollando una red social diversa.
- **Speciality**: se especializa en una habilidad con talento ya desarrollado. Da acceso a trabajos que exigen esa especialidad.
- **Venture**: emprende un negocio ligado a un Talent, arriesgando recursos. Depende del lugar: no es lo mismo la capital que un territorio fronterizo.
- **Cause**: desarrolla afinidad por un ideal político y hace campaña por él, arriesgando recursos. Si prospera, crea un círculo de seguidores.
- **Partnership**: vínculo fuerte con un individuo (hermano de sangre, alma gemela, cónyuge), arriesgando recursos (ilustrativo: que se acepte una proposición de matrimonio). Depende de una relación de Nexus; es registro histórico aunque el vínculo se rompa, así que puede haber varias.
- **Mastery**: alcanza la maestría en una habilidad plenamente desarrollada, con una obra maestra. Da acceso a trabajos mejor remunerados.
- **Business**: es propietario de un negocio, que le da una fuente de recursos fija. Depende del lugar y exige una inversión de capital.
- **Leadership**: se convierte en líder reconocido de un movimiento político, con seguidores fieles, capacidad de convocatoria y opinión respetada en ciertas esferas. Exige un acto relevante por la causa. Depende de una relación de Nexus.
- **Legacy**: dispone de un PNJ heredero. Exige una propiedad en común (ilustrativo: una vivienda familiar). El heredero consta como una relación narrativa de Nexus. Al morir el personaje, sus insignias se conservan y el heredero recibe insignias nuevas y posesiones, a discreción del DJ (D-038, D-130).

En Venture, Cause y Partnership, el DJ decide cuánto se arriesga y si hay tirada. Si falla, los recursos se pierden y no hay insignia.

### Arc (D-129)

Abren y cierran cada etapa del personaje. Sin `grade`, no consumen ni se consumen.

- **Prologue**: en su primera sesión en una campaña; da contexto a su llegada.
- **Epilogue**: cuando termina su papel, por fin de campaña, retirada o muerte.
- Puede haber varios pares; un arco es lo que queda entre los dos y se calcula. Tras un Epilogue, no recibe insignias hasta un nuevo Prologue; Mythos avisa, sin bloquear.

## Muerte (D-130)

- Etiqueta dinámica reservada `life` (`alive`, `dead`); sin ella, está vivo. La cambia un evento, también para volver a la vida. Codex no la cambia por su cuenta: lo decide el DJ.
- Mythos recuerda al DJ lo pendiente (Epilogue, cuerpo, relaciones, posesiones, heredero), sin automatismos.

## Catálogo MCP (D-131)

- **Condiciones**: `gens.label(character, name)`, `gens.labeled(character, label)`, `gens.alive(character)`.
- **Efectos**: `gens.set_label(character, name, value)`.
- **Operación** (Mythos y el DJ): `create_character`, `edit_character`, `grant_badge(character, name, type, description, when?, consumes?, about?)`.
- **Lectura** (Mythos y la IA): `characters(kind?, alive?)`, `profile(character)`, `badges(character, type?, available?)`, `history(character)`.

## Responsabilidades (según notas)

- Identidad y recorrido vital de los personajes (D-127). Sus secretos son información restringida de Vigil (D-052).
- Etiquetas: eje común Identity, Impressionist, Realist (D-029, D-030). Nivel en `label_detail`; estáticas en `labels` (D-089).
- Renderizaciones para jugadores bajo demanda (servicio común de imágenes, D-019).

## Qué NO hace

- Dónde está un lugar o cómo se llega → **Pharos**.
- Dónde está un personaje → **Nexus** (D-112, D-121); la posición calculada de un PNJ, de **Census** (D-032).
- Criaturas sin seguimiento → **Census**.
- Objetos → **Inventarium**.
- Estadísticas y su resolución, y los ganchos, motivaciones y trasfondo que pida cada sistema → **Codex** (D-011, D-024, D-127).
- Relaciones con otras entidades (personas, criaturas, lugares, objetos, culturas) → **Nexus** (D-014).
- Qué sabe cada personaje y sus secretos → **Vigil** (D-052).
- Idioma, religión y generación de nombres → **Cultus** (D-022).
- Rutinas y agendas de PNJs → **Census** (D-032).

## Preguntas abiertas

- Después del MVP: tipos de insignia creados por el DJ, insignias para personajes niños y Scars (D-036).
- Qué hechos se llevan a la cadena (D-035).
- Si un personaje inmortalizado paga hacia la saga cuando se licencia por separado (D-057).
- Qué pasa con los derechos cuando el NFT de un personaje cambia de manos (D-057).
- Después del MVP, con el nivel Immortal (fuera del MVP por completo, D-035): dónde se registra qué jugador lleva un PJ; hoy solo está en la configuración local de Mythos (D-108).
