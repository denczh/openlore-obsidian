# Census — Población y criaturas

*Antes llamado Bestiarium (D-021).*

*Estado: cerrado para el MVP. Contenido y niveles (D-029, D-031, D-032); entidades y notas (D-132); características y hogares (D-133); población (D-134); roles (D-135); residencia y localización (D-136); agendas (D-082, D-137); generación (D-043, D-138); etiquetas y muerte (D-139); alcance (D-140); catálogo MCP (D-141); perfil neutral (D-152).*

## Propósito

La población y las criaturas del mundo: cómo es la gente de cada lugar, qué roles existen, qué criaturas concretas hay, dónde están y qué hacen. La **entidad principal** es la criatura (D-029, D-031). Cuando se pone el foco en un PNJ, se crea su entrada en Gens, vinculada a la de Census mediante Nexus (D-025); la entrada de Census se conserva. Todo personaje de Gens tiene entrada en Census (D-026). Capa de mundo físico, agnóstico de reglas (D-011).

## Entidades (D-132)

| Entidad | Carpeta | Qué es |
|---|---|---|
| **Característica** | `census/characteristics/` | Un rasgo por el que se clasifica a la población y sus grupos |
| **Hogar** | `census/households/` | Un tipo de familia y cómo se compone |
| **Población** | `census/populations/` | Cómo es la gente de un lugar |
| **Rol** | `census/roles/` | Lo que comparten quienes ocupan un mismo papel |
| **Criatura** | `census/creatures/` | Un ser concreto, o un conjunto de seres intercambiables |
| **Agenda** | `census/agendas/` | Qué hace su titular, dónde y con qué prioridad |

Las carpetas son planas. Census no tiene nota de ajustes.

## Criatura (D-132)

- **Frontmatter**: `detail` y `label_detail` (obligatorias), `labels`, `roles` (lista ordenada) y `quantity` (solo en un conjunto).
- **Secciones**: **Characteristics** (`characteristic` · `group`), **Profile**, opcional, **Labels** e **History**.
- **Profile** (D-152): cómo es el ser para cualquier juego, con el vocabulario neutral (amenaza, táctica, tamaño, puntos fuertes y débiles…), sin estadísticas. Va normalmente en el rol y la criatura lo hereda; lo suyo sustituye a lo heredado.
- **Fuera de la nota**: residencia, ubicación, cultura y religión (Nexus) y agenda (su propia nota). La posición y la población se calculan.
- **Especie y tipo**: la especie es la característica `species`; un tipo de criatura con rasgos o rutina comunes es un rol.
- **Animales y monstruos** son criaturas como las demás, con las características que tengan sentido. Sin cultura, no se les aplican invariantes ni Cultus propone su nombre.
- **Nombre**: descriptivo hasta recibir el foco (ilustrativo: «Herrera del puerto 2»); ningún servidor deduce nada de él. Al recibir el foco, ni el nombre ni el `id` de esta nota cambian: el nombre propio vive en Gens.
- **Conjunto** (`quantity`): comparte características, roles, agenda, residencia y ubicación, y está en un solo sitio. Separar a uno crea su nota y resta 1; es obligatorio para ponerle el foco o para que le pase algo solo a él. Las bajas restan; en un combate, Codex dice cuántas y Mythos ofrece la resta (D-153). Si cada miembro tiene su nota, el grupo es una organización de Nexus (D-039).

## Niveles de detalle (D-029, D-135)

El nivel es de cada criatura, nunca de una zona (D-029, D-031). Va en `detail`, sigue al contenido de la nota y Census lo actualiza, también a la baja.

| Nivel | Qué tiene la criatura |
|---|---|
| 1 · Basic | Solo características |
| 2 · Behavioral | Uno o varios roles (ilustrativo: soldado y devoto de una religión), sin agenda base |
| 3 · Agentive | Roles y una agenda base, propia o de un rol: se puede calcular qué hace y dónde está |

Que una zona tenga roles o agendas no obliga a que sus habitantes suban de nivel: lo decide el DJ al asignar los roles.

Además, el eje común de etiquetas: Identity, Impressionist, Realist (D-029, D-030).

## Características y hogares (D-133)

- Comunes a toda la saga. Sección **Groups** (`group` · `description` · `requires`). Se citan por su nombre corto (ilustrativo: `age: adult`).
- **De serie**: `species`, `sex`, `age`, `occupation` (sin grupos), `wealth`, `culture`, `religion` y `household`. Cada saga añade las suyas y cambia los grupos; los nombres `species`, `sex`, `culture`, `religion` y `household` son fijos.
- `culture`, `religion` y `household` solo aparecen en la población; en el individuo son relaciones de Nexus (D-023, D-031, D-050).
- **`requires`**: qué otros grupos exige un grupo. Limita al generador, no al DJ. Expresa lo que no tiene sentido en ese mundo; lo que una cultura prohíbe es una invariante.
- **Hogar**: secciones **Members** (`member_kind` · `min` · `max` · `requires`) y **Bonds** (`type` · `position` · `member_kind`), con los parentescos de Nexus (D-092). De serie: persona sola, pareja, pareja con hijos, y un progenitor con hijos.

