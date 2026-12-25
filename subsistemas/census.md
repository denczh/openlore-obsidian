# Census — Población y criaturas

*Antes llamado Bestiarium (D-021).*

*Estado: ficha de propósito; contenido y niveles de detalle definidos (D-029, D-031, D-032); aplicación de las invariantes de Cultus (D-027, D-043); formato de la agenda (D-082, D-089).*

## Propósito

La población y las criaturas del mundo: características agregadas por lugar, roles y criaturas, incluidos PNJs sin seguimiento. La **entidad principal** es la criatura (D-029, D-031). Cuando se pone el foco en un PNJ, se crea su entrada en Gens, vinculada a la de Census mediante Nexus (D-025); la entrada de Census se conserva. Todo personaje de Gens tiene entrada en Census (D-026). Capa de mundo físico, agnóstico de reglas (D-011).

## Qué guarda (D-031)

- **Registro de características por lugar**: información estadística agregada vinculada a un lugar de Pharos (el vínculo es una relación de Nexus). Hay características base y pueden definirse otras: edad, sexo, estructura del hogar, profesión, renta… Cada característica se divide en grupos definidos arbitrariamente (p. ej. edad: niño, adolescente, adulto…), y esa división tiene consecuencias en el nivel siguiente.
- **Roles**: rasgos comunes a quienes comparten rol, aunque tengan procedencias distintas. Vinculados a zonas de Pharos mediante Nexus. Pueden ser tan específicos como quiera el creador, cada uno con su definición, sus detalles y su agenda. Ejemplo ilustrativo: «aristócrata», o bien varios grados de aristocracia («familia real», «alta nobleza», «príncipes», «infanzones»).
  - **Jerarquía de roles**: un rol inferior se deriva de uno superior con `parent` (ilustrativo: «infanzones» de «aristócrata»), según la regla común de herencia (D-051). Hereda todo (definición, detalles, agenda…) salvo lo que sobrescribe o quita en su sección **Removed**; un solo rol superior; sin ciclos. La versión efectiva se calcula con `resolve(id)`.
- **Agendas**: entidades con `id`, cada una con sus franjas en el ciclo de 1000 vectums (sección **Slots**: `from`, `to`, `place`, `activity` y, opcional, `mode`) y enlazada a su titular (`holder`): un individuo, un rol o un lugar, o un personaje de Gens (D-032, D-082). **Base** (`kind: base`, siempre activa) o **eventual** (`kind: eventual`, la activa un evento de Chronicon y caduca).
- **Criaturas** (individuos o personajes): la entidad principal, creadas bajo demanda a partir de la distribución de la población.

## Niveles de detalle (D-029)

El nivel es de cada criatura, nunca de una zona (D-029, D-031). En la nota, va en `detail` (`basic`, `behavioral`, `agentive`; D-089).

| Nivel | Qué es | Requisito |
|---|---|---|
| 1 · Basic | La criatura solo tiene características, con valores posibles en su zona (edad, profesión, cultura…). Para una cultura dada, unas combinaciones de grupos son posibles y otras no. | Características definidas en la zona. |
| 2 · Behavioral | El DJ la promociona y le asigna uno o varios roles (ilustrativo: soldado y devoto de una religión). El rol informa de su posición social, su rutina, sus afinidades. | Roles definidos en la zona; si no los hay, el DJ los crea antes. |
| 3 · Agentive | La criatura tiene agenda: acciones y movimientos con horario. Si tiene varios roles con agenda, se combinan según reglas de prioridad. Puede entrar en una simulación basada en agentes (ABM). | Una agenda base efectiva, propia o de su rol (D-082). Al crear la agenda base de un rol, los individuos de nivel 2 con ese rol pasan a nivel 3. |

Que una zona tenga roles o agendas no obliga a que sus habitantes suban de nivel: el DJ puede mantener un individuo en nivel 1.

Además, el eje común de etiquetas: Identity, Impressionist, Realist (D-029, D-030).

### Reglas (D-031, D-032)

- Las características mandan: determinan los roles, y un rol no puede contradecirlas.
- El rol viene dado por las características y por la cultura asociada.
- La cultura aparece de dos formas: como característica del registro por lugar (su distribución estadística: qué proporción de la población es de cada cultura) y, para cada individuo concreto, como relación de pertenencia en Nexus (D-023, D-031). La religión se trata igual (D-050).
- Los roles no son invariantes (D-027): describen, no prescriben, y no llevan sanción.
- Toda criatura forma parte siempre de una población (D-031).
- Las criaturas se crean bajo demanda; existen al menos las que tienen entrada en Gens. El DJ puede generar todos los individuos de una zona si quiere simular su población entera, pero no es automático.
- Las agendas se crean de forma incremental; la simulación incluye solo a las criaturas con agenda (D-032).
- La posición de un PNJ se calcula a partir de su agenda cuando hace falta; no es un hecho canónico (D-032).
- Los eventos de Chronicon activan **agendas eventuales** (D-082): `insert` (se imponen a la vigente en sus franjas) o `replace` (la sustituyen), hasta un vectum o hasta otro evento. Census guarda el modificador activo con referencia al evento.
- **Agenda efectiva** (calculada): agenda base, luego modificadores de lugar, de rol e individuales; lo más concreto gana y, a igual nivel, el evento más reciente. La asistencia a una escena se impone a todo (D-081).
- No hay modificadores permanentes: un cambio permanente es otro rol o una nueva agenda base, mediante un evento.
- **Ubicación fijada**: si un PNJ tiene una ubicación vigente en Nexus, prevalece sobre la agenda; al cerrarla, vuelve el cálculo desde ese lugar (D-121).
- **Reubicación**: cada vez que cambia la agenda efectiva (por un modificador o por el paso de una franja a otra), quien según ella debe estar en otro lugar recalcula su posición desde ese momento y sigue la ruta de Pharos, con su tiempo de viaje y los modos de la franja (`mode`) o, si no los indica, el modo por defecto de la saga. Si asiste a una escena, sale al terminar su asistencia. Usa la ruta sin bloqueos; si no la hay, se queda donde está y Mythos avisa al DJ; si la ruta cambia durante el viaje, se recalcula desde el siguiente lugar (D-095).

