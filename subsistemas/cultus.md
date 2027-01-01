# Cultus — Culturas

*Estado: entidades y estructura propia (D-041), campos de la cultura (D-042), invariantes (D-027, D-043), catálogo de rasgos (D-046), simplificación (D-047), tonos (D-048), idioma (D-049), religión (D-050), herencia (D-051); nombres de propiedades (D-089); catálogo MCP (D-090).*

## Propósito

Las culturas del mundo y lo que las define. Capa abstracta (D-023).

## Entidades

- **Cultura** (entidad principal, `cultus/cultures/`). Sus idiomas con su función, sus religiones con su estatus, su cultura madre (`parent`), sus invariantes y sus rasgos son estructura propia de Cultus (D-041). Una cultura puede derivarse de otra (D-051). Campos en D-042.
- **Idioma** (`cultus/languages/`): pocas variables que dan tono sonoro; con ellas se generan nombres y texto inventado creíble (D-048, D-049).
- **Religión** (`cultus/religions/`): pocas variables que dan tono de creencia; aporta a los nombres, las invariantes, los roles y la ambientación (D-048, D-050).
- **Invariante** (`cultus/invariants/`): norma reutilizable que cada cultura adopta con sus parámetros (D-043).
- **Rasgo** (`cultus/traits/<campo>/`): valor del catálogo común a la saga del que toman sus valores los campos descriptivos de la cultura. El catálogo es abierto; una herramienta sugiere los rasgos existentes antes de crear uno nuevo. Culturas vecinas pueden compartir rasgos (D-046).

## Modelo de la cultura (D-042, D-046)

- **Identidad**: `id`, nombre real (título y `aliases`, D-053), `endonym` (cómo se llama a sí misma), `exonyms`.
- **Estructura propia** (D-041):
  - `parent`: cultura madre, opcional (D-051).
  - `languages`: cada idioma con su función (`function`: `primary`, `trade`…), en la sección **Languages**. El idioma litúrgico es de la religión (D-050).
  - `religions`: cada religión con su reconocimiento (`recognition`: `official`, `majority`, `tolerated`, `persecuted`), en la sección **Religions**.
  - `invariants`: las normas que adopta, con sus parámetros en la sección **Invariants** (ver «Modelo de las invariantes»).
- **Campos descriptivos**, con valores del catálogo de rasgos (D-046):
  - Del MVP: `kinship` (matrimonio, descendencia, residencia tras el matrimonio y herencia) y `stratification` (estamentos, castas o sociedad igualitaria, y movilidad social).
  - Opcionales: `gender_roles`, `rites_of_passage`, `values`, `taboos`, `aesthetics` y `calendar` (incluye las festividades).

## Modelo de las invariantes (D-043)

- **La norma** (`cultus/invariants/`), reutilizable entre culturas:
  - `id`
  - `statement`: el enunciado, que es la descripción de la nota.
  - `constrains`: lo que restringe, en la sección **Constrains**: condiciones del lenguaje común (D-083), una por línea, que deben cumplirse todas. La referencia `member` es cada miembro del ámbito, con el `id` de su entrada en Census (D-026). Ilustrativo: `nexus.count(member, type: marriage, position: spouse) <= 1`.
  - Una línea que el módulo no sabe leer es una nota para el DJ: se admiten **invariantes solo narrativas**, que no se comprueban.
- **La adopción** (en la sección **Invariants** de la nota de la cultura, D-053, D-089), con los parámetros propios de cada cultura:
  - `invariant`: la norma que adopta.
  - `source`: costumbre (`custom`), ley (`law`) o religión (`religion`). Si es religión, la columna opcional **`religion`** enlaza la religión concreta (D-050): la norma solo se aplica a los miembros de la cultura que también pertenecen a esa religión (relación de Nexus). Si se omite, la norma religiosa se aplica a todos los miembros.
  - `prevalence`: con qué frecuencia se transgrede, en una escala cerrada con probabilidades fijas: `unheard_of` (0; solo el DJ crea transgresores), `exceptional` (1/1000), `rare` (1/100), `uncommon` (1/20), `common` (1/5). La actitud ante la transgresión la expresan `severity` y `visibility`. Es el valor por defecto; Census puede cambiarlo para un lugar concreto.
  - `visibility`: abierta (`open`), discreta (`discreet`) o secreta (`secret`).
  - `severity`: gravedad de la sanción si se descubre: `none`, `mild`, `serious`, `severe`. El tipo (social, legal o religiosa) se deduce de `source`; el castigo concreto lo narra el DJ.
  - `applies_to`: opcional, los roles o grupos de características a los que se limita la norma. Si se omite, se aplica a todos los miembros. Lista separada por comas: roles como enlaces, grupos como `característica: grupo` (ilustrativo: `sex: female`); basta con cumplir uno. Un ámbito más complejo se escribe en `constrains`.
  - `exemptions`: excepciones legítimas por rol, como enlaces separados por comas. Una excepción legítima no es una transgresión.
  - A un individuo sin roles (nivel Basic) no le alcanzan `applies_to` ni `exemptions` expresados por rol; sí los expresados por grupos de características.
