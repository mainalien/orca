# Alien Fleet Usage & Architecture Guide — Orca (`ALI-5202`)

`mainalien/orca` is the **Alien Fleet fork** of [`stablyai/orca`](https://github.com/stablyai/orca) — an Electron + mobile companion + Remote-SSH desktop orchestrator for running parallel coding-agent worktrees with unified usage/cost telemetry.

This document defines how the Alien Fleet operates Orca, enforces our provider policy without breaking upstream sync, and maintains minimal fork divergence.

## Architecture Overview

```mermaid
flowchart TB
    subgraph Operator["Operator Surface"]
        DESK["Orca Desktop (Electron)<br/>Multi-pane terminals · Diff/PR review · Status bar"]
        MOB["Orca Mobile Companion<br/>iOS / Android notifications &amp; follow-ups"]
    end

    subgraph Runtime["Execution &amp; Isolation Layer"]
        WT["Isolated Git Worktrees<br/>/data/_worktrees/&lt;ALI-id&gt;-&lt;slug&gt;"]
        SSH["Remote-SSH / Managed Host Runtime<br/>Linux fleet hosts (never edit live prod checkouts)"]
    end

    subgraph ApprovedAgents["Alien Fleet Approved Coding Agents"]
        CLAUDE["Claude Code / Claude Agent Teams<br/>(Anthropic)"]
        CODEX["Codex CLI<br/>(OpenAI)"]
        GEMINI["Gemini CLI / Antigravity<br/>(Google)"]
        GROK["Grok CLI / GitHub Copilot / OpenCode<br/>(Western providers only)"]
    end

    subgraph Telemetry["Usage &amp; Cost Telemetry (Main Process)"]
        CPRICE["claude-usage/claude-model-pricing.ts<br/>Exact version &amp; long-context pricing"]
        XPRICE["codex-usage/codex-model-pricing.ts<br/>GPT/Codex &amp; 272K long-context pricing"]
        RL["rate-limits/*<br/>Claude · Codex · Gemini · Antigravity · Cursor"]
    end

    subgraph Delivery["Git &amp; Governance Delivery"]
        GL["gitleaks + Test Suite<br/>Zero secrets · No --no-verify"]
        PR["Draft PRs on GitHub<br/>Linked to Linear ALI-xxxx (never merge to main)"]
    end

    DESK <--> MOB
    DESK --> WT
    DESK --> SSH
    WT --> ApprovedAgents
    SSH --> ApprovedAgents
    ApprovedAgents --> Telemetry
    Telemetry --> DESK
    ApprovedAgents --> GL --> PR
```

## Provider & Model Policy Audit (`ALI-5202`)

### 1. Approved Agents & Pricing Tables (Verified)

| Surface | Upstream Module | Policy Status | Notes |
| --- | --- | --- | --- |
| Claude Code / Agent Teams | `src/main/claude-usage/claude-model-pricing.ts` | **Approved** | Anthropic Claude models only; exact version matching + long-context tiering |
| Codex CLI | `src/main/codex-usage/codex-model-pricing.ts` | **Approved** | OpenAI GPT/Codex models only; 272K long-context tiering |
| Gemini CLI / Antigravity | `src/main/rate-limits/gemini-usage-fetcher.ts`, `antigravity-usage-fetcher.ts` | **Approved** | Google models only |
| Grok CLI / Copilot / Cursor | `src/main/acp/acp-dialects/grok-model-catalog.ts`, `cursor-usage-mapping.ts` | **Approved** | Western providers only |
| OpenCode / Pi | `src/main/opencode-usage/*`, `src/main/pi/*` | **Approved (restricted)** | Must be configured exclusively with approved Western model providers |

### 2. Upstream Bundled Third-Party Connectors (Prohibited — Do Not Enable)

Because `mainalien/orca` tracks upstream `stablyai/orca` (`isFork: true`), upstream includes optional third-party CLI entries, icons, i18n strings, and rate-limit fetchers for PRC-origin coding agents and providers across upstream `src/` and `docs/readme/` (361 upstream files).

**Fork Policy:**
- **Never authenticate, launch, or configure** any PRC-origin LLM, coding CLI, or embedding provider inside Orca (including upstream community catalog connectors or status-bar usage fetchers for non-Western providers).
- **Hide non-approved providers** in the Orca Status Bar visibility menu (`StatusBarVisibilityMenu`) and never place credentials for disallowed providers on fleet hosts.
- **Do not bulk-delete upstream connectors** on `main`: stripping 361 upstream files breaks upstream unit tests and creates unmaintainable rebase conflicts on every `stablyai/orca` sync. Upstream parsers and tests remain untouched so `main` can fast-forward cleanly from upstream.

## Alien Fleet Operating Workflow

1. **Worktree-only edits:** Launch Orca panes strictly against isolated worktrees under `/data/_worktrees/<ALI-id>-<slug>` (never against live production checkouts such as `~/intelligent_life` or `/opt/il/*`).
2. **Pre-commit & secret hygiene:** Run repository tests and `gitleaks detect` before pushing; never bypass hooks with `--no-verify` and never commit `.env` files or secrets.
3. **Draft PR delivery:** Push feature branches to `origin` and open Draft PRs linked to their Linear `ALI-xxxx` ticket. Never merge directly to `main`.

## Fork Maintenance & Sync Hygiene

- Keep `main` aligned with `stablyai/orca` `main` so upstream usage/pricing updates (e.g., new Claude and Codex model pricing rows) land cleanly.
- Keep Alien Fleet additions strictly isolated:
  - Fleet documentation lives in `docs/ALIEN_FLEET_USAGE.md` (zero conflict with upstream docs).
  - Targeted host fixes live on focused branches (e.g., `fix/ali6221-dpr-resolution`) until upstreamed or explicitly rebased.
- Never modify `pnpm-lock.yaml` unless performing an intentional dependency upgrade tested via `pnpm install` + `pnpm test`.
