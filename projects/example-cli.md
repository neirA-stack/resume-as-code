# devenv-cli

<!-- EXAMPLE PROJECT — replace or delete. -->

**Repo:** https://github.com/janedoe/devenv-cli
**Status:** Active
**Tech stack:** Python, Click, Docker Compose

## What it does
A single-command local development environment bootstrapper. `devenv up` reads a project's manifest and spins up all dependencies (databases, message queues, cache layers) in the right order with health checks.

## My role / contribution
Sole author. Designed the manifest schema, wrote the orchestration engine on top of Docker Compose, and added a plugin system so teams can extend it for proprietary services.

## Impact
- Adopted by 30+ engineers at TechCo during internship
- 120+ GitHub stars
- Cut new-hire environment setup from ~1 day to under 10 minutes
