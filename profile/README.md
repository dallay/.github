# Dallay

> Building practical open source tools for AI workflows, developer systems, and automation that
> ships.

[![Cortex](https://img.shields.io/badge/flagship-cortex-111111?style=for-the-badge)](https://github.com/dallay/cortex)
[![AgentSync](https://img.shields.io/badge/tool-agentsync-1f6feb?style=for-the-badge)](https://github.com/dallay/agentsync)
[![Common Actions](https://img.shields.io/badge/platform-common--actions-2da44e?style=for-the-badge)](https://github.com/dallay/common-actions)

Dallay is an open source lab for tools that improve how modern teams build software.

This org is intentionally not locked into one product category. Some projects become developer
tools, some become infrastructure building blocks, and some grow into bigger platform bets. The
through line is consistent: useful software, clean interfaces, portable workflows, and systems that
hold up outside the demo environment.

## Current bets

| Project                                                      | What it is                                                                                                | Why it matters                                                                                                           |
|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| [`cortex`](https://github.com/dallay/cortex)                   | A Rust AI infrastructure stack with Rook (routing), Huginn (coding agent), and Muninn (memory).            | It brings model routing, local coding agents, and agent memory together in one stack.                                     |
| [`agentsync`](https://github.com/dallay/agentsync)           | A CLI for synchronizing AI agent instructions, commands, skills, and MCP config across coding assistants. | It solves a real ecosystem problem: too many tools, too many config formats, too much duplication.                       |
| [`common-actions`](https://github.com/dallay/common-actions) | Shared GitHub Actions and reusable workflows for the Dallay ecosystem.                                    | It keeps CI/CD consistent, reduces copy-paste automation, and makes repos easier to scale.                               |

## What Dallay tends to build

- AI tooling with a strong bias toward real usage, not hype.
- CLI utilities that remove setup friction and repeated manual work.
- Reusable automation for CI/CD, releases, validation, and repo hygiene.
- Internal platform pieces that later become good open source citizens.

## Principles

- Build composable tools that work well alone and better together.
- Prefer reliability, clarity, and maintainability over cleverness.
- Keep humans in the loop where trust, review, or judgment matters.
- Document decisions clearly so adoption is easier than reverse engineering.
- Improve incrementally, release often, and let real usage shape the roadmap.

## Start here

- Explore [`cortex`](https://github.com/dallay/cortex) for model routing, local coding agents,
  and agent memory.
- Try [`agentsync`](https://github.com/dallay/agentsync) if you use multiple AI coding assistants
  and want one source of truth.
- Adopt [`common-actions`](https://github.com/dallay/common-actions) if you want cleaner, reusable
  GitHub automation.

## Contributing

If something here helps you, you can support the work in a few simple ways:

- Open issues when you hit bugs, sharp edges, or missing docs.
- Start discussions when you see a pattern worth turning into a reusable tool.
- Send pull requests for fixes, docs improvements, tests, or features.
- Star the repos you want to see pushed further.

For contribution details, check each repository's own guidelines and conventions.

## Follow the build

More projects will show up here as they move from experiments to tools worth maintaining in public.
