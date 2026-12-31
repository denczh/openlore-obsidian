# Nexus — Relaciones entre entidades

*Estado: modelo de relación y funcionamiento definidos (D-014, D-039, D-040); formato de nota (D-089); catálogo MCP (D-091); propiedad, posesión y porte (D-161, D-162); **cerrado para el MVP** (D-164). Nexus era antes el nombre del servidor de tramas, hoy Chronicon (D-013).*

## Propósito

Guardar **todas las relaciones** entre entidades de Openlore, sean del servidor que sean: posesión, ubicación de objetos, relaciones personales, organizaciones, criatura↔lugar… Capa abstracta.

## Modelo de relación (D-014, D-039)

- `id`, como toda entidad.
- **Tipo libre** (`type`): sin catálogo cerrado; pueden aparecer tipos nuevos y relaciones únicas.
- **Participantes**, cada uno con su **posición**; en la nota, los participantes se enlazan en el frontmatter (`participants`) y la posición de cada uno va en la sección **Participants** del cuerpo (D-053, D-089). Dirigida: posiciones distintas (ilustrativo: `lord` / `vassal`). Mutua: la misma posición (`spouse` / `spouse`). Cada participante lee la relación desde su posición.
- **Descripción**: cuenta el origen de la relación.
- **Estado**: su conjunto de etiquetas dinámicas (D-030), en la sección **Labels**.
- **Historial**: el de esas etiquetas y el de las altas y bajas de participantes, en el que solo se añade. Cada entrada recoge el cambio y el evento de Chronicon que lo causó, en la sección **History** (D-062).

Reglas:
- Solo participan entidades con `id` (D-017).
- Las relaciones pueden ser **n-arias**. Una **organización** es una relación n-aria, desde un grupo pequeño (hermanos) hasta uno grande (un gremio, un reino). Por ahora, la forma de gobierno de una organización se marca con etiquetas (D-042).
- Una relación vigente (`ongoing`) tiene **al menos un participante**; las de un solo participante son válidas (ilustrativo: un conflicto contra uno mismo, D-061). Una relación `latent` o `ended` puede no tener ninguno.
- Una relación puede ser **participante de otra** (ilustrativo: dos gremios rivales). No se restringen los ciclos.
- **Altas y bajas**: proceso sencillo; quedan en el historial. La lista de participantes muestra a los actuales.
- Una relación no simétrica se modela con una o dos relaciones dirigidas.
- Las relaciones **no tienen nivel de detalle**.

## Clases de relación (D-039)

- **Estructurales** (`kind: structural`): las crea el propio sistema (Census↔Gens, de tipo `same_being`, con `creature` y `character`, plantilla de serie, D-025, D-128; propiedad y posesión, `ownership`, D-161; criatura↔residencia, D-136; lo que abarca un área, `area_extent`, D-093, D-164). Pueden no tener descripción.
- **Narrativas** (`kind: narrative`): forman parte de la historia.

Las estructurales se pueden filtrar en las consultas y en el grafo.

## Relaciones secretas (D-039)

Existen relaciones secretas a las que los jugadores no tienen acceso. Su secreto es información restringida de Vigil, que registra quién la conoce (D-052); la protección técnica es de Epos y Mythos (D-044).

## Etiquetas (D-030)

Las relaciones llevan etiquetas del eje común Identity, Impressionist, Realist (D-029; nivel en `label_detail`, estáticas en `labels`, D-089); el nivel de una etiqueta es independiente del nivel de detalle de cualquier entidad. La entidad de la relación cuenta su origen; las etiquetas dinámicas, con su historial, recogen cómo evoluciona.

## Funcionamiento (D-040)

- **Vigencia**: una relación no se borra al terminar; se cierra. Su ciclo de vida es la etiqueta dinámica reservada `lifecycle`: `latent` (preparada en el guion), `ongoing` (vigente) y `ended` (terminada), con su historial. Solo las `ongoing` cuentan como vigentes.
- **Plantillas de sistema** (D-164): `location`, `residence`, `workplace`, `culture_membership`, `religion_membership`, `same_being`, `ownership` y `area_extent`, con nombre y posiciones fijos porque los leen los servidores; la saga solo añade etiquetas sugeridas y sinónimos. Las de parentesco son editables (D-092).
- **Áreas** (D-093, D-164): `area_extent`, con un `area` y sus `component` (lugares, conexiones o subáreas), una vigente por área, sin ciclos y sin etiquetas propias. Pharos calcula la pertenencia.
- **Plantillas de tipo opcionales** (`nexus/types/`): posiciones (`positions`), sinónimos (en `aliases`) y etiquetas sugeridas (`suggested_labels`) de un tipo. Una herramienta sugiere los tipos ya usados antes de crear uno nuevo.
- **Una nota por relación** en `nexus/relations/` (D-089), con los participantes enlazados en el frontmatter para el grafo de Obsidian. El historial va en el cuerpo de la nota y solo se añade (D-053).
- **Relaciones derivadas** (ilustrativo: primos): se calculan en la consulta; no se guardan ni son hechos canónicos (D-092).
- **Herramientas**: ver el catálogo MCP (D-091).
- **Ubicación** (D-112, D-121): relación estructural `location` (`occupant`, `reference`), plantilla de serie, para PJ, objetos con `id`, inventarios y PNJ cuya posición fija el DJ. La referencia es un lugar, una conexión (en tránsito), un objeto, un personaje, una criatura o un conjunto (D-162). La sección opcional **Spot** precisa el modo (`held`, `worn`, `attached`, `in`, `on`, `under`; D-162), `part`, `wall` y `x`, `y`, `z` en metros. Pharos calcula el lugar y el punto.
- **Residencia, trabajo y pertenencia** (D-136): relaciones estructurales, plantillas de serie: `residence` (`resident`, `lodging`), `workplace` (`worker`, `workplace`), `culture_membership` (`member`, `culture`) y `religion_membership` (`member`, `religion`). Varias criaturas pueden compartir la misma (ilustrativo: una familia); quien cambia causa baja y abre la suya. Una sola residencia vigente por criatura.
- **Avisos narrativos** (PNJs aislados, tensiones sin eventos, ocasiones para ofrecer insignias Partnership o Leadership, D-036): Nexus aporta las consultas; Mythos presenta los avisos al DJ.

