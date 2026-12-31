# Inventarium — Objetos

*Estado: ficha de propósito; niveles de detalle definidos (D-034); referencias de pertenencia en la parte hija (D-065); nombres de propiedades (D-089); estados (D-120), ubicación (D-121), fuentes de luz (D-122), transiciones (D-123), catálogo MCP (D-124), perfil neutral (D-152), propiedad, porte y contenedores (D-161, D-162).*

## Propósito

Los objetos del mundo, incluido el mobiliario (D-020), organizados en inventarios, y sus características. Capa de mundo físico, agnóstico de reglas (D-011).

## Niveles de detalle (D-034)

| Nivel | Qué es |
|---|---|
| 1 · Inventory | Línea de un inventario (nombre y, si hace falta, cantidad), sin identidad propia, en la sección **Items** del inventario. La entidad es el inventario: el equipo de un personaje, la mercancía de una tienda, lo que hay en una habitación (ilustrativo). |
| 2 · Singular | Objeto con `id`, descripción, etiquetas y relaciones propias. Lo singulariza siempre el DJ. |
| 3 · Interactive | Objeto con estados, transiciones, condiciones y efectos: puertas, cierres, cofres, mecanismos, objetos mágicos con varios poderes (ilustrativo). |

El nivel se asigna objeto por objeto y puede subir durante el juego por un evento, como un encantamiento (D-029). En la nota, va en `detail` (`singular`, `interactive`; D-089). Además, el eje común de etiquetas: Identity, Impressionist, Realist (D-029, D-030).

### Reglas (D-034)

- Todo objeto está siempre en un único inventario. Los de nivel 1 son líneas del propio inventario; los de nivel 2 y 3 enlazan desde su nota a su inventario (`inventory`), y el contenido completo del inventario se calcula (D-065).
- No todo lugar tiene inventario. Cuando el DJ pone el foco en un lugar sin inventario, genera uno si lo considera oportuno, con objetos de nivel 2 y 3 si hacen falta.
- Al cambiar de manos, un objeto siempre cambia de inventario, sin que cambie su propiedad (D-161): una línea de nivel 1 se da de baja en uno y de alta en otro; un objeto de nivel 2 o 3 cambia su enlace. Al singularizar, la línea se da de baja y nace la nota del objeto, que enlaza al mismo inventario, en el mismo evento.
- Los cambios tienen historial con referencia al evento de Chronicon (D-030). El historial está donde está el dato: líneas de nivel 1, en el inventario; cambios de inventario de un objeto de nivel 2 o 3, en el objeto (D-065).
- El mobiliario es de nivel 1 mientras sea una lista sin descripción; con descripción, nivel 2; con estados, nivel 3.
- Nivel 3: el estado actual es la etiqueta dinámica reservada `state` (D-120). La máquina de estados es una regla del mundo (D-024); sus transiciones las fija D-123.

## Carpetas (D-089)

- `inventarium/inventories/`: los inventarios, con sus líneas de nivel 1.
- `inventarium/objects/`: los objetos de nivel 2 y 3. Subir de nivel, cambiar de lugar o de manos no mueve la nota.

## Estados (D-120)

- Sección **States**: una línea por estado, con su nombre (vocabulario libre) y, opcionales, `light` (la luz que da) y `blocks` (lo que impide si es una barrera: `passage`, `sight`, `sound`; sin ella, nada).
- El estado vigente va en la etiqueta reservada `state`; sus cambios, en History, con su evento.
- **Transitions** es opcional: sin ella, el DJ cambia el estado libremente, mediante un evento.
- Un objeto puede representar un conjunto, con un solo estado y una sola ubicación.

## Transiciones (D-123)

