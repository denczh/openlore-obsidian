# 01 — Architecture

**Status: draft.** Decisions are cited as `ADR NNNN`.

## Shape: one process, nine modules

Openlore runs as one local process, `openlore`, on the game master's computer. It
is the only program that writes to the vault on Openlore's behalf (`ADR 0002`).
Everything else is an interface to it.

```mermaid
flowchart LR
    gm(["Game master"])
    players(["Players"])
    subgraph pc["Game master's computer"]
        plugin["Mythos plugin<br/>(Obsidian, TypeScript)"]
        host["openlore<br/>(one Rust process)"]
        vault[("Vault<br/>Markdown notes")]
        packages[("Rules packages<br/>YAML")]
        gmview["Opsis, GM's browser<br/>(Foundry VTT, TypeScript)"]
        ext["External AI client<br/>(optional)"]
    end
    subgraph cloud["Outside"]
        foundry["Foundry VTT server"]
        llm["AI provider"]
        telegram["Telegram"]
    end
    gm --> plugin
    gm -->|edits by hand| vault
    plugin <-->|local RPC| host
    host <--> vault
    host --> packages
    gmview <-->|local WebSocket| host
    ext -->|MCP, read-only| host
    gmview <--> foundry
    players --> foundry
    host --> llm
    host --> telegram
    telegram --> players
```

At most one `openlore` process serves a vault at a time.

## The nine modules

| Module | Owns | Layer |
|---|---|---|
| **Pharos** | Places, connections, areas, geometry, routes | Physical |
| **Gens** | Characters with a name and their badges | Physical |
| **Census** | Population, creatures, roles, agendas | Physical |
| **Inventarium** | Objects, inventories, states | Physical |
| **Codex** | Rules, sheets, mechanical state | Abstract |
| **Chronicon** | Plots, scenes, events, game time | Abstract |
| **Nexus** | Relations between entities | Abstract |
| **Vigil** | Information and who knows it | Abstract |
| **Cultus** | Cultures, languages, religions | Abstract |

A module is independent in the ways that matter: it has its own crate, folder,
published API and spec. It does not have its own process.

## Modules ask, they never look inside

A module never reads another module's folder or internal types. It asks through the
other module's **published API**, a Rust trait in `openlore-contracts` (`ADR 0003`).

*Example.* Vigil has to know whether information that is public in a region is also
public in a tavern of that region. It does not walk the hierarchy of places. It
calls `pharos.within(tavern, region)` and gets a yes or a no. How Pharos stores
containment stays private to Pharos.

```mermaid
flowchart TB
    subgraph contracts["openlore-contracts"]
        pt["trait Pharos"]
        vt["trait Vigil"]
    end
    pharos["Pharos crate"]
    vigil["Vigil crate"]
    host["host"]
    pharos -->|implements| pt
    pharos -->|"asks knows()"| vt
    vigil -->|implements| vt
    vigil -->|"asks within()"| pt
    host -->|connects them at start-up| pharos
    host -->|connects them at start-up| vigil
```

The two crates need each other at run time, but neither depends on the other when
it is compiled. Each depends only on the contracts.

**Codex is stricter.** It asks no other module anything. Mythos passes it the data
that each action type declares.

### Questions that chase their own tail

Saga authors write conditions, and a condition can ask any module. A door that opens
only if its own destination is reachable would send the router back to that door for
ever. Every query therefore carries a context with the chain of questions in
progress. If a question repeats inside its own chain, it stops, counts as not met,
and the game master gets a warning that names the notes involved.

## One catalogue, four kinds of tool

Each tool is declared once by its module, with a name, a schema and a **kind**. The
kind decides who can use it.

| Kind | Example | Conditions and effects | AI and MCP | Mythos |
|---|---|---|---|---|
| Condition | `vigil.knows` | as a condition | no | yes |
| Effect | `nexus.set_label` | as an effect | no | yes |
| Operation | `chronicon.start_scene` | no | no | yes |
| Read | `pharos.route` | no | yes | yes |

