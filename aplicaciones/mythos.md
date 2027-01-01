# Mythos — Aplicación de escritorio

## Propósito

Aplicación de escritorio que sirve de orquestador de todos los módulos al **director de juego humano** (D-006). Puede incluir IA, pero funciona sin ella gracias a la bóveda Obsidian de la saga (D-016). La IA vive en Mythos (D-066). Toda la información de la campaña, también los secretos, está en Mythos (D-044). **En el MVP, Mythos es un plugin de Obsidian de escritorio** sobre la bóveda de la campaña, que es solo interfaz y lanza un único proceso, `openlore-host`, con los módulos y la lógica de Mythos (ADR 0002, ADR 0005); guarda los secretos en la API de secretos de Obsidian (D-109). En el MVP, Mythos usa **Foundry VTT** como visor y tablero y no hay Epos (D-101): los jugadores entran en Foundry, reciben por **Telegram** lo que es solo suyo (D-103) y Mythos se conecta a Foundry con **Opsis**, sistema de juego propio que incluye el **puente** (D-104, D-113, D-114).

## Responsabilidades previstas

- **No conoce ningún juego** (D-142): muestra lo que le da Codex, también el nombre del juego, sin interpretarlo ni decidir nada según ello. Reúne los datos que declara cada tipo de acción y se los pasa a Codex, que no consulta otros módulos.
- **Paquetes de reglas** (D-147): asociar la pila a la campaña, avisar de los choques, de las instrucciones que no admite y del vocabulario de la saga que el paquete no cubre (D-153).
- Traducir los `id` de Gens a los de Census antes de llamar a Codex, porque las hojas son de la criatura (D-149, D-154).
- Adjuntar a Codex el `gear` de cada participante y, tras cada `nexus.locate` sobre un ser con hoja, pedir `check_gear`; aplicar con un evento la corrección que proponga si el DJ acepta (D-162, D-163).
- Validar el porte físico, sin bloquear (ilustrativo: algo en `both_hands` y algo en `right_hand` del mismo ser) (D-162).
- Crear la relación `ownership` al crear el inventario de un ser; al mover un objeto, mantener su dueño en el mismo evento, y avisar al mover líneas de nivel 1 a un inventario con otro dueño (D-161).
- Asignar una acción a la prueba de la escena a la que responde, o darla por superada sin tirar, según decida el DJ (D-151).
- Ofrecer la resta de las bajas de un conjunto en el mismo evento (D-153).
- Llamar directamente, en el mismo proceso, a la API de Pharos, Gens, Census, Inventarium, Codex, Chronicon, Nexus, Vigil y Cultus (D-010, D-014, D-022).
- Mostrar el grafo de relaciones (Nexus).
- Presentar escenas: lugar y presentes, en el **panel de control** del DJ y, sin lo restringido, en la **pantalla compartida** con los jugadores mediante software de terceros (D-044). En el MVP, la vista de jugadores es Foundry (D-103).
- Crear escenas sobre la marcha, por ejemplo al empezar una batalla (D-062).
- Mantener siempre una escena en curso en el tronco principal, para que registrar un evento sea añadirlo a ella (D-079).
- Presentar y editar el diario del director, que Chronicon guarda en la nota de sesión (D-086).
- Reunir los cambios que proponen los módulos y entregarlos al núcleo junto con su evento, que se escriben todos o ninguno (D-145, ADR 0004).
- Registrar hechos canónicos a través de las herramientas de los módulos.
- Lanzar las transiciones de los objetos (D-123): avisar al DJ de las condiciones que no se cumplen, mostrarle los efectos y, si acepta, aplicarlos en los módulos en un mismo evento, todos o ninguno.
- Mostrar al DJ las rutas de Pharos: la más corta, con sus bloqueos temporales señalados, y la alternativa sin bloqueos (D-095).
- Con IA: narración a partir del estado estructurado, sugerencias al DJ. Al narrar un PNJ, la IA recibe lo que sabe ese PNJ (Vigil, D-052).
- Registrar en Vigil a los nuevos conocedores cuando se revela información, también entre jugadores (D-052).
- Orquestar la creación de un personaje (D-128): en un mismo evento, su entrada de Census si no existe, su nota de Gens y la relación `same_being`; ayudar al DJ a convertir el trasfondo relevante de la hoja en hechos de Vigil, Chronicon y Nexus y en insignias.
- Al poner el foco en un PNJ (D-025), pasar sus etiquetas de Census a Gens en el mismo evento (D-139) y ofrecer registrarlo como conocedor de las transgresiones secretas en las que está implicado (D-138).
- Presentar las propuestas de individuos y familias que genera Census y, al aceptarlas, escribirlas en un solo evento: notas, relaciones y resta de residentes. Mostrar cuántas notas se crearán y pedir confirmación a partir de 100 criaturas (D-138, D-140).
- Pedir un lugar al crear cualquier criatura (D-136) y mostrar dónde está y su recorrido, con su nombre propio si lo tiene (D-132), y los habitantes actuales de cada lugar (D-134).
- Avisar de los problemas de las agendas: sin ruta, sin la relación que pide un lugar relativo o con franjas sin tipo (D-137).
- Conceder insignias (D-126): avisar si no se cumplen las reglas de su tipo, sin bloquear; ofrecer el cambio relacionado en la hoja de Codex y, al mejorar una habilidad, la insignia, según las intenciones que Codex dice que han mejorado (D-155); enviarla al jugador por Telegram. Si un personaje se renombra, renombrar su carpeta de insignias (D-125).
- Ofrecer Prologue en la primera sesión de un personaje en la campaña y Epilogue cuando termina su papel, y avisar si falta la pareja (D-129).
- Al registrar la muerte de un personaje, recordar al DJ lo pendiente: Epilogue, cuerpo, relaciones, posesiones y heredero, sin automatismos (D-130).
- Componer el recorrido vital de un personaje a partir de sus insignias (D-127); su visualización está por diseñar.
- IA con DJ humano (D-076): la IA sugiere y el DJ decide; cada función se activa o desactiva. Consultas del DJ por voz o teclado, respondidas en su panel; preparación de escenas, batallas, PNJ en foco e inventarios; narración bajo demanda; resumen de la sesión para el DJ y para cada jugador. Lo que el DJ acepta se materializa en los módulos mediante un evento.
- Modelo de IA en la nube con la clave de API del DJ, sin atarse a un proveedor; transcripción con un modelo local; modo manual si la IA no está disponible; límite de gasto del juego desatendido (D-077).
- Montar el contexto de la IA (D-078): para las tareas acotadas, prepararlo de forma determinista a partir de la escena y actualizarlo con cada evento; para las abiertas, dar a la IA las herramientas MCP de solo lectura de los módulos. La IA nunca escribe: Mythos aplica lo que el DJ acepta.
- Ayudar al DJ a registrar las `intel`: con IA, sugerirlas a partir de los eventos y de los presentes en la escena; en modo manual, un formulario rápido (D-075).
- Calcular la vista de jugadores, por jugador, con lo restringido en Vigil (D-052).
- Gestionar las ramas con Git como motor interno, invisible para el DJ (D-087): clonar la saga y crear la campaña como rama; fusionar las novedades de la saga cuando el DJ lo decida; empaquetar contribuciones a la saga. Después del MVP, también una rama por reto desatendido, con su propia copia de trabajo (D-101).
- Gestionar las semillas (D-110): asignar el código de rama a cada campaña; facilitar la creación de semillas y la copia de entidades a su zona de preparación, guardando en Git el estado del original; cristalizarlas, con fusión a tres bandas y conflictos presentados por entidad, y descartarlas.
- Ejecutar las peticiones de generación de Cultus y devolverle la respuesta para que la valide, para generar nombres y texto con la IA del DJ (D-090).
- Mostrar las transgresiones de las normas culturales como avisos narrativos, cruzando `transgressions` de Cultus con las marcadas como conocidas en la sección **Acknowledged** de la nota de campaña; ofrecer marcarlas como conocidas o desconocidas y consultarlas todas (D-043, D-086).
- Presentar al DJ la **hoja del director** (`what_next` de Chronicon): qué viene a continuación, quién y dónde (D-063). La forma de visualizarla está por definir.
- Resolver las acciones de los jugadores (D-068): habilitar al jugador; transcribir de voz a texto las narraciones del jugador y del DJ para el registro, salvo en el modo manual (D-066); la voz del jugador la captura su Epos y la del DJ, Mythos; el audio se descarta tras transcribirlo (D-074); interpretar la acción declarada con IA o, en modo manual, ofrecer al DJ el formulario para componer la acción estructurada (D-066, D-070); presentar al DJ en su panel la acción estructurada, que puede aceptar tal cual, recortar eliminando pasos o fusionar en una sola tirada (D-070), y la tirada propuesta por Codex o la acción que toma preferencia; mostrar la propuesta de resolución en la pantalla compartida; registrar, a discreción del DJ, la narración del resultado; registrar el evento con los efectos que decide el DJ. En el juego desatendido, la IA narra y decide. En el MVP, sin Epos, el flujo es el de D-105: el DJ transcribe la declaración y el jugador tira en Foundry con el botón que le envía Mythos (D-116).
- Ejecutar el **ciclo de resolución** de Codex (D-144): llamar a `resolve`, ejecutar sin entenderla la instrucción que devuelve (`roll`, `choose`, `show` o `done`) y repetir hasta `done`. Si devuelve `problem`, mostrar el motivo y dejar que decida el DJ (D-149). Guarda la acción y las respuestas anteriores. Al terminar, registra un solo evento y ordena las escrituras. El panel tiene siempre los botones de **cancelar** e **interrumpir** (D-145).
- Mostrar y gestionar el orden de actuación, si el juego lo tiene; el DJ puede saltárselo (D-146).
- Mostrar bajo demanda el tablero virtual en la vista (D-067). En el MVP, el tablero es Foundry VTT: Mythos registra automáticamente los movimientos de los tokens en la sección **Moves** de la escena en curso de Chronicon (D-106, D-160). Al terminar la escena, actualiza con un evento la ubicación de los personajes (D-121).
- Usar **Foundry VTT**, con Opsis, como visor y tablero en el MVP, también de la geometría Schematic de Pharos (D-099, D-101, D-114).
- **Vista de mapa experimental**, fuera del alcance oficial del MVP: planos Schematic con mapa continuo, grafo Topological propio, personajes según el nivel y apertura de notas con un clic; posiciones del grafo en su estado local (D-111).
- Dirigir **Foundry VTT con Opsis** (D-113 a D-116; ficha en `aplicaciones/opsis.md`): enviar los contadores de cada personaje y el estado de la campaña, no la hoja (D-143); añadir PNJ y criaturas cuando interesa; subir y actualizar escenas, geometría, imágenes y fuentes de luz, que reúne con su estado y su punto (D-122); ordenar todas las tiradas y leer de Foundry el valor de cada dado, salvo en las ocultas, que lanza Codex; registrar mediante un evento los cambios en los contadores que habilita a un jugador y avisar al DJ; si un dato ha cambiado en los dos lados, prevalece Mythos y avisa (D-103). El servidor WebSocket del puente vive en Mythos (D-104, D-109). A Foundry no llega nada restringido ni oculto (D-052, D-115).
- Guardar en su configuración local, un archivo en la carpeta del usuario fuera de la bóveda, los jugadores de la campaña, su usuario en la vista, su chat de Telegram y qué personaje lleva cada uno (D-108).
- Enviar a cada jugador por **Telegram**, con un bot del DJ, lo restringido que conoce su PJ, sin `accuracy`, y su resumen de la sesión (D-103).
- Componer el registro de la sesión a partir de los eventos de Chronicon y la historia mecánica de Codex, sin almacén aparte (D-068).

