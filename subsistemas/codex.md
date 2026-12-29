# Codex — Reglas

## Propósito

Únicamente reglas **mecánicas** de cada juego de rol (D-007, D-024): sus estadísticas (D-011), tirar dados y aplicar reglas. Es **ejecutable** y **declarativo** (D-067, D-071): la IA de Mythos traduce lo que declara el jugador y Codex lo resuelve (D-066). Capa abstracta.

## Responsabilidades

- **Único que conoce los juegos** (D-142): no sabe qué vista hay ni usa IA. Lee su carpeta y sus paquetes; los datos de otros servidores los recibe en la llamada, según lo que declara cada tipo de acción.
- **Catálogo de tipos de acción** por sistema de juego: parámetros (en JSON Schema, D-070), si exige tirada, precondiciones, fórmula de tirada, fuentes de modificadores y efectos (D-067).
- Primeros paquetes: **Daggerheart** y, después, el **Year Zero Engine** con una aventura de Tales from the Loop (D-073).
- **Paquetes de reglas** reutilizables, en YAML y fuera de la bóveda, que Codex instala y cada campaña referencia, con su versión fijada (D-071). El paquete declara también los contadores que muestra la vista (D-143) y las instrucciones que usa (D-144).
- **Lenguaje de expresiones limitado** (dados, aritmética, comparaciones, referencias) y **primitivas** versionadas del núcleo para las mecánicas especiales (D-071). El lenguaje se extiende a las condiciones de todos los servidores (D-083).
- **Resultados graduados** por tipo de acción; **efectos solo mecánicos**; modificadores declarados por fuente, incluido el entorno a partir de etiquetas de Pharos (D-071).
- **Estado mecánico de la campaña** como notas en `codex/` (D-072): una nota de sistema con el paquete y su versión (`rules_package`, `rules_version`) y el estado mecánico de la campaña que no es de ningún personaje (ilustrativo: el Miedo de Daggerheart), con su **History**; una hoja mecánica por personaje, con estadísticas en el frontmatter, cuyos nombres y tipos declara el paquete como extensión del diccionario (D-089), e historial del estado mutable en la sección **History**; un tablero por escena, que enlaza su escena (`scene`), con la tabla de movimientos en la sección **Moves** (`seq`, `turn`, `character`, `x`, `y`).
- Herramientas (nombres provisionales, D-144): `describe`, `resolve`, `values`, `change`, `who_acts` y `apply`.
- **Ciclo de resolución** (D-144): `resolve` devuelve una instrucción, `roll`, `choose`, `show` o `done`, que Mythos ejecuta sin entenderla. Codex no recuerda nada entre llamadas: recibe la acción y todas las respuestas anteriores y recalcula. Forzar la tirada y las reacciones son un `choose`; la ayuda va en `participants`, con papeles que define el tipo de acción.
- **Resultado doble** (D-144): el propio del juego, para mostrarlo, y uno común, logrado o no logrado, que usan las escenas.
- **Escritura** (D-145): `resolve` y `change` solo proponen; Codex escribe con `apply`, por orden de Mythos y citando el evento. Redacta el registro de **Rolls**.
- **Validación por escena**: respuesta negativa si la acción implica un personaje o un objeto que no pertenece a la escena. Un objeto pertenece a la escena si está en el inventario de un participante o del lugar de la escena (D-062, D-067).
- **Turnos e iniciativa**, según cada sistema. Cada paquete decide si hay orden de actuación; `who_acts` dice quién puede actuar, y el DJ lo gestiona desde Mythos y puede saltárselo. Se guarda en la nota de tablero, sin evento (D-146).
- **Tablero virtual**, bajo demanda y sobre todo en batallas, construido a partir del plano del lugar en Pharos; las posiciones de los personajes son estado mecánico de Codex, como `x`, `y` en metros del plano (D-118). En el MVP, el tablero es Foundry VTT y las posiciones llegan por el puente; Codex no las usa para resolver (D-106). Su historial referencia la escena y el turno, no un evento, como excepción a D-062 (D-067). Mover un token no cambia el estado mecánico; las posiciones propias de un juego (ilustrativo: zonas) son estado de Codex y las cambia el DJ, fuera del prototipo (D-146).
- Modificadores de personajes y objetos: estadísticas de Codex vinculadas a sus entidades por Nexus (D-011).
- **Estado mecánico mutable** (ilustrativo: puntos de vida, recursos), con historial en el que solo se añade y referencia al evento que causó cada cambio (D-062, D-067).
- Reglas deterministas; las tiradas quedan registradas en la sección **Rolls** del evento (D-063, D-064). Los dados pueden venir de fuera: Mythos ordena cada tirada, que en el MVP se lanza en Foundry VTT, y Codex resuelve; si Mythos se lo pide, tira Codex (ilustrativo: una tirada oculta del DJ). No hay tiradas libres (D-105, D-116, D-144).
- Informar de las reacciones que las reglas permiten a un personaje; el DJ decide si se usan (D-068).

## Qué NO hace

- Integración con VTT: Foundry VTT, con Opsis, es el visor y tablero de Mythos en el MVP y no forma parte de Codex (D-007, D-101, D-114). Codex indica qué contadores muestra la vista y Mythos los envía (D-143).
- Datos narrativos → **Gens** (personajes), **Census** (población y criaturas), **Inventarium** (objetos).
- Reglas del mundo (idiomas, religiones…) → **Cultus** (D-023).
- Traducir lo que declara el jugador a una acción estructurada → la IA de **Mythos** (D-066).

## Preguntas abiertas

- Cómo añade una campaña sus reglas propias sobre un paquete (D-071). Fuera del prototipo: el DJ las incluye a mano (D-117).
- Catálogo MCP de Codex para el MVP (D-083), a partir de las herramientas de D-144.
- Grados intermedios del resultado común, y cómo nombra una escena un reto sin conocer el juego (D-144).
- Qué contadores tiene Daggerheart (D-143).
- Primitivas con nombre de un juego (D-071, D-073): pendientes de corregir.
- Hoja de Daggerheart: incluye los ganchos, las motivaciones y el trasfondo de su sistema (D-127).
- Revisión legal de las licencias de cada sistema (D-071).
- Tablero: modalidades (cuadrícula, hexágonos…), reglas comunes o de cada sistema, construcción cuando el lugar no tiene plano (D-067).
- Forma concreta del vínculo estadísticas↔entidad en Nexus (D-014).
- Cómo combate un conjunto de criaturas, que es una sola nota de Census (ilustrativo: seis lobos): hoja mecánica y posiciones en el tablero (D-067, D-072, D-132).
- Un mismo personaje en dos campañas con paquetes de reglas distintos (D-071, D-072). Aplazado (D-117).
