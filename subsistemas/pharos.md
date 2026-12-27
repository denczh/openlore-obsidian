# Pharos — Localizaciones

*Estado: diseño desde cero (D-009). Definidos: jerarquía espacial (D-028), con la contención en el lugar contenido (D-065); niveles de detalle (D-029); primitivas lugar, conexión y área (D-093); modelo de la conexión (D-094); enrutador (D-095); ajustes (D-096); alcance del MVP (D-097, D-098); geometría Schematic con Foundry VTT y subida bajo demanda (D-099); catálogo MCP (D-102); vista de mapa experimental en Mythos (D-111). Modelo cerrado para el MVP.*

## Propósito

Describir **dónde ocurren las cosas**: el universo físico, el detalle de los lugares, cómo se conectan y cómo se viaja entre ellos. Capa de mundo físico, agnóstico de reglas (D-011). Es la primera pieza del sistema porque el resto de servidores se ancla en el espacio.

## Responsabilidades

- Mapas y planos.
- Jerarquía espacial y conexiones entre lugares: estructura propia de Pharos, no relaciones de Nexus (D-028). La contención la guarda el lugar contenido, que enlaza al que lo contiene (`container`); un lugar está dentro de un único lugar, salvo el de más arriba de la jerarquía. La lista de lo que contiene un lugar se calcula (D-065).
- Ficha rápida de un lugar: etiquetas, conexiones, objetos (de Inventarium, vía Nexus; D-020), secretos (los datos son del lugar; quién los conoce, de Vigil, D-052).
- Enrutador entre dos puntos. Lo usan también los agentes de Census (D-032). Depende del estado de las puertas y cierres de Inventarium en sus conexiones (D-034). Sin conexión no hay movimiento (D-094).
- Base para renderizar escenas a partir de una localización y unas condiciones (vista de jugadores vs vista del DJ, punto de vista, planta cenital para combate).

## Primitivas (D-093)

Tres tipos de entidad, cada uno con su carpeta:

| Entidad | Carpeta | Qué es | Qué cambia en juego |
|---|---|---|---|
| Lugar | `pharos/places/` | Entidad principal: espacio físico de cualquier escala, dentro de la jerarquía geográfica (`container`). Una única raíz por saga. Subtipo libre en `type`. | Etiquetas y nivel; nunca su contenedor |
| Conexión | `pharos/connections/` | Paso entre dos lugares (D-094). | Etiquetas, tiempos de viaje |
| Área | `pharos/areas/` | Conjunto con nombre de lugares, conexiones u otras áreas, fuera de la jerarquía (ilustrativo: reino, costa, ruta comercial, franja de clima). Puede solaparse y anidarse. Subtipo libre en `type`. | Sus componentes y sus etiquetas |

- **La jerarquía es solo geográfica física.** Lo que cambia o se solapa con ella va en áreas.
- **Lo que abarca un área es una relación estructural de Nexus** (posiciones `area` y `component`): las fronteras cambian con altas y bajas de participantes, con su evento. Pharos calcula si un lugar está en un área: él, uno de sus contenedores o una subárea suya es componente.
- **Lo político**: territorio = área; entidad política = organización de Nexus (D-039); gobierno = relación de Nexus organización↔área; población y roles = Census (D-031).
- **Zona** (D-055): un área con encargo, no necesariamente política. El encargo va en la nota del área.
- **Ruta comercial**: un área de conexiones, sin orden de paso.

## Conexión (D-094)

- Nota propia. `ends`: dos lugares, hermanos o no, pero nunca un lugar y uno de sus contenedores. Llegar a un extremo es estar en ese lugar y en sus contenedores.
- **Sin conexión no hay movimiento**: no hay conectividad implícita.
- `one_way` (casilla); `barriers`: objetos de Inventarium, que siguen en su inventario.
- Sección **Travel** (`mode` · `duration` · `duration_back`), en vectums por modo; sin tabla, cualquier modo y tiempo despreciable. Los modos son un vocabulario libre de la saga.
- Etiquetas, Labels e History; etiqueta dinámica reservada `access` (`open`, `blocked`). Sin `detail` ni `label_detail`.
- Oculta: `conceals` de Vigil (D-052).
- Transitable: `access` no es `blocked` y todas las barreras están en un estado que deja pasar.

## Enrutador (D-095)

