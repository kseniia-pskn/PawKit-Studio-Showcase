# PawKit Studio

**[Open the interactive tour](https://kseniia-pskn.github.io/PawKit-Studio-Showcase/?lang=en)** · [Українська](README.uk.md)

**A configurable iOS app builder for pet businesses**  ·  SwiftUI  ·  Swift Package Manager  ·  FastAPI  ·  PostgreSQL  ·  Alpha 4.1

A dog school needs coursework and a practice diary. A hotel needs capacity checks and a handover report. PawKit Studio lets each business configure its own workflows, services and visual identity while sharing a Swift foundation.

![Template selection, calendar and app branding](showcase.svg)

_Interface illustrations with sample data._

## From business setup to an iOS app

```mermaid
flowchart TD
    A["Select a business template"] --> B["Set services, staff and availability"]
    B --> C["Configure identity and app modules"]
    C --> D{"Choose an output"}
    D -->|Preview| E["Review the customer experience"]
    D -->|Brand configuration| F["Prepare a branded Xcode project"]
    F --> G["Build and test on iOS"]
```

## Twelve templates

| Workflow | Templates | Example |
| --- | --- | --- |
| Education | LUNA · MILO · WILLOW | Run classes, schedule individual sessions or track behavior observations. |
| Stays | NEST · SUNNY · SCOUT | Plan overnight stays, daycare shifts or camps with a daily activity log. |
| Care and training | FIELD · ROAM · VITA | Document training stays, home visits or clinic appointments. |
| Grooming and sports | MOKA · NORTH · AQUA | Compare grooming results, log sports performance or reserve pool lanes. |

## Roles within a business

```mermaid
flowchart TD
    O["Business owner"] -->|Appoints| A["Administrator"]
    O -->|Controls| S["Subscription and project backup"]
    A -->|Invites| P["Specialist"]
    A -->|Invites| F["Client linked to a family"]
    P --> N["Visit notes and attachments"]
    N -->|Shared with this family| F
```

| Role | Day-to-day work |
| --- | --- |
| Owner | Manages the workspace, billing, access and full project copies. |
| Administrator | Maintains the catalog, family records, calendar and service desk. |
| Specialist | Works with pets, appointments, notes and files. Family contact fields and checkout are restricted. |
| Client | Sees their own family records and shared materials, books appointments and follows up with the team. |

The booking calendar checks staff availability and required resources. A pool session, for example, needs both an instructor and a free lane. A catalog entry for an instructor does not grant a staff login.

## What the alpha demonstrates

- A browser-based configurator with a branded iOS project export.
- A SwiftUI client with multiple pet profiles and opt-in journal synchronization.
- Separate server workspaces for customer records, appointments, shared files and subscription simulations.
- Version checks for concurrent updates and role-specific access to family data.

## Architecture

```mermaid
flowchart TD
    A["Browser builder"] --> B["Brand configuration"]
    A --> C["Local template logs"]
    B --> D["SwiftUI app and Swift package"]
    D --> E["Personal pet journal"]
    D -->|Sign in| F["FastAPI workspace"]
    E -->|Opt-in sync| F
    F --> G["PostgreSQL business records"]
```

## Roadmap

- **Next test** · Follow one appointment through booking, staff notes and the family report.
- **Under consideration** · Optional publication of services and available times in PawKolo.

**Project status** · Private alpha with test data. The public repository contains the website and product documentation. Application source stays private. App signing, distribution and live payments are outside the demo.

[Explore PawKolo, the community app for pet parents](https://github.com/kseniia-pskn/PawKolo)
