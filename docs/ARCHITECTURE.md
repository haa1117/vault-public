# Architecture

A React front end over a Supabase backend.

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
    subgraph L2["Backend"]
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
| Backend | Database, Auth, Storage |

## Main flow

1. A sponsor sets up a challenge with a prize.
2. People enter with a photo or video.
3. Others vote and comment.
4. A challenge can be reported from inside the app.

The labels here are conceptual. They do not reproduce production identifiers.
