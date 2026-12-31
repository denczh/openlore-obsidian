# Codex — Reglas

*Estado: diseño cerrado para el MVP. Fronteras y ciclo de resolución (D-142 a D-146); capas y paquetes (D-147); dados (D-148); tipos de acción (D-149); vocabulario neutral, pruebas y perfiles (D-150 a D-153); hojas (D-154, D-155); Rolls (D-156); entorno y posiciones (D-157); Daggerheart (D-158); catálogo MCP (D-159).*

## Propósito

Únicamente reglas **mecánicas** de cada juego de rol (D-007, D-024): sus estadísticas (D-011), tirar dados y aplicar reglas. Es **ejecutable** y **declarativo** (D-067, D-071): la IA de Mythos traduce lo que declara el jugador y Codex lo resuelve (D-066). Capa abstracta.

Una misma saga se puede jugar con distintos juegos, cada campaña con el suyo: añadir un juego es añadir un paquete (D-071, D-142, D-153).

## Fronteras (D-142)

- **Único que conoce los juegos**: no sabe qué vista hay ni usa IA.
- Lee su carpeta y sus paquetes. Los datos de otros servidores los recibe en la llamada, según lo que declara cada tipo de acción.
- `resolve` y `change` solo proponen; Codex escribe con `apply`, por orden de Mythos y citando el evento (D-145).

## Capas y paquetes (D-147)

- **Pila** de una campaña: un paquete base (el juego) y, detrás, paquetes de extensión opcionales: de saga (ilustrativo: un marco de campaña) y de campaña (los ajustes del DJ). Todos en la carpeta del usuario, con versión exacta; está en `rules_packages`, en la nota de sistema (D-147, D-166).
- **Ampliaciones del motor** (D-167): pistas (una cuenta atrás es una pista), umbrales, reacciones, acciones del DJ, marcas y usos limitados, y efectos en el mundo propuestos. Todo lo que disparan las reglas llega a Mythos como propuesta, y el DJ lo aprueba, lo modifica o lo descarta.
- **Paquete**: carpeta de YAML con `package.yaml`, instalada en la carpeta del usuario, con varias versiones a la vez. La campaña fija versiones exactas.
- **Validación**: siempre al instalar y al asociar la pila; opcional, con casos de prueba, para desarrollar paquetes.
- Si falta un paquete, la campaña se lee, pero no se resuelven acciones.

## Dados y lenguaje (D-071, D-148)

- Lenguaje de expresiones limitado y sin bucles, que se extiende a las condiciones de todos los servidores (D-083).
- Grupos de dados con nombre y primitivas genéricas: `sum`, `highest`, `lowest`, `count` y `max_possible`. Ninguna lleva el nombre de un juego.
- Solo hace falta código para un azar que no sean dados, una operación nueva o una interacción que no quepa en las instrucciones.

## Tipos de acción y resolución (D-144, D-149)

- Un tipo de acción declara `params`, `roles`, `needs`, `stages` y `outcomes`.
- `resolve` devuelve una instrucción, `roll`, `choose`, `show` o `done`, que Mythos ejecuta sin entenderla, o `problem`, si la acción no es válida. Codex no recuerda nada entre llamadas: recibe la acción y todas las respuestas anteriores y recalcula.
- **Validación por escena**: un personaje o un objeto que no pertenece a la escena da `problem`. Un objeto pertenece si está en el inventario de un participante o del lugar (D-062, D-067).
- Los dados vienen de la vista, del DJ o de Codex, si Mythos se lo pide (D-116). No hay tiradas libres.
- Las reacciones y forzar una tirada son un `choose`; la ayuda va en `participants`.
- El DJ puede ajustar la tirada al aceptarla y fijar el resultado a mano.

## Vocabulario neutral y saga (D-150 a D-153)

- La saga describe lo que se intenta (**intenciones**) y cómo es cada ser (**Profile**) con palabras cerradas que cada paquete base traduce. `attack` y `defend` admiten un alcance opcional. Las listas están en `06-diccionario.md`.
- Las **pruebas** de una escena (**Checks**, en Chronicon) usan esas intenciones y el resultado común: `success` o `failure`, con un matiz opcional.
- A partir de un perfil, Codex propone una hoja y el DJ la acepta.
- El guion nunca consulta valores de Codex. Puede usar los efectos neutrales `harm`, `recover` y, después del prototipo, `hinder`.
- **Conjunto** de criaturas: una hoja y una ficha; cada paquete decide cómo combate, y Codex devuelve las bajas.
- **Cambiar de juego** solo obliga a rehacer `codex/`.

## Estado y notas (D-072, D-154)

| Ruta | Qué es |
|---|---|
| `codex/system.md` | Pila de paquetes y estado mecánico de la campaña (ilustrativo: el Miedo de Daggerheart), con sus pistas, **Marks** e **History** (D-167) |
| `codex/sheets/` | Hojas mecánicas, sin subcarpetas |
| `codex/scenes/` | Estado mecánico de cada escena: orden de actuación y posiciones propias, si el juego los tiene (D-160) |
| `codex/rolls/` | Registro de cada resolución, con `event` y la lista **Rolls** (D-165) |

