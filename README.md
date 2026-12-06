# cict - Cost-of-goods Inventory Cost Tracker

A minimal web app for small-batch producers to track inventory quantities,
per-unit ingredient/material costs, and basic sales - a cost-of-goods tracker
built to replace QuickBooks Online inventory for a small production business.
Built from a qualified lead via the super-simple-software-factory pipeline
(plan-build-test-commit); the feature spec is
`specs/cict-build2_inventory-cost-tracker.md`.

## Stack

- Go, net/http stdlib only - single static binary, no framework
- SQLite via modernc.org/sqlite (pure Go, no CGO); db file created on first run
- htmx progressive enhancement: pages work without JS, htmx swaps partials
- go:embed: `templates/` is compiled into the binary; no build step
- Nix flake: `cict` binary + minimal container image, `nix develop` shell

## Go module

Module path `cict`, Go 1.26 (go.mod). Only direct dependency:
modernc.org/sqlite v1.56.0. Run with `go build -o cict .` then `./cict`,
which serves http://localhost:8080 and creates `cict.db` in the working dir.

## Layout

- `main.go`, `handlers.go`, `store.go`, `templates.go` - app source
- `templates/` - go:embed HTML templates (list, form, detail, summary pages)
- `specs/` - feature build spec for the tracker
- `adws/` - SSSF agent workflows (Python) + sqlite trace db under `adws/adw_data/`
- `tools/` - lead-gen and prompt A/B utilities
- `k8s.yaml` - Deployment, NodePort Service, and NFS PVC for cluster deploy
- `DESIGN.md` - design language (navy brand, semantic components, CSS tokens)
- `flake.nix`, `justfile`, `.env.sample`, `go.mod`, `go.sum`

## Just recipes

Run `just` (or `just --list`) to see all. Workflows take a prompt or a path to
a prompt file; `SSSF_CONFIG` swaps the agent roster config for one run.

- `default` - list every recipe
- `demo` - two cheap read-only runs end to end (start here)
- `prompt "..."` - one agent, one prompt
- `scout "..."` - read-only recon of the repo
- `plan "..."` - plan only
- `plan-build "..."` - planner, builder, commit
- `sdlc "..."` - plan, build, test, commit
- `bugfix "..."` - reproduce, diagnose, fix, commit (repro becomes regression test)
- `simple-sdlc "..."` - full chain plus review and docs
- `sessions` - last 10 runs from the trace db
- `phases <adw_id>` - phase status in sequence for a run
- `tail <adw_id>` - live event tail for a run
- `procs <adw_id>` - processes still alive for a run, with pids
- `obs` - boot the trace UI at http://localhost:4601 (needs the SSSF visualizer and bun)
