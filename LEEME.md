# Proyecto de Claude «Openlore» — cómo usar esta carpeta

Esta carpeta es la **base de conocimiento** del proyecto de Claude y está conectada directamente al Context del proyecto. No se suben copias: Claude lee y escribe los archivos de aquí, así que cualquier edición manual llega sola a los chats.

- `instrucciones-proyecto.md`: su contenido se pega en el campo «Instructions» del proyecto. Si lo cambias, vuelve a pegarlo (es lo único que no se sincroniza solo).
- Este `LEEME.md` es para ti; Claude puede ignorarlo.

## Contenido

- `01-vision.md` — propósito y modelo de negocio.
- `02-arquitectura.md` — principios, componentes y preguntas transversales.
- `03-glosario.md` — términos del proyecto.
- `04-decisiones.md` — registro de decisiones (prevalece sobre todo lo demás).
- `05-estado.md` — dónde estamos y siguiente paso de cada pieza.
- `subsistemas/*.md` — una ficha por subsistema (servidor).
- `aplicaciones/*.md` — una ficha por aplicación (Mythos, Epos).

## Reglas de trabajo

1. **Un chat por pregunta o entregable**, no por subsistema. Prefijo en el título: `[Pharos]`, `[Gens]`, `[Census]`, `[Inventarium]`, `[Codex]`, `[Chronicon]`, `[Nexus]`, `[Vigil]`, `[Cultus]`, `[Mythos]`, `[Epos]`, `[Arq]` (transversal).
2. **Los chats no se ven entre sí.** Una decisión tomada en un chat no existe hasta que está escrita en esta carpeta.
3. **Al cerrar cada chat**, Claude propone los cambios a `04-decisiones.md`, `05-estado.md` y la ficha que corresponda, te los enseña y **solo los escribe cuando los apruebas**.
4. **Un solo chat edita un documento a la vez.** Si tienes varios abiertos, que solo uno toque `04-decisiones.md`.
5. **`04-decisiones.md` prevalece** sobre cualquier otro documento si hay contradicción.
6. **No dejes copias subidas en Context** junto a la carpeta: Claude vería documentos duplicados y, tras cualquier edición, contradictorios.
7. La carpeta está en OneDrive: su historial de versiones permite recuperar cualquier cambio no deseado.
8. El **código** vivirá en un repositorio git con su propio `CLAUDE.md`; este proyecto es para diseño y conversación.
