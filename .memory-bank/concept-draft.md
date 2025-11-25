# Memory Bank Concept Structure

## 1. Core Philosophy
**Memory Bank** is an **Agent-Native Knowledge System** embedded directly in the codebase. It serves as the shared brain between Human and AI Agents.

### Key Principles
- **Agent-First**: Optimized for context window efficiency (annotated links, summaries).
- **Single Source of Truth (SSOT)**: No duplication; every concept has one home.
- **Living Documentation**: Updated as part of the "Protocol" (work process), not after.
- **Structured Access**: C4 Model (System -> Container -> Component) for predictable navigation.

## 2. Structural Components

### A. The "Bible" (Immutable Core)
*Standard rules that don't change between projects.*
- **MBB (Memory Bank Bible)**: Principles, Naming Conventions, File Standards.
- **Flow Guide**: The standard operating procedure (Git, Contexts, Protocols).

### B. The "Skeleton" (Project Specific Structure)
*The folder structure to be initialized.*
- `L1 System`: `product.md`, `architecture.md`, `structure.md` (Placeholders).
- `L2 Containers`: Directories for `api`, `client`, `shared`, etc.
- `L3 Components`: Templates for Duo Files (Summary + Details).

### C. The "Protocol" (Operational Layer)
*How changes are made and recorded.*
- `.protocols/`: Directory for active work logs.
- `archive/`: History of changes.

## 3. Integration Scenarios

### Scenario A: New Project (Greenfield)
1. **Init**: Copy `mbb/`, create folder structure.
2. **Define**: Fill L1 templates (What is this product?).
3. **Flow**: Start using Protocols for initial features.

### Scenario B: Existing Project (Brownfield)
1. **Map**: Analyze existing code to map to C4.
2. **Init**: Install Memory Bank structure.
3. **Backfill**: Create L1 and L2 indexes pointing to code.
4. **Migrate**: Gradually document L3 as files are touched (Lazy Migration).

## 4. The "Product" (This Repo)
This repository serves as the **Seed**.
- Contains the **Golden Standard** of MBB.
- Contains **Templates** for all levels.
- Contains **Tools** (CLI/Scripts) to automate `init`, `validate`, `new-protocol`.
