# Openlore — Arquitectura

## Principio central: el LLM narra, no guarda estado

Los LLM son malísimos como almacén de estado (olvidan, alucinan, contradicen lo dicho veinte turnos atrás), pero son extraordinariamente buenos traduciendo entre estado estructurado y prosa. Si reciben los datos correctos en cada turno, narran de maravilla; si se les pide llevar la contabilidad de la campaña, fracasan.

Por tanto, **el estado vive en los módulos y la IA solo traduce**.

### Hechos canónicos

La consistencia narrativa a largo plazo es el problema a resolver. La solución no es un truco, es disciplina arquitectónica: **cualquier hecho que se establezca durante el juego (un nombre, una relación, una promesa) debe pasar por una herramienta que lo guarde como hecho canónico.**

## Componentes

```
            Jugadores (Epos)
                   P2P
     ┌──────────────┴───────────────┐
     │    Mythos (app escritorio)   │  ← director de juego humano, IA opcional
     └──────────────┬───────────────┘
                   API
 ┌──────────────────┴──────────────────────────┐
 │            MUNDO FÍSICO                     │
 │Pharos     Gens        Census     Inventarium│
 │localiz.   personajes  población  objetos    │
 │┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄│
 │               ABSTRACTO                     │
 │Codex          Chronicon       Nexus         │
 │reglas         tramas          relaciones    │
 │        Vigil            Cultus              │
 │        quién sabe qué   culturas            │
 └─────────────────────────────────────────────┘
 Una bóveda Obsidian por saga, con una carpeta por módulo (D-016).
```

El esquema muestra el diseño completo. **En el MVP no hay Epos** y Mythos usa **Foundry VTT** como visor y tablero (D-101): ver «Alcance del MVP».

- **Cada subsistema es un módulo independiente** con una API para consultar y crear objetos en él. Todos corren en un solo proceso, con **un solo servidor MCP**, y se preguntan entre sí por su API, sin mirar dentro de los demás (D-003, ADR 0002, ADR 0003). Hoy son nueve (D-010, D-014, D-022); el número no está cerrado.
- **Dos capas conceptuales** (D-011): arriba el **mundo físico** (Pharos, Gens, Census, Inventarium), abajo lo **abstracto** (Codex, Chronicon, Nexus, Vigil, Cultus; D-023). El mundo físico es agnóstico de reglas: las estadísticas viven en Codex. Una misma saga se puede jugar con distintos juegos porque describe lo que se intenta y cómo es cada ser con un **vocabulario neutral**, que cada paquete de reglas traduce (D-147, D-150 a D-153).
- **Mythos** es la aplicación de escritorio que sirve de orquestador de todo al director de juego humano. Puede incluir IA, que vive en Mythos: traduce las acciones de los jugadores y Codex las resuelve (D-066, D-067). Toda la información de la campaña, también los secretos, está en Mythos (D-044).
- Una partida podría jugarse **en solitario con la IA como narrador** (ver preguntas abiertas).
- **Epos**, la aplicación de jugador, queda fuera del MVP (D-101). Es independiente de Mythos: una interfaz para la hoja de personaje, no para el tablero. Se conecta en remoto a Mythos por P2P, en estrella, con libp2p y sin servidores externos (D-069); la vista de jugadores se ve en la pantalla que el DJ comparte con software de terceros. Entre sesiones, con el servidor de Mythos encendido, permite el juego desatendido con la IA de Mythos; los cambios son propuestas que el DJ acepta, como una PR (D-037, D-044, D-045).
- **Opsis** es el sistema de juego propio de Openlore para Foundry VTT (D-113): una pieza propia, cliente de Mythos, que hace de Foundry una vista de Openlore. **Mythos con Epos** y **Mythos con Foundry y Opsis** son variantes excluyentes (D-114).
- **Tecnología**: Rust para todo lo que puede serlo, también la lógica de Mythos; TypeScript solo para el plugin de Obsidian y para Opsis (ADR 0005). Las decisiones técnicas se registran como ADR en el repositorio público de código, con su especificación.
- **Escrituras**: los módulos proponen cambios y el núcleo los escribe todos o ninguno, en un mismo evento (D-145, ADR 0004).

Fichas de cada subsistema en `subsistemas/`; de las aplicaciones (Mythos, Epos y Opsis), en `aplicaciones/`.

## Mundo declarativo

- El mundo se define **con antelación** mediante reglas codificadas en el sistema. Eso libera al máster de esfuerzo mental durante la partida para canalizarlo hacia la narración; el peso se desplaza hacia los jugadores, que toman la iniciativa.
- Historias **emergentes**: en un mundo con dinámicas internas, los personajes exploran y se descubren sin ser arrastrados por una trama y un timing.
- PNJs con **rutinas**: los jugadores no conocen su ubicación; en cualquier momento pueden entrar en rango de detección y producirse un avistamiento o encuentro. Las rutinas son agendas de Census; la posición de cada PNJ se calcula cuando hace falta, a partir de su agenda o de su residencia, y no es un hecho canónico (D-032, D-136, D-137).
- **El tiempo salta entre escenas**, no es continuo. Las escenas se sugieren al director o este las establece según las condiciones (ubicación, situación de PJs y PNJs, eventos posibles). Posible modo de tiempo real para escenas donde importe. El tiempo de juego es un entero en **vectums**, 1000 por día, sobre un único eje por saga: el 0 lo fija su creador y cada campaña registra su inicio (D-060).
- **Eventos climáticos** activables y configurables. El subsistema de clima está por definir.
- **Encuentros**, gestionados por Chronicon (D-012). Por ahora solo hay encuentros por agenda: se producen cuando la ruta o la posición calculada de un PNJ con agenda coincide con la de los PJs, sin azar. No aparecen PNJ de la nada (D-085).

