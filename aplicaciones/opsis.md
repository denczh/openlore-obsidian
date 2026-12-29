# Opsis — Sistema de juego para Foundry VTT

*Pieza del MVP (D-113, D-114). El nombre viene de la* opsis *de la* Poética*, lo que se ve, de la misma familia que Mythos y Epos.*

## Propósito

Sistema de juego propio de Openlore para **Foundry VTT**, hecho desde cero, que sustituye a los sistemas de terceros (D-113). Hace de Foundry una **vista de Openlore**: Openlore es el sistema y la fuente de verdad, Mythos dirige todo lo que pasa en Foundry y Opsis representa las entidades como puede; lo que no se puede representar se queda en Mythos (D-113, D-114). Es **genérico**: un solo sistema de Foundry que sirve de puente entre varios sistemas de juego y Openlore, con datos de varios servidores, no solo de Codex.

Es una **pieza propia**, como Mythos y Epos, y cliente de Mythos; no forma parte de Mythos ni de Codex (D-007, D-114).

## Variantes de juego (D-114)

- **Mythos con Epos** y **Mythos con Foundry VTT y Opsis** son variantes excluyentes. En el MVP solo existe la segunda (D-101).
- Se puede cambiar de variante entre sesiones: el estado de la saga vive en la bóveda, no en la variante.

## Responsabilidades

- **Contrato con Mythos** (D-143): recibe `show`, `remove`, `request_roll`, `cancel`, `message` y `enable`; devuelve `roll_result`, `token_moved`, `value_changed` y `error` (nombres provisionales). No conoce ningún juego (D-142).
- **Actores** (D-115): los PJ; un PNJ de Gens o una criatura de Census solo cuando interesa representarlo (ilustrativo: en una batalla) y Mythos lo añade. Cada actor guarda en sus *flags* el `id` de su entidad de Gens o Census; Mythos llega a su hoja mecánica por la relación de Nexus (D-072).
- **Contadores** (D-143): nombre, valor, mínimo y máximo de los que indica Codex para cada personaje (ilustrativo: la Esperanza), con un mecanismo igual para todos. Opsis no calcula ni muestra la hoja de personaje.
- **Estado de la campaña** (D-072, D-115): lo muestra a todos (ilustrativo: el Miedo de Daggerheart); Mythos lo envía cuando cambia.
- **Escenas, geometría e imágenes** (D-099, D-115): muestra las escenas que Mythos crea o actualiza bajo demanda a partir de Pharos, con sus muros, sin subir nunca como puerta secreta un tramo cuya conexión está oculta (D-115, D-118, D-119), y con las imágenes de `attachments/` que sube Mythos.
- **Luces** (D-122): dibuja las fuentes de luz que envía Mythos, con su estado y su punto (sin coordenadas, en el centro del lugar), y la luz ambiental. Decide metros y aspecto; la fuente que lleva un personaje sigue a su token.
- **Tokens** (D-106): el puente lee sus movimientos y Mythos los registra en la nota de tablero de la escena en curso.
- **Tiradas** (D-116): todas las ordena Mythos. Al jugador le llega un botón con la propuesta de resolución (la tirada y sus modificadores); solo tiene que pulsarlo y los dados se lanzan en Foundry, con su animación, y se muestran en el chat. Opsis recibe dados genéricos (identificador, caras, etiqueta y color) y devuelve el valor de cada uno, sin sumar ni interpretar; el texto del resultado lo envía Mythos después (D-143). Las tiradas visibles del DJ las ordena Mythos y se ven en el chat; las ocultas las lanza Codex y no llegan a Foundry.
- **Contadores habilitados** (D-114, D-143): el jugador solo cambia un contador cuando el DJ lo habilita desde Mythos; los cambios se registran mediante un evento y se avisa al DJ (D-103, D-145).
- **Puente** (D-104, D-114): el módulo puente forma parte de Opsis, en un solo paquete de Foundry. Solo el cliente del DJ habla con Mythos, por WebSocket local; lo que sale del cliente de un jugador (ilustrativo: el botón de una tirada) llega a Mythos a través de Foundry y del cliente del DJ (consultas entre usuarios, `CONFIG.queries` y `User#query`, desde la v13). Chrome pide permiso de acceso a la red local para el sitio de Foundry.

## Límites

- **Sin mecánicas ni automatismos propios** (D-114): no calcula, no resuelve y no hay tiradas libres (D-116). Las mecánicas de Foundry se incorporan poco a poco y solo las que interesen.
- **No es editor de nada** (D-114): los cambios se hacen en Mythos y Opsis actualiza la vista. Los jugadores no cambian libremente nada; lo demás es de solo lectura.
- **Solo en sesión** (D-104, D-114): Foundry se usa con Mythos conectado; los jugadores no lo abren entre sesiones.
- **Ocultación estricta** (D-052, D-115): a Foundry no llega nada restringido ni oculto por `conceals`. Si Foundry no permite mostrar algo a un solo usuario sin que llegue a los demás, no se muestra. En el prototipo, no muestra información de Vigil; lo restringido llega por Telegram (D-103).
- Los demás ajustes del jugador no tienen flujo propio en Opsis: los declara y el DJ los introduce en Mythos (D-116).

## Preguntas abiertas

- Qué contadores tiene Daggerheart: se decide al diseñar su paquete de reglas (D-143).
- Cómo llegan a Mythos los avisos de Opsis: detalle de implementación (D-143).
- Licencias: condiciones de Foundry para los sistemas y licencia de las piezas reutilizadas de Foundryborne (D-113).
