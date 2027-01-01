# Openlore — Registro de decisiones

Formato: **D-XXX · Título** — contexto, decisión, consecuencias. Este documento prevalece sobre cualquier otro. Desde el 2027-01-01, las decisiones **técnicas** se registran como ADR en el repositorio público de código; este registro sigue decidiendo el dominio y remite a ellos.

**Cada entrada refleja lo vigente.** Cuando una decisión cambia, se corrige en su sitio y se añade al final una línea de *Traza* con la fecha y lo que cambió. Una decisión que deja de aplicarse por completo se marca como *Sustituida* y remite a la que la reemplaza. Así el registro se lee sin contradicciones y conserva la historia.

---

### D-001 · Nombre del proyecto: Openlore
**Decisión.** El proyecto se llama Openlore. EVUM queda descartado como nombre.
*Traza (2026-10-17): el proyecto pasa a llamarse Openlore; antes se llamaba Everlore.*

### D-002 · Software abierto; negocio en Mythos Premium
**Decisión.** El núcleo, los módulos y el plugin de Mythos para Obsidian son gratuitos y open source. Descargar, crear, jugar y ampliar una saga es gratis. El negocio es **Mythos Premium**, una aplicación de escritorio de pago, cerrada, con una experiencia de usuario superior y más funcionalidades.
- La lógica de Mythos es abierta: solo se cierra Mythos Premium, que es otra interfaz sobre el mismo núcleo.
- Lo que es gratis no pasa a ser de pago, y una saga abierta en Premium se abre siempre en la versión gratuita.
- Las licencias del código las fija el ADR 0008; la de las sagas, D-169.
*Traza (2026-10-17): se abandona la venta de sagas empaquetadas en un marketplace; el negocio pasa a la contribución y a la licencia de derechos (D-058). Antes el título era «negocio en las sagas».*
*Traza (2027-01-01): el negocio pasa de los derechos de las sagas a Mythos Premium. Antes el título era «Software gratuito y open source; negocio en los derechos de las sagas».*

### D-003 · Un módulo independiente por subsistema
**Decisión.** Cada subsistema es un módulo independiente, con su propio código, su carpeta, su API publicada de consulta y creación y su especificación. Todos corren en **un solo proceso**, con **un solo servidor MCP**, que agrupa las herramientas por módulo (ADR 0002). Un módulo nunca mira dentro de otro: le pregunta por medio de su API (ADR 0003). La lista de módulos está en D-010, ampliada por D-014 y D-022.
**Consecuencias.** Hace falta una convención de identificadores compartidos y referencias cruzadas (resuelta en D-017).
*Traza (2026-10-12): la lista original (Pharos, Gens, Codex, Nexus, Vigil) se remite a D-010; la convención de identificadores se resolvió en D-017.*
*Traza (2027-01-01): los nueve módulos corren en un solo proceso, con un solo servidor MCP, y se preguntan por su API (ADR 0002, ADR 0003).*

### D-004 · El LLM narra; el estado vive en los módulos
**Contexto.** Los LLM fallan como almacén de estado y destacan traduciendo estado estructurado a prosa.
**Decisión.** La IA nunca es fuente de verdad. Todo hecho establecido en juego pasa por una herramienta que lo registra como hecho canónico.

### D-005 · Una bóveda Obsidian por módulo
*Sustituida por D-016.*
**Decisión original.** Cada módulo tenía su bóveda Obsidian.
*Traza (2026-10-12): sustituida por D-016 (una bóveda por saga). Lo que dejaba abierto se resolvió en D-018.*

### D-006 · Mythos: aplicación de escritorio para el DJ humano
**Decisión.** Mythos es una aplicación de escritorio que orquesta todos los módulos para el director de juego humano. Puede incluir IA, pero no depende de ella. La IA vive en Mythos (D-066). Toda la información de la campaña, incluidos los secretos, está en Mythos (D-044). Mythos tiene un servidor que el DJ puede dejar encendido para que los jugadores jueguen entre sesiones de forma desatendida (D-045). Tiene dos formas, que son interfaces del mismo núcleo: el plugin de Obsidian, gratuito, y **Mythos Premium**, la aplicación de escritorio de pago (D-002).
*Traza (2026-10-28): la IA vive en Mythos (D-066); los secretos no salen de Mythos (D-044); Mythos tiene un servidor que el DJ deja encendido para el juego desatendido (D-045).*
*Traza (2026-12-06): en el MVP, Mythos es un plugin de Obsidian de escritorio; después del MVP sigue siendo una aplicación de escritorio (D-109).*
*Traza (2027-01-01): Mythos Premium es la aplicación de escritorio de pago; el plugin sigue siendo gratuito (D-002).*

### D-007 · Codex es únicamente reglas mecánicas
**Decisión.** Codex se ocupa solo de las reglas mecánicas de cada juego de rol: tiradas, estadísticas y su aplicación (D-011, D-024). Foundry VTT no forma parte de Codex: es el visor y tablero de Mythos en el MVP (D-099, D-101).
*Traza (2026-10-12): precisada por D-011 (las estadísticas son reglas) y D-024 (las reglas del mundo no son de Codex).*
*Traza (2026-12-06): el adaptador de Foundry VTT deja de ser una posibilidad aparte, no decidida: Foundry es el VTT del MVP, visor y tablero de Mythos, y no forma parte de Codex (D-101).*

### D-008 · Blockchain fuera del MVP
**Decisión.** Blockchain no entra en el MVP. Todo lo relativo a blockchain queda fuera, incluido el nivel Immortal de Gens (D-035). Después del MVP, solo se usa para la propiedad de los personajes inmortalizados, como servicio opcional.
*Traza (2026-10-13): se explicita que todo lo relativo a blockchain, incluido el nivel Immortal de Gens (D-035), queda fuera del MVP.*
*Traza (2026-10-17): blockchain deja de ser solo una línea de exploración: es la base prevista de la arquitectura de derechos (D-057). Sigue fuera del MVP.*
*Traza (2027-01-01): blockchain deja de ser la base de los derechos de las sagas, que llevan una licencia (D-169).*

### D-009 · Pharos se diseña desde cero
**Decisión.** Se descarta el diseño previo de Pharos. El diseño empieza de nuevo a partir de la ficha `subsistemas/pharos.md`.

### D-010 · Gens se divide en Gens, Census e Inventarium
**Contexto.** D-003 agrupaba en Gens personajes, criaturas y objetos.
**Decisión.** Los módulos son: Pharos (localizaciones), Gens (personajes), Census (población y criaturas), Inventarium (objetos), Codex (reglas), Chronicon (tramas) y Vigil (quién sabe qué), a los que se suman Nexus (relaciones, D-014) y Cultus (culturas, D-022). Gens no se limita a humanos: recoge los personajes principales, PJs y PNJs, con información rica y capacidad de establecer relaciones complejas. El número de módulos no está cerrado; si conviene, se añadirán más.
**Consecuencias.** Census e Inventarium tienen su carpeta en la bóveda de la saga (D-016). Las relaciones entre entidades de módulos distintos viven en Nexus (D-014). Mythos es cliente de todos los módulos.
*Traza (2026-10-12): Bestiarium pasó a llamarse Census (D-021) y el módulo de tramas, Chronicon (D-013). La bóveda propia por módulo pasó a carpeta (D-016). El sistema de relaciones, abierto aquí, se resolvió en D-014. Se añadieron Nexus y Cultus.*

### D-011 · Mundo físico y mundo abstracto; el mundo físico es agnóstico de reglas
**Decisión.** Los módulos se agrupan conceptualmente en dos capas: **mundo físico** (Pharos, Gens, Census, Inventarium) y **abstracto** (Codex, Chronicon, Nexus, Vigil, Cultus). Los módulos del mundo físico son agnósticos de las reglas. Las estadísticas, que varían de un juego a otro, viven en Codex. Precisa D-007: las estadísticas de cada sistema forman parte de las reglas.
**Consecuencias.** Se resuelve la frontera Gens↔Codex sobre hojas de personaje: los atributos propios de un sistema van a Codex. Cada hoja mecánica enlaza a su entidad (`holder`, D-154). La sección **Profile** describe a un ser o a un objeto sin estadísticas y no es una regla (D-152).
*Traza (2026-10-12): nombres actualizados (D-013, D-021); Nexus y Cultus añadidos a la capa abstracta (D-014, D-023).*
*Traza (2026-12-30): la hoja enlaza a su entidad, sin pasar por Nexus (D-154); se añade **Profile** (D-152).*

### D-012 · Los encuentros aleatorios son de Chronicon
**Decisión.** Los encuentros se gestionan en Chronicon. Por ahora solo hay encuentros por agenda, sin azar (D-085).
**Consecuencias.** Census aporta las criaturas; Chronicon decide cuándo y cómo se produce el encuentro.
*Traza (2026-10-12): nombres actualizados (D-013, D-021).*
*Traza (2026-11-08): por ahora solo hay encuentros por agenda; los encuentros por tabla con azar y la dificultad configurable quedan fuera (D-085).*

### D-013 · El módulo de tramas pasa a llamarse Chronicon
**Decisión.** El módulo de sagas, tramas y eventos se llama **Chronicon**. El nombre Nexus queda para el módulo de relaciones (D-014).
**Consecuencias.** Las menciones al módulo de tramas en D-001 a D-012 se han corregido a Chronicon.

### D-014 · Nexus: módulo de relaciones entre entidades
**Contexto.** D-010 y D-011 dejaron abierto un sistema transversal de relaciones entre entidades de módulos distintos. Las relaciones contienen información rica (historial) y son dinámicas.
**Decisión.** Toda relación entre entidades vive en **Nexus**, un módulo nuevo de la capa abstracta, salvo la jerarquía y las conexiones espaciales, que son de Pharos (D-028), las referencias que definen una cultura, que son de Cultus (D-041), el lugar que describe una población, que es de Census (D-134), el titular de una hoja mecánica, que es de Codex (D-154), y quién conoce qué, que es de Vigil (D-052). Cada relación es una entidad con:
- `id`, como toda entidad de Openlore.
- Un tipo **libre** (`type`), sin catálogo cerrado: pueden surgir tipos nuevos en cualquier momento y existir relaciones únicas.
- **Participantes**, cada uno con su posición (D-039).
- Descripción: cuenta el origen de la relación.
- Estado: su conjunto de etiquetas dinámicas (D-030).
- Historial: el de esas etiquetas y el de las altas y bajas de participantes, en el que solo se añade; cada entrada recoge el cambio y referencia el evento de Chronicon que lo causó (D-062).

Chronicon registra el evento; Nexus guarda el cambio de la relación con una referencia a ese evento.
**Consecuencias.** Pharos, Gens, Census e Inventarium dejan de guardar relaciones: posesión, ubicación de objetos, relaciones personales, criatura↔lugar, etc., pasan a Nexus. Los momentos del historial se expresan en vectums (D-060). Mythos es cliente de todos los módulos.
*Traza (2026-10-12): excepción de la jerarquía espacial (D-028); el «estado actual» y el historial propios de la relación pasan a ser sus etiquetas dinámicas y el historial de estas (D-030); nombres actualizados (D-021).*
*Traza (2026-10-14): los extremos dirigidos o mutuos pasan a ser participantes con posición (D-039); el historial recoge también las altas y bajas de participantes.*
*Traza (2026-10-14): se añade la excepción de las referencias que definen una cultura, estructura propia de Cultus (D-041).*
*Traza (2026-10-16): se añade la excepción de quién conoce qué, estructura propia de Vigil (D-052).*
*Traza (2026-10-19): el historial usa el modelo de tiempo de juego de D-060.*
*Traza (2026-11-09): toda entrada del historial referencia su evento (D-062); el tipo libre va en `type` (D-089).*
*Traza (2026-12-27): se añade la excepción del lugar que describe una población, propiedad de Census (D-134).*
*Traza (2026-12-30): la hoja mecánica enlaza a su titular en Codex (D-154).*

### D-015 · Vigil es una especialización de Nexus
*Sustituida por D-033.*
**Decisión original.** Vigil guardaba un tipo de relación específico, el conocimiento (quién sabe qué), como especialización de Nexus.
*Traza (2026-10-12): sustituida por D-033: Vigil no es una especialización de Nexus y está por definir.*

### D-016 · Una bóveda por saga, con una carpeta por módulo
**Contexto.** Los enlaces de Obsidian no cruzan bóvedas: con una bóveda por módulo (D-005), el grafo no muestra las relaciones de Nexus (D-014).
**Decisión.** Cada saga es **una única bóveda Obsidian** con una carpeta por módulo (`pharos/`, `gens/`, `census/`, `inventarium/`, `codex/`, `chronicon/`, `nexus/`, `vigil/`, `cultus/`). Cada módulo solo escribe en su carpeta y lo demás se lo pregunta a los otros módulos por su API, con los identificadores (ADR 0003). Excepciones, en la raíz de la bóveda: la nota de saga, que escribe Mythos (D-096); la carpeta de adjuntos `attachments/` (D-100), y la carpeta de semillas `seminarium/`, que escriben el DJ y Mythos (D-110). Sustituye a D-005.
**Consecuencias.** Los enlaces y el grafo de Obsidian funcionan entre todas las entidades. Mythos puede funcionar sin IA y la saga sigue siendo un repositorio empaquetable. La independencia de los módulos (D-003) se apoya en la escritura por carpeta, que hace cumplir el núcleo: rechaza un cambio fuera de la carpeta del módulo que lo propone (ADR 0004). La bóveda de cada campaña es una rama de la bóveda de su saga (D-059).
*Traza (2026-10-12): lista de carpetas actualizada (D-021, D-022).*
*Traza (2026-10-19): la bóveda de una campaña es una rama de la bóveda de su saga (D-059).*
*Traza (2026-12-05): se añade la excepción de la nota de saga en la raíz de la bóveda (D-096).*
*Traza (2026-12-05): se añade la excepción de la carpeta de adjuntos (D-100).*
*Traza (2026-12-13): se añade la excepción de la carpeta de semillas (D-110).*
*Traza (2027-01-01): un módulo no lee las carpetas de otros, les pregunta (ADR 0003), y el núcleo hace cumplir la escritura por carpeta (ADR 0004).*

### D-017 · Identificador compartido en el frontmatter
**Contexto.** D-003 dejó abierta la convención de identificadores compartidos para las referencias cruzadas entre módulos.
**Decisión.** Toda entidad de Openlore, incluidas las relaciones de Nexus, tiene un campo `id` en el frontmatter de su nota. Ese `id` es el que se usa para referenciarla desde las carpetas de otros módulos.
**Consecuencias.** El `id` es la ruta de la nota en la bóveda, sin extensión (ilustrativo: `gens/characters/orrik_de_issardi`), y es único en la saga (D-053). Es texto, sin corchetes: no es un enlace (D-089).
*Traza (2026-10-16): se resuelve el formato del `id`: la ruta de la nota en la bóveda (D-053).*
*Traza (2026-11-09): el `id` es texto sin corchetes (D-089).*

### D-018 · La bóveda es el almacenamiento canónico
**Contexto.** D-005 dejó abierto si la bóveda es el almacenamiento canónico o una vista.
**Decisión.** La bóveda es el almacenamiento canónico: es la infraestructura. Cada módulo la consulta y actualiza como una base de datos.
**Consecuencias.** No hay un almacén paralelo que sincronizar. Lo que se edite a mano en la bóveda es tan canónico como lo que escriba un módulo. Lo que se lleva a blockchain (D-035) no es un almacén paralelo: es un registro de hechos e insignias en el que solo se añade. Como las insignias registran momentos de la historia del personaje (D-036), ninguna queda invalidada por cambios posteriores en la bóveda. Los cambios que surgen del juego individual entre sesiones son propuestas y solo pasan a ser canónicos cuando el DJ los acepta (D-037). Foundry VTT no guarda nada propio: los muros están en Pharos (D-119) y las fuentes de luz, en Inventarium (D-122).
*Traza (2026-10-13): se añade la relación entre la bóveda y lo que se lleva a blockchain (D-035).*
*Traza (2026-10-14): los cambios del juego individual entre sesiones solo son canónicos cuando el DJ los acepta (D-037).*
*Traza (2026-10-17): el registro de autoría, derivación y licencias tampoco es un almacén paralelo (D-057).*
*Traza (2026-12-05): excepción temporal del MVP para lo dibujado en Foundry que Pharos no necesita (D-099).*
*Traza (2026-12-22): la excepción temporal queda solo para las luces; los muros pasan a Pharos (D-119).*
*Traza (2026-12-23): desaparece la excepción temporal: las fuentes de luz son objetos de Inventarium (D-122).*
*Traza (2027-01-01): se quita el registro de autoría y derechos en la cadena (D-169).*

### D-019 · Imágenes bajo demanda como servicio común
**Decisión.** La generación de imágenes bajo demanda (lugares, criaturas, personajes…) mediante API de IA es un servicio común, no una capacidad de cada módulo.
**Consecuencias.** Los módulos no integran generación de imágenes; queda por decidir dónde vive ese servicio. Las imágenes se guardan en la carpeta de adjuntos (D-100).
*Traza (2026-10-16): se concreta que falta fijar la carpeta de adjuntos (D-053).*
*Traza (2026-12-05): la carpeta de adjuntos la fija D-100.*

### D-020 · Todo objeto, incluido el mobiliario, es de Inventarium
**Contexto.** Quedaba abierto si el mobiliario de un lugar era parte del lugar (Pharos) o un objeto (Inventarium).
**Decisión.** El mobiliario y cualquier otro objeto son entidades de Inventarium. Pharos no tiene «objetos de lugar» propios.
**Consecuencias.** Todo objeto está en un inventario, y el inventario se ubica en su lugar con `location` (D-121) y su dueño o poseedor consta en la relación `ownership` de Nexus (D-161). La ficha rápida de un lugar muestra sus objetos consultando Nexus e Inventarium; la lista de objetos de un inventario se calcula (D-065). Los objetos con estados, puertas y cierres incluidos, también son de Inventarium (nivel 3, D-034). Un **rasgo fijo** de un lugar (ilustrativo: una fuente, un altar tallado en la roca) es parte de la descripción del lugar hasta que necesita identidad (pasa a objeto de nivel 2) o estado (nivel 3), en el inventario del lugar (D-098).
*Traza (2026-10-13): los objetos se organizan en inventarios y los objetos con estados, puertas incluidas, son de Inventarium (D-034).*
*Traza (2026-10-20): la lista de objetos de un inventario se calcula (D-065).*
*Traza (2026-12-05): se fija la frontera de los rasgos fijos (D-098).*
*Traza (2026-12-31): el vínculo del inventario con su dueño es la relación `ownership` (D-161).*

### D-021 · Bestiarium pasa a llamarse Census
**Decisión.** El módulo de criaturas se llama **Census**.
**Consecuencias.** Las menciones a Bestiarium en D-010 a D-020 se han corregido a Census; su carpeta en la bóveda de la saga es `census/` (D-016).

### D-022 · Cultus: módulo de culturas
**Decisión.** Nuevo módulo **Cultus**, dedicado a las culturas: idiomas, religiones y nombres (generados a partir del idioma y la religión). Su alcance y su capa se precisan en D-023.
**Consecuencias.** Pasa a haber nueve módulos; Mythos es cliente de todos. Cultus tiene su carpeta `cultus/` en la bóveda de la saga (D-016). La pertenencia de una entidad a una cultura y la ciudad de origen son relaciones y, por D-014, viven en Nexus.
*Traza (2026-10-12): la ciudad de origen, atribuida inicialmente a Cultus, pasó a Nexus (D-023).*

### D-023 · Alcance de Cultus
**Contexto.** D-022 creó Cultus y dejó pendientes su capa, sus reglas y su frontera con Nexus.
**Decisión.**
- Cultus pertenece a la capa **abstracta** (D-011).
- Las reglas sencillas que rigen idiomas y religiones viven en **Cultus** (D-048): son reglas del mundo, no reglas mecánicas de juego (D-024).
- Además de idiomas, religiones y nombres, Cultus recoge otros rasgos culturales (costumbres, arte…).
- La ciudad de origen es una relación y vive en **Nexus** (D-014), no en Cultus.
**Consecuencias.** Cultus no guarda la ciudad de origen. La pertenencia de una entidad a una cultura es igualmente una relación de Nexus (D-014). Las reglas de idiomas y religiones se codifican en D-049 y D-050.
*Traza (2026-10-15): se quitan las leyes de los rasgos culturales; Cultus no modela sistemas jurídicos (D-047).*
*Traza (2026-10-15): las reglas de idiomas y religiones son reglas sencillas que dan tono (D-048).*
*Traza (2026-11-16): la codificación de las reglas, antes pendiente, la fijan D-049 y D-050.*

### D-024 · Codex: reglas mecánicas de cada juego de rol
**Decisión.** Codex se ocupa de las reglas **mecánicas** de cada juego de rol (tiradas, estadísticas, resolución). Las reglas que rigen el mundo (idiomas, religiones…) no son de Codex. Precisa D-007 y D-011.

### D-025 · De Census a Gens: un PNJ en foco pasa a ser personaje
**Contexto.** Quedaba abierto el criterio entre personaje (Gens) y criatura (Census), y si una entidad puede tener entrada en ambos.
**Decisión.** Gens recoge los personajes con nombre que forman parte de una saga y a los que se hace seguimiento: los que forman parte de la historia desde el comienzo y los que han interactuado con los PJs. Cuando se pone el foco en un PNJ de Census:
1. Cultus propone un nombre y el DJ lo acepta o escribe otro (D-026).
2. Se crea su entrada en Gens.
3. Se crea en Nexus una relación entre la entrada de Census y la de Gens.
**Consecuencias.** Census guarda también PNJs individuales. Una entidad no se mueve de módulo: la entrada de Census se conserva, con el mismo nombre descriptivo y el mismo `id` (D-132), y queda vinculada a la de Gens, a la que pasan sus etiquetas (D-139). Concreta que Gens es una especialización de Census.
*Traza (2026-12-27): el nombre es una propuesta que el DJ puede cambiar; la nota de Census no cambia de nombre (D-132) y sus etiquetas pasan a Gens (D-139).*

### D-026 · Precisiones sobre el foco y las entradas en Census
**Contexto.** D-025 dejó abiertos quién pone el foco, si los personajes presentes desde el comienzo tienen entrada en Census y quién genera el nombre.
**Decisión.**
- El foco lo pone el **DJ**, sea humano o IA.
- Todo personaje de Gens tiene también entrada en Census, incluidos los que forman parte de la historia desde el comienzo.
- El nombre que recibe un PNJ al ponerse en foco lo genera **Cultus** a partir de su cultura.
- La entrada en Census es **obligatoria**: al crear un personaje de Gens, Mythos crea también su entrada en Census si no existe (D-128), y la validación avisa si un personaje no la tiene.
- Si el personaje no existía en Census (ilustrativo: un PJ), su entrada se crea en nivel Basic con las características que fijen el jugador y el DJ. El DJ puede promocionarla a Behavioral y asignarle roles, como a cualquier criatura (D-031). Así conviven en Census individuos de distintos niveles.
- El **`id` de Census es la identidad del personaje en las comprobaciones de Cultus** (D-043). Las consultas de Nexus siguen la relación Census↔Gens: una relación registrada con el `id` de Gens cuenta igual que si se hubiera registrado con el de Census.
**Consecuencias.** Toda entrada de Gens tiene su relación Census↔Gens en Nexus. El foco no se dispara de forma automática por interacción con los PJs: es una acción explícita del DJ, que Mythos debe ofrecer como herramienta; en el juego desatendido, la usa la IA de Mythos (D-045).
*Traza (2026-11-16): la entrada en Census es obligatoria y se crea con el personaje si no existe; los PJ entran en nivel Basic; el `id` de Census es la identidad del personaje en las comprobaciones de Cultus.*
*Traza (2026-11-16): el modo solitario se resuelve con el juego desatendido: en él, el foco lo pone la IA de Mythos (D-045).*
*Traza (2026-12-25): la creación del personaje y de su entrada en Census la orquesta Mythos, no la herramienta de Gens (D-128).*

### D-027 · Las invariantes son de Cultus
**Decisión.** Las **invariantes** son normas que impone una cultura. No son imposibilidades: pueden transgredirse, pero la transgresión es tan rara como indique la cultura y tiene consecuencias. Ejemplo ilustrativo: en una cultura monógama, una familia polígama es muy rara y probablemente oculta su relación, porque descubrirla le traería problemas con la justicia. Las invariantes viven en **Cultus**, no en Nexus. Su efecto se deja sentir sobre todo en Census: al crear un individuo a partir de sus características y su cultura, se aplican las invariantes.
**Consecuencias.** Nexus no define ni comprueba invariantes. Las invariantes pueden restringir datos de otros módulos, incluidas relaciones de Nexus (en el ejemplo, las de matrimonio). Cómo se expresan, dónde se comprueban y cómo se aplican lo fija D-043.
*Traza (2026-10-14): las invariantes las definen las culturas (Cultus), no las relaciones de Nexus; se aplican sobre todo en Census.*
*Traza (2026-10-14): las invariantes dejan de ser condiciones que deben cumplirse y pasan a ser normas que se pueden transgredir, con frecuencia y consecuencias (D-043).*

### D-028 · La jerarquía y las conexiones espaciales son estructura propia de Pharos
**Contexto.** D-014 lleva toda relación entre entidades a Nexus, y quedaba abierto si la contención entre lugares y sus conexiones eran relaciones de Nexus o estructura de Pharos.
**Decisión.** La jerarquía espacial (qué lugar está dentro de cuál), que es **solo geográfica física**, y las conexiones entre lugares son **estructura propia de Pharos**, no relaciones de Nexus. Una casa está siempre dentro de su pueblo: no puede trasladarse. En Nexus van las relaciones que pueden cambiar. Precisa D-014 con esta excepción.
**Consecuencias.** El nivel Topological de Pharos (D-029) es enteramente de Pharos. En el nivel Cartographic, la contención puede deducirse de la geometría sin duplicarse en Nexus. El enrutador de Pharos trabaja sobre su propia estructura.
*Traza (2026-10-20): la referencia de contención la guarda el lugar contenido, que enlaza al que lo contiene (D-065).*
*Traza (2026-11-29): la jerarquía es solo geográfica física; las divisiones políticas y otras agrupaciones que cambian o se solapan son áreas (D-093). El modelo de la conexión lo fija D-094.*

### D-029 · Niveles de detalle: un eje propio por módulo del mundo físico y un eje común de etiquetas
**Contexto.** No todos crean y juegan igual (ver «Para quién» en la visión). Un mundo rico puede tener zonas muy desarrolladas junto a otras apenas esbozadas.
**Decisión.** Cada módulo del mundo físico tiene un eje de detalle propio, y todos comparten un eje común de etiquetas. En todos los ejes, cada nivel se construye sobre el anterior: para tener un nivel hay que pasar por los anteriores (por ejemplo, no hay nivel Realist sin Impressionist).

El nivel de detalle se asigna **entidad por entidad**: no es una configuración del sistema completo ni de un módulo. Se asigna a la **entidad principal** de cada módulo: el lugar en Pharos, la criatura en Census, el objeto en Inventarium. Las demás entidades de un módulo (características y roles de Census, inventarios de Inventarium) no tienen nivel propio. Ejemplo ilustrativo: en Pharos, una ciudad donde transcurre gran parte de una saga puede estar en nivel Cartographic mientras el resto del mundo sigue en Topological. Una entidad puede tener más nivel que la que la contiene (una ciudad Cartográfica dentro de una región Topológica). En todos los ejes, el nivel de una entidad puede subir durante el juego por un evento (ilustrativo: un encantamiento convierte un objeto simple en un objeto con estados). En Census, el nivel sigue al contenido de la nota y también puede bajar (D-135).
- **Pharos**: 1 Topological, 2 Schematic, 3 Cartographic.
- **Census**: 1 Basic, 2 Behavioral, 3 Agentive.
- **Inventarium**: 1 Inventory, 2 Singular, 3 Interactive (D-034).
- **Gens**: 1 Recognized, 2 Distinguished, 3 Immortal (D-035). Gens no hereda el eje de Census. Gens es una excepción: su nivel 3 no mide detalle, sino perdurabilidad y propiedad, aunque exige haber pasado por los niveles 1 y 2.
- **Etiquetas (común a Pharos, Gens, Census, Inventarium y las relaciones de Nexus; D-030)**: 1 Identity, 2 Impressionist, 3 Realist. Los nombres se inspiran en la pintura (un cuadro impresionista frente a uno realista).
- En la nota, el nivel del eje propio va en `detail` y el del eje de etiquetas, en `label_detail`, con el nombre del nivel en minúsculas (D-089).
En Pharos, Schematic tiene coordenadas en metros, pero aproximadas y en un **plano local** de cada lugar (D-099); Cartographic tiene un sistema de coordenadas global y preciso, del que se puede deducir la contención (D-028).
**Consecuencias.** Modelar el nivel de detalle orienta a la IA sobre cuánto puede generar o improvisar; lo que se genere o improvise y se establezca en juego se registra como hecho canónico (D-004). Los niveles bajos no son un «modo improvisación»: permiten que un mundo rico tenga zonas todavía sin desarrollar.
*Traza (2026-10-12): las relaciones de Nexus entran en el eje de etiquetas (D-030); se explicita que no se pueden saltar niveles.*
*Traza (2026-10-13): Gens recibe su nivel 3, Immortal (D-035), como excepción a que los niveles midan detalle.*
*Traza (2026-10-13): se explicita que el nivel de detalle es de cada entidad, no una configuración del sistema ni de un módulo, y que una entidad puede tener más nivel que la que la contiene. Se añaden el eje de Inventarium (D-034), la subida de nivel por un evento durante el juego y el concepto de entidad principal.*
*Traza (2026-10-14): se recogen los niveles 1 y 2 de Gens, Recognized y Distinguished (D-035).*
*Traza (2026-11-09): el nivel va en `detail` y el de etiquetas, en `label_detail` (D-089).*
*Traza (2026-12-05): en el MVP, Pharos tiene Topological y Schematic, este solo como datos (D-097, D-099); entran los tres niveles de etiquetas (D-098).*
*Traza (2026-12-22): se precisa la diferencia entre Schematic (metros aproximados en un plano local) y Cartographic (sistema global y preciso) (D-118).*
*Traza (2026-12-27): en Census, el nivel sigue al contenido y también puede bajar (D-135).*

### D-030 · Etiquetas: entidades del mundo físico y relaciones de Nexus; estáticas y dinámicas
**Decisión.**
- Se etiquetan las entidades de Pharos, Gens, Census e Inventarium y las relaciones de Nexus.
- En una relación, la entidad de Nexus cuenta su origen y las etiquetas dinámicas con su historial recogen cómo evoluciona a lo largo del tiempo (ejemplo ilustrativo: la relación entre dos personajes).
- Las **etiquetas estáticas** (nivel Impressionist) no cambian durante el juego.
- Las **etiquetas dinámicas** (nivel Realist) llevan información adicional y pueden cambiar. Tienen historial en el que solo se añade, con referencia al evento de Chronicon que causó cada cambio.
- En caso de conflicto, las etiquetas prevalecen sobre la descripción.
- No son tags de Obsidian: las estáticas van en la propiedad `labels`, no en `tags`; las dinámicas van en el cuerpo, con su valor vigente en la sección **Labels** y sus cambios en **History** (D-053, D-089).
**Consecuencias.** La trazabilidad alcanza al estado de las entidades físicas (un objeto que se rompe, un lugar que se quema) y a la evolución de las relaciones. Las etiquetas siguen sujetas a D-011: no contienen reglas mecánicas. El estado de una relación de Nexus es su conjunto de etiquetas dinámicas: no hay un mecanismo de estado aparte (D-014).
*Traza (2026-10-12): la versión inicial excluía las relaciones de Nexus; se incluyen, y su estado pasa a ser su conjunto de etiquetas dinámicas.*
*Traza (2026-10-16): las etiquetas no usan la clave reservada `tags` de Obsidian (D-053).*
*Traza (2026-11-09): la clave de las etiquetas estáticas es `labels`; las dinámicas van en las secciones Labels y History (D-089).*

### D-031 · Census: características, roles y criaturas
**Contexto.** D-025 dejó abierto si Census guarda tipos además de individuos. Los niveles de detalle de Census (D-029) lo concretan.
**Decisión.** Census guarda entidades de definición (características y roles) y su entidad principal, la criatura:
- **Poblaciones**: información estadística agregada de la gente de un lugar (edad, sexo, profesión, renta…), con características base y otras que pueden definirse. Cada característica se divide en grupos definidos arbitrariamente y comunes a la saga (D-133). La población enlaza a su lugar de Pharos con `place` (D-134).
- **Roles**: entidades con condiciones, entre ellas la zona, que dicen quién puede tenerlos (D-135). Un rol da rasgos comunes a quienes lo comparten, aunque tengan procedencias distintas, y permite al DJ pedir o interpretar rápidamente un personaje de ese tipo. Un individuo puede tener varios roles a la vez. Los roles pueden ser tan específicos como quiera el creador, cada uno con su definición, sus detalles y su agenda (ilustrativo: en lugar de un solo «aristócrata», «familia real», «alta nobleza», «príncipes», «infanzones»). Los roles pueden formar una **jerarquía**: un rol inferior se deriva de uno superior según la regla común de herencia (D-051). Las características y la cultura asociada dicen qué roles encajan y mandan sobre el rol: un rol nunca las cambia (un esclavo no se vuelve aristócrata por encontrar un cofre de oro). Si no encajan, Mythos avisa, sin bloquear (D-135).
- **Criaturas** (individuos o personajes): la entidad principal de Census, la que tiene nivel de detalle (D-029). Toda criatura forma parte siempre de una población: la del lugar donde está (D-134). Las criaturas se crean bajo demanda a partir de la distribución de la población; existen al menos las que ya tienen entrada en Gens. El DJ puede generar todos los individuos de una zona si quiere simular su población entera, pero no es automático.

Niveles de una criatura:
- **1 · Basic**: solo tiene características (edad, profesión…). Las de las criaturas que genera Census salen de las proporciones de la población (D-138); a mano, el DJ puede crear a cualquiera.
- **2 · Behavioral**: el DJ la promociona cuando quiere y le asigna uno o varios roles. El rol puede existir ya o crearlo el DJ en el momento (D-135).
- **3 · Agentive**: la criatura tiene una agenda base efectiva, propia o de su rol (D-032, D-082). Las agendas se crean de forma incremental: cuando un rol recibe una agenda base, los individuos de nivel 2 con ese rol pasan a nivel 3 y pueden entrar en una simulación.

El nivel es siempre de cada criatura, nunca de una zona: que una zona tenga roles o agendas definidos no obliga a que sus habitantes suban de nivel, y el DJ puede mantener un individuo en nivel 1.

La cultura aparece en Census de dos formas: como característica de la población de un lugar, que recoge su distribución estadística (qué proporción de la población es de cada cultura), y, para cada individuo concreto, como relación de pertenencia en Nexus (D-023). Lo mismo vale para la religión (D-050). Afecta a Census: para una cultura dada habrá combinaciones de características posibles y otras no. Los roles no son invariantes (D-027): describen, no prescriben, y no llevan sanción.
**Consecuencias.** Census pasa de «criaturas» a población y criaturas. Las combinaciones permitidas de características se expresan como invariantes de Cultus (D-043).
*Traza (2026-10-13): el nivel de detalle es de cada criatura, no de la zona; los requisitos de promoción son roles (nivel 2) y agendas (nivel 3), que se crean de forma incremental; se elimina la pregeneración automática de todos los individuos de una zona; toda criatura forma parte siempre de una población; los roles pueden ser muy específicos y se menciona la jerarquía de roles como idea en estudio.*
*Traza (2026-10-14): las invariantes pasan a ser de Cultus (D-027).*
*Traza (2026-10-14): los roles se distinguen de las invariantes porque describen y no llevan sanción; las combinaciones permitidas de características se expresan como invariantes (D-043).*
*Traza (2026-10-16): se precisa que la cultura es una característica estadística del registro por lugar y, para cada individuo, una relación de pertenencia en Nexus.*
*Traza (2026-10-16): la religión se trata igual que la cultura (D-050).*
*Traza (2026-10-16): la jerarquía de roles deja de estar en estudio y sigue la regla común de herencia (D-051).*
*Traza (2026-11-08): una criatura es Agentive cuando tiene una agenda base efectiva, propia o de su rol (D-082).*
*Traza (2026-12-27): el registro de características pasa a llamarse población y enlaza a su lugar (D-134); los grupos son comunes a la saga (D-133); la zona es una condición del rol, no hace falta un rol por combinación y basta con tener uno para ser Behavioral (D-135); las proporciones solo limitan a las criaturas que genera Census (D-138).*

### D-032 · Agendas de PNJs en Census; posiciones calculadas
**Contexto.** La ficha de Gens dejaba abierto si las rutinas de PNJs eran de Gens o de Chronicon.
**Decisión.** Las **agendas** (horas, lugares y actividades) son entidades de Census, vinculadas a una criatura, un rol o un lugar, y se crean de forma incremental (D-082). Una criatura de nivel 2 con una agenda base efectiva, propia o de su rol, pasa a nivel 3 (Agentive, D-031). Si coinciden varias agendas, decide la prioridad de cada franja (D-137). Después del MVP (D-140), las criaturas con agenda pueden entrar en un modelo basado en agentes (ABM) que represente la actividad de una zona; no hace falta que estén todos sus habitantes. La posición de un PNJ se **calcula** cuando hace falta (por ejemplo, al saltar a una escena); no es un hecho canónico. Excepción: si tiene una ubicación vigente en Nexus, esta prevalece (D-121). Sin agenda, está en su residencia (D-136). Los eventos de Chronicon afectan a las agendas activando agendas eventuales que compiten con la rutina según su prioridad o la sustituyen (D-082, D-137).
**Consecuencias.** Las rutinas no son de Gens ni de Chronicon. El efecto de los eventos sobre las agendas y la reubicación de los individuos al cambiar de agenda los fija D-082. Las horas de las agendas se expresan en vectums (D-060). Los agentes usan el enrutador de Pharos. La posición de los PJ sí es canónica y vive en Nexus (D-112).
*Traza (2026-10-13): las agendas se definen por rol y de forma incremental; la simulación incluye solo a las criaturas con agenda.*
*Traza (2026-10-19): los eventos declaran su efecto sobre las agendas (D-062); el tiempo de las agendas se expresa en vectums (D-060).*
*Traza (2026-11-08): las agendas son entidades vinculadas a individuo, rol, lugar o personaje de Gens; los eventos activan agendas eventuales; la reubicación la fija D-082.*
*Traza (2026-12-19): posición de los PJ en Nexus (D-112).*
*Traza (2026-12-23): la ubicación que fija el DJ a un PNJ prevalece sobre la posición calculada (D-121).*
*Traza (2026-12-27): el titular de una agenda es la entrada de Census, no la de Gens; la combinación la decide la prioridad de cada franja (D-137); sin agenda, la criatura está en su residencia (D-136); la simulación con agentes queda para después del MVP (D-140).*

### D-033 · Vigil no es una especialización de Nexus
**Contexto.** D-015 hacía de Vigil una especialización de Nexus.
**Decisión.** Vigil no es una especialización de Nexus. Sustituye a D-015.
**Consecuencias.** Se mantiene como módulo de la capa abstracta (quién sabe qué). Su modelo y su relación con Nexus y con Chronicon los fija D-052.
*Traza (2026-10-16): el modelo de Vigil, antes por definir, lo fija D-052.*

### D-034 · Niveles de detalle de Inventarium
**Contexto.** D-029 dejó por definir el eje propio de Inventarium. La mayoría de los objetos se enriquecen bien con etiquetas, pero hay dos casos que no: los objetos en cantidad y los objetos con estados.
**Decisión.**
- **1 · Inventory**: el objeto es solo una línea de un inventario (nombre y, si hace falta, cantidad), sin identidad propia, en la sección **Items** del inventario (D-089). Ejemplos ilustrativos de inventarios: el equipo de un personaje, la mercancía de una tienda, lo que hay en una habitación, los libros de una biblioteca. El inventario sí es una entidad de Inventarium; su dueño o poseedor consta en la relación `ownership` de Nexus (D-161), y dónde o con quién está, en su relación `location` (D-121).
- **2 · Singular**: el objeto tiene `id` (D-017) y puede tener descripción, etiquetas y relaciones propias. Singularizar un objeto lo decide siempre el DJ.
- **3 · Interactive**: el objeto tiene estados, transiciones, condiciones y efectos. Todo lo que tiene estados es un objeto de Inventarium de nivel 3, incluidas puertas, cierres y mecanismos. Ejemplos ilustrativos: un cofre o una caja fuerte que se abre con llave o combinación; un mecanismo de puzle; una varita que da un poder u otro según las palabras pronunciadas.

Reglas:
- Todo objeto está siempre en un único inventario. Los objetos de nivel 1 son líneas del propio inventario. Los de nivel 2 y 3 enlazan desde su nota al inventario en el que están (`inventory`), y el inventario no los lista: su contenido completo se calcula (D-065). Ilustrativo: un arma legendaria clavada en una roca enlaza al inventario de ese lugar.
- No todo lugar de Pharos tiene inventario: crear el inventario del mundo entero no es factible. Cuando el DJ pone el foco en un lugar sin inventario (por ejemplo, cuando los personajes llegan a un sitio nuevo), genera uno si lo considera oportuno, con objetos de nivel 2 y 3 si hacen falta (una puerta cerrada, una llave).
- Cuando un objeto cambia de manos, siempre cambia de inventario; la propiedad no cambia por ello (D-161). Una línea de nivel 1 se da de baja en un inventario y de alta en otro. Un objeto de nivel 2 o 3 cambia el enlace a su inventario. Además, el DJ puede singularizarlo: la línea de nivel 1 se da de baja y nace la nota del objeto, que enlaza al mismo inventario, en el mismo evento.
- Los cambios tienen historial con referencia al evento de Chronicon que los causó (D-030). El historial está donde está el dato: las altas y bajas de líneas de nivel 1, en el inventario; los cambios de inventario de un objeto de nivel 2 o 3, en el objeto. Qué ha entrado o salido de un inventario se calcula combinando ambos.
- Nivel 3: el estado actual es la etiqueta dinámica reservada `state` (D-030), y sus estados van en la sección States (D-120). La máquina de estados es una regla del mundo, no una regla mecánica (D-024): Inventarium la guarda. Sus condiciones usan el lenguaje común; las tiradas no son condiciones, y una llave cuenta si se lleva encima, no por de quién es (D-123).
- Un objeto puede subir de nivel durante el juego por un evento (D-029).

**Consecuencias.** El mobiliario (D-020) es de nivel 1 mientras sea una lista sin descripción; con descripción pasa a nivel 2, y con estados, a nivel 3. El enrutador de Pharos depende del estado de las puertas y cierres de Inventarium en sus conexiones (D-028). Los efectos de las transiciones sobre otros módulos (una criatura que aparece, un objeto que queda a la vista) los aplica Mythos (D-123).
*Traza (2026-10-20): los objetos de nivel 2 y 3 enlazan a su inventario en lugar de aparecer como línea en él; el historial de sus cambios de inventario pasa al objeto (D-065).*
*Traza (2026-11-08): las condiciones y los efectos de las máquinas de estados usan el lenguaje común de D-083.*
*Traza (2026-11-09): el enlace al inventario va en `inventory` y las líneas de nivel 1, en la sección Items (D-089).*
*Traza (2026-12-23): se fijan el formato de los estados y la etiqueta `state` (D-120), y la ubicación de inventarios y objetos (D-121).*
*Traza (2026-12-24): las tiradas y la posesión en Nexus dejan de ser condiciones de una transición; sus efectos los aplica Mythos (D-123).*
*Traza (2026-12-31): dueño y poseedor del inventario en `ownership`; cambiar de inventario no cambia la propiedad (D-161).*
*Traza (2026-12-31): la posesión deja de ser un mecanismo propio de las condiciones, no una consulta prohibida; las de D-161 se pueden usar (D-123).*

### D-035 · Eje de Gens: Recognized, Distinguished, Immortal
**Contexto.** D-029 dejó por definir el eje propio de Gens. Como servicio del modelo de negocio (visión, «Personajes inmortalizados»), se quiere dar perdurabilidad y propiedad a los personajes más allá de la campaña y de la cuenta del DJ.
**Decisión.**
- **1 · Recognized**: el personaje recibe un nombre. Los PJs y los PNJs de Census que reciben el foco (D-025, D-026) tienen nombre en Gens y se hace seguimiento de su historia: son susceptibles de recibir insignias.
- **2 · Distinguished**: el personaje recibe insignias por su historia y sus logros (D-036). Las de la familia Arc no cuentan (D-129).
- **3 · Immortal**: el personaje y sus insignias se llevan a blockchain. El personaje es el NFT principal y sus insignias, *soulbound tokens* (SBT, intransferibles) vinculados a él. Es un servicio opcional y bajo demanda, posterior al lanzamiento de Mythos Premium y fuera de su mensaje principal (D-002). Se puede inmortalizar un PJ, ligado a su jugador, o un PNJ, a iniciativa del DJ.
- El nivel 3 es una excepción a D-029: no mide detalle, sino perdurabilidad y propiedad. Sí respeta que no se pueden saltar niveles: para inmortalizar un personaje, este tiene que haber pasado antes por los niveles 1 y 2 de Gens.
- A la cadena se llevan **hechos e insignias** (D-036).
- Pharos no se lleva a la cadena. Lo que perdura es el relato: los lugares existen porque los personajes hablaron de ellos y contaron historias sobre ellos.
- Como las insignias registran momentos de la historia del personaje, ninguna queda invalidada por cambios posteriores en la bóveda (D-018).
- Como todo lo relativo a blockchain, queda fuera del MVP (D-008).
**Consecuencias.** Toda entrada de Gens empieza en nivel Recognized. Queda abierto qué hechos se llevan a la cadena. Los personajes inmortalizados quedan vinculados a su saga: forman su **salón de la fama**, que les da prestigio, sin participación en derechos.
*Traza (2026-10-14): también se pueden inmortalizar PNJs; el personaje es el NFT principal y sus insignias, SBT vinculados a él; la definición de insignia pasa a D-036.*
*Traza (2026-10-14): se recogen los niveles 1 y 2, Recognized y Distinguished.*
*Traza (2026-10-17): se resuelve cómo conviven los personajes inmortalizados con las sagas: vinculados a ellas, salón de la fama y participación en sus derechos (D-057). Desaparece la referencia al marketplace (D-002).*
*Traza (2026-12-25): las insignias de la familia Arc no elevan el nivel (D-129).*
*Traza (2027-01-01): servicio opcional y posterior; el salón de la fama da prestigio, no derechos (D-002, D-169).*

### D-036 · Insignias
**Contexto.** D-035 dejó la insignia por definir.
**Decisión.**
- Los personajes se construyen a base de **experiencias, descritas en insignias**. Muestran lo que no es estadística ni texto de trasfondo: el recorrido vital del personaje (batallas, lugares visitados, relaciones con otros personajes) y, en general, cualquier momento que el jugador decida registrar, también negativo (ilustrativo: «Perdió la mano»).
- Las insignias de un personaje, en una línea de tiempo, cuentan su historia: para saber quién fue no hay que revisar las sesiones grabadas.
- Registra un **momento** de la historia del personaje, no un estado vigente. Ejemplo ilustrativo: «Nombrado capitán», no «Es capitán»; perder el rango sería otra insignia, que no anula la anterior.
- Tres familias: **Prowess** (de logro: la solidez interior del personaje), **Standing** (de rango: su posición en la sociedad en la que vive) y **Arc** (el principio y el final de cada etapa, D-129). En el MVP, los tipos los fija Openlore. Los de Prowess y Standing:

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

- **Consumo**: una insignia de nivel superior consume las de nivel inferior que indica la tabla. Cada insignia se consume **una sola vez**. La consumida no cambia ni desaparece.
- **Fin de partida**: al terminar una partida corta o un capítulo de campaña, los jugadores reciben una Achievement. Merit y Champion no se reciben por terminar una partida ni una campaña: hay que ganarlas como indica la tabla.
- **Recursos**: en Venture, Cause y Partnership, el DJ decide cuánto se arriesga y si hay tirada. Si falla, los recursos se pierden y no hay insignia.
- **Work** registra un trabajo; el pago lo decide el DJ aparte.
- **Flexibles, siempre bajo la dirección del DJ**: todas las concesiones las ofrece él, y las reglas son para él, no automatismos del sistema. Mythos avisa si no se cumplen, sin bloquear.
- «A discreción» significa siempre negociación entre jugador y DJ: el jugador propone y el DJ concede, como en cualquier mesa de rol.
- Partnership y Leadership dependen de relaciones de Nexus (un vínculo, un liderazgo). La insignia es el registro histórico del momento en que nació ese lazo, aunque luego se rompa: un personaje puede tener varias Partnership (ilustrativo: cinco matrimonios).
- No hay catálogo de insignias concretas: se crean ad hoc a partir de los tipos. El DJ las pone a disposición de los jugadores al inicio o al final de la partida.
- Son **opcionales**: hay jugadores que querrán usarlas y otros que no.
- Viven en **Gens**. Las pueden tener PJs y PNJs.
- Son ligeras, lo que permite acuñarlas como SBT vinculados al NFT principal del personaje en el nivel Immortal (D-035).
- **Fuera del MVP**: los tipos creados por el DJ, las insignias para personajes niños y las de estado, con el nombre reservado **Scars**. Una herida vigente es una etiqueta (D-030), y su penalización, un dato de Codex.
**Consecuencias.** El estado vigente que refleja una insignia vive donde corresponde (ilustrativo: un vínculo o un liderazgo como relación de Nexus; los recursos invertidos, en Inventarium o Codex); la insignia no es fuente de verdad (D-004). En la cadena, una insignia consumida tampoco cambia (D-035). La línea de tiempo se ordena en vectums (D-060). Las pruebas secretas de Achievement son información restringida de Vigil (D-052). El formato de la nota lo fija D-125 y la concesión en el MVP, D-126. El detalle de cada tipo está en la ficha de Gens.
*Traza (2026-10-14): se suprimen las insignias de estado.*
*Traza (2026-10-14): se definen el nivel (★ a ★★★), las jerarquías Prowess y Standing, el consumo y que las concesiones las ofrece siempre el DJ; «a discreción» significa que el jugador propone y el DJ concede.*
*Traza (2026-10-16): las pruebas secretas de Achievement son información restringida de Vigil (D-052).*
*Traza (2026-10-19): la línea de tiempo usa el modelo de tiempo de D-060.*
*Traza (2026-12-24): Standing incorpora Work, Talent, Speciality, Venture, Mastery y Business; cada insignia se consume una sola vez; Merit y Champion dejan de recibirse al terminar una campaña; Scars queda como nombre reservado, fuera del MVP; la insignia puede enlazar otras entidades y su formato lo fija D-125.*
*Traza (2026-12-25): se añade la familia Arc (D-129).*

### D-037 · Juego individual entre sesiones
**Contexto.** Hay jugadores para los que el rol es un pasatiempo de mesa y otros que lo usan para crear historias fantásticas (visión, «Para quién»). Estos últimos necesitan seguir desarrollando a sus personajes sin esperar a la siguiente reunión.
**Decisión.**
- Entre sesiones, un jugador puede seguir desarrollando su personaje de forma individual con una **aplicación de jugador** (Epos, D-044) conectada a Mythos, cuya IA interactúa con el mundo declarativo (D-066), siempre bajo la supervisión del DJ.
- El DJ puede dejar planteados **retos opcionales** (misiones secundarias, subtramas) que los jugadores aceptan o ignoran. Pueden contribuir a la trama principal o ser completamente individuales. Ejemplo ilustrativo: al llegar a un castillo, un personaje visita las caballerizas y otro el mercado intramuros.
- Solo es viable donde el DJ ha creado el escenario con suficiente nivel de detalle (D-029).
- Los jugadores no tienen los archivos de la saga: todo está en Mythos (D-044). Todo cambio de estado que surja del juego individual es una **propuesta**, como una PR en un repositorio: solo pasa a ser canónico cuando el DJ la acepta y comprueba que no choca con lo que hayan hecho otros jugadores (D-018).
- Los retos tienen como resultado insignias (D-036).
- La aplicación de jugador es independiente de Mythos (D-006). Podrá integrarse en Mythos para que el DJ juegue su propia aventura y la depure, pero no es prioritario.
**Consecuencias.** Mythos necesita una herramienta para revisar y aceptar propuestas. Los secretos del DJ quedan protegidos porque no salen de Mythos (D-044). El juego individual se hace conectado al servidor de Mythos, que el DJ deja encendido (D-045). Por ahora no hay bloqueos: los conflictos entre propuestas se detectan al fusionar y los resuelve el DJ (D-087).
*Traza (2026-10-15): el cifrado ligero y Git como mecanismo de propuestas, que eran propuestas, se sustituyen por lo decidido en D-044.*
*Traza (2026-10-28): los jugadores dejan de tener los archivos de la saga y Epos deja de guardar la información de la campaña: todo está en Mythos, que aporta la IA (D-044, D-066).*
*Traza (2026-11-08): sin sistema de bloqueos por ahora: los conflictos se resuelven al fusionar (D-087).*
*Traza (2026-12-06): fuera del MVP, como Epos (D-101).*

### D-038 · Legacy y herencia
**Contexto.** La insignia Legacy (D-036) contempla que un PNJ herede al personaje cuando muere. Las insignias no se invalidan ni se transfieren (D-035, D-036).
**Decisión.**
- Cuando un personaje muere, sus insignias se conservan como registro de su historia. Lo que cierra la etapa es su Epilogue, no la muerte (D-129).
- Obtener Legacy significa disponer de un PNJ heredero (ilustrativo: un hijo del matrimonio del personaje u otro PNJ unido a él por un vínculo Partnership). Consta como una relación narrativa de Nexus (D-130).
- El heredero no recibe las insignias del fallecido: recibe **insignias nuevas** que recogen la herencia. Ningún token se mueve.
- Las posesiones heredadas siguen las reglas de Inventarium y Nexus (cambio de inventario, D-034).
- Todo queda a discreción del DJ: qué insignias nuevas recibe el heredero y qué posesiones hereda.
**Consecuencias.** La herencia es compatible con los *soulbound tokens*. El heredero, si no lo era ya, pasa a tener entrada en Gens.
*Traza (2026-12-25): la etapa la cierra Epilogue y no la muerte (D-129); el heredero consta en Nexus (D-130).*

### D-039 · Modelo de relación de Nexus: participantes, posiciones y organizaciones
**Contexto.** D-014 definía extremos dirigidos o mutuos y dejaba abiertas las relaciones con más de dos extremos y los grupos.
**Decisión.**
- Una relación tiene una lista de **participantes**, cada uno con su **posición**. En la nota, el frontmatter enlaza a los participantes (`participants`) y la sección **Participants** del cuerpo recoge la posición de cada uno (D-053, D-089). En una relación dirigida, las posiciones son distintas (ilustrativo: `lord` / `vassal`); en una mutua, todos tienen la misma (`spouse` / `spouse`). Cada participante puede leer la relación desde su posición.
- Las relaciones pueden ser **n-arias**. Una **organización** es una relación n-aria, desde un grupo pequeño (ser hermanos) hasta uno grande (un gremio, un reino).
- Una relación vigente (`lifecycle: ongoing`, D-040) tiene **al menos un participante**. Una relación de un solo participante es válida (ilustrativo: un conflicto contra uno mismo, D-061, o una relación de hermanos en la que solo queda uno tras una baja). Una relación preparada (`latent`) o terminada (`ended`) puede no tener participantes (ilustrativo: una organización del guion todavía sin miembros, o un gremio que los ha perdido a todos).
- Una relación puede ser **participante de otra relación**. Así se relacionan las organizaciones entre sí (ilustrativo: dos gremios rivales). No se restringen los ciclos.
- **Altas y bajas.** Hay un proceso sencillo para dar de alta y de baja a los participantes. Cada alta o baja queda en el historial con referencia al evento de Chronicon que la causó (D-062). La lista de participantes muestra a los actuales.
- Solo pueden participar en una relación las entidades con `id` (D-017).
- Las relaciones **no tienen nivel de detalle**. Llevan etiquetas (D-030), y el nivel de una etiqueta es independiente del nivel de detalle de cualquier entidad.
- Si una relación no es simétrica (ilustrativo: A ama a B y B solo lo tolera), se modela con una o dos relaciones dirigidas.
- Hay dos clases de relación (`kind`): **estructurales** (`structural`), las que crea el propio sistema (Census↔Gens, D-025; propiedad y posesión de inventarios y objetos, `ownership`, D-161; criatura↔residencia, D-136), y **narrativas** (`narrative`). Las estructurales pueden no tener descripción y se pueden filtrar en las consultas y en el grafo.
- Existen **relaciones secretas**, a las que los jugadores no tienen acceso.
**Consecuencias.** Quedan resueltos el nombre del campo para las relaciones mutuas y las relaciones con más de dos extremos. El historial de una relación recoge también las altas y bajas de participantes (D-014). Qué es secreto y quién lo conoce lo modela Vigil (D-052); la protección técnica consiste en que lo secreto no sale de Mythos (D-044).
*Traza (2026-10-16): el modelo de los secretos pasa a Vigil (D-052).*
*Traza (2026-10-16): las posiciones de los participantes van en el cuerpo de la nota (D-053).*
*Traza (2026-10-28): la protección de lo secreto deja de ser criptográfica: no sale de Mythos (D-044).*
*Traza (2026-11-09): toda alta o baja referencia su evento (D-062); la clase de relación va en `kind` y las posiciones, en la sección Participants (D-089).*
*Traza (2026-11-28): mínimo de un participante solo en las relaciones vigentes; se admiten las relaciones de un solo participante (D-061).*
*Traza (2026-12-27): el lugar de una población deja de ser una relación (D-134); el ejemplo pasa a ser la residencia (D-136).*
*Traza (2026-12-30): las estadísticas de Codex dejan de ser una relación estructural (D-154).*
*Traza (2026-12-31): la relación inventario↔dueño es `ownership` (D-161).*

### D-040 · Funcionamiento de Nexus
**Decisión.**
- **Vigencia.** Una relación no se borra al terminar: se cierra. Su ciclo de vida es la etiqueta dinámica reservada **`lifecycle`**: `latent` (preparada en el guion, todavía sin vigencia), `ongoing` (vigente) y `ended` (terminada). Su historial recoge cuándo y por qué se abrió y terminó. Solo las relaciones `ongoing` cuentan como vigentes.
- **Plantillas de tipo opcionales** (`nexus/types/`): notas reutilizables con las posiciones (`positions`), los sinónimos (en `aliases`) y las etiquetas sugeridas (`suggested_labels`) de un tipo. El tipo sigue siendo libre (D-014) y nadie está obligado a usar una plantilla. Una herramienta sugiere los tipos ya usados antes de crear uno nuevo.
- **Una nota por relación** en `nexus/relations/` (D-089), con los participantes enlazados en el frontmatter para que funcione el grafo de Obsidian. El historial va en el cuerpo de la nota y solo se añade (D-053).
- **Relaciones derivadas** (ilustrativo: primos a partir de dos relaciones de parentesco): se calculan en la consulta. No se guardan y no son hechos canónicos, igual que las posiciones de D-032. Sus reglas las fija D-092.
- **Herramientas de grafo**, además de las de creación y edición: `get_relations(entity, at?)`, `path_between(a, b)` y `neighborhood(entity, depth)`. El catálogo completo lo fija D-091.
- **Avisos narrativos** (ilustrativo: PNJs aislados, tensiones sin eventos, ocasiones para ofrecer insignias Partnership o Leadership, D-036): Nexus aporta las consultas y Mythos presenta los avisos al DJ.
**Consecuencias.** Con notas pequeñas y un historial que solo crece, se simplifica la fusión de propuestas (D-037). `get_relations` recibe con `at` un momento en vectums (D-060).
*Traza (2026-10-16): enlaces en el frontmatter e historial en el cuerpo de la nota (D-053).*
*Traza (2026-10-19): la consulta temporal de relaciones usa el modelo de tiempo de D-060.*
*Traza (2026-11-09): se fijan los nombres de los campos de la plantilla (D-089).*
*Traza (2026-11-28): la vigencia pasa a ser la etiqueta `lifecycle` (`latent`, `ongoing`, `ended`), porque D-089 no admite valores booleanos y las relaciones del guion necesitan un estado previo; la consulta temporal de relaciones se integra en `get_relations` con `at` (D-091).*
*Traza (2026-11-28): las reglas de las relaciones derivadas las fija D-092.*
*Traza (2026-11-28): las notas de relación van en `nexus/relations/` (D-089).*

### D-041 · Entidades de Cultus y estructura propia de la cultura
**Contexto.** D-023 dejó sin definir los tipos de entidad de Cultus. Según D-014, toda relación entre entidades vive en Nexus.
**Decisión.**
- Cultus tiene cinco tipos de entidad: **cultura** (la entidad principal), **idioma**, **religión**, **invariante** y **rasgo** (D-046), cada una con su carpeta: `cultus/cultures/`, `cultus/languages/`, `cultus/religions/`, `cultus/invariants/` y `cultus/traits/`.
- Las referencias que *definen* una cultura son **estructura propia de Cultus**, no relaciones de Nexus: sus idiomas con su función, sus religiones con su reconocimiento (`recognition`), su cultura madre, las invariantes que adopta y sus rasgos. Es una excepción a D-014, como la de D-028.
- La pertenencia de una entidad a una cultura sigue siendo una relación de Nexus (D-023).
- Una cultura puede derivarse de otra indicando su cultura madre en `parent`, según la regla común de herencia (D-051).
**Consecuencias.** Estos campos no tienen historial: las culturas no cambian durante el juego (D-047).
*Traza (2026-10-15): se añade el rasgo como quinto tipo de entidad (D-046).*
*Traza (2026-10-15): se cierra la pregunta sobre cómo cambia una cultura con el tiempo: no cambia (D-047).*
*Traza (2026-10-16): la herencia de las subculturas sigue la regla común de D-051.*
*Traza (2026-11-16): el estatus de cada religión se llama reconocimiento (`recognition`), como en D-042.*

### D-042 · Campos de la cultura
**Decisión.**
- Campos del MVP: `id` y nombre real (título y `aliases`, D-053), `endonym` (cómo se llama a sí misma), `exonyms`, `parent`, `languages` (cada idioma con su función, `function`: `primary`, `trade`…; el idioma litúrgico es de la religión, D-050), `religions` (cada religión con su reconocimiento, `recognition`: `official`, `majority`, `tolerated`, `persecuted`), `kinship` (matrimonio, descendencia, residencia tras el matrimonio y herencia), `stratification` (estamentos, castas o sociedad igualitaria, y movilidad social) e `invariants` (D-043).
- Campos opcionales: roles de género (`gender_roles`), ritos de paso (`rites_of_passage`), valores (`values`), tabúes (`taboos`), estética (`aesthetics`), y calendario y festividades (`calendar`).
- El gobierno no es de Cultus: un reino es una organización de Nexus (D-039). Por ahora, su forma de gobierno se indica con etiquetas de esa organización (D-030).
- Los campos descriptivos toman sus valores del catálogo de rasgos de la saga (D-046).
- En la nota, el frontmatter enlaza los idiomas, las religiones y las invariantes; la función de cada idioma, el reconocimiento de cada religión y los parámetros de cada invariante adoptada van en las secciones **Languages**, **Religions** e **Invariants** del cuerpo (D-053, D-089).
**Consecuencias.** La estructura del nombre completo (`naming`) es del idioma, no de la cultura (D-049). `stratification` alimenta los roles de Census (D-031). El modo de subsistencia no es de Cultus (D-047). El calendario y las festividades de una cultura son rasgos descriptivos (D-046); no hay calendario calculable (D-060).
*Traza (2026-10-15): la forma de gobierno de una organización se indica, por ahora, con etiquetas (D-030).*
*Traza (2026-10-15): los campos descriptivos toman sus valores del catálogo de rasgos (D-046).*
*Traza (2026-10-15): se elimina el campo `law`, porque Cultus no modela sistemas jurídicos y la sanción se indica al adoptar cada invariante (D-043, D-047); el modo de subsistencia queda fuera de Cultus (D-047).*
*Traza (2026-10-16): el idioma litúrgico pasa a la religión (D-050); se quita la función `liturgical`.*
*Traza (2026-10-16): `naming` pasa al idioma (D-049).*
*Traza (2026-10-19): el calendario de una cultura es una vista sobre el tiempo en vectums (D-060).*
*Traza (2026-11-08): el calendario de una cultura es un rasgo descriptivo; no hay calendario calculable (D-060).*
*Traza (2026-11-09): se fijan los nombres de los campos según el diccionario; el nombre real es el título y va en `aliases`; valores y tabúes pasan a ser dos campos; idiomas, religiones e invariantes se reparten entre frontmatter y cuerpo (D-089).*

### D-043 · Modelo de las invariantes
**Contexto.** D-027 dejó abierto cómo se expresan, se comprueban y se aplican las invariantes.
**Decisión.**
- La **norma** es una entidad reutilizable con un enunciado (`statement`, la descripción de su nota) y lo que restringe (`constrains`, en la sección **Constrains** del cuerpo; ilustrativo: como máximo un participante vigente en posición `spouse` en relaciones de tipo `marriage`).
- Cada cultura la **adopta** con sus propios parámetros, en la sección **Invariants** del cuerpo de su nota (D-089):
  - `source`: costumbre (`custom`), ley (`law`) o religión (`religion`). Si es religión, la columna opcional **`religion`** enlaza la religión concreta (D-050): la norma solo se aplica a los miembros de la cultura que también pertenecen a esa religión (relación de Nexus). Si se omite, la norma religiosa se aplica a todos los miembros.
  - `prevalence`: probabilidad de que un individuo generado transgreda la norma, en una escala cerrada: `unheard_of` (0: Census nunca genera transgresores, solo los crea el DJ), `exceptional` (1 de cada 1000), `rare` (1 de cada 100), `uncommon` (1 de cada 20) y `common` (1 de cada 5). Las probabilidades son fijas y comunes a todas las sagas. La actitud ante la transgresión no es una frecuencia: la expresan `severity` y `visibility`.
  - `visibility`: abierta (`open`), discreta (`discreet`) o secreta (`secret`).
  - `severity`: gravedad de la sanción si se descubre la transgresión, en una escala cerrada: `none`, `mild` (reproche, multa, penitencia), `serious` (exclusión, cárcel, expulsión) y `severe` (castigo extremo). El tipo de sanción se deduce de `source` (social, legal o religiosa); el castigo concreto lo narra el DJ.
  - `exemptions`: excepciones por rol, como lista de enlaces a roles separados por comas en la celda.
- Una **excepción legítima** (`exemptions`; ilustrativo: la familia real puede ser polígama) no es una **transgresión**.
- La invariante actúa en tres momentos:
  1. Al generar individuos en Census, se cumple salvo con la frecuencia que marque `prevalence`. Si sale una transgresión, la propuesta incluye o señala también sus consecuencias (ilustrativo: una relación secreta, D-039), y Mythos las escribe cuando el DJ la acepta (D-138).
  2. Al editar, `check_invariants` avisa al DJ y nunca bloquea (D-004).
  3. En la narración, Mythos presenta las transgresiones como avisos narrativos (D-040).
- Las combinaciones de características no posibles en una cultura (D-031) también se expresan como invariantes.
- Cultus da por defecto la frecuencia de transgresión (`prevalence`); Census puede cambiarla para un lugar concreto, en la sección **Invariants** de la población del lugar (`culture` · `invariant` · `prevalence`). Solo se cambia `prevalence`. El cambio vale para el lugar y los que contiene (D-028), salvo que alguno tenga el suyo. Es distinto de derivar una cultura (D-051): derivar dice que una gente es distinta; el cambio local, que en un sitio se comporta distinto (ilustrativo: un puerto de paso donde se relaja la norma para todas las culturas presentes).
- **`constrains`** son condiciones del lenguaje común (D-083), una por línea, que deben cumplirse todas. La referencia de contexto **`member`** representa a cada miembro del ámbito de la norma; el sistema la evalúa para cada uno, con el `id` de su entrada en Census (D-026). Ilustrativo: `nexus.count(member, type: marriage, position: spouse) <= 1`.
- Una línea que el módulo no sabe leer es una nota para el DJ (D-083): se admiten **invariantes solo narrativas**, que dan tono sin comprobarse.
- **Ámbito**: la adopción lleva una columna opcional **`applies_to`** con los roles o grupos de características a los que se limita la norma. Si se omite, la norma se aplica a todos los miembros de la cultura. Es una lista separada por comas en la celda: los roles, como enlaces; los grupos, como `característica: grupo` (ilustrativo: `sex: female`). Basta con cumplir uno de los elementos; un ámbito más complejo se escribe en `constrains`.
- A un individuo sin roles (nivel Basic) no le alcanzan `applies_to` ni `exemptions` expresados por rol: queda fuera de las normas limitadas a un rol y no puede acogerse a una excepción por rol. Sí le alcanzan los expresados por grupos de características.
- **Generación**: Census sortea primero, con `prevalence`, si el individuo transgrede la norma y después busca uno que la cumpla o la incumpla (D-138). El sorteo solo se aplica a los individuos que genera Census: una entrada creada a mano (ilustrativo: la de un PJ) solo pasa por `check_invariants`, que avisa sin bloquear.
- En una relación entre miembros de culturas distintas, cada uno se comprueba contra las normas de su propia cultura; si chocan, resuelve el DJ (D-047).
- **Transgresiones existentes**: se calculan y no se guardan; no son hechos canónicos (como las relaciones derivadas, D-040, o las posiciones, D-032). El hecho canónico es el dato que incumple la norma. La consulta `transgressions(scope)` de Cultus evalúa las normas sobre los individuos existentes de un ámbito (cultura, lugar o individuo) y devuelve **siempre todas**, con su norma, gravedad y visibilidad. `check_invariants` es la misma evaluación para un individuo al editarlo.
- El DJ puede marcar una transgresión como **conocida** para que deje de aparecer en los avisos narrativos, y volver a marcarla como desconocida. La marca es de la campaña: se guarda en la sección **Acknowledged** de la nota de campaña (D-086) y la gestiona Mythos con `acknowledge_transgression(member, invariant)` y `unacknowledge_transgression(member, invariant)`. Mythos cruza la lista de Cultus con esas marcas; al consultar puede mostrarlas todas, indicando cuáles son conocidas. Una marca cuya transgresión ya no existe la señala la validación.
- Usa dos consultas nuevas, que pasan a los catálogos de sus módulos: `nexus.count(entity, type, position)`, que cuenta las relaciones vigentes (D-040) de ese tipo en las que la entidad participa con esa posición, y `census.characteristic(entity, name)`, el grupo de la entidad en una característica.
**Consecuencias.** Una transgresión secreta genera información restringida en Vigil (D-052) y conecta con Chronicon. Los conflictos entre costumbre y ley, o entre culturas distintas, los resuelve el DJ (D-047).
*Traza (2026-10-15): Census puede cambiar la frecuencia por defecto para un lugar concreto; los conflictos entre costumbre y ley o entre culturas los resuelve el DJ (D-047).*
*Traza (2026-10-16): un `source` religioso puede apuntar a la religión concreta (D-050).*
*Traza (2026-10-16): las transgresiones secretas se registran en Vigil (D-052).*
*Traza (2026-11-09): los valores de `source`, `prevalence` y `visibility` van en inglés; la adopción va en la sección Invariants de la cultura, y lo que restringe, en Constrains (D-089).*
*Traza (2026-11-16): se fija el formato de `constrains` con la referencia `member`, el ámbito `applies_to`, las invariantes solo narrativas, la regla para individuos sin roles, la generación por sorteo solo en lo que genera Census y las consultas `nexus.count` y `census.characteristic`.*
*Traza (2026-11-16): `prevalence` pasa a ser una escala cerrada con probabilidades fijas; se quita `tolerated` y `minority` pasa a `uncommon`.*
*Traza (2026-11-16): `sanction` pasa a `severity`, una escala cerrada; el tipo de sanción se deduce de `source`; se fija el formato de las listas de `applies_to` y `exemptions`.*
*Traza (2026-11-16): la religión concreta de una norma religiosa va en la columna opcional `religion`, que limita la norma a los fieles de esa religión.*
*Traza (2026-11-16): el cambio local de `prevalence` se guarda en el registro de características del lugar y vale también para los lugares contenidos.*
*Traza (2026-11-16): las transgresiones se calculan con `transgressions(scope)`; el DJ puede marcarlas como conocidas en la nota de campaña (D-086).*
*Traza (2026-12-27): el sorteo de `prevalence` se hace antes de generar al individuo, para que se cumpla la frecuencia; Census propone y Mythos escribe las consecuencias (D-138); el registro de características pasa a llamarse población (D-134).*
*Traza (2026-12-31): la escala `severity` es común con el vocabulario neutral de Codex (D-150).*

### D-044 · Epos: aplicación de jugador conectada a Mythos por P2P
**Contexto.** D-037 define una aplicación de jugador independiente de Mythos, pero no dice cómo se juega con ella durante la sesión, cómo llegan las propuestas al DJ ni cómo se protegen los secretos.
**Decisión.**
- La aplicación de jugador se llama **Epos**.
- Epos es una interfaz para interactuar con la **hoja de personaje**, no con el tablero: declarar acciones, con captura de la voz del jugador (D-066, D-074), tirar (D-068), consultar el personaje y sus insignias, y los retos (D-045).
- Durante la sesión, Epos se conecta **en remoto a Mythos por P2P**. La topología es en **estrella**: Mythos es el nodo central y dirige la sesión; los Epos no se conectan entre sí (D-069).
- Por ahora solo hay partida **remota**: Epos no se usa en partidas presenciales.
- El DJ tiene su **panel de control**, con la información oculta, en un monitor, y comparte su **pantalla principal** con los jugadores mediante un software de terceros (ilustrativo: Zoom). Lo que se ve en la pantalla compartida es la vista de jugadores.
- **Los secretos no salen de Mythos.** Epos solo guarda la información de su personaje (hoja mecánica, insignias y cuaderno), para consultarla sin conexión; nada de lo que su PJ no conoce sale de Mythos (D-075). Los secretos sí pueden llegar al proveedor de IA que configura el DJ (D-077).
- Epos solo funciona **conectado** a Mythos. Para jugar entre sesiones, el DJ deja encendido el servidor de Mythos (D-006, D-045). No hay juego offline: sin conexión, el jugador solo puede consultar la información de su personaje (D-075).
- Las **propuestas** del juego entre sesiones llegan a Mythos por P2P. No se descartan otros medios.
- El DJ propone los **retos** desde Mythos y el jugador los acepta en Epos (D-045).
- La tecnología P2P es libp2p, sin servidores externos (D-069).
**Consecuencias.** Mythos necesita una capa de red P2P, gestionar una sesión con varios jugadores conectados y distinguir el panel de control de la pantalla compartida. Mythos no transmite la pantalla: lo hace el software de terceros. Epos sigue siendo independiente de Mythos (D-037), pero actúa como cliente suyo. Git no es el transporte de las propuestas, que viajan por P2P; Mythos sí usa Git como motor interno para guardar las ramas (D-087). Mythos y Epos son aplicaciones, no módulos: sus fichas están en la carpeta `aplicaciones/`.
*Traza (2026-10-15): se añade que Mythos debe estar conectado para comunicarse con Epos y que los retos se proponen en Mythos y se aceptan en Epos. D-045 introduce una excepción a la topología en estrella para los retos colaborativos offline.*
*Traza (2026-10-18): la ficha de Epos pasa a `aplicaciones/epos.md` y la de Mythos, a `aplicaciones/mythos.md`.*
*Traza (2026-10-28): Epos pasa a ser una interfaz de la hoja de personaje y no muestra el tablero; la vista de jugadores se ve en la pantalla que el DJ comparte con software de terceros; Epos deja de guardar la información de la campaña, cifrada o en binario: los secretos no salen de Mythos y no hay juego offline; desaparece la excepción a la topología en estrella de D-045.*
*Traza (2026-11-01): la tecnología P2P es libp2p, sin servidores externos (D-069); Epos captura la voz del jugador (D-074); Epos guarda la información de su personaje para consultarla sin conexión (D-075); los secretos pueden llegar al proveedor de IA del DJ (D-077).*
*Traza (2026-11-08): Git no es el transporte de las propuestas, pero sí el motor interno con el que Mythos guarda las ramas (D-087).*
*Traza (2026-12-06): fuera del MVP (D-101). En el MVP, la vista de jugadores es Foundry VTT, que sustituye a la pantalla compartida, y la voz va por StreamYard (D-103).*

### D-045 · Retos opcionales en Epos
**Contexto.** D-037 introduce los retos opcionales y D-044 define cómo se conectan Mythos y Epos, pero ninguna dice cómo descubre el jugador los retos, cómo los acepta ni cómo se juegan.
**Decisión.**
- Cada jugador tiene en Epos una **lista de retos opcionales**, distinta para cada jugador.
- La lista **depende del lugar** donde está el personaje y se acumula por niveles (ilustrativo: al entrar en una ciudad aparecen los retos de la ciudad; si el personaje entra en su mercado, se suman los del mercado). Además de la ubicación podrán influir otros criterios, como lo que sabe el personaje, su cultura o su nivel; por definir.
- La lista **se actualiza con eventos**: el movimiento de una zona a otra es el primero, pero puede haber otros. La mantiene Mythos, también en el juego desatendido, aunque el movimiento que la provoca sea todavía una propuesta.
- Cada reto tiene una **breve descripción narrativa** con información pública a la que el personaje tiene acceso (ilustrativo: una historia oída en el mercado sobre una desaparición, un rumor sobre la corte, la leyenda de un lago encantado).
- Los retos se **aceptan** estando conectado a Mythos, normalmente durante una sesión de juego. El jugador marca el reto y los demás jugadores lo ven. Varios jugadores pueden aceptar el mismo reto y **colaborar**.
- Un reto se juega con el DJ humano o de forma **desatendida**, con la IA de Mythos como DJ (D-066). En los dos casos, Epos está conectado a Mythos, cuyo servidor el DJ deja encendido (D-006, D-044).
- Un reto colaborativo puede jugarse de forma desatendida: **dos o más Epos conectados a Mythos** con la IA como DJ. Se mantiene la topología en estrella (D-044, D-069).
- Tras un reto jugado de forma desatendida, los cambios de estado son una **propuesta** que el DJ revisa en Mythos, como una *pull request*: el jugador resuelve el reto en su propia rama y el DJ hace *merge* o corrige lo necesario para evitar conflictos (D-037).
- Los retos dan **insignias** (D-036).
- Reparto entre subsistemas: el reto es una subtrama y pertenece a **Chronicon**; su asociación a lugares es una relación y vive en **Nexus** (D-014); los lugares son de **Pharos** (D-028); la información pública de la descripción toca a **Vigil** (D-033).
**Consecuencias.** Mythos necesita herramientas para crear retos, asociarlos a lugares y eventos, y revisar las ramas de los jugadores. Mythos necesita dirigir retos desatendidos con su IA, también en grupo. Epos necesita mostrar la lista y marcar aceptaciones. Vigil tiene un primer caso de uso concreto: qué información pública conoce cada personaje, resuelto con `public_intel` y `what_knows` (D-052).
*Traza (2026-10-16): la información pública de los retos se consulta en Vigil (D-052).*
*Traza (2026-10-28): el juego offline pasa a ser desatendido, siempre conectado a Mythos, que mantiene la lista de retos y aporta la IA; los retos colaborativos se juegan con varios Epos conectados a Mythos y desaparece la excepción a la topología en estrella (D-044).*
*Traza (2026-11-08): los retos son tramas con `kind: challenge` (D-080).*
*Traza (2026-12-06): fuera del MVP (D-101).*

### D-046 · Catálogo de rasgos culturales de la saga
**Contexto.** Los campos descriptivos de una cultura (D-042) eran texto libre: dos culturas vecinas podían describir lo mismo de forma distinta y no había manera de ver qué compartían.
**Decisión.**
- Los campos descriptivos de la cultura toman sus valores de un **catálogo común a toda la saga**: tanto los del MVP (`kinship`, `stratification`) como los opcionales (`gender_roles`, `rites_of_passage`, `values`, `taboos`, `aesthetics`, `calendar`). Quedan fuera los nombres (título y `aliases`, `endonym`, `exonyms`) y las referencias a entidades (`parent`, `languages`, `religions` e `invariants`).
- Cada valor es un **rasgo** con `id` y descripción, guardado en `cultus/traits/<campo>/`. La cultura enlaza sus rasgos, así que el grafo de Obsidian muestra qué culturas comparten cuáles.
- El catálogo es **abierto**, como los tipos de Nexus (D-040): una herramienta sugiere los rasgos que ya existen antes de crear uno nuevo.
- Una cultura derivada hereda los rasgos de su cultura madre y puede añadir, quitar o sustituir rasgos (D-051).
**Consecuencias.** El rasgo es el quinto tipo de entidad de Cultus (D-041). Que varias culturas vecinas compartan rasgos refuerza la coherencia del mundo. Los rasgos no llevan parámetros propios de cada cultura (D-047).
*Traza (2026-10-15): los rasgos no llevan parámetros (D-047); se quita `law` de la lista de campos (D-042).*
*Traza (2026-10-16): la herencia de rasgos sigue la regla común (D-051).*
*Traza (2026-11-09): los campos opcionales reciben su nombre en el diccionario (D-089).*

### D-047 · Cultus se mantiene simple
**Contexto.** Openlore modela partidas de rol, no simulaciones a largo plazo. Varias preguntas abiertas de D-041 a D-046 llevaban a modelar sistemas jurídicos y la evolución de las culturas.
**Decisión.**
- Cultus **no modela sistemas jurídicos**. Si chocan la costumbre de una cultura y la ley de un territorio, o los cónyuges son de culturas distintas, el DJ lo resuelve improvisando.
- Las culturas **no cambian** durante el juego: no tienen historial ni reglas de evolución. Sí se pueden **derivar** (D-051); ilustrativo: al dar detalle a una zona nueva del mapa, se deriva su cultura de otra existente. Derivar no es evolucionar.
- Las culturas **no tienen nivel de detalle** (D-029).
- Los rasgos **no llevan parámetros** propios de cada cultura (D-046).
- El **modo de subsistencia** no es de Cultus.
- Criterio general: si Cultus se complica, se recorta.
**Consecuencias.** Se cierran las preguntas abiertas de D-041, D-042 y D-046, y la de costumbre frente a ley de D-043. Se elimina el campo `law` de la cultura (D-042): la sanción se indica al adoptar cada invariante (D-043).
*Traza (2026-10-16): se distingue derivación (admitida, D-051) de evolución en el tiempo (no admitida).*

### D-048 · Cultus da tonos, no profundidad
**Contexto.** La cultura de los personajes es una ayuda para el DJ. D-047 ya establece que Cultus se mantiene simple.
**Decisión.**
- Las entidades de Cultus no se desarrollan en profundidad. Idiomas, religiones y rasgos aportan **tonos básicos** que se combinan entre sí.
- Cada idioma y cada religión se describe con **pocas variables**.
- A partir de ellas, una **IA crea combinaciones creíbles**: nombres de personajes y de lugares, o texto inventado que suene a ese idioma.
- El DJ que quiera más puede diseñar por su cuenta, más allá de las reglas sencillas de Openlore. Cultus no lo impide, pero tampoco lo modela.
- Lo que genere la IA y quede establecido en juego se registra como hecho canónico (D-004; ilustrativo: el nombre de un PNJ). El texto de ambientación no es canónico salvo que se registre.
- Cultus también propone nombres de lugares a partir de la cultura de la zona, igual que con los PNJ (D-026). El lugar sigue siendo de Pharos. La consulta `place_culture(place)` da la cultura y el idioma de un lugar: la cultura con mayor proporción en la población del lugar o, si no define la característica `culture`, en la del contenedor más cercano que la defina (D-028, D-134); el idioma es el primero `primary` de esa cultura. Si ninguna la define, no devuelve nada. El DJ puede indicar siempre otra cultura o idioma.
**Consecuencias.** Las reglas de idiomas y religiones de D-023 son reglas sencillas. Las variables del idioma y de la religión se fijan en D-049 y D-050.
*Traza (2026-10-16): se fijan las variables del idioma (D-049) y de la religión (D-050).*
*Traza (2026-11-16): se añade `place_culture` para obtener la cultura y el idioma con que se nombra un lugar.*
*Traza (2026-12-27): `place_culture` busca la característica `culture` de la población, con su herencia (D-134).*

### D-049 · Idioma
**Contexto.** D-048 deja el idioma en unas pocas variables que dan tono.
**Decisión.**
- El idioma da un tono sonoro, no una gramática. Sirve para generar nombres de PNJ (D-026), nombres de lugares (D-048) y texto de ambientación.
- Campos:
  - `id` y nombre real (título y `aliases`, D-053).
  - `sonority`: uno o dos adjetivos (ilustrativo: áspero, melódico).
  - `sounds`: sonidos frecuentes.
  - `avoided`: sonidos que evita.
  - `syllables`: forma de las sílabas.
  - `affixes`: prefijos y terminaciones por tipo de nombre y sexo, en la sección **Affixes** del cuerpo: tabla `affix` · `placement` (`prefix`, `suffix`) · `name_kind` (`person`, `place`) · `sex` (opcional: un grupo de la característica `sex` de Census, D-031; vacío vale para todos) · `weight` (opcional, entero, por defecto 1). Puede haber varias filas para el mismo caso: el generador elige entre ellas según su peso. Una fila con el afijo vacío permite nombres sin afijo. Los afijos son tendencias, no reglas: el generador sin IA respeta los pesos; con IA, la tabla es una guía de estilo.
  - `naming`: estructura del nombre completo de una persona (ilustrativo: nombre de pila y patronímico).
  - `inspiration`: opcional, una lengua real de referencia.
  - `lexicon`: palabras establecidas en juego con su significado. Solo se añade. Va en la sección **Lexicon** del cuerpo (`word` · `meaning` · `event`, este último opcional: el evento que la estableció, D-090).
- `generate_names(language, name_kind, sex, religion)` devuelve varias candidatas y el DJ elige. `sex` se toma de la entrada en Census del individuo; si no hay afijos para su grupo, se usan los comunes. La religión aporta elementos al nombre (D-050). El generador tiene en cuenta el `lexicon` del idioma y los nombres ya registrados de las culturas que lo hablan como idioma principal (`primary`): los personajes de Gens que pertenecen a ellas y los lugares de sus zonas. No recibe la cultura: dos culturas que comparten idioma comparten estilo; para diferenciarlas está el dialecto. El nombre elegido se registra en Gens o en Pharos y pasa a ser canónico (D-004).
- `generate_text(language, length)` produce ambientación, que no es canónica salvo que se registre.
- Cuando una palabra recibe significado en juego, se añade al `lexicon`.
- Sin IA, un generador sencillo combina sílabas y afijos a partir de las mismas variables (D-016).
- No modela gramática ni la evolución de la lengua (D-047). Sí admite **dialectos**: un idioma puede derivarse de otro (D-051). El dialecto hereda el `lexicon` de la madre; las palabras establecidas jugando en el dialecto se añaden solo al dialecto.
**Consecuencias.** El `lexicon` es la fuente de coherencia entre nombres generados en momentos distintos. Varias culturas pueden compartir un idioma y, con él, su `naming`.
*Traza (2026-10-16): se añade `naming`, que antes era de la cultura (D-042).*
*Traza (2026-10-16): se admiten dialectos como idiomas derivados (D-051).*
*Traza (2026-11-09): el nombre real es el título y va en `aliases`; los afijos y el léxico van en el cuerpo (D-089).*
*Traza (2026-11-16): la muestra de estilo de `generate_names` son los nombres de las culturas que hablan el idioma como principal; el generador no recibe la cultura.*
*Traza (2026-11-16): se fija el formato de Affixes, con varias filas por caso, peso y fila vacía para nombres sin afijo; el sexo sale de la característica `sex` de Census; el parámetro `gender` pasa a `sex` y `kind` a `name_kind`.*
*Traza (2026-11-16): la tabla Lexicon recibe la columna opcional `event` (D-090).*

### D-050 · Religión
**Contexto.** D-048 deja la religión en unas pocas variables que dan tono.
**Decisión.**
- La religión da un tono de creencia: qué se venera, qué se exalta, qué se condena y cómo se nota en la vida diaria. No es teología. Influye en los nombres, en las invariantes de origen religioso, en los roles de Census (clero y devotos) y en el texto de ambientación.
- Campos:
  - `id` y nombre real (título y `aliases`, D-053).
  - `ethos`: uno o dos adjetivos (ilustrativo: austera, extática).
  - `structure`: `monotheistic`, `polytheistic`, `animistic`, `ancestral`, `godless`…
  - `figures`: pocas figuras principales, cada una con su nombre (generado con el idioma) y su dominio. Van en la sección **Figures** del cuerpo.
  - `exalts` y `condemns`: lo que exalta y lo que condena.
  - `clergy`: si tiene clero, cómo se llama y su papel. Va en la sección **Clergy** del cuerpo.
  - `practices`: dos o tres prácticas visibles.
  - `symbol`: su símbolo principal (útil para descripciones e imágenes, D-019).
  - `liturgical_language`: idioma litúrgico, opcional.
  - `name_elements`: lo que aporta a los nombres y cómo (prefijo, sufijo o segundo nombre: `prefix`, `suffix`, `second_name`). Va en la sección **Name elements** del cuerpo.
- Mecánica:
  - `generate_names` añade los `name_elements` a una parte de los nombres generados (D-049).
  - Una invariante con `source` religioso puede apuntar a la religión (D-043). `condemns` inspira invariantes, pero no las genera.
  - `clergy` sugiere un rol de Census.
  - `generate_text` puede usar el idioma litúrgico y las figuras.
- La religión de un individuo se trata como la cultura: característica estadística de la población de un lugar y, para cada individuo, relación de pertenencia en Nexus (D-031).
- El idioma litúrgico es de la religión, no de la cultura (D-042).
- Las figuras solo dan tono. Si una figura llega a actuar en la historia, es un personaje de Gens enlazado a su religión mediante Nexus.
- No hace teología ni cosmología detallada (D-048). La magia o los poderes divinos con efecto mecánico son de Codex (D-024); las intervenciones divinas como sucesos de la historia, de Chronicon.
**Consecuencias.** Las religiones minoritarias de un lugar se expresan en la distribución de Census, igual que las culturas.
*Traza (2026-11-09): se fijan los nombres de los campos y los valores de `structure` según el diccionario; las figuras, el clero y los elementos de nombre van en el cuerpo (D-089).*
*Traza (2026-12-27): el registro de características pasa a llamarse población (D-134).*

### D-051 · Herencia por derivación
**Contexto.** Las culturas podían derivarse de una cultura madre (D-041), pero la regla de herencia no estaba definida. Los idiomas y las religiones necesitan lo mismo (dialectos, sectas, herejías), y la jerarquía de roles de Census (D-031) plantea las mismas preguntas.
**Decisión.** Una regla común de herencia para culturas, idiomas, religiones y roles de Census:
- Una entidad puede tener un `parent` del mismo tipo (cultura de cultura, idioma de idioma, religión de religión, rol de rol). Solo uno.
- Se hereda todo salvo `id`, el nombre real (título y `aliases`) y `endonym`, que son siempre propios.
- **Campos de un solo valor**: se heredan; si la hija pone otro valor, lo sustituye.
- **Listas de valores simples** (ilustrativo: `sounds`, `avoided`, `practices`): si la hija la define, sustituye la lista entera.
- **Listas de elementos con identidad** (ilustrativo: `invariants`, `figures`, entradas del `lexicon`, `languages`, `religions`): se combinan por clave; la hija puede añadir, quitar o modificar un elemento concreto (ilustrativo: la misma invariante con otra `prevalence`).
- **Quitar**: la nota derivada lleva una sección **Removed** (`field` · `key`). `field` es la propiedad o sección de la que se quita (ilustrativo: `invariants`, `kinship`, `Figures`, `Lexicon`); `key`, el elemento (un enlace, el nombre de una figura, una palabra del léxico). Con `key` vacía se anula el campo entero heredado. Añadir es poner solo lo nuevo; modificar, poner una fila con la misma clave.
- La tabla **Affixes** del idioma es una lista simple: si la hija la define, sustituye la tabla entera.
- **Roles**: la descripción se acumula, primero la del superior y después la del inferior, que manda si se contradicen. Las condiciones y la agenda base propias sustituyen a las heredadas, y Removed solo anula (D-135).
- La cadena puede tener varios niveles y no admite ciclos.
- La **versión efectiva** se calcula y no se guarda: `resolve(id)` devuelve la entidad con todo lo heredado: toma lo de la madre, quita lo que indica Removed, añade lo de la hija y sustituye lo que coincide en la clave. Census, el generador de nombres y Mythos trabajan siempre con ella. Mythos muestra al DJ la versión efectiva y marca qué viene de la madre.
- Derivar es una relación fija, no una evolución en el tiempo (D-047).
**Consecuencias.** La nota de una entidad derivada solo contiene lo que la distingue de su madre. Las palabras establecidas en un dialecto se añaden solo al dialecto (D-049). La jerarquía de roles de Census deja de estar en estudio (D-031).
*Traza (2026-11-09): lo que no se hereda incluye el nombre real, que es el título y va en `aliases` (D-053, D-089).*
*Traza (2026-11-16): se añade la sección Removed para quitar elementos heredados o anular un campo; Affixes se sustituye entera.*
*Traza (2026-12-27): excepción de los roles: su descripción se acumula (D-135).*

### D-052 · Modelo de Vigil: información y quién la conoce
**Contexto.** D-033 dejó abierta la naturaleza de Vigil. Varias decisiones le encargan trabajo: relaciones secretas (D-039), transgresiones secretas (D-043), pruebas secretas de Achievement (D-036) e información pública de los retos (D-045).
**Decisión.**
- Vigil **no guarda hechos canónicos**: guarda **información** (`intel`) tal como se conoce en el mundo, y quién la conoce. Los hechos viven en su módulo: los eventos en Chronicon (programados de antemano o añadidos por el DJ a su conveniencia), las relaciones en Nexus, los lugares en Pharos…
- Campos de una `intel`:
  - `id` (D-017) y `statement`: el enunciado, que es la descripción de la nota (D-089).
  - `about`: opcional, las entidades a las que se refiere. Si no hay entrada en Chronicon ni en otro módulo, el `statement` tiene que bastar.
  - `accuracy`: `accurate`, `partial` o `inaccurate`. Se admite información falsa (rumores equivocados, engaños).
  - `restricted`: la información solo la ven los jugadores cuyo PJ la conoce.
  - `conceals`: opcional, las entidades cuya existencia es secreta (ilustrativo: un pasadizo, una relación secreta). Quedan ocultas en la vista de jugadores salvo para quien conozca una información que las revela. Una información sobre una entidad (`about`) no la oculta (ilustrativo: «X es un espía» no oculta a X). Si `conceals` no está vacío, la información debe estar restringida; la validación avisa (D-053).
  - `public_in`: lugares de Pharos donde es de dominio público; se acumula por la jerarquía de Pharos (D-028).
  - `known_by`: lista en la que solo se añade; cada entrada con `holder`, `how` (`witnessed`, `told`, `rumor`, `document`, `deduced`), `event` (el evento de Chronicon mediante el que se registró) y, si los hay, `by` (quién lo contó) y `via` (un objeto de Inventarium). El momento es el del evento (D-064): no hay campo de tiempo propio.
- **Quién puede conocer**: personajes de Gens y organizaciones de Nexus (D-039). Lo que sabe una organización lo sabe quien es o ha sido miembro desde que la organización lo supo: quien entra después lo hereda y quien sale no lo olvida. Se calcula en la consulta. Una criatura de Census sin entrada en Gens no tiene conocimiento propio: si debe saber algo, el DJ le pone el foco (D-025).
- **Registro**: siempre explícito, también el de los testigos; Vigil no deduce quién estaba presente. Hay tres vías: el DJ, los efectos que declara el autor en el guion (D-063) y las sugerencias de la IA que el DJ acepta (D-075). Es selectivo: solo se registra lo que importa. Cuando un secreto se revela, el DJ registra a los nuevos conocedores (ilustrativo: un jugador revela a sus compañeros un rumor oído en el mercado que conduce a una prueba de Achievement; se registra como `told`).
- **Visibilidad**: todo es visible para los jugadores salvo lo restringido. La vista de jugadores es **por jugador**: ve lo restringido solo si lo conoce su PJ. Se reparte entre la pantalla compartida, que solo muestra lo no restringido, y el cuaderno del personaje en Epos (D-075). Un jugador puede revelar información a sus compañeros dentro de la ficción, en voz alta, y el DJ lo registra. Los mensajes entre jugadores no cuentan como conocimiento de los personajes (D-069).
- El DJ siempre puede recuperar todo lo que sabe un personaje (`what_knows`) e interpretarlo.
- Aplicaciones:
  - Relación secreta (D-039): `intel` restringida que oculta la relación (`conceals`).
  - Secreto de un lugar: los datos son de Pharos; quién los conoce, de Vigil. Si lo secreto es la existencia de un lugar o una conexión, va en `conceals`.
  - Transgresión secreta (D-043): al aceptar el DJ la propuesta de Census, Mythos crea una `intel` restringida, con los implicados en `about` y sin conocedores. Cuando uno de ellos recibe el foco, Mythos ofrece registrarlo (D-138).
  - Prueba secreta de Achievement (D-036): `intel` restringida que nadie conoce hasta que se supera o un personaje la descubre y la revela a otros personajes.
  - Retos (D-045): `public_intel(place)` y `what_knows(pj)`.
  - PNJs narrados por IA: Mythos pasa a la IA lo que sabe el PNJ (D-004).
- Quién conoce qué es **estructura propia de Vigil**, no relaciones de Nexus: excepción a D-014, como D-028 y D-041.
- Sin nivel de detalle (D-029) y sin olvido.
- Herramientas: catálogo en D-088.
**Consecuencias.** Lo restringido no sale de Mythos (D-044). `event` referencia un evento de la crónica de Chronicon (D-059), con su momento en vectums (D-060). Una nota por `intel` en `vigil/`, con historial que solo crece, simplifica la fusión de propuestas (D-037). La nota sigue el formato común (D-053): `known_by` va como lista plana de enlaces en el frontmatter y su detalle, en la sección **Known by** del cuerpo, con las columnas `holder`, `how`, `by`, `via` y `event` (D-089).
*Traza (2026-10-16): el formato de la nota lo fija D-053.*
*Traza (2026-10-19): `event` referencia la crónica (D-059) y usa el modelo de tiempo de D-060.*
*Traza (2026-10-28): la protección de lo restringido deja de ser cifrado en Epos: no sale de Mythos (D-044).*
*Traza (2026-11-01): revelar información a los compañeros es dentro de la ficción, en voz alta; los mensajes entre jugadores no cuentan (D-069).*
*Traza (2026-11-01): la vista por jugador se reparte entre la pantalla compartida y el cuaderno del personaje (D-075).*
*Traza (2026-11-08): `restricted` se limita a la información y se añade `conceals` para las entidades secretas; el momento de cada entrada de `known_by` es el de su evento; lo que sabe una organización lo sabe quien es o ha sido miembro desde que lo supo (antes, solo los miembros actuales); el registro tiene tres vías explícitas (D-063, D-075); las herramientas pasan a D-088.*
*Traza (2026-11-09): los valores de `accuracy` son `accurate`, `partial` e `inaccurate`; el enunciado es la descripción de la nota; columnas de Known by según el diccionario (D-089).*
*Traza (2026-12-06): en el MVP, la vista por jugador se reparte entre Foundry VTT, para lo no restringido, y Telegram, para lo restringido (D-103).*
*Traza (2026-12-27): la `intel` de una transgresión secreta la crea Mythos y no tiene conocedores hasta que un implicado recibe el foco (D-138).*

### D-053 · Formato de nota común: markdown compatible con Obsidian
**Contexto.** D-016 y D-018 hacen de la bóveda Obsidian el almacenamiento canónico, pero no fijan el formato de las notas. Obsidian solo maneja bien propiedades planas: con listas de objetos, el panel de propiedades no las edita bien y los enlaces que contienen no cuentan para el grafo ni los backlinks. Openlore debe facilitar la vida a los DJs, y que una saga sea un repositorio de archivos legible y navegable, en un formato abierto y no cerrado, es una prioridad del proyecto. Obsidian y markdown se consideran el estándar.
**Decisión.**
- Toda entidad de todos los módulos es una **nota `.md` compatible con Obsidian**, con **frontmatter** (propiedades de Obsidian) y **cuerpo** en markdown. No hay archivos de datos aparte.
- **Frontmatter**: solo propiedades planas (texto, número, lista, casilla, enlace). Incluye `id` (D-017) y los enlaces a las entidades referenciadas, como `"[[...]]"`, para que funcionen el grafo y los backlinks.
- **Cuerpo**: lo estructurado (listas de elementos con varios campos) y los historiales, en secciones con encabezados fijos en inglés, como listas o tablas que el módulo sabe leer.
- Los campos que enumeran las decisiones de cada módulo son el **modelo lógico**; la nota los reparte entre frontmatter y cuerpo según esta regla.
- **Nombre de archivo legible**: el nombre de la entidad en minúsculas, en ASCII y con guiones bajos (ilustrativo: un personaje «Orrik de Issardi» → `orrik_de_issardi.md`). Las tildes y diacríticos se quitan; los nombres en otros alfabetos (cirílico, cuneiforme…) se transcriben con una transcripción internacional (ilustrativo: Ж → `zh`). El nombre es único dentro de su carpeta: una saga es una obra de autor, no una base de datos, y se evita repetir nombres.
- **Nombre real**: el nombre de la entidad tal cual, con tildes o en su alfabeto original, es el título de la nota y va en la propiedad `aliases` de Obsidian, para que la búsqueda y las sugerencias de enlaces lo encuentren (ilustrativo: «Orrik de Issardi» en `orrik_de_issardi.md`). Una criatura de Census sin nombre propio lleva uno descriptivo (D-132).
- **Enlaces con ruta**: los módulos escriben siempre los enlaces con la ruta desde la raíz de la bóveda (ilustrativo: `[[cultus/cultures/issardi]]`), así que una región, su cultura y su idioma pueden llamarse igual. El `id` es esa ruta sin extensión y es único en la saga. Si el nombre de la entidad cambia, se renombra el archivo y Obsidian actualiza los enlaces; el `id` del frontmatter se corrige también, y la validación avisa si no coincide con la ruta.
- **Diccionario común de propiedades**: cada propiedad tiene un único tipo en toda la bóveda de la saga, sea cual sea el módulo. Lo fija D-089, con la tabla completa en `06-diccionario.md`.
- No se usan las **claves reservadas** de Obsidian (`tags`, `aliases`, `cssclasses`) para otros fines. Las etiquetas estáticas de Openlore (D-030) van en `labels` (D-089).
- Las **fechas del tiempo de juego** no usan el tipo fecha de Obsidian, que es del calendario real.
- Los módulos **validan** las notas al leerlas y avisan, sin bloquear (D-004). Obsidian no puede impedir que se edite a mano un historial en el que solo se añade: se asume esta limitación (D-018).
- **Excepción**: los paquetes de reglas de Codex son datos en YAML, fuera de la bóveda (D-071). El estado mecánico de una campaña sí son notas en `codex/`.
- **Excepciones en `seminarium/`** (D-110): los códigos de rama y de semilla pueden salir del ASCII en los alfabetos posteriores al latino, y en la zona de preparación de una semilla el `id` es la ruta de destino, no la ruta de la nota.
**Consecuencias.** Se resuelve el formato del `id` de D-017. Conviene configurar la bóveda para que Obsidian cree los enlaces con ruta absoluta y los actualice al renombrar, de modo que lo que el DJ enlace a mano siga la misma convención. Queda por definir el estándar de transcripción de cada alfabeto. La carpeta de adjuntos la fija D-100. La bóveda del DJ tiene todo en texto plano, incluido lo restringido en Vigil, que no sale de Mythos (D-044). El tiempo de juego es un entero en vectums (D-060).
*Traza (2026-10-16): nombres de archivo en ASCII con transcripción de otros alfabetos; enlaces con ruta desde la raíz de la bóveda, y el `id` es esa ruta.*
*Traza (2026-10-16): el nombre real va como título de la nota y en `aliases`; al renombrar se corrige el `id`.*
*Traza (2026-10-19): se resuelve el formato del tiempo de juego: un entero en vectums (D-060).*
*Traza (2026-10-28): lo restringido no llega cifrado a Epos: no sale de Mythos (D-044).*
*Traza (2026-11-01): se añade la excepción de los paquetes de reglas de Codex (D-071).*
*Traza (2026-11-09): el diccionario de propiedades y la clave de las etiquetas los fija D-089.*
*Traza (2026-12-05): la carpeta de adjuntos la fija D-100.*
*Traza (2026-12-06): los actores de Foundry VTT no forman parte de la bóveda: son copias, y su único vínculo es el `id` de la hoja de Codex que guardan en sus datos internos (D-104, D-107).*
*Traza (2026-12-13): excepciones de nombre y de `id` en la carpeta de semillas (D-110).*
*Traza (2026-12-27): nombres descriptivos para las criaturas sin nombre propio (D-132).*

### D-054 · Sagas colaborativas y jerárquicas
**Contexto.** Openlore se centra en la creación de mundos complejos y quiere que sus sagas estén abiertas a la colaboración y a la extensión, para crear riqueza narrativa sin fin.
**Decisión.**
- Toda saga tiene un **creador de la saga**, que define el mundo o los mundos de la saga de forma jerárquica, por zonas (ilustrativo: planetas, continentes, regiones, ciudades), y una **trama central** con ramificaciones que siguen el mismo principio jerárquico.
- El **marco** (tono, temas, sensaciones) no es de la saga sino de cada **campaña**: una misma saga puede acoger una campaña de misterio, otra de terror y otra de ciencia ficción (D-059). Se guarda en la nota de campaña (D-086).
- Otros creadores amplían la saga con **contribuciones** (D-055).
- Las tramas pueden cruzar todo el mapa disponible, sea cual sea el detalle de cada zona.
- Todo el diseño de Openlore se orienta a la colaboración y a la extensión de los mundos.
**Consecuencias.** La autoría de una saga es colectiva y se reconoce citándola, sin reparto de derechos (D-169). Hace falta curar qué forma parte de la saga (D-056).
*Traza (2026-12-05): el marco deja de ser de la saga y pasa a cada campaña (D-086); el creador de la saga define el mundo y la trama central. Antes, el creador definía el marco de la saga.*
*Traza (2027-01-01): la autoría se cita, sin reparto de derechos (D-169).*

### D-055 · Encargo de zona y contribución transversal
**Contexto.** Una zona sin desarrollar puede tener muy poco detalle (ilustrativo: una ciudad que es un punto en el mapa y una descripción). Desarrollar una zona no atañe solo a Pharos: implica también a Cultus, Census, Chronicon, Vigil y otros módulos.
**Decisión.**
- Toda zona tiene unos **parámetros generales**, su **encargo** (nombre provisional), que sirven a la vez al DJ que juega en esa zona con poco detalle y al creador que decide desarrollarla a partir de ellos.
- La **unidad de contribución** es un **paquete transversal** a todos los módulos, normalmente con foco en una zona: el desarrollo jugable de esa zona (lugares, población, culturas, tramas, información…). No es una nota suelta ni el contenido de un solo módulo.
- Contribuir es gratis. Quien contribuye acepta la licencia de la saga (D-169).
- Una contribución desarrolla el encargo de su zona sin contradecirlo.
- La autoría sigue la **derivación** (la contribución deriva del encargo de su zona y de la saga), no la contención espacial de Pharos (D-028).
- Una **zona** es un área de Pharos con encargo, no necesariamente política; el encargo va en la nota del área (D-093).
**Consecuencias.** El encargo corresponde al nivel bajo de detalle de las entidades de la zona en cada módulo (D-029); la contribución lo sube. Quedan abiertos qué campos tiene el encargo, cómo se delimita y empaqueta una contribución dentro de la bóveda de la saga (D-016) y qué ocurre cuando dos creadores quieren desarrollar la misma zona.
*Traza (2026-11-29): una zona es un área de Pharos con encargo; el encargo va en la nota del área (D-093).*
*Traza (2026-12-05): la contribución deriva del encargo y de la saga; el marco ya no es de la saga (D-054).*
*Traza (2027-01-01): contribuir es gratis y se hace bajo la licencia de la saga (D-169).*

### D-056 · Canon y derivados libres
**Contexto.** Abrir las sagas a la colaboración (D-054) no puede comprometer su coherencia ni su calidad.
**Decisión.**
- Cualquiera puede derivar de una saga: es un **derivado libre**.
- El **canon** es una capa de curación sobre los derivados: una contribución pasa a ser canónica cuando la acepta el autor de aquello de lo que deriva, igual que el DJ acepta las propuestas del juego individual (D-037).
- Que algo exista como derivado no lo hace canónico.
**Consecuencias.** El canon es solo curación: no decide derechos (D-169). Queda abierto quién cura el canon en cada nivel de la jerarquía.
*Traza (2027-01-01): entrar en el canon ya no da derechos (D-169).*

### D-057 · Arquitectura de derechos por derivación
*Sustituida por D-169.*
**Decisión original.** Los derechos de una saga se repartían siguiendo el grafo de derivación entre el creador de la saga, los contribuidores y los jugadores con personajes inmortalizados, con un registro en blockchain (candidato: Story Protocol).
*Traza (2026-12-05): el grafo de derivación parte de la saga, no del marco, que es de cada campaña (D-054).*
*Traza (2027-01-01): sustituida por D-169: las sagas llevan una licencia abierta y la autoría se cita, sin reparto de derechos.*

### D-058 · Jugar gratis, contribuir pagando; ingresos por licencia de derechos
*Sustituida por D-002 y D-169.*
**Decisión original.** Descargar y jugar una saga era gratis, contribuir se cobraba como servicio y el negocio principal era licenciar los derechos de las sagas a terceros.
*Traza (2027-01-01): sustituida: el negocio es Mythos Premium (D-002) y contribuir es gratis, bajo la licencia de la saga (D-169).*

### D-059 · Saga y campaña: la campaña es una rama de la saga
**Contexto.** Una saga se descarga y la juegan muchos grupos (D-002), y cada grupo vive su propia historia. Durante una campaña se pone el foco en PNJs de Census, que pasan a Gens; ocurren eventos; nacen tramas y subtramas, e incluso aparecen lugares nuevos en Pharos. Openlore no quiere un juego dirigista: los jugadores eligen cómo es su campaña, sin tirones hacia una secuencia lineal de eventos y lugares.
**Decisión.**
- La **saga** es la rama principal o canónica: su mundo, su estado inicial, sus tramas y su historia previa, sujetos al canon (D-056).
- La **campaña** es la partida de un grupo con su DJ y es una **rama** de la saga, al estilo de Git. En ella se pueden crear o cambiar entidades de cualquier módulo.
- Dos ramas pueden **divergir** tanto como dicten las acciones de los jugadores.
- Chronicon distingue dos registros:
  - el **guion**: lo que puede ocurrir (tramas, escenas y eventos programados). No es canónico.
  - la **crónica**: lo que ha ocurrido. Es canónica y solo se añade.
- Cuando un elemento del guion ocurre, pasa a la crónica, y puede cambiar al ocurrir; si no ocurre, se cancela. Los historiales de los demás módulos solo referencian eventos de la crónica.
- Guion y crónica existen en todas las ramas: la saga guarda en la crónica su historia previa, y una campaña escribe guion nuevo cuando surgen tramas.
- El reloj de juego es de la campaña (D-060).
**Consecuencias.** Precisa D-016: la bóveda de una campaña es una rama de la bóveda de su saga, con la misma estructura de carpetas. Las ramas de los jugadores en el juego individual (D-037, D-045) son ramas de la campaña. Lo que nace en una campaña puede volver a la saga como contribución y entrar en el canon (D-055, D-056). El mecanismo de las ramas lo fija D-087: Mythos las gestiona con Git como motor interno, la campaña puede recibir las novedades de su saga y lo que nace en ella vuelve como contribución.
*Traza (2026-11-08): el mecanismo de las ramas lo fija D-087.*

### D-060 · Modelo de tiempo de juego: el vectum
**Contexto.** Necesitan un modelo de tiempo de juego los historiales de Nexus, las etiquetas dinámicas e Inventarium, las agendas de Census, `known_by` de Vigil, la línea de tiempo de las insignias y los calendarios de Cultus. El tiempo y las horas de un mundo de ficción pueden no coincidir con los reales.
**Decisión.**
- El tiempo de juego es un **número entero**, al estilo del tiempo Unix, agnóstico del calendario de ficción. Hay **un único eje por saga**; el reloj, el «ahora», es de cada campaña (D-059).
- El **0** lo fija el creador de la saga, normalmente en el momento en que empiezan las campañas. Los valores negativos son la historia previa.
- Cada campaña registra su inicio (`start`) en vectums sobre el eje de la saga; por defecto, 0. Todo se guarda en el eje de la saga, así que al ramificar una campaña o devolver contenido a la saga no hay que convertir nada (D-056, D-059). Mythos puede mostrar también los vectums relativos al inicio de la campaña (`t − start`).
- La unidad es el **vectum**. Un día tiene **1000 vectums**, de modo que se ve de un vistazo cuántos días han pasado (ilustrativo: 12 500 es el mediodía del día 12). Momentos de referencia del día:

| Vectum | Momento |
|---|---|
| 0 | Medianoche |
| 250 | Amanecer (~6:00) |
| 333 | Desayuno (~8:00) |
| 500 | Mediodía, almuerzo |
| 750 | Atardecer (~18:00) |
| 792 | Cena (~19:00) |
| 1000 | Medianoche siguiente |

- En los mundos cuyos días duran distinto que los terrestres (fantasía, otros planetas), el día sigue teniendo 1000 vectums: el vectum homogeneiza el paso del tiempo. En una saga con varios planetas se usa un **tiempo universal**: el vectum no depende del día de ningún planeta.
- **Precisión variable**: se puede indicar cualquier precisión, desde un vectum exacto hasta un intervalo o solo el orden respecto a otro evento.
- **Por ahora no hay calendario**: el tiempo se guarda y se muestra en **vectums crudos**. Los calendarios y festividades de las culturas son rasgos descriptivos de Cultus (D-042, D-046).
- Un momento impreciso se escribe como un intervalo (`when_from`, `when_to`), cuyo ancho expresa la precisión, o como un orden relativo (`after`, `before`) (D-064, D-079).
- **Sesiones reales**: cada sesión registra el intervalo de vectums que se jugó en ella.
- El tiempo **salta entre escenas** y el reloj avanza a esos saltos.
**Consecuencias.** Se resuelve el formato del tiempo de juego de D-053: un entero en vectums, no el tipo fecha de Obsidian. El `start`, el «ahora» y las sesiones reales los fija D-086.
*Traza (2026-10-19): en una saga con varios planetas se usa un tiempo universal; se cierra la pregunta de qué día define el vectum.*
*Traza (2026-11-08): un único eje por saga, con el 0 fijado por su creador; cada campaña registra su inicio en vectums y puede mostrar el tiempo relativo a él. Antes, el 0 era el inicio de la primera sesión de cada campaña.*
*Traza (2026-11-08): el `start`, el «ahora» y las sesiones reales se guardan en las notas de campaña y de sesión (D-086).*
*Traza (2026-11-08): por ahora no hay calendario: el tiempo se guarda y se muestra en vectums crudos; se elimina el calendario de referencia de Chronicon; un momento impreciso se escribe con un intervalo o un orden relativo.*

### D-061 · Trama y conflicto
**Contexto.** En el rol tradicional hay un puñado de personajes y una secuencia de eventos sencilla. Openlore enriquece los lugares con culturas y multiplica los personajes, las subtramas, los testigos y los secretos. El DJ es humano y necesita un orquestador que ponga orden en la línea temporal, como un guion para un director de cine: qué viene a continuación, quién y dónde. Una IA que dirija de forma autónoma lo necesita todavía más (D-063).
**Decisión.**
- La **trama** es una entidad de Chronicon. Las tramas son **jerárquicas**: la trama central de la saga (D-054) se ramifica en subtramas. Puede haber tantas en paralelo como se quiera, largas o cortas, cada una con su conflicto. Los retos opcionales (D-045) y los planes de los antagonistas son tramas.
- Ciclo de vida: `latent`, `active`, `resolved` o abortada. Se calcula a partir de sus escenas; solo abortarla es una decisión del DJ que se guarda (D-080).
- **Reparto**: la trama enlaza los personajes, lugares, objetos, relaciones e `intel` implicados. Las entidades siguen en su módulo.
- La trama es un **grafo**: los nodos son escenas, que contienen los eventos (D-062, D-079); las aristas, transiciones con condiciones; las bifurcaciones dependen de las acciones de los personajes. Las fases dan forma al grafo:
  - **Planteamiento**: estado inicial de las entidades del reparto y conflicto que desequilibra el sistema. Son una o varias escenas con `phase: setup`; sus condiciones activan la trama y sus eventos llevan los efectos (ilustrativo: conceder a un personaje la `intel` secreta, preparada de antemano, que causa el desequilibrio; D-080, D-088).
  - **Desarrollo**: la sucesión de escenas y eventos, condicionados por las acciones de los PJs. Aparece el conflicto central y se complican los acontecimientos.
  - **Clímax**: uno o varios nodos marcados como punto de no retorno (`phase`, D-079), uno por rama si hace falta.
  - **Desenlace**: nodos finales, uno por cada final posible, con sus efectos. El conflicto se resuelve y el sistema, en especial los personajes, queda en un nuevo equilibrio.
- El **conflicto** es una **relación de Nexus** entre las partes enfrentadas (D-014, D-039). Su estado son sus etiquetas dinámicas (ilustrativo: `tension`), con su historial (D-030). La trama lo referencia; el desenlace lo cierra (`lifecycle: ended`, D-040) o cambia sus etiquetas.
  - Si la fuerza contraria es una entidad (ilustrativo: un desierto de Pharos, una bestia de Census), es un participante más.
  - Si no lo es (una fuerza sin entidad, como una plaga o el hambre, o un conflicto contra uno mismo, como la culpa o una adicción), el conflicto tiene **un solo participante** (D-039) y la fuerza contraria se describe en su descripción y sus etiquetas. Si más tarde aparece un antagonista con entidad, se da de alta en el mismo conflicto (D-091).
- Las tramas se desarrollan como hilos paralelos a las acciones de los PJs, que pueden influir en ellas.
**Consecuencias.** Los hilos abiertos son las tramas sin resolver. Los avisos narrativos de Nexus sobre tensiones sin eventos (D-040) se aplican a los conflictos.
*Traza (2026-10-20): las aristas del grafo viven en las condiciones de cada nodo y el grafo se calcula (D-065).*
*Traza (2026-11-08): los nodos del grafo son escenas, que contienen los eventos; el clímax se marca con `phase` (D-079).*
*Traza (2026-11-08): el estado de la trama se calcula a partir de sus escenas y solo se guarda que se aborta; el planteamiento son escenas `setup` y ya no hay efectos al activarse la trama (D-080).*
*Traza (2026-11-28): el conflicto se cierra con la etiqueta `lifecycle` (D-040).*
*Traza (2026-11-28): se resuelven los conflictos de una sola parte con relaciones de un solo participante (D-039).*

### D-062 · Escena y evento
**Contexto.** D-061 hace de la trama un grafo de escenas, que contienen los eventos, y hay que definirlos.
**Decisión.**
- La **escena** es una entidad de Chronicon y la unidad de juego, con lugar, momento y participantes.
  - Toda escena pertenece a una trama y puede contener subescenas (D-079). Las escenas de juego libre pertenecen al **tronco principal**, la trama raíz de la saga, que la campaña hereda (D-080). Si de una escena surge un conflicto, nace una trama nueva que se ramifica desde ella.
  - **Participantes**, como en una reunión: `required` u `optional`, por identidad (un personaje de Gens) o por rol (ilustrativo: «un guardia de la puerta», de Census). Cada uno con su condición de asistencia: posición calculada por su agenda, estado, disponibilidad.
  - Si falta un participante `required`, la escena declara qué ocurre: espera (`blocked`), un sustituto o una rama alternativa del grafo. Si falta uno `optional`, la escena sigue sin él: no es testigo ni le afectan sus efectos.
  - **En cámara / fuera de cámara**: con PJs presentes, el resultado se resuelve jugando; sin PJs, la escena tiene un resultado por defecto declarado, salvo que los PJs intervengan antes.
  - Asistir a una escena convierte en hecho canónico una presencia que hasta entonces era una posición calculada (D-032).
  - Toda **batalla** es una escena. Como no se puede prever cuándo ocurrirá, Mythos facilita crear escenas sobre la marcha.
- El **evento** es una entidad de Chronicon: el registro atómico de un hecho, con una descripción como contenido principal.
  - Ocurre siempre dentro de una escena. Lo que sucede «fuera de escena» ocurre en una escena fuera de cámara (ilustrativo: el rey muere de una larga enfermedad).
  - **Programado**: viene del guion; ocurre si se da el resultado de su escena que lo incluye (D-079). **Registrado**: lo añade el DJ, también los triviales (ilustrativo: la llegada de los PJs a una ciudad).
- **El estado del sistema solo cambia a través de eventos.** Escenas y eventos tienen como resultado un cambio de estado (nuevas `intel` en Vigil, relaciones de Nexus, etiquetas dinámicas, objetos que cambian de inventario…), pero los cambios de una escena son los de sus eventos. Chronicon registra el evento y cada módulo guarda el cambio con referencia a él (D-014, D-030, D-034). Excepción: los movimientos de la escena, en Chronicon, y el orden de actuación, en Codex, referencian la escena y su secuencia, no un evento (D-067, D-106, D-146, D-160).
- **Condiciones y efectos** de tramas, escenas y eventos se expresan sobre las etiquetas dinámicas (D-030) y el estado de los demás módulos (ilustrativo: la condición es la `tension` de un conflicto; el efecto, cambiarla). Es el mismo patrón que la máquina de estados de Inventarium (D-034). Los efectos de una prueba los declara la escena en su sección **Checks**, según el resultado común (D-151); con DJ humano, siempre los aprueba él (D-068, D-071).
- Un evento puede activar **agendas eventuales** de Census (D-032), que compiten con la rutina según su prioridad (`insert`) o la sustituyen (`replace`) durante un tiempo (D-082, D-137).
**Consecuencias.** Los historiales de los demás módulos siguen referenciando solo eventos. Los campos del evento los fija D-064, y los de la escena y las subescenas, D-079. El efecto sobre las agendas lo fija D-082 y el lenguaje común de condiciones y efectos, D-083.
*Traza (2026-10-20): los campos del evento los fija D-064; las referencias a escena y trama las guarda la parte hija (D-065).*
*Traza (2026-10-28): toda batalla es una escena; las escenas se crean sobre la marcha.*
*Traza (2026-10-31): se añade la excepción del historial de posiciones del tablero virtual (D-067).*
*Traza (2026-11-01): la escena declara los efectos en otros módulos de los resultados mecánicos de Codex (D-071).*
*Traza (2026-11-08): todo evento ocurre dentro de una escena; las escenas pueden tener subescenas; un evento programado ocurre según el resultado de su escena; los campos de la escena los fija D-079.*
*Traza (2026-11-08): el tronco principal es la trama raíz de la saga, que la campaña hereda (D-080).*
*Traza (2026-11-08): el efecto de los eventos sobre las agendas lo fija D-082.*
*Traza (2026-11-08): el lenguaje común de condiciones y efectos lo fija D-083.*
*Traza (2026-12-06): sin turnos, el historial de posiciones referencia la escena y el orden (D-106).*
*Traza (2026-12-27): una agenda `insert` compite con la rutina según la prioridad de sus franjas (D-137).*
*Traza (2026-12-29): la excepción del tablero incluye el orden de actuación (D-146).*
*Traza (2026-12-30): los efectos de un resultado mecánico pasan a ser los de las pruebas de la escena (D-151).*
*Traza (2026-12-31): la excepción son los movimientos, en la escena de Chronicon, y el orden de actuación, en Codex (D-160).*

### D-063 · Determinismo narrativo
**Contexto.** El diseño de Chronicon es central para que una IA pueda actuar de DJ y narrar de forma autónoma. Las tramas tienen que estar bien definidas; los personajes deben actuar según su agenda (Census), pero adaptándola de forma coherente a la secuencia de eventos; y Vigil debe registrar lo que presencian y los secretos que van conociendo. La historia debe contarse de la forma más determinista posible, y el sistema debe cambiar de forma previsible según las acciones de los personajes.
**Decisión.**
1. Las condiciones son evaluables, no prosa: la IA no juzga si se cumplen (D-083).
2. Los efectos de lo que está en el guion se declaran de antemano: la IA narra, no decide qué cambia (D-004). Los efectos de las acciones libres o no previstas los decide el DJ, con los mecánicos de Codex; en el juego desatendido los decide la IA y se revisan como propuesta (D-037, D-068).
3. Si una escena o un evento declara como efecto `grant_knowledge` para sus presentes, el registro en Vigil es explícito porque lo decidió el autor. Vigil sigue sin deducir quién estaba presente (D-052).
4. El azar del juego es explícito: lo resuelve Codex con tiradas que quedan registradas en su registro de la resolución, enlazado al evento (D-165). El de la creación del mundo (generar criaturas) es de Census, como propuesta que el DJ acepta (D-138). Los dados pueden venir de fuera de Codex (en el MVP, de Foundry VTT, D-105); Codex aplica los modificadores y resuelve.
5. Una regla de prioridad decide entre tramas que se disputan a un mismo personaje en el mismo momento (D-081).
6. Tras cada evento se reevalúan las condiciones de las tramas activas. De ahí salen las sugerencias al DJ, la **hoja del director** (`what_next`): qué viene a continuación, quién y dónde. Chronicon hace las consultas y Mythos la presenta.
7. Lo imprevisto se registra como eventos libres y las tramas se reevalúan. Determinista no significa dirigista: ante las mismas acciones, el mundo responde igual.
8. **Un programa no garantiza su ejecución.** Si una trama se interrumpe o cambia (ilustrativo: el espía no puede huir con la copa y la conspiración se descubre), las escenas que dependían de ella dejan de cumplir sus condiciones. Lo ideal es que los caminos posibles estén previstos como condiciones de las escenas. Si surge un camino no previsto, decide el DJ. Chronicon le señala las escenas del guion que ya no pueden activarse; cancelarlas o cambiarlas lo decide él.

Chronicon **no fuerza nada, sugiere**: el DJ, humano o IA, decide.
**Consecuencias.** La regla de prioridad entre tramas la fija D-081. La forma de mostrar la hoja del director en Mythos se definirá más adelante.
*Traza (2026-10-31): los efectos de las acciones no previstas los propone la IA y los aprueba el DJ, o se revisan como propuesta (D-068).*
*Traza (2026-11-01): los efectos de las acciones no previstas los decide el DJ; la IA solo los decide en el juego desatendido (D-068).*
*Traza (2026-11-08): se añade el punto 8: un programa no garantiza su ejecución; si surge un camino no previsto, decide el DJ.*
*Traza (2026-11-08): la regla de prioridad entre tramas la fija D-081.*
*Traza (2026-12-06): los dados de una tirada pueden venir de fuera de Codex; Codex aplica los modificadores y resuelve (D-105).*
*Traza (2026-12-27): se distingue el azar del juego, de Codex, del de la creación del mundo, de Census (D-138).*
*Traza (2026-12-31): las tiradas se registran en Codex, enlazadas al evento (D-165).*

### D-064 · Campos del evento
**Contexto.** D-062 define el evento y deja abiertos sus campos.
**Decisión.** Modelo lógico del evento. La nota sigue el formato común (D-053), y los nombres de las propiedades son los del diccionario (D-089).
- **Mínimo** (basta para un evento que registra el DJ):
  - `id` y nombre real (título y `aliases`, D-053).
  - **Descripción**: el cuerpo de la nota y su contenido principal (D-062). En una acción resuelta en sesión, es la narración del resultado, si el DJ la ha registrado (D-068).
  - `status`:
    - `planned`: en el guion.
    - `occurred`: un evento programado que ha ocurrido.
    - `registered`: añadido directamente por el DJ, ya ocurrido.
    - `cancelled`: estaba en el guion y no ocurrió.
    `occurred` y `registered` forman la crónica (D-059).
  - `scene`: la escena en la que ocurre. Obligatorio: todo evento ocurre dentro de una escena (D-079).
- El evento **hereda de su escena** el momento, el lugar, la sesión y la trama.
- **Opcionales**, para sobrescribir lo heredado:
  - `when`: en vectums, con cualquier precisión (D-060): un instante (`when`), un intervalo (`when_from`, `when_to`) o un orden relativo respecto a otros eventos (`after`, `before`). Cae dentro del intervalo de la escena (ilustrativo: un momento posterior a su inicio); si no, la validación avisa, sin bloquear (D-053).
  - `where`: uno o varios lugares de Pharos, dentro del espacio de la escena o fuera de él (ilustrativo: una habitación contigua).
- **Secciones del cuerpo**, con encabezados fijos en inglés:
  - **Declaration**: la narración del jugador, transcrita, cuando el evento resuelve una acción declarada (D-068). En el modo manual no hay transcripción (D-066): esta sección y la narración del resultado solo se rellenan si el DJ las escribe.
  - **Circumstances**: las circunstancias relevantes de la resolución (D-068).
  - **Effects**: los efectos declarados, incluidos `grant_knowledge` y los efectos sobre agendas (D-062, D-063).
  - **Check results** (`check` · `result` · `nuance`): el resultado común de cada prueba a la que responde la acción (D-151). Es lo único de la resolución que guarda el evento; el registro mecánico completo está en Codex (D-165).
- Un evento programado no tiene condiciones propias: ocurre si se da el resultado de su escena que lo incluye (D-079). Cuando ocurre, `status` pasa a `occurred`. **Effects** se queda como registro de lo que estaba previsto; los cambios aplicados viven en cada módulo, que referencia el evento (D-062).
- **Sin participantes ni tramas propios**: quién estaba lo dice la escena (`attended`) y a quién afecta, sus **Effects**. Sus tramas se calculan (D-079).
- **Sin causalidad**: el evento no tiene un campo de causas. Si se quiere indicar una causa, se cuenta en la descripción.
- **Sin `status` de propuesta**: lo jugado de forma desatendida está `occurred` o `registered` en la rama del jugador; la propuesta es la rama misma (D-037, D-059).
**Consecuencias.** La referencia a la escena va solo en el evento (D-065).
*Traza (2026-10-28): el juego offline pasa a ser desatendido (D-045).*
*Traza (2026-10-31): se añaden las secciones Declaration y Circumstances; la descripción de una acción resuelta en sesión es la narración de la respuesta (D-068).*
*Traza (2026-11-01): la narración del resultado solo forma la descripción si el DJ la registra (D-068); Rolls recoge el tipo de acción, los parámetros, los modificadores y el resultado de cada paso (D-070); en el modo manual no hay transcripción (D-066); Rolls registra el paquete de reglas y su versión (D-071).*
*Traza (2026-11-08): el evento hereda de su escena momento, lugar, sesión y trama, y puede sobrescribir `when` y `where`; `scene` pasa a obligatorio; se quitan `plots`, `participants`, `session` y las secciones Participants y Conditions (D-079).*
*Traza (2026-11-09): los nombres de las propiedades dejan de ser provisionales: los fija el diccionario (D-089).*
*Traza (2026-12-06): Rolls registra el origen de los dados (D-105).*
*Traza (2026-12-29): el registro de Rolls lo redacta Codex al terminar la resolución (D-145).*
*Traza (2026-12-30): el formato de Rolls lo fija D-156; recoge también el resultado de las pruebas (D-151).*
*Traza (2026-12-31): la sección Rolls se sustituye por Check results; el registro mecánico pasa a Codex (D-165).*

### D-065 · Las referencias de pertenencia las guarda la parte hija
**Contexto.** Varios módulos tienen entidades propias que pertenecen a otras del mismo módulo: lugares dentro de lugares en Pharos (D-028); eventos dentro de escenas y de tramas, y escenas dentro de tramas, en Chronicon (D-061, D-062). Una doble referencia (de la hija al contenedor y del contenedor a la hija) puede contradecirse.
**Decisión.**
- La referencia de pertenencia la guarda **siempre la parte hija** y apunta a su contenedor. La dirección inversa no se guarda.
- **Pharos**: cada lugar enlaza al lugar que lo contiene (`container`). Un lugar está dentro de un único lugar; solo el de más arriba de la jerarquía no tiene contenedor.
- **Chronicon**: el evento enlaza su escena (`scene`); la subescena, su escena contenedora (`container`); la escena, su trama (`plot`); la subtrama, su trama madre (`container`, D-080). Las tramas de una escena contenedora y las de un evento se calculan (D-079).
- **Inventarium**: cada objeto de nivel 2 o 3 enlaza a su único inventario (`inventory`, D-034).
- **Census**: cada agenda enlaza a su titular (`holder`, D-082, D-137).
- **Gens**: cada insignia enlaza a su personaje (`holder`, D-125).
- **Codex**: cada hoja mecánica enlaza a su titular (`holder`, D-154) y cada nota de estado mecánico de la escena, a su escena (`scene`, D-160).
- La propiedad se llama `container` cuando el contenedor es del mismo tipo; si no, lleva el nombre del contenedor (D-089).
- La dirección inversa la muestran los *backlinks* y el grafo de Obsidian, y el módulo la calcula al consultar (ilustrativo: `events_of(scene)`, `plot_graph(plot)`), como las relaciones derivadas de Nexus (D-040).
- Las **aristas del grafo de una trama** viven en las condiciones de cada nodo (ilustrativo: «puede ocurrir si la escena X terminó con el resultado Y»). La trama no guarda la lista de sus nodos: su grafo se calcula. No es causalidad (D-064): es una condición del guion.
- Es el mismo criterio que `parent` en la herencia por derivación (D-051).
- No afecta a las referencias que **definen** una entidad, que no son de pertenencia: los participantes de una relación de Nexus (D-039), las referencias que definen una cultura (D-041), el lugar que describe una población (D-134) y `known_by` de Vigil (D-052).
**Consecuencias.** Hay una sola fuente de verdad. Las notas de los contenedores no crecen al añadir hijos, lo que simplifica la fusión de ramas (D-037, D-059). Inventarium sigue la misma regla: los objetos de nivel 2 y 3 enlazan a su inventario; las líneas de nivel 1, sin identidad, son contenido del propio inventario (D-034).
*Traza (2026-10-20): un lugar está dentro de un único lugar.*
*Traza (2026-10-20): Inventarium sigue la misma regla (D-034).*
*Traza (2026-11-08): se añaden las subescenas; el evento ya no enlaza sus tramas, que se calculan (D-079).*
*Traza (2026-11-08): se añaden las agendas de Census, que enlazan a su titular (D-082).*
*Traza (2026-11-09): se fijan los nombres de las referencias de pertenencia (D-089).*
*Traza (2026-12-24): se añaden las insignias de Gens, que enlazan a su personaje (D-125).*
*Traza (2026-12-27): se añade el lugar que describe una población (D-134).*
*Traza (2026-12-30): se añaden las hojas mecánicas y los tableros de Codex (D-154).*
*Traza (2026-12-31): la nota de estado mecánico de la escena sustituye al tablero (D-160).*

### D-066 · Acción declarada: la IA traduce, Codex resuelve
**Contexto.** Mythos puede usar IA para resolver las acciones de los jugadores, no solo para apoyar al DJ (D-006). La IA no puede ser fuente de verdad (D-004) y el azar del juego solo entra por Codex (D-063).
**Decisión.**
- El jugador narra lo que hace su personaje: es la **acción declarada**. Mythos la transcribe de voz a texto para el registro (D-068).
- La IA de Mythos la traduce a una **acción estructurada**: el tipo de acción del catálogo de Codex, el actor, los objetivos y los objetos, referenciados por su `id` (D-017), en uno o varios pasos (ilustrativo: desenvainar y atacar).
- La IA no calcula modificadores ni decide si una acción es válida: eso es de Codex (D-067).
- La IA vive en Mythos. Epos no tiene IA.
- El mismo mecanismo funciona en el juego desatendido (D-045), con la IA como DJ. Con DJ humano, este recibe la acción estructurada en pantalla, de forma visual, para aprobarla.
- Hay un **modo manual**: sin IA, el DJ compone la acción estructurada en Mythos, con el formulario que genera el esquema de cada tipo de acción (D-070). Mythos no depende de la IA (D-006). El modo manual solo existe con DJ humano: en el juego desatendido siempre hay IA. En el modo manual no hay transcripción de voz a texto (D-068).
- Las ambigüedades y aclaraciones se resuelven siempre en Mythos, nunca en Epos: decide el DJ.
- Una acción que no está en el catálogo es una **acción libre** y la resuelve el DJ; en el juego desatendido, la IA.

**Consecuencias.** La acción estructurada es el contrato entre Mythos y Codex, haya IA o no. Su formato lo fija D-070.
*Traza (2026-10-31): la acción declarada se narra y se transcribe; el mismo mecanismo sirve para el juego desatendido; con DJ humano, la acción estructurada se le presenta para aprobarla.*
*Traza (2026-11-01): el formato de la acción estructurada lo fija D-070; en el modo manual, la compone el DJ en Mythos y no hay transcripción.*
*Traza (2026-12-06): en el MVP, el jugador declara en la llamada y el DJ la transcribe en Mythos (D-105).*
*Traza (2026-12-27): se precisa que es el azar del juego (D-138).*

### D-067 · Codex ejecutable
**Contexto.** Para resolver acciones declaradas (D-066), Codex no puede ser solo texto de reglas.
**Decisión.**
- Codex es **ejecutable**. Por cada sistema de juego tiene un **catálogo de tipos de acción**, cada uno con sus parámetros (declarados con JSON Schema, D-070), precondiciones, fórmula de tirada, fuentes de modificadores, efectos y los datos de otros módulos que necesita (D-142).
- Herramientas (nombres provisionales): `describe`, `resolve`, `values`, `change`, `who_acts` y `apply` (D-144); el catálogo completo lo fija D-159. `resolve` valida la acción, propone la tirada y la resuelve; los dados vienen de fuera o los tira Codex, si se le pide.
- **Validación por escena**: si la acción implica un personaje o un objeto que no pertenece a la escena, Codex responde con `problem`, que dice si el DJ puede seguir de todos modos (D-149). Un personaje pertenece a la escena si es participante (D-062); un objeto, si está en el inventario de un participante o del lugar de la escena, lo que se calcula con Inventarium y Nexus (D-034). Codex no los consulta: recibe esos datos en la llamada (D-142).
- **Tablero virtual**: bajo demanda, la vista muestra el lugar con la posición de los personajes, sobre todo en batallas, a partir del plano de Pharos, que consulta Mythos (D-142). Es cosa de la vista, no de Codex (D-160). Los movimientos los guarda la escena de Chronicon; el orden de actuación y las posiciones propias de un juego, la nota de estado mecánico de la escena de Codex. Ninguno referencia un evento: es una excepción a D-062. Junto con los eventos, permiten reproducir la escena paso a paso.
- Los modificadores de un objeto o de un personaje son estadísticas de Codex (D-011, D-154).
- Codex guarda el **estado mecánico mutable** (ilustrativo: puntos de vida, recursos), con historial en el que solo se añade y referencia al evento que causó cada cambio (D-062).
- Las reglas son deterministas; el azar queda registrado en el registro de la resolución de Codex, enlazado al evento (D-063, D-165).
- Los **turnos y la iniciativa** son de Codex, porque cada sistema los maneja de forma distinta y el juego desatendido los necesita. Con DJ humano, Codex los propone y el DJ puede alterarlos o ignorarlos (D-146). Codex informa también de las reacciones que las reglas permiten a un personaje, dentro de la resolución (D-144); el DJ decide si se usan.

**Consecuencias.** Precisa D-007 y D-024. El formato del catálogo lo fija D-071 y los primeros sistemas, D-073. El tablero de un lugar sin plano lo fija D-157. Quedan abiertos las modalidades del tablero y si sus reglas son comunes o de cada sistema.
*Traza (2026-10-31): se añade el tablero virtual, con las posiciones como estado mecánico de Codex; los turnos y la iniciativa pasan a ser de Codex; `validate` y `preview` se funden en `propose` y se añade `turn_order`; el historial de posiciones referencia la escena y el turno, como excepción a D-062.*
*Traza (2026-11-01): el catálogo se compone de tipos de acción, con los parámetros en JSON Schema (D-070); `list_actions` pasa a `list_action_types`; el formato del catálogo lo fija D-071; los primeros sistemas, D-073.*
*Traza (2026-11-08): con subescenas, un personaje pertenece a la subescena si es su participante o se ha incorporado a ella (D-079).*
*Traza (2026-12-06): en el MVP, el tablero es Foundry VTT: el puente lee los movimientos de los tokens y Mythos los registra como posiciones `x`, `y` en píxeles del plano; no hay turnos ni iniciativa formales y Codex no usa las posiciones para resolver (D-106).*
*Traza (2026-12-29): nuevas herramientas y ciclo de resolución: `resolve` tira o acepta dados de fuera (D-144); Codex recibe en la llamada los datos de otros módulos (D-142); el orden de actuación lo fija D-146.*
*Traza (2026-12-30): `problem` en lugar de una respuesta negativa (D-149); tablero sin plano (D-157); catálogo en D-159; las estadísticas ya no se vinculan por Nexus (D-154).*
*Traza (2026-12-31): el tablero virtual es de la vista; los movimientos van en la escena de Chronicon y el orden y las posiciones propias, en la nota de estado mecánico de la escena (D-160).*
*Traza (2026-12-31): el azar se registra en Codex (D-165).*

### D-068 · Resolución de acciones en sesión
**Contexto.** D-066 y D-067 reparten el trabajo entre la IA y Codex, pero falta el flujo de la sesión y el control del DJ sobre él.
**Decisión.** Flujo:
1. **Intención y habilitación**: el jugador manifiesta lo que quiere hacer (ilustrativo: «¿Creo que está diciendo la verdad?»). El DJ valora si la dificultad merece una tirada. Si no, responde y el flujo termina. Si sí, indica la circunstancia al jugador y lo habilita en Mythos (ilustrativo: clic en su avatar).
2. **Declaración**: el jugador narra lo que hace su personaje (ilustrativo: «Orrik desconfía de la respuesta del ladrón y clava ojos inquisidores en los suyos, intentando detectar la mentira en sus gestos»).
3. **Interpretación**: Mythos transcribe la narración de voz a texto para el registro y deduce las llamadas a Codex, consultando lo que necesite (Vigil, Pharos…) para componer la acción estructurada (D-066). Si hay ambigüedad, plantea una pregunta de aclaración al DJ, que la traslada al jugador o la contesta él mismo. Si la acción no está en el catálogo, es una acción libre.
4. **Validación**: Codex valida la acción y responde con la tirada que debe hacer el personaje y los modificadores que correspondan por los implicados y el entorno (D-067).
5. **Interrupción**: en su panel de control, el DJ recibe:
   - la tirada con sus modificadores, que puede modificar a su criterio, o
   - una acción o un evento que toma preferencia sobre la acción del personaje: una reacción por regla (Codex) o narrativa (la IA, a partir de lo que sabe el PNJ en Vigil, `what_knows`). Esa acción sigue este mismo flujo.
   Una reacción por regla es una elección dentro de la misma resolución (D-144); otra acción que toma preferencia es una interrupción (D-145). El panel tiene siempre los botones de cancelar e interrumpir.
6. **Propuesta de resolución**: cuando el DJ acepta la tirada, con sus cambios si los hay, se presenta en la pantalla compartida con los jugadores (D-044).
7. **Tiempo de descuento**: el jugador puede manifestar que quiere ajustar algo; el DJ lo rechaza, o lo aprueba y lo introduce él.
8. **Tirada**: el Epos del jugador implicado muestra un botón para tirar; la tirada la ejecuta Codex y la pantalla compartida puede mostrar una animación de los dados.
9. **Narración**: según la situación, narra el resultado de la acción el DJ o el jugador. Los efectos de juego los decide el DJ; Chronicon le sugiere los efectos que la escena declara para el resultado de la prueba (D-151). A su discreción, el DJ registra la narración con el botón correspondiente y se transcribe de voz a texto. En el juego desatendido, narra y decide la IA.
10. **Registro**: Chronicon registra el evento con la narración del jugador, la del resultado si el DJ la ha registrado, las tiradas y las circunstancias relevantes (D-064); cada módulo guarda su cambio (D-062).

Si la acción estructurada tiene varios pasos (D-070), los puntos 4 a 8 se repiten para cada paso que exija tirada, con un punto de interrupción entre pasos. Los pasos sin tirada los resuelve Codex directamente. Todos los cambios se aplican al final, en un solo evento (D-145). En el punto 5, el DJ puede aceptar la acción estructurada tal cual, eliminar pasos (ilustrativo: con un botón en cada paso) o fusionarlos en una sola tirada.

En el juego desatendido (D-045), el flujo es el mismo con la IA como DJ, y el resultado es una propuesta (D-037).

Las llamadas a Codex siguen el ciclo de D-144.

**Consecuencias.** La propuesta de resolución no es una propuesta del juego entre sesiones (D-037). Mythos necesita transcripción de voz a texto, salvo en el modo manual, que no la tiene (D-066), el panel de control para la tirada propuesta y las interrupciones, y una ventana de tirada en la pantalla compartida; Epos, un botón de tirada. Los efectos de las acciones no previstas los decide el DJ; en el juego desatendido, la IA (D-063). El **registro de la sesión** no es un almacén aparte (D-018): se compone con los eventos de la sesión en Chronicon (D-060) y la historia mecánica de Codex, que referencian los mismos eventos o, en el caso de las posiciones, la escena y el turno (D-067). La voz se captura en la aplicación de cada persona (D-074).
*Traza (2026-10-31): el flujo empieza con la intención del jugador y la valoración del DJ; la narración se transcribe de voz a texto; Codex propone la tirada y el DJ la acepta o modifica antes de presentarla; la IA propone narración y efectos; el evento registra ambas narraciones y las circunstancias; el juego desatendido sigue el mismo flujo; el registro de la sesión se compone con Chronicon y Codex, sin almacén aparte.*
*Traza (2026-11-01): la narración del resultado la hace el DJ o el jugador, según la situación, y el DJ decide los efectos y si se registra la narración; la IA ya no propone narración ni efectos, salvo en el juego desatendido, donde narra y decide.*
*Traza (2026-11-01): con varios pasos, el flujo se repite para cada paso con tirada; el DJ puede aceptar la acción estructurada tal cual, eliminar pasos o fusionarlos (D-070); Chronicon sugiere los efectos en otros módulos declarados en la escena (D-071); la captura de la voz la fija D-074.*
*Traza (2026-12-06): en el MVP, sin Epos, el flujo es el de D-105; este sigue siendo el de después del MVP.*
*Traza (2026-12-29): las llamadas a Codex siguen el ciclo de D-144; el cierre, la cancelación y la interrupción, los de D-145.*
*Traza (2026-12-30): los efectos sugeridos son los de la prueba de la escena (D-151).*

### D-069 · Red: estrella P2P con libp2p, sin servidores externos
**Contexto.** D-044 define la conexión remota entre Epos y Mythos y dejaba la tecnología por decidir. Los jugadores quieren poder enviarse mensajes sin que el DJ los lea, y Openlore no quiere depender de servidores externos: el DJ y los jugadores deben estar conectados directamente.
**Decisión.**
- La topología es en **estrella**: cada Epos se conecta al nodo de Mythos, que dirige la sesión; los Epos no se conectan entre sí. Todo lo que cambia el estado del juego pasa por Mythos (D-044, D-068).
- Los jugadores pueden enviarse **mensajes** desde Epos. Son mensajes entre jugadores, no entre personajes, y el DJ no los ve: Mythos los reenvía **cifrados de extremo a extremo** entre los Epos, sin poder leerlos.
- Lo que un personaje dice a otro dentro de la ficción, aunque sea en voz baja, se dice en voz alta en la sesión y lo oyen todos los jugadores. Cada jugador interpreta que su personaje no sabe lo que sí sabe el jugador. Lo que aprende un personaje lo registra el DJ en Vigil (D-052); los mensajes entre jugadores no cuentan.
- Tecnología: **libp2p**.
- **Sin servidores externos**:
  - Los jugadores se conectan con una invitación del DJ, que lleva la dirección de su nodo.
  - El nodo de Mythos debe ser accesible desde internet: UPnP, puerto abierto en el router o IPv6.
  - Si no lo es (ilustrativo: el DJ tras CGNAT y sin IPv6), se puede configurar un **retransmisor externo opcional**, desactivado por defecto.
- La estrella no es irreversible: libp2p permite añadir más adelante conexiones directas entre jugadores si un caso de uso lo justifica.

**Consecuencias.** No hace falta perforación de NAT entre jugadores: basta con que el nodo de Mythos sea accesible. Los jugadores no conocen las direcciones de los demás. El servidor que queda encendido para el juego desatendido es el ordenador del DJ; el servidor en la nube sigue siendo una opción, no una necesidad (D-006, D-045). Quedan abiertos el esquema de cifrado de extremo a extremo de los mensajes y cómo se configura el retransmisor externo opcional.
*Traza (2026-12-06): fuera del MVP, como Epos (D-101).*

### D-070 · Formato de la acción estructurada
**Contexto.** D-066 hace de la acción estructurada el contrato entre Mythos y Codex y deja abierto su formato.
**Decisión.**
- La acción estructurada es un **mensaje**, no una entidad de la bóveda. Su formato de transporte es **JSON**.
- El catálogo de Codex se compone de **tipos de acción** (D-067). Cada tipo declara el esquema de sus parámetros con **JSON Schema** e indica si exige tirada. La IA de Mythos recibe esos esquemas como herramientas y rellena sus argumentos; en el modo manual, el mismo esquema genera un formulario. El resultado es el mismo en los dos casos (D-066).
- La interpretación devuelve un **sobre** con `kind`:
  - `structured_action`: una acción estructurada válida.
  - `clarification`: una pregunta para el DJ (D-068).
  - `free_action`: la acción no está en el catálogo, con su descripción, para que la resuelva el DJ (D-066).
- Una `structured_action` es **una sola acción declarada** que se resuelve en uno o varios **pasos**, en orden. Cada paso aplica un tipo de acción (`action_type`) con sus parámetros (`params`). Entre un paso y el siguiente hay un punto de interrupción. Cada paso con tirada pasa por el flujo de resolución; los pasos sin tirada los resuelve Codex directamente. El DJ puede eliminar pasos o fusionarlos (D-068). Si un paso depende del resultado de otro, lo resuelven las reglas del catálogo; la acción solo dice qué se intenta y en qué orden.
- Campos de la `structured_action`:
  - `schema_version`: versión del formato.
  - `scene`: `id` de la escena de Chronicon; Codex valida contra ella (D-067).
  - `actor`: `id` del personaje que declara la acción (Gens o Census).
  - `participants`: los demás personajes que intervienen, cada uno con su `id` (`character`) y su papel (`role`). Los papeles los define cada tipo de acción (ilustrativo: `helper`; D-144).
  - `steps`: lista ordenada de pasos, cada uno con `action_type`, `params` y, si responde a una prueba de la escena, `check` con su nombre (D-151). Los parámetros los define el catálogo para cada tipo; las referencias a entidades van siempre por `id` (D-017).
  - `source`: `ai` o `manual`.
  - `confidence`: confianza de la IA en la traducción; solo con `source: ai`.
- Ejemplo ilustrativo (nombres inventados; los tipos de acción los fija el catálogo de cada sistema). El jugador declara: «Orrik golpea la mesa con el puño para intimidar al ladrón y, mientras este se sobresalta, le clava los ojos buscando la mentira en sus gestos».

```json
{
  "kind": "structured_action",
  "structured_action": {
    "schema_version": 1,
    "scene": "chronicon/scenes/interrogatorio_en_la_posada",
    "actor": "gens/characters/orrik_de_issardi",
    "participants": [],
    "steps": [
      { "action_type": "action_roll",
        "params": { "target": "gens/characters/ladron_de_la_posada", "intent": "intimidate" } },
      { "action_type": "action_roll",
        "params": { "target": "gens/characters/ladron_de_la_posada", "intent": "read_person" }, "check": "detect_lie" }
    ],
    "source": "ai",
    "confidence": 0.87
  }
}
```

- La acción no se guarda como nota. Lo que queda en la bóveda es el evento (D-064), con el resultado de las pruebas, y el registro de la resolución de Codex (D-156, D-165), de modo que la resolución es reproducible.

**Consecuencias.** Se resuelve el formato que dejaba abierto D-066. Precisa D-067: el catálogo se compone de tipos de acción y sus parámetros se declaran con JSON Schema; el formato de las fórmulas y de los efectos lo fija D-071. JSON encaja con JSON Schema, con serde en Rust, con MCP y con el uso de herramientas de los modelos de IA.
*Traza (2026-12-29): se quita `system`, porque las reglas de la campaña solo las dice la nota de sistema (D-072); se añade `participants` (D-144).*
*Traza (2026-12-30): se quita `declared_adjustments` (D-149); cada paso puede indicar la prueba a la que responde (D-151); el ejemplo deja de usar atributos de un juego.*
*Traza (2026-12-31): el registro de la resolución está en Codex (D-165).*
*Traza (2026-12-31): el DJ puede ser `actor` de una acción del DJ, sin `id` (D-167).*

### D-071 · Catálogo declarativo en paquetes de reglas
**Contexto.** D-067 dejó abierto el formato de las fórmulas y los efectos del catálogo de Codex; D-070 fijó que los parámetros se declaran con JSON Schema.
**Decisión.**
- El catálogo es **declarativo**. Las fórmulas usan un **lenguaje de expresiones limitado**: notación de dados, aritmética, comparaciones y referencias a estadísticas y parámetros. Sin bucles ni código arbitrario: es seguro de evaluar y siempre termina.
- Las operaciones con dados son **primitivas** versionadas del núcleo de Codex, genéricas y sin nombre de juego, que el catálogo combina (D-148). Una primitiva nueva es una contribución al código de Codex, no a una saga.
- Cada tipo de acción define sus **resultados graduados**, su correspondencia con el resultado común, los datos de otros módulos que necesita y los papeles de sus participantes (D-142, D-144).
- Los **efectos** del catálogo son solo **mecánicos**, sobre el estado de Codex. Los efectos en otros módulos los declaran las pruebas de la **escena de Chronicon** (D-151) y, cuando hay DJ humano, siempre los aprueba él (D-068).
- Cada **modificador** declara su fuente: estadística, objeto (D-011), condición mecánica o entorno. Para el entorno, Codex traduce las etiquetas reservadas de Pharos (D-157), que recibe en la llamada (D-142), a modificadores (ilustrativo: `dark` da desventaja); la regla vive en Codex y la etiqueta en Pharos (D-011).
- El catálogo de un sistema es un **paquete de reglas** reutilizable que Codex instala y que cada campaña referencia en su nota de sistema (D-072): campañas de una misma saga pueden jugarse con reglas distintas. Una campaña apila uno o varios paquetes; su contenido, instalación y validación los fija D-147. Es un conjunto de **datos en YAML**, no de notas: excepción a D-053. El estado mecánico de una campaña (estadísticas de los personajes, estado mutable, posiciones) sigue como notas en `codex/` dentro de la bóveda (D-016, D-053).
- El paquete declara también los **contadores** que muestra la vista, con su nombre, su valor, su mínimo y su máximo (ilustrativo: la Esperanza; D-143), y las instrucciones que usa (D-144).
- Cada campaña fija la **versión** de cada paquete. El registro de la resolución de Codex guarda la pila y sus versiones (D-165), para que la resolución sea reproducible (D-064, D-070).
- Openlore incluye mecánicas de juego como cualquier VTT; cada paquete se ajusta a la licencia de su sistema.

**Consecuencias.** Precisa D-067 y D-070 y añade una excepción a D-053. Codex guarda dos cosas distintas: las reglas, como paquetes de datos fuera de la bóveda, y el estado mecánico de la campaña, como notas dentro de ella. El formato de transporte sigue siendo JSON (D-070). Cómo añade una campaña sus reglas propias lo fija D-147, y la distribución y las licencias, D-158.
*Traza (2026-11-08): su lenguaje de expresiones se extiende a las condiciones de todos los módulos (D-083).*
*Traza (2026-12-05): el paquete lo referencia la campaña, no la saga (D-072); las reglas propias se añaden por campaña, no por saga.*
*Traza (2026-12-06): el paquete puede declarar la correspondencia con los campos del actor de un sistema de Foundry (D-107).*
*Traza (2026-12-20): se quita la correspondencia con los campos de un sistema de Foundry: D-107 queda sustituida por D-114.*
*Traza (2026-12-21): el paquete declara de forma neutral la presentación de la hoja (D-114).*
*Traza (2026-12-29): el paquete declara contadores en lugar de la presentación de la hoja (D-143), y los datos, papeles e instrucciones que usa (D-142, D-144).*
*Traza (2026-12-30): primitivas sin nombre de juego (D-148); pila de paquetes (D-147); solo etiquetas reservadas (D-157); efectos en las pruebas de la escena (D-151).*
*Traza (2026-12-31): la pila se registra en Codex (D-165).*

### D-072 · Estado mecánico de la campaña en `codex/`
**Contexto.** D-071 saca de la bóveda las reglas de Codex, pero el estado mecánico de una campaña sigue como notas en `codex/` (D-016, D-053). Falta fijar su estructura.
**Decisión.**
- **Nota de sistema**, una por campaña (ilustrativo: `codex/system.md`): la pila de paquetes de reglas, con sus versiones fijadas (`rules_packages`, D-147). Es el único sitio donde la campaña dice qué reglas usa. Guarda también el **estado mecánico de la campaña** que no es de ningún personaje (ilustrativo: el Miedo de Daggerheart): en el frontmatter, como extensión del diccionario que declara el paquete (D-089), y con su historial en la sección **History**, como una hoja mecánica.
- **Hoja mecánica**, una nota por personaje, criatura u objeto con estadísticas propias (ilustrativo: `codex/sheets/orrik_de_issardi.md`):
  - las estadísticas que se guardan (D-154), como propiedades planas del frontmatter (D-053), cuyos nombres y tipos declara el paquete como extensión del diccionario (D-089); lo que no sea plano (ilustrativo: una lista de capacidades con sus usos) va en el cuerpo;
  - en la sección **History** del cuerpo, el historial del estado mecánico mutable (puntos de vida, recursos, condiciones), en el que solo se añade y cada entrada referencia su evento (D-067);
  - el enlace a su titular (`holder`): una criatura de Census o un objeto de Inventarium (D-154). Las estadísticas dependen de las reglas del juego; por eso viven en Codex.
- **Estado mecánico de la escena**, una nota por escena (`codex/scenes/<escena>.md`), solo si el juego tiene orden de actuación o posiciones propias: enlaza su escena (`scene`) y guarda en **Order** el orden de actuación, con el formato que declara el paquete (D-146), y en **Positions** las posiciones propias del juego (D-157). Los movimientos en el plano los guarda la escena de Chronicon (D-160).

**Consecuencias.** La hoja mecánica es la parte de Codex de la hoja de personaje que muestra Epos (D-044); en el MVP no se muestra en la vista, que solo recibe los contadores (D-143). Las notas siguen el formato común (D-053); los nombres de las propiedades dependen de cada paquete de reglas.
*Traza (2026-11-09): se fijan los nombres de la nota de sistema, el enlace del tablero a su escena y las secciones History y Moves; las estadísticas son una extensión del diccionario (D-089).*
*Traza (2026-12-06): las columnas de Moves pasan a ser `seq`, `turn`, `character`, `x` e `y`, con la posición en píxeles del plano en lugar de la casilla (D-106); en el MVP, la hoja se muestra como copia en Foundry (D-103).*
*Traza (2026-12-20): la nota de sistema guarda también el estado mecánico de la campaña que no es de ningún personaje, con su sección History.*
*Traza (2026-12-20): la copia en Foundry la fija D-115; D-107 queda sustituida.*
*Traza (2026-12-21): el vínculo con la entidad vale para cualquier entidad con estadísticas, también objetos; las estadísticas viven en Codex porque dependen de las reglas.*
*Traza (2026-12-22): la posición del tablero pasa a metros del plano; antes, píxeles (D-118).*
*Traza (2026-12-29): la nota de tablero guarda el orden de actuación (D-146); la hoja no se copia en Foundry (D-143).*
*Traza (2026-12-30): `rules_packages` (D-147); la hoja enlaza a su titular con `holder`, no por Nexus (D-154); Positions y tablero sin plano (D-157).*
*Traza (2026-12-31): la nota de tablero se sustituye por la nota de estado mecánico de la escena; los movimientos pasan a la escena de Chronicon (D-160).*
*Traza (2026-12-31): la nota de sistema guarda también las pistas de la campaña y la sección Marks (D-167).*

### D-073 · Primeros sistemas: Daggerheart y Year Zero Engine
**Contexto.** D-067 dejó abierto qué sistema soporta Codex primero. El sistema elegido condiciona el primer paquete de reglas y las primitivas del núcleo (D-071).
**Decisión.**
- El **primer** paquete de reglas es **Daggerheart**. Pone a prueba el diseño: los dados con nombre que se comparan entre sí (D-148), los resultados graduados, los movimientos del DJ tras una tirada con Miedo como reacciones (D-068) y un orden de turnos sin iniciativa clásica (D-067).
- El **segundo** es el **Year Zero Engine**, probado con una aventura de **Tales from the Loop**. Es un sistema muy distinto de Daggerheart: reserva de d6 en la que se cuentan los seises, forzar la tirada con un coste, estados en lugar de puntos de vida y un DJ que no tira. Sirve para validar que el formato de los paquetes es general antes de darlo por estable.
- El primero que se **distribuye** es el Year Zero Engine; Daggerheart queda en el prototipo privado (D-158). Los dos quedan sujetos a sus licencias.
- El **prototipo del MVP** solo usa **Daggerheart**; el Year Zero Engine queda para después del prototipo, con forzar la tirada. En Daggerheart, la ayuda a un aliado va en `participants` (D-144); los demás ajustes sencillos los declara el jugador y los introduce el DJ en Mythos, salvo gastar un contador (D-116, D-143).

**Consecuencias.** El Year Zero Engine prueba dos casos que cubre D-144: forzar la tirada, una decisión del jugador después de tirar, con un coste mecánico, y la ayuda de otros personajes. La mecánica del Year Zero Engine tiene su propia licencia; el contenido propio de Tales from the Loop (ambientación, aventuras) no forma parte de ella.
*Traza (2026-12-20): el prototipo del MVP solo usa Daggerheart; el Year Zero Engine pasa a después del prototipo.*
*Traza (2026-12-20): en Daggerheart, la ayuda a un aliado entra en el prototipo como ajuste que introduce el DJ (D-116).*
*Traza (2026-12-29): la ayuda va en `participants`; forzar la tirada y la ayuda quedan cubiertas por D-144.*
*Traza (2026-12-30): los dados de Esperanza y Miedo dejan de ser una primitiva (D-148); el Year Zero Engine es el primer paquete que se distribuye (D-158).*

### D-074 · Captura de la voz
**Contexto.** D-068 transcribe de voz a texto las narraciones del jugador y del DJ, y dejaba abierto desde dónde se captura la voz: el software de terceros, Epos o Mythos.
**Decisión.**
- La voz de cada persona se captura en **su propia aplicación**, y la transcripción se hace siempre en **Mythos**, donde vive la IA (D-066).
- **Declaración del jugador** (D-068): al habilitar el DJ al jugador, su Epos activa el micrófono, automáticamente o con un botón de pulsar para hablar, y graba solo esa declaración. Epos envía el audio a Mythos por libp2p (D-069).
- **Narración del resultado** (D-068): la registra el DJ con su botón. Si narra el DJ, la captura Mythos desde su micrófono; si narra el jugador, el botón activa la captura en el Epos de ese jugador.
- El software de terceros (ilustrativo: Zoom) queda solo para la conversación: no se usa su API ni su grabación (D-069).
- Solo se graba cuando el DJ lo activa. El audio se **descarta** tras transcribirlo; solo se guarda el texto en el evento (D-064).

**Consecuencias.** Cada voz llega limpia y con su autor asegurado, sin separar voces de una mezcla. El jugador tiene el micrófono abierto a la vez en el software de terceros y en Epos. En el modo manual no hay transcripción (D-066), así que no se captura la voz. La transcripción se hace con un modelo local en el ordenador del DJ (D-077).
*Traza (2026-12-06): en el MVP solo se captura la voz del DJ en Mythos; la declaración del jugador la transcribe el DJ (D-105).*

### D-075 · El cuaderno del personaje
**Contexto.** La pantalla compartida es común para todos los jugadores (D-044), pero D-052 prevé una vista por jugador: cada uno ve lo restringido que conoce su PJ. Además, los jugadores no suelen tomar notas mientras juegan y pierden información entre sesiones.
**Decisión.**
- Epos muestra en la hoja de personaje un **cuaderno del personaje** con las `intel` que conoce su PJ según Vigil (`what_knows`, D-052), restringidas o no.
- El cuaderno se **actualiza solo** cuando el DJ registra conocimiento en Vigil (`grant_knowledge`), y Epos muestra un **aviso**. Lo que un jugador revela en voz alta y el DJ registra aparece también en los cuadernos de los demás (D-052, D-069).
- El campo `accuracy` **nunca llega a Epos**: un rumor falso se ve como cualquier otra información. El origen (`how`) sí puede mostrarse.
- La **pantalla compartida** solo muestra lo no restringido. La vista por jugador de D-052 se reparte entre la pantalla compartida y el cuaderno de cada Epos.
- **Ayuda al DJ**: Mythos le ayuda a registrar las `intel`, sobre todo en escenas improvisadas. Con IA, le sugiere las `intel` que se desprenden de un evento, a partir de la transcripción y de los presentes en la escena; el DJ las acepta con un clic, las edita o las descarta. En modo manual, le ofrece un formulario rápido con los presentes ya marcados. El registro sigue siendo explícito del DJ (D-052).
- **Consulta sin conexión**: Epos guarda la información de su personaje (hoja mecánica, insignias y cuaderno) para que el jugador la consulte sin conexión. Es solo de lectura: jugar exige conexión con Mythos (D-044). Nada que su PJ no conozca sale de Mythos, tampoco `accuracy`. La copia de Mythos prevalece: al reconectar, Epos se sincroniza con ella.

**Consecuencias.** Corrige D-044: Epos ya no está vacío de información de la campaña, pero solo guarda la de su personaje. Los jugadores conservan entre sesiones lo que sabe su personaje sin tomar notas.
*Traza (2026-12-06): fuera del MVP (D-101); en el MVP, el cuaderno del personaje lo sustituye Telegram (D-103).*

### D-076 · Papel de la IA con DJ humano
**Contexto.** Con DJ humano, la IA de Mythos interpreta las acciones declaradas (D-066), sugiere reacciones de los PNJ (D-068), da voz a los PNJ a partir de lo que saben (D-052) y sugiere `intel` (D-075). Faltaba fijar el principio que rige su papel y qué más hace.
**Decisión.**
- **Principio**: la IA sugiere y el DJ decide. Nada de lo que produce la IA llega a los jugadores sin pasar por el panel de control del DJ. Cada función de la IA se puede activar o desactivar en Mythos.
- **Hechos canónicos**: la IA no los detecta; los registra el DJ con la ayuda visual de Mythos. Ilustrativo: un nombre se pide a Cultus, cuyo generador usa la IA de Mythos con una petición preparada que ejecuta Mythos o, sin IA, el generador sencillo (D-048, D-049, D-090); una promesa entre personajes la registra el DJ en Nexus. Solo se transcriben momentos concretos, como la declaración de una acción y la narración de su resultado (D-068, D-074), no toda la partida.
- **Objetos que cambian de manos**: los registra el DJ en Mythos o los proponen los jugadores implicados desde Epos; la propuesta llega al panel del DJ, que la confirma con un clic (D-034, D-037).
- **Consultas del DJ**: es la función principal. El DJ pregunta por micrófono o por teclado; la IA consulta los módulos y responde en su panel, nunca en la pantalla compartida. Mythos captura la voz del DJ como en D-074.
- **Preparación de lo que se crea sobre la marcha**: la IA propone escenas y batallas (D-062), PNJ que reciben el foco (D-025) e inventarios de lugares (D-034).
- **Narración bajo demanda**: el DJ la pide con un botón (ilustrativo: la descripción de un lugar, una réplica de un PNJ). La IA no narra de forma automática (D-068).
- **Lo aceptado se materializa**: cuando el DJ acepta una sugerencia, su contenido pasa automáticamente al estado del sistema mediante las herramientas de cada módulo (ilustrativo: los objetos de una habitación descrita entran en Inventarium). Por eso la IA entrega cada sugerencia con su contenido estructurado, no solo en prosa. Los cambios de estado pasan por un evento (D-062). Al aceptarse, una descripción deja de ser ambientación y pasa a ser canónica (D-004, D-048).
- **Resumen de la sesión** (secundario): al terminar, la IA resume los eventos de la sesión en una versión completa para el DJ, que se guarda en la nota de sesión (D-086), y otra para cada jugador en su Epos, con lo que sabe su personaje (D-075).

**Consecuencias.** Mythos necesita activar y desactivar cada función de la IA, un panel de consultas con voz y teclado, y convertir cada sugerencia aceptada en llamadas a las herramientas de los módulos. Epos necesita proponer cambios de manos de objetos.
*Traza (2026-11-08): la versión del resumen para el DJ se guarda en la nota de sesión (D-086).*
*Traza (2026-11-16): el generador de Cultus usa la IA de Mythos mediante el sampling de MCP (D-090).*
*Traza (2026-12-06): en el MVP, los cambios de manos de objetos los registra solo el DJ y el resumen de cada jugador le llega por Telegram (D-103).*
*Traza (2027-01-01): el generador de Cultus ya no usa el sampling de MCP (D-090, ADR 0007).*

### D-077 · Modelo de IA
**Contexto.** La IA de Mythos (D-066, D-076) necesita un modelo, y la transcripción de voz a texto (D-074) también. Mythos no depende de la IA (D-006).
**Decisión.**
- La IA de Mythos usa un **modelo en la nube**, para tener la máxima potencia, con la **clave de API del propio DJ**. Una suscripción de consumo (ilustrativo: Claude Pro o Max) no sirve: no se puede usar desde aplicaciones de terceros.
- Mythos **no se ata a un proveedor**: Claude es la referencia, pero el proveedor se puede cambiar.
- La **transcripción** se hace con un **modelo local** en el ordenador del DJ, el nodo de Mythos (D-074; ilustrativo: Whisper). El audio no sale de Mythos.
- Si la IA no está disponible, Mythos pasa al **modo manual** (D-066), que es siempre sin transcripción.
- Sin IA no hay juego desatendido, porque en él la IA hace de DJ (D-045). Como ese juego lo paga el DJ con su clave, puede fijarle un **límite de gasto**.
- La información restringida puede enviarse al **proveedor de IA** que configura el DJ, nunca a los jugadores (D-044).

**Consecuencias.** Precisa D-044 y resuelve el modelo de transcripción de D-074. El DJ paga el uso de la IA según su consumo. Mythos necesita configurar el proveedor y la clave, y el límite de gasto del juego desatendido.
*Traza (2026-12-06): en el MVP, la IA es la API de Claude, llamada desde el plugin, y la clave va en la API de secretos de Obsidian (D-109).*

### D-078 · Montaje del contexto de la IA
**Contexto.** La IA de Mythos necesita datos de los módulos para sus tareas (D-066, D-068, D-075, D-076). Unas son acotadas: se sabe de antemano qué datos necesitan. Otras son abiertas: no se puede prever qué hará falta.
**Decisión.**
- **Tareas acotadas** (interpretar acciones declaradas, sugerir reacciones, sugerir `intel`): Mythos **prepara el contexto** de forma determinista y lo entrega en una sola llamada. Ilustrativo, para interpretar una acción: la escena con sus participantes, lugar y momento (Chronicon), las etiquetas del lugar (Pharos), la hoja mecánica del actor (Codex), los objetos de los presentes (Inventarium y Nexus), lo que sabe el actor (Vigil) y los esquemas de los tipos de acción (D-070). Los datos que declara cada tipo de acción (D-142) se suman a ese contexto. Las únicas herramientas que recibe la IA son esos esquemas, que dan forma a su respuesta.
- **Tareas abiertas** (consultas del DJ, preparación de escenas, PNJ e inventarios; D-076): la IA **llama directamente a las herramientas MCP** de consulta de los módulos y recibe además el contexto de la escena como punto de partida.
- La IA solo tiene acceso a herramientas **de solo lectura**. Nunca escribe en los módulos: lo que el DJ acepta lo aplica Mythos mediante un evento (D-062, D-076).
- El contexto de la escena se prepara al empezarla y se actualiza solo cuando hay un evento, que es el único momento en que cambia el estado (D-062). Así puede reutilizarse entre llamadas.
- En el juego desatendido rige lo mismo; la parte abierta queda sujeta al límite de gasto (D-077).

**Consecuencias.** Las tareas acotadas son rápidas, baratas, predecibles y reproducibles, y solo envían al proveedor lo que necesitan (D-077). Las abiertas conservan la flexibilidad que piden las consultas del DJ. Mythos necesita saber qué datos requiere cada tarea acotada y mantener esa preparación cuando cambian los módulos. Cada módulo tiene que distinguir sus herramientas de consulta de las de escritura.
*Traza (2026-12-29): se suman al contexto los datos que declara cada tipo de acción (D-142).*

### D-079 · Campos de la escena y subescenas
**Contexto.** D-062 dejó abiertos los campos de la escena. Al definirlos, escena y evento compartían muchos campos (momento, lugar, trama, sesión, participantes, condiciones). Además, una misma situación puede reunir a personajes de tramas distintas (ilustrativo: en la muerte del rey, el príncipe y la reina lloran, un aristócrata susurra algo a un sirviente y un espía disfrazado de guardia esconde una copa envenenada).
**Decisión.**
- **Todo evento ocurre dentro de una escena, y toda escena dentro de una trama.** Los campos comunes viven en la escena; el evento los conoce por su enlace a ella (D-064).
- **Subescenas.** Una escena puede contener subescenas, y estas otras, sin ciclos. La subescena enlaza a su escena contenedora (D-065).
  - Hereda `when`, `where` y `session` de su contenedora y puede sobrescribirlos. Tiene sus propios participantes, asistentes, condiciones, resultados y trama.
  - Solo puede estar activa mientras lo está su contenedora, y su `when` cae dentro del intervalo de esta. Si no, la validación avisa, sin bloquear (D-053).
  - Lo que sigue a una subescena cuando su contenedora termina continúa en una **escena encadenada**: una escena nueva cuyas condiciones se refieren al resultado de la subescena (ilustrativo: el espía sale sin ser visto del salón del trono y empieza su huida del castillo). No hace falta otro mecanismo: es una arista del grafo (D-065).
  - Una subescena puede ir **fuera de cámara dentro de una escena en cámara**: si los PJs no están entre sus asistentes, no son testigos de ella (D-052).
  - Los participantes de la escena contenedora **no pertenecen** a sus subescenas, pero pueden **intervenir** en ellas de dos formas:
    - **De forma discreta**: el personaje se incorpora a la subescena y pasa a ser uno de sus asistentes; la escena contenedora no se ve afectada (ilustrativo: un PJ descubre al espía y lo amenaza con una daga para que le entregue la copa).
    - **De forma pública**: la subescena se **reabsorbe** en la escena contenedora y lo que sigue ocurre en esta (ilustrativo: el PJ descubre públicamente al espía).
    Con un PJ entre sus asistentes, la subescena pasa a estar en cámara.
  - Una subescena **reabsorbida** termina (`occurred`) en el momento de reabsorberse, con un resultado propio que lo indica. Sus asistentes pasan a la escena contenedora y sus eventos programados pendientes se cancelan, salvo que el DJ los traslade a la contenedora.
- **Tramas.** Cada escena guarda **una sola trama**. Una escena contenedora pertenece además a las tramas de sus subescenas, y eso **se calcula**: una segunda trama se cruza con la primera añadiendo subescenas a una de sus escenas. Las tramas de un evento también se calculan: la de su escena, las de las escenas que la contienen y las de las escenas que lo usan en sus condiciones. El evento no guarda tramas.
- **Campos de la escena** (modelo lógico; nombres de propiedades del diccionario, D-089):
  - **Mínimo**: `id` y nombre real (título y `aliases`); descripción en el cuerpo (la situación y qué está en juego); `status`, con los mismos valores que el evento (`planned`, `occurred`, `registered`, `cancelled`; D-064); `when` en vectums, normalmente un intervalo (`when_from`, `when_to`); `where`, uno o varios lugares; `plot`, una sola trama (sin trama declarada, el tronco principal).
  - **Opcionales**: `container` (la escena contenedora, si es una subescena); `participants` (los previstos, enlazados en el frontmatter); `attended` (quién asistió, una vez jugada: la presencia que pasa a ser canónica, D-062); `outcome` (el resultado que se dio); `phase` (`setup`, `development`, `climax`, `resolution`; D-061); `session`.
  - **Secciones del cuerpo**, con encabezados fijos en inglés:
    - **Participants**: por cada uno, su asistencia (`attendance`: `required` u `optional`), si se identifica por identidad (Gens) o por rol (Census) (`match`: `identity` o `role`), su condición de asistencia (`condition`) y, si es `required`, qué ocurre si falta (`if_missing`: `wait`, `substitute` o `branch`).
    - **Conditions**: cuándo se activa la escena. Pueden referirse a eventos y resultados de cualquier escena, incluidas las que la contienen. Aquí están las aristas del grafo (D-065).
    - **Outcomes**: los resultados posibles, con nombre. Cada uno indica qué eventos programados de la escena ocurren con él; las condiciones de otras escenas se refieren a ellos. Uno se marca como **resultado por defecto**, el que se aplica fuera de cámara (D-062).
    - **Checks**: las pruebas que se pueden lograr en la escena, con sus efectos según el resultado común (D-151).
- La escena no guarda resultados de pruebas ni cambia el estado por sí misma: lo hacen sus eventos (D-062). Que sea en cámara o fuera de cámara no es un campo: depende de si hay PJs entre sus asistentes.
- **Registro**: Mythos mantiene siempre una **escena en curso** en el tronco principal, y registrar un evento es añadirlo a ella. Los eventos de la historia previa van en escenas fuera de cámara del tronco principal.
**Consecuencias.** El grafo de una trama solo tiene escenas (D-061). La lógica condicional de Chronicon queda en las escenas: las condiciones dicen cuándo se activan y los resultados, qué ocurre dentro y hacia dónde sigue el grafo. Para la validación de Codex (D-067), un personaje pertenece a la subescena si es su participante o se ha incorporado a ella.
*Traza (2026-11-08): los participantes de la contenedora no pertenecen a sus subescenas, pero pueden intervenir de forma discreta (se incorporan) o pública (la subescena se reabsorbe).*
*Traza (2026-11-08): una subescena reabsorbida termina con un resultado propio; sus asistentes pasan a la contenedora y sus eventos pendientes se cancelan salvo que el DJ los traslade.*
*Traza (2026-11-08): la escena en curso se guarda en la nota de campaña (`current_scene`, D-086).*
*Traza (2026-11-09): los nombres de las propiedades y de las columnas de Participants son los del diccionario (D-089).*
*Traza (2026-12-30): la sección Checks sustituye a Mechanical effects (D-151).*
*Traza (2026-12-31): los resultados de las pruebas los guardan los eventos, en Check results (D-165).*

### D-080 · Campos de la trama
**Contexto.** D-061 dejó sin definir los campos de la trama. Además, decía que el planteamiento puede declarar efectos al activarse; pero el estado solo cambia a través de eventos (D-062), y todo evento ocurre dentro de una escena (D-079).
**Decisión.**
- **El planteamiento son una o varias escenas con `phase: setup`**, normalmente fuera de cámara. Sus eventos llevan los efectos que desequilibran el sistema (ilustrativo: conceder la `intel` secreta preparada de antemano; un efecto no crea información, D-088). La condición de activación de la trama son las **Conditions** de esas escenas.
- **El estado de la trama se calcula** a partir de sus escenas:
  - `latent`: no ha ocurrido ninguna de sus escenas.
  - `active`: alguna ha ocurrido o está en curso.
  - `resolved`: ha ocurrido una escena con `phase: resolution`.
  Solo **abortar** una trama es una decisión del DJ que se guarda.
- **Tronco principal**: es la trama raíz de la saga (`kind: trunk`), sin trama madre ni conflicto. La trama central de la saga (D-054) cuelga de él. La campaña, como rama de la saga (D-059), hereda el mismo tronco.
- **Campos** (modelo lógico; nombres de propiedades del diccionario, D-089):
  - **Mínimo**: `id` y nombre real (título y `aliases`); descripción en el cuerpo (la premisa y qué está en juego); `kind`:
    - `trunk`: el tronco principal.
    - `plot`: una trama.
    - `challenge`: un reto opcional (D-045).
  - **Opcionales**:
    - `container`: la trama madre, si es una subtrama (D-065). Sin ella, la trama cuelga del tronco principal.
    - `conflict`: la relación de Nexus del conflicto (D-061). La tiene toda trama salvo el tronco.
    - `cast`: el reparto, enlaces a personajes, lugares, objetos, relaciones e `intel`. Son referencias que definen la trama, no de pertenencia (D-065).
    - `aborted`: casilla de Obsidian, con el motivo en la sección **Aborted** del cuerpo.
    - `priority`: número entero que el autor usa para imponer un orden entre tramas en conflicto; gana la mayor (D-081).
  - Las condiciones, los resultados y los efectos no están en la trama, sino en sus escenas (D-079).
**Consecuencias.** La trama no duplica la lógica de sus escenas y su estado no puede contradecir lo ocurrido. Epos distingue los retos por `kind: challenge` (D-045). Las escenas sin trama declarada pertenecen al tronco principal (D-079).
*Traza (2026-11-08): se añade el campo opcional `priority` (D-081).*
*Traza (2026-11-08): el ejemplo del planteamiento concede una `intel` preparada en vez de crearla: un efecto no crea información (D-088).*
*Traza (2026-11-08): el ejemplo del planteamiento concede una `intel` preparada en vez de crearla (D-088).*
*Traza (2026-11-09): los nombres de las propiedades dejan de ser provisionales: los fija el diccionario (D-089).*
*Traza (2026-12-06): los retos (`kind: challenge`) quedan fuera del MVP (D-101).*

### D-081 · Prioridad entre tramas
**Contexto.** D-063 pide una regla de prioridad entre tramas que se disputan a un mismo personaje en el mismo momento, para que la historia sea determinista también en el juego desatendido.
**Decisión.**
- **Hay conflicto** cuando un personaje es participante de dos escenas cuyos intervalos se solapan y ambas pueden activarse. Las escenas anidadas no entran en conflicto: el participante de la contenedora no pertenece a sus subescenas (D-079). La agenda de Census tampoco: asistir a una escena se impone a la rutina, como un evento (D-032).
- **Criterios en cascada**: se aplica el primero que desempate.
  1. **La escena en curso gana**: un personaje que ya asiste a una escena no la abandona por otra que empieza.
  2. **En cámara gana a fuera de cámara**.
  3. **`required` gana a `optional`**.
  4. **Prioridad explícita de la trama** (`priority`, D-080): gana la mayor.
  5. **La fase más avanzada gana**: `resolution`, `climax`, `development`, `setup`.
  6. **Desempate final**: gana la trama que se activó antes; si empatan, la de `id` menor por orden alfabético.
- **La escena que pierde** aplica lo que ya declara para ese participante (D-079): si es `required`, `wait`, `substitute` o `branch`; si es `optional`, sigue sin él.
- Con DJ humano, Chronicon presenta la resolución como sugerencia y el DJ puede cambiarla. En el juego desatendido, la regla se aplica directamente (D-063).
**Consecuencias.** Se cierra la pregunta abierta de D-063. La trama recibe el campo opcional `priority` (D-080).

### D-082 · Agendas como entidades y su modificación por eventos
**Contexto.** D-032 define las agendas por rol y dice que los eventos de Chronicon las alteran; D-062 deja abierto el detalle. Para que una IA pueda dirigir, los PNJ tienen que adaptar su rutina a la secuencia de eventos de forma coherente y determinista (D-063).
**Decisión.**
- **Las agendas son entidades de Census**, cada una con su `id` y su nota (ilustrativo: `census/agendas/`). Una agenda es un conjunto de **franjas** dentro del ciclo de 1000 vectums (D-060), cada una con su ventana, su prioridad, su lugar y su actividad, en la sección **Slots** del cuerpo (D-137).
- Cada agenda **enlaza a su titular** (`holder`): una criatura o un rol de Census, o un lugar de Pharos; nunca la nota de Gens (D-137). La lista de agendas de un titular se calcula (D-065). Una agenda de lugar afecta a las criaturas con agenda que están en él al activarse o llegan mientras dura, hasta que termina, aunque salgan, y se acumula por la jerarquía de Pharos (D-028).
- Dos tipos (`kind`):
  - **Agenda base** (`base`): siempre activa para su titular. Una por titular; un lugar no puede tenerla (D-137).
  - **Agenda eventual** (`eventual`): solo está activa cuando la activa un evento, y caduca.
- **Modificador de agenda**: un evento declara en **Effects** (D-064) que activa una agenda eventual, con:
  - `agenda`: la agenda entrante. Su titular es el objetivo del modificador.
  - `merge`: `insert` (sus franjas compiten con las demás según su `purpose`) o `replace` (anula las capas anteriores mientras dura).
  - Duración: hasta un vectum fijo (`until`) o hasta que ocurra otro evento (`until_event`; ilustrativo: «hasta que se levante el asedio»).
- **Combinación**: las capas son, por orden, la agenda base y los modificadores de lugar, de rol e individuales. Entre franjas abiertas gana la de mayor `purpose`; a igual prioridad, la de la capa más concreta y, a igual capa, la del evento más reciente. Un `replace` anula las capas anteriores (D-137). La asistencia a una escena se impone a todo (D-081).
- **No hay modificadores permanentes.** Un cambio permanente es un cambio en Census mediante un evento: otro rol para la criatura, o una nueva agenda base (ilustrativo: tras una catástrofe, el artesano pasa a ser refugiado).
- **Registro**: Chronicon declara el modificador en el evento; cuando el evento ocurre, Census lo guarda en la agenda eventual, en la sección **Activations**, con referencia al evento (D-062, D-137).
- **Reubicación**: la criatura elige la franja abierta más prioritaria y sigue hasta su lugar la ruta sin bloqueos del enrutador de Pharos (D-095), con el tiempo de viaje que da Pharos; lo que hace a continuación empieza cuando llega, no a una hora fija. Vuelve a decidir en cada lugar del camino. Si está asistiendo a una escena, emprende el camino cuando termina su asistencia. Cada franja puede indicar los modos de viaje (`mode`), que se pasan al enrutador; si no, se usa el modo por defecto de la saga. Si no hay ruta, descarta la franja, pasa a la siguiente y Mythos avisa al DJ. Las posiciones siguen siendo calculadas, no canónicas (D-032). El detalle, en D-137.
- **Nivel Agentive**: una criatura pasa a nivel 3 cuando tiene una agenda base efectiva, propia o de su rol (D-031).
**Consecuencias.** Se cierra el detalle del efecto de los eventos sobre las agendas (D-032, D-062). Las agendas eventuales se pueden reutilizar. Los lugares relativos de las franjas (ilustrativo: «su casa») y la combinación de las agendas de varios roles los fija D-137.
*Traza (2026-11-09): el titular va en `holder`, el tipo en `kind` y las franjas, en la sección Slots (D-089).*
*Traza (2026-12-05): columna opcional `mode` en Slots; sin ruta, el individuo se queda donde está y Mythos avisa; la ruta se recalcula en el siguiente lugar si cambia durante el viaje (D-095).*
*Traza (2026-12-24): el individuo sigue la ruta sin bloqueos (D-095).*
*Traza (2026-12-27): prioridad por franja y ventanas en lugar de horas exactas; `merge` sustituye a `mode` para `insert` y `replace`; el titular es una criatura, un rol o un lugar de Pharos; las activaciones se guardan en la agenda eventual; sin ruta, se pasa a la siguiente franja (D-137).*

### D-083 · Lenguaje común de condiciones y efectos
**Contexto.** Varios módulos declaran condiciones y efectos: las escenas y los eventos de Chronicon (D-064, D-079), las máquinas de estados de Inventarium (D-034), los modificadores de agenda de Census (D-082) y el `constrains` de las invariantes de Cultus (D-043). Codex ya tiene un lenguaje de expresiones limitado para sus fórmulas (D-071). Para que la historia sea determinista, las condiciones tienen que ser evaluables y no prosa (D-063).
**Decisión.**
- **Condiciones**: expresiones booleanas en el **lenguaje de expresiones de Codex (D-071), extendido** a todos los módulos. Openlore tiene una sola sintaxis, limitada y sin bucles. Cada expresión termina siempre. Si una condición acaba preguntándose a sí misma a través de varios módulos, la pregunta se corta, se da por no cumplida y se avisa al DJ con las notas implicadas (ADR 0003).
  - Operan sobre **consultas de solo lectura** que expone cada módulo (ilustrativo: `chronicon.outcome([[escena]]) == decree_refused`, `chronicon.occurred([[evento]])`, `nexus.label([[relación]], tension) >= hostile`, `vigil.knows([[personaje]], [[intel]])`, `inventarium.state([[cofre]]) == open`, `now >= 41000`).
  - Se combinan con `and`, `or` y `not`.
- **Efectos**: no son expresiones, sino **llamadas declaradas a las herramientas de escritura** de cada módulo, con sus argumentos (ilustrativo: `nexus.set_label([[relación]], tension, hostile)`, `vigil.grant_knowledge([[intel]], scene.attended, witnessed)`, `inventarium.move([[copa]], [[inventario]])`, `census.activate_agenda([[asedio]], replace, until_event: [[fin_del_asedio]])`). El catálogo de efectos es el de las herramientas MCP de escritura. Mythos los aplica mediante un evento; la IA nunca escribe (D-062, D-078).
- **Referencias de contexto** (ilustrativo: `scene.attended`, `event.when`, `now`, `member` en las invariantes de Cultus, D-043; `actor`, quien provoca una transición de Inventarium, quien viaja para el enrutador de Pharos o quien intenta una prueba de la escena, el `actor` de la acción, D-095, D-123, D-151), para que un efecto se refiera, por ejemplo, a los asistentes de la escena sin enumerarlos.
- **En la nota** (D-053), cada condición o efecto ocupa una línea de su sección, con enlaces de Obsidian para el grafo y los *backlinks*. Una línea que el módulo no sabe leer se trata como una **nota para el DJ** y no se evalúa; la validación avisa, sin bloquear.
**Consecuencias.** Precisa D-071: su lenguaje de expresiones deja de ser solo de Codex. Las máquinas de estados de Inventarium (D-034) y los modificadores de agenda (D-082) usan este lenguaje. El catálogo de Chronicon lo fija D-084; el de Vigil, D-088; el de Cultus, D-090, y el de Nexus, D-091. El de Pharos lo fija D-102; el de Inventarium, D-124; el de Gens, D-131; el de Census, D-141, y el de Codex, D-159. Queda abierta la comparación de etiquetas ordinales, que depende de la jerarquía de etiquetas (D-029, D-030). El `constrains` de Cultus, que necesitaba contar elementos, lo resuelve D-043 con `nexus.count`.
*Traza (2026-11-08): el catálogo de Chronicon lo fija D-084.*
*Traza (2026-11-08): el catálogo de Vigil lo fija D-088.*
*Traza (2026-11-16): el `constrains` de Cultus queda resuelto con la referencia `member` y la consulta `nexus.count` (D-043).*
*Traza (2026-11-16): el catálogo de Cultus lo fija D-090.*
*Traza (2026-11-28): el catálogo de Nexus lo fija D-091; los ejemplos de Nexus usan `label` y `set_label`, como las etiquetas (D-089).*
*Traza (2026-12-05): se añade la referencia de contexto `traveller` (D-095).*
*Traza (2026-12-05): el catálogo de Pharos lo fija D-102.*
*Traza (2026-12-24): `actor` sustituye a `traveller` (D-123); el catálogo de Inventarium lo fija D-124.*
*Traza (2026-12-25): el catálogo de Gens lo fija D-131.*
*Traza (2026-12-27): el catálogo de Census lo fija D-141; en el ejemplo, `until` pasa a `until_event` (D-137).*
*Traza (2026-12-30): el catálogo de Codex lo fija D-159.*
*Traza (2026-12-31): `actor` es también quien intenta una prueba (D-151).*
*Traza (2027-01-01): se cortan las condiciones que se preguntan a sí mismas a través de varios módulos (ADR 0003).*

### D-084 · Catálogo MCP de Chronicon
**Contexto.** D-083 dejó abierto el catálogo de consultas y herramientas de cada módulo para el lenguaje común, empezando por Chronicon.
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura (D-083):
  - `now`: el vectum actual de la campaña (referencia de contexto).
  - `chronicon.status(x)`: el `status` de una escena o un evento, o el estado calculado de una trama (D-080).
  - `chronicon.occurred(x)`: si una escena o un evento ha ocurrido (`occurred` o `registered`).
  - `chronicon.active(x)`: si una escena está en curso o una trama está activa.
  - `chronicon.outcome(scene)`: el resultado con nombre de una escena, o nada si no ha terminado.
  - `chronicon.check(scene, name)`: el resultado común de una prueba de la escena, `success` o `failure`, o nada si no se ha intentado (D-151).
  - `chronicon.attended(scene, character)`: si un personaje asistió a una escena o se incorporó a ella (D-079).
  - `chronicon.when(x)`: el vectum o el intervalo de una escena o un evento.
- **Herramientas de escritura usables como efectos**: solo `chronicon.cancel(x)`, que cancela una escena o un evento del guion, y `chronicon.abort(plot, reason)`, que aborta una trama (D-080). Un efecto declarado en el guion no puede crear escenas ni avanzar el reloj: eso lo decide quien dirige.
- **Herramientas de operación**, para Mythos y el DJ, no usables como efectos:
  - crear y editar: `create_plot`, `create_scene`, `create_event`, `record_event` (un evento `registered` en la escena en curso, D-079);
  - jugar una escena: `start_scene`, `end_scene(scene, outcome)`, `join_subscene(scene, character)` y `reabsorb(subscene)` (D-079);
  - tiempo y sesión: `advance_time(to)`, `start_session`, `end_session` (D-060);
  - movimientos: `record_move(scene, character, x, y)`, que añade una línea a **Moves** de la escena, sin evento (D-062, D-160).
- **Consultas de lectura**, para Mythos y la IA, no usables en condiciones:
  - estructura: `events_of(scene)`, `subscenes_of(scene)`, `scenes_of(plot)`, `plot_graph(plot)` (D-065);
  - cronología: `timeline(entity | place | range)`;
  - hoja del director: `what_next(context)` (D-063);
  - avisos: `stalled_scenes()`, las escenas del guion que ya no pueden activarse (D-063), y `conflicts(range)`, los conflictos entre tramas y su resolución (D-081).
**Consecuencias.** Las demás consultas que necesiten las escenas se añadirán cuando aparezcan. La IA solo recibe las consultas de solo lectura (D-078).
*Traza (2026-12-30): se añade `chronicon.check` (D-151).*
*Traza (2026-12-31): se añade `record_move` (D-160).*

### D-085 · Encuentros por agenda
**Contexto.** D-012 asigna a Chronicon los encuentros aleatorios configurables, y la arquitectura dejaba abierto si implican que aparezcan PNJ de la nada. Con agendas y reubicación por la ruta de Pharos (D-082), muchos encuentros pueden deducirse sin azar.
**Decisión.**
- **Por ahora solo hay encuentros por agenda.** Si la ruta o la posición calculada de un PNJ con agenda coincide con la de los PJs, hay encuentro: en el mismo lugar o en tránsito por la misma conexión, en cualquier sentido, con intervalos que se solapan (D-095). Es el avistamiento que describe la arquitectura: se deduce de las agendas (Census) y del enrutador (Pharos), sin dados.
- Chronicon detecta el encuentro y crea una escena `registered`, con su lugar, su momento y los implicados como participantes. Pertenece a la trama en curso o, si no hay ninguna, al tronco principal (D-080). Con DJ humano es una sugerencia que el DJ acepta o descarta; en el juego desatendido se aplica directamente (D-063).
- **Fuera por ahora**: los encuentros por tabla, con azar, y la dificultad configurable.
**Consecuencias.** Precisa D-012. No aparecen criaturas de la nada: solo producen encuentros los PNJ con agenda, es decir, de nivel Agentive (D-031). Se cierra la pregunta de la arquitectura.
*Traza (2026-12-05): se precisa la coincidencia: en un lugar o en tránsito por la misma conexión (D-095).*

### D-086 · Nota de campaña y nota de sesión
**Contexto.** D-060 dejó abierto dónde guarda Chronicon el inicio (`start`) y el «ahora» de una campaña, y cómo se registran las sesiones reales. La ficha de Chronicon tenía abierta la frontera del diario del director con Mythos.
**Decisión.** Nombres de propiedades del diccionario (D-089).
- **Nota de campaña**: cada rama de campaña (D-059) tiene una sola, en Chronicon (ilustrativo: `chronicon/campaign.md`), con:
  - `id` y nombre real de la campaña;
  - `start`: el vectum de inicio en el eje de la saga; por defecto, 0 (D-060);
  - `now`: el «ahora» de la campaña, que avanza con `advance_time` (D-084);
  - `current_scene`: la escena en curso del tronco principal donde se registran los eventos (D-079);
  - `branch`: el código de la rama de la campaña (D-110), que escribe Mythos;
  - en el cuerpo, la sección **Frame**: el **marco** de la campaña, tono, temas y sensaciones (D-054), que Mythos pasa a la IA como contexto (D-078).
  Solo guarda lo que es de Chronicon: los jugadores y sus PJs, la versión del paquete de reglas (D-071) o la red tienen su propio dueño. Excepciones, que escribe Mythos: `branch` (D-110) y la sección **Acknowledged** (`member` · `invariant`) con las transgresiones que el DJ ha marcado como conocidas en esta campaña (D-043).
- **Nota de sesión**: una por sesión real (ilustrativo: `chronicon/sessions/sesion_012.md`), con:
  - `id` y número de sesión (`number`);
  - `date`: la fecha real, con el tipo fecha de Obsidian, que es del calendario real (D-053);
  - `when_from` y `when_to`: los vectums al empezar y al terminar, que fijan `start_session` y `end_session` a partir de `now` (D-084);
  - en el cuerpo, **Summary** (la versión completa del resumen de la IA para el DJ, D-076) y **Journal**, el **diario del director**: las notas libres del DJ sobre la sesión.
- Las escenas enlazan su sesión (D-079); lo jugado en una sesión se calcula a partir de ellas y la sesión no lista sus escenas (D-065).
- El diario del director es una sección de la nota de sesión: Chronicon lo guarda y Mythos lo presenta y edita.
**Consecuencias.** Se cierran las preguntas de D-060 sobre el `start` y el «ahora», y la frontera del diario del director con Mythos. El resumen de cada jugador sigue en su Epos (D-075).
*Traza (2026-11-08): sin calendario (D-060), se quita la pregunta abierta sobre el calendario de referencia.*
*Traza (2026-11-09): nombres del diccionario (D-089); el número de sesión va en `number` y la sección del diario del director se llama Journal.*
*Traza (2026-11-16): se añade la sección Acknowledged con las transgresiones marcadas como conocidas, que escribe Mythos (D-043).*
*Traza (2026-12-05): se añade la sección Frame con el marco de la campaña (D-054).*
*Traza (2026-12-06): en el MVP, el resumen de cada jugador le llega por Telegram, no por Epos (D-103); los jugadores, sus datos de contacto y qué personaje lleva cada uno viven en la configuración local de Mythos, fuera de la bóveda (D-108).*
*Traza (2026-12-13): se añade el código de rama `branch`, que escribe Mythos (D-110).*

### D-087 · Ramas: Git como motor interno de Mythos
**Contexto.** D-059 dejó abiertos el mecanismo técnico de las ramas, quién lo gestiona, cómo vuelve a la saga lo que nace en una campaña y si la campaña recibe las novedades de su saga. Desde D-044, toda la campaña vive en Mythos y el juego desatendido se juega conectado a Mythos (D-045): todas las ramas están en la máquina del DJ y por la red solo viajan las acciones de los jugadores (D-069).
**Decisión.**
- **Mythos gestiona las ramas** con **Git como motor interno**, mediante una biblioteca embebida e invisible para el usuario: el DJ ve campañas, retos y propuestas, no comandos de Git. La bóveda es un repositorio de archivos de texto (D-053), y las notas pequeñas, los historiales que solo crecen y la referencia en la parte hija facilitan la fusión (D-040, D-065).
- **Saga → campaña**: descargar una saga es clonarla; la campaña es una rama sobre ella. La saga queda como origen y la campaña **puede recibir sus novedades** cuando el DJ decide fusionarlas.
- **Campaña → rama de jugador**: al empezar un reto desatendido, Mythos crea una rama desde la campaña y los eventos del reto se escriben en ella. Al terminar, la rama es la propuesta: el DJ la revisa en Mythos y la fusiona o la corrige (D-037, D-045). Mythos presenta los conflictos por entidad, no por línea de texto.
- **Varias ramas a la vez**: cada rama activa tiene su propia copia de trabajo (*worktree*). La bóveda que el DJ abre en Obsidian es siempre la de la campaña principal.
- **Campaña → saga**: una contribución es un conjunto de cambios empaquetado desde la rama de la campaña (D-055), sin su carpeta `codex/` (D-147). Que entre en el canon es una fusión que hace el autor de aquello de lo que deriva (D-056).
- **Sin bloqueos** por ahora: los conflictos se detectan al fusionar y los resuelve el DJ. Mythos avisa cuando dos retos aceptados comparten entidades de su reparto (D-080).
**Consecuencias.** Se cierran las preguntas de D-059 y el sistema de bloqueos de D-037. Precisa D-044: Git no es el transporte de las propuestas, que sigue siendo libp2p (D-069), sino el motor interno con el que Mythos guarda las ramas. Los paquetes de reglas de Codex, fuera de la bóveda, se versionan aparte (D-071). Queda abierta la plataforma por la que se distribuyen las sagas y las contribuciones.
*Traza (2026-12-06): en el MVP, Git se ejecuta como proceso hijo desde el plugin, con la bóveda abierta en Obsidian (D-109).*
*Traza (2026-12-30): la carpeta `codex/` de una campaña no viaja con las contribuciones (D-147).*

### D-088 · Catálogo MCP de Vigil
**Contexto.** D-083 dejó abierto el catálogo de consultas y herramientas de cada módulo para el lenguaje común; D-084 fijó el de Chronicon. D-052 enumeraba unas herramientas iniciales de Vigil sin distinguir consultas de escrituras ni qué puede usarse en condiciones y efectos, y dejaba abierta la marca de tiempo de `known_by` (D-060).
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura (D-083):
  - `vigil.knows(who, intel)`: si lo sabe un personaje, una organización o un conjunto; con un conjunto basta con que lo sepa uno (ilustrativo: `vigil.knows(scene.attended, [[vigil/la_conjura]])`). Para un personaje cuenta lo que sabe por sus organizaciones (D-052).
  - `vigil.public(intel, place)`: si es pública en un lugar, sumando la jerarquía de Pharos (D-028).
  - `vigil.disclosed(intel)`: si una información restringida ha dejado de estarlo.
- **Herramientas de escritura usables como efectos**:
  - `vigil.grant_knowledge(intel, holders, how, by?, via?)`: `holders` es uno o un conjunto, también una referencia de contexto (`scene.attended`). Si un `holder` ya la conocía, no se añade.
  - `vigil.publish(intel, place)`: la información pasa a ser pública en un lugar (ilustrativo: el rumor llega al mercado).
  - `vigil.disclose(intel)`: levanta la restricción; deja de ser secreta para todos los jugadores.
  - Un efecto **no crea información**, igual que no crea escenas (D-084): la información del guion se escribe de antemano en `vigil/`, sin conocedores, y los efectos la conceden.
- **Herramientas de operación**, para Mythos y el DJ, no usables como efectos:
  - `record_intel(statement, about?, conceals?, accuracy, restricted, public_in?)`: información improvisada o la de una transgresión que propone Census y registra Mythos (D-043, D-138).
  - `edit_intel(intel, …)`: enunciado, `about`, `conceals` y `accuracy`. `known_by` no se edita: solo crece.
  - Además, `grant_knowledge`, `publish` y `disclose`.
- **Consultas de lectura**, para Mythos y la IA, no usables en condiciones:
  - `what_knows(holder, about?, at?)`, `who_knows(intel | entity, at?)`, `public_intel(place, at?)`.
  - `player_view(character)`: el reparto entre pantalla compartida y cuaderno del personaje, nunca con `accuracy` (D-075).
  - `knowledge_gap(a, b)`: alimenta los avisos narrativos de Mythos (D-040).
- **Toda escritura se aplica mediante un evento** (D-062). Ese evento queda en la entrada de `known_by` (o en el historial de `public_in` y de la restricción) y da su momento, heredado de su escena (D-064). `at` consulta esa cronología en vectums (D-060).
**Consecuencias.** Se cierra la marca de tiempo de `known_by`: no tiene campo propio. Los cambios de `public_in` y de `restricted` tienen historial en el cuerpo de la nota, con su evento (D-053). La IA solo recibe las consultas de solo lectura (D-078). Las demás consultas se añadirán cuando hagan falta.
*Traza (2026-12-25): `player_view` recibe el personaje, porque los jugadores no están en la bóveda (D-108).*
*Traza (2026-12-27): la información de una transgresión la registra Mythos (D-138).*

### D-089 · Diccionario común de propiedades
**Contexto.** D-053 exige que cada propiedad tenga un único tipo en toda la bóveda de una saga y dejaba el diccionario por definir; hasta ahora los nombres de las propiedades de las decisiones eran provisionales (D-064, D-079, D-080, D-086). Había propiedades sin nombre, nombres con dos sentidos, valores que YAML lee como booleanos, valores de enumeración en castellano y campos anidados sin repartir entre el frontmatter y el cuerpo.
**Decisión.**
- **Dos capas.** El **núcleo** del diccionario lo fija Openlore y es común a todas las sagas. Las **extensiones** las declaran los paquetes de reglas para las hojas mecánicas de `codex/sheets/` (D-071, D-072). Una extensión no puede usar un nombre del núcleo, y dos extensiones con el mismo nombre deben tener el mismo tipo; si no, Mythos avisa al asociarlas a una campaña. Solo cuentan los paquetes de su pila (D-147).
- **Materialización.** Mythos escribe el diccionario efectivo (núcleo y extensiones) en `.obsidian/types.json` de cada bóveda, para que Obsidian muestre y edite cada propiedad con su tipo sin plugins. Obsidian no distingue los enlaces del texto: el formato de los enlaces lo comprueba la validación (D-053).
- **Nombres de propiedades**: en inglés, minúsculas ASCII, `snake_case`, sin prefijos. Sustantivo en singular si guarda un valor y en plural si guarda una lista; se admiten como excepción nombres que se leen bien (`when`, `where`, `about`, `conceals`, `known_by`, `public_in`, `avoided`, `exalts`, `condemns`). No se usa `level`, ni las claves reservadas de Obsidian para otro fin (D-053). El mismo nombre tiene el mismo tipo y el mismo sentido en toda la bóveda; la regla vale también para las columnas de las tablas del cuerpo.
- **Valores de enumeración**: en inglés, minúsculas, `snake_case`. Nunca `true`, `false`, `yes`, `no` ni `null` como valor de texto, porque YAML los lee como booleanos o nulos.
- **Tipos y formatos**:
  - Texto, lista, número (entero salvo indicación), casilla y fecha. El tipo fecha solo se usa para el calendario real (`date` de la sesión, D-086).
  - **Enlace**: texto con la ruta desde la raíz de la bóveda, sin extensión y entre comillas: `"[[ruta]]"`. En el frontmatter, sin alias (`|`) ni anclas; en el cuerpo se admite el alias. **Lista de enlaces**: lista de enlaces con ese formato.
  - `id`: texto con la ruta, **sin corchetes**: no es un enlace, para no crear un autoenlace (D-017).
  - **Tiempo de juego**: entero en vectums, con negativos, sin separadores de miles (D-060).
  - Una propiedad opcional vacía se omite.
- **Propiedades comunes**:
  - `id` y `aliases` en toda nota. El primer alias es el nombre real, que es también el título de la nota (D-053). No hay una propiedad de nombre aparte.
  - `detail`: el nivel del eje propio de cada módulo del mundo físico (D-029), en sus entidades principales y en los personajes de Gens. Se guarda, para que se lea sin Openlore; la validación avisa si contradice el contenido de la nota, y el módulo lo actualiza cuando un evento eleva el nivel (D-082).
  - `label_detail`: el nivel del eje de etiquetas (`identity`, `impressionist`, `realist`), en las entidades principales del mundo físico y en las relaciones de Nexus.
  - `labels`: las etiquetas estáticas (D-030). Las dinámicas van en el cuerpo: su valor vigente, en la sección **Labels**; sus cambios, en **History**.
  - `kind`: subtipo dentro de una enumeración cerrada que fija Openlore (trama, relación de Nexus, agenda, personaje). `type` se reserva para el vocabulario libre de subtipo: el tipo de relación de Nexus (D-014), el tipo de lugar y de área de Pharos (D-093) y el tipo de insignia de Gens, cuyos valores fija Openlore en el MVP (D-036).
  - No hay propiedad de tipo de entidad: se deduce de la ruta de la nota.
- **Subcarpetas.** Como el `id` es la ruta (D-053), mover una nota cambia su `id` y rompe los enlaces. Por eso las subcarpetas de un módulo solo se basan en el **tipo de entidad**, que no cambia, y nunca en propiedades editables (tipo de relación, clase, estado). Nexus: `nexus/relations/`, plana, con todas las relaciones, y `nexus/types/`, con las plantillas de tipo (D-040). Pharos: `pharos/places/`, `pharos/connections/` y `pharos/areas/` (D-093). Inventarium: `inventarium/inventories/`, con los inventarios y sus líneas de nivel 1, e `inventarium/objects/`, con los objetos de nivel 2 y 3. Census: `census/characteristics/`, `census/households/`, `census/populations/`, `census/roles/`, `census/creatures/` y `census/agendas/` (D-132). Vigil: sin subcarpetas, porque solo tiene un tipo de entidad. Gens: `gens/characters/` y `gens/badges/<personaje>/`; la carpeta por personaje es una excepción, segura porque una insignia nunca cambia de personaje (D-125). Codex: `codex/sheets/`, plana, y `codex/scenes/`, con las notas de sistema y de reglas de la campaña en `codex/` (D-154). Semillas: `seminarium/<rama>/` y `seminarium/<rama>/<semilla>/`, porque sus códigos no cambian (D-110).
- **Referencias**: `parent` es solo derivación (D-051). La referencia de pertenencia (D-065) se llama `container` cuando el contenedor es del mismo tipo (lugar, escena, trama); si no, lleva el nombre del contenedor: `scene`, `plot`, `inventory` y `holder`.
- **Cuerpo**: el título (`#`) es el nombre real; la descripción es el texto entre el título y la primera sección. Las secciones son de nivel `##`, con encabezado fijo en inglés, en tipo oración (solo la primera letra en mayúscula), con letras ASCII y espacios. Las tablas usan como columnas nombres del diccionario. Las condiciones, los efectos y los resultados van en listas, una línea por elemento (D-083), igual que las pruebas (D-151), los perfiles (D-152) y el registro de la resolución (D-156, D-165). Toda nota con historial tiene una sola sección **History**: una tabla con `event` y `change`, cuyo momento es el del evento (D-088).
- La tabla completa del núcleo, los valores de las enumeraciones y los encabezados de cada tipo de entidad están en `06-diccionario.md`, que forma parte del contrato de los módulos.
**Consecuencias.** Los nombres de las propiedades de D-064, D-079, D-080 y D-086 dejan de ser provisionales. Se resuelven la clave de las etiquetas de D-053 y el reparto entre frontmatter y cuerpo de los campos anidados de Cultus, Nexus, Census, Inventarium y Codex. Los campos que las decisiones llaman `statement` son la descripción del cuerpo. Todo historial referencia su evento (D-014, D-039, D-062). Los roles de una criatura son una propiedad de Census y sus características van en el cuerpo (D-132). Queda abierto el tipo de `labels` si la jerarquía de etiquetas hace de ellas entidades.
*Traza (2026-11-28): las subcarpetas solo se basan en el tipo de entidad; se fijan las de Nexus.*
*Traza (2026-11-29): `type` es el vocabulario libre de subtipo también para lugares y áreas de Pharos; se fijan las subcarpetas de Pharos (D-093).*
*Traza (2026-12-05): la nota de saga la fija D-096.*
*Traza (2026-12-13): subcarpetas de la carpeta de semillas (D-110).*
*Traza (2026-12-23): se fijan el formato de States (D-120) y la sección Spot de las ubicaciones (D-121).*
*Traza (2026-12-24): se fijan las subcarpetas de Inventarium; Vigil no tiene.*
*Traza (2026-12-24): se fijan las subcarpetas de Gens y el formato de las insignias (D-125).*
*Traza (2026-12-25): `kind` vale también para el personaje de Gens (D-127).*
*Traza (2026-12-27): se fijan las subcarpetas de Census, los roles como propiedad y las características en el cuerpo (D-132).*
*Traza (2026-12-30): carpetas de Codex (D-154); los nombres de los paquetes se comparan al asociarlos (D-147); listas de Checks, Profile y Rolls.*
*Traza (2026-12-31): `codex/boards/` pasa a `codex/scenes/` (D-160).*
*Traza (2026-12-31): el registro de la resolución está en Codex (D-165).*
*Traza (2026-12-31): desaparece la nota de reglas de la campaña; se añaden Marks y Tracks (D-166, D-167).*

### D-090 · Catálogo MCP de Cultus
**Contexto.** D-083 dejó abierto el catálogo de consultas y herramientas de cada módulo; D-084 y D-088 fijaron los de Chronicon y Vigil. Las decisiones de Cultus mencionaban herramientas sueltas (D-043, D-048, D-049, D-051), y D-076 decía que el generador de nombres usa la IA internamente, aunque la IA vive en Mythos (D-066, D-077).
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura (D-083):
  - `cultus.belongs(entity, culture)`: si la entidad pertenece a esa cultura o a una variante suya (D-051). La pertenencia es una relación de Nexus (D-023); Cultus aporta la jerarquía de variantes.
  - `cultus.speaks(entity, language)`: si alguna de sus culturas tiene ese idioma, con cualquier función, o un dialecto suyo.
  - `cultus.transgresses(entity, invariant?)`: si la entidad transgrede esa norma o, sin indicarla, cualquiera (D-043).
- **Herramienta de escritura usable como efecto**: `cultus.add_word(language, word, meaning)`, que añade una palabra al `lexicon` cuando recibe significado en juego. Las culturas no cambian durante el juego (D-047), así que no hay más efectos. Como toda escritura, se aplica mediante un evento (D-062), que queda en la columna opcional `event` de la tabla Lexicon.
- **Herramientas de operación**, para Mythos y el DJ, no usables como efectos: `create_culture`, `create_language`, `create_religion`, `create_invariant`, `create_trait` y sus `edit_*`; `suggest_traits(field, text)`, que sugiere rasgos existentes antes de crear uno (D-046).
- **Consultas de lectura y generación**, para Mythos y la IA, no usables en condiciones: `resolve(id)` (D-051); `place_culture(place)` (D-048); `generate_names(language, name_kind, sex, religion, count)` y `generate_text(language, length)`, que devuelven candidatas y no escriben nada (D-049); `check_invariants(entity)` y `transgressions(scope)` (D-043).
- **Generación con IA**: Cultus prepara el contexto (variables del idioma, afijos, léxico, nombres registrados, elementos de la religión) y devuelve una **petición de generación**, con ese contexto y el esquema de la respuesta. Mythos la ejecuta con su IA y entrega la respuesta a Cultus, que la valida y devuelve las candidatas (ADR 0007). La IA y la clave del DJ siguen solo en Mythos (D-077). Es una tarea acotada con contexto preparado (D-078). Sin IA, Cultus usa su generador sencillo (D-016).
**Consecuencias.** Se cierra el catálogo de Cultus que dejaba abierto D-083. Mythos debe ejecutar las peticiones de generación de Cultus. La IA solo recibe las consultas de solo lectura y de generación (D-078). Las demás consultas se añadirán cuando hagan falta.
*Traza (2027-01-01): la generación con IA deja de usar el sampling de MCP, obsoleto en la especificación de julio de 2026 (ADR 0007).*

### D-091 · Catálogo MCP de Nexus
**Contexto.** D-083 dejó abierto el catálogo de consultas y herramientas de cada módulo; D-084, D-088 y D-090 fijaron los de Chronicon, Vigil y Cultus. D-040 enumeraba unas herramientas de grafo, y D-043 añadió `nexus.count`.
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura (D-083):
  - `nexus.label(relation, name)`: el valor vigente de una etiqueta dinámica. Por ahora solo se compara con `==` y `!=`; las comparaciones ordinales esperan a la jerarquía de etiquetas (D-029, D-030).
  - `nexus.labeled(relation, label)`: si la relación tiene una etiqueta estática.
  - `nexus.active(relation)`: si la relación está vigente (`lifecycle: ongoing`, D-040).
  - `nexus.related(a, b, type?)`: si existe una relación vigente entre `a` y `b`, de ese tipo o de cualquiera. Acepta tipos derivados (D-092).
  - `nexus.member(entity, relation, position?)`: si la entidad es participante actual de la relación, con esa posición o con cualquiera. Solo participación directa.
  - `nexus.count(entity, type, position)` (D-043).
  - `nexus.owns(who, property)` y `nexus.possesses(who, property)`: si es dueño o poseedor efectivo de un objeto o un inventario (D-161).
- **Herramientas de escritura usables como efectos**:
  - `nexus.set_label(relation, name, value)`.
  - `nexus.add_participant(relation, entity, position)` y `nexus.remove_participant(relation, entity)`: las altas y bajas (D-039).
  - `nexus.open(relation)` y `nexus.close(relation)`: pasan `lifecycle` a `ongoing` y a `ended`.
  - Un efecto **no crea relaciones**, igual que no crea escenas ni información (D-084, D-088): las relaciones del guion se escriben de antemano en `nexus/` con `lifecycle: latent`, y un efecto las abre (ilustrativo: la alianza que se sella en el desenlace). Excepciones: `nexus.locate(occupant, reference, spot?)`, que mueve la ubicación de una entidad o la crea si no la tiene (D-121), `nexus.lodge(residents, lodging)`, que hace lo mismo con la residencia de una o varias criaturas (D-136, D-141), y `nexus.own(property, owners?, possessors?)`, que crea la relación `ownership` o cambia sus participantes (D-161).
- **Herramientas de operación**, para Mythos y el DJ, no usables como efectos:
  - `create_relation(type, kind, participants, description?, labels?)`. Las relaciones estructurales también las crea Mythos con esta herramienta (ilustrativo: Census↔Gens al poner el foco, D-026), porque cada módulo solo escribe en su carpeta (D-016).
  - `edit_relation(relation, …)`: tipo, clase, descripción y etiquetas estáticas. Los participantes no se editan: se dan de alta o de baja.
  - `create_type`, `edit_type` y `suggest_types(text)`, que sugiere los tipos ya usados antes de crear uno nuevo (D-040).
  - Además, las herramientas de escritura.
- **Consultas de lectura**, para Mythos y la IA, no usables en condiciones:
  - `get_relations(entity, type?, kind?, at?, derived?)`: con `derived`, incluye las relaciones derivadas (D-092). `path_between` y `neighborhood` recorren solo relaciones guardadas.
  - `members(relation, at?, indirect?)` y `memberships(entity, indirect?)`: con `indirect`, también la pertenencia a través de organizaciones anidadas; la usa Vigil para lo que un personaje sabe por sus organizaciones (D-052).
  - `path_between(a, b, max_depth?)` y `neighborhood(entity, depth, kind?)`.
  - `history(relation)`.
  - `belongings(who, as?)`: los inventarios y objetos de los que es dueño o poseedor efectivo (D-161).
  - Avisos narrativos (D-040), que Mythos presenta al DJ: `isolated(scope)`, personajes sin relaciones narrativas; `stale_labels(range)`, etiquetas dinámicas sin eventos, que se aplica a los conflictos (D-061); y `new_bonds(since)`, vínculos nuevos que son ocasión de ofrecer insignias (D-036).
- **Toda escritura se aplica mediante un evento** (D-062), también la creación de una relación. El evento queda en la sección History y da el momento, heredado de su escena (D-064); `at` consulta esa cronología en vectums (D-060).
**Consecuencias.** Se cierra el catálogo de Nexus que dejaba abierto D-083. La IA solo recibe las consultas de solo lectura (D-078). Las demás consultas se añadirán cuando hagan falta.
*Traza (2026-11-28): `nexus.related` y `get_relations` cubren las relaciones derivadas (D-092).*
*Traza (2026-12-23): se añade `nexus.locate`, el único efecto que puede crear una relación (D-121).*
*Traza (2026-12-27): se añade `nexus.lodge` como segunda excepción (D-141).*
*Traza (2026-12-31): se añaden `owns`, `possesses`, `belongings` y `nexus.own`, tercera excepción (D-161).*

### D-092 · Relaciones derivadas
**Contexto.** D-040 decidió que las relaciones derivadas se calculan en la consulta y no se guardan, y D-091 las dejó sin herramienta hasta decidir dónde se definen sus reglas.
**Decisión.**
- **Dónde.** En las plantillas de tipo (`nexus/types/`, D-040). Una plantilla con una sección **Chains** define un **tipo derivado**; para tener un tipo derivado hay que escribir su plantilla. Los tipos guardados siguen siendo libres y sus plantillas, opcionales (D-014).
- Un tipo es **guardado o derivado, nunca ambos**. La validación de Mythos avisa si una nota de relación usa un tipo derivado.
- **Cómo.** Cada línea de **Chains** es una **cadena de pasos** sobre relaciones; cada paso va de una posición a otra dentro de un tipo. Varias líneas son alternativas: basta con que se cumpla una. Ilustrativo, para `cousin`: `parentage(child → parent) · siblinghood(sibling → sibling) · parentage(parent → child)`.
  - La relación resultante toma las posiciones de la plantilla (`positions`); el primer extremo de la cadena recibe la primera posición.
  - Un paso puede usar otro tipo derivado. La validación rechaza los ciclos entre definiciones, para que el cálculo siempre termine.
  - **Repetición**: un paso con `+` se repite una o más veces, con un tope opcional (`+3`). Ilustrativo: `ancestry` es `parentage(child → parent)+`. La búsqueda recorre un grafo finito y siempre termina.
  - Solo cuentan las relaciones `ongoing` (D-040); con `at`, en ese momento (D-060).
  - Los dos extremos son distintos: nadie se relaciona consigo mismo por derivación.
  - No hay condiciones sobre los pasos intermedios (ilustrativo: distinguir medio hermanos).
- **Naturaleza.** Una relación derivada no tiene `id`, nota, `lifecycle`, etiquetas ni historial: no puede ser participante de otra relación ni enlazarse. Si necesita historia propia (ilustrativo: la rivalidad entre dos primos), se crea una relación guardada de otro tipo.
- **Uso.** `nexus.related(a, b, type)` acepta tipos derivados y se puede usar en condiciones: es determinista porque se calcula solo a partir de datos canónicos (D-063). `get_relations` las incluye con `derived` (D-091).
- **Plantillas de parentesco de serie.** Openlore trae un juego básico de plantillas que Mythos copia en `nexus/types/` al crear una saga y que cada saga puede cambiar o quitar; son plantillas editables, a diferencia de las plantillas de sistema (D-164). Nombres provisionales:
  - Guardados: `parentage` (`parent` / `child`), `siblinghood` (`sibling`), `marriage` (`spouse`). Los hermanos se guardan, no se derivan, porque a menudo no se conocen sus progenitores.
  - Derivados: `grandparentage` (`grandparent` / `grandchild`), `ancestry` (`ancestor` / `descendant`, con `+`), `cousinhood` (`cousin`) y `in_law` (cuñados: hermano del cónyuge o cónyuge del hermano, dos cadenas alternativas).
**Consecuencias.** Se cierra la pregunta abierta de D-040 y D-091. Los términos de parentesco varían según la cultura; de momento las plantillas de serie no se vinculan con Cultus. La sección **Chains** no se llama «Derivation» para no confundirla con la derivación de D-051.
*Traza (2026-12-31): las de parentesco son editables; las que leen los módulos son plantillas de sistema, con nombre y posiciones fijos (D-164).*

### D-093 · Primitivas de Pharos: lugar, conexión y área
**Contexto.** D-028 y D-065 fijaron la jerarquía espacial y dónde se guarda la contención. Quedaban abiertos qué es un lugar, qué otras primitivas hacen falta, dónde van las divisiones políticas y las agrupaciones que no siguen la jerarquía (una costa, una ruta comercial) y qué es una «zona» en Pharos (D-031, D-054, D-055).
**Decisión.**
- Pharos tiene **tres tipos de entidad**, cada uno con su carpeta (D-089): **lugar** (`pharos/places/`), **conexión** (`pharos/connections/`, D-094) y **área** (`pharos/areas/`).
- **Lugar**: la entidad principal de Pharos (D-029); un espacio físico de cualquier escala.
  - La jerarquía de `container` es **solo geográfica física** y no cambia (D-028). Las divisiones políticas no forman parte de ella.
  - Hay una **única raíz** por saga, el único lugar sin `container` (D-065); si hay más de una, la validación avisa, sin bloquear (D-053).
  - Su subtipo va en `type`, un vocabulario libre; Pharos sugiere los tipos ya usados antes de crear uno nuevo, como Nexus (D-040).
- **Área**: conjunto con nombre de lugares, conexiones u otras áreas, fuera de la jerarquía (ilustrativo: un reino, una baronía, una costa, una ruta comercial, una franja de clima). Las áreas pueden solaparse y anidarse (un área es componente de otra).
  - Su nota tiene `id`, `aliases`, `type`, `labels`, la descripción y las secciones **Labels** e **History** (D-030, D-089), que recogen solo las etiquetas del área.
  - **Lo que abarca es una relación estructural de Nexus** (D-039), n-aria, de tipo `area_extent` (D-164), en la que el área participa con la posición `area` y sus componentes, con `component`. No es estructura propia de Pharos: no hay excepción a D-014.
  - Las fronteras cambian con altas y bajas de participantes, con su evento e historial en Nexus (D-039, D-062); como efectos, `nexus.add_participant` y `nexus.remove_participant` (D-091). La relación la crea Mythos con `create_relation`, como las demás relaciones estructurales (D-091).
  - Pharos **calcula** si un lugar está en un área: lo está si él, alguno de sus contenedores o una subárea de la que forma parte es componente del área.
  - En el nivel Topological, un área abarca lugares enteros: un lugar repartido entre dos áreas se divide en lugares menores o está en las dos.
- **Lo político**: el territorio es un área; la entidad política como actor es una organización de Nexus (D-039); quién gobierna un área es una relación de Nexus entre la organización y el área; la población y los tipos de gente (características y roles) son de Census (D-031).
- **Zona** (D-054, D-055): un **área con encargo**, de cualquier `type`, no necesariamente política. El encargo va en la nota del área.
- **Ruta comercial**: un área cuyos componentes son conexiones, sin orden de paso.
**Consecuencias.** Pharos depende de Nexus para las áreas, que el enrutador no usa, y para las ubicaciones (D-121). Precisa D-028, D-054 y D-055. Quedan abiertos: si `public_in` de Vigil admite áreas (D-052); los itinerarios con orden de paso, cuando se trabajen las agendas de viaje (D-082); los campos del encargo (D-055).
*Traza (2026-12-23): Pharos lee también de Nexus las ubicaciones (D-121).*
*Traza (2026-12-27): las poblaciones de Census son solo de lugares; la de un área se calcula (D-134).*
*Traza (2026-12-31): la relación que recoge lo que abarca un área es `area_extent` (D-164).*

### D-094 · Modelo de la conexión
**Contexto.** D-028 hace de las conexiones estructura propia de Pharos, pero no fijaba su forma. Una conexión puede ser secreta (`conceals` de Vigil la enlaza, D-052), cambiar durante el juego (un puente que se derrumba, D-030) y tener puertas o cierres de Inventarium (D-034). El enrutador (D-060, D-082, D-085) necesita su tiempo de viaje.
**Decisión.**
- La conexión es una **entidad con nota propia** en `pharos/connections/` (D-093).
- **`ends`**: los dos lugares que une, sean o no hermanos (ilustrativo: un túnel), pero **nunca un lugar con uno de sus contenedores**. Llegar a un extremo es estar en ese lugar y en todos sus contenedores; desde un lugar se usan sus conexiones y las de sus contenedores, sin conexión de salida (D-095). Las conexiones de un lugar y el contenedor de una conexión se calculan; no se guardan (D-065).
- **Sin conexión no hay movimiento**: no hay conectividad implícita entre lugares. Un lugar sin conexiones es inaccesible; la validación avisa, sin bloquear (D-053).
- **`one_way`** (casilla): si está marcada, solo se va del primer extremo al segundo.
- **`barriers`**: objetos de Inventarium (puertas, rastrillos, cierres). Siguen en su inventario (D-034); la conexión solo los referencia.
- Sección **Travel** (`mode` · `duration` · `duration_back`): la duración del viaje en vectums (D-060) por cada modo; `duration_back`, solo si la vuelta tarda distinto (ilustrativo: una cuesta, la corriente de un río). Sin tabla, la conexión se recorre con cualquier modo en un tiempo despreciable (ilustrativo: una puerta entre salas); con tabla, solo con los modos listados. Los modos son un vocabulario libre de la saga (ilustrativo: `walk`, `horse`, `ship`): un dato del mundo, no una regla (D-011).
- **Etiquetas**: `labels` y las secciones **Labels** e **History** (D-030). La etiqueta dinámica reservada `access` (`open`, `blocked`) dice si se puede pasar (ilustrativo: un puente derrumbado, un paso nevado). Los cambios de Travel también quedan en History, con su evento (D-062). La conexión no es entidad principal: no tiene `detail` ni `label_detail` (D-029).
- **Conexión oculta**: no lleva nada en Pharos; su existencia secreta la modela `conceals` de Vigil (D-052).
- **Transitable**: `access` no es `blocked` y todas las barreras están en un estado que deja pasar.
**Consecuencias.** Se resuelve la sección de las conexiones que dejaba pendiente el diccionario: es una nota propia. Una barrera deja pasar si su estado no incluye `passage` en `blocks` (D-120). El enrutador lo fija D-095.
*Traza (2026-12-05): una conexión nunca une un lugar con uno de sus contenedores; se elimina la conexión de salida, porque desde un lugar se usan las conexiones de sus contenedores (D-095). El enrutador lo fija D-095.*
*Traza (2026-12-23): se fija qué estados de una barrera dejan pasar (D-120).*

### D-095 · Enrutador de Pharos
**Contexto.** Census reubica a los individuos por la ruta de Pharos (D-082), Chronicon deduce los encuentros de las rutas (D-085) y la conexión ya está definida (D-094). Quedaba abierto qué calcula el enrutador y con qué datos.
**Decisión.**
- **Grafo.** Los nodos son los lugares y las aristas, las conexiones.
  - Estar en un lugar es estar también en todos sus contenedores, se esté en su espacio abierto o dentro de uno de sus hijos.
  - **Subir es implícito**: desde un lugar se usan sus conexiones y las de cualquiera de sus contenedores (ilustrativo: desde una casa se usa la conexión de su país con el país vecino).
  - **Bajar no es implícito**: al usar una conexión se llega exactamente a su extremo. Para acabar en un lugar más concreto, hace falta una cadena de conexiones que termine en él; desde el espacio abierto de un lugar no se entra en sus hijos. Si un lugar ya tiene hijos, las conexiones que llegan a él deberían terminar en ellos (ilustrativo: las puertas de una ciudad).
  - Un destino se alcanza al llegar a él o a cualquier lugar que contenga.
  - Cruzar un lugar Topological no cuesta tiempo.
- **Consulta** `route(from, to, travellers?, modes?, at?)`. `travellers` es un personaje, una criatura o un conjunto de ellos. Los modos los pasa quien llama; sin ellos, se usa el modo por defecto de la saga. `at` es el vectum de salida; por defecto, `now`. Devuelve una o dos rutas, cada una con sus tramos (conexión, sentido, modo, salida y llegada en vectums) y su duración total, o nada si no hay ninguna:
  - `shortest`: la más corta sin tener en cuenta los bloqueos temporales, con cada bloqueo señalado en su tramo y su motivo (como los peajes en un mapa de carreteras).
  - `clear`: la alternativa, la más corta sin bloqueos. Solo se calcula si la primera tiene alguno; si no existe, se indica.
- **Una conexión es transitable para quien viaja** si:
  - `access` no es `blocked` en ese momento;
  - respeta `one_way`;
  - comparte un modo con el viajero, salvo que no tenga tabla Travel; se usa el más rápido de los disponibles (`duration_back` en sentido contrario);
  - cada barrera está en un estado que deja pasar, o una sucesión de transiciones de Inventarium lleva a uno así y el viajero cumple todas sus condiciones, evaluadas con la referencia de contexto `actor` (D-123); el enrutador no cambia el estado de la barrera (D-032);
  - si la conexión o uno de sus extremos están ocultos (`conceals`, D-052), el viajero conoce una información que los revela (`vigil.knows`, D-088).
- **Bloqueos temporales**: un lugar o una conexión con `access: blocked` y una barrera que el viajero no puede pasar. Son lo único que ignora `shortest`. El sentido único, los modos y la falta de conexión no son bloqueos: ninguna ruta los ignora. Una conexión o un lugar oculto que el viajero no conoce tampoco se señala como bloqueo: no aparece en la ruta, para no revelarlo (D-052). La duración de `shortest` no incluye lo que cueste superar los bloqueos.
- **Quién usa cada una**: el DJ ve las dos. Los PNJ con agenda (D-082) y `pharos.reachable` (D-102) usan la ruta sin bloqueos: `shortest` si no tiene ninguno o, si no, `clear`.
- **Grupos y casos sin viajero.** En un grupo, basta con que un miembro cumpla la condición de las barreras o de lo oculto. Sin viajero, solo cuenta el estado del mundo, sin conexiones ocultas.
- **Criterio.** En las dos rutas, la de menor duración total. Los empates se deshacen por número de conexiones y después por orden de `id` (D-063). La duración incluye los descansos. Se usa el estado del mundo en el momento de salida; si un evento cambia una conexión o una barrera de la ruta durante el viaje, la ruta se recalcula desde el siguiente lugar.
- **Sin ruta sin bloqueos.** Un PNJ descarta esa franja de su agenda y pasa a la siguiente; si no puede llegar a ningún sitio, se queda donde está (D-137). Mythos avisa al DJ, con los bloqueos que lo impiden.
- **En tránsito.** Durante un tramo, el viajero está en tránsito por la conexión. Pharos da la ruta con sus tiempos; la posición la calcula Census (D-082) y el encuentro, Chronicon (D-085).
- **Niveles.** La consulta es la misma en todos los niveles; cómo aporta la geometría en Schematic y Cartographic se decide con las coordenadas.
- **Fuera por ahora**: otros criterios de ruta (evitar un área, la más segura).
**Consecuencias.** Se cierra la pregunta abierta de D-094, que se corrige: una conexión nunca une un lugar con uno de sus contenedores. Precisa D-082, D-083 y D-085. El modo por defecto va en los ajustes de Pharos (D-096). La tensión entre «sin conexión no hay movimiento» (D-094) y las redes de calles del nivel Cartographic queda aplazada con ese nivel (D-097).
*Traza (2026-12-05): el modo por defecto va en los ajustes de Pharos (D-096); Cartographic queda fuera del MVP (D-097).*
*Traza (2026-12-24): `route` devuelve la ruta más corta con los bloqueos temporales señalados y una alternativa sin bloqueos; `actor` sustituye a `traveller` y las transiciones de una barrera se encadenan (D-123).*
*Traza (2026-12-27): sin ruta, el PNJ pasa a la siguiente franja de su agenda (D-137).*

### D-096 · Nota de saga y ajustes por módulo
**Contexto.** Faltaba dónde guardar los metadatos de una saga (D-089) y el modo de viaje por defecto del enrutador (D-095). Los metadatos de la saga no son de ningún módulo (D-016).
**Decisión.**
- **Nota de saga**: una sola, en la **raíz de la bóveda** (ilustrativo: `saga.md`), escrita por **Mythos**. Es una excepción a D-016.
  - Contiene solo lo que es de la saga entera: `id`, nombre real (título y `aliases`), la versión del formato de la bóveda (`format_version`), la licencia de la saga (`license`, D-169) y, en la sección **Epoch**, qué representa el vectum 0 (D-060).
  - El marco no va en ella: es de cada campaña (D-054, D-086). El paquete de reglas tampoco: es de cada campaña (D-071, D-072).
  - **No se cambia en las campañas**: solo la edita el creador en la rama de la saga; si una campaña la modifica, la validación avisa (D-053, D-087).
- **Ajustes por módulo**: cada módulo que los necesite tiene una nota de ajustes en su carpeta (ilustrativo: `pharos/settings.md`), como la nota de sistema de Codex (D-072). La escribe su módulo, y una campaña puede cambiarla en su rama.
- **Pharos**: su nota de ajustes guarda los modos por defecto (`default_modes`) que usa el enrutador cuando quien llama no indica modos (D-095).
**Consecuencias.** Se cierran el pendiente de la nota de saga de D-089 y el modo por defecto de D-095. Lo que vaya surgiendo a nivel de saga se reparte con el mismo criterio: en la nota de saga, solo lo que es de la saga; lo demás, en los ajustes de cada módulo.
*Traza (2027-01-01): se añade `license` (D-169).*

### D-097 · El nivel Cartographic de Pharos queda fuera del MVP
**Decisión.** El nivel Cartographic (D-029) no se desarrolla en el MVP. Quedan aplazados con él las coordenadas y los polígonos a escala, la contención deducida de la geometría (D-028) y las redes de calles frente a «sin conexión no hay movimiento» (D-094, D-095).
**Consecuencias.** Adelanta parte del alcance del MVP de Pharos; el resto lo fijan D-098 y D-099.
*Traza (2026-12-05): el resto del alcance de Pharos lo fijan D-098 y D-099.*

### D-098 · Alcance y cambios de Pharos en el MVP
**Contexto.** Quedaban abiertos las escalas, los cambios de un lugar durante el juego, las fronteras con Inventarium y el clima, y el alcance de Pharos en el MVP.
**Decisión.**
- **Escala**: la da el `type` del lugar (D-093); no hay propiedad de escala.
- **Etiquetas**: en el MVP entran los tres niveles (D-029), con etiquetas dinámicas libres y reservadas (D-030). Etiquetas dinámicas reservadas:
  - `access` (`open`, `blocked`), en lugares y conexiones (D-094). Un lugar `blocked` no se puede cruzar, ni entrar en él ni salir.
  - `condition` (`intact`, `damaged`, `ruined`), en lugares y conexiones. Es descriptiva: no afecta al enrutador.
  - `light` (`dark`, `dim`, `moderate`, `bright`), en lugares: la luz ambiental, que pone el DJ (D-122).
- **Cambios**: las etiquetas cambian con el efecto `pharos.set_label` (D-102), con su evento en History (D-062).
- **Rasgos fijos** (ilustrativo: una fuente, un altar tallado en la roca): son parte de la descripción del lugar hasta que necesitan identidad (pasan a objeto de Inventarium de nivel 2) o estado (nivel 3), en el inventario del lugar (D-020, D-034). Los **muros** no son rasgos fijos: son de Pharos, y un muro con identidad o estado se modela como conexión (D-119).
- **Clima**: es un subsistema de Pharos, porque depende del lugar.
- **Fuera del MVP**, pendientes: el clima; la existencia de un lugar (`lifecycle`) y la propagación de los cambios a lo contenido; los cambios de Travel como efecto; las herramientas de operación: en el MVP el DJ escribe las notas a mano o con IA en Obsidian, y el módulo las valida al leerlas (D-053).
**Consecuencias.** Cierra el alcance de Pharos en el MVP junto con D-097 y D-099. Sin propagación, bloquear un lugar no bloquea lo que contiene.
*Traza (2026-12-22): los muros quedan fuera de la regla de los rasgos fijos (D-119).*
*Traza (2026-12-23): `light` entra en el MVP, solo como luz ambiental (D-122).*

### D-099 · Geometría Schematic con Foundry VTT
**Contexto.** Schematic entra en el MVP como datos, sin editor ni visor en Mythos (D-098). El MVP usa Foundry VTT (D-101).
**Decisión.**
- Un lugar Schematic tiene su propio **plano local**, con coordenadas en **metros** (D-118). Su nota lleva la sección **Plane**: `image` (enlace al fondo en `attachments/`, D-100) y `size` (ancho y alto en metros que cubre la imagen). El origen es la esquina inferior izquierda, con `y` hacia arriba (D-121).
- **La forma de un lugar en el plano de su contenedor la guarda el propio lugar**, como su `container` (D-065), en la sección **Shape**, una línea por elemento: `polygon`, `hole` o `point` (chincheta), con coordenadas `x,y` en metros. Los hijos de un lugar Schematic deberían tener forma; si no, la validación avisa. El hijo conserva su propio nivel.
- **Colocación del plano**: un lugar Schematic cuyo contenedor también lo es puede llevar la sección **Placement**, con dos anclas `anchor`, una por línea, cada una un punto `x,y` de su plano y su punto correspondiente en el plano del contenedor; definen escala, giro y desplazamiento. Si falta, el plano se estira hasta el rectángulo que envuelve su forma en el contenedor, sin giro; sin Placement ni polígono, no se coloca. La importación desde Foundry no genera Placement.
- Una conexión puede llevar su trazado en el plano del contenedor común de sus extremos, en la sección **Path** (`line`). Es opcional; los tiempos siguen siendo los de Travel (D-094).
- Las áreas no tienen geometría propia: su forma es la de sus componentes (D-093).
- **Foundry VTT es una vista** de la geometría en el MVP, no su editor (D-114). Cómo se obtiene la geometría queda abierto; en el MVP, el DJ escribe las notas a mano o con IA (D-098).
- Los **muros** son geometría de Pharos (D-119). Las fuentes de luz son objetos de Inventarium (D-122).
- **Subida a Foundry**: Mythos sube con Opsis, bajo demanda y de forma automática, la geometría de un lugar a Foundry (D-114, D-115): crea o actualiza su escena con el fondo, las formas y chinchetas de sus hijos, los trazados de sus conexiones, sus muros y sus fuentes de luz (D-122). Cómo se traduce a Foundry (metros a píxeles, tipos de muro, nombres) es cosa de Opsis (D-118). Los cambios se hacen en Mythos y Opsis actualiza la vista.
**Consecuencias.** La geometría queda en formato abierto e independiente de Foundry (D-118). Las puertas son barreras de Inventarium (D-094) y se dibujan como aberturas de los muros (D-119). Las luces las fija D-122.
*Traza (2026-12-06): la importación manual del JSON queda solo para la geometría; el resto de la integración con Foundry va por el puente (D-104).*
*Traza (2026-12-19): se añade la colocación del plano en el de su contenedor, para el mapa continuo de Mythos (D-111).*
*Traza (2026-12-20): se añade la subida de la geometría a Foundry, bajo demanda y automática, con Opsis (D-115); antes, el exportador quedaba fuera del MVP.*
*Traza (2026-12-21): Foundry deja de ser el editor de la geometría: es una vista; cómo se obtiene la geometría queda abierto; la subida crea o actualiza la escena (D-114).*
*Traza (2026-12-21): muros y luces: los muros, hueco en Pharos; las luces, fuentes de luz de Inventarium; ambos en estudio.*
*Traza (2026-12-22): coordenadas en metros, no en píxeles; se quita la importación del JSON de Foundry; los muros pasan a Pharos (D-119) y la excepción a D-018 queda para las luces; la traducción a Foundry es de Opsis (D-118).*
*Traza (2026-12-23): se fija el origen del plano (D-121); las luces salen de las fuentes de luz de Inventarium y desaparece la excepción a D-018 (D-122).*

### D-100 · Carpeta de adjuntos
**Contexto.** D-019 y D-053 dejaron abierta la carpeta de adjuntos, y la geometría Schematic necesita imágenes de fondo (D-099).
**Decisión.**
- Una carpeta común **`attachments/`** en la raíz de la bóveda, que escriben Mythos y el DJ; Obsidian se configura para guardar en ella los adjuntos nuevos. Excepción a D-016.
- La ruta de cada adjunto refleja el `id` de su entidad dueña y su uso (ilustrativo: `attachments/pharos/places/villa_del_puerto_plane.webp`). Si el dueño se renombra y el adjunto no, la validación avisa.
- En el MVP, **solo imágenes**, en `webp`: fondos de plano de hasta 2048 px de lado largo (orientativo: hasta 1 MB) y retratos e imágenes de entidad de hasta 1024 px (hasta 300 KB). La validación avisa si se superan, sin bloquear (D-053).
- La imagen vive en `attachments/`; Mythos la sube a Foundry bajo demanda (D-115).
**Consecuencias.** Se cierra la carpeta de adjuntos de D-019 y D-053. Queda abierto si usar Git LFS para los binarios (D-087).
*Traza (2026-12-22): se quita el flujo de importación del JSON; Mythos sube las imágenes (D-115). Los límites en píxeles son del archivo de imagen, no medidas del mundo (D-118).*

### D-101 · Alcance general del MVP: sin Epos, con Foundry VTT
**Contexto.** Para ahorrar esfuerzo en el MVP, Mythos se apoya en un VTT externo en lugar de visores propios y de la aplicación de jugador.
**Decisión.**
- En el MVP **no hay Epos**.
- Mythos usa **Foundry VTT** como visor y tablero. La integración va por el **puente** (D-104), también la geometría de Pharos (D-099).
- Después del MVP, **Mythos con Epos** y **Mythos con Foundry VTT y Opsis** son variantes excluyentes (D-114).
**Consecuencias.** Quedan marcadas para revisar, en una sesión aparte, las decisiones afectadas: D-007, D-037, D-044, D-045, D-052, D-053, D-062, D-066, D-067, D-068, D-069, D-071, D-072, D-074, D-075, D-076, D-080 y D-086. Hasta esa revisión, prevalece esta decisión sobre lo que digan de Epos o del tablero en el MVP.
*Traza (2026-12-06): la integración con Foundry deja de ser solo por JSON manual (D-104). Revisadas D-007, D-037, D-044, D-045, D-052, D-066, D-068, D-069, D-074, D-075, D-076 y D-080 (D-103, D-104, D-105). Pendientes: D-053, D-062, D-067, D-071, D-072 y D-086.*
*Traza (2026-12-06): revisadas D-062, D-067, D-071 y D-072 (D-106, D-107). Pendientes: D-053 y D-086.*
*Traza (2026-12-06): revisadas D-053 y D-086 (D-108). Revisión de las decisiones afectadas completa.*
*Traza (2026-12-20): después del MVP, Epos es una de dos variantes excluyentes; la otra es Foundry con Opsis (D-114).*
*Traza (2026-12-21): la geometría de Pharos también la sube Mythos por el puente (D-099).*

### D-102 · Catálogo MCP de Pharos (MVP)
**Contexto.** D-083 dejó abierto el catálogo de cada módulo; D-084, D-088, D-090 y D-091 fijaron los de Chronicon, Vigil, Cultus y Nexus.
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura (D-083): `pharos.within(place, container)`; `pharos.in_area(place, area)` (D-093); `pharos.label(x, name)` y `pharos.labeled(x, label)`, sobre lugares y conexiones; `pharos.reachable(a, b, travellers?, modes?)`, si hay una ruta sin bloqueos, con las reglas del enrutador (D-095).
- **Herramienta de escritura usable como efecto**: `pharos.set_label(x, name, value)`. Un efecto no crea lugares, igual que no crea escenas, información ni relaciones (D-084, D-088, D-091). Como toda escritura, se aplica mediante un evento (D-062).
- **Herramientas de operación**: ninguna en el MVP (D-098).
- **Consultas de lectura**, para Mythos y la IA: `route(from, to, travellers?, modes?, at?)`, la ruta más corta con sus bloqueos temporales y, si los tiene, la alternativa sin ellos (D-095); `connections_of(place)`; `contents(place)`; `ancestors(place)`; `areas_of(place)`; `geometry(place)`: el Plane y la colocación del lugar, explícita o deducida (D-099), las formas de sus hijos, los trazados de sus conexiones y sus muros (D-111, D-119); `position(entity)`, el lugar de una entidad ubicada y su punto en el plano, y `occupants(place)`, lo ubicado en un lugar (D-121); y la **ficha rápida** del lugar: etiquetas, conexiones, objetos (Inventarium y Nexus) e información pública (Vigil).
**Consecuencias.** Se cierra el catálogo de Pharos para el MVP. La IA solo recibe las consultas de solo lectura (D-078).
*Traza (2026-12-19): se añade la lectura de geometría (D-111).*
*Traza (2026-12-22): `geometry` devuelve también los muros (D-119).*
*Traza (2026-12-23): se añaden `position` y `occupants` (D-121).*
*Traza (2026-12-24): `route` señala los bloqueos y da una alternativa; `reachable` exige una ruta sin bloqueos (D-095).*

### D-103 · Jugadores en el MVP: Foundry VTT y Telegram
**Contexto.** Sin Epos (D-101), los jugadores necesitan otro medio para ver el juego, su hoja de personaje y lo que sabe su personaje.
**Decisión.**
- Los jugadores entran en **Foundry VTT** con su navegador. En el MVP, Foundry es la **vista de jugadores** y sustituye a la pantalla compartida (D-044). La conversación de voz va por **StreamYard**, software de terceros del que no se usa la API ni la grabación (D-074).
- **Mythos es la fuente de verdad.** Por el puente (D-104), escribe en Foundry los contadores de cada personaje en su actor, no su hoja (D-143).
- Mythos detecta de forma automática los cambios que un jugador hace en los contadores que Opsis le habilita (D-114, D-143), los **registra** sin intervención del DJ y le **avisa**. Cada cambio entra mediante un evento en la escena en curso (D-062, D-079), así que el DJ puede revertirlo con otro evento. Dentro de una resolución, el cambio forma parte de ella (D-145).
- Si un mismo dato ha cambiado en Mythos y en Foundry desde la última sincronización, prevalece Mythos y avisa al DJ.
- **Telegram**, para lo que es de un solo jugador: un bot del DJ que maneja Mythos. Cada jugador inicia la conversación con el bot al unirse a la campaña, porque un bot de Telegram no puede escribir primero. Mythos envía a cada jugador:
  - lo restringido que conoce su personaje, cuando el DJ lo registra en Vigil (`grant_knowledge`), sin `accuracy` (D-075);
  - su resumen de la sesión (D-076).
  - sus insignias, cuando el DJ las concede (D-126).
  En el MVP, el historial del chat hace de cuaderno del personaje (D-075).
- La vista por jugador de D-052 se reparte entre Foundry, para lo no restringido, y Telegram, para lo restringido. El modelo de Vigil no cambia. En el prototipo, Foundry no muestra información de Vigil (D-115).
**Consecuencias.** El registro automático de los cambios de los jugadores es una excepción del MVP al control del DJ sobre los hechos canónicos (D-037, D-076): no pasa por su aprobación, pero queda en un evento y se puede revertir. Telegram es un servicio externo y sus chats con bots no tienen cifrado de extremo a extremo; solo sale por él lo que el personaje ya conoce, como con el proveedor de IA (D-077). Las posiciones en el tablero quedan para la revisión de D-067 y D-072.
*Traza (2026-12-06): solo se sincronizan y registran los campos que declara la correspondencia del paquete de reglas (D-107).*
*Traza (2026-12-20): los jugadores solo cambian en Foundry los campos que Opsis habilita (D-114); en el prototipo, Foundry no muestra información de Vigil (D-115).*
*Traza (2026-12-24): Telegram entrega también las insignias (D-126).*
*Traza (2026-12-29): Foundry recibe los contadores del personaje, no su hoja (D-143); un cambio dentro de una resolución forma parte de ella (D-145).*

### D-104 · Puente entre Foundry VTT y Mythos
**Contexto.** D-099 y D-101 fijaron la integración con Foundry por JSON manual. Para las hojas de los jugadores (D-103) y la resolución de acciones (D-105), Mythos necesita leer y escribir en Foundry sin que el DJ intervenga. Foundry no tiene una API nativa para aplicaciones externas.
**Decisión.**
- El **módulo puente** forma parte de Opsis, el sistema de juego propio de Foundry (D-113, D-114). Solo actúa en el cliente del DJ, su navegador, y habla con Mythos por **WebSocket** dentro del ordenador del DJ, sin servidores externos.
- **Lee** las tiradas, los movimientos y los cambios que Opsis habilita a los jugadores, mediante los avisos de Foundry.
- **Escribe** los contadores de cada personaje y el estado de la campaña (D-143).
- Cada actor guarda en sus datos internos de Foundry (*flags*) el `id` de su entidad de Gens o Census (D-115); Mythos llega a su hoja mecánica por la entrada de Census, que es su titular (D-154).
- **Sube** a Foundry, bajo demanda, las imágenes y la geometría de Pharos (D-099, D-115).
- Foundry se aloja en un **alojamiento en la nube** (ilustrativo: The Forge). El puente funciona igual, porque actúa en el navegador del DJ. Foundry solo se usa en sesión, con Mythos conectado: los jugadores no lo abren entre sesiones (D-114).
**Consecuencias.** Corrige D-099 y D-101. El puente solo funciona con Foundry abierto en el navegador del DJ. El alojamiento es un servicio externo, pero el puente no depende de él. El módulo depende de la versión de Foundry y hay que mantenerlo. Como Foundry está en la nube y el módulo conecta a `localhost`, Chrome pide permiso de acceso a la red local para las conexiones WebSocket (desde Chrome 147): el DJ lo concede una vez para el sitio de Foundry y, si lo deniega, el puente no funciona.
*Traza (2026-12-06): Foundry se aloja en un alojamiento en la nube; antes, abierto.*
*Traza (2026-12-06): se añade el permiso de acceso a la red local de Chrome; en el MVP, el servidor WebSocket del puente vive en el plugin de Obsidian (D-109).*
*Traza (2026-12-20): el módulo puente pasa a formar parte de Opsis (D-114); el actor guarda el `id` de su entidad en lugar del de su hoja mecánica (D-115).*
*Traza (2026-12-21): Foundry solo se usa en sesión, con Mythos conectado; se quitan la comparación al reconectar y los cambios entre sesiones; el puente sube imágenes y geometría (D-114).*
*Traza (2026-12-29): el puente escribe contadores, no la hoja; los mensajes los fija D-143.*
*Traza (2026-12-30): la hoja se encuentra por su titular (D-154).*

### D-105 · Resolución de acciones en el MVP
**Contexto.** El flujo de D-068 cuenta con Epos para capturar la voz del jugador y para tirar. En el MVP no hay Epos (D-101) y los jugadores tiran en Foundry VTT (D-103).
**Decisión.** Flujo en sesión en el MVP:
1. El DJ habilita al jugador en Mythos.
2. El jugador describe su acción en la llamada y el DJ la transcribe en Mythos, escribiendo o dictando con su micrófono (D-074).
3. Mythos compone la acción estructurada, con IA o en modo manual (D-066, D-070). Codex la valida y propone al DJ la tirada y los modificadores (D-067).
4. El DJ acepta o modifica la tirada en Mythos, que se lo comunica a Codex. Las interrupciones y la eliminación o fusión de pasos son las de D-068.
5. Mythos envía al cliente del jugador, con Opsis, un botón con la propuesta de resolución: la tirada y sus modificadores (D-116).
6. El jugador pulsa el botón y la tirada se ejecuta en Foundry, que la muestra en el chat.
7. Mythos recibe por el puente (D-104) el resultado, identificado. Codex toma los dados y aplica los modificadores aceptados en el punto 4. Si el puente no está disponible, el DJ introduce el resultado a mano.
8. La narración y el registro son los de D-068, sin capturar la voz del jugador: si narra el jugador, el DJ registra la narración.

Si la acción estructurada tiene varios pasos con tirada, los puntos 3 a 7 se repiten para cada uno.

Las llamadas a Codex siguen el ciclo de D-144. La acción termina en un solo evento y el panel del DJ tiene siempre los botones de cancelar e interrumpir (D-145).
**Consecuencias.** D-068 sigue siendo el flujo de después del MVP. La sección **Declaration** del evento recoge la transcripción del DJ (D-064). Los dados llegan de fuera de Codex: lo recogen D-063 y el origen de los dados en el registro de la resolución de Codex (D-165).
*Traza (2026-12-20): con Opsis, Mythos envía la tirada al jugador como un botón y recibe el resultado identificado; desaparecen el aviso del DJ al jugador, la búsqueda de la última tirada y el aviso de fórmula distinta (D-116).*
*Traza (2026-12-29): las llamadas a Codex siguen el ciclo de D-144; se añaden el evento único y los botones de cancelar e interrumpir (D-145).*
*Traza (2026-12-31): el origen de los dados se registra en Codex (D-165).*

### D-106 · Tablero en el MVP: Foundry VTT y posiciones en Codex
**Contexto.** D-067 hace del tablero algo de Codex, construido a partir del plano de Pharos y con turnos que propone Codex. En el MVP, el tablero es Foundry VTT (D-101) y el puente puede leerlo (D-104).
**Decisión.**
- Los tokens se mueven en Foundry, tanto los de los jugadores como los del DJ.
- El puente lee los movimientos de los tokens cuyo actor tiene `id` de Openlore (D-104). Mythos los registra automáticamente en la sección **Moves** de la escena en curso de Chronicon (D-160), sin intervención del DJ, como los cambios de los contadores (D-103). Los tokens sin `id` se ignoran.
- Una posición es `x`, `y` en metros del plano del lugar de la escena de juego (D-099). Traducirla desde y hacia la escena de Foundry es cosa de Opsis (D-118).
- **Orden de actuación**: si el juego lo tiene, lo lleva Codex y lo gestiona el DJ desde Mythos, también en el MVP (D-146). Las entradas de Moves llevan su secuencia dentro de la escena (`seq`); el orden se guarda en la nota de estado mecánico de la escena de Codex (D-160).
- Codex **nunca usa las posiciones del plano para resolver**. Puede usar las propias de un juego, si el paquete las declara (D-157). En el prototipo no las hay y el alcance lo decide el DJ.
**Consecuencias.** D-067 y D-072 se aplican al MVP con estos cambios. Las modalidades del tablero quedan fuera del MVP.
*Traza (2026-12-22): la posición pasa a metros del plano; la traducción a Foundry es de Opsis (D-118).*
*Traza (2026-12-29): el orden de actuación entra en el MVP si el juego lo tiene (D-146); antes no había turnos ni iniciativa.*
*Traza (2026-12-30): se distinguen las posiciones del plano de las propias de un juego (D-157).*
*Traza (2026-12-31): los movimientos se registran en la escena de Chronicon, sin `turn` (D-160).*

### D-107 · Correspondencia entre Codex y los sistemas de Foundry VTT
*Sustituida por D-114.*
**Decisión original.** El paquete de reglas declaraba qué estadísticas y qué estado de Codex correspondían a qué campos del actor en un sistema de Foundry de terceros, con su versión; solo se sincronizaban esos campos y se ignoraba lo que calculaba el sistema de Foundry.
*Traza (2026-12-20): en revisión. Supone un sistema de Foundry de terceros; con Opsis (D-113), la correspondencia puede dejar de hacer falta.*
*Traza (2026-12-20): sustituida por D-114: con Opsis no hay sistema de terceros y Foundry es una vista de Openlore; los valores calculados los envía Mythos.*

### D-108 · Los jugadores en la configuración local de Mythos
**Contexto.** D-105 necesita saber qué usuario de Foundry VTT es cada jugador y D-103, su chat de Telegram. D-086 dice que los jugadores y sus personajes tienen su propio dueño, pero ninguna decisión dice cuál.
**Decisión.**
- Los **jugadores** de una campaña, sus **datos de contacto** (usuario en la vista y chat de Telegram) y **qué personaje lleva cada uno** viven en la **configuración local de Mythos**, fuera de la bóveda, como la clave de IA (D-077). En el MVP, es un archivo de configuración de Mythos en la carpeta del usuario, no en `.obsidian/`, que está dentro de la bóveda (D-109).
- No forman parte de la rama de la campaña ni de las contribuciones a la saga (D-059, D-087).
**Consecuencias.** Mythos usa esta correspondencia para leer la tirada del jugador habilitado (D-105), enviarle sus mensajes (D-103) y saber de quién es cada cambio en la vista. Los datos personales no salen del ordenador del DJ. Qué jugador llevó cada personaje no queda en la historia de la campaña; cuando el nivel Immortal de Gens, fuera del MVP, necesite ligar un PJ a su jugador (D-035), habrá que decidir dónde se registra.
*Traza (2026-12-06): en el MVP, la configuración local es un archivo en la carpeta del usuario, fuera de `.obsidian/` (D-109).*

### D-109 · Mythos como plugin de Obsidian en el MVP
**Contexto.** El MVP sirve para probar el concepto completo con el mínimo esfuerzo (D-101). Es un prototipo que no se va a distribuir.
**Decisión.**
- Mythos sigue siendo una aplicación de escritorio (D-006). **En el MVP es un plugin de Obsidian de escritorio** que trabaja sobre la bóveda de la campaña abierta.
- El MVP es un **prototipo que no se distribuye**: ni la tienda de plugins ni el reparto de los módulos y demás binarios condicionan el diseño.
- **Sin terminal interactiva**: el plugin es solo interfaz. Lanza un único proceso, `openlore-host`, con los módulos y la lógica de Mythos, que se encarga también de la transcripción local y de Git, y muestra lo necesario en vistas de Obsidian (ADR 0002, ADR 0005).
- **Interfaz**: el panel de control, la hoja del director y el diario son vistas de Obsidian; las acciones de Mythos son comandos de la paleta.
- **IA**: en el MVP, la API de Claude, llamada desde `openlore-host` con la clave del DJ. El diseño sigue sin atarse a un proveedor (D-077).
- **Secretos**: la clave de la API y el token del bot de Telegram van en la API de secretos de Obsidian, no en la configuración del plugin, que se los entrega a `openlore-host` después de arrancarlo.
- **Puente**: el servidor WebSocket del puente vive en `openlore-host` (D-104); el lado de Foundry es parte de Opsis (D-114).
- **Jugadores**: su configuración es un archivo de Mythos en la carpeta del usuario, fuera de la bóveda (D-108).
**Consecuencias.** La pregunta del stack de escritorio de Mythos sigue abierta para después del MVP. La configuración del plugin está en `.obsidian/`, dentro de la bóveda: la carpeta del plugin queda fuera de Git, pero no todo `.obsidian/`, donde Mythos escribe `types.json` (D-089). Riesgos asumidos en el prototipo: todo funciona solo con Obsidian abierto; la API de secretos es reciente; una nota puede cambiar mientras el DJ la edita, y entonces el núcleo rechaza la escritura y la recalcula sobre el texto nuevo (ADR 0004); Git cambia archivos con la bóveda abierta.
*Traza (2026-12-20): el lado de Foundry del puente es parte de Opsis (D-114).*
*Traza (2027-01-01): el plugin queda como interfaz; los módulos, la lógica de Mythos, las llamadas a la IA y el WebSocket del puente van en un solo proceso en Rust (ADR 0002, ADR 0005).*

### D-110 · Semillas: ideas en bruto en `seminarium/`
**Contexto.** Las ideas del DJ nacen sin forma y tocan a la vez varios módulos (un personaje, un lugar, una trama) y varios niveles: la sesión próxima, un trasfondo que aparecerá mucho más tarde, la conexión entre campañas. Ningún módulo las acoge, y desarrollarlas no debe interferir con lo que está en juego.
**Decisión.**
- Una **semilla** es una nota de texto libre del DJ en la carpeta **`seminarium/`** de la raíz de la bóveda, excepción a D-016. No es un módulo: los módulos no la leen ni la escriben.
- **Códigos.** La rama tiene un código de dos caracteres y la semilla, uno de tres. Se numeran primero en dígitos (`00`–`99`, `000`–`999`), luego en letras latinas minúsculas (`aa`–`zz`, `aaa`–`zzz`) y después en los alfabetos siguientes por orden Unicode, cada uno con su lista cerrada de letras (griego: las 24 minúsculas, sin `ς`), de modo que el orden alfabético coincide con el de creación. Son texto.
- La saga es la rama `00`. Mythos da a cada campaña el código siguiente y lo guarda en `branch` de su nota de campaña (D-086). Las ramas de jugador (D-087) no llevan código. Los códigos solo son únicos en el repositorio del DJ.
- **Nota de semilla**: `seminarium/<rama>/<semilla>_<nombre>.md` (ilustrativo: `seminarium/01/345_cartografa_de_mapas_falsos.md`), con su código en `seed`. Enlaza las entidades que toca con su ruta de destino.
- **Zona de preparación**: la carpeta `seminarium/<rama>/<semilla>/` replica la bóveda con las entidades nuevas y las copias de las existentes, cada una con su ruta de destino (ilustrativo: `seminarium/01/345/pharos/places/villa_del_puerto.md`), que es su `id` (D-053). Las copias las hace Mythos, que guarda en Git el estado del original en ese momento.
- **Ciclo de vida**:
  - **Captura**: se escribe la nota.
  - **Desarrollo**: se trabaja en la zona de preparación, de forma iterativa y sin histórico.
  - **Cristalización**: Mythos fusiona cada copia con su original a tres bandas (el original al copiarlo, el original ahora y la copia; D-087), con los conflictos presentados por entidad, y mueve cada entidad nueva a su destino. La zona se borra y la nota conserva sus enlaces.
  - **Descarte**: se borra la zona de preparación y la nota se conserva con `discarded`.
  - Por lo demás, el estado se calcula: sin enlaces, en captura; con zona de preparación, en desarrollo; con enlaces y sin zona, cristalizada.
- Lo que está en preparación **no aparece en juego**; los originales siguen en juego mientras se desarrollan sus copias.
- La semilla no expresa que una entidad existente deje de existir: si hace falta, el DJ la borra a mano. Que algo muera o se destruya en el mundo es un evento (D-062).
- Las semillas son notas de trabajo del DJ: **no viajan con las contribuciones** (D-055) y `seminarium/` queda **fuera del paquete de distribución** de la saga. La validación no revisa `seminarium/` ni avisa de sus enlaces rotos.
- **Mythos** facilita crear semillas y copiar entidades a su zona de preparación, y es quien las cristaliza y las descarta. Una IA externa que ayude con las semillas solo puede leer: la bóveda y las herramientas de lectura de los módulos.
**Consecuencias.** «Aventura» no forma parte del modelo: saga, campaña y sesión bastan (D-059, D-086). Precisa D-016, D-053, D-086 y D-089. Queda por verificar cómo resuelve Obsidian, dentro de la zona de preparación, los enlaces escritos con la ruta de destino.
*Traza (2026-12-13): `seminarium/` queda fuera del paquete de distribución de la saga.*

### D-111 · Vista de mapa en Mythos (experimental)
**Contexto.** En el MVP, Foundry VTT es el visor de la geometría (D-099, D-101). Se quiere explorar una vista de mapa propia en Mythos sin comprometer el MVP. Mythos no debe depender de Foundry.
**Decisión.**
- Mythos tiene una **vista de mapa experimental, fuera del alcance oficial del MVP**: se puede abandonar en cualquier momento sin afectar a lo demás.
- Representa el modelo de Openlore, no lo que admite Foundry: Foundry muestra lo que pueda; lo demás, Mythos.
- Lee solo la bóveda, a través de Pharos (`geometry`, D-102). No depende de Foundry.
- **Lugares Schematic**: sus planos, con zoom y desplazamiento, y **mapa continuo** entre planos mediante la colocación de cada plano en el de su contenedor (D-099). La continuidad se corta en un contenedor Topological o en un hijo que no se puede colocar.
- **Lugares Topological**: grafo de conexiones con distribución y dibujo propios de Mythos. La distribución inicial es determinista a partir de los `id`; las posiciones que fija el DJ se guardan en el estado local de Mythos, fuera de la bóveda.
- **Mezcla de niveles**: los hijos sin forma van en una bandeja al borde del plano, con sus conexiones en línea discontinua. En el grafo, los hijos con plano llevan una marca y se entra en su plano con doble clic. Unas migas de pan muestran la cadena de contenedores.
- **Muros**: sus tramos, con sus aberturas (D-119).
- **Conexiones**: con Path, su trazado. Sin él y con forma en los dos extremos, una recta discontinua entre sus centros. En otro caso, solo en el grafo.
- **Personajes**, según el nivel: en Topological, una marca sobre el nodo de su lugar; en Schematic, en el punto de su ubicación (D-121) o, si no lo tiene, en la chincheta o en el centro de la forma del lugar, o en su última `x`, `y` de **Moves** si la escena los tiene (D-106, D-160); en tránsito, sobre el trazado o la arista de la conexión, en la proporción del tiempo transcurrido sobre la duración de Travel. Los PJ, por su relación de ubicación (D-112); los PNJ, por su posición calculada (D-032), salvo que tengan una ubicación vigente (D-121).
- **Interacción**: clic en un elemento abre su nota en una pestaña nueva.
**Consecuencias.** Corrige D-099 (colocación de planos) y D-102 (lectura de geometría). Si se abandona la vista, la colocación queda como dato sin uso hasta el visor propio de Mythos.
*Traza (2026-12-22): la vista dibuja también los muros (D-119).*
*Traza (2026-12-23): los personajes se dibujan en el punto de su ubicación, si lo tiene (D-121).*
*Traza (2026-12-31): las posiciones durante la escena salen de Moves de la escena de Chronicon (D-160).*

### D-112 · Posición de los PJ: relación de ubicación en Nexus
**Contexto.** La posición de un PNJ se calcula a partir de su agenda y no es canónica (D-032); la de un PJ no estaba modelada.
**Decisión.**
- Cada PJ tiene una relación estructural de Nexus de tipo `location` (nombre provisional), con las posiciones `occupant` (el personaje) y `reference` (el lugar u otra referencia, D-121).
- Moverse es dar de baja el lugar y dar de alta el nuevo, mediante un evento (D-062). El historial de la relación es el recorrido del personaje.
- En tránsito, el participante en `reference` es la conexión (D-094). La posición sobre ella se calcula con el momento de salida y la duración de Travel; no se guarda.
- Durante una escena, la posición fina es la última `x`, `y` de **Moves** de la escena (D-106, D-160). La relación da el lugar y la posición inicial y, al terminar la escena, se actualiza con la última (D-121).
- Un grupo que viaja junto: una relación por PJ, movidas por el mismo evento.
- `location` es una plantilla de tipo de serie que Mythos copia al crear la saga, como las de parentesco (D-092).
- Un PNJ solo la tiene si el DJ fija su posición; si no, se calcula (D-032, D-121).
**Consecuencias.** Precisa D-032. D-121 extiende la relación a objetos, inventarios y PNJ, y añade la posición precisa.
*Traza (2026-12-23): la posición `place` pasa a llamarse `reference`; se resuelve el caso del PNJ cuya posición fija el DJ; la relación se actualiza al terminar una escena con tablero (D-121).*
*Traza (2026-12-31): la posición fina durante la escena está en Moves de la escena de Chronicon (D-160).*

### D-113 · Opsis: sistema de juego propio para Foundry VTT
**Contexto.** D-103, D-104 y D-107 suponen un sistema de Foundry VTT de terceros para cada juego (para Daggerheart, el de Foundryborne). Adaptarse a él obliga a separar los valores que calcula el sistema, desactivar sus automatismos y validar sus campos, y deja el puente con Mythos atado al modelo y al ritmo de otros.
**Decisión.**
- **Opsis** es un sistema de juego propio para Foundry VTT, hecho desde cero. En el MVP sustituye a los sistemas de Foundry de terceros.
- Es **genérico**: sirve de puente entre varios sistemas de juego dentro de Foundry y Openlore. No es solo de Codex: muestra datos de varios módulos (ilustrativo: contadores de Codex, personajes de Gens, criaturas de Census, planos de Pharos, lo no restringido de Vigil).
- **Principio de representación** (como en D-111): la entidad de Openlore es la fuente de verdad y Opsis la representa como puede; lo que no se puede representar se queda en Mythos. Los PNJ de Gens son personajes con nombre e importancia en Openlore, se representen como se representen en Foundry.
- En el MVP se representan los **PJ** y, cuando interesa, **PNJ de Gens y criaturas de Census** (D-115). De Foundry a Openlore solo llegan las tiradas, los movimientos de los tokens y los cambios en los contadores que Opsis habilita a los jugadores (D-103, D-114, D-143).
- Puede reutilizar piezas de sistemas de código abierto con licencia compatible (ilustrativo: Foundryborne, MIT) sin heredar su modelo.
- El nombre viene de la *opsis* de la *Poética*, lo que se ve, de la misma familia que Mythos y Epos.
**Consecuencias.** D-107 queda sustituida (D-114). El encaje de Opsis lo fija D-114; qué hace en el prototipo, D-115; las tiradas, D-116.
*Traza (2026-12-20): los PNJ y las criaturas solo llegan a Foundry cuando interesa (D-115); de Foundry solo vuelven tiradas, movimientos y los campos habilitados (D-114); los abiertos se resuelven en D-114 a D-116.*
*Traza (2026-12-29): Opsis muestra contadores, no la hoja (D-143).*

### D-114 · Encaje de Opsis: pieza propia y vista de Openlore
**Contexto.** D-113 deja abiertos el encaje de Opsis en la arquitectura (parte de Mythos o pieza propia) y su relación con el puente de D-104 y D-109 y con Epos.
**Decisión.**
- Hay **dos variantes** de juego, excluyentes: **Mythos con Epos** y **Mythos con Foundry VTT y Opsis**. En el MVP solo existe la segunda (D-101); después del MVP existirán las dos. Se puede cambiar de variante entre sesiones: el estado de la saga vive en la bóveda, no en la variante.
- **Opsis es una pieza propia**, como Mythos y Epos: un sistema de juego de Foundry que es cliente de Mythos. No forma parte de Mythos.
- **Foundry es una vista de Openlore.** Openlore es el sistema y la fuente de verdad: Opsis muestra lo que le envía Mythos y no tiene mecánicas ni automatismos propios. Las mecánicas de Foundry se incorporan poco a poco y solo las que interesen.
- **Mythos dirige todo en Foundry.** Foundry solo se usa en sesión, con Mythos conectado; los jugadores no lo abren entre sesiones. Foundry no es editor de nada: los cambios se hacen en Mythos y Opsis actualiza la vista.
- **Los jugadores no cambian libremente nada en Foundry.** Opsis puede habilitar a un jugador para cambiar algún contador (D-143), normalmente bajo el mandato de Mythos; lo demás es de solo lectura. Los cambios habilitados se registran como dice D-103.
- **Opsis no calcula.** Los valores calculados los da Codex y se ven en Mythos.
- **Sin hoja de personaje**: Opsis muestra el token, el estado de la campaña y los contadores que indica Codex (D-143).
- **El módulo puente forma parte de Opsis** (D-104): un solo paquete de Foundry. Solo el cliente del DJ habla con Mythos; lo que sale del cliente de un jugador (ilustrativo: el botón de una tirada, D-116) llega a Mythos a través de Foundry y del cliente del DJ.
**Consecuencias.** Corrige D-101 (después del MVP, dos variantes), D-103 (solo los campos habilitados) y D-104 (el puente es parte de Opsis). Sustituye a D-107: sin sistemas de terceros, no hay correspondencia que declarar. Para las peticiones entre clientes, Foundry ofrece desde la v13 consultas entre usuarios (`CONFIG.queries`, `User#query`). Corrige también D-099 (Foundry deja de ser el editor de la geometría) y D-104 (sin cambios entre sesiones). La ficha de Opsis está en `aplicaciones/opsis.md`. Los contadores de Daggerheart los fija D-158.
*Traza (2026-12-21): se puede cambiar de variante entre sesiones; Mythos dirige todo en Foundry, que solo se usa en sesión y no es editor de nada; Opsis puede habilitar valores a un jugador bajo el mandato de Mythos; ficha propia.*
*Traza (2026-12-21): la presentación de la hoja la declara el paquete de reglas de forma neutral (D-071); los valores habilitables se deciden al diseñar la hoja de Daggerheart.*
*Traza (2026-12-29): Foundry no muestra la hoja de personaje ni los valores calculados, solo contadores; el contrato entre Mythos y Opsis lo fija D-143.*
*Traza (2026-12-30): los contadores de Daggerheart los fija D-158.*

### D-115 · Opsis en el prototipo
**Contexto.** D-113 deja abierto qué hace Opsis en el prototipo y qué datos toma de cada módulo.
**Decisión.**
- **Lo mínimo imprescindible**: Foundry es una vista (D-114). Lo demás se añade cuando interese.
- **Actores**: los PJ. Un PNJ de Gens o una criatura de Census solo llega a Foundry cuando interesa representarlo (ilustrativo: en una batalla): Mythos ofrece añadirlo en el momento y solo entonces se crea su actor.
- Cada actor guarda en sus *flags* el `id` de su **entidad** de Gens o Census; Mythos llega a su hoja mecánica por la entrada de Census, que es su titular (D-154).
- **Contadores** de cada personaje (D-143), en lugar de su hoja.
- **Estado de la campaña** (D-072; ilustrativo: el Miedo de Daggerheart): visible para todos en Foundry. Mythos lo envía cuando cambia.
- **Imágenes**: Mythos sube a Foundry los retratos y los fondos de `attachments/` bajo demanda, durante la partida (D-100).
- **Geometría**: Mythos la sube con Opsis bajo demanda y de forma automática (D-099).
- **Fuentes de luz**: Mythos envía las del lugar, con su estado y su punto, y Opsis las dibuja (D-122).
- **Ocultación estricta** (D-052): a Foundry no llega nada restringido ni oculto por `conceals`. Si Foundry no permite mostrar algo a un solo usuario sin que llegue a los demás, no se muestra en Foundry. En el prototipo, Opsis no muestra información de Vigil; lo restringido sigue llegando por Telegram (D-103).
**Consecuencias.** Corrige D-104 (el actor guarda el `id` de la entidad, no el de la hoja), D-113 (PNJ y criaturas solo cuando interesa) y D-099 (subida de la geometría). Queda por comprobar en la implementación la subida de archivos a Foundry alojado en la nube.
*Traza (2026-12-23): se añaden las fuentes de luz (D-122).*
*Traza (2026-12-29): los contadores sustituyen a la hoja (D-143).*
*Traza (2026-12-30): la hoja se encuentra por su titular (D-154).*

### D-116 · Tiradas con Opsis
**Contexto.** D-105 supone un sistema de Foundry de terceros: el DJ dice al jugador qué tirada hacer, el jugador tira libremente y Mythos busca su última tirada. Con Opsis (D-113, D-114), Mythos puede ordenar las tiradas.
**Decisión.**
- **Todas las tiradas las ordena Mythos**: no hay tiradas libres en Foundry. Así no divergen los módulos y lo que pasa en Foundry.
- **Tirada de un jugador**: cuando el DJ acepta la tirada en Mythos, Mythos envía al cliente del jugador un botón con la propuesta de resolución: la tirada y sus modificadores. El jugador solo pulsa el botón: los dados se lanzan en Foundry, con su animación, y se muestran en el chat. Mythos lee de Foundry el valor de cada dado, Codex resuelve y Mythos ordena las escrituras (D-144, D-145).
- **Tirada del DJ** (ilustrativo: un adversario): la ordena el DJ desde Mythos, con Codex, y se ejecuta en Foundry para que se vea en el chat. Si es oculta, la lanza Codex y no llega a Foundry (D-143).
- **Resultado**: cuando Codex resuelve, Mythos envía al chat su texto (ilustrativo, en Daggerheart: con Esperanza o con Miedo). Opsis no lo interpreta.
- **Ajustes del jugador**: los declara de palabra y el DJ los introduce en Mythos, como parámetros de la acción o al aceptar la tirada (D-149). La excepción es gastar un contador (ilustrativo: la Esperanza): el DJ lo habilita y el jugador lo cambia en Foundry (D-144). La ayuda de otro personaje va en `participants` (D-070). Las mecánicas sencillas no tienen un flujo propio en Opsis ni en otra parte del sistema.
- El origen de los dados en el registro de la resolución es `view` (D-165).
**Consecuencias.** Corrige D-105: desaparecen el aviso del DJ al jugador, la búsqueda de la última tirada y el aviso de fórmula distinta. Opsis no conoce la tirada de ningún juego: recibe dados genéricos, con su etiqueta y su color (D-143).
*Traza (2026-12-21): el jugador lanza los dados en Foundry, con su animación; Mythos lee de Foundry el resultado, también la Esperanza y el Miedo, y actualiza Codex y los demás módulos afectados.*
*Traza (2026-12-29): Opsis recibe dados genéricos y no implementa la tirada de ningún juego; el resultado lo envía Mythos después de resolver Codex; los contadores se gastan en Foundry; las tiradas ocultas las lanza Codex (D-143, D-144).*
*Traza (2026-12-30): los ajustes son parámetros o elecciones (D-149).*
*Traza (2026-12-31): el registro de la resolución está en Codex (D-165).*

### D-117 · Codex en el prototipo: aplazamientos
**Contexto.** Codex tiene preguntas abiertas que no hacen falta resolver para el prototipo (D-071, D-072).
**Decisión.**
- Las **reglas propias de una campaña** son paquetes de extensión (D-166) y entran en el prototipo.
- **Un personaje en dos campañas** con paquetes de reglas distintos: aplazado.
**Consecuencias.** Cómo se añaden las reglas de una campaña lo fija D-166. Sigue abierto el personaje en dos campañas.
*Traza (2026-12-30): el diseño de las reglas de una campaña lo fija D-147.*
*Traza (2026-12-31): las reglas propias de una campaña entran en el prototipo como paquetes de extensión (D-166).*

### D-118 · Openlore no depende de Foundry VTT; magnitudes en unidades del SI
**Contexto.** Al diseñar Opsis (D-113, D-114) y los muros, varias decisiones habían tomado formas de Foundry VTT como modelo de Openlore (posiciones en píxeles, importación del JSON de una escena).
**Decisión.**
- **El diseño de Openlore nunca depende de Foundry VTT.** Foundry solo le importa a Opsis, que traduce el modelo de Openlore a Foundry. Lo que es propio de Foundry (píxeles, tipos de muro, puertas secretas, nombres de los elementos de una escena) es un detalle de la vista que resuelve Opsis.
- **Las magnitudes van en unidades del SI** en todos los módulos: metros, litros… Los píxeles son vista y no se guardan en ningún módulo; la traducción de metros a píxeles es de Opsis.
**Consecuencias.** Corrige D-072, D-099 y D-106: las coordenadas del plano y las posiciones del tablero pasan a metros, y se quita la importación del JSON de Foundry. Los límites en píxeles de los adjuntos (D-100) son del archivo de imagen, no medidas del mundo. Opsis nunca sube como puerta secreta de Foundry un tramo cuya conexión está oculta, por la ocultación estricta (D-115).

### D-119 · Muros
**Contexto.** Un lugar Schematic tiene su forma (D-099), pero el modelo no recogía los límites que impiden el paso o la vista ni de qué están hechos. Es un hueco de Pharos, que faltaría con cualquier vista; apareció al diseñar Opsis.
**Decisión.**
- **Muro** (`wall`): cualquier límite que impide el paso o la vista (ilustrativo: una pared, una muralla, la roca de una cueva, un acantilado, un seto, una empalizada). Es de Pharos, no de Inventarium.
- **Dónde vive**: en la nota del lugar que tiene el plano, en la sección **Walls**, una línea por tramo, con coordenadas `x,y` en metros de ese plano (D-099, D-118). Un muro va en el plano donde separa lugares hermanos, o un lugar del espacio abierto; la validación no comprueba duplicados en el MVP.
- **Tipos de línea**: `wall`, un muro; `door`, una abertura con puerta, que enlaza su conexión (la puerta es la barrera de Inventarium de esa conexión, D-094); `passage`, un vano sin puerta, que enlaza su conexión. Un `wall` puede enlazar una conexión: es un muro con identidad o estado (ilustrativo: que se puede derribar, o secreto), que se puede pasar cuando la conexión es transitable.
- **Propiedades del tramo**, opcionales: `name`, único en el plano, para ubicar algo respecto a él (D-121); `material` (vocabulario libre de la saga); `labels` (etiquetas estáticas del tramo); `thickness` y `height`, en metros; `blocks`, lo que impide, entre `passage`, `sight` y `sound` (por defecto, las tres; en un `door`, prevalece el estado de su barrera, D-120); `one_side`, `left` o `right`, el lado desde el que el tramo no impide nada, según el sentido de sus puntos (ilustrativo: una aspillera, un desnivel que se salta hacia abajo); `connection`, la conexión enlazada. Son hechos físicos, no reglas (D-011).
- **Estado**: un muro sin conexión es estable y no tiene etiquetas dinámicas. Lo que cambia (derribarse, dañarse, ocultarse) va en su conexión: `access`, `condition` y `conceals` de Vigil (D-052, D-098).
- **Niveles**: solo hay muros en lugares Schematic. En Topological, el material de los muros queda como etiqueta o descripción del lugar.
- Los muros son independientes de Shape: un muro puede seguir el borde de una forma o no, y una forma puede no tener muros.
**Consecuencias.** Corrige D-098 (los muros no son rasgos fijos), D-099 (los muros pasan a la bóveda), D-018 (los muros dejan de ser una excepción), D-102 (`geometry` devuelve los muros) y D-111 (la vista los dibuja). La subida a Foundry incluye los muros y la traducción es de Opsis (D-118).
*Traza (2026-12-23): los tramos pueden tener `name` (D-121); en un `door`, prevalece lo que impide el estado de su barrera (D-120).*

### D-120 · Estados de los objetos
**Contexto.** D-034 da estados a los objetos de nivel 3 y D-089 dejó pendiente su formato. D-094 necesita saber qué estados dejan pasar.
**Decisión.**
- **States**: una línea por estado, con su nombre (vocabulario libre) y sus propiedades opcionales:
  - `light`: la luz que da (D-122).
  - `blocks`: lo que impide si el objeto es una barrera, con los valores de D-119. Sin ella, no impide nada.
- El estado vigente va en la etiqueta dinámica reservada `state`, en **Labels**; sus cambios, en **History**, con su evento.
- **Transitions** es opcional; su formato lo fija D-123. Sin ella, el DJ cambia el estado libremente, mediante un evento.
- Un objeto puede representar un **conjunto** (ilustrativo: las antorchas de una sala), con un solo estado y una sola ubicación. Para tratarlos por separado, se singularizan.
- Las herramientas de Inventarium las fija D-124.

Ilustrativo:

```markdown
## States
- closed | blocks: passage, sight, sound
- open
```

**Consecuencias.** Una barrera deja pasar si su estado no incluye `passage` en `blocks`; su estado prevalece sobre el `blocks` del tramo `door`. Corrige D-034, D-089, D-094 y D-119.
*Traza (2026-12-24): el formato de Transitions y la ejecución de sus efectos los fija D-123; el catálogo, D-124.*

### D-121 · Ubicación
**Contexto.** D-112 ubica solo a los PJ, y solo en un lugar o una conexión. Los objetos no tienen posición y una ubicación no siempre se expresa con coordenadas de un plano.
**Decisión.**
- La relación estructural `location` de Nexus vale para PJ, PNJ, objetos con `id` e inventarios. Posiciones: `occupant`, lo que se ubica, y `reference`, aquello respecto a lo que se ubica: un lugar, una conexión, un objeto, un personaje, una criatura o un conjunto (D-162).
- La sección opcional **Spot**, de una línea, precisa la ubicación:
  - Modo: `held`, `worn`, `attached`, `in`, `on` o `under` (D-162).
  - `part`: texto libre.
  - `wall`: el `name` de un tramo de Walls. Se busca en el plano del lugar y, si no está, en el de su contenedor.
  - `x`, `y`, `z`: en metros; `z` es la altura.
- Sin Spot, solo se sabe que está ahí; el resto lo interpreta el DJ.
- **Origen**: en un plano, la esquina inferior izquierda, con `y` hacia arriba. En un muro o un objeto se mide desde la izquierda, visto de frente; un valor negativo mide desde el extremo contrario.
- **Cadena**: el lugar se calcula siguiendo las referencias, sin ciclos. Lo ubicado respecto a algo se mueve con ello.
- **Inventarios**: `inventory` sigue siendo obligatorio (D-034). El inventario se ubica con `location`; la del objeto es opcional y solo precisa. Sin ella, el objeto está donde su inventario. Al cambiar de inventario, el mismo evento cierra o cambia su ubicación. Si se contradicen, la validación avisa, sin bloquear.
- **PNJ**: su posición se calcula por su agenda o, sin ella, por su residencia (D-032, D-136), salvo que tenga una ubicación vigente, que prevalece. Al cerrarla, vuelve el cálculo desde ese lugar.
- **Escena**: durante la escena mandan los movimientos de su sección **Moves** (D-106, D-160). La ubicación da la posición inicial y, al terminar, un evento la actualiza con la última.
- **Reparto**: Nexus guarda; Pharos calcula el lugar y el punto en el plano. Lo ubicado respecto a un objeto toma el punto de ese objeto. Sin coordenadas, se usa el centro del lugar.
- Catálogo, nombres provisionales: `nexus.locate(occupant, reference, spot?)`, como efecto, que mueve o crea la relación; `pharos.position(entity)` y `pharos.occupants(place)`, de lectura.

Ilustrativo, una antorcha cuya referencia es una sala:

```markdown
## Spot
- attached | wall: north | x: 1.5 | z: 2
```

**Consecuencias.** Corrige D-032, D-091, D-093, D-099, D-102, D-111, D-112 y D-119, que añade `name` a los tramos. Dónde está algo no dice de quién es: la propiedad y la posesión están en `ownership` (D-161); el porte y el uso, en el Spot (D-162).
*Traza (2026-12-27): un PNJ sin agenda ni ubicación está en su residencia (D-136).*
*Traza (2026-12-31): durante la escena mandan los movimientos de la escena de Chronicon (D-160).*
*Traza (2026-12-31): modos `held` y `worn`, referencia a criaturas y conjuntos (D-162); la posesión, en `ownership` (D-161).*

### D-122 · Luz
**Contexto.** D-099 dejó las luces solo en Foundry hasta modelar las fuentes de luz, y D-098 dejó `light` fuera del MVP.
**Decisión.**
- **Fuente de luz**: objeto de nivel 3 con algún estado con `light`. Un objeto de nivel 1 nunca da luz: para encenderlo, el DJ lo singulariza.
- **Intensidad**, cualitativa: `dim` (solo lo inmediato), `moderate` (parte de una sala), `bright` (una sala entera).
- **Luz ambiental**: etiqueta dinámica reservada `light` de los lugares de Pharos, con esa escala más `dark`. La pone el DJ; no se calcula a partir de las fuentes ni se hereda. Sin ella, la interpreta el DJ.
- La iluminación total de un lugar no se guarda ni se calcula.
- Una fuente cuenta en el lugar donde está, también si la lleva un personaje.
- Mythos reúne las fuentes, su estado y su punto. Opsis las dibuja y decide metros y aspecto; la de un personaje sigue a su token.
- Si un muro deja pasar la luz lo interpreta el DJ: no se modela.
- La falta de luz no oculta nada: `conceals` modela una intención de ocultar (D-052).
- **Fuera del MVP**: el consumo de las fuentes.

Ilustrativo:

```markdown
## States
- lit | light: moderate
- unlit
```

**Consecuencias.** Corrige D-018 (desaparece la excepción de las luces), D-098, D-099 y D-115. Si Codex usa la oscuridad como modificador (D-071), lee solo la luz ambiental; el DJ lo ajusta al aceptar la tirada.

### D-123 · Transiciones de los objetos
**Contexto.** D-120 fijó los estados y dejó abiertos el formato de Transitions y quién ejecuta sus efectos en otros módulos (D-034).
**Decisión.**
- **Transitions**: una línea por transición, con su nombre, su origen y su destino. El origen es un estado, varios separados por comas o `any`; el destino puede ser el mismo estado. Debajo, una línea por condición (`if`) y por efecto (`do`), en el lenguaje común (D-083). Se deben cumplir todas las condiciones.
- **`actor`**: referencia de contexto a quien provoca la transición. Para el enrutador, es quien viaja; sustituye a `traveller`.
- **Lanzarla**: la lanza el DJ o el efecto de un evento, nunca ella sola en el MVP.
- **Condiciones**: no obligan al DJ. Mythos avisa si alguna no se cumple y él decide. Una condición en prosa es una nota para el DJ.
- **Tiradas**: no son condiciones. La tirada sigue el flujo de D-105 y, según el resultado, el DJ lanza la transición.
- **Ejecución**: Inventarium comprueba la transición y devuelve sus efectos, sin tocar otros módulos. Mythos los muestra al DJ y, si acepta, los aplica en un mismo evento junto con el cambio de estado: todos o, si alguno no es válido, ninguno.
- **Encadenadas**: una transición puede lanzar otra como efecto. Cada una se lanza como mucho una vez por evento.
- Un efecto no crea entidades: lo que aparece se prepara antes y el efecto lo ubica (`nexus.locate`) o lo revela (`vigil.grant_knowledge`).
- **Enrutador**: una barrera que impide el paso es transitable si una sucesión de transiciones lleva a un estado que deja pasar y el viajero cumple todas sus condiciones. Para él sí obligan, y una condición en prosa no se cumple. Sin transiciones, la barrera no se abre. Una barrera que el viajero no puede abrir es un bloqueo temporal: la ruta más corta la señala y la alternativa la evita (D-095).

Ilustrativo:

```markdown
## Transitions
- unlock: locked → closed
  - if: inventarium.has(actor, [[inventarium/objects/llave]])
- open: closed → open
- force: locked, closed → broken
  - if: forzar la puerta
  - do: inventarium.trigger([[inventarium/objects/alarma]], ring)
```

**Consecuencias.** Corrige D-034 (ni las tiradas ni la posesión en Nexus son condiciones), D-083 y D-095 (`actor` en lugar de `traveller`; varias transiciones seguidas) y D-120. Queda para después del MVP que Mythos avise cuando se cumplen las condiciones de una transición.
*Traza (2026-12-31): lo que deja de ser condición es la posesión como mecanismo propio de la máquina de estados; las consultas del lenguaje común, también `nexus.owns` y `nexus.possesses` (D-161), sí se pueden usar en las condiciones de una transición.*

### D-124 · Catálogo MCP de Inventarium
**Contexto.** D-083 dejó abierto el catálogo de cada módulo, y D-120 adelantó dos herramientas de Inventarium.
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura:
  - `inventarium.state(object)`.
  - `inventarium.label(object, name)` e `inventarium.labeled(object, label)`.
  - `inventarium.has(being, object)`: si el ser (personaje, criatura o conjunto) lleva el objeto, en un inventario del que es poseedor efectivo (D-161) o ubicado en él, siguiendo la cadena de D-121. No mira de quién es. Solo reconoce objetos con `id`, no líneas de nivel 1.
  - `inventarium.uses(being, object)`: si lo tiene en uso, con ubicación directa `held` o `worn` (D-162).
- **Herramientas de escritura usables como efectos**:
  - `trigger(object, transition)`: lanza la transición, con sus efectos.
  - `set_state(object, state)`: cambia solo el estado, sin condiciones ni efectos.
  - `set_label(object, name, value)`.
  - `move(object, inventory)`: en el mismo evento, Mythos cierra o cambia su ubicación (D-121).
  - `add_item(inventory, name, quantity?)` y `remove_item(inventory, name, quantity?)`: líneas de nivel 1.
- **Herramientas de operación**, para Mythos y el DJ:
  - `create_inventory`, `create_object` y `edit_object`.
  - `singularize(inventory, name)`: da de baja la línea y crea el objeto en el mismo inventario.
- **Consultas de lectura**, para Mythos y la IA:
  - `contents(inventory)`: líneas y objetos, con su estado.
  - `gear(being)`: lo que lleva encima, con su modo, su `part` y si está en uso (D-162).
  - `transitions_of(object, actor?)`: las transiciones posibles desde el estado actual y, con `actor`, qué condiciones cumple.
- Toda escritura se aplica mediante un evento (D-062). La IA solo recibe las consultas de solo lectura (D-078).

**Consecuencias.** Cierra el catálogo de Inventarium que dejaba abierto D-083. Corrige D-120, cuyas herramientas pasan a este catálogo.
*Traza (2026-12-31): `has` acepta cualquier ser y mira el poseedor efectivo; se añaden `uses` y `gear` (D-162).*

### D-125 · Nota de la insignia
**Contexto.** D-036 define las insignias y D-089 dejó pendiente su formato. Un personaje de larga duración puede tener cientos: una sección en su nota no es escalable.
**Decisión.**
- **Una nota por insignia**, en `gens/badges/<personaje>/`. Su nombre es único dentro del personaje.
- **Propiedades**:
  - `holder`: el personaje.
  - `type`: el tipo de insignia (D-036).
  - `grade`: su nivel, 1, 2 o 3. Lo escribe Gens según el tipo. Las de Arc no lo tienen (D-129).
  - `when`, o `when_from` y `when_to` si es impreciso: el momento vivido, en vectums de la saga. Mythos propone el de la escena; puede ser anterior a la campaña.
  - `consumes`, opcional: las insignias que gastó para obtenerse.
  - `about`, opcional: las entidades de las que trata, incluido el evento de Chronicon.
- **Descripción** obligatoria, en el cuerpo: cuenta la experiencia del personaje y se entiende sin abrir los enlaces.
- **History**: una sola línea, con el evento en que se concedió. El evento vivido va en `about`.
- `consumes` va en la insignia nueva; cuáles están gastadas se calcula.
- Una vez concedida, no cambia, salvo las erratas que corrija el DJ a mano.
- **Subcarpetas de Gens**: `gens/characters/`, con las notas de los personajes, y `gens/badges/<personaje>/`. Si el personaje se renombra, Mythos renombra también su carpeta de insignias y corrige los `id`.

Ilustrativo:

```markdown
---
id: gens/badges/orrik_de_issardi/la_defensa_del_puente
aliases:
  - La defensa del puente
holder: "[[gens/characters/orrik_de_issardi]]"
type: merit
grade: 2
when: 12500
consumes:
  - "[[gens/badges/orrik_de_issardi/primera_guardia]]"
  - "[[gens/badges/orrik_de_issardi/el_paso_nevado]]"
about:
  - "[[chronicon/events/caida_del_puente]]"
---
# La defensa del puente

Contuvo el asalto hasta que cruzó el último refugiado.

## History

| event | change |
|---|---|
| [[chronicon/events/reparto_de_insignias]] | granted |
```

**Consecuencias.** Corrige D-036, D-065 y D-089. La insignia es una nota autosuficiente que no cambia, así que se puede acuñar tal cual como SBT (D-035).
*Traza (2026-12-25): las insignias de la familia Arc no tienen `grade` (D-129).*

### D-126 · Concesión de insignias en el MVP
**Contexto.** Las insignias las mostraba Epos, que está fuera del MVP (D-101). Además, algunas describen algo que también está en la hoja mecánica (ilustrativo: un Talent y una habilidad).
**Decisión.**
- El jugador propone y el DJ concede en Mythos, mediante un evento en la escena en curso (D-062, D-079).
- **Coherencia con Codex**, cuando hay una conexión lógica y a discreción del DJ: al conceder una insignia, Mythos ofrece el cambio en la hoja mecánica; al mejorar una habilidad en la hoja, ofrece la insignia. Mythos no sabe qué es una habilidad: Codex le indica qué intenciones han mejorado (D-155). Si el DJ acepta, ambos van en el mismo evento. Nunca bloquea.
- **Entrega**: Mythos envía al jugador por Telegram el nombre, el tipo, el nivel y la descripción de la insignia, nunca sus enlaces, que pueden llevar a algo oculto (D-103).
**Consecuencias.** Corrige D-103. Una vista de las insignias en Opsis queda para después.
*Traza (2026-12-30): Codex indica qué intenciones han mejorado (D-155).*

### D-127 · Nota del personaje
**Contexto.** Quedaban abiertas las secciones de la nota del personaje. Cada juego de rol trae sus propios ganchos y motivaciones en su hoja, y pedirlos otra vez en Gens duplicaría el trabajo del jugador. Además, nada en la nota distinguía un PJ de un PNJ, aunque de ello depende si una escena está en cámara (D-079) y qué personajes deben tener ubicación (D-112).
**Decisión.**
- **Criterio**: Gens guarda lo que no depende de las reglas del juego: la identidad del personaje y su recorrido vital, descrito en insignias (D-036). Los ganchos, las motivaciones y el trasfondo que pida un sistema van en su hoja de Codex (D-011, D-072), como texto que lee el DJ y que la vista no muestra (D-155).
- **Propiedades**: las comunes (`detail`, `label_detail`, `labels`) y `kind`, obligatoria: `pc` o `npc`. El DJ puede cambiarla. Quién lleva cada PJ sigue en la configuración local de Mythos (D-108).
- **Descripción**: libre y opcional. En un PNJ puede recoger lo que ayude a interpretarlo con cualquier sistema.
- **Secciones**: solo **Labels** e **History**. Ninguna que haya que rellenar.
- **Recorrido vital**: las insignias del personaje ordenadas por su momento. Se calcula y no se guarda en la nota (D-065). Un momento anterior a la campaña es una insignia con un `when` anterior.
**Consecuencias.** Corrige D-089. Cómo se visualiza el recorrido vital se decide al diseñar Mythos y Epos.
*Traza (2026-12-30): se precisa dónde se lee el trasfondo (D-155).*

### D-128 · Creación de un personaje
**Contexto.** D-026 encargaba a la herramienta de Gens crear también la entrada de Census, pero cada módulo solo escribe en su carpeta (D-016). Además, cada campaña puede jugar la saga con reglas distintas (D-071): el trasfondo que solo está en una hoja de Codex se pierde al cambiar de sistema.
**Decisión.**
- La dirige el **DJ**, y **Mythos la orquesta** mediante un evento, todo o nada: la entrada de Census si no existe, la nota de Gens y la relación de Nexus entre ambas.
- Esa relación es estructural, de tipo `same_being`, con las posiciones `creature` y `character`. Hay una por personaje y no se cierra nunca. Es una plantilla de tipo de serie, que Mythos copia al crear la saga, como `location` (D-112).
- **Nombre**: el de un PNJ lo propone Cultus (D-026); el de un PJ lo escriben el jugador y el DJ.
- **Trasfondo**: lo relevante de la hoja de Codex se convierte en hechos de Openlore, que no dependen del juego:

| En el trasfondo | En Openlore |
|---|---|
| Algo que se sabe o se oculta | `intel` de Vigil, con quién la conoce |
| Un asunto por resolver | Trama de Chronicon |
| Un vínculo, conflicto o tensión | Relación de Nexus |
| Un momento vivido | Insignia Experience, con un `when` anterior |

- Las notas de color se quedan en la hoja. Qué es relevante lo decide el DJ.
- Con IA, Mythos sugiere esos hechos a partir de la hoja y el DJ los acepta, edita o descarta (D-076). Sin IA, los crea el DJ. Puede hacerse por partes, también después de crear el personaje.
- Si la hoja cambia después, los hechos no cambian solos: en la historia mandan los hechos de Openlore.
**Consecuencias.** Corrige D-026. La herramienta que crea la entrada de Census es `create_creature` (D-141).
*Traza (2026-12-27): la herramienta de Census la fija D-141.*

### D-129 · Prologue y Epilogue
**Contexto.** Las insignias cuentan momentos sueltos y ninguna daba contexto a la llegada de un personaje a una campaña ni contaba su final. Un personaje puede volver a utilizarse en el futuro, así que su historia no debe cerrarse para siempre.
**Decisión.**
- **Arc** es la tercera familia de insignias (D-036), con dos tipos: `prologue` y `epilogue`. No tienen `grade`, no consumen nada y no se pueden consumir.
- **Prologue**: se concede en la primera sesión del personaje en una campaña y da contexto a su llegada. Si se incorpora más tarde, en la suya.
- **Epilogue**: se concede cuando termina su papel, por fin de campaña, retirada o muerte.
- Un personaje puede tener varios pares. Un **arco** es lo que queda entre los dos: se calcula por el momento de cada insignia y no se guarda.
- Tras un Epilogue, no recibe insignias hasta un nuevo Prologue. Lo vivido entre ambos se puede contar después, con su propio `when`.
- Son opcionales y a discreción del DJ, como todas. Mythos las ofrece en su momento y avisa si falta la pareja, sin bloquear.
- No elevan al personaje a Distinguished (D-035): si lo hicieran, todo PJ alcanzaría ese nivel en su primera sesión.
**Consecuencias.** Corrige D-035, D-036, D-038 y D-125. Queda abierto cómo pasa un personaje de una campaña a la siguiente: cada campaña es una rama de la saga (D-059) y lo jugado solo vuelve como contribución (D-056, D-087).

### D-130 · Muerte de un personaje
**Contexto.** Ninguna decisión decía cómo se registra la muerte de un personaje.
**Decisión.**
- Etiqueta dinámica reservada **`life`**, con `alive` y `dead`, en la nota de Gens (D-030). Sin ella, está vivo. La cambia un evento, también para volver a la vida.
- Codex no la cambia por su cuenta: quedarse sin puntos de vida no es morir hasta que lo decide el DJ.
- Al registrar la muerte, Mythos recuerda al DJ lo que puede quedar pendiente: Epilogue, dónde está el cuerpo, relaciones por cerrar, posesiones y heredero. Nada es automático.
- El **heredero** de Legacy consta como una relación narrativa de Nexus (D-038).
**Consecuencias.** Corrige D-038. Si las criaturas usan la misma etiqueta y qué pasa con las que tenían al recibir el foco lo fija D-139.
*Traza (2026-12-27): la pregunta abierta sobre las criaturas la cierra D-139.*

### D-131 · Catálogo MCP de Gens
**Contexto.** D-083 dejó abierto el catálogo de cada módulo.
**Decisión.** Nombres provisionales.
- **Consultas para condiciones**, de solo lectura:
  - `gens.label(character, name)` y `gens.labeled(character, label)`.
  - `gens.alive(character)`: si está vivo (D-130).
- **Herramienta de escritura usable como efecto**: `gens.set_label(character, name, value)`, que también cambia `life`.
- **Herramientas de operación**, para Mythos y el DJ:
  - `create_character` y `edit_character`. La creación completa la orquesta Mythos (D-128).
  - `grant_badge(character, name, type, description, when?, consumes?, about?)`. No es un efecto: conceder insignias lo decide siempre el DJ (D-036).
- **Consultas de lectura**, para Mythos y la IA:
  - `characters(kind?, alive?)`, `profile(character)` e `history(character)`.
  - `badges(character, type?, available?)`: el recorrido vital, ordenado por momento (D-127); con `available`, solo las que quedan por consumir.
- No hay condiciones sobre insignias, porque no son fuente de verdad (D-036).
- Toda escritura se aplica mediante un evento (D-062). La IA solo recibe las consultas de solo lectura (D-078).

**Consecuencias.** Cierra el catálogo de Gens que dejaba abierto D-083 y, con él, Gens para el MVP.

### D-132 · Entidades de Census y sus notas
**Contexto.** D-031 define qué guarda Census, pero no cómo se representa en la bóveda. D-089 dejó pendientes sus subcarpetas, la asignación de roles y las características de un individuo.
**Decisión.**
- Seis tipos de entidad, cada uno con su subcarpeta plana (D-089): **característica** (`census/characteristics/`), **hogar** (`census/households/`), **población** (`census/populations/`), **rol** (`census/roles/`), **criatura** (`census/creatures/`) y **agenda** (`census/agendas/`). Census no tiene nota de ajustes.
- **Criatura**: un ser concreto, persona, animal o monstruo, o un conjunto de seres intercambiables.
  - Frontmatter: `detail` y `label_detail`, obligatorias; `labels`; `roles`, lista ordenada de enlaces; `quantity`, solo en un conjunto.
  - Secciones: **Characteristics** (`characteristic` · `group`), **Labels** e **History**.
  - Fuera de la nota: residencia, ubicación, cultura y religión, que son relaciones de Nexus, y la agenda, que tiene su nota. La posición y la población se calculan.
- **Especie y tipo**: la especie es la característica `species`; un tipo de criatura con rasgos o rutina comunes es un rol. No hay una entidad de especie.
- **Animales y monstruos** son criaturas como las demás, con las características que tengan sentido. Sin cultura, no se les aplican invariantes ni Cultus propone su nombre.
- **Nombre**: hasta recibir el foco, uno descriptivo, que propone Mythos con el rol o el oficio y el lugar, y un número si se repite (ilustrativo: «Herrera del puerto 2»). Ningún módulo deduce nada de él. Al recibir el foco, la nota de Census no cambia de nombre ni de `id`: el nombre propio vive en Gens y Mythos lo muestra siguiendo `same_being`. Quien nace como personaje lleva el mismo nombre en las dos notas.
- **Conjuntos**: comparten características, roles, agenda, residencia y ubicación; lo que varía se omite.
  - Están en un solo sitio; si se separan, el conjunto se divide.
  - Separar a uno crea su nota, con los datos y las relaciones de residencia, ubicación, cultura y religión del conjunto, y resta 1 a `quantity`, en el mismo evento. Es obligatorio para ponerle el foco o para que le pase algo solo a él.
  - Las bajas restan de `quantity`. Con 0, la nota se conserva.
  - Las invariantes se comprueban una vez.
  - Si los miembros tienen cada uno su nota, el grupo es una organización de Nexus (D-039).
**Consecuencias.** Corrige D-025, D-031, D-053 y D-089. No cambia Gens. Cómo combate un conjunto lo fija D-153.
*Traza (2026-12-30): cómo combate un conjunto lo fija D-153.*

### D-133 · Características y hogares
**Contexto.** D-031 divide las características en grupos, pero no dice dónde se definen. Si cada lugar tuviera los suyos, una norma como `sex: female` (D-043) no se podría comprobar en toda la saga.
**Decisión.**
- **Característica**: un rasgo por el que se clasifica a la población, común a toda la saga. Sin propiedades propias; sección **Groups** (`group` · `description` · `requires`).
- Cualquiera puede añadir características y grupos; Census sugiere los existentes antes. Se citan por su nombre corto, no con un enlace (ilustrativo: `age: adult`). La validación avisa de los nombres que no existen.
- **De serie**, que Mythos copia al crear la saga:

| Característica | Grupos |
|---|---|
| `species` | `human` |
| `sex` | `female`, `male` |
| `age` | `child`, `adolescent`, `adult`, `elderly` |
| `occupation` | ninguno: los añade la saga |
| `wealth` | `poor`, `modest`, `wealthy` |
| `culture`, `religion` | las entidades de Cultus, enlazadas, o `none` |
| `household` | los hogares, enlazados |

- Los grupos se pueden cambiar. Los nombres `species`, `sex`, `culture`, `religion` y `household` no, porque los usan los módulos.
- `culture`, `religion` y `household` solo aparecen en la población. En el individuo son relaciones de Nexus.
- **`requires`**: qué grupos exige otro grupo, con el formato de `applies_to` (ilustrativo: `age: adult, age: elderly`). Los de una misma característica son alternativas; los de características distintas deben cumplirse todos. Solo limita al generador, no al DJ. Expresa lo que no tiene sentido en ese mundo; lo que una cultura prohíbe es una invariante.
- **Hogar**: un tipo de familia, con las secciones **Members** (`member_kind` · `min` · `max` · `requires`) y **Bonds** (`type` · `position` · `member_kind`), que usan los parentescos de Nexus (D-092). Ilustrativo:

```markdown
## Members
| member_kind | min | max | requires |
|---|---|---|---|
| partner | 2 | 2 | age: adult |
| child | 1 | 4 | age: child, age: adolescent |

## Bonds
| type | position | member_kind |
|---|---|---|
| marriage | spouse | partner |
| parentage | parent | partner |
| parentage | child | child |
| siblinghood | sibling | child |
```

- Un vínculo sin participantes suficientes no se crea.
- Hogares de serie: persona sola, pareja, pareja con hijos, y un progenitor con hijos. Cada saga añade los suyos.
**Consecuencias.** Corrige D-031. `kinship` de Cultus (D-042) orienta al DJ, pero Census no lo lee.

### D-134 · Población
**Contexto.** D-031 habla de un registro de características por lugar y de poblaciones, sin decir si son lo mismo ni con qué formato. La población debe reflejar a quienes están en un lugar en cada momento.
**Decisión.**
- **Población** es el nombre del registro de características de un lugar. Como máximo una por lugar, opcional. El lugar raíz tiene siempre una, aunque esté vacía: la crea Mythos con él.
- Propiedades: `place`, el lugar que describe, y `residents`, opcional. Secciones: **Characteristics** (`characteristic` · `group` · `weight` · `requires`), **Invariants** (D-043) e **History**.
- `place` es una propiedad y no una relación de Nexus, porque define la población y no cambia (D-065).
- **`residents`**: estimación de la gente que vive allí y no tiene nota propia. No incluye a los lugares contenidos con población propia. Solo cambia si un residente pasa a tener nota, y entonces Census resta 1 en el mismo evento, o si un evento afecta a la gente anónima. Nunca por un viaje.
- **`inhabitants`**: los habitantes actuales. Se calcula y no se guarda: `residents`, más las criaturas con nota que están allí, más los habitantes de los lugares contenidos con población propia. Cuenta a todas las criaturas vivas, también animales, con desglose por especie. Si falta algún `residents`, es un mínimo.
- **La población de una criatura** es la del lugar donde está (D-136) o la del contenedor más cercano que la tenga. En una conexión, la del contenedor común más cercano de sus extremos.
- **Proporciones**: `weight` es relativo y no tiene que sumar 100. Describen a los residentes sin nota, no a la fauna. Un grupo que no aparece no se da entre ellos.
  - Una fila con `requires` sustituye a la general del mismo grupo cuando se cumple. Si hay varias, gana la que exige más; en caso de empate, la primera. La validación avisa de los ciclos.
  - La proporción de `household` es de hogares, no de personas.
- **Herencia por característica**: la que falta se toma del contenedor más cercano que la tenga; la que se define sustituye entera a la heredada. `residents` no se hereda.
- La población **describe, no obliga**: el DJ puede crear a mano a cualquiera, y quien se muda no cambia de características.
- **Áreas**: las poblaciones son solo de lugares. La de un área se calcula con los lugares que abarca, sin contar a nadie dos veces.
- Los cambios de `residents` y de las proporciones los hace un evento. Las idas y venidas no se anotan.
**Consecuencias.** Se mantiene que toda criatura forma parte siempre de una población (D-031). Corrige D-014, D-031, D-039, D-048, D-065 y D-093.

### D-135 · Roles
**Contexto.** D-031 define el rol, pero deja abierto cómo se asigna y exige uno por cada combinación de características, inviable a mano.
**Decisión.**
- El rol es una nota con su descripción (posición social, costumbres, afinidades), `parent` y las secciones **Conditions** y **Removed**.
- **Asignación**: solo a criaturas, en su propiedad `roles`. El orden importa: el primero es el principal (D-137). La hace un evento.
- **Conditions**: quién puede tenerlo, en el lenguaje común (D-083), con la referencia `member`; deben cumplirse todas. Ilustrativo:

```markdown
## Conditions
- census.characteristic(member, age) == adult
- census.lives_in(member, [[pharos/places/villa_del_puerto]])
- nexus.member(member, [[nexus/relations/guardia_del_puerto]])
```

- Las condiciones no asignan el rol: sirven para sugerirlo y para generar individuos. Si el DJ lo asigna a quien no las cumple, Mythos avisa sin bloquear. Quien deja de cumplirlas no lo pierde.
- La zona es una condición más: no hay relación de Nexus entre rol y zona. La pertenencia a una organización también es una condición; el rol no se asigna a organizaciones.
- **Un rol derivado cuenta como su superior** en condiciones, invariantes y participantes por rol.
- **Herencia** (D-051): la descripción se acumula, primero la del superior y después la del inferior, que manda si se contradicen. Las condiciones y la agenda base propias sustituyen a las heredadas. Removed solo anula (`Conditions` o `agenda`, con `key` vacía).
- **Nivel**: sigue al contenido y Census lo actualiza, también a la baja. Sin roles, Basic; con roles y sin agenda base, Behavioral; con roles y agenda base, propia o de un rol, Agentive.
**Consecuencias.** Corrige D-029, D-031 y D-051.

### D-136 · Residencia, lugar de trabajo y localización
**Contexto.** Una criatura debe poder localizarse en todo momento. D-032 no dice dónde está quien no tiene agenda ni ubicación.
**Decisión.**
- Relaciones estructurales de Nexus, plantillas de serie como `location` (D-112). Los nombres son provisionales:

| Tipo | Posiciones | Qué es |
|---|---|---|
| `residence` | `resident`, `lodging` | Dónde se aloja ahora, aunque sea temporal |
| `workplace` | `worker`, `workplace` | Dónde trabaja |
| `culture_membership` | `member`, `culture` | Cultura a la que pertenece |
| `religion_membership` | `member`, `religion` | Religión a la que pertenece |

- **Residencia**: una sola vigente por criatura; `lodging` es un lugar o un objeto (ilustrativo: un barco). Al cambiar de alojamiento, un evento da de baja el anterior y de alta el nuevo; su historial es el registro de alojamientos.
- **Relaciones compartidas**: varias criaturas pueden compartir la misma relación de cualquiera de estos tipos. Una familia comparte residencia, cultura y religión. Quien cambia, causa baja y abre la suya.
- **Localización**: se toma lo primero que exista:
  1. `location` (D-112, D-121);
  2. la agenda (D-137);
  3. `residence`;
  4. el lugar raíz; la validación avisa.
- Mythos pide un lugar al crear cualquier criatura. En un PJ basta con su `location`.
**Consecuencias.** Corrige D-032, D-091 y D-121.

### D-137 · Agendas: prioridad por tipo y ventanas
**Contexto.** D-082 combina agendas enteras por capas, con horas exactas. Así no se puede decir que unas horas extras pesan más que el ocio, pero menos que una emergencia, ni tener en cuenta el tiempo de viaje entre una actividad y la siguiente. Quedaban abiertos además dónde se guarda un modificador activo, los lugares relativos y la combinación de varios roles.
**Decisión.**
- **Franja** (sección **Slots**): `from` · `to` · `duration` · `purpose` · `place` · `activity` · `mode`.
- **`purpose`** da la prioridad. Lista cerrada, de mayor a menor:

| Valor | Qué es |
|---|---|
| `emergency` | Peligro o urgencia |
| `commitment` | Obligación puntual e ineludible |
| `work` | Obligación profesional |
| `rest` | Dormir, recuperarse |
| `family` | Hogar y cuidados |
| `community` | Vida social, cívica o religiosa |
| `leisure` | Ocio |

  Dice cuánto importa, no qué se hace. Sin él se trata como `leisure` y la validación avisa.
- **A igual `purpose`**: gana la agenda eventual sobre la base; entre eventuales, individual, de rol y de lugar, por ese orden, y a igual nivel la del evento más reciente; entre bases, la propia y después las de los roles, en el orden de `roles`.
- **Ventana**: `from` y `to` marcan cuándo se puede hacer. `duration`, opcional, es el tiempo que necesita desde que llega; sin ella, se queda hasta el cierre. Una ventana puede cruzar la medianoche.
- **Decisión**: la criatura elige la franja abierta de mayor prioridad y va por la ruta más rápida sin bloqueos (D-095). Vuelve a decidir cuando se abre, termina o se cierra una franja, cuando un evento activa o termina una agenda, al acabar una escena a la que asistía y al llegar a cada lugar del camino.
  1. Sale con antelación para llegar a tiempo solo si interrumpe algo menos importante.
  2. A igual prioridad, termina lo que está haciendo.
  3. Si no puede llegar antes del cierre, o no hay ruta, descarta la franja y pasa a la siguiente. Sin ruta, Mythos avisa. Si no puede llegar a ningún sitio, se queda donde está.
  4. Si la interrumpen, puede retomarla mientras siga abierta.
  5. Sin nada abierto, va a su residencia.
- **`place`** admite un enlace; el nombre de un tipo de relación de Nexus (ilustrativo: `residence`, `workplace`), que se resuelve para cada criatura, o nada, si se hace donde esté. Con varias relaciones de ese tipo, la más cercana por la ruta y después por orden de `id`. Sin ninguna, descarta la franja y Mythos avisa.
- **Titular** (`holder`): una criatura de Census, un rol o un lugar de Pharos. Nunca la nota de Gens: la agenda de un personaje es la de su entrada en Census. Una sola agenda base por titular. Un lugar solo tiene agendas eventuales.
- **Activaciones**: van en la agenda eventual, sección **Activations** (`event` · `merge` · `until` · `until_event`), una fila por activación, que no se borra. Empieza con su evento y termina en `until` o cuando ocurre `until_event`; uno de los dos es obligatorio. Si está activa, se calcula.
  - `merge: insert`: sus franjas compiten con las demás según su `purpose`.
  - `merge: replace`: anula las capas anteriores (base, lugar, rol, individual, por ese orden) mientras dura.
- **Agenda de un lugar**: afecta a quien está allí al activarse y a quien llega mientras dura, y sigue afectándole hasta que termina, aunque salga.
- La asistencia a una escena se impone a todo (D-081), y una `location` vigente fija la posición (D-121).
- **Simulación**: la posición se calcula desde el último punto seguro: una escena a la que asistió, una ubicación cerrada o, si no hay, su creación. Es determinista y sin azar. Census puede guardar resultados intermedios, que no son canónicos.
**Consecuencias.** Corrige D-032, D-062, D-082, D-083 y D-095. Fuera del MVP: ir al lugar más cercano de una clase y seguir a otra criatura.

### D-138 · Generación de individuos y familias
**Contexto.** D-043 sortea transgresiones en Census, pero D-063 reserva el azar a Codex. El sorteo actual se hace solo si el individuo incumple la norma, así que da menos transgresores que `prevalence`. Además, Census no puede escribir en Nexus ni en Vigil (D-016).
**Decisión.**
- **Dos azares**: el del juego lo resuelve Codex; el de la creación del mundo, Census, sin tiradas.
- Census devuelve una **propuesta** y no escribe nada. El DJ la acepta, la cambia o pide otra. Al aceptarla, Mythos lo escribe todo en un evento: notas, relaciones y la resta en `residents`. **History** anota de qué población salió. No se guarda la semilla.
- **Individuo**: el DJ indica el lugar y, si quiere, un rol, características y cuántos. Census sortea el resto con las proporciones de la población, primero lo que otros grupos exigen, y descarta lo que incumpla las condiciones del rol. Si ningún grupo encaja, omite la característica. Tras varios intentos sin éxito, avisa.
- **Familia**: se sortea un hogar. Especie, cultura, religión, renta y residencia son comunes; el resto, de cada miembro. También se genera la familia de una criatura existente, incluido un PJ, respetando los parientes que tenga.
- **Transgresiones**: por cada norma que le afecta, Census sortea primero con `prevalence` si la transgrede y después busca a alguien que la cumpla o la incumpla. No se sortean las excepciones legítimas ni las normas solo narrativas. En una familia, se comprueba cada miembro con los parentescos propuestos.
  - Sobre características, la transgresión sale ya en la propuesta.
  - Sobre relaciones, la propuesta la señala y el DJ la concreta o la descarta.
  - Si es secreta, Mythos crea la `intel` restringida, con los implicados en `about` y sin conocedores; si lo secreto es una relación, va en `conceals`. Cuando un implicado recibe el foco, Mythos ofrece registrarlo como conocedor.
- Al generar una criatura con rol, Mythos pide los lugares relativos que necesita su agenda.
**Consecuencias.** Corrige D-043, D-052, D-063, D-066 y D-088.

### D-139 · Etiquetas y muerte de las criaturas
**Contexto.** D-130 dejó abierto si las criaturas usan `life` y qué pasa con sus etiquetas al recibir el foco.
**Decisión.**
- Las criaturas usan la etiqueta reservada `life` con las reglas de D-130. Los conjuntos no: sus muertes restan de `quantity`.
- **Un solo sitio por ser**: las etiquetas viven en Census hasta que recibe el foco y, desde entonces, solo en Gens. En el mismo evento, Mythos copia a Gens las vigentes, estáticas y dinámicas, y las retira de Census, cuyo `label_detail` queda en `identity`. El History de Census se conserva, con una línea que indica el traspaso.
- Quien nace como personaje solo tiene etiquetas en Gens. Las consultas de Census siguen `same_being`. Si hay etiquetas en las dos notas, la validación avisa y manda Gens.
- **Un muerto**, criatura o personaje, no cuenta en `inhabitants`, no sigue su agenda, queda donde murió salvo que se ubique el cuerpo y no puede cubrir un papel por rol. Conserva su nota, sus roles y sus relaciones.
**Consecuencias.** Cierra la pregunta de D-130, sin cambiarla.

### D-140 · Alcance de Census en el MVP
**Decisión.**
- **Dentro**: generar individuos y familias; calcular dónde está una criatura y quién está en un lugar en un momento; encuentros con los PJ (D-085).
- **Zona entera**: sin función propia; es pedir tantos individuos como `residents`. Mythos muestra cuántas notas se crearán y, a partir de 100 criaturas, pide confirmación, sin bloquear.
- **Fuera**: criaturas que reaccionan unas a otras o cambian su conducta por su cuenta, encuentros entre PNJ sin PJ, simulación continua en segundo plano, generación de fauna, y notas propias para las especies.
**Consecuencias.** La simulación basada en agentes de D-031 y D-032 queda para después del MVP. Por medir en la implementación: el coste de calcular quién está en un lugar con miles de criaturas con agenda.

### D-141 · Catálogo MCP de Census
**Contexto.** D-083 dejó abierto el catálogo de cada módulo, y D-128, la herramienta que crea la entrada de Census de un personaje.
**Decisión.** Nombres provisionales. Las consultas admiten también el `id` de Gens (D-026), y `lives_in`, `present`, `inhabitants`, `population` y `creatures`, también un área.
- **Consultas para condiciones**, de solo lectura: `census.characteristic(creature, name)` (D-043), `census.has_role(creature, role)`, `census.lives_in(creature, place)`, `census.present(creature, place)`, `census.inhabitants(place)`, `census.label(creature, name)`, `census.labeled(creature, label)` y `census.alive(creature)`.
- **Efectos**: `activate_agenda(agenda, merge, until? | until_event?)`, `end_agenda(agenda)`, `assign_role(creature, role)`, `remove_role(creature, role)`, `set_characteristic(creature, name, group)`, `set_label(creature, name, value)`, `adjust_residents(place, amount)` y `adjust_quantity(creature, amount)`. Si la criatura tiene el foco, se usa `gens.set_label`.
- **Operación**, para Mythos y el DJ: `create_*` y `edit_*` de características, hogares, poblaciones, roles, criaturas y agendas; `split(creature, quantity)`; `hand_over_labels(creature)`. `create_creature` es la que usa Mythos al crear un personaje (D-128).
- **Lectura y generación**, para Mythos y la IA:
  - `generate(place, count?, role?, characteristics?, household?, relative_of?)`: propuestas; no escribe.
  - `whereabouts(creature, at?)`: dónde está y de dónde sale el dato.
  - `itinerary(creature, from, to)`: su recorrido, con el origen de cada franja.
  - `population(place)`, `creatures(place?, role?, characteristics?, at?)`, `profile(creature)`, `history(creature)`, `resolve(role)`, `suggest_roles(creature)` y `suggest_characteristics(text)`.
- **En Nexus**, un efecto nuevo: `nexus.lodge(residents, lodging)`, que cambia la residencia de una o varias criaturas y crea la relación si no existe.
- Toda escritura se aplica mediante un evento (D-062). La IA solo recibe las consultas de lectura y generación (D-078).
**Consecuencias.** Cierra el catálogo de Census que dejaba abierto D-083 y, con él, Census para el MVP. Corrige D-083 y D-091.

### D-142 · Fronteras entre Mythos, Codex y la vista
**Contexto.** D-066, D-067, D-105 y D-114 reparten el trabajo, pero dejaban nombres de juegos en Mythos y Opsis y no decían cómo obtiene Codex los datos de otros módulos.
**Decisión.**
- **Mythos** lleva el flujo, el panel del DJ y la IA; reúne los datos y ordena las escrituras. No sabe nada de ningún juego: muestra lo que le da Codex, también su nombre, sin interpretarlo ni decidir nada según ello.
- **Codex** es el único que conoce los juegos. No sabe qué vista hay ni usa IA. Lee su carpeta y sus paquetes; lo demás lo recibe en la llamada.
- **La vista** dibuja, recoge gestos y lanza dados, sin interpretar nada. En el MVP es Opsis, y todo lo de Foundry queda en ella (D-118).
- Cada tipo de acción declara los datos que necesita como consultas del lenguaje común (D-083). Mythos las ejecuta sin interpretarlas.
- Si caben varias mecánicas, Codex las devuelve y elige el DJ.

**Consecuencias.** Añadir un juego es añadir un paquete a Codex. Si hiciera falta ampliar Mythos, se extiende sin modificar lo que hay.
*Traza (2026-12-30): Mythos puede mostrar el nombre del juego, pero no decide nada según él (D-149).*

### D-143 · Contrato de la vista
**Contexto.** D-114 hace de Foundry una vista, pero faltaba fijar qué se intercambian Mythos y Opsis.
**Decisión.** Nombres provisionales.
- **De Mythos a la vista**:
  - `show`: un elemento con su `id`: contadores, estado de la campaña, lugar (plano, muros, luces e imagen) o token, en metros.
  - `remove`: el `id` de lo que deja de verse.
  - `request_roll`: quién tira, qué dados (identificador, caras, etiqueta y color) y el texto de la propuesta.
  - `cancel`: retira una petición pendiente. Un resultado que llega tarde se ignora.
  - `message`: un texto para el chat.
  - `enable`: qué contador puede cambiar un jugador y entre qué límites.
- **De la vista a Mythos**:
  - `roll_result`: la petición y el valor de cada dado.
  - `token_moved`: el `id` de la entidad y su posición final, en metros.
  - `value_changed`: el contador habilitado, antes y después.
  - `error`: qué no ha podido hacer.
- `show` envía siempre el elemento completo. Las imágenes van aparte. Al conectar, Mythos reenvía todo lo que debe verse.
- **La vista no muestra la hoja de personaje.** Muestra el token, el estado de la campaña y **contadores** genéricos (nombre, valor, mínimo y máximo) que indica Codex. El jugador solo los cambia cuando el DJ lo habilita.
- La vista devuelve el valor de cada dado. El resultado llega después, como `message`.
- Las tiradas ocultas del DJ las lanza Codex y no llegan a la vista.
- Mythos no rechaza movimientos; el DJ recoloca el token.

**Consecuencias.** Corrige D-071, D-103, D-104 y D-113 a D-116. Cómo llegan los avisos de la vista es un detalle de implementación. La copia de la hoja que tenga el jugador queda fuera de Openlore.

### D-144 · Contrato de Codex: ciclo de resolución
**Contexto.** D-067 separaba proponer y resolver, y no cubría decidir después de tirar ni las acciones de varios.
**Decisión.** Nombres provisionales.
- **Herramientas**:
  - `describe`: nombre del juego, tipos de acción con sus parámetros y los datos que necesitan, y contadores.
  - `resolve`: la siguiente instrucción de una resolución.
  - `values`: los valores calculados de un personaje.
  - `change`: si un cambio manual es válido y qué hay que aplicar.
  - `who_acts`: quién puede actuar (D-146).
  - `apply`: escribe los cambios, citando su evento (D-145).
  - `roll`: tira los dados, si Mythos se lo pide (D-149).
  - El catálogo completo lo fija D-159.
- `resolve` devuelve una de cuatro instrucciones, que Mythos ejecuta sin entenderlas:
  - **`roll`**: una o varias tiradas, cada una con quién la lanza, sus dados (identificador, caras, etiqueta y color) y su texto.
  - **`choose`**: un formulario en JSON Schema y quién decide. Sirve para aceptar o ajustar la tirada, las reacciones y forzarla.
  - **`show`**: un texto.
  - **`done`**: los cambios, el registro y el resultado.
- En lugar de una instrucción, `resolve` puede devolver `problem`, si la acción no es válida (D-149).
- **Sin memoria**: Mythos envía cada vez la acción y todas las respuestas anteriores (dados y elecciones), y Codex recalcula.
- **Dados**: vienen de la vista, del DJ o de Codex, si Mythos se lo pide.
- **Elecciones**: se hacen en el panel del DJ, salvo las que gastan un contador, que el DJ habilita en la vista.
- **Participantes**: la acción lleva `actor`, quien la declara, y `participants`, con papeles que define el tipo de acción (D-070).
- **Resultado doble**: el propio del juego, solo para mostrarlo, y uno común, `success` o `failure` con un matiz opcional, que usan las pruebas de las escenas (D-151).
- **Ampliación**: los campos nuevos son opcionales y cada paquete declara qué instrucciones usa.

**Consecuencias.** Corrige D-067, D-068, D-070, D-073 y D-105. Forzar una tirada y la ayuda dejan de necesitar un flujo propio. La IA puede consultar `describe`, `values` y `who_acts`, pero no llama a `resolve` ni escribe (D-078). El prototipo no necesita comprobar las instrucciones, porque solo hay un paquete. El matiz del resultado común y cómo nombra una escena una prueba sin conocer el juego los fijan D-150 y D-151.
*Traza (2026-12-30): se añaden la herramienta `roll(dice)`, con la que tira Codex, y la respuesta `problem`, que no es una instrucción (D-149); y el matiz del resultado común (D-151).*
*Traza (2026-12-31): `done` puede incluir efectos en el mundo propuestos, que aplica Mythos si el DJ acepta (D-167).*

### D-145 · Escritura, cancelación e interrupción
**Contexto.** Faltaba fijar quién escribe el resultado de una resolución y qué pasa si se corta.
**Decisión.**
- `resolve` y `change` proponen. Codex solo escribe con `apply(event, changes)`, por orden de Mythos (D-016, D-062).
- Una acción termina en **un solo evento**, con todos sus cambios: todos o ninguno.
- Codex escribe el registro de la resolución con `apply`, en su nota (D-165); Mythos añade el origen de cada dado (`view`, `manual` o `codex`) y escribe en el evento el resultado de las pruebas (**Check results**, D-064).
- Un contador que cambia dentro de una resolución es una respuesta más. Fuera de ella, Codex lo valida y va en su propio evento.
- Solo hay **una resolución abierta**. El panel del DJ tiene siempre dos botones:
  - **Cancelar**: la resolución se descarta, sin evento, y los contadores vuelven a su valor.
  - **Interrumpir** (ilustrativo: un ataque de oportunidad de un PJ durante la acción de un PNJ): los pasos terminados se cierran con su evento, se resuelve la otra acción y lo pendiente sigue como acción nueva. Un paso a medias conserva sus dados. Codex vuelve a validar y, si ya no es posible, decide el DJ.

**Consecuencias.** No hay resoluciones anidadas. Lo ya cerrado al interrumpir solo se revierte con otro evento.
*Traza (2026-12-31): el registro lo escribe Codex en su nota; el evento solo guarda Check results (D-165).*

### D-146 · Orden de actuación y posiciones
**Contexto.** D-106 dejaba los turnos fuera del MVP, pero cada juego trae su orden, y algunos, sus propias posiciones.
**Decisión.**
- Cada paquete decide si hay orden de actuación. `who_acts` devuelve quién puede actuar o que no hay orden. El DJ lo gestiona desde Mythos y puede saltárselo.
- El orden se guarda en la sección **Order** de la nota de estado mecánico de la escena (D-160), sin evento. Su coste mecánico, si lo hay, sí va en un evento.
- Si el orden necesita azar que no son dados (ilustrativo: cartas), lo resuelve Codex.
- Mover un token no cambia el estado mecánico. Las posiciones propias de un juego (ilustrativo: zonas) son estado de Codex y las cambia el DJ (D-157).
- La vista puede no representar nada de esto.

**Consecuencias.** Corrige D-062, D-072 y D-106. Las posiciones propias de un juego no entran en el prototipo.
*Traza (2026-12-30): las posiciones propias de un juego las fija D-157.*
*Traza (2026-12-31): el orden va en la nota de estado mecánico de la escena (D-160).*


### D-147 · Capas y paquetes de reglas
**Contexto.** D-071 y D-072 suponen un solo paquete por campaña y no fijan su contenido, su instalación ni su validación.
**Decisión.**
- **Pila.** Las reglas de una campaña son una pila ordenada:
  1. **Paquete base**: un juego, con la traducción del vocabulario neutral (D-150). Uno solo, el primero.
  2. **Paquetes de saga**, opcionales: reglas propias de una saga para un juego y perfiles de sus entidades.
  3. **Paquetes de campaña**, opcionales: los ajustes del DJ para su campaña.
  Los paquetes de saga y de campaña son paquetes de extensión, con el mismo formato (D-166).
- Un paquete de extensión añade, quita o sustituye un elemento entero por su clave, o cambia valores sueltos (D-166).
- La nota de sistema guarda la pila en `rules_packages`, una lista de `id@versión`.
- **Paquete**: una carpeta con `package.yaml` y otros archivos YAML, que Codex une.
  - Obligatorio: `id`, `version`, `name`, `engine` (versiones del motor que admite), `uses` (instrucciones y campos que necesita) y `license`.
  - Obligatorio en el base: tipos de hoja, tipos de acción y vocabulario.
  - Obligatorio en los demás: `extends`, el paquete que amplían y sus versiones.
  - Opcional: contadores, estado de la campaña, modificadores, tablas, orden de actuación, catálogo (armas, adversarios), textos por clave y casos de prueba.
- **Instalación**: en la carpeta del usuario, con varias versiones a la vez. La campaña fija versiones exactas y solo el DJ las actualiza. Si falta un paquete, la campaña se abre y se lee, pero no se resuelven acciones.
- **Validación, siempre**:
  - Al instalar: formato, expresiones, tipos y referencias.
  - Al asociar la pila: un solo base, versiones compatibles, choques de nombres e instrucciones que Mythos admite.
- **Validación opcional**, para desarrollar paquetes: casos de prueba, tiradas sin resultado posible, elementos sin usar y vocabulario sin traducir.
- El `codex/` de una campaña no viaja con las contribuciones ni con el paquete de distribución de la saga. Los paquetes de saga se distribuyen aparte.

**Consecuencias.** Corrige D-071, D-072 y D-089: los nombres se comparan al asociar la pila, no al instalar. El prototipo implementa la pila completa (D-166).
*Traza (2026-12-31): las reglas de la campaña pasan a ser paquetes de extensión con `scope: campaign`; desaparece `codex/house_rules.md`; el prototipo implementa la pila completa (D-166).*


### D-148 · Dados y primitivas
**Contexto.** D-071 y D-073 ponían los dados de Esperanza y Miedo como primitiva, y las primitivas no pueden llevar el nombre de un juego.
**Decisión.**
- Una tirada son **grupos de dados con nombre**. La cantidad y las caras pueden ser expresiones.
- **Primitivas**: `sum`, `highest`, `lowest`, `count` y `max_possible`.
- **El lenguaje** añade `min`, `max`, redondeo, tablas y recuentos sobre los participantes. Las listas son finitas: no hay bucles.
- Comparar dados y detectar dobles son comparaciones normales, no primitivas.
- Repetir dados es otra instrucción `roll`. `repeat` repite unas etapas un máximo de veces, fijado antes de empezar.
- **Caras con significado**: el paquete puede asignar símbolos a cada número. La vista sigue devolviendo números.
- La lista de primitivas es abierta y versionada. Solo hace falta código para:
  1. un azar que no sean dados (ilustrativo: cartas);
  2. una operación que no salga de combinar las que hay;
  3. una interacción que no quepa en las instrucciones de D-144.
  Siempre genérico, sin nombre de juego.

**Consecuencias.** Corrige D-071 y D-073. Los dados que explotan y las caras con símbolos quedan fuera del prototipo.


### D-149 · Tipos de acción y ampliación del contrato
**Contexto.** D-142 y D-144 dejaban abierto cómo declara un tipo de acción lo que necesita y cómo se amplía el contrato. `declared_adjustments` se solapaba con `choose`, y no había forma de decir que una acción no es válida (D-067).
**Decisión.**
- Un tipo de acción declara `params`, `roles` (con máximo y coste), `needs` (consultas con nombre), `stages` (etapas: preguntar, tirar, resolver) y `outcomes`.
- Mythos adjunta siempre los participantes de la escena, los objetos que pertenecen a ella y el `gear` de cada participante (D-163). Traduce los `id` de Gens a los de Census (`same_being`), porque las hojas son de la criatura (D-154).
- **Desaparece `declared_adjustments`**. Lo que se anuncia al declarar es un parámetro; lo que se decide después, un `choose`; los ajustes del DJ van en el `choose` de aceptar la tirada, con las opciones del paquete.
- El DJ siempre puede fijar el resultado a mano.
- `resolve` puede devolver **`problem`** en lugar de una instrucción: el motivo y si el DJ puede seguir de todos modos.
- **`roll(dice)`** es la herramienta con la que Codex tira los dados. Mythos guarda el resultado y lo envía como una respuesta más.
- Un efecto que necesita una elección (ilustrativo: `harm` y gastar armadura) se resuelve como otro paso de la misma acción, antes de cerrar su evento (D-145).
- **Ampliación**: el contrato tiene número de versión y los campos nuevos son opcionales. Una ampliación es siempre genérica.
- `describe` devuelve la versión del contrato, el nombre del juego, los tipos de acción, los contadores, el estado de la campaña, si hay orden de actuación y el vocabulario que cubre. Mythos puede mostrar el nombre del juego, pero nunca decide nada según él.

**Consecuencias.** Corrige D-070, D-116, D-142 y D-144.
*Traza (2026-12-31): Mythos adjunta también el `gear` de cada participante (D-163).*
*Traza (2026-12-31): un paquete declara también pistas, umbrales, reacciones, acciones del DJ, marcas y usos limitados (D-167).*
*Traza (2026-12-31): Mythos adjunta también los suministros del actor (D-168).*

### D-150 · Vocabulario neutral
**Contexto.** Una saga debe poder jugarse con distintas reglas (D-071), así que necesita palabras propias para lo que se intenta y para cómo es cada ser.
**Decisión.**
- Openlore fija un **vocabulario cerrado**, común a todas las sagas, que cada paquete base traduce a su juego. Una saga no añade palabras.
- **Intenciones**, en dos niveles: 11 **familias**, que todo paquete base tiene que traducir, y sus intenciones, que solo traduce si su juego las distingue. Si no, valen como su familia. Responder que el juego no tiene una familia es una traducción válida (ilustrativo: `channel` en un juego sin magia); entonces resuelve el DJ.
- Una intención nombra lo que se busca, nunca la época ni la herramienta.
- **Criterio de las listas**: un valor entra si lo pueden traducir varios juegos y la lista no es copia de la de uno solo. Una intención se separa de sus vecinas si al menos dos juegos la resuelven de forma distinta. Va en la familia con la que la resolvería un juego que no la distingue. Entre dos vocabularios que cumplan, el más pequeño.
- **Alcance**: `attack` y `defend` admiten un alcance opcional, `attack(far)`. Sin él, valen para cualquiera. Si el juego distingue además el arma, decide el objeto en uso (`gear`, D-163).
- La traducción va de la intención al juego. La hoja no guarda valores de intenciones.
- Si caben varias traducciones, elige el DJ.
- **Dificultad**: `easy`, `moderate`, `hard`, `extreme`. **Gravedad** (`severity`): `mild`, `serious` y `severe`, de la escala común `severity`, que comparte con Cultus (D-043), sin `none`.
- También son cerradas las listas de naturaleza del daño, alcance, objetivo, frecuencia e impedimentos.
- Openlore puede añadir palabras en versiones posteriores sin romper los paquetes, porque caen en su familia.
- Las listas están en `06-diccionario.md`.

**Consecuencias.** Resuelve lo que dejaba abierto D-144. Contrastado con D&D 5e, Year Zero Engine, Basic Roleplaying, Thousand Suns, Mothership, City of Mist, Trophy Dark, Daggerheart, Blades in the Dark y Fate Core; con Pathfinder 2e, solo en parte. El contraste queda cerrado: no se amplía con GURPS ni con el resto de Pathfinder 2e.
*Traza (2026-12-31): la gravedad usa la escala común `severity` (D-043); `light` pasa a `mild`, para no confundirlo con la etiqueta `light` (D-122).*
*Traza (2026-12-31): contraste con once juegos. Las intenciones pasan de 70 a 59; `attack` sustituye a `strike`, `shoot`, `throw` y `bombard`; `difficulty` pierde `very_hard`; se fijan el criterio de las listas y el alcance opcional; no tener una familia es una traducción válida.*
*Traza (2026-12-31): se cierra el contraste; GURPS y el resto de Pathfinder 2e se descartan.*


### D-151 · Pruebas de la escena y resultado común
**Contexto.** D-079 condiciona efectos a resultados mecánicos, pero la escena no podía nombrarlos sin conocer el juego. «Reto» y `challenge` ya son las misiones opcionales (D-061).
**Decisión.**
- Una **prueba** (`check`) es algo que se puede lograr en una escena. Va en la sección **Checks**, que sustituye a **Mechanical effects**: su nombre, libre; sus intenciones sugeridas; `against` (un oponente) o `difficulty`, y los efectos de `success`, `failure`, `benefit` y `cost`.
- Las intenciones son sugerencias: el DJ puede asignar a la prueba cualquier acción, o darla por superada sin tirar.
- En los efectos, `actor` es quien intenta la prueba; no incluye a los participantes que ayudan (D-083, D-144).
- **Resultado común**: `success` o `failure`, con un **matiz** opcional e independiente, `benefit` o `cost`.
- Lo que la trama necesita depende solo de `success` o `failure`, porque puede haber juegos que nunca den matices. La validación avisa si no es así.
- El paso de la acción dice a qué prueba responde (`check`, D-070). El resultado lo guarda el evento en **Check results** (D-064, D-165). Otras escenas lo consultan con `chronicon.check(scene, name)`. Si se intenta varias veces, vale el último.
- El detalle que no quepa en el resultado común lo interpreta el DJ y va en la descripción del evento, si quiere.

```markdown
## Checks
- detect_lie: read_person, intimidate | against: [[gens/characters/ladron]]
  - success: vigil.grant_knowledge([[vigil/coartada_falsa]], actor, deduced)
- cross_the_river: move | difficulty: hard
  - failure: codex.harm(actor, mild)
```

**Consecuencias.** Corrige D-062, D-068, D-070, D-071, D-079, D-084 y D-144.
*Traza (2026-12-31): la gravedad del ejemplo pasa a `mild` (D-150); en los efectos, `actor` es quien intenta la prueba (D-083).*
*Traza (2026-12-31): el resultado va en Check results del evento (D-165).*


### D-152 · Perfil neutral de las entidades
**Contexto.** Una saga no puede llevar estadísticas (D-011), pero un paquete necesita saber cómo es una criatura para hacer su hoja.
**Decisión.**
- Sección opcional **Profile**, con el vocabulario de D-150, en los roles y las criaturas de Census y en los objetos de Inventarium.
  - **Seres**: `threat`, `tactic`, `scale`, `modes`, `senses`, `strong`, `weak`, `resists`, `immune`, `vulnerable` y `power`.
  - **Objetos**: `use`, `quality`, `burden`, `scale`, `aids`, `reach`, `nature` y `power`.
- Describe al ser, no al juego. `threat` se mide respecto a una persona corriente de ese mundo. `tactic` dice cómo se comporta en un conflicto y admite dos valores, el primero como principal. Que un ser sea un reto para todo un grupo depende de la campaña: no va en el perfil, y lo elige el DJ al aceptar la hoja.
- Un arma pesada que lleva una persona se reconoce por `burden`; una pieza de artillería, por `scale`.
- Va normalmente en el rol, y se hereda (D-051). Una criatura puede cambiar lo suyo. Un personaje usa el de su entrada de Census: Gens no cambia.
- Un peligro es un objeto con estados o una prueba de la escena. No hay una entidad nueva.
- **Conversión**: Codex propone una hoja y el DJ la acepta. Por orden: el perfil del paquete de saga, una ficha parecida del catálogo o una hoja generada.
- **Efectos neutrales** sobre el estado mecánico: `codex.harm`, `codex.recover` y `codex.hinder`, que cada paquete traduce.

**Consecuencias.** Precisa D-011: el mundo físico sigue sin reglas ni estadísticas. En el prototipo, solo `threat`, `tactic`, `scale`, `strong` y `weak`, y los efectos `harm` y `recover`.
*Traza (2026-12-31): `scale` también en los objetos; `tactic` pasa de arquetipos a comportamientos y admite dos valores (D-150).*


### D-153 · Portabilidad, conjuntos y cambio de juego
**Contexto.** Faltaba qué garantiza que una saga funcione con cualquier paquete, y D-132 dejó abierto cómo combate un conjunto.
**Decisión.**
- **Sin capacidades declaradas**: la portabilidad la da que todo paquete base responda a todo el vocabulario. Al asociar la pila, Mythos avisa de lo que la saga usa y el paquete no cubre.
- **El guion nunca consulta valores de Codex.** Usa pruebas y etiquetas.
- Lo propio de un juego no va en la saga, sino en un paquete de saga, que se puede quitar sin romper nada.
- **Conjunto** (`quantity`): una sola hoja y una sola ficha en el tablero. Cada paquete decide cómo combate. Codex devuelve las bajas como un número y Mythos ofrece restarlas de `quantity` en el mismo evento. Si a uno le pasa algo solo a él, se separa, también su hoja.
- **Cambiar de juego**: se conserva todo lo que está fuera de `codex/`, incluidos los resultados de las pruebas. Las hojas se rehacen: las de PNJ y criaturas, desde su perfil; las de los PJ, con su jugador. Las antiguas quedan en Git.

**Consecuencias.** Cierra la pregunta de D-132. La conversión de personajes no se diseña, pero nada la impide.


### D-154 · Hojas mecánicas
**Contexto.** D-072 vinculaba la hoja con su entidad mediante Nexus. Codex no puede consultar Nexus (D-142), y esas relaciones harían que Nexus dependiera del juego.
**Decisión.**
- **Vínculo**: la hoja enlaza a su titular con `holder` (D-065): una criatura de Census o un objeto de Inventarium, nunca la nota de Gens. Al poner el foco, la hoja no cambia.
- **Carpetas**: `codex/system.md`, `codex/sheets/`, plana, y `codex/scenes/`, con el estado mecánico de cada escena (D-160). El tipo de hoja va en `sheet_type`, con los valores del paquete.
- **Valores**, que declara el paquete: `base` (cambia al mejorar), `current` (cambia en juego, con mínimo y máximo) y `derived` (se calcula y nunca se guarda).
- **Modificadores**: a qué valor afectan, cuánto, de dónde vienen y cuándo. `values` devuelve el total y su desglose.
- **Active effects** (`effect` · `event`): las condiciones mecánicas vigentes. Las que son consecuencia de un valor se calculan y no se guardan.
- **Contadores**: valores `current` que el paquete marca como visibles.
- Al llegar a un límite, Codex avisa y propone la acción que toca. Nunca cambia `life` (D-130).
- **Objetos**: lo que se usa lo dice Nexus (`held`, `worn`) y Mythos lo adjunta como `gear` (D-162, D-163). Un objeto con `id` que se usa mecánicamente tiene hoja mínima con `entry`; si sus estadísticas son únicas, hoja completa (D-163).
- **Criaturas**: su hoja guarda la ficha de la que parte (`entry`), su estado y lo que cambia (**Changes**). El resto lo toma del paquete.
- **History**: el valor anterior y el nuevo de cada cambio, con su evento.

**Consecuencias.** Corrige D-011, D-014, D-039, D-067, D-072, D-104 y D-115. Queda para después que Codex escriba una copia de consulta de las estadísticas, y las hojas completas de objetos.
*Traza (2026-12-31): `codex/boards/` pasa a `codex/scenes/` (D-160).*
*Traza (2026-12-31): desaparece Equipment; hoja mínima de objeto con `entry` (D-163).*
*Traza (2026-12-31): desaparece `codex/house_rules.md` (D-166).*

### D-155 · Mejorar la hoja, insignias y trasfondo
**Contexto.** D-126 pide ofrecer una insignia al mejorar una habilidad, pero Mythos no sabe qué es una habilidad. D-127 pone el trasfondo en una hoja que la vista no muestra (D-143).
**Decisión.**
- **Mejorar** es un tipo de acción sin tirada, con sus `choose`, que termina en un evento.
- Codex indica qué **intenciones** han mejorado, y Mythos ofrece con eso la insignia. Al conceder una insignia, Mythos ofrece la mejora.
- **Ganchos, motivaciones y trasfondo** son secciones de texto de la hoja, que declara el paquete. Los lee el DJ; el jugador tiene su copia; Codex no los usa.
- **Prototipo**: el DJ crea la hoja a mano en Obsidian, a partir de una plantilla, y Codex la valida. Las mejoras se introducen con `change`, en un solo evento; Codex comprueba cada valor, no cuántas mejoras se eligen.

**Consecuencias.** Precisa D-126, D-127 y D-128.


### D-156 · Formato de Rolls
**Contexto.** D-064 y D-145 dejaban sin fijar las columnas de **Rolls**. El número de tiradas de una acción varía.
**Decisión.**
- **Rolls** es una lista, no una tabla, en la nota del registro de la resolución de Codex (D-165), con siete líneas posibles, iguales para cualquier juego:
  - `rules`: la pila y sus versiones.
  - `step`: tipo de acción, `actor` y parámetros.
  - `roll`: los dados, quién los lanza (`by`) y su origen (`origin`: `view`, `manual`, `codex`).
  - `choice`: lo que alguien decide.
  - `modifiers`: cada uno con su origen.
  - `game_result`: el resultado propio del juego, como texto.
  - `override`: lo que fija el DJ a mano.
- La redacta Codex, salvo `origin`, que añade Mythos. El resultado de las pruebas va en el evento (**Check results**, D-064).
- Los personajes van con el `id` de su entrada de Census (`same_being`, D-128, D-149), en `step` y en `by`.
- Una prueba superada sin tirar no deja registro en Codex: solo su línea en Check results.

```markdown
## Rolls
- rules: daggerheart@1.0.0
- step 1: action_roll | actor: [[census/creatures/orrik_de_issardi]] | difficulty: 14
  - roll: hope 9, fear 4 | by: [[census/creatures/orrik_de_issardi]] | origin: view
  - modifiers: instinct +1
  - game_result: 14, éxito con Esperanza
```

**Consecuencias.** Corrige D-064, D-070, D-071 y D-089. Excepción a la regla de las tablas: es una lista con propiedades, como States o Transitions.
*Traza (2026-12-31): en Rolls, los personajes van con el `id` de Census.*
*Traza (2026-12-31): Rolls pasa a la nota del registro de la resolución de Codex, sin la línea `check` (D-165).*


### D-157 · Entorno y posiciones
**Contexto.** D-071 y D-122 dejaban abierto qué etiquetas de Pharos lee un paquete. D-106 decía que Codex no usa las posiciones y D-146 admite las propias de un juego.
**Decisión.**
- Un paquete solo lee **etiquetas reservadas** de Pharos: `light`, `condition` y `access`. Las demás son de cada saga.
- Cada modificador del entorno declara la etiqueta, a qué intenciones afecta y qué hace. Se lee del lugar del actor o, si no se sabe, del de la escena. El DJ puede quitarlo.
- **Posición en el plano** (`x`, `y`): Codex nunca la usa para resolver.
- **Posición propia del juego** (ilustrativo: una zona): la declara el paquete, la cambia el DJ y Codex puede usarla. Va en la sección **Positions** de la nota de estado mecánico de la escena (D-160).
- **Sin plano**, la escena no tiene movimientos, y la nota de estado mecánico de la escena puede existir con el orden de actuación y las posiciones propias. La vista no muestra nada.

**Consecuencias.** Corrige D-071, D-072 y D-106. Fuera del prototipo: los modificadores del entorno, porque en el SRD de Daggerheart no se ha encontrado una regla general de luz, y las posiciones propias. Para después: que un lugar declare qué intenciones dificulta.
*Traza (2026-12-31): Positions va en la nota de estado mecánico de la escena (D-160).*


### D-158 · Daggerheart en el prototipo y distribución de paquetes
**Contexto.** Faltaba el alcance del paquete de Daggerheart (D-073, D-143) y qué permiten las licencias.
**Decisión.**
- **Tipos de acción**: `action_roll`, `reaction_roll`, `attack`, `adversary_attack` y `take_damage`.
- **Contadores**: de cada PJ, Esperanza, estrés, puntos de golpe y ranuras de armadura; de la campaña, Miedo. Los de los adversarios (puntos de golpe y estrés) solo se ven en el panel del DJ.
- **Sin orden de actuación**: Codex avisa cuando le toca intervenir al DJ.
- **A mano**: conjuros y cartas de dominio, tiradas en grupo y en pareja, descansos, movimientos de muerte y subida de nivel guiada.
- **Distribución**: ningún paquete forma parte de Openlore; cada uno va aparte, con su licencia y su atribución.
  - **Daggerheart**: solo en el prototipo privado. No se distribuye ni entra en un repositorio que se vaya a abrir.
  - **Year Zero Engine**: el primero que se distribuye, al terminar Openlore. Se asume el riesgo de su licencia.
  - Otros juegos, y Daggerheart, se valoran después. Un sistema propio, solo si surge un problema legal.
- **Licencias consultadas** (2026-12-29 y 30):
  - Daggerheart, DPCGL 2.0: permite el juego privado. Solo admite compartir en formatos concretos y en VTT aprobados, sin cobrar. Un paquete de datos no está claramente autorizado.
  - Year Zero Engine, FTL 1.0: permite usar el SRD como parte de un juego propio, también para vender. Exige declarar que no hay patrocinio e incluir la licencia. Excluye los NFT. No cubre Tales from the Loop.
- **Para un abogado, antes de publicar**: si un paquete para Codex es un formato permitido; si dejar a otra persona el paquete privado es compartirlo; cómo convive Mythos Premium, que es de pago (D-002), con paquetes no comerciales; y si un personaje en NFT puede llevar datos de un juego.

**Consecuencias.** Precisa D-073. Cierra los contadores que dejaban abiertos D-114 y D-143.
*Traza (2026-12-31): las cuentas atrás entran en el prototipo, como pistas (D-167); se juega con el paquete de saga de Zetyar (D-166).*
*Traza (2027-01-01): la consulta sobre ingresos pasa a ser sobre Mythos Premium (D-002).*


### D-159 · Catálogo MCP de Codex
**Contexto.** D-083 dejó abierto el catálogo de Codex.
**Decisión.** Nombres provisionales. Ninguno lleva una mecánica de un juego.
- **Consultas para condiciones**: ninguna. El guion usa `chronicon.check` (D-153).
- **Efectos**: `codex.harm(who, severity, nature?)`, `codex.recover(who, severity)` y, después del prototipo, `codex.hinder(who, impediment)`.
- **Operación**, para Mythos y el DJ:
  - Resolver: `resolve`, `change`, `apply(event, changes)` y `roll(dice)`.
  - Hojas: `create_sheet` y `suggest_sheet(entity)`.
  - Orden de actuación: `set_order`. Los movimientos los registra Chronicon (`record_move`, D-160).
  - Paquetes: `install_package`, `set_packages` y `validate`.
- **Lectura**, para Mythos y la IA: `describe`, `values(entity)`, `sheet(entity)`, `history(entity)`, `who_acts(scene)`, `translate(check)` (qué acciones sirven para una prueba), `check_gear(entity, gear)` (D-163), `rolls(event)` (D-165) y `coverage()` (qué parte del vocabulario cubre la pila).
- Toda escritura cita su evento, salvo el orden de actuación (D-062). La IA solo recibe las de lectura (D-078).

**Consecuencias.** Cierra el catálogo que dejaba abierto D-083 y, con él, el diseño de Codex para el MVP.
*Traza (2026-12-31): `record_move` pasa a Chronicon (D-160).*
*Traza (2026-12-31): se añade `check_gear` (D-163).*
*Traza (2026-12-31): se añade `rolls(event)` (D-165).*

### D-160 · Movimientos en la escena y estado mecánico de la escena
**Contexto.** La nota de tablero de Codex (D-072) mezclaba las posiciones en el plano, que no dependen de las reglas y que Codex nunca usa (D-157), con el orden de actuación y las posiciones propias de un juego. El mapa es de Pharos.
**Decisión.**
- El mapa de una escena es el plano de su lugar en Pharos (D-099). Codex no crea ni transforma mapas.
- **Movimientos**: los guarda la escena de Chronicon, en la sección **Moves** (`seq` · `character` · `x` · `y`, en metros del plano del lugar). Son la excepción de D-062: cada entrada referencia la escena y su secuencia, no un evento. Mythos los registra desde la vista (D-106) con `record_move`. Codex no los lee.
- **Estado mecánico de la escena**: una nota de Codex por escena (`codex/scenes/<escena>.md`), con `scene`. Solo existe si el juego tiene orden de actuación, posiciones propias o pistas de escena (D-167). Guarda:
  - **Order**: el orden de actuación, con el formato que declara el paquete, sin evento (D-146);
  - **Positions** (`character` · `game_position`): las posiciones propias del juego (D-157);
  - **Tracks** (`track` · `value`): las pistas de la escena (D-167).
- Al terminar la escena, un evento actualiza la ubicación con la última posición de **Moves** (D-121).
- «Tablero virtual» queda como término de la vista, no como entidad de Codex.

**Consecuencias.** Corrige D-062, D-065, D-067, D-072, D-084, D-106, D-112, D-121, D-146, D-154, D-157 y D-159. `record_move` pasa del catálogo de Codex al de Chronicon como herramienta de operación; Codex conserva `set_order`. Moves pierde `turn`: el turno es del juego y queda en Codex.
*Traza (2026-12-31): la nota de estado mecánico de la escena guarda también las pistas de escena (D-167).*

### D-161 · Propiedad y posesión
**Contexto.** D-020, D-034 y D-039 citaban una relación inventario↔dueño que nunca se definió, y D-121 dejó la posesión como «otra relación». Hacía falta separar de quién es un objeto, quién lo tiene, dónde está, cómo se lleva y si se usa, sin que el mundo físico dependa de un juego (D-011, D-142).
**Decisión.**
- **Cinco conceptos, cada uno en un solo sitio**: la propiedad (de quién es) y la posesión (quién lo tiene) están en la relación `ownership`; la ubicación (dónde está), en `location` (D-121); el porte (cómo se lleva) y el uso (si se usa), en el Spot de `location` (D-162).
- **Relación `ownership`** (nombre provisional): estructural, plantilla de serie (D-092). Posiciones:
  - `property`: exactamente uno, un inventario o un objeto con `id`.
  - `owner`: cero o más.
  - `possessor`: quien lo tiene sin ser el dueño, cero o más.
  - Vigente, tiene al menos un `owner` o un `possessor`. Varios `owner` son una copropiedad.
- **Participantes**: una criatura de Census o su personaje de Gens (las consultas siguen `same_being`), un conjunto o una organización de Nexus (D-039). Nunca un lugar ni un objeto.
- **Dónde va**: normalmente en el inventario, y así cubre sus líneas de nivel 1. Un objeto con `id` lleva relación propia solo si no coincide con la de su inventario; la validación avisa si la repite.
- **Dueño efectivo**: el de la relación propia del objeto; si no, el de su inventario; si el inventario no tiene relación y está dentro de un objeto (D-162), el de ese objeto, y así sucesivamente.
- **Poseedor efectivo**: el `possessor` del objeto; si no, el poseedor efectivo de su inventario. Para un inventario, sin `possessor`, es su `owner`. Sin relación en ningún punto de la cadena, nadie. Que un objeto tenga dueño no significa que lo tenga él.
- Sin relación no se presume ningún dueño: la propiedad solo se registra cuando importa.
- **Creación**: Mythos la crea al crear el inventario de un ser, con ese ser como `owner`, y cuando el DJ registra un dueño distinto. Los inventarios de lugares no la llevan salvo que el DJ la ponga.
- **Cambiar de inventario cambia la posesión, nunca la propiedad.** Al mover un objeto con `id`, Mythos mantiene su dueño efectivo en el mismo evento: crea o mantiene la relación propia si el dueño del destino es otro y la cierra si coincide. Cambiar de dueño es siempre un acto explícito.
- **Líneas de nivel 1**: si se mueven a un inventario con otro dueño, Mythos avisa y ofrece singularizarlas o llevarlas a un inventario aparte; si el DJ no hace nada, pasan a ser del dueño del destino.
- **Casos**, ilustrativos, cada uno en un solo evento, con historial en el objeto (D-034) y en la relación (D-039):
  - Robo y préstamo: se mueve el objeto y se mantiene el dueño.
  - Regalo y venta: se mueve y cambia el dueño; el pago es otro movimiento en el mismo evento.
  - Pérdida y abandono: al inventario del lugar, con dueño y sin poseedor; renunciar es dar de baja al `owner`.
  - Hallazgo: el dueño, si lo había, se mantiene.
  - Herencia: el DJ cambia el `owner` sin mover nada; hasta entonces figura el fallecido (D-130).
  - Mercancía: inventario de la tienda con el tendero como `owner`; un objeto en depósito lleva relación propia.
  - Confiscación: el dueño pasa a ser la organización.
- **Catálogo de Nexus**, nombres provisionales: condiciones `nexus.owns(who, property)` y `nexus.possesses(who, property)`; efecto `nexus.own(property, owners?, possessors?)`, que crea la relación o cambia sus participantes; lectura `belongings(who, as?)`.
**Consecuencias.** Corrige D-020, D-034, D-039, D-091 y D-121: la relación inventario↔dueño es `ownership`, y `nexus.own` es la tercera excepción a que un efecto no crea relaciones. Precisa D-124. Entra en el prototipo.

### D-162 · Porte, uso y contenedores
**Contexto.** Llevar un objeto encima admite muchas formas (en la mano, al cuello, envainado, en una mochila, oculto) y D-121 ya expresaba una parte con el Spot. Una etiqueta `readiness` de Inventarium, propuesta en otra sesión y nunca registrada, queda sustituida por esta decisión.
**Decisión.**
- **El porte es la ubicación respecto al portador**: `location` con el portador en `reference` y el Spot. Empuñar, envainar, ponerse o quitarse algo es un `nexus.locate` con su evento. No hay etiqueta de porte.
- **Modos del Spot**, lista cerrada: `held` (empuñado o sostenido), `worn` (puesto), `attached` (sujeto o colgado, sin usarse), `in`, `on` y `under` (D-121).
- **Uso**: se deduce del modo. `held` y `worn` son en uso; cualquier otro, encima sin usar. La activación de un poder es el `state` del objeto (D-120).
- **`part`**: texto libre, con un vocabulario sugerido: `right_hand`, `left_hand`, `both_hands`, `head`, `neck`, `torso`, `back`, `waist`, `arms`, `legs`, `feet`, `finger`. Las manos se escriben siempre así, y los paquetes solo basan reglas en ese vocabulario; una parte que no conocen es un `problem` (D-149).
- **`reference`** admite también una criatura de Census y un conjunto.
- Solo un objeto con `id` tiene porte o está en uso. Una línea de nivel 1 está encima de su portador sin más precisión y no tiene porte ni uso; para usarla como objeto, se singulariza. Se puede gastar sin singularizarla (D-168).
- **Coherencia**, sin bloquear: avisa y decide el DJ.
  - Las comprobaciones físicas las hace la validación de Mythos (ilustrativo: algo en `both_hands` y algo en `right_hand` del mismo ser).
  - Las de reglas las hace Codex con `check_gear` (D-163), tras cada `nexus.locate` sobre un ser con hoja y al resolver una acción. Devuelve `problem` con la corrección propuesta, que Mythos aplica con un evento si el DJ acepta.
- **Contenedores**: lo que hay dentro de un contenedor es un inventario ubicado `in` él, que se crea cuando hace falta; sus objetos no necesitan ubicación propia. Ubicar un objeto `in` otro queda para precisar algo que no es un contenedor con inventario; la validación avisa si contradice el inventario del contenedor. El inventario de un contenedor hereda dueño y poseedor del contenedor (D-161): si se roba la mochila, se mueve solo ella.
- **Oculto**: la forma física, en la ubicación; que no se sepa, en Vigil, con una `intel` restringida con `conceals`, conocida por el portador (D-052). Se descubre con `vigil.grant_knowledge` según el resultado de la prueba (D-105). No hay modo ni etiqueta de ocultación.
- **Catálogo de Inventarium**, nombres provisionales: `inventarium.has(being, object)` acepta cualquier ser y mira los inventarios de los que es poseedor efectivo; condición nueva `inventarium.uses(being, object)`, solo con ubicación directa `held` o `worn`; lectura nueva `gear(being)`: lo que lleva encima, con modo, `part` y si está en uso.
**Consecuencias.** Corrige D-121 (modos y referencias) y D-124. Entra en el prototipo.
*Traza (2026-12-31): una línea de nivel 1 se puede gastar sin singularizarla (D-168).*

### D-163 · Objetos en uso en Codex
**Contexto.** La hoja mecánica tenía **Equipment** (`item` · `entry`) con lo que se usa (D-154). Con D-162, ese dato está en Nexus.
**Decisión.**
- Mythos adjunta en cada llamada a Codex el `gear` de cada participante, con los `id` traducidos a Census (`same_being`), como los participantes y los objetos de la escena (D-149). Codex no consulta Nexus.
- Desaparece **Equipment** de la hoja.
- **Hoja mínima de objeto**: un objeto con `id` que se usa mecánicamente tiene hoja en `codex/sheets/` con `holder` y `entry`, y **Changes** e **History** si se aparta de la ficha. La propone `suggest_sheet` a partir del nombre y el Profile (D-152) y la acepta el DJ. Viaja con el objeto. Si sus estadísticas son únicas, hoja completa, sin `entry`.
- Los modificadores que vienen de objetos en uso son `derived`: se calculan a partir del `gear` y de la ficha de cada objeto, y nunca se guardan. Las condiciones duraderas siguen en **Active effects**.
- Catálogo de Codex: nueva lectura `check_gear(entity, gear)`, que devuelve `problem` con la corrección propuesta.
**Consecuencias.** Corrige D-154 (Equipment; cualquier objeto que se usa mecánicamente puede tener hoja; la hoja mínima de objeto entra ya y la completa sigue para después) y D-159; precisa D-149. Cómo se gastan la munición y los consumibles de nivel 1 lo fija D-168. Entra en el prototipo.
*Traza (2026-12-31): el gasto de munición y consumibles de nivel 1 lo fija D-168.*

### D-164 · Cierre de Nexus para el MVP
**Contexto.** A Nexus le quedaban dos puntos: la plantilla con nombre fijo que Pharos reconoce para lo que abarca un área (D-093) y las comparaciones ordinales de etiquetas en las condiciones (D-091). Además, D-092 trataba todas las plantillas de serie como editables, aunque varias las leen los módulos.
**Decisión.**
- **`area_extent`**: relación estructural, plantilla de sistema, que recoge lo que abarca un área (D-093).
  - Posiciones `area`, exactamente una, y `component`, cero o más. Una sola `area_extent` vigente por área; si hay más, la validación avisa.
  - Componentes: lugares, conexiones u otras áreas (subáreas), siempre su nota de Pharos. Nunca objetos, seres, organizaciones ni relaciones.
  - Sin ciclos: un área no puede ser componente de sí misma, directa ni indirectamente. La validación avisa y Pharos corta el recorrido, como en la cadena de ubicación (D-121). Precisa D-039 para este tipo.
  - `lifecycle`: `latent` (una frontera preparada en el guion), `ongoing` y `ended` (el área deja de existir; su nota se conserva). Un área vigente sin componentes es válida.
  - Sin etiquetas propias ni descripción obligatoria: las etiquetas del área van en su nota de Pharos.
  - Mythos crea la nota del área y su `area_extent` en el mismo evento. Las fronteras cambian con `nexus.add_participant` y `nexus.remove_participant` (ilustrativo: una conquista, con una baja y un alta en el mismo evento). No hacen falta herramientas nuevas: `pharos.in_area`, `areas_of` (D-102) y `get_relations(…, at)` (D-091).
  - Quién gobierna un área sigue siendo una relación narrativa de tipo libre entre la organización y el área (D-093).
- **Plantillas de sistema y editables.** Las plantillas de serie que leen los módulos son **de sistema**: `location`, `residence`, `workplace`, `culture_membership`, `religion_membership`, `same_being`, `ownership` y `area_extent`. Su nombre y sus posiciones son fijos; la saga solo puede añadir etiquetas sugeridas y sinónimos para mostrar, y la validación avisa si se renombran o se quitan. Las de parentesco son **editables** (D-092).
- **Comparaciones ordinales de etiquetas**: fuera del MVP. En las condiciones se comparan las etiquetas con `==` y `!=` (D-091); las de orden esperan a la jerarquía de etiquetas (D-029, D-030), que es transversal.
- **El modelo de Nexus queda cerrado para el MVP.**
**Consecuencias.** Corrige D-093 y precisa D-039 y D-092. Las demás cuestiones de Nexus las fijan D-014, D-039, D-040, D-091, D-092, D-161 y D-162.


### D-165 · Registro de la resolución en Codex
**Contexto.** El evento de Chronicon guardaba la lista Rolls (D-156), con datos del juego (`rules`, `game_result`). Los eventos viajan con las contribuciones a la saga (D-087), y Chronicon guardaba en su nota algo que redacta Codex (D-016). Chronicon debe usar solo lenguaje agnóstico de las reglas.
**Decisión.**
- **El evento solo guarda lo neutral**, en la sección **Check results**, una línea por prueba: `check` (la prueba), `result` (`success` o `failure`) y `nuance` (`benefit` o `cost`, opcional). `chronicon.check(scene, name)` lee de aquí. Una prueba que el DJ da por superada sin tirar solo deja esta línea.
- **Registro de la resolución**: una nota de Codex por resolución en `codex/rolls/`, con `event`, el enlace a su evento, y la lista **Rolls** de D-156: `rules`, `step`, `roll`, `choice`, `modifiers`, `game_result` y `override`.
- **Escritura**: Codex escribe su nota con `apply`, citando el evento (D-145); Mythos añade el origen de los dados y escribe Check results en el evento. Las dos cosas van en el mismo evento: todo o nada.
- Una acción libre, que resuelve el DJ sin Codex (D-066), no deja registro en Codex; solo Check results, si responde a una prueba.
- Como `codex/` no viaja con las contribuciones (D-147), ningún dato del juego llega a la saga. La resolución sigue siendo reproducible dentro de la campaña, y el registro de la sesión (D-068) se compone con el evento y su registro.

**Consecuencias.** Corrige D-063, D-064, D-067, D-070, D-071, D-079, D-089, D-105, D-116, D-145, D-151, D-156 y D-159. El matiz del resultado común pasa a su propia columna, `nuance`.


### D-166 · Paquetes de extensión y reglas de la campaña
**Contexto.** D-147 ponía las reglas de la campaña en una nota (`codex/house_rules.md`) y lo que no cupiera, en un paquete fuera de la bóveda. Los marcos de campaña (ilustrativo: Zetyar, para Daggerheart) añaden reglas propias de un mundo para un juego, y son reglas como las de cualquier paquete.
**Decisión.**
- La pila tiene un **paquete base** y, detrás, **paquetes de extensión**, todos con el mismo formato, instalación y validación (D-147).
- Cada extensión declara `extends` (el paquete que amplía y sus versiones) y su ámbito, `scope`:
  - `saga`: las reglas de un mundo para un juego (ilustrativo: un marco de campaña);
  - `campaign`: los ajustes del DJ para su campaña.
- El orden en `rules_packages` es siempre: base, paquetes de saga, paquetes de campaña.
- Todos se instalan en la carpeta del usuario, con versión exacta. **Desaparece `codex/house_rules.md`.**
- Una extensión añade, quita o sustituye un elemento entero por su clave, o cambia valores sueltos, nombrándolos con la ruta del elemento.
- Quien abra la campaña necesita sus paquetes instalados; si falta uno, la campaña se lee pero no se resuelven acciones (D-147).
- **Prototipo**: la pila completa, porque la partida de prueba usa un paquete de saga.

**Consecuencias.** Corrige D-072, D-089, D-117, D-147 y D-154.

### D-167 · Ampliaciones del motor de Codex
**Contexto.** Las reglas de un marco de campaña (ilustrativo: Convoyes, La Deuda de Sangre y El Precio de Zetyar) piden mecanismos que el motor no tenía. Todos son genéricos y no llevan el nombre de ningún juego.
**Decisión.**
- **Pistas** (`tracks`): un valor con límites, un valor inicial (que puede ser una expresión, por ejemplo una tabla), una dirección y lo que pasa al llegar al final (efectos o el fin de la escena). Son de la campaña, como estado de la campaña en `codex/system.md`, o de una escena, en la sección **Tracks** de su nota de estado mecánico (D-160). Una cuenta atrás es una pista. Una pista puede ser un contador visible en la vista (D-143).
- **Umbrales** (`thresholds`) sobre cualquier valor guardado: al alcanzarse, aplican sus efectos una sola vez, y quedan anotados en History. Si el valor vuelve atrás, los efectos permanecen, salvo que el paquete diga lo contrario.
- **Reacciones** (`triggers`): efectos que se disparan tras cada resolución, al abrir o cerrar una escena, o al cerrar la sesión. Llevan condiciones en el lenguaje de Codex, que pueden incluir lo que el DJ declaró al abrir la escena (ilustrativo: qué tiradas cuentan).
- **Acciones del DJ**: tipos de acción cuyo `actor` es el DJ, sin `id`, con coste en el estado de la campaña.
- **Marcas**: un estado mecánico pequeño sobre una entidad sin hoja, en la sección **Marks** de `codex/system.md` (`entity` · `mark` · `event`). Una entidad con hoja la lleva en sus efectos activos.
- **Usos limitados** (`uses`): por escena, por sesión real (D-086) o por campaña. Mythos pasa la escena y la sesión en curso en la llamada (D-142), y Codex los cuenta a partir de sus registros (D-165), sin guardarlos aparte.
- **Efectos en el mundo propuestos**: `done` puede incluir efectos en el lenguaje común (D-083). Codex nunca los escribe, y el guion sigue sin leer Codex (D-153).
- **Aprobación del DJ**: todo lo que disparan las reglas (pistas, umbrales, reacciones, marcas, usos y efectos en el mundo) llega a Mythos como propuesta. El DJ lo aprueba, lo modifica o lo descarta, y lo aceptado se aplica en un evento (D-145); lo modificado queda en el registro como `override` (D-156). Además, el DJ puede cambiar en cualquier momento el valor de una pista o de un contador (`change`, D-144) y decidir si se ve en la vista. La vista solo muestra lo aprobado (D-143).
- **Prototipo**: todo entra, para jugar Zetyar con sus reglas. El paquete base de Daggerheart incluye sus cuentas atrás.

**Consecuencias.** Corrige D-070, D-072, D-144, D-149, D-158 y D-160. Las reglas de Zetyar se escriben como paquete de saga junto con el paquete base de Daggerheart, a partir de la maqueta del marco y del SRD, nunca de memoria.

### D-168 · Suministros: munición y consumibles de nivel 1
**Contexto.** D-163 dejó abierto cómo gasta Codex la munición y los consumibles que son líneas de nivel 1 de un inventario, sin nota propia. Codex no las ve, porque Mythos solo le pasa el `gear`, y su nombre es texto libre. Singularizarlas una a una no tiene sentido.
**Decisión.**
- **Suministros**: Mythos adjunta en cada llamada a Codex las líneas de nivel 1 de los inventarios de los que el actor es poseedor efectivo (D-161), con el inventario, el nombre y la cantidad, igual que el `gear` (D-163).
- **Qué es cada línea para el juego**: Codex la asocia por su nombre a una ficha del catálogo del paquete y la propone; el DJ la confirma una vez, y la asociación vale para toda la campaña, en la sección **Supplies** de `codex/system.md` (`name` · `entry`). Sin asociación confirmada, la línea no tiene efecto mecánico.
- **Gasto**: usar un consumible es un tipo de acción cuyo parámetro puede ser un objeto con `id` o una línea (inventario y nombre); gastar munición lo declara el tipo de acción que la consume, si el juego la cuenta. En los dos casos, `done` propone `inventarium.remove_item(inventory, name, quantity)`, que Mythos aplica en el mismo evento si el DJ lo aprueba (D-167). Codex no escribe en Inventarium.
- Si el juego no lleva la cuenta de algo, no se gasta: lo decide el paquete.
- La validación avisa de nombres de línea casi iguales en una misma campaña, sin bloquear.
- **Prototipo**: entra, con los consumibles del paquete de Daggerheart; qué consume munición se comprueba en su SRD al escribir el paquete.

**Consecuencias.** Corrige D-149, D-162 y D-163. La asociación por nombre exige nombres de línea estables.

### D-169 · Licencia de las sagas
**Contexto.** El reparto de derechos y el cobro por contribuir (D-057, D-058) iban contra el espíritu abierto de Openlore, que necesita difusión. Aun así, una saga publicada debe estar protegida.
**Decisión.**
- Cada creador elige la licencia de su saga:
  - **CC BY-SA 4.0**, por defecto: se permite todo, también vender, citando a los autores y con la misma licencia.
  - **CC BY 4.0**: se permite todo, citando a los autores.
  - **CC BY-NC-SA 4.0**: solo uso no comercial. No es una licencia abierta.
- Va en `license`, en la nota de saga (D-096). Una saga sin publicar no la necesita.
- Contribuir es aceptar esa licencia (D-055). Openlore no adquiere derechos sobre las sagas.
- La autoría se cita a partir del historial de la saga.
- Explotar una saga fuera de su licencia exige el acuerdo de todos sus autores y no pasa por Openlore.
**Consecuencias.** Sustituye a D-057 y D-058. La licencia no se puede retirar de lo ya publicado. Una saga solo puede incluir contenido de terceros compatible con su licencia. Abierto: cómo se presenta la lista de autores y cómo cambia de licencia una saga con varios autores.
