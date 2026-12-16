<div align="center">

<img src="assets/branding/app-icon.webp" alt="VAULT: Sponsored Challenges icon" width="110" />

# VAULT: Sponsored Challenges

**Design implementation and later features on an existing app for sponsored photo and video challenges.**

**Web**<br/>
React · TypeScript · Supabase

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Web](https://img.shields.io/badge/Web-4A5568)

<img src="assets/screenshots/vault-challenges.webp" width="230" alt="Challenge feed with sample challenges" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/vault-showcase.webp" width="230" alt="Showcase feed with a sample photo post" />
<br/><sub>Screens in the new design, with sample content.</sub>

</div>

---

## Links

- Client's web app: [app.vaultchallenges.com](https://app.vaultchallenges.com)

## Our Scope

VAULT is the client's **existing product**. Our work is the **design implementation** across its screens, including foldable layouts, and **features added later**, such as challenge reporting. We did not create the original product.

## Project at a Glance

| | |
|---|---|
| **Client work** | Existing photo and video challenge app |
| **Our part** | Design implementation and later features |
| **Platform** | Web, installable |

## Project Showcase

The images are app screens in the new design with sample sponsors and content.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/vault-challenges.webp" width="200" alt="Challenge feed with sample challenges"/><br/><sub><b>Challenges</b><br/>Feed</sub></td>
    <td align="center"><img src="assets/screenshots/vault-showcase.webp" width="200" alt="Showcase feed with a sample photo post"/><br/><sub><b>Showcase</b><br/>Entries</sub></td>
    <td align="center"><img src="assets/screenshots/vault-sponsor.webp" width="200" alt="Sponsor portal with sample challenges"/><br/><sub><b>Sponsor portal</b><br/>Manage challenges</sub></td>
  </tr>
</table>

## What the Product Includes

- **Challenges.** Sponsors set them; people enter photos or videos.
- **Voting and comments.** Community feedback on entries.
- **Showcase.** A feed of posts.
- **Messages and notifications.** Keep people up to date.

## Engineering Highlights

### Restyling a working product
- **Problem:** a redesign can break flows that already work.
- **Approach:** the new design was applied screen by screen over the existing behaviour.
- **Outcome:** a consistent look without rebuilding the product.

### Foldable layouts
- **Problem:** foldable phones show either a narrow or a wide screen.
- **Approach:** layouts were added for the dual-screen form factor.
- **Outcome:** screens make use of the extra width.

### Reporting a challenge
- **Problem:** communities need a way to flag content.
- **Approach:** a reporting flow was added for challenges.
- **Outcome:** problems can be raised from inside the app.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="VAULT: Sponsored Challenges system overview" width="900" />
</p>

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

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Front end | React 19, TypeScript, TanStack Start and Query, Vite, Tailwind CSS, Radix, Motion |
| Backend (existing) | Supabase |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio case study. No source code is included. See [RIGHTS.md](RIGHTS.md) for usage terms.
