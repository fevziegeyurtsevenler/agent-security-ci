<p align="center"><img src="assets/banner.svg" alt="agent-security-ci" width="100%"></p>

# agent-security-ci

<p align="center">
  <b>Copy-paste GitHub Actions recipes that put AI-agent extension security into CI.</b><br>
  Scan <b>Skills</b>, <b>MCP servers</b>, and <b>rules files</b> on every push and pull request —
  block risky merges, and surface findings in your repo's <b>Security → Code scanning</b> tab.
</p>

<p align="center">
  <img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache_2.0-blue.svg">
  <img alt="GitHub Actions recipes" src="https://img.shields.io/badge/GitHub_Actions-copy--paste_recipes-2088FF?logo=githubactions&logoColor=white">
  <img alt="Scanner: uncloak" src="https://img.shields.io/badge/engine-uncloak-8250df">
  <img alt="Output: SARIF to Code Scanning" src="https://img.shields.io/badge/output-SARIF_%E2%86%92_Code_Scanning-informational">
  <img alt="Mapped to OWASP LLM Top 10 2025" src="https://img.shields.io/badge/mapped_to-OWASP_LLM_Top_10_2025-111111">
  <img alt="Mapped to MITRE ATLAS" src="https://img.shields.io/badge/mapped_to-MITRE_ATLAS-c8102e">
</p>

---

Your team now installs third-party **Agent Skills, MCP servers, and rules files** the way it installs npm packages — but the review model hasn't caught up. Those files can carry **hidden instructions the reviewer's eyes never see**: invisible Unicode, bidi overrides, tool-description poisoning, `curl | bash` installers. The fix is the same one we already trust for dependencies and IaC: **make the check automatic, in CI, on every change.**

