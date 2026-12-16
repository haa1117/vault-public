# Architecture

Our changes sit in the front end over the client's existing backend.

![System overview](../assets/diagrams/system-overview.svg)

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Challenges"]
        N0_1["Showcase"]
        N0_2["Sponsor"]
        N0_3["Messages"]
    end
    subgraph L1["Design system"]
        N1_0["Components"]
        N1_1["Foldable layouts"]
    end
    subgraph L2["Existing backend"]
        N2_0["Database"]
        N2_1["Auth"]
        N2_2["Storage"]
    end
    L0 --> L1
    L1 --> L2
```

## Layers

| Layer | Parts |
|---|---|
| Screens | Challenges, Showcase, Sponsor, Messages |
| Design system | Components, Foldable layouts |
| Existing backend | Database, Auth, Storage |

## Main flow

1. Take the design for a screen.
2. Apply it to the existing screen and its states.
3. Check narrow and foldable layouts.
4. Add features such as reporting.

The labels here are conceptual. They do not reproduce production identifiers.