### Después del MVP (D-101)

Dependen de Epos, de la red P2P o del juego entre sesiones y quedan fuera del MVP; se conserva su diseño:

- Confirmar con un clic los cambios de manos de objetos que proponen los jugadores desde Epos (D-076).
- Enviar a cada Epos solo lo que conoce su PJ, sin `accuracy` (D-075).
- Revisar y aceptar las propuestas de cambio del juego individual entre sesiones, que llegan por P2P, comprobando que no haya conflictos entre jugadores (D-037, D-044).
- Crear retos opcionales y asociarlos a lugares y eventos; los jugadores los aceptan desde Epos (D-045).
- Revisar las ramas de los jugadores tras un reto desatendido y hacer *merge* o corregir para evitar conflictos, con los conflictos presentados por entidad (D-037, D-045, D-087). Avisar cuando dos retos aceptados comparten reparto.
- Dirigir la sesión remota como nodo central de una topología en estrella (libp2p), con los jugadores conectados desde Epos (D-044, D-069).
- Hacer accesible su nodo (UPnP, puerto abierto o IPv6) y emitir las invitaciones (D-069).
- Reenviar los mensajes entre jugadores, cifrados de extremo a extremo, sin poder leerlos (D-069).
- Mantener un servidor que el DJ puede dejar encendido para el juego desatendido de los jugadores, con la IA como DJ (D-006, D-045).