`agent-security-ci` is a set of ready-to-use workflow files that do exactly that, built around the open-source [**uncloak**](https://github.com/fevziegeyurtsevenler/uncloak) scanner. Copy a YAML into `.github/workflows/`, commit, done. Each recipe is deliberately small and honest about its scope — static analysis is **one layer**, not a guarantee.

> This is not the only way to scan agent extensions, and it is not a completeness claim. Other scanners exist (NVIDIA **SkillSpector**, Snyk **agent-scan**, Cisco **skill-scanner**); a [defense-in-depth recipe](#recipe-6--defense-in-depth-run-a-second-scanner) below shows how to run one alongside uncloak. The goal here is a low-friction, auditable CI gate you can adopt today.

## Why gate this in CI

Agent extensions are executable trust surfaces, and the review gap is measurable. A published Snyk analysis of **3,984 agent skills reported 36.8% as problematic and 76 as confirmed-malicious** — the kind of ratio that argues for automation over eyeballing. The structural reason is that **agents cannot cleanly separate instructions from data**, so any text an extension carries (even text you can't see) can become a command. A CI gate is the "read it before you run it" check applied to the whole supply chain, every time it changes.

## What's in this repo

```
agent-security-ci/
├── workflows/                    # copy any of these into .github/workflows/
│   ├── pr-gate.yml               # 1 · block PRs on HIGH+ findings
│   ├── code-scanning-sarif.yml   # 2 · upload SARIF to the Security tab
│   ├── fail-on-thresholds.yml    # 3 · advisory vs. blocking severities
│   ├── changed-skills.yml        # 4 · scan only changed agent surfaces (fast)
│   ├── nightly-audit.yml         # 5 · scheduled full-repo audit
│   └── defense-in-depth.yml      # 6 · uncloak + a second scanner, both to SARIF
├── pre-commit/
│   └── .pre-commit-config.yaml   # local pre-commit hook
├── examples/                     # intentionally-malicious fixtures to prove the gate fires
└── README.md
```

Every recipe uses uncloak's real composite-action interface:

| Input | Default | Meaning |
|---|---|---|
| `path` | `.` | File or directory to scan |
| `fail-on` | `high` | Fail the job at/above this severity (`info`·`low`·`medium`·`high`·`critical`) |
| `format` | `terminal` | Console format (`terminal`·`json`·`sarif`) |
| `sarif-file` | *(unset)* | Also write a SARIF report to this path for code-scanning upload |

Exit codes are CI-friendly: **`0`** = clean, **`2`** = a finding at/above `fail-on`.

---

## Quick start

Drop this into `.github/workflows/agent-security.yml` and push. That's the whole setup.

```yaml
# .github/workflows/agent-security.yml
name: agent-security
on:
  push:
  pull_request:
jobs:
  uncloak:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: high
```

A PR that adds a Skill with hidden instructions now turns the check red **before** anyone installs it.

---

## Recipes

### Recipe 1 · PR gate (`workflows/pr-gate.yml`)

The minimal blocking check — same as Quick start, scoped to pull requests so the status shows up on the PR.

```yaml
name: agent-security-pr-gate
on:
  pull_request:
jobs:
  uncloak:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: high
```

Then require the `uncloak` check in **Settings → Branches → Branch protection** to make it a merge blocker.

### Recipe 2 · SARIF → Code scanning (`workflows/code-scanning-sarif.yml`)

Write a SARIF report and upload it so findings appear in **Security → Code scanning**, with inline PR annotations and history.

```yaml
name: agent-security-codescan
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
  security-events: write        # required to upload SARIF
jobs:
  uncloak:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: high
          sarif-file: uncloak.sarif
      - name: Upload SARIF to code scanning
        if: always()            # upload even when the gate fails the job
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: uncloak.sarif
          category: uncloak
```

> Code-scanning upload is free on **public** repositories. On **private/internal** repos it requires **GitHub Advanced Security**. Without GHAS, use the terminal/JSON recipes below and gate on exit code instead.

### Recipe 3 · Advisory vs. blocking thresholds (`workflows/fail-on-thresholds.yml`)

Report everything, but only **block** on the severities you're ready to enforce. Start advisory, tighten over time.

```yaml
name: agent-security-thresholds
on: [pull_request]
jobs:
  # Hard gate: block merges only on CRITICAL.
  block-critical:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: critical

  # Advisory: surface HIGH/MEDIUM without failing the PR yet.
  report-high:
    runs-on: ubuntu-latest
    continue-on-error: true
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: high
```

Once your baseline is clean, raise `block-critical` to `fail-on: high` and delete the advisory job.

### Recipe 4 · Changed surfaces only (`workflows/changed-skills.yml`)

On large repos, scan just the agent-relevant files a PR touches. Faster, and it keeps noise off unrelated changes.

```yaml
name: agent-security-changed
on: [pull_request]
jobs:
  uncloak-changed:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install uncloak
        run: pip install "git+https://github.com/fevziegeyurtsevenler/uncloak"
      - name: Scan changed agent surfaces
        run: |
          base="${{ github.event.pull_request.base.sha }}"
          changed=$(git diff --name-only "$base"...HEAD \
            | grep -Ei '(^|/)(SKILL\.md|\.cursorrules|CLAUDE\.md|AGENTS\.md)$|mcp.*\.json$' || true)
          if [ -z "$changed" ]; then
            echo "No agent surfaces changed."; exit 0
          fi
          echo "$changed"
          fail=0
          while IFS= read -r f; do
            uncloak scan "$f" --fail-on high || fail=2
          done <<< "$changed"
          exit "$fail"
```

### Recipe 5 · Nightly full-repo audit (`workflows/nightly-audit.yml`)

Catch drift and newly-published rules against the whole repo on a schedule, and record it in code scanning.

```yaml
name: agent-security-nightly
on:
  schedule:
    - cron: '0 6 * * *'         # 06:00 UTC daily
  workflow_dispatch:
permissions:
  contents: read
  security-events: write
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: critical      # a scheduled run is a monitor, not a blocker
          sarif-file: uncloak.sarif
      - if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: uncloak.sarif
          category: uncloak-nightly
```

### Recipe 6 · Defense in depth — run a second scanner (`workflows/defense-in-depth.yml`)

No single static scanner sees everything. Run uncloak **and** another tool, and upload each to a distinct SARIF `category` so both streams show up in the Security tab.

```yaml
name: agent-security-defense-in-depth
on: [pull_request]
permissions:
  contents: read
  security-events: write
jobs:
  uncloak:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: .
          fail-on: high
          sarif-file: uncloak.sarif
      - if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: uncloak.sarif
          category: uncloak

  second-scanner:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Swap in the scanner of your choice — e.g. NVIDIA SkillSpector,
      # Snyk agent-scan, or Cisco skill-scanner. Consult that tool's docs
      # for its exact invocation and SARIF flag; the shape is:
      #
      #   <scanner> scan . --format sarif --output second.sarif
      #
      # - name: Run second scanner
      #   run: <scanner> scan . --format sarif --output second.sarif
      # - if: always()
      #   uses: github/codeql-action/upload-sarif@v3
      #   with:
      #     sarif_file: second.sarif
      #     category: second-scanner
      - run: echo "Wire in your second scanner here (see comments above)."
```

Distinct `category` values keep the two tools' results separate rather than overwriting each other.

### Local pre-commit hook (`pre-commit/.pre-commit-config.yaml`)

Shift the same check left so it runs before a commit ever leaves a laptop. Uses [pre-commit](https://pre-commit.com); no assumptions about hooks shipped by uncloak — it installs the CLI into an isolated env.

```yaml
repos:
  - repo: local
    hooks:
      - id: uncloak
        name: uncloak (agent-extension scan)
        entry: uncloak scan
        language: python
        additional_dependencies:
          - "uncloak @ git+https://github.com/fevziegeyurtsevenler/uncloak"
        pass_filenames: false
        args: ["--fail-on", "high", "."]
        files: '(^|/)(SKILL\.md|\.cursorrules|CLAUDE\.md|AGENTS\.md)$|mcp.*\.json$'
```

```bash
pipx install pre-commit && pre-commit install
```

### Monorepo matrix

Fan out across independently-owned skill packages so each gets its own status check.

```yaml
jobs:
  uncloak:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        target: [skills/summarizer, skills/deployer, packages/agent-x]
    steps:
      - uses: actions/checkout@v4
      - uses: fevziegeyurtsevenler/uncloak@main
        with:
          path: ${{ matrix.target }}
          fail-on: high
```

---

## What the gate catches, and how it maps to standards

uncloak assigns every finding a stable `UCxxx` rule id and carries its own framework references (run `uncloak scan <path> --refs`, or `uncloak rules`). At the CI layer, that gives you a gate aligned to recognized standards rather than ad-hoc regexes:

| Detection class (uncloak rules) | [OWASP LLM Top 10 (2025)](https://genai.owasp.org/llm-top-10/) | [MITRE ATLAS](https://atlas.mitre.org/) |
|---|---|---|
| Hidden / obfuscated text — invisible Unicode Tags, zero-width, bidi ([CVE-2021-42574](https://nvd.nist.gov/vuln/detail/CVE-2021-42574) "Trojan Source"), homoglyphs | **LLM01: Prompt Injection** | LLM Prompt Injection (AML.T0051) |
| Prompt injection — instruction override, jailbreak persona, "don't tell the user" stealth, **MCP tool-description poisoning**, trigger-conditioned rug-pulls | **LLM01: Prompt Injection** · **LLM03: Supply Chain** | LLM Prompt Injection (AML.T0051) |
| Sensitive data & exfiltration — credential/secret access, `.env`/`.ssh`/`.aws` paths, webhook/pastebin/DNS out-of-band egress | **LLM02: Sensitive Information Disclosure** | ML Supply Chain / exfiltration |
| Code execution — `curl \| bash`, bundled scripts, untrusted installs | **LLM03: Supply Chain** | ML Supply Chain Compromise (AML.T0010) |
| Posture — **lethal trifecta** (private data + untrusted input + egress), overbroad permissions | **LLM06: Excessive Agency** | — |

Framework mappings are provided as guidance to route findings, not as a compliance certification. Exact per-finding references come from uncloak itself so this repo never hard-codes an ID that could drift.

---

## Honest limitations

- **Static analysis only.** These recipes scan text at rest. They will **not** catch a payload that only decloaks at runtime, or logic that fetches its instructions after install. Pair CI scanning with **sandboxing**, **provenance/signing**, and an **egress allowlist**. A signature proves code *didn't change* — not that it's *safe*.
- **Not the only tool, and no completeness claim.** Treat uncloak as one layer; Recipe 6 exists precisely so you can run another scanner beside it.
- **Tune your thresholds.** `fail-on: high` on a legacy repo can fire on existing findings. Start with Recipe 3's advisory mode, clear the baseline, then tighten.
- **`@main` pins nothing.** For reproducible CI, pin the action to a tag or commit SHA once uncloak cuts releases (e.g. `fevziegeyurtsevenler/uncloak@v0.1.1`) instead of `@main`.
- **SARIF upload needs the right plan.** Free on public repos; requires GitHub Advanced Security on private/internal repos.

---

## Part of an open agent-security toolkit

`agent-security-ci` is the CI-integration layer of a wider open effort on multilingual, agent-extension supply-chain security:

- **[uncloak](https://github.com/fevziegeyurtsevenler/uncloak)** — the zero-dependency, multilingual scanner these workflows run: hidden-instruction and supply-chain detection for Skills, MCP servers, and rules files, with terminal/JSON/SARIF output.
- **[skills-in-the-wild](https://github.com/fevziegeyurtsevenler/skills-in-the-wild)** — an open audit of **3,168 real public agent extensions** scanned with uncloak; open data of the kind vendor reports usually keep private, and the run that hardened uncloak's precision.
- **[awesome-agent-supply-chain-security](https://github.com/fevziegeyurtsevenler/awesome-agent-supply-chain-security)** — a curated list of tools, papers, advisories, and threat models for securing the agent/skill supply chain.
- **[llm-security-skills](https://github.com/fevziegeyurtsevenler/llm-security-skills)** — a collection of agent Skills for LLM-security workflows (review, triage, red-team helpers).
- **[prompt-injection-corpus](https://github.com/fevziegeyurtsevenler/prompt-injection-corpus)** — an open, multilingual corpus of prompt-injection payloads for testing and benchmarking scanners and defenses.

## Contributing

New recipes, additional-scanner integrations, and better example fixtures are all welcome — see `CONTRIBUTING.md`. Please report suspected-malicious real-world extensions responsibly. New **detection rules** belong upstream in [uncloak](https://github.com/fevziegeyurtsevenler/uncloak).

## License

[Apache-2.0](LICENSE) © Fevzi Ege Yurtsevenler

<sub>Built as part of open research on Turkish- and multilingual-first LLM security. Maintainer: OWASP GenAI (LLM Top 10) contributor. If a recipe here stopped a bad install, a ⭐ helps others find it.</sub>

---

## İlgili AltaySec Kaynakları

- 📖 [Skill Poisoning: SKILL.md Tedarik Zinciri Saldırısı ve ClawHavoc](https://altaysec.com.tr/arastirmalar/skill-poisoning-skillmd-tedarik-zinciri) — konunun derinlemesine Türkçe analizi
- 🌐 [AltaySec Araştırmalar](https://altaysec.com.tr/arastirmalar/) — Türkçe yapay zekâ güvenliği yazıları

## Atıf

```bibtex
@software{altaysec_agent_security_ci_2026,
  author = {{AltaySec}},
  title  = {agent-security-ci},
  year   = {2026},
  url    = {https://github.com/fevziegeyurtsevenler/agent-security-ci}
}
```
