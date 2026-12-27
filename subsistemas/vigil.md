# Vigil — Quién sabe qué

*Estado: modelo definido (D-033, D-052); catálogo MCP (D-088); formato de nota (D-089). No es una especialización de Nexus.*

## Propósito

Qué información conocen los personajes y cómo la adquirieron; qué es de dominio público en cada lugar; qué está restringido en la vista de jugadores. Capa abstracta.

## Qué guarda (D-052)

Vigil **no guarda hechos canónicos**: guarda **información** (`intel`) tal como se conoce en el mundo, y quién la conoce. Los hechos viven en su servidor: eventos en Chronicon (programados de antemano o añadidos por el DJ), relaciones en Nexus, lugares en Pharos… Si no hay entrada en otro servidor, el enunciado de la `intel` tiene que bastar.

Una nota por `intel` en `vigil/`, sin subcarpetas (D-089), con el formato común (D-053). Campos (modelo lógico):

- `id` (D-017, D-053) y `statement`: el enunciado, que es la descripción de la nota.
- `about`: opcional, las entidades a las que se refiere.
- `accuracy`: `accurate`, `partial` o `inaccurate`. Se admite información falsa.
- `restricted`: la información solo la ven los jugadores cuyo PJ la conoce.
- `conceals`: opcional, las entidades cuya existencia es secreta (un pasadizo, una relación secreta; ilustrativo). Quedan ocultas en la vista de jugadores salvo para quien conozca una información que las revela. `about` no oculta (ilustrativo: «X es un espía» no oculta a X). Si `conceals` no está vacío, la información debe estar restringida.
- `public_in`: lugares de Pharos donde es de dominio público; se acumula por la jerarquía de Pharos (D-028).
- `known_by`: solo se añade. Cada entrada: `holder`, `how` (`witnessed`, `told`, `rumor`, `document`, `deduced`), `event` (el evento de Chronicon mediante el que se registró) y, si los hay, `by` y `via` (objeto de Inventarium). El momento es el del evento (D-064, D-088): no hay campo de tiempo propio.

En la nota, el frontmatter lleva los campos planos y las listas de enlaces (`about`, `conceals`, `public_in`, `known_by`); el enunciado, el detalle de cada conocedor y el historial de `public_in` y de la restricción van en el cuerpo, en las secciones **Known by** e **History** (D-089).

Ejemplo ilustrativo (nombres inventados; propiedades según el diccionario, D-089):

```markdown
---
id: vigil/sobornos_del_puerto
accuracy: partial
restricted: true
about:
  - "[[gens/characters/administrador_del_puerto]]"
known_by:
  - "[[gens/characters/administrador_del_puerto]]"
  - "[[gens/characters/tejedora_del_muelle]]"
---
# Sobornos del puerto

El administrador del puerto cobra sobornos de un gremio rival.

## Known by

| holder | how | by | via | event |
|---|---|---|---|---|
| [[gens/characters/administrador_del_puerto]] | witnessed | | | |
| [[gens/characters/tejedora_del_muelle]] | told | [[gens/characters/administrador_del_puerto]] | | |
```

## Reglas (D-052)

- **Quién puede conocer**: personajes de Gens y organizaciones de Nexus. Lo que sabe una organización lo sabe quien es o ha sido miembro desde que la organización lo supo: quien entra después lo hereda y quien sale no lo olvida (se calcula). Una criatura de Census sin entrada en Gens no tiene conocimiento propio; si debe saber algo, el DJ le pone el foco (D-025).
- **Registro explícito**, también el de los testigos; Vigil no deduce quién estaba presente. Tres vías: el DJ, los efectos que declara el autor en el guion (D-063) y las sugerencias de la IA que el DJ acepta (D-075). Toda escritura se aplica mediante un evento (D-062). Es selectivo: solo lo que importa. Cuando se revela un secreto, el DJ registra a los nuevos conocedores (ilustrativo: un jugador revela a sus compañeros un rumor del mercado que conduce a una prueba de Achievement).
- **Visibilidad**: todo es visible para los jugadores salvo lo restringido. Vista **por jugador**: ve lo restringido solo si lo conoce su PJ. Se reparte entre la pantalla compartida y el cuaderno del personaje en Epos, que nunca recibe `accuracy` (D-075). En el MVP, entre Foundry VTT, para lo no restringido, y Telegram, para lo restringido (D-103); en el prototipo, Foundry no muestra información de Vigil (D-115).
- El DJ siempre puede recuperar todo lo que sabe un personaje e interpretarlo.
- Quién conoce qué es estructura propia de Vigil, no relaciones de Nexus (excepción a D-014).
- Sin nivel de detalle y sin olvido; el historial solo crece.

## Casos de uso (D-052)

- **Relaciones secretas** (D-039): `intel` restringida que oculta la relación de Nexus (`conceals`).
- **Secretos de un lugar**: los datos son de Pharos; quién los conoce, de Vigil. Si lo secreto es la existencia de un lugar o una conexión, va en `conceals`.
- **Transgresiones secretas** (D-043): al aceptar el DJ la propuesta de Census, Mythos crea una `intel` restringida, con los implicados en `about` y sin conocedores hasta que uno de ellos recibe el foco (D-138).
- **Pruebas secretas de Achievement** (D-036): `intel` restringida que nadie conoce hasta que se supera o un personaje la descubre y la revela a otros personajes.
- **Retos opcionales** (D-045): información pública por lugar y lo que sabe el personaje.
- **PNJs narrados por IA**: Mythos pasa a la IA lo que sabe el PNJ (D-004).

## Catálogo MCP (D-088)

Nombres provisionales.

- **Consultas para condiciones** (D-083): `vigil.knows(who, intel)` (personaje, organización o conjunto; basta con uno), `vigil.public(intel, place)`, `vigil.disclosed(intel)`.
- **Escrituras usables como efectos**: `vigil.grant_knowledge(intel, holders, how, by?, via?)` (`holders` puede ser `scene.attended`; si ya la conocía, no se añade), `vigil.publish(intel, place)`, `vigil.disclose(intel)`. Un efecto no crea información: la del guion se escribe de antemano, sin conocedores, y los efectos la conceden.
- **Operación** (Mythos y el DJ): `record_intel(statement, about?, conceals?, accuracy, restricted, public_in?)`, `edit_intel(intel, …)` (`known_by` no se edita), además de las tres escrituras anteriores.
- **Consultas de lectura** (Mythos y la IA): `what_knows(holder, about?, at?)`, `who_knows(intel | entity, at?)`, `public_intel(place, at?)`, `player_view(character)` (nunca con `accuracy`, D-075), `knowledge_gap(a, b)` (avisos narrativos, D-040). La IA solo recibe estas (D-078).

## Qué NO hace

- Guardar hechos, eventos, relaciones o lugares → **Chronicon**, **Nexus**, **Pharos**…
- Protección técnica de lo restringido → **Mythos**, del que solo sale hacia cada Epos lo que conoce su PJ (D-044, D-075); en el MVP, hacia cada jugador por Telegram (D-103).
- Decidir si un personaje se entera de algo (tiradas de percepción, investigación) → **Codex** y el DJ.

## Preguntas abiertas

Ninguna por ahora.