### Niveles de detalle

No todos crean igual: un mundo rico puede tener zonas muy desarrolladas junto a otras apenas esbozadas (ver «Para quién» en la visión). Cada módulo del mundo físico tiene un eje de detalle propio y todos comparten un eje de etiquetas (D-029):

- **Pharos**: Topological → Schematic → Cartographic.
- **Census**: Basic → Behavioral → Agentive.
- **Inventarium**: Inventory → Singular → Interactive (D-034).
- **Gens**: Recognized → Distinguished → Immortal (D-035). Excepción: su nivel 3 no mide detalle, sino perdurabilidad y propiedad, aunque exige haber pasado por los niveles 1 y 2.
- **Etiquetas** (Pharos, Gens, Census, Inventarium y relaciones de Nexus): Identity → Impressionist → Realist. Las dinámicas tienen historial (D-030).

En todos los ejes no se pueden saltar niveles: no hay Realist sin Impressionist. El nivel puede subir durante el juego por un evento; en Census sigue al contenido de la nota y también puede bajar (D-135). El nivel se asigna entidad por entidad, no para todo el sistema ni para un módulo: una ciudad central en la saga puede estar en Cartographic y el resto del mundo en Topological.

El nivel de detalle orienta a la IA sobre cuánto puede generar o improvisar; lo que se establezca en juego se registra como hecho canónico (D-004).

### Escenas y mapas

Una pieza del sistema será un módulo de mapas detallados que permita renderizar una escena a partir de una localización y unas condiciones:

- PJs y PNJs presentes como lista de avatares.
- La lista visible para los jugadores puede diferir de la del director.
- Punto de vista del observador fácil de definir.
- Vista típica guardable como favorito: planta cenital para combates.

## Colaboración y derechos

- **Sagas colaborativas y jerárquicas** (D-054): el creador de la saga define el mundo, organizado por zonas, y la trama central, que se ramifica; el marco es de cada campaña.
- **Encargo y contribución** (D-055): cada zona tiene un encargo (parámetros generales); la unidad de contribución es un paquete transversal a todos los módulos, normalmente con foco en una zona.
- **Canon** (D-056): cualquiera puede derivar; el canon es lo que acepta el autor de aquello de lo que se deriva.
- **Derechos por derivación** (D-057): la autoría sigue el grafo de derivación, no la contención espacial de Pharos. En la cadena va el registro de autoría, derivación y licencias; el contenido sigue en la bóveda (D-018). Abierto: qué módulo o aplicación lleva la autoría y la derivación.

## Obsidian

- **Una bóveda Obsidian por saga, con una carpeta por módulo** (D-016). Cada módulo solo escribe en su carpeta, salvo la nota de saga, que escribe Mythos, y la carpeta `attachments/`, ambas en la raíz (D-096, D-100); los enlaces y el grafo funcionan entre todas las entidades. Cada **campaña es una rama** de la bóveda de su saga y puede divergir de ella tanto como dicten los jugadores (D-059). Mythos gestiona las ramas con Git como motor interno, invisible para el DJ: saga y campaña, ramas de los retos desatendidos y contribuciones (D-087).
- **Formato abierto como prioridad** (D-053): una saga es un repositorio de archivos legible y navegable, no un formato cerrado. Obsidian y markdown son el estándar. Cada entidad es una nota `.md` con frontmatter de propiedades planas y cuerpo en markdown; el nombre de archivo es legible y en ASCII, los enlaces se escriben con la ruta desde la raíz de la bóveda y esa ruta es el `id`, único en la saga. Un diccionario común de propiedades fija un tipo por propiedad en toda la bóveda.
- **Lenguaje común de condiciones y efectos** (D-083): las condiciones son expresiones del lenguaje de Codex, extendido, sobre consultas de solo lectura de cada módulo; los efectos, llamadas declaradas a sus herramientas de escritura. Una línea por condición o efecto en el cuerpo de la nota.
- **Referencias de pertenencia en la parte hija** (D-065): un lugar enlaza al que lo contiene; un evento, a su escena; una subescena, a su escena contenedora; un objeto singular, a su inventario. La dirección inversa no se guarda: se calcula y Obsidian la muestra con los *backlinks*.
- Al ser repositorios de archivos de texto, **Mythos puede funcionar sin IA**.
- La IA trabaja muy bien con texto estructurado: puede leer y crear datos en las bóvedas directamente y facilitar enormemente la labor del director.
- **Una saga es un repositorio de archivos**: fácil de empaquetar y distribuir. La saga está en Mythos: los jugadores no tienen sus archivos. Después del MVP, las propuestas llegarán a Mythos por P2P (D-037, D-044, D-101).

