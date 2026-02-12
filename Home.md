# ORMI-CORE Developer Documentation

Welcome to the ORMI-CORE developer documentation. This guide covers everything you need to extend the webapp through plugins, widgets, datasources, and custom renderers.

## Quick Start

- **[Installation & Setup](Installation)** — Get ORMI running with Docker or locally
- **[Plugin System Overview](Plugin-System)** — Understand hooks and plugin architecture
- **[Creating Your First Plugin](Creating-a-Plugin)** — Step-by-step guide

## Core Concepts

ORMI-CORE is a modular, plugin-based framework for building real-time data visualization dashboards.

### What Can You Build?

- **Custom Widgets** — Interactive data visualizations (charts, maps, 3D views)
- **Datasources** — Connect to ROS2, WebSocket, REST APIs, and more
- **Plugins** — Extend functionality through hooks and filters
- **Custom Forms** — Specialized UI components for configuration
- **Transforms** — Coordinate system conversions and TF tree management

### Architecture Highlights

```mermaid
graph TB
    subgraph "Main Thread"
        UI[React UI Layer]
        PM[PluginManager<br/>Hooks & Pub/Sub]
        HOST[WorkerDatasourceHost<br/>RPC Client]
        LDS[LocalDataSourceProvider<br/>Per-Widget Buffers]
    end

    subgraph "Web Worker Thread"
        WORKER[Datasource Worker<br/>RPC Server]
        CLIENT[External Client<br/>WebSocket/REST]
    end

    UI -->|subscribe| LDS
    LDS -->|register callback| PM
    PM -->|manage hooks| HOST
    HOST <-->|RPC Protocol| WORKER
    WORKER <-->|network I/O| CLIENT
    WORKER -->|publish + transfer| HOST
    HOST -->|doAction| PM
    PM -->|dispatch| LDS
    LDS -->|buffer| UI

    style UI fill:#e8f5e9
    style PM fill:#fff3e0
    style HOST fill:#e3f2fd
    style WORKER fill:#f3e5f5
    style CLIENT fill:#fce4ec
    style LDS fill:#e8f5e9
```

**Key Features:**

- Worker-based datasources for non-blocking I/O
- Type-safe RPC protocol between threads
- Zero-copy transfers for large data (Float32Array)
- Buffered updates at 30Hz (configurable)

## Documentation

### Getting Started

1. [Installation & Setup](Installation)
2. [Development Environment](Development-Setup)
3. [Quick Reference & Code Snippets](Quick-Reference)

### Core Concepts

4. [Plugin System](Plugin-System)
5. [Data Flow Architecture](Data-Flow)
6. [Type System](Type-System)
7. [Dashboard System](Dashboard-System)
8. [Widgets](Widgets)
9. [Datasources](Datasources)
10. [Renderers](Renderers)
11. [Transforms & Coordinate Systems](Transforms)
12. [Templates](Templates)
13. [Button Holders](Button-Holders)

### API Reference

- [Plugin API Reference](Plugin-API)
- [Widget API Reference](Widget-API)
- [Datasource API Reference](Datasource-API)
- [Dashboard API Reference](Dashboard-API)
- [Renderers API Reference](Renderers-API)
- [Transforms API Reference](Transforms-API)
- [Templates API Reference](Templates-API)
- [Type System API Reference](Type-System-API)
- [Button Holder API Reference](Button-Holder-API)

### Guides & Examples

- [Creating a Plugin](Creating-a-Plugin)
- [Creating a Widget](Creating-a-Widget)
- [Creating a Datasource](Creating-a-Datasource)
- [Creating a Custom Renderer](Creating-a-Custom-Renderer)

## Technology Stack

- **Turborepo** — Monorepo build orchestration
- **TypeScript** — Type-safe development
- **React** — UI framework
- **JSON Forms** — Configuration UIs
- **Bun** — Package manager & runtime

## Repository Structure

```
apps/
  └─ web/          Next.js application
packages/
  ├─ ormi-core/    Core framework
  ├─ ormi-plugins/ Plugin infrastructure
  ├─ ui/           Shared UI components
  └─ utils/        Shared utilities
plugins/
  └─ ormi-*        Plugin implementations
```

## Help and Resources

- Check [Quick Reference](Quick-Reference) for common patterns and code examples
- Review example plugins in the `plugins/` directory
- See [Plugin System](Plugin-System) documentation for detailed technical information