## Epos (D-037, D-044)

Aplicación de jugador, independiente de Mythos. Fuera del MVP (D-101). Después del MVP, Mythos con Epos y Mythos con Foundry VTT y Opsis son variantes excluyentes (D-114). Ficha propia en `aplicaciones/epos.md`.

## Opsis (D-113, D-114)

Sistema de juego propio para Foundry VTT: pieza propia y cliente de Mythos, que hace de Foundry una vista de Openlore. Ficha propia en `aplicaciones/opsis.md`.

## Preguntas abiertas

- Stack de escritorio después del MVP (p. ej. Tauri si el núcleo es Rust); en el MVP, plugin de Obsidian (D-109).
- Modo solitario con IA como narradora: se resuelve con el juego desatendido (D-045).
- Plataforma por la que se distribuyen las sagas y las contribuciones (D-087).
- Cómo pasa un personaje de una campaña a la siguiente con sus insignias: cada campaña es una rama de la saga (D-059) y lo jugado solo vuelve como contribución (D-056, D-087). Posible vía: que una campaña parta de otra (D-129).

Después del MVP (D-101):

- Retransmisor externo opcional: cómo se configura (D-069).
- Esquema de cifrado de extremo a extremo de los mensajes entre jugadores (D-069).
- Servidor en la nube (ilustrativo: Azure) con un cliente separado para el DJ: propuesto, no decidido.
- Seguridad de exponer el servidor de Mythos a internet.
- Mecanismo de propuestas: P2P (D-044), sin descartar otros medios.