- **Dónde actúa**:
  - Al generar individuos en Census: primero se sortea con `prevalence` si transgrede la norma y después se busca uno que la cumpla o la incumpla. Census propone la transgresión y sus consecuencias (ilustrativo: una relación secreta, D-039), y Mythos las escribe cuando el DJ las acepta (D-138). Las entradas creadas a mano (ilustrativo: un PJ) no pasan por el sorteo.
  - En una relación entre miembros de culturas distintas, cada uno se comprueba contra las normas de su cultura; si chocan, resuelve el DJ (D-047).
  - Al editar, con `check_invariants`, que avisa al DJ y nunca bloquea (D-004).
  - En la narración, como avisos narrativos en Mythos (D-040).
- **Transgresiones existentes**: se calculan y no se guardan. `transgressions(scope)` devuelve siempre todas las de un ámbito (cultura, lugar o individuo). El DJ puede marcar una como conocida para que deje de aparecer en los avisos, y desmarcarla; la marca vive en la nota de campaña y la gestiona Mythos (D-086).

## Modelo del idioma (D-049)

El idioma da un tono sonoro, no una gramática.

- **Campos**:
  - `id` y nombre real (título y `aliases`).
  - `parent`: opcional, la entidad de la que deriva (D-051).
  - `sonority`: uno o dos adjetivos (ilustrativo: áspero, melódico).
  - `sounds`: sonidos frecuentes.
  - `avoided`: sonidos que evita.
  - `syllables`: forma de las sílabas.
  - `affixes`: en la sección **Affixes**, tabla `affix` · `placement` (`prefix`, `suffix`) · `name_kind` (`person`, `place`) · `sex` (grupo de la característica `sex` de Census; vacío = todos) · `weight` (por defecto 1). Varias filas por caso, elegidas según su peso; un afijo vacío permite nombres sin afijo. Son tendencias, no reglas.
  - `naming`: estructura del nombre completo de una persona (ilustrativo: nombre de pila y patronímico). Las culturas que comparten idioma comparten `naming`.
  - `inspiration`: opcional, una lengua real de referencia.
  - `lexicon`: palabras establecidas en juego con su significado. Solo se añade; es la fuente de coherencia. En la sección **Lexicon** (`word` · `meaning` · `event` opcional).
- **Mecánica**:
  - `generate_names(language, name_kind, sex, religion)`: `sex` sale de la entrada en Census del individuo; sin afijos para su grupo, se usan los comunes; varias candidatas; el DJ elige. La religión aporta sus `name_elements`. Tiene en cuenta el `lexicon` y los nombres ya registrados de las culturas que hablan el idioma como `primary` (personajes de Gens y lugares de sus zonas); no recibe la cultura. El elegido se registra en Gens o Pharos y es canónico (D-004).
  - `generate_text(language, length)`: ambientación, no canónica salvo que se registre.
  - Cuando una palabra recibe significado en juego, se añade al `lexicon`.
  - Sin IA, un generador sencillo combina sílabas y afijos (D-016).
- **Dialectos**: un idioma derivado es un dialecto. Hereda el `lexicon` de la madre; las palabras establecidas jugando en el dialecto se añaden solo a él (D-049, D-051).

## Modelo de la religión (D-050)

La religión da un tono de creencia, no una teología.

- **Campos**:
  - `id` y nombre real (título y `aliases`).
  - `parent`: opcional, la entidad de la que deriva (D-051).
  - `ethos`: uno o dos adjetivos (ilustrativo: austera, extática).
  - `structure`: `monotheistic`, `polytheistic`, `animistic`, `ancestral`, `godless`…
  - `figures`: pocas figuras principales, con nombre (generado con el idioma) y dominio. En la sección **Figures**.
  - `exalts` y `condemns`.
  - `clergy`: si tiene clero, cómo se llama y su papel. En la sección **Clergy**.
  - `practices`: dos o tres prácticas visibles.
  - `symbol`: su símbolo principal.
  - `liturgical_language`: idioma litúrgico, opcional.
  - `name_elements`: lo que aporta a los nombres y cómo (`prefix`, `suffix` o `second_name`). En la sección **Name elements**.
- **Mecánica**:
  - `generate_names` añade los `name_elements` a una parte de los nombres.
  - Una invariante con `source` religioso puede apuntar a la religión; `condemns` inspira invariantes, pero no las genera.
  - `clergy` sugiere un rol de Census.
  - `generate_text` puede usar el idioma litúrgico y las figuras.
