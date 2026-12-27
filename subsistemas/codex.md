# Codex — Reglas

## Propósito

Únicamente reglas **mecánicas** de cada juego de rol (D-007, D-024): sus estadísticas (D-011), tirar dados y aplicar reglas. Es **ejecutable** y **declarativo** (D-067, D-071): la IA de Mythos traduce lo que declara el jugador y Codex lo resuelve (D-066). Capa abstracta.

## Responsabilidades

- **Catálogo de tipos de acción** por sistema de juego: parámetros (en JSON Schema, D-070), si exige tirada, precondiciones, fórmula de tirada, fuentes de modificadores y efectos (D-067).
- Primeros paquetes: **Daggerheart** y, después, el **Year Zero Engine** con una aventura de Tales from the Loop (D-073).
- **Paquetes de reglas** reutilizables, en YAML y fuera de la bóveda, que Codex instala y cada campaña referencia, con su versión fijada (D-071). El paquete declara también, de forma neutral, la presentación de la hoja (D-114).
- **Lenguaje de expresiones limitado** (dados, aritmética, comparaciones, referencias) y **primitivas** versionadas del núcleo para las mecánicas especiales (D-071). El lenguaje se extiende a las condiciones de todos los servidores (D-083).
- **Resultados graduados** por tipo de acción; **efectos solo mecánicos**; modificadores declarados por fuente, incluido el entorno a partir de etiquetas de Pharos (D-071).
- **Estado mecánico de la campaña** como notas en `codex/` (D-072): una nota de sistema con el paquete y su versión (`rules_package`, `rules_version`) y el estado mecánico de la campaña que no es de ningún personaje (ilustrativo: el Miedo de Daggerheart), con su **History**; una hoja mecánica por personaje, con estadísticas en el frontmatter, cuyos nombres y tipos declara el paquete como extensión del diccionario (D-089), e historial del estado mutable en la sección **History**; un tablero por escena, que enlaza su escena (`scene`), con la tabla de movimientos en la sección **Moves** (`seq`, `turn`, `character`, `x`, `y`).
- Herramientas (nombres provisionales): `list_action_types(system)`, `propose(action)` (valida y devuelve la tirada con sus modificadores, sin tirar), `resolve(action, proposal)` (tira) y `turn_order(scene)` (D-067).
- **Validación por escena**: respuesta negativa si la acción implica un personaje o un objeto que no pertenece a la escena. Un objeto pertenece a la escena si está en el inventario de un participante o del lugar de la escena (D-062, D-067).
- **Turnos e iniciativa**, según cada sistema. Con DJ humano, Codex los propone y el DJ puede alterarlos o ignorarlos (D-067). En el MVP no hay turnos ni iniciativa formales (D-106).
- **Tablero virtual**, bajo demanda y sobre todo en batallas, construido a partir del plano del lugar en Pharos; las posiciones de los personajes son estado mecánico de Codex, como `x`, `y` en metros del plano (D-118). En el MVP, el tablero es Foundry VTT y las posiciones llegan por el puente; Codex no las usa para resolver (D-106). Su historial referencia la escena y el turno, no un evento, como excepción a D-062 (D-067).
- Modificadores de personajes y objetos: estadísticas de Codex vinculadas a sus entidades por Nexus (D-011).
- **Estado mecánico mutable** (ilustrativo: puntos de vida, recursos), con historial en el que solo se añade y referencia al evento que causó cada cambio (D-062, D-067).
- Reglas deterministas; las tiradas quedan registradas en la sección **Rolls** del evento (D-063, D-064). Los dados pueden venir de fuera: en el MVP, Mythos ordena cada tirada, que se ejecuta en Foundry VTT, y Codex aplica los modificadores y resuelve; no hay tiradas libres (D-105, D-116).
- Informar de las reacciones que las reglas permiten a un personaje; el DJ decide si se usan (D-068).

## Qué NO hace

- Integración con VTT: Foundry VTT, con Opsis, es el visor y tablero de Mythos en el MVP y no forma parte de Codex (D-007, D-101, D-114). Los valores calculados que muestra Foundry los calcula Codex y los envía Mythos (D-114).
- Datos narrativos → **Gens** (personajes), **Census** (población y criaturas), **Inventarium** (objetos).
- Reglas del mundo (idiomas, religiones…) → **Cultus** (D-023).
- Traducir lo que declara el jugador a una acción estructurada → la IA de **Mythos** (D-066).

## Preguntas abiertas

- Cómo añade una campaña sus reglas propias sobre un paquete (D-071). Fuera del prototipo: el DJ las incluye a mano (D-117).
- Catálogo MCP de Codex para el MVP (D-083).
- Hoja de Daggerheart: incluye los ganchos, las motivaciones y el trasfondo de su sistema (D-127).
- Revisión legal de las licencias de cada sistema (D-071).
- Forzar la tirada (Year Zero Engine): decisión del jugador después de tirar, con coste mecánico; cómo entra en el flujo de D-068 (D-073). Después del prototipo.
- Ayuda de otros personajes que añade dados a la tirada de un actor: la acción estructurada solo tiene un `actor` (D-070, D-073). Después del prototipo.
- Tablero: modalidades (cuadrícula, hexágonos…), reglas comunes o de cada sistema, construcción cuando el lugar no tiene plano (D-067).
- Forma concreta del vínculo estadísticas↔entidad en Nexus (D-014).
- Cómo combate un conjunto de criaturas, que es una sola nota de Census (ilustrativo: seis lobos): hoja mecánica y posiciones en el tablero (D-067, D-072, D-132).
- Un mismo personaje en dos campañas con paquetes de reglas distintos (D-071, D-072). Aplazado (D-117).