## Población (D-134)

- Como máximo una por lugar; `place` enlaza al lugar. El lugar raíz tiene siempre una, aunque esté vacía.
- **`residents`** (guardado): estimación de la gente que vive allí y no tiene nota propia, sin contar los lugares contenidos con población propia. No cambia por un viaje: solo si un residente pasa a tener nota o si un evento afecta a la gente anónima.
- **`inhabitants`** (calculado): `residents`, más las criaturas vivas con nota que están allí, más los habitantes de los lugares contenidos con población propia. Si falta algún dato, es un mínimo.
- **Toda criatura forma parte siempre de una población**: la del lugar donde está ahora o la del contenedor más cercano que la tenga (D-031).
- **Characteristics** (`characteristic` · `group` · `weight` · `requires`): proporciones relativas de los residentes sin nota. Una fila con `requires` sustituye a la general del mismo grupo cuando se cumple.
- **Herencia por característica**: la que falta se toma del contenedor más cercano; la que se define sustituye entera a la heredada.
- **Invariants**: cambio local de `prevalence` (D-043).
- Describe, no obliga: el DJ puede crear a mano a cualquiera.
- La población de un **área** se calcula con los lugares que abarca.

## Roles (D-051, D-135)

- La descripción recoge posición social, costumbres y afinidades. Pueden ser tan específicos como quiera el creador (ilustrativo: «aristócrata», o bien «familia real», «alta nobleza», «infanzones»).
- **Asignación**: solo a criaturas, en `roles`, mediante un evento. El primero es el principal.
- **Conditions**: quién puede tenerlo (características, zona, pertenencia a una organización…). Lo permiten, no lo asignan; si no se cumplen, Mythos avisa sin bloquear.
- **Profile**, opcional: el perfil neutral de quienes tienen el rol (D-152).
- **Jerarquía** con `parent`: un rol derivado cuenta como su superior. La descripción se acumula; las condiciones y la agenda base propias sustituyen a las heredadas; **Removed** solo anula. La versión efectiva se calcula con `resolve(role)`.
- Los roles no son invariantes (D-027): describen, no prescriben, y no llevan sanción.

## Dónde está una criatura (D-136)

Se toma lo primero que exista:

1. su `location` en Nexus (D-112, D-121);
2. su agenda;
3. su `residence`: dónde se aloja ahora, aunque sea temporal;
4. el lugar raíz, con aviso de la validación.

Residencia, lugar de trabajo, cultura y religión son relaciones de Nexus (`residence`, `workplace`, `culture_membership`, `religion_membership`) que varias criaturas pueden compartir, como una familia. Mythos pide un lugar al crear cualquier criatura.

## Agendas (D-082, D-137)

- **Titular** (`holder`): una criatura, un rol o un lugar de Pharos; nunca la nota de Gens. **Base** (`kind: base`), una por titular y nunca de un lugar, o **eventual** (`kind: eventual`), que activa un evento y caduca.
- **Slots**: `from` · `to` · `duration` · `purpose` · `place` · `activity` · `mode`. `from` y `to` son la ventana en la que se puede hacer; `duration`, lo que necesita desde que llega.
- **Prioridad** (`purpose`), de mayor a menor: `emergency`, `commitment`, `work`, `rest`, `family`, `community`, `leisure`. A igual prioridad: eventual sobre base; entre eventuales, individual, de rol y de lugar, y después la más reciente; entre bases, la propia y después las de los roles, en su orden.
- **Decisión**: elige la franja abierta más prioritaria y va por la ruta más rápida sin bloqueos (D-095). Vuelve a decidir al abrirse, terminar o cerrarse una franja, al cambiar sus agendas, al acabar una escena y en cada lugar del camino.
  - Sale con antelación solo si interrumpe algo menos importante; a igual prioridad, termina lo que hace.
  - Si no puede llegar a tiempo o no hay ruta, descarta la franja y pasa a la siguiente; sin ruta, Mythos avisa.
  - Sin nada abierto, va a su residencia.
- **`place`**: un enlace, el nombre de un tipo de relación (`residence`, `workplace`…) o vacío, si se hace donde esté.
- **Activations** (`event` · `merge` · `until` · `until_event`): `insert` compite según su prioridad; `replace` anula las capas anteriores mientras dura.
- La agenda de un lugar afecta a quien está allí al activarse o llega mientras dura, hasta que termina, aunque salga.
- Asistir a una escena se impone a todo (D-081).
- No hay modificadores permanentes: un cambio permanente es otro rol o una nueva agenda base, mediante un evento.
- La posición es una simulación determinista desde el último punto seguro; no es un hecho canónico (D-032).

## Generación (D-138)