- **Hoja**: enlaza a su titular con `holder`, una criatura de Census o un objeto de Inventarium. Lleva `sheet_type` y, si parte de una ficha del catálogo, `entry`.
- **Valores**: `base`, `current` y `derived`; los últimos se calculan y no se guardan. `values` da el total y su desglose.
- **Secciones**: las que declara el paquete, **Active effects**, **Changes** e **History**. No hay Equipment (D-163). Los ganchos, las motivaciones y el trasfondo son texto que lee el DJ (D-127, D-155).
- **Objetos en uso** (D-163): Mythos adjunta el `gear` de cada participante (modo, `part` y si está en uso, D-162). Los modificadores de los objetos en uso son `derived`. `check_gear(entity, gear)` comprueba las reglas del juego (dos manos, armas a la vez) y devuelve `problem` con la corrección propuesta.
- **Suministros** (D-168): Mythos adjunta las líneas de nivel 1 de los inventarios del actor. Codex las asocia por su nombre a una ficha del catálogo, con la confirmación del DJ, en la sección **Supplies** de la nota de sistema, y propone gastarlas con `inventarium.remove_item`.
- **Hoja mínima de objeto** (D-163): un objeto con `id` que se usa mecánicamente tiene hoja con `holder` y `entry`, y Changes si se aparta de la ficha; la propone `suggest_sheet` desde el Profile. Si sus estadísticas son únicas, hoja completa.
- **Contadores**: valores `current` que el paquete marca como visibles (D-143).
- **Mejorar** la hoja es una acción sin tirada. Codex indica qué intenciones han mejorado, para las insignias (D-126, D-155).
- Codex avisa al llegar a un límite, pero nunca decide una muerte (D-130).
- El `codex/` de una campaña no viaja con las contribuciones (D-147).

## Escena, orden y entorno (D-106, D-146, D-157, D-160)

- **Orden de actuación**, si el juego lo tiene: `who_acts` dice quién puede actuar, y el DJ lo gestiona desde Mythos y puede saltárselo.
- El mapa es el plano de Pharos y el tablero virtual es de la vista. Los movimientos en el plano los guarda la escena de Chronicon (**Moves**) y Codex nunca los usa (D-160).
- La nota de estado mecánico de la escena guarda el orden (**Order**) y las posiciones propias de un juego (**Positions**), que Codex sí puede usar. No llevan evento (D-067). Puede existir sin plano.
- Del entorno, un paquete solo lee las etiquetas reservadas de Pharos: `light`, `condition` y `access`.

## Registro (D-145, D-156, D-165)

Codex escribe una nota por resolución en `codex/rolls/`, enlazada a su evento, con la lista **Rolls**, igual para cualquier juego. El evento de Chronicon solo guarda el resultado común de las pruebas (**Check results**), así que ningún dato del juego llega a la saga.

## Prototipo: Daggerheart (D-158)

- **Tipos de acción**: `action_roll`, `reaction_roll`, `attack`, `adversary_attack` y `take_damage`.
- **Contadores**: Esperanza, estrés, puntos de golpe y ranuras de armadura de cada PJ; Miedo de la campaña. Los de los adversarios, solo en el panel del DJ.
- **Hojas**: el DJ las crea a mano en Obsidian y Codex las valida; se mejoran con `change` (D-155).
- **Tipo de adversario**: `suggest_sheet` lo propone a partir de `tactic`, `strong` y `quantity`; Solo lo elige el DJ (D-152).
- **A mano**: conjuros y cartas de dominio, tiradas en grupo y en pareja, descansos, movimientos de muerte y subida de nivel guiada.
- El paquete es privado y no se distribuye. El primero que se distribuye será el del **Year Zero Engine** (D-073, D-158).

## Catálogo MCP (D-159)

Nombres provisionales.

- **Condiciones para el guion**: ninguna; se usa `chronicon.check`.
- **Efectos**: `harm`, `recover` y, después del prototipo, `hinder`.
- **Operación**: `resolve`, `change`, `apply`, `roll`; `create_sheet`, `suggest_sheet`; `record_move`, `set_order`; `install_package`, `set_packages`, `validate`.
- **Lectura**: `describe`, `values`, `sheet`, `history`, `who_acts`, `translate`, `coverage`.

## Qué NO hace

- Integración con VTT: Foundry VTT, con Opsis, es el visor y tablero de Mythos en el MVP y no forma parte de Codex (D-007, D-101, D-114). Codex indica qué contadores muestra la vista y Mythos los envía (D-143).
- Datos narrativos → **Gens** (personajes), **Census** (población y criaturas), **Inventarium** (objetos).
- Perfiles neutrales → **Census** e **Inventarium** (D-152); pruebas de una escena → **Chronicon** (D-151).
- Reglas del mundo (idiomas, religiones…) → **Cultus** (D-023).
- Traducir lo que declara el jugador a una acción estructurada → la IA de **Mythos** (D-066).

## Preguntas abiertas

- Contrastar el vocabulario con GURPS y completar Pathfinder 2e (D-150).
- Leer entero el SRD de Daggerheart al escribir su paquete (D-158).
- Consulta a un abogado antes de publicar paquetes (D-158).
- Escribir el paquete de saga de Zetyar con sus reglas implementadas (D-166, D-167).
- Después del prototipo: Year Zero Engine, posiciones propias, modificadores del entorno, hojas completas de objetos, asistentes de creación y de subida de nivel, y copia de consulta de las estadísticas.
- Tablero: modalidades (cuadrícula, hexágonos…) y si sus reglas son comunes o de cada sistema (D-067). Fuera del MVP.
- Un mismo personaje en dos campañas con paquetes de reglas distintos. Aplazado (D-117).
