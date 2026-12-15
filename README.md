Empirical Product Engineering eXperience (EPEX) is a Continuous Value Engineering (CVE) framework.
This repository defines the outline and layout to start a new project with.

tech-agnostic base template designed to act as a common interface across any repository (Node, Python, Go, Rust, polyglot, etc.).
The core design principle is simple:
Fixed Infrastructure (rarely touched per project): .devcontainer/devcontainer.json, AGENTS.md, and .github/workflows/ci.yml.
Project Adapter Layer (where teams plug in their stack): mise.toml and hk.pkl.
Every repo built from this base exposes the exact same command contract (bootstrap, check, check:full, fix, test, test:watch), so humans, AI agents, devcontainers, and CI never need to know which language or package manager sits underneath.

Some opinionated choices have been made:

