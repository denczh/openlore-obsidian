# Cambios propuestos en el registro: modelo de negocio y licencias

Nada de esto está escrito todavía en la bóveda. Cada entrada llevaría su línea de Traza con fecha 2027-01-01.

## Decisiones

**D-002 · Software abierto; negocio en Mythos Premium** (cambia el título)
El núcleo, los módulos y el plugin de Mythos para Obsidian son gratuitos y open source. Descargar, crear, jugar y ampliar una saga es gratis. El negocio es **Mythos Premium**, una aplicación de escritorio de pago, cerrada, con una experiencia de usuario superior y más funcionalidades. Lo que es gratis no pasa a ser de pago, y una saga abierta en Premium se abre siempre en la versión gratuita. Licencias: ADR 0008.

**D-006 · Mythos** (se añade)
Mythos tiene dos formas: el plugin de Obsidian, gratuito, y Mythos Premium, la aplicación de escritorio. Las dos son interfaces del mismo núcleo.

**D-008 · Blockchain fuera del MVP** (se corrige)
Deja de ser la base prevista de la arquitectura de derechos de las sagas. Queda solo para el nivel Immortal de Gens.

**D-018 · Almacenamiento canónico** (se corrige)
Se quita la mención al registro de autoría, derivación y licencias en la cadena.

**D-035 · Nivel Immortal** (se corrige)
Es un servicio opcional y posterior, que no forma parte del mensaje principal de Premium. El salón de la fama da prestigio, no participación en derechos.

**D-054 · Sagas colaborativas** (se corrige)
La autoría es colectiva y se reconoce citándola, sin reparto de derechos. El contexto deja de remitir al modelo de negocio.

**D-055 · Contribución** (se añade)
Contribuir es gratis. Quien contribuye acepta la licencia de la saga.

**D-056 · Canon** (se corrige)
Entrar en el canon ya no decide derechos: es solo curación. Cierra la pregunta de si los derivados libres participan de una licencia.

**D-057 · Arquitectura de derechos por derivación** → *Sustituida por D-169.*

**D-058 · Jugar gratis, contribuir pagando** → *Sustituida por D-002 y D-169.*

**D-096 · Nota de saga** (se añade)
Lleva también `license`, la licencia de la saga. Una campaña no la cambia.

**D-158 · Paquetes de juegos** (se corrige)
La consulta pendiente sobre «los ingresos de D-058» pasa a ser sobre los de Mythos Premium.

**D-169 · Licencia de las sagas** (nueva)
- **Contexto.** El reparto de derechos y el cobro por contribuir (D-057, D-058) iban contra el espíritu abierto de Openlore, que necesita difusión. Una saga publicada debe seguir protegida.
- **Decisión.**
  - Cada creador elige la licencia de su saga: **CC BY-SA 4.0**, por defecto; **CC BY 4.0**, o **CC BY-NC-SA 4.0**, que no es una licencia abierta.
  - Va en `license`, en la nota de saga (D-096). Una saga sin publicar no la necesita.
  - Contribuir es aceptar esa licencia. Openlore no adquiere derechos sobre las sagas.
  - La autoría se cita a partir del historial de la saga.
  - Explotar una saga fuera de su licencia exige el acuerdo de todos sus autores y no pasa por Openlore.
- **Consecuencias.** Sustituye a D-057 y D-058. La licencia no se puede retirar de lo ya publicado. Una saga solo puede incluir contenido de terceros compatible con su licencia. Abierto: cómo se presenta la lista de autores y cómo cambia de licencia una saga con varios autores.

## Otros documentos

| Documento | Cambio |
|---|---|
| `01-vision.md` | «Sagas como origen de propiedad intelectual» pasa a «Sagas abiertas, con autoría reconocida». Se reescribe «Modelo de negocio» y se quita la participación en derechos de los personajes inmortalizados |
| `02-arquitectura.md` | «Colaboración y derechos» pasa a «Colaboración y licencias»; blockchain, solo para Immortal |
| `03-glosario.md` | Saga, Contribución, Salón de la fama e Immortal; nueva entrada, Mythos Premium |
| `05-estado.md` | Filas de Visión, Colaboración y derechos, y Blockchain |
| `06-diccionario.md` | `license`: texto; valores `cc_by_sa_4_0`, `cc_by_4_0`, `cc_by_nc_sa_4_0`; nota de saga; D-096, D-169 |
| `subsistemas/gens.md` | Immortal y dos preguntas abiertas sobre derechos, que desaparecen |
