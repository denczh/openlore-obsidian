# Openlore — Glosario

| Término | Definición |
|---|---|
| **Openlore** | El proyecto y el sistema en su conjunto. |
| **Módulo** | Cada una de las nueve partes de Openlore que modelan el mundo, con su carpeta en la bóveda, su API publicada y su especificación. Corren en un solo proceso (D-003, D-010). No confundir con el módulo puente de Opsis. |
| **Servidor MCP** | El único punto de entrada de Openlore para la IA y los clientes externos, de solo lectura, con las herramientas agrupadas por módulo (D-003, ADR 0002). |
| **Núcleo** | Parte de Openlore que lee y escribe las notas de la bóveda y aplica los cambios de un evento, todos o ninguno (ADR 0004). |
| **Pharos** | Módulo de localizaciones: lugares, mapas, conexiones y rutas. Mundo físico. |
| **Gens** | Módulo de personajes: personajes con nombre de una saga a los que se hace seguimiento, PJs y PNJs de cualquier especie. Guarda su identidad y su recorrido vital, descrito en insignias, sin depender de las reglas del juego (D-025, D-127). Mundo físico. |
| **Census** | Módulo de población y criaturas: características, hogares, poblaciones, roles, criaturas y agendas (D-031, D-132). Antes llamado Bestiarium (D-021). Mundo físico. |
| **Cultus** | Módulo de culturas: idiomas, religiones, nombres, invariantes, otros rasgos culturales y las reglas sencillas que rigen idiomas y religiones (D-022, D-023, D-048). Da tonos, no profundidad. Abstracto. |
| **Inventarium** | Módulo de objetos: sus características. Dónde está cada uno y quién lo posee son relaciones de Nexus (D-014). Mundo físico. |
| **Codex** | Módulo de reglas mecánicas de cada juego de rol: estadísticas, tiradas y su aplicación (D-024). Abstracto. |
| **Chronicon** | Módulo de tramas, escenas y eventos: guion y crónica, tiempo de juego, encuentros, diario del director y hoja del director (D-059 a D-063). Abstracto. Antes llamado Nexus (D-013). |
| **Nexus** | Módulo de relaciones entre entidades: tipo libre, participantes con posición, descripción del origen y estado como etiquetas dinámicas con historial (D-014, D-030, D-039). Abstracto. |
| **Vigil** | Módulo de conocimiento: qué información conoce cada personaje, qué es público en cada lugar y qué está restringido en la vista de jugadores. No guarda hechos canónicos (D-052). Abstracto. |
| **Intel** | Entidad de Vigil: información tal como se conoce en el mundo (puede ser falsa), con quién la conoce y cómo la adquirió, y si es pública en algún lugar o está restringida (D-052). |
| **Vista de jugadores** | Lo que ven los jugadores: en la pantalla compartida del DJ, todo salvo lo restringido en Vigil; en el cuaderno de cada Epos, lo que conoce su PJ (D-044, D-052, D-075). |
| **Cuaderno del personaje** | Sección de la hoja de personaje en Epos con las `intel` que conoce el PJ, sin su exactitud; se actualiza cuando el DJ registra conocimiento y se puede consultar sin conexión (D-075). En el MVP lo sustituyen los mensajes de Telegram (D-103). |
| **Mundo físico** | Capa de módulos que modela el mundo material: Pharos, Gens, Census, Inventarium. Agnóstica de reglas (D-011). |
| **Abstracto** | Capa de módulos que modela lo no material: Codex, Chronicon, Nexus, Vigil, Cultus (D-011, D-023). |
| **Relación** | Entidad de Nexus que vincula a uno o más participantes (al menos uno mientras está vigente), cada uno con su posición, con tipo libre, descripción de su origen y estado como etiquetas dinámicas con historial. Una relación puede participar en otra (D-014, D-030, D-039). |
| **Posición** | Papel de un participante dentro de una relación de Nexus (ilustrativo: `spouse`, `vassal`, `member`). No confundir con el rol de Census (D-039). |
| **Organización** | Relación n-aria de Nexus, desde un grupo pequeño (hermanos) hasta uno grande (un gremio, un reino); sus miembros se dan de alta y de baja (D-039). |
| **Ciclo de vida de una relación** | Etiqueta dinámica reservada `lifecycle` de una relación de Nexus: `latent` (preparada en el guion), `ongoing` (vigente) y `ended` (terminada). Una relación no se borra: se cierra (D-040). |
| **Relación derivada / tipo derivado** | Relación de Nexus que no se guarda: se calcula a partir de cadenas de relaciones guardadas (ilustrativo: primos). Su tipo se define en una plantilla con la sección Chains; un tipo es guardado o derivado, nunca ambos (D-040, D-092). |
| **Plantilla de sistema / editable** | De sistema: plantilla de serie que leen los módulos (`location`, `residence`, `workplace`, `culture_membership`, `religion_membership`, `same_being`, `ownership`, `area_extent`), con nombre y posiciones fijos. Editable: la saga la cambia o la quita, como las de parentesco (D-092, D-164). |
| **Relación estructural / narrativa** | Estructural: la crea el propio sistema (Census↔Gens, `ownership`, `location`…) y puede no tener descripción. Narrativa: forma parte de la historia (D-039). |
| **Mythos** | Aplicación de escritorio que orquesta los módulos para el director de juego humano. Puede incluir IA, que vive en Mythos. Guarda toda la información de la campaña, también los secretos, y tiene un servidor que el DJ puede dejar encendido para el juego desatendido (D-006, D-044, D-066). |
| **Mythos Premium** | Aplicación de escritorio de pago, cerrada, con una experiencia superior y más funcionalidades. Es otra interfaz sobre el mismo núcleo abierto (D-002, ADR 0008). |
| **Director de juego (DJ)** | Persona que dirige la partida. Usuario principal de Mythos. |
| **Hecho canónico** | Cualquier hecho establecido durante el juego (nombre, relación, promesa…) que se registra mediante una herramienta y pasa a ser verdad persistente. |
| **Mundo declarativo** | Mundo definido de antemano mediante datos y reglas, con dinámicas propias, sobre el que emerge la historia. |
| **Escena** | Entidad de Chronicon y unidad de juego, con lugar, momento y participantes `required` u `optional`; guarda una sola trama, y las de juego libre, el tronco principal. Contiene los eventos y puede contener subescenas. El tiempo salta entre escenas (D-062, D-079). |
| **Subescena** | Escena dentro de otra: hereda su momento, lugar y sesión, y puede sobrescribirlos; tiene su propia trama, por lo que la escena que la contiene pertenece también a esa trama. Lo que la continúa va en una escena encadenada (D-079). |
| **En cámara / fuera de cámara** | Escena con PJs presentes, que se resuelve jugando / escena sin PJs, con un resultado por defecto declarado (D-062). |
| **Evento** | Entidad de Chronicon: registro atómico de un hecho, con su descripción, siempre dentro de una escena, de la que hereda momento, lugar, sesión y trama. Su `status` es `planned` (guion), `occurred` o `registered` (crónica) o `cancelled`. El estado del sistema solo cambia a través de eventos (D-062, D-064, D-079). |
| **Trama** | Entidad jerárquica de Chronicon: grafo de escenas con planteamiento, desarrollo, clímax y desenlace, y un conflicto. Su estado se calcula a partir de sus escenas. Los retos (`kind: challenge`) y los planes de los antagonistas son tramas (D-061, D-080). |
| **Tronco principal** | Trama raíz de la saga (`kind: trunk`), sin madre ni conflicto, que la campaña hereda; de él cuelgan la trama central y las escenas de juego libre (D-062, D-080). |
| **Conflicto** | Relación de Nexus entre las partes enfrentadas de una trama; su estado son sus etiquetas dinámicas. Contra una fuerza sin entidad o contra uno mismo, tiene un solo participante (D-061, D-039). |
| **Reparto** | Entidades implicadas en una trama, enlazadas desde ella (D-061). |
| **Guion / crónica** | Guion: lo que puede ocurrir, no canónico. Crónica: lo que ha ocurrido, canónica y solo se añade (D-059). |
| **Condición / efecto** | Condición: expresión booleana del lenguaje común sobre consultas de solo lectura de los módulos. Efecto: llamada declarada a una herramienta de escritura de un módulo (D-083). |
| **Nota de campaña** | Nota de Chronicon, una por rama de campaña, con su inicio en vectums (`start`), su «ahora» (`now`) y la escena en curso (D-086). |
| **Nota de sesión / diario del director** | Nota de Chronicon por cada sesión real: fecha real, intervalo de vectums, resumen para el DJ y el diario del director, sus notas libres sobre la sesión (D-086). |
| **Hoja del director** | Sugerencias de Chronicon que presenta Mythos: qué viene a continuación, quién y dónde (`what_next`, D-063). |
| **Vectum** | Unidad del tiempo de juego: un día tiene 1000 vectums. El tiempo es un entero sobre un único eje por saga, con el 0 fijado por su creador; cada campaña registra su inicio en ese eje (D-060). |
| **Saga** | Paquete distribuible de mundo, personajes e historias (un repositorio de archivos). Se descarga y se juega gratis; lleva la licencia que elige su creador (D-002, D-169). |
| **Campaña** | Partida de un grupo con su DJ: una rama de su saga, al estilo de Git, que puede divergir de ella tanto como dicten los jugadores (D-059). |
| **Creador de la saga** | Quien define el mundo de una saga y su estructura jerárquica de zonas y tramas (D-054). |
| **Marco** | Tono, temas y sensaciones de una campaña, en la sección Frame de su nota (D-054, D-086). Una misma saga admite campañas con marcos distintos. |
| **Nota de saga** | Nota en la raíz de la bóveda, escrita por Mythos, con los metadatos de la saga; no se cambia en las campañas (D-096). |
| **Semilla** | Idea en bruto del DJ, en `seminarium/`, que se desarrolla en su zona de preparación y cristaliza en entidades de los módulos, o se descarta. No viaja con las contribuciones (D-110). |
| **Zona de preparación** | Carpeta de una semilla que replica la bóveda, con las entidades nuevas y las copias de las existentes en desarrollo, fuera del juego. Al cristalizar, las copias se fusionan con su original y las nuevas pasan a su destino (D-110). |
| **Código de rama / de semilla** | Identificador corto de dos y tres caracteres: primero dígitos, luego pares o tríos de letras latinas minúsculas y después de los alfabetos siguientes por orden Unicode. La saga es la rama `00` (D-110). |
| **Encargo** | Parámetros generales de una zona (nombre provisional): sirven al DJ que la juega con poco detalle y al creador que la desarrolla. Va en la nota del área (D-055, D-093). |
| **Zona** | Área de Pharos con encargo, no necesariamente política (D-055, D-093). |
| **Contribución** | Unidad de contribución a una saga: paquete transversal a todos los módulos, normalmente con foco en una zona, que desarrolla su encargo. Es gratis y acepta la licencia de la saga (D-055, D-169). |
| **Canon / derivado libre** | Derivado libre: lo que cualquiera construye sobre una saga. Canon: lo que acepta el autor de aquello de lo que deriva (D-056). |
| **Salón de la fama** | Conjunto de personajes inmortalizados vinculados a una saga; les da prestigio (D-035). |
| **Nota** | Archivo `.md` compatible con Obsidian que representa una entidad: frontmatter de propiedades planas y cuerpo en markdown. Su nombre de archivo es legible y en ASCII; su ruta en la bóveda es el `id`; el nombre real es el título y va en `aliases` (D-053). |
| **Diccionario de propiedades** | Lista común a toda la saga que fija el nombre, el tipo y el formato de cada propiedad del frontmatter, sea cual sea el módulo, y los encabezados fijos del cuerpo. Tiene un núcleo, que fija Openlore, y extensiones, que declaran los paquetes de reglas; Mythos lo escribe en `.obsidian/types.json`. Está en `06-diccionario.md` (D-053, D-089). |
| **Bóveda** | Bóveda Obsidian de una saga, con una carpeta por módulo (D-016); repositorio de archivos de texto. |
| **MCP** | Model Context Protocol: protocolo por el que un servidor expone herramientas y recursos a un cliente. |
| **Invariante** | Norma que impone una cultura; puede transgredirse con la frecuencia que indica la cultura y con consecuencias. Vive en Cultus y se aplica sobre todo al crear individuos en Census (D-027, D-043). |
| **Transgresión** | Incumplimiento de una invariante por un miembro del ámbito de la norma que no está exento. Se calcula, no se guarda; el DJ puede marcarla como conocida en la campaña (D-043). |
| **Excepción legítima** | Miembro al que su rol exime de una invariante (`exemptions`). No es una transgresión (D-043). |
| **Rasgo** | Valor del catálogo común de la saga del que toman sus valores los campos descriptivos de una cultura. Varias culturas pueden compartirlo (D-046). |
| **Léxico** | Palabras de un idioma establecidas en juego, con su significado. Solo se añade; da coherencia a los nombres generados (D-049). |
| **Dialecto** | Idioma derivado de otro: hereda su léxico y sus variables (D-049, D-051). |
| **Derivación** | Relación por la que una cultura, un idioma, una religión o un rol de Census hereda de otro de su mismo tipo (`parent`) y sustituye, añade o quita (sección Removed) lo que lo distingue. No es evolución en el tiempo (D-047, D-051). No confundir con el *derivado libre* de una saga (D-056). |
| **Foco** | Acción del DJ (humano o IA) por la que un PNJ de Census pasa a ser personaje con seguimiento: recibe un nombre que propone Cultus, entrada en Gens, a la que pasan sus etiquetas, y relación Census↔Gens (`same_being`) en Nexus (D-025, D-026, D-128, D-139). También se pone el foco en un lugar, por ejemplo para generarle un inventario (D-034). |
| **Entidad principal** | La entidad de cada módulo que tiene nivel de detalle: el lugar en Pharos, la criatura en Census, el objeto en Inventarium (D-029). |
| **Nivel de detalle** | Grado de desarrollo de una entidad principal; se asigna entidad por entidad, no por módulo ni para todo el sistema. Cada módulo del mundo físico tiene un eje propio y todos comparten el eje de etiquetas; cada nivel se construye sobre el anterior (D-029). Excepción: el nivel 3 de Gens no mide detalle (D-035). |
| **Topological / Schematic / Cartographic** | Niveles de detalle de Pharos: conexiones y pertenencia sin mapa; mapa con posiciones relativas; coordenadas y polígonos a escala (D-029). |
| **Lugar** | Entidad principal de Pharos: espacio físico de cualquier escala dentro de la jerarquía geográfica (`container`), que no cambia (D-028, D-093). |
| **Conexión** | Entidad de Pharos: paso entre dos lugares, con sentido, barreras de Inventarium y tiempo de viaje por modo. Sin conexión no hay movimiento (D-094). |
| **Enrutador** | Consulta de Pharos que calcula la ruta más corta entre dos lugares para quien viaja, con los bloqueos temporales señalados, y una alternativa sin bloqueos; tiene en cuenta sus modos, las barreras y las conexiones ocultas que conoce. Subir por la jerarquía es implícito; bajar exige conexiones (D-095). |
| **Plano** | Plano local de un lugar Schematic, en metros: fondo y tamaño en la sección Plane; sus hijos se sitúan en él con su sección Shape y sus muros, en Walls (D-099, D-119). |
| **Muro** | Cualquier límite que impide el paso o la vista, en la sección Walls del plano de un lugar Schematic; con identidad o estado, se modela como conexión (D-119). |
| **Ubicación** | Relación `location` de Nexus: dónde está un personaje, una criatura, un objeto o un inventario respecto a un lugar, una conexión, un objeto o un ser, con una posición precisa opcional en la sección Spot (D-112, D-121, D-162). |
| **Propiedad / posesión** | Relación `ownership` de Nexus: de quién es (`owner`) y quién lo tiene sin ser el dueño (`possessor`) un inventario o un objeto. Cambiar de inventario cambia la posesión, nunca la propiedad (D-161). |
| **Porte / uso** | Cómo lleva un ser un objeto: su ubicación respecto a él, con el modo del Spot; `held` y `worn` son en uso. Lo oculto es Vigil (D-162). |
| **Gear** | Lo que un ser lleva encima, con modo, parte y si está en uso; Mythos lo adjunta a Codex (D-162, D-163). |
| **Fuente de luz** | Objeto de nivel Interactive con algún estado que da luz, de intensidad `dim`, `moderate` o `bright` (D-122). |
| **Luz ambiental** | Luz de un lugar que no viene de un objeto: etiqueta reservada `light` de Pharos, que pone el DJ (D-122). |
| **Adjuntos** | Carpeta `attachments/` en la raíz de la bóveda, con las imágenes; la ruta refleja el `id` del dueño y el uso (D-100). |
| **Área** | Entidad de Pharos: conjunto con nombre de lugares, conexiones u otras áreas fuera de la jerarquía (ilustrativo: un reino, una costa, una ruta comercial). Lo que abarca es una relación de Nexus y cambia con los eventos (D-093). |
| **Basic / Behavioral / Agentive** | Niveles de detalle de una criatura de Census: solo características; con roles; con roles y agenda base, de modo que se puede calcular dónde está (D-029, D-031, D-135). |
| **Recognized / Distinguished / Immortal** | Niveles de Gens: con nombre y seguimiento; con insignias; llevado a blockchain (D-035). |
| **Immortal** | Nivel 3 de Gens: el personaje (NFT principal) y sus insignias (SBT vinculados a él) se llevan a blockchain. Puede ser un PJ o un PNJ. Servicio bajo demanda, fuera del MVP (D-035). Queda vinculado a su saga, en su salón de la fama. |
| **Insignia** | Nota de Gens que describe una experiencia de un personaje (batalla, lugar visitado, relación…) en un momento concreto. Tiene tipo y nivel (`grade`, de 1 a 3) y no cambia. Es de la familia Prowess, Standing o Arc, que no tiene nivel; opcional (D-036, D-125, D-129). |
| **Recorrido vital** | Las insignias de un personaje ordenadas por su momento: cuentan quién fue. Se calcula, no se guarda (D-127). |
| **Prowess** | Familia de insignias de logro: Experience, Achievement, Merit, Champion. Reflejan la solidez interior del personaje (D-036). |
| **Standing** | Familia de insignias de rango: Work, Talent, Community, Speciality, Venture, Cause, Partnership, Mastery, Business, Leadership, Legacy. Reflejan su posición en la sociedad (D-036). |
| **Arc** | Familia de insignias que abren y cierran cada etapa de un personaje: Prologue, al llegar a una campaña, y Epilogue, al terminar su papel. Un arco es lo que queda entre las dos; puede haber varios (D-129). |
| **Scars** | Nombre reservado para las insignias de estado, fuera del MVP (D-036). |
| **Consumir** | Usar insignias de nivel inferior para obtener una de nivel superior. Cada una se consume una sola vez, y no cambia ni desaparece (D-036). |
| **Legacy** | Insignia Standing que da al personaje un PNJ heredero; al morir, el heredero recibe insignias nuevas y posesiones a discreción del DJ (D-038). |
| **Reto opcional** | Misión secundaria o subtrama que el DJ propone desde Mythos y el jugador acepta en Epos. Cada jugador ve una lista distinta según el lugar donde está su personaje; se juega con el DJ humano o de forma desatendida con la IA de Mythos como DJ. Da insignias (D-037, D-045). |
| **Propuesta** | Cambio de estado surgido del juego individual entre sesiones; solo es canónico cuando el DJ lo acepta, como una PR (D-037). |
| **Juego desatendido** | Juego de un jugador entre sesiones, con Epos conectado al servidor de Mythos, que el DJ deja encendido, y la IA como DJ; sus cambios son propuestas (D-045). |
| **Panel de control / pantalla compartida** | Los dos espacios del DJ en Mythos: el panel, con la información oculta, en su monitor; la pantalla, con la vista de jugadores, compartida con software de terceros (D-044). |
| **Acción declarada** | Lo que el jugador dice que hace su personaje, desde Epos (D-066). |
| **Acción estructurada** | Traducción de una acción declarada: un mensaje JSON con el actor, los demás participantes, la escena y uno o varios pasos, cada uno con un tipo de acción del catálogo de Codex y sus parámetros. La produce la IA de Mythos o, en modo manual, el DJ en Mythos (D-066, D-070). |
| **Paso** | Parte de una acción estructurada: un tipo de acción con sus parámetros. Entre dos pasos hay un punto de interrupción (D-070). |
| **Hoja mecánica** | Nota de Codex con las estadísticas y el historial del estado mecánico de un personaje, una criatura o un objeto en una campaña. Enlaza a su titular, una criatura de Census o un objeto de Inventarium, con `holder` (D-072, D-154). |
| **Paquete de reglas** | Carpeta de datos en YAML, fuera de la bóveda, que Codex instala y cada campaña referencia con su versión fijada. Es base o de extensión, de saga o de campaña (D-071, D-147, D-166). |
| **Pila de paquetes** | Lista ordenada de los paquetes de una campaña, con sus versiones (`rules_packages`). Encima van las reglas de la campaña (D-147). |
| **Paquete base** | Paquete de un juego, con la traducción del vocabulario neutral. Hay uno solo por campaña (D-147). |
| **Paquete de saga** | Paquete de extensión con las reglas propias de una saga para un juego concreto (ilustrativo: un marco de campaña). Se puede quitar sin romper la saga (D-147, D-153, D-166). |
| **Paquete de campaña** | Paquete de extensión con los ajustes del DJ para su campaña; va el último en la pila (D-166). |
| **Pista** | Valor de Codex con límites, valor inicial, dirección y efecto al llegar al final; de la campaña o de una escena. Una cuenta atrás es una pista (D-167). |
| **Marca** | Estado mecánico pequeño sobre una entidad sin hoja, en la nota de sistema (D-167). |
| **Vocabulario neutral** | Palabras cerradas, fijadas por Openlore, con las que una saga describe lo que se intenta y cómo es cada ser sin conocer el juego. Cada paquete base las traduce (D-150). |
| **Intención / familia** | Intención: lo que se busca con una acción (ilustrativo: `persuade`). Familia: grupo de intenciones que todo paquete base tiene que traducir (ilustrativo: `influence`) (D-150). |
| **Prueba** | Algo que se puede lograr en una escena, con sus efectos según el resultado. Va en la sección **Checks**. No confundir con el reto opcional (D-151). |
| **Matiz** | Añadido opcional del resultado común: `benefit` o `cost` (D-151). |
| **Perfil** | Sección **Profile**: descripción de un ser o un objeto con el vocabulario neutral, sin estadísticas. Con ella, Codex propone su hoja (D-152). |
| **Primitiva** | Operación genérica con dados implementada en el núcleo de Codex (ilustrativo: quedarse con los mayores), que los paquetes combinan. Nunca lleva el nombre de un juego (D-148). |
| **Tipo de acción** | Entrada del catálogo de Codex (`action_type`): parámetros en JSON Schema, papeles, datos que necesita, etapas y resultados (D-067, D-070, D-149). |
| **Etapa** | Parte de la resolución de un tipo de acción: preguntar, tirar o resolver. No confundir con el paso, que es de la acción (D-149). |
| **Acción libre** | Acción declarada que no está en el catálogo de Codex; la resuelve el DJ (D-066). |
| **Catálogo de tipos de acción** | Tipos de acción ejecutables de Codex para un sistema de juego, con parámetros, precondiciones, fórmula de tirada, modificadores y efectos (D-067). |
| **Propuesta de resolución** | Tirada con sus modificadores que propone Codex, que el DJ acepta o modifica en su panel y que Mythos presenta en la pantalla compartida. No es una propuesta del juego entre sesiones (D-068). |
| **Instrucción** | Lo que Codex pide a Mythos en cada paso de una resolución: `roll`, `choose`, `show` o `done`. Mythos la ejecuta sin interpretarla (D-144). |
| **Resultado común** | Resultado de una resolución que no depende del juego: `success` o `failure`, con un matiz opcional. Lo usan las pruebas de las escenas (D-144, D-151). |
| **Contador** | Valor de un personaje que muestra la vista, con nombre, mínimo y máximo (ilustrativo: la Esperanza). Lo indica Codex; el jugador lo cambia si el DJ lo habilita (D-143). |
| **Tiempo de descuento** | Momento posterior a la propuesta de resolución en que el jugador puede pedir un ajuste, que el DJ rechaza o aprueba e introduce (D-068). |
| **Tablero virtual** | Representación del lugar de una escena con la posición de los personajes, bajo demanda y sobre todo en batallas. Es cosa de la vista y se construye a partir del plano del lugar en Pharos (D-067, D-160). Los movimientos los guarda la escena de Chronicon. En el MVP, es una escena de Foundry VTT (D-106). |
| **Epos** | Aplicación de jugador, independiente de Mythos: interfaz para la hoja de personaje, no para el tablero. Siempre conectada a Mythos por P2P; entre sesiones permite el juego desatendido con la IA de Mythos (D-037, D-044, D-045). Fuera del MVP (D-101); después, variante excluyente con Foundry VTT y Opsis (D-114). |
| **Identity / Impressionist / Realist** | Niveles del eje común de etiquetas (mundo físico y relaciones de Nexus): solo identificador y datos propios; descripción y etiquetas estáticas; etiquetas dinámicas (D-029). Nombres inspirados en la pintura. |
| **Etiqueta estática** | Etiqueta que no cambia durante el juego; va en la propiedad `labels` (D-030, D-089). |
| **Etiqueta dinámica** | Etiqueta con información adicional que puede cambiar; tiene historial con referencia al evento de Chronicon que causó cada cambio; va en las secciones Labels y History del cuerpo (D-030, D-089). |
| **Característica** | Rasgo por el que Census clasifica a la población (edad, profesión, renta…), dividido en grupos comunes a la saga (D-031, D-133). |
| **Hogar** | Tipo de familia de Census: qué miembros tiene y qué parentescos los unen. Sirve para generar familias (D-133, D-138). |
| **Población** | Nota de Census que describe a la gente de un lugar, con sus proporciones. Una criatura forma parte de la población del lugar donde está en cada momento (D-134). |
| **Residentes / habitantes** | `residents`: estimación guardada de quienes viven en un lugar y no tienen nota. `inhabitants`: los que hay ahora, calculado (D-134). |
| **Conjunto** | Criatura de Census que representa a varios seres intercambiables (`quantity`; ilustrativo: una manada). Si cada uno tiene su nota, es una organización (D-132). |
| **Residencia** | Relación de Nexus que dice dónde se aloja una criatura, aunque sea temporal (D-136). |
| **Rol** | Rasgos comunes a quienes ocupan un mismo papel. Lo asigna el DJ a una criatura; sus condiciones dicen quién puede tenerlo. Puede ser muy específico y derivarse de un rol superior (D-031, D-051, D-135). |
| **Agenda** | Entidad de Census: franjas en el ciclo de 1000 vectums, enlazada a una criatura, un rol o un lugar. Base (siempre activa) o eventual (la activa un evento y caduca) (D-032, D-082, D-137). |
| **Franja** | Parte de una agenda: una ventana de tiempo, un lugar, una actividad y un tipo (`purpose`), que da su prioridad: urgencia, compromiso, trabajo, descanso, familia, comunidad u ocio (D-137). |
| **Inventario** | Entidad de Inventarium que agrupa objetos (el equipo de un personaje, lo que hay en una habitación). Todo objeto está siempre en alguno (D-034). |
| **Inventory / Singular / Interactive** | Niveles de detalle de Inventarium: línea de un inventario; objeto con identidad propia; objeto con máquina de estados (D-034). |
| **Transición** | Paso de un objeto de un estado a otro, con nombre, condiciones y efectos. La lanza el DJ o el efecto de un evento, y Mythos aplica sus efectos (D-123). |
| **Bloqueo temporal** | Lugar o conexión con `access: blocked`, o barrera que quien viaja no puede pasar. La ruta más corta lo señala y la alternativa lo evita (D-095). |
| **Singularizar** | Acción del DJ por la que un objeto de un inventario pasa a tener identidad propia (nivel Singular, D-034). |
| **ABM** | Agent-Based Model: simulación basada en agentes; en Openlore, después del MVP, los personajes con agenda podrán ser visualizados en tiempo real en el mapa (D-032, D-140). |
| **PJ / PNJ** | Personaje jugador / personaje no jugador. |
| **VTT** | Virtual tabletop (Foundry, Roll20…). |
| **Foundry VTT** | VTT del MVP, con Opsis: vista de jugadores y tablero, y visor de la geometría Schematic de Pharos, que sube Mythos. Los jugadores y el DJ entran con el navegador (D-099, D-101, D-103). |
| **Escena de Foundry** | Mapa de Foundry VTT: el plano de un lugar de Pharos, cuyo nombre es el `id` del lugar (D-099, D-106). No confundir con la escena de Chronicon, que es la unidad de juego. |
| **Actor** | Ficha de un personaje o criatura en Foundry VTT. En el MVP muestra los contadores de su hoja mecánica (D-143) y guarda en sus datos internos el `id` de su entidad de Gens o Census; los PNJ y las criaturas solo tienen actor cuando Mythos los añade (D-103, D-104, D-115). |
| **Token** | Ficha que representa a un actor sobre una escena de Foundry. Sus movimientos se registran en la escena de Chronicon (D-106, D-160). |
| **Sistema de Foundry** | Paquete de Foundry VTT que implementa un juego de rol concreto. Openlore usa el suyo, Opsis, en lugar de los de terceros (D-113, D-114). |
| **Opsis** | Sistema de juego propio de Openlore para Foundry VTT, genérico: puente entre varios sistemas de juego dentro de Foundry y Openlore. Pieza propia y cliente de Mythos; hace de Foundry una vista de Openlore, sin mecánicas propias ni hoja de personaje, e incluye el módulo puente. Representa lo que puede; lo demás queda en Mythos (D-113, D-114). Ficha en `aplicaciones/opsis.md`. |
| **Módulo puente** | Parte de Opsis que actúa en el navegador del DJ y conecta Foundry con Mythos por WebSocket local: lee tiradas, movimientos y los cambios que Opsis habilita a los jugadores, y escribe los contadores y el estado de la campaña (D-104, D-114, D-143). |