## Alcance del MVP

- **Foundry VTT** es el VTT del MVP (D-101): visor y tablero de Mythos y visor de la geometría Schematic de Pharos, que Mythos sube y actualiza bajo demanda (D-099). No forma parte de Codex (D-007). Se usa con **Opsis**, sistema de juego propio: Foundry es una vista de Openlore, sin mecánicas propias (D-113, D-114).
- **Jugadores** (D-103): entran en Foundry con su navegador, que es la vista de jugadores y sustituye a la pantalla compartida; la voz va por StreamYard; lo restringido que conoce cada PJ y su resumen de sesión les llegan por un bot de Telegram que maneja Mythos.
- **Mythos como plugin de Obsidian** (D-109): en el MVP, Mythos es un plugin de escritorio sobre la bóveda de la campaña; es solo interfaz y lanza un único proceso, `openlore`, con los módulos y la lógica de Mythos (ADR 0002, ADR 0005); guarda los secretos en la API de secretos de Obsidian. Después del MVP será una aplicación de escritorio.
- **Puente** (D-104): Foundry se aloja en la nube y solo se usa en sesión, con Mythos conectado; el puente es parte de Opsis, actúa en el navegador del DJ y habla con Mythos por WebSocket local (D-114). Mythos envía los contadores de cada personaje, no su hoja, y el estado de la campaña (D-143); añade PNJ y criaturas cuando interesa y sube imágenes y geometría bajo demanda; registra automáticamente los cambios en los contadores que Opsis habilita a los jugadores, avisando al DJ (D-115).
- **Resolución de acciones** (D-105, D-116): el DJ transcribe la declaración; Mythos ordena la tirada, que el jugador lanza en Foundry con un botón, y Codex resuelve. No hay tiradas libres.
- **Fronteras** (D-142 a D-149): solo Codex conoce los juegos y solo Opsis conoce Foundry. Mythos reúne los datos, ejecuta las instrucciones de Codex sin interpretarlas y ordena las escrituras, un evento por acción.
- **Sin Epos** (D-101). Quedan fuera del MVP con él la red P2P con libp2p (D-069), el juego entre sesiones y desatendido (D-037, D-045) y los retos opcionales (D-045). Su diseño se conserva para después del MVP.

## Fuera de alcance por ahora

- **Blockchain**: no entra en el MVP, incluido el nivel Immortal de Gens (D-008, D-035). Es la base prevista de la arquitectura de derechos de las sagas (D-057); Story Protocol es el candidato.
- **Epos y lo que depende de él** (D-101): ver «Alcance del MVP».

## Preguntas y respuestas

- **Convención de identificadores compartidos**
  P: Cómo resolver las referencias cruzadas entre módulos (un lugar de Pharos citado por una criatura de Census, una entrada de Vigil, un evento de Chronicon).
  R: Toda nota tiene un campo `id` en el frontmatter (D-017): la ruta de la nota en la bóveda, sin extensión, con un nombre de archivo legible en ASCII; es único en la saga y se enlaza con esa ruta desde las carpetas de otros módulos (D-053).
- **Relación bóveda ↔ módulo**
  P: ¿La bóveda es el almacenamiento canónico, o el módulo tiene su propio almacén y la bóveda es una vista/exportación?
  R: La bóveda es el almacenamiento canónico, es la infraestructura. El módulo la consulta y actualiza como una base de datos (D-018).
- **Modo solitario con IA narradora**
  P: ¿Es un modo de Mythos o un cliente distinto?
  R: Será o bien un módulo dentro de una aplicación host donde Mythos también sea un módulo, o bien una aplicación independiente. Probablemente lo segundo.
- **Imágenes bajo demanda** (lugares y criaturas vía API de IA)
  P: ¿Capacidad de cada módulo o servicio común?
  R: Servicio común (D-019).
- **Sistema de relaciones entre entidades**
  P: Cómo se modelan las relaciones entre entidades de módulos distintos (posesión de un objeto por un personaje, residencia de una criatura, etc.). Habrá varios tipos de relación.
  R: Módulo propio, Nexus (D-014). Cada relación es una entidad con id, tipo libre, participantes con posición (puede ser n-aria, y una relación puede participar en otra; D-039) y una descripción de su origen; su estado es su conjunto de etiquetas dinámicas, con historial (D-030). Quién conoce qué no es de Nexus, sino de Vigil (D-052). Las invariantes no son de Nexus, sino de Cultus (D-027). Una hoja mecánica enlaza a su titular sin pasar por Nexus (D-154).
- **¿Una sola bóveda?**
  P: Los enlaces de Obsidian no cruzan bóvedas, así que con una bóveda por módulo (D-005) el grafo no muestra las relaciones. ¿Se unifica todo en una bóveda?
  R: Sí: una bóveda por saga, con una carpeta por módulo (D-016). El núcleo hace cumplir que cada módulo solo escriba en su carpeta (ADR 0004).