- **Grafo**: lugares y conexiones. Estar en un lugar es estar en todos sus contenedores. **Subir es implícito** (desde un lugar se usan las conexiones de sus contenedores); **bajar no**: se llega al extremo de la conexión, y para acabar más abajo hace falta una cadena de conexiones que termine allí. Un destino se alcanza al llegar a él o a algo que contenga. Cruzar un lugar Topological no cuesta tiempo.
- `route(from, to, travellers?, modes?, at?)`: una o dos rutas, con sus tramos (conexión, sentido, modo, salida y llegada) y su duración total, o nada: `shortest`, la más corta sin tener en cuenta los bloqueos temporales, que señala en su tramo; y, si tiene alguno, `clear`, la alternativa más corta sin bloqueos. Modos que pasa quien llama; sin ellos, el modo por defecto de la saga.
- **Transitable para quien viaja**: `access` no `blocked`; `one_way`; un modo común (el más rápido); barreras que dejan pasar o que el viajero puede abrir con una o varias transiciones (`actor`, D-123); lo oculto, solo si lo conoce (`vigil.knows`). En un grupo basta con un miembro; sin viajero, solo el estado del mundo y sin ocultas.
- **Bloqueos temporales**: `access: blocked` y barreras que el viajero no puede pasar. El sentido único, los modos y la falta de conexión no se ignoran nunca; lo oculto que el viajero no conoce no aparece ni se señala.
- **Uso**: el DJ ve las dos rutas; los PNJ con agenda y `pharos.reachable` usan la ruta sin bloqueos.
- **Criterio**: menor duración, empates por número de conexiones y por `id`; descansos incluidos; estado en la salida, con recálculo en el siguiente lugar si cambia durante el viaje.
- **Sin ruta sin bloqueos**: el PNJ pasa a la siguiente franja de su agenda, o se queda donde está si no puede llegar a ningún sitio (D-137), y Mythos avisa, con los bloqueos. **En tránsito**: en la conexión; la posición la calcula Census y el encuentro, Chronicon.
- Fuera por ahora: otros criterios (evitar un área, la más segura).

## Ajustes (D-096)

Nota `pharos/settings.md` (ilustrativo), que una campaña puede cambiar: `default_modes`, los modos que usa el enrutador si quien llama no los indica.

## Geometría Schematic (D-099)

- Un lugar Schematic tiene su **plano local**, en metros (D-118): sección **Plane** (`image`, `size`). El origen es la esquina inferior izquierda, con `y` hacia arriba (D-121).
- El hijo guarda su forma en el plano de su contenedor: sección **Shape** (`polygon`, `hole`, `point`). La conexión, su trazado opcional en **Path** (`line`). Las áreas no tienen geometría propia.
- **Colocación del plano**: sección **Placement** con dos anclas `anchor` (un punto de su plano y su correspondiente en el del contenedor), que dan escala, giro y desplazamiento. Si falta, el plano se estira hasta el rectángulo que envuelve su forma, sin giro; sin Placement ni polígono, no se coloca. Permite el mapa continuo de Mythos (D-111).
- **Foundry VTT** es una vista, no el editor (D-114). Cómo se obtiene la geometría queda abierto; en el MVP, el DJ escribe las notas. Las fuentes de luz son objetos de Inventarium (D-122).
- **Subida a Foundry**: Mythos, con Opsis, crea o actualiza bajo demanda y de forma automática la escena de un lugar: fondo, formas, chinchetas, trazados y muros (D-115). La traducción a Foundry (metros a píxeles, tipos de muro, nombres) es de Opsis: el diseño de Openlore no depende de Foundry (D-118).
- Las imágenes de fondo van en `attachments/` (D-100).

## Muros (D-119)

- **Muro** (`wall`): cualquier límite que impide el paso o la vista (pared, muralla, roca, acantilado, seto, empalizada; ilustrativo). Es de Pharos.
- Vive en la sección **Walls** del lugar que tiene el plano, una línea por tramo, en metros del plano. Va en el plano donde separa lugares hermanos o un lugar del espacio abierto.
- Tipos: `wall`; `door`, con su conexión (la puerta es su barrera de Inventarium); `passage`, vano con su conexión. Un `wall` con conexión es un muro con identidad o estado.
- Propiedades: `name` (único en el plano, para ubicar algo respecto al tramo, D-121), `material`, `labels`, `thickness` y `height` (metros), `blocks` (`passage`, `sight`, `sound`), `one_side` (`left`, `right`), `connection`.
- Sin conexión, es estable. Lo que cambia va en la conexión: `access`, `condition`, `conceals`.
- Solo en lugares Schematic; independiente de Shape.

Ilustrativo:

```markdown
## Walls
- wall: 0,0 12,0 12,8 | material: stone | labels: rough, mossy | thickness: 0.6 | height: 4
- wall: 12,3 12,5 | material: wood | blocks: passage
- door: 4,0 5.2,0 | material: wood | connection: [[pharos/connections/puerta_del_salon]]
```

## Ubicaciones (D-121)