## Propiedad, posesión y porte (D-161, D-162)

- **`ownership`**: relación estructural, plantilla de serie, con `property` (un inventario o un objeto con `id`), `owner` y `possessor` (cero o más cada uno; al menos uno vigente). Participan criaturas o personajes, conjuntos y organizaciones; nunca lugares ni objetos.
- Va normalmente en el inventario; un objeto lleva relación propia solo si difiere. **Dueño efectivo**: objeto → inventario → contenedor. **Poseedor efectivo**: `possessor` del objeto o el del inventario; en un inventario sin `possessor`, su `owner`; sin relación, nadie.
- Cambiar de inventario cambia la posesión, nunca la propiedad: Mythos mantiene el dueño al mover. Sin relación no se presume dueño.
- **Porte**: `location` con el portador en `reference`. **Uso**: modos `held` y `worn`; los demás, encima sin usar. `part` con vocabulario sugerido; las manos (`right_hand`, `left_hand`, `both_hands`), fijas. Solo objetos con `id`.
- Lo oculto es Vigil (`conceals`, D-052), no un modo.

## Relaciones derivadas (D-092)

- Se definen en una plantilla de tipo con la sección **Chains**: una cadena de pasos por línea (alternativas entre sí), cada paso de una posición a otra dentro de un tipo. Ilustrativo: `parentage(child → parent) · siblinghood(sibling → sibling) · parentage(parent → child)`.
- Un tipo es guardado o derivado, nunca ambos. Un paso puede usar otro tipo derivado, sin ciclos entre definiciones.
- Repetición con `+`, con tope opcional (`+3`). Solo cuentan las relaciones `ongoing`; extremos distintos; sin condiciones sobre los pasos intermedios.
- Sin `id`, nota, `lifecycle`, etiquetas ni historial. Se usan en condiciones con `nexus.related` y en lectura con `get_relations(…, derived)`.
- **Plantillas de parentesco de serie**, que Mythos copia al crear una saga y la saga puede cambiar: guardados `parentage`, `siblinghood`, `marriage`; derivados `grandparentage`, `ancestry`, `cousinhood`, `in_law` (nombres provisionales).

## Catálogo MCP (D-091)

Nombres provisionales.

- **Consultas para condiciones** (D-083): `nexus.label(relation, name)` (por ahora solo `==` y `!=`), `nexus.labeled(relation, label)`, `nexus.active(relation)`, `nexus.related(a, b, type?)` (también tipos derivados), `nexus.member(entity, relation, position?)` (participación directa) y `nexus.count(entity, type, position)` (D-043), `nexus.owns(who, property)` y `nexus.possesses(who, property)` (D-161).
- **Escritura usable como efecto**: `nexus.set_label(relation, name, value)`, `nexus.add_participant(relation, entity, position)`, `nexus.remove_participant(relation, entity)`, `nexus.open(relation)`, `nexus.close(relation)`, `nexus.locate(occupant, reference, spot?)` (D-121) y `nexus.lodge(residents, lodging)` (D-141) y `nexus.own(property, owners?, possessors?)` (D-161). Un efecto no crea relaciones, salvo `nexus.locate`, `nexus.lodge` y `nexus.own`: las del guion se escriben de antemano con `lifecycle: latent` y un efecto las abre.
- **Operación** (Mythos y el DJ): `create_relation(type, kind, participants, description?, labels?)`, también para las estructurales; `edit_relation`; `create_type`, `edit_type`, `suggest_types(text)`; y las de escritura.
- **Lectura** (Mythos y la IA): `get_relations(entity, type?, kind?, at?, derived?)`, `members(relation, at?, indirect?)`, `memberships(entity, indirect?)`, `path_between(a, b, max_depth?)`, `neighborhood(entity, depth, kind?)`, `history(relation)`, `belongings(who, as?)` (D-161); avisos `isolated(scope)`, `stale_labels(range)` y `new_bonds(since)`.
- Toda escritura, incluida la creación, se aplica mediante un evento (D-062), que queda en History.

## Qué NO hace

- Vincular una hoja mecánica con su entidad → **Codex** (`holder`, D-154).
- Describir las entidades en sí → Pharos, Gens, Census, Inventarium, Codex, Cultus.
- Registrar eventos → **Chronicon** (Nexus solo los referencia).
- Quién sabe qué → **Vigil** (D-052).
- Jerarquía y conexiones entre lugares → **Pharos** (D-028).
- Invariantes → **Cultus** (D-027).

## Fuera del MVP (D-164)

- Comparaciones ordinales de etiquetas en las condiciones: esperan a la jerarquía de etiquetas (D-029, D-030). Hasta entonces, solo `==` y `!=`.