- La religión de un individuo se trata como la cultura: característica estadística de la población de un lugar y relación de pertenencia en Nexus (D-031).
- Si una figura llega a actuar en la historia, es un personaje de Gens enlazado a su religión mediante Nexus.

## Herencia (D-051)

Culturas, idiomas y religiones pueden derivarse de otra entidad del mismo tipo con `parent` (ilustrativo: una cultura de una zona nueva del mapa, un dialecto, una secta). La misma regla se aplica a los roles de Census.

- Se hereda todo salvo `id`, el nombre real (título y `aliases`) y `endonym`.
- **Campos de un solo valor**: la hija puede sustituirlos.
- **Listas de valores simples**: si la hija la define, sustituye la lista entera.
- **Listas de elementos con identidad** (`invariants`, `figures`, `lexicon`, `languages`, `religions`): se combinan por clave; la hija puede añadir, quitar o modificar elementos.
- Un solo `parent`; varios niveles; sin ciclos.
- **Quitar** lo heredado: sección **Removed** (`field` · `key`) en la nota derivada; `key` vacía anula el campo entero. La tabla Affixes se sustituye entera si la hija la define.
- La versión efectiva se calcula con `resolve(id)` y no se guarda. Mythos muestra al DJ la versión efectiva y marca lo heredado.
- Derivar no es evolucionar: las culturas no cambian durante el juego (D-047).

## Catálogo MCP (D-090)

Nombres provisionales.

- **Consultas para condiciones**: `cultus.belongs(entity, culture)` (incluye las variantes), `cultus.speaks(entity, language)`, `cultus.transgresses(entity, invariant?)`.
- **Efecto**: `cultus.add_word(language, word, meaning)`, mediante un evento que queda en la columna `event` de Lexicon.
- **Operación** (Mythos y el DJ): `create_*` y `edit_*` de culturas, idiomas, religiones, invariantes y rasgos; `suggest_traits(field, text)`.
- **Lectura y generación** (Mythos y la IA): `resolve(id)`, `place_culture(place)`, `generate_names(language, name_kind, sex, religion, count)`, `generate_text(language, length)`, `check_invariants(entity)`, `transgressions(scope)`.
- **Generación con IA**: Cultus prepara el contexto y devuelve una petición de generación; Mythos la ejecuta con su IA y Cultus valida la respuesta (ADR 0007); sin IA, usa su generador sencillo.

## Responsabilidades

- Idiomas.
- Religiones.
- Nombres, generados a partir del idioma y la religión. Genera el nombre de un PNJ cuando el DJ pone el foco en él (D-026).
- Nombres de lugares, propuestos a partir de la cultura de la zona; el lugar es de Pharos (D-048). `place_culture(place)` da la cultura mayoritaria de la población del lugar, subiendo por la jerarquía de Pharos si no define la característica `culture` (D-134), y su primer idioma `primary`; el DJ puede elegir otros.
- Otros rasgos culturales: costumbres, arte… (D-023, D-046).
- Reglas sencillas que rigen los idiomas y las religiones (D-023, D-048).
- **Invariantes**: normas que impone cada cultura. Pueden transgredirse, pero la transgresión es tan rara como indique la cultura y tiene consecuencias (D-027). Ver «Modelo de las invariantes» (D-043).
- Qué combinaciones de características de Census son posibles en cada cultura, expresadas como invariantes (D-043); la cultura puede ser una condición de un rol (D-031, D-135).

## Qué NO hace

- Lugares (la ciudad en sí) → **Pharos**.
- Ciudad de origen y pertenencia a una cultura: son relaciones → **Nexus** (D-014, D-023).
- Personajes y criaturas → **Gens** / **Census**.
- Reglas mecánicas de juego, incluidos la magia y los poderes divinos con efecto mecánico → **Codex** (D-024, D-050).
- Intervenciones divinas como sucesos de la historia → **Chronicon** (D-050).
- Figuras religiosas que actúan en la historia → **Gens** (D-050).
- Teología, cosmología y gramática (D-048, D-049, D-050).
- Sistemas jurídicos: no se modelan; los conflictos entre costumbre y ley, o entre culturas, los resuelve el DJ (D-047).
- Evolución de las culturas y nivel de detalle: las culturas no cambian durante el juego y no tienen nivel (D-047). Derivar sí se admite (D-051).
- Modo de subsistencia (D-047).
- Gobierno: un reino es una organización → **Nexus** (D-039, D-042). Por ahora, su forma de gobierno se marca con etiquetas de la organización.

## Preguntas abiertas

Ninguna por ahora.