- Census devuelve **propuestas** y no escribe nada. Al aceptarlas, Mythos lo escribe todo en un evento.
- El azar de la creación es de Census; el del juego, de Codex (D-063).
- **Individuos**: a partir de las proporciones de la población, con lo que fije el DJ y las condiciones del rol.
- **Familias**: a partir de un hogar; comparten especie, cultura, religión, renta y residencia. También la familia de una criatura que ya existe.

## Invariantes de Cultus (D-027, D-043, D-138)

Las invariantes son normas que impone una cultura y viven en Cultus. Pueden transgredirse, pero la transgresión es tan rara como indique la cultura y tiene consecuencias. Census las aplica al generar criaturas:

- Por cada norma que le afecta, Census sortea primero con `prevalence` si la transgrede y después busca a alguien que la cumpla o la incumpla.
- Un rol exento (`exemptions`) es una **excepción legítima**, no una transgresión, y no se sortea.
- Una transgresión sobre características sale ya en la propuesta; sobre relaciones, la propuesta la señala y el DJ la concreta o la descarta.
- Si es secreta, Mythos crea la `intel` restringida, sin conocedores hasta que un implicado reciba el foco (D-052).
- Las combinaciones de características no posibles en una cultura se expresan como invariantes (D-031, D-043).
- Una criatura creada a mano no pasa por el sorteo: `check_invariants` avisa y nunca bloquea (D-004).
- A un individuo sin roles no le alcanzan `applies_to` ni `exemptions` expresados por rol; sí los expresados por grupos de características (D-043).
- El `id` de Census es la identidad del personaje en las comprobaciones de Cultus (D-026).
- Las transgresiones aparecen en Mythos como avisos narrativos (D-040).

## Etiquetas y muerte (D-139)

- Las etiquetas viven en Census hasta que la criatura recibe el foco y, desde entonces, solo en Gens.
- Las criaturas usan la etiqueta reservada `life` (D-130); los conjuntos restan de `quantity`.
- Un muerto no cuenta en `inhabitants`, no sigue su agenda, queda donde murió salvo que se ubique el cuerpo y no cubre papeles por rol.

## Alcance en el MVP (D-140)

- **Dentro**: generar individuos y familias, calcular dónde está una criatura y quién está en un lugar, y encuentros con los PJ (D-085).
- **Zona entera**: es pedir tantos individuos como `residents`; a partir de 100 criaturas, Mythos pide confirmación.
- **Fuera**: criaturas que reaccionan unas a otras, encuentros entre PNJ sin PJ, simulación continua, generación de fauna y notas de especie.

## Catálogo MCP (D-141)

Nombres provisionales. Las consultas admiten también el `id` de Gens.

- **Condiciones**: `census.characteristic(creature, name)`, `census.has_role(creature, role)`, `census.lives_in(creature, place)`, `census.present(creature, place)`, `census.inhabitants(place)`, `census.label(creature, name)`, `census.labeled(creature, label)`, `census.alive(creature)`.
- **Efectos**: `activate_agenda(agenda, merge, until? | until_event?)`, `end_agenda(agenda)`, `assign_role(creature, role)`, `remove_role(creature, role)`, `set_characteristic(creature, name, group)`, `set_label(creature, name, value)`, `adjust_residents(place, amount)`, `adjust_quantity(creature, amount)`.
- **Operación** (Mythos y el DJ): `create_*` y `edit_*` de sus seis entidades, `split(creature, quantity)`, `hand_over_labels(creature)`.
- **Lectura y generación** (Mythos y la IA): `generate(place, count?, role?, characteristics?, household?, relative_of?)`, `whereabouts(creature, at?)`, `itinerary(creature, from, to)`, `population(place)`, `creatures(place?, role?, characteristics?, at?)`, `profile(creature)`, `history(creature)`, `resolve(role)`, `suggest_roles(creature)`, `suggest_characteristics(text)`.

## Responsabilidades

- Características, hogares, poblaciones, roles, criaturas y agendas.
- Posición calculada de las criaturas.
- Renderizaciones para jugadores bajo demanda (servicio común de imágenes, D-019).

## Qué NO hace

- Personajes con nombre y seguimiento → **Gens** (D-025).
- Dónde está un lugar o cómo se llega → **Pharos** (las criaturas usan su enrutador).
- Objetos → **Inventarium**.
- Relaciones (cultura, religión, residencia, lugar de trabajo, parentesco, organizaciones…) → **Nexus** (D-014, D-136).
- Definir qué combinaciones permite cada cultura y las demás invariantes → **Cultus** (D-023, D-043). Census las aplica.
- Estadísticas y tiradas → **Codex** (D-011, D-063).
- Quién conoce un secreto → **Vigil** (D-052).
- Cuándo y cómo se produce un encuentro → **Chronicon** (D-012, D-085).

## Preguntas abiertas

- Por medir en la implementación: el coste de calcular quién está en un lugar con miles de criaturas con agenda (D-140).
- Después del MVP: simulación basada en agentes, encuentros entre PNJ, notas de especie, generación de fauna, ir al lugar más cercano de una clase y seguir a otra criatura (D-137, D-140).