## Invariantes de Cultus (D-027, D-043)

Las invariantes son normas que impone una cultura y viven en Cultus. Pueden transgredirse, pero la transgresión es tan rara como indique la cultura y tiene consecuencias. Census es donde más se dejan sentir: se aplican al crear individuos.

- Al generar una criatura, Census consulta su cultura (relación de Nexus, D-023) y las invariantes que esa cultura adopta.
- Por cada invariante:
  - Si la criatura tiene un rol exento (`exemptions`), la norma no se le aplica: es una **excepción legítima**, no una transgresión (ilustrativo: la familia real puede ser polígama).
  - Si no, la norma se cumple, salvo con la probabilidad que marca `prevalence`.
  - Si sale una **transgresión**, se generan también sus consecuencias según `visibility` (ilustrativo: la segunda relación de matrimonio se crea en Nexus marcada como secreta, D-039).
- Census puede cambiar la `prevalence` de una invariante para un lugar concreto (ilustrativo: un puerto fronterizo donde la norma se rompe más a menudo). Cultus da el valor por defecto; Census manda en su lugar. El cambio va en la sección **Invariants** del registro de características del lugar (`culture` · `invariant` · `prevalence`), solo afecta a `prevalence` y vale también para los lugares contenidos, salvo que alguno tenga el suyo (D-043).
- Las combinaciones de características no posibles en una cultura se expresan como invariantes sobre características de Census (ilustrativo: una profesión vedada a un grupo), con su `prevalence` y sus excepciones (D-031, D-043).
- Si el DJ crea o edita una criatura a mano, `check_invariants` le avisa de una transgresión y nunca bloquea (D-004). Las entradas creadas a mano no pasan por el sorteo de `prevalence`.
- A un individuo sin roles (nivel Basic) no le alcanzan `applies_to` ni `exemptions` expresados por rol; sí los expresados por grupos de características (D-043).
- Todo personaje de Gens tiene entrada en Census, obligatoria; un PJ entra en nivel Basic y el DJ puede promocionarlo y asignarle roles. El `id` de Census es su identidad en las comprobaciones de Cultus (D-026).
- Las transgresiones aparecen en Mythos como avisos narrativos (D-040) y conectan con Vigil (una `intel` restringida que conocen los implicados, D-052) y Chronicon (qué pasa si se descubre).

## Responsabilidades

- Características, roles, agendas y criaturas.
- Renderizaciones para jugadores bajo demanda (servicio común de imágenes, D-019).

## Qué NO hace

- Personajes con nombre y seguimiento → **Gens** (D-025).
- Dónde está un lugar o cómo se llega → **Pharos** (los agentes usan su enrutador).
- Objetos → **Inventarium**.
- Relaciones (pertenencia a una cultura, criatura↔lugar, población↔lugar…) → **Nexus** (D-014).
- Definir qué combinaciones permite cada cultura y las demás invariantes → **Cultus** (D-023, D-043). Census las aplica.
- Estadísticas → **Codex** (D-011).
- Cuándo y cómo se produce un encuentro → **Chronicon** (D-012, D-085).

## Preguntas abiertas

- ¿Guarda también especies o tipos de criatura, además de poblaciones e individuos?
- Lista de características base.
- Dónde y cómo se definen los roles y las reglas de prioridad entre agendas.
- Cómo se combinan las agendas base de varios roles de una misma criatura (D-032, D-082).
- Lugares relativos en las franjas de una agenda (ilustrativo: «su casa»; D-082).
- Asignación de roles a una criatura: ¿propiedad de Census o relación de Nexus (D-014, D-089)?
- Características de un individuo: ¿en el frontmatter, como extensión del diccionario declarada por la saga, o en el cuerpo (D-089)?
- Cuando una criatura se traslada (un PNJ que se muda, un PJ que viaja), ¿cambia de población como un objeto cambia de inventario?
- Coste de generar todos los individuos de una zona grande cuando el DJ quiere simular su población entera.
- Cómo se representan en la bóveda una población, un rol y un individuo (la agenda, en D-082 y D-089).
- Catálogo de consultas y herramientas MCP; incluye `census.characteristic(entity, name)`, que usan las invariantes de Cultus (D-043).
- Si las criaturas usan la etiqueta reservada `life` de Gens y qué pasa con las etiquetas que tenían al recibir el foco (D-130).
