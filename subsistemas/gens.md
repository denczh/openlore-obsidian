# Gens — Personajes

## Propósito

Memoria narrativa de los **personajes con nombre** de una saga a los que se hace seguimiento (D-025), PJs y PNJs, sean de la especie que sean: información rica y capacidad de establecer relaciones complejas (D-010). Capa de mundo físico, agnóstico de reglas (D-011). Gens es una especialización de Census (D-025), pero tiene su propio eje de niveles: no hereda el de Census (D-029).

## Quién entra en Gens (D-025)

- Personajes que forman parte de la historia desde el comienzo.
- PNJs que han interactuado con los PJs.
- Al ponerse el **foco** en un PNJ de Census: se le asigna automáticamente un nombre, se crea su entrada en Gens y se crea en Nexus la relación entre su entrada de Census y la de Gens.
- El foco lo pone el DJ, humano o IA. El nombre lo genera Cultus a partir de la cultura del PNJ (D-026).
- Todo personaje de Gens tiene también entrada en Census, incluidos los presentes desde el comienzo (D-026).
- Las características y los roles de un personaje son los de su entrada en Census. Su pertenencia a una cultura, a una religión y a organizaciones son relaciones de Nexus (D-023, D-039, D-050). Por eso las normas de su cultura le afectan igual que a cualquier miembro de Census (D-027, D-043).

## Niveles (D-029, D-035)

En la nota, el nivel va en `detail` (`recognized`, `distinguished`, `immortal`; D-089).

- **1 · Recognized**: el personaje recibe un nombre. Los PJs y los PNJs de Census que reciben el foco tienen nombre en Gens y se hace seguimiento de su historia: son susceptibles de recibir insignias.
- **2 · Distinguished**: recibe insignias por su historia y sus logros (D-036).
- **3 · Immortal**: el personaje (NFT principal) y sus insignias (SBT vinculados a él) se llevan a blockchain, como servicio bajo demanda. Puede ser un PJ, ligado a su jugador, o un PNJ, a iniciativa del DJ. Excepción a D-029: no mide detalle, sino perdurabilidad y propiedad. Como en todos los ejes, exige haber pasado por los niveles 1 y 2. A la cadena van hechos e insignias, no la geografía de Pharos. Las insignias registran momentos, así que ninguna queda invalidada por cambios posteriores en la bóveda. El personaje inmortalizado queda vinculado a su saga, en su salón de la fama, y da a su jugador participación en los derechos de la saga (D-057). Fuera del MVP (D-008).

## Insignias (D-036)

- Instrumento del jugador para enriquecer a su personaje con su recorrido vital: batallas, lugares visitados, relaciones, cualquier momento que decida registrar. En una línea de tiempo, cuentan quién fue el personaje.
- Campos: nombre, nivel (★ a ★★★) y texto descriptivo. Autocontenidas: no referencian eventos ni otras entidades.
- Registran un momento, no un estado vigente; el estado vive donde corresponde (Nexus, etiquetas).
- Sin catálogo: se crean ad hoc. El DJ las pone a disposición al inicio o al final de la partida, también como resultado de retos opcionales (D-037). Las reglas de concesión son reglas para el DJ, no automatismos. «A discreción» significa siempre que el jugador propone y el DJ concede.
- Opcionales. Las pueden tener PJs y PNJs.
- **Consumo**: las insignias de nivel superior se construyen sobre otras de nivel inferior, que quedan consumidas y no pueden volver a usarse para ese fin. Gens guarda aparte qué insignias se han consumido y para obtener cuál; la insignia en sí no cambia.

### Prowess (meritorias)

