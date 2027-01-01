# 02 — Components

**Status: draft.** Names of crates are provisional.

## The whole system

```mermaid
flowchart TB
    subgraph ui["Interfaces · TypeScript"]
        plugin["mythos-obsidian<br/>game master's panels"]
        opsis["opsis<br/>Foundry VTT system"]
    end
    client["External AI client"]
    subgraph process["openlore · one Rust process"]
        rpc["plugin-rpc<br/>(adapter)"]
        bridge["bridge<br/>(adapter)"]
        mcp["mcp<br/>(adapter)"]
        mythos["mythos<br/>orchestration"]
        out["vault-fs · git · ai<br/>telegram · transcriber<br/>(adapters)"]
        physical["Physical modules<br/>pharos · gens<br/>census · inventarium"]
        abstract["Abstract modules<br/>codex · chronicon<br/>nexus · vigil · cultus"]
        found["Foundation<br/>contracts · kernel · expr"]
    end
    plugin <--> rpc
    opsis <--> bridge
    client --> mcp
    rpc --> mythos
    bridge --> mythos
    mythos -->|ports| out
    mythos -->|traits| physical
    mythos -->|traits| abstract
    mcp -->|read tools| physical
    mcp -->|read tools| abstract
    physical --> found
    abstract --> found
```

## Repository layout

```
openlore/
├─ crates/
│  ├─ contracts/         published APIs, messages, ids, units
│  ├─ kernel/            notes, index, transactions
│  ├─ expr/              expression language
│  ├─ modules/
│  │  ├─ pharos/  gens/  census/  inventarium/
│  │  └─ codex/  chronicon/  nexus/  vigil/  cultus/
│  ├─ mythos/            orchestration
│  ├─ adapters/
│  │  └─ vault-fs/  git/  ai/  telegram/  transcriber/
│  │     bridge/  plugin-rpc/  mcp/
│  ├─ host/              the `openlore` executable
│  └─ xtask/             check-arch, schema generation
├─ apps/
│  ├─ mythos-obsidian/   Obsidian plugin
│  └─ opsis/             Foundry VTT system
├─ schemas/              JSON Schema generated from Rust
├─ fixtures/             an invented saga and an invented game
└─ docs/
   ├─ adr/  ref/  spec/
```

One Cargo workspace holds all the Rust. The two apps form a separate TypeScript
workspace.

## Foundation

| Crate | What it does |
|---|---|
| `contracts` | The trait of each module, the messages they exchange, ids, vectums, SI units and the tool descriptor. No logic |
| `kernel` | Parses and edits notes while keeping what a person wrote, indexes the vault, runs transactions. Reaches the disk through a port |
| `expr` | Parses and evaluates conditions, effects and formulas. Knows no module: it finds tools in the catalogue |

## Modules

The arrows show which module asks which at run time; a double
arrow means both ways. All of them go through traits.
Questions written by saga authors in conditions can add more.

```mermaid
flowchart LR
    subgraph physical["Physical"]
        pharos["Pharos"]
        census["Census"]
        inventarium["Inventarium"]
        gens["Gens"]
    end
    subgraph abstract["Abstract"]
        nexus["Nexus"]
        vigil["Vigil"]
        chronicon["Chronicon"]
        cultus["Cultus"]
        codex["Codex<br/>asks no one"]
    end
    pharos -->|areas, locations| nexus
    pharos -->|barriers| inventarium
    vigil <-->|"containment / hidden paths"| pharos
    vigil -->|membership| nexus
    census -->|routes| pharos
    census -->|residence| nexus
    census -->|norms| cultus
    inventarium <-->|"possession / object chains"| nexus
    chronicon -->|positions| census
    cultus -->|membership| nexus
```

This map is a first reading of the design. Each module's spec fixes its exact list.

## Codex and rules packages

Codex is an engine. A game is a **package**: a folder of YAML that the engine reads.
Openlore ships no game.

```mermaid
flowchart TB
    subgraph repo["openlore repository"]
        engine["codex engine"]
        schema["package schema and validator"]
        sample["invented sample game"]
    end
    subgraph own["Separate repositories"]
        base["base package<br/>one game"]
        saga["saga package<br/>rules of one world"]
        camp["campaign package<br/>GM's adjustments"]
    end
    installed[("installed packages<br/>user's folder")]
    schema -->|validates| sample
    schema -->|validates| base
    saga -->|extends| base
    camp -->|extends| base
    base --> installed
    saga --> installed
    camp --> installed
    installed -->|"exact versions, in order"| engine
```

A campaign stacks one base package, then saga packages, then campaign packages. Each
package has its own licence and release cycle.

## Mythos

`mythos` holds every decision that is neither a fact of the world nor a rule of a
game. It gathers the data an action needs, runs Codex's instructions, prepares the
context of the AI, composes events and decides what each player may see. It talks to
the outside only through ports that the adapters implement.

| Adapter | Connects |
|---|---|
| `plugin-rpc` | The Obsidian plugin |
| `bridge` | Opsis, over a local WebSocket |
| `mcp` | External AI clients, read-only |
| `vault-fs` | The files of the vault and the installed packages |
| `git` | Campaigns as branches of a saga |
| `ai` | The AI provider, with the game master's own key |
| `transcriber` | A local speech-to-text model |
| `telegram` | Private messages to each player |

## Interfaces

| App | Does | Does not |
|---|---|---|
| `mythos-obsidian` | Shows panels and forms, sends the game master's decisions, starts the process, keeps secrets | Decide, calculate or write notes |
| `opsis` | Draws scenes, tokens and counters, rolls dice, reports gestures | Interpret a roll, know a game or show a character sheet |

The plugin belongs to the first version only. A later desktop application replaces it
and keeps `mythos` unchanged.

## Contracts across languages

Rust types are the source. `xtask` generates JSON Schema from them, and the
TypeScript types come from the schema. CI fails if the generated files are out of
date.

```mermaid
flowchart LR
    rust["Rust types<br/>contracts"] -->|xtask| schema["schemas/*.json"]
    schema --> ts1["types for<br/>mythos-obsidian"]
    schema --> ts2["types for opsis"]
    schema --> forms["forms of<br/>each action type"]
    schema --> yaml["validation of<br/>rules packages"]
```

## Runtime flow: an action with a roll

```mermaid
sequenceDiagram
    actor P as Player
    participant O as Opsis
    participant M as Mythos
    actor GM as Game master
    participant X as Codex
    participant K as Kernel
    P->>GM: says what the character does
    GM->>M: writes or dictates it
    M->>M: builds the structured action, with AI or a form
    loop until Codex answers done
        M->>X: resolve(action, answers so far)
        X-->>M: roll, choose, show or done
        opt choose
            M->>GM: asks for the decision
            GM-->>M: answer
        end
        opt roll
            M->>O: request_roll(dice)
            O->>P: button
            P->>O: rolls
            O-->>M: value of each die
        end
    end
    M->>GM: proposed changes
    GM->>M: accepts, edits or discards
    M->>K: one event, all changes or none
    M->>O: updated counters and message
```

Codex remembers nothing between calls. Each call carries the action and every answer
so far, so a resolution can be repeated from its record.