- Una línea por transición: nombre, origen (`any` o varios separados por comas) `→` destino; debajo, sus condiciones (`if`) y sus efectos (`do`), en el lenguaje común (D-083). `actor` es quien la provoca.
- La lanza el DJ o el efecto de un evento, nunca ella sola en el MVP. Las condiciones no obligan al DJ: Mythos avisa. Al enrutador sí le obligan, y una condición en prosa no se cumple.
- Las tiradas no son condiciones: siguen el flujo de D-105 y el DJ lanza la transición según el resultado.
- Inventarium devuelve los efectos y Mythos los aplica en un mismo evento, todos o ninguno.
- Una transición puede lanzar otra; cada una, como mucho una vez por evento.

## Perfil neutral (D-152)

- Sección opcional **Profile** en los objetos de nivel 2 y 3: para qué sirve, calidad, peso, tamaño, a qué intenciones ayuda, alcance y poderes, con el vocabulario neutral y sin estadísticas. Fuera del prototipo.

## Ubicación (D-121)

- El inventario se ubica con una relación `location` de Nexus. Un objeto de nivel 2 o 3 está donde su inventario, salvo que tenga su propia `location`, opcional, que solo precisa: sobre qué, dentro de qué o en qué punto.
- Al cambiar de inventario, el mismo evento cierra o cambia la ubicación del objeto. Si se contradicen, la validación avisa.

## Propiedad, porte y contenedores (D-161, D-162)

- De quién es y quién lo tiene: relación `ownership` de Nexus, normalmente en el inventario; un objeto, solo si difiere. Al mover un objeto, Mythos mantiene su dueño.
- **Contenedores**: lo que hay dentro de una mochila o un cofre es un inventario ubicado `in` el contenedor, creado cuando hace falta, que hereda su dueño y su poseedor.
- **Porte y uso**: ubicación del objeto respecto al portador; `held` y `worn` son en uso. Solo objetos con `id`; una línea de nivel 1 se singulariza para usarla.
- **Oculto**: en Vigil, con `conceals` (D-052).

## Fuentes de luz (D-122)

- Objeto de nivel 3 con algún estado con `light`: `dim` (solo lo inmediato), `moderate` (parte de una sala) o `bright` (una sala entera).
- Un objeto de nivel 1 nunca da luz: para encenderlo, el DJ lo singulariza.
- Una fuente cuenta en el lugar donde está, también si la lleva un personaje.
- El consumo de las fuentes queda fuera del MVP.

## Catálogo MCP (D-124)

Nombres provisionales.

- Condiciones: `inventarium.state`, `inventarium.label`, `inventarium.labeled`, `inventarium.has(being, object)` (lo lleva encima, en un inventario del que es poseedor efectivo o ubicado en él; solo objetos con `id`), `inventarium.uses(being, object)` (en uso, D-162).
- Efectos: `trigger` (la transición, con sus efectos), `set_state` (solo el estado), `set_label`, `move`, `add_item`, `remove_item`.
- Operación: `create_inventory`, `create_object`, `edit_object`, `singularize`.
- Lectura: `contents(inventory)`, `gear(being)` (D-162), `transitions_of(object, actor?)`.

## Responsabilidades

- Inventarios y objetos, con sus características.
- Máquinas de estados de los objetos de nivel 3.
- Etiquetas. Ejemplo ilustrativo: una barra con la etiqueta estática «hierro»; una espada que se rompe (etiqueta dinámica con historial).

## Qué NO hace

- Lugares → **Pharos**.
- Con quién o dónde está un inventario o un objeto, y de quién es o quién lo posee → **Nexus** (D-014, D-121, D-161).
- Luz ambiental de un lugar → **Pharos** (D-122).
- Estadísticas de objetos (armas, armaduras…) y resolución de tiradas → **Codex** (D-011, D-024).
- Registrar los eventos que mueven objetos o cambian estados → **Chronicon**.

## Preguntas abiertas

- Después del MVP: consumo de las fuentes de luz (D-122) y avisos de transiciones cuyas condiciones se cumplen (D-123).

## Fronteras

- **Rasgos fijos de un lugar** (ilustrativo: una fuente, un altar tallado en la roca): son parte de la descripción del lugar de Pharos hasta que necesitan identidad (objeto de nivel 2) o estado (nivel 3), en el inventario del lugar (D-020, D-098).
