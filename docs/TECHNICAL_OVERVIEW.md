# Technical Overview

**Status:** Exploration only; no stack selected.

## 1. Architecture direction

Mavemi is expected to contain two conceptual layers:

### Game layer
- Individual game implementations.
- Game-specific rules, rendering, input, and state.
- A consistent interface for launch, pause, restart, and reporting a session result where practical.

### Platform layer
- Catalog and game discovery.
- Shared navigation and presentation.
- Optional identity, profiles, invitations, and social features.
- Shared telemetry and operational services, subject to privacy decisions.

The boundary should allow a game to run and be tested independently from the wider platform.

## 2. Proposed high-level shape

```text
Player
  |
  v
Mavemi Client
  |---- Game Catalog
  |---- Game Launcher
  |        |---- Game A
  |        |---- Game B (future)
  |
  |---- Account / Social Features (future, optional)
  |
  v
Platform Services (only when needed)
```

This is a conceptual map, not a final deployment architecture.

## 3. Technology selection criteria

Evaluate candidate technologies against:

- Target platforms and browser/device support.
- Performance for 2D and lightweight 3D games.
- Multiplayer and networking needs.
- Ease of development for a small team.
- Accessibility and input support.
- Deployment and hosting cost.
- Testing, debugging, and long-term maintenance.
- Licensing and ecosystem health.

## 4. Decisions intentionally deferred

- Frontend framework.
- Game framework or engine.
- Backend language and framework.
- Database and account provider.
- Real-time networking approach.
- Hosting and deployment provider.
- Analytics and crash reporting.

Do not add production dependencies until the first target platform and first game are selected.

## 5. Engineering principles

- Keep game rules separate from presentation where reasonable.
- Avoid coupling every game to account or social services.
- Validate all client-submitted scores and state if competitive features are introduced.
- Collect the minimum player data needed.
- Never commit credentials, private keys, tokens, or production secrets.
- Add automated tests around core game rules and platform-critical behavior.
