# Nguyen Ngo

I'm a staff software engineer based in Ho Chi Minh City, Vietnam. I build backend platforms and work remotely with startup teams in the US, Australia and Singapore.

## Menlo Research

I work remotely from Vietnam with [Menlo Research](https://github.com/menloresearch), an AI and robotics lab in Singapore.

**Staff Engineer, Asimov · March 2026–present**

- I build the cloud and edge services that let operators register, pair with and share humanoid robots. Organization roles and capability-based permissions let owners delegate control.
- I developed a signed command protocol in Go, Rust and Python. Each robot verifies incoming commands on-device using delegated session keys.
- I set up release workflows for developer tools and robot firmware, including independent approval, signed releases and over-the-air updates.

The lab publishes the [Asimov 1 robot design](https://github.com/menloresearch/asimov-1) and [Cyclotron](https://github.com/menloresearch/cyclotron), its Isaac Lab framework for training Asimov with reinforcement learning.

## Selected work on Jan

**Senior Software Engineer, Jan · September 2025–March 2026**

I built Jan's self-hosted chat platform from the React client to the Go services behind its OpenAI-compatible API. I used OpenTelemetry to trace requests across services and Prometheus and Grafana to monitor them. [Jan Server](https://github.com/janhq/server)

- **Agent workflows.** I built a service that lets models use tools across multiple steps through the Model Context Protocol (MCP), including web search, page retrieval and sandboxed code execution. [Server PR #426](https://github.com/janhq/server/pull/426)
- **API integrations.** I added runtime gateway configuration to the Jan CLI so users can choose a provider endpoint and pass custom headers at launch. [CLI PR #9098](https://github.com/janhq/jan/pull/9098)
- **Observability.** I added session IDs to agent metrics and kept measurements available for retry when an export failed. [Agent PR #9099](https://github.com/janhq/jan/pull/9099)
- **Authentication and onboarding.** I fixed the web build and Google sign-in through Keycloak, and updated the setup guide. [Server PR #494](https://github.com/janhq/server/pull/494)

## Other open-source projects

- **[Tokevo](https://github.com/locnguyen1986/tokevo)** is an open source AI router you host: one endpoint for every model, showing what your AI work costs and what it's for. I build it in Go, React and Rust. One command starts Tokevo Lite with its own PostgreSQL, and teams can see spending by person, project and tag, and set limits. [Website](https://tokevo.dev) · [Releases](https://github.com/locnguyen1986/tokevo/releases)
- **[Code AIO](https://github.com/solana221325/code-aio)** is a local-first AI agent harness I contribute to. Its plugin architecture lets developers extend the agent and run it with local models or hosted providers.

My broader work spans product architecture, payment integrations and data platforms. My [LinkedIn profile](https://www.linkedin.com/in/ngonguyenlocnguyen/) covers my experience building products and engineering teams.
