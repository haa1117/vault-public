<div align="center">

<img src="assets/branding/app-icon.webp" alt="VAULT: Sponsored Challenges icon" width="110" />

# VAULT: Sponsored Challenges

**A web app we created where sponsors fund challenges that people enter with a photo or video.**

**Web**<br/>
React · TypeScript · Supabase

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Web](https://img.shields.io/badge/Web-4A5568)

<img src="assets/screenshots/vault-challenges.webp" width="230" alt="Challenge feed with sample challenges" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/vault-showcase.webp" width="230" alt="Showcase feed with a sample photo post" />
<br/><sub>Screens from the app, with sample content.</sub>

</div>

---

## Links

- Open the app: [app.vaultchallenges.com](https://app.vaultchallenges.com)

## Overview

We created VAULT, a mobile-first web app for sponsored photo and video challenges. Sponsors set up challenges with prizes, people enter with a photo or video, and others vote and comment. It also has sports picks, a showcase feed, direct messages, a wallet and notifications, with layouts for foldable phones.

## Project at a Glance

| | |
|---|---|
| **What it is** | Photo and video challenge app, created by us |
| **Users** | Sponsors and creators |
| **Platform** | Web, installable |

## Project Showcase

The images are app screens with sample sponsors and content.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/vault-challenges.webp" width="200" alt="Challenge feed with sample challenges"/><br/><sub><b>Challenges</b><br/>Feed</sub></td>
    <td align="center"><img src="assets/screenshots/vault-showcase.webp" width="200" alt="Showcase feed with a sample photo post"/><br/><sub><b>Showcase</b><br/>Entries</sub></td>
    <td align="center"><img src="assets/screenshots/vault-sponsor.webp" width="200" alt="Sponsor portal with sample challenges"/><br/><sub><b>Sponsor portal</b><br/>Manage challenges</sub></td>
  </tr>
</table>

## Key Features

- **Challenges.** Sponsors set them up with prizes; people enter photos or videos.
- **Voting and comments.** Community feedback on entries.
- **Showcase.** A feed of posts.
- **Sports picks.** Picks alongside the challenges.
- **Messages and notifications.** Direct messages and alerts, plus a wallet.
- **Foldable layouts.** Screens adapt to dual-screen and unfolded devices.

## Engineering Highlights

### Two sides to one challenge
- **Problem:** a challenge involves a sponsor who funds it and people who enter it.
- **Approach:** sponsors set up challenges with prizes, entries are a photo or video, and others vote and comment.
- **Outcome:** each challenge runs from set-up to entries and votes in one app.

### Foldable layouts
- **Problem:** foldable phones show either a narrow or a wide screen.
- **Approach:** layouts built for the dual-screen form factor.
- **Outcome:** screens make use of the extra width.

### Reporting a challenge
- **Problem:** communities need a way to flag content.
- **Approach:** a reporting flow for challenges.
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
    subgraph L2["Backend"]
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
| Backend | Supabase |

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