- Las relaciones `location` son de Nexus; Pharos calcula a partir de ellas el **lugar** de una entidad, siguiendo la cadena de referencias, y su **punto** en el plano.
- Lo ubicado respecto a un objeto toma el punto de ese objeto. Sin coordenadas, se usa el centro del lugar.

## Luz ambiental (D-122)

- Etiqueta dinámica reservada `light` del lugar: `dark`, `dim`, `moderate`, `bright`. La pone el DJ; no se calcula a partir de las fuentes de luz ni se hereda. Sin ella, la interpreta el DJ.

## Alcance del MVP (D-097, D-098)

- Niveles Topological y Schematic (este, solo como datos); Cartographic fuera.
- Los tres niveles de etiquetas. Reservadas: `access` y `condition`, en lugares y conexiones, y `light`, en lugares; cambian con `pharos.set_label`.
- La escala la da `type`.
- Fuera: clima (subsistema de Pharos), existencia (`lifecycle`) y propagación de los cambios, cambios de Travel como efecto y herramientas de operación (el DJ escribe las notas en Obsidian).

## Catálogo MCP (D-102)

- Condiciones: `pharos.within`, `pharos.in_area`, `pharos.label`, `pharos.labeled`, `pharos.reachable`.
- Efecto: `pharos.set_label`.
- Lectura: `route`, `connections_of`, `contents`, `ancestors`, `areas_of`, `geometry` (D-111), `position` y `occupants` (D-121), ficha rápida.

## Niveles de detalle (D-029)

Eje propio de Pharos (geometría). Cada nivel se construye sobre el anterior. El nivel se asigna lugar por lugar (D-029): una ciudad donde transcurre gran parte de una saga puede estar en Cartographic y el resto del mundo en Topological (ilustrativo). Un lugar puede tener más nivel que el que lo contiene.

| Nivel | Qué es | Ejemplo |
|---|---|---|
| 1 · Topological | Existe, está dentro de X, conecta con Y. Como mucho un punto. Distancias en tiempo de viaje. No hace falta un mapa propiamente, solo la relación de conexiones. | Mapa de metro |
| 2 · Schematic | Posiciones relativas, zonas con fronteras, rutas aproximadas. Ya hay mapa, con más o menos detalle según el estilo. | Desde un mapa dibujado a mano hasta el mapa político de un libro |
| 3 · Cartographic | Coordenadas y polígonos a escala: calles, huellas de edificios, costas. Se puede ampliar una zona para revelar más información. Cálculo de rutas. | OSM |

Además, los lugares tienen el eje común de etiquetas: Identity, Impressionist, Realist (D-029, D-030). En la nota, el nivel va en `detail` y el de etiquetas, en `label_detail` (D-089).

**Cartographic queda fuera del MVP** (D-097).

Los niveles bajos no son un «modo improvisación»: permiten que un mundo rico tenga zonas todavía sin desarrollar junto a otras muy detalladas (ver «Para quién» en la visión).

## Qué NO hace

- Quién o qué está en un lugar como entidad → **Gens** (personajes), **Census** (población y criaturas), **Inventarium** (objetos, incluido el mobiliario; D-020).
- Qué ocurre en un lugar → **Chronicon**.
- Guardar dónde está un personaje, un objeto o un inventario → **Nexus** (D-112, D-121).
- Relaciones de un lugar con otras entidades que pueden cambiar (quién habita, qué hay) → **Nexus** (D-014). La contención y las conexiones espaciales sí son de Pharos (D-028). Lo que abarca un área y quién la gobierna también son relaciones de Nexus (D-093).
- Población y tipos de gente de un territorio → **Census** (D-031). La de un área se calcula con sus lugares (D-134).
- Quién ha visto o sabe qué de un lugar → **Vigil** (D-052).
- Reglas de movimiento o de acciones → **Codex**.

## Fronteras

- **Rasgos fijos**: parte de la descripción del lugar hasta que necesitan identidad (objeto de nivel 2) o estado (nivel 3) de Inventarium (D-020, D-098).
- **Clima**: subsistema de Pharos, fuera del MVP (D-098).

## Preguntas abiertas de diseño

- Fuera del MVP (D-098): clima; existencia de un lugar (`lifecycle`) y propagación de los cambios; cambios de Travel como efecto; herramientas de operación.
- Aplazado con Cartographic (D-097): coordenadas a escala y ampliación hasta escala de edificio; modelo propio o basado en OpenStreetMap; redes de calles frente a «sin conexión no hay movimiento» (D-094, D-095).
- Cómo se obtiene la geometría, ahora que Foundry no es su editor (D-099, D-114).
- Plantilla de tipo de Nexus con nombre fijo para lo que abarca un área (D-093).
- Si `public_in` de Vigil admite áreas (D-052).
- Itinerarios con orden de paso, cuando se trabajen las agendas de viaje (D-082).