- **Mythos** calls modules directly, in the same process.
- **MCP** exposes only the Read kind, from one server, with tools grouped by module.
- A query that only another module needs belongs to the trait alone. It is not a tool.

## Writes: modules propose, the kernel commits

No module touches the disk. Given a command, it returns the changes to its own notes.
Mythos gathers the changes of every module involved, adds the event, and hands the
whole to the kernel (`ADR 0004`).

```mermaid
sequenceDiagram
    actor GM as Game master
    participant M as Mythos
    participant C as Chronicon
    participant S as Other modules
    participant K as Kernel
    participant V as Vault
    GM->>M: accepts a result
    M->>K: open transaction
    M->>C: plan the event
    C-->>M: changes in chronicon/
    M->>S: plan each effect
    S-->>M: changes in their folders
    M->>K: commit
    K->>K: check folders and hand edits
    alt all valid
        K->>V: journal, then write every note
        K-->>M: done
    else any invalid
        K-->>M: refused, nothing written
    end
    M-->>GM: outcome
```

The kernel enforces three rules:

1. **Folder ownership.** A change outside the module's own folder is refused.
2. **All or nothing.** After a crash, the journal completes the commit or undoes it.
3. **No lost edits.** If a person changed a note after Openlore read it, the commit
   is refused and the changes are planned again.

Inside a transaction, a module sees the changes already planned in it. An event can
therefore create a creature and relate it to a place in one step.

Token moves and the order of action are recorded without an event. They are the only
exceptions to "state changes through events", and they still go through the kernel.

## Inside a module: slices over a shared domain

A module is a hexagon at its edge and a set of **vertical slices** inside. A slice
is one tool: its input, its logic, its output and its tests, in one folder.

```
pharos/src/
  domain/          Place, Connection, containment rules
  features/
    route/         one folder per tool
    within/
    set_label/
  api.rs           implements the Pharos trait
  catalogue.rs     declares the tools
```

- A slice never calls another slice. What two slices share moves down to `domain/`.
- A slice is also the unit of specification and of work: one section in the module's
  spec, one pull request.

## The dependency rule

Dependencies point towards the foundation. Every crate declares its **layer**, and
`xtask check-arch` fails the build on a forbidden dependency or a missing layer.

```mermaid
flowchart BT
    subgraph foundation["foundation"]
        contracts["contracts"]
        kernel["kernel"] --> contracts
        expr["expr"] --> contracts
    end
    modules["module (nine crates)"] --> foundation
    mythos["orchestration (mythos)"] --> foundation
    adapters["adapter"] --> foundation
    adapters --> mythos
    host["host"] --> adapters
    host --> modules
    host --> mythos
```

| Layer | May depend on |
|---|---|
| `foundation` | Other foundation crates, without cycles |
| `module` | `foundation`. Never another module |
| `orchestration` | `foundation`. It reaches modules through their traits |
| `adapter` | `foundation`, `orchestration` |
| `host` | Everything. Nothing depends on it |
| `tooling` | Unrestricted |

## Cross-cutting rules

- **Games stay in Codex.** No other crate, and neither TypeScript app, contains the
  name or a rule of a game.
- **Foundry stays in Opsis.** Pixels, wall types and Foundry documents never reach
  Rust.
- **SI units.** Lengths are metres in every note and message. Game time is an integer
  number of vectums, 1000 to the day. Both are distinct types in Rust.
- **Warn on read, refuse on write.** A malformed note produces a warning and never
  blocks the game. A malformed change from Openlore itself is refused.
- **Repeatable answers.** The same vault and the same question give the same answer.
  Chance enters only as dice in Codex and as proposals in Census and Cultus.
- **Secrets stay local.** The plugin keeps keys in Obsidian's secret storage and hands
  them to the process after it starts, never on the command line. What Vigil restricts
  is never sent to a view.