- **Experience (★)**: hechos que el jugador quiere que se recuerden de su personaje (una visita a un lugar destacado, una reunión, un trayecto). Se crean a discreción (el jugador propone, el DJ concede) y no exigen superar una dificultad: son registro, histórico. Siempre será el grupo más numeroso.
- **Achievement (★)**: superar alguna de las pequeñas pruebas o puzles secretos (información restringida de Vigil, D-052) que el DJ incluye al inicio de cada partida (no obligatorias: no superarlas no compromete la partida), o salir victorioso de un conflicto con riesgo. Se recomienda que el DJ sea generoso y reparta varias por sesión entre todos o casi todos los PJs. Al terminar una partida corta o un capítulo de campaña, los jugadores reciben una.
- **Merit (★★)**: cumplir una misión sencilla, que puede coincidir o no con el objetivo de la aventura (una misión secundaria, o a sugerencia del jugador, por ejemplo ligada a su trasfondo). Consume una Experience y una Achievement. También registra situaciones únicas de supervivencia o heroísmo, y puede otorgarse a todos los que participaron. Al terminar una campaña, un jugador con una Experience y una Achievement sin consumir recibe una.
- **Champion (★★★)**: como Merit, pero la misión entraña una dificultad notable. Se recomienda dedicar una o varias sesiones en exclusiva al personaje candidato. Consume una Merit. Al terminar una campaña, un jugador con una Merit sin consumir recibe una.

### Standing (sociales)

- **Community (★)**: el personaje es activo socialmente y suma contactos de distintos ámbitos, desarrollando una red social diversa.
- **Cause (★★)**: el personaje desarrolla afinidad por un ideal político y hace campaña por él. A discreción del DJ, puede exigir invertir recursos. Si prospera, crea un círculo de seguidores.
- **Partnership (★★)**: vínculo fuerte con un individuo (hermano de sangre, alma gemela, cónyuge). A discreción del DJ, puede exigir recursos (que se acepte una proposición de matrimonio). Depende de una relación de Nexus; es registro histórico aunque el vínculo se rompa, así que puede haber varias.
- **Leadership (★★★)**: el personaje se convierte en líder reconocido de un movimiento político, con seguidores fieles, capacidad de convocatoria y opinión respetada en ciertas esferas. Condición: un acto relevante por la causa. Depende de una relación de Nexus.
- **Legacy (★★★)**: el personaje dispone de un PNJ heredero. Al morir, sus insignias se conservan cerradas y el heredero recibe insignias nuevas y posesiones, a discreción del DJ (D-038).

Jerarquías: Experience + Achievement → Merit → Champion; Community → Cause → Leadership; Community → Partnership → Legacy.

## Responsabilidades (según notas)

- Voz, motivaciones, manías, qué temen, qué desean. Sus secretos son información restringida de Vigil (D-052).
- Etiquetas: eje común Identity, Impressionist, Realist (D-029, D-030). Nivel en `label_detail`; estáticas en `labels` (D-089).
- Renderizaciones para jugadores bajo demanda (servicio común de imágenes, D-019).

## Qué NO hace

- Dónde está un lugar o cómo se llega → **Pharos**.
- Dónde está un personaje → **Nexus** (D-112, D-121); la posición calculada de un PNJ, de **Census** (D-032).
- Criaturas sin seguimiento → **Census**.
- Objetos → **Inventarium**.
- Estadísticas y su resolución → **Codex** (D-011, D-024).
- Relaciones con otras entidades (personas, criaturas, lugares, objetos, culturas) → **Nexus** (D-014).
- Qué sabe cada personaje y sus secretos → **Vigil** (D-052).
- Idioma, religión y generación de nombres → **Cultus** (D-022).
- Rutinas y agendas de PNJs → **Census** (D-032).

## Preguntas abiertas

- Formato de las insignias: sección de la nota del personaje o una nota por insignia; afecta a su acuñación como SBT (D-035, D-089).
- Secciones del cuerpo de la nota del personaje (voz, motivaciones, manías, temores, deseos) (D-089).
- Qué hechos se llevan a la cadena (D-035).
- Si un personaje inmortalizado paga hacia la saga cuando se licencia por separado (D-057).
- Qué pasa con los derechos cuando el NFT de un personaje cambia de manos (D-057).
- Después del MVP, con el nivel Immortal (fuera del MVP por completo, D-035): dónde se registra qué jugador lleva un PJ; hoy solo está en la configuración local de Mythos (D-108).
