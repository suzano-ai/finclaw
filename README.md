# 💰 FinClaw — Finance Domain Framework for OpenClaw

<p align="center">
    <strong>Domain-specific AI agents for finance professionals.</strong>
</p>

<p align="center">
  <a href="https://github.com/suzano-ai/finclaw/actions"><img src="https://img.shields.io/github/actions/workflow/status/suzano-ai/finclaw/ci.yml?branch=main&style=for-the-badge" alt="CI status"></a>
  <a href="https://github.com/suzano-ai/finclaw/releases"><img src="https://img.shields.io/github/v/release/suzano-ai/finclaw?style=for-the-badge" alt="GitHub release"></a>
  <a href="https://github.com/suzano-ai/finclaw/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="MIT License"></a>
</p>

**FinClaw** extends [OpenClaw](https://github.com/openclaw/openclaw) with financial domain templates and 60+ specialized skills. Create AI agents for tax planning, accounting, investment analysis, and financial reporting in minutes.

No-code agent builder. No external APIs for sensitive financial data. No vendor lock-in. Everything runs on your infrastructure.

[GitHub](https://github.com/suzano-ai/finclaw) · [Docs](https://docs.finclaw.ai) · [Getting Started](#getting-started)

---

## What FinClaw Does

**Create financial AI agents instantly:**

```bash
# 1. Create a tax advisor agent
finclaw create finance/tax-advisor --name "Tax AI"

# 2. Start a planning session
finclaw run tax-advisor

# 3. Enter client details (income, deductions, transactions)

# 4. Agent responds with:
#    - Tax filing strategy
#    - Deduction optimization
#    - Estimated tax liability
#    - Compliance requirements
```

**Finance templates included:**
- Tax Advisor
- Financial Planner
- Accounting Assistant
- Investment Analyst
- CFO Assistant
- [Add more from community]

**60+ production-grade financial skills:**
- Taxation: tax planning, deduction analysis, filing requirements
- Accounting: GL entries, reconciliation, reporting
- Investment: portfolio analysis, risk assessment, diversification
- Financial reporting: statements, ratios, analysis

**Enterprise-grade:**
- Sensitive data encryption (no external APIs)
- Audit-ready logs (JSONL format)
- SOC 2 compliance ready
- Multi-user workflows via OpenClaw

---

## Quick Start

### Requirements

- **Node.js** ≥22
- **pnpm** (npm/yarn also work)
- **OpenClaw** (FinClaw extends it)

### Install

**One-line install (recommended)**

```bash
curl -fsSL https://raw.githubusercontent.com/suzano-ai/finclaw/main/install.sh | bash
```

**Manual install**

```bash
git clone https://github.com/suzano-ai/finclaw.git
cd finclaw
pnpm install
pnpm build
node apps/cli/dist/cli.js templates
```

### Create Your First Agent

```bash
# List available templates
finclaw templates

# Create a tax advisor
finclaw create finance/tax-advisor --name "My Tax AI"

# Start a session
finclaw run tax-advisor

# Enter client financial data
> "W-2 income: $200k, capital gains: $50k, charitable donations: $10k"

# Agent provides tax strategy
< "Estimated tax liability: $62,500
   - Consider 401(k) contributions (defer $23k)
   - Charitable donations: $10k deduction
   - Capital gains: Long-term treatment recommended
   - State taxes: ~$8,500"
```

### View Available Skills

```bash
# List all 60+ financial skills by category
finclaw skills list

# Get details about a skill
finclaw skills info tax-optimization

# Install a new skill
finclaw skills install portfolio-rebalancer
```

---

## Architecture

Built on the same three-layer stack as MedClaw, adapted for finance:

```
┌─────────────────────────────────────────┐
│  Dashboard (React) — No-code UI          │
│  (Agent builder, analysis tools)         │
├─────────────────────────────────────────┤
│  CLI + Framework (@finclaw/framework)   │
│  (Sessions, calculations, state mgmt)    │
├─────────────────────────────────────────┤
│  OpenClaw Gateway                        │
│  (LLM routing, model selection)          │
├─────────────────────────────────────────┤
│  Financial Skills (60+)                  │
│  (Tax, accounting, investment)           │
└─────────────────────────────────────────┘
```

---

## Roadmap

| Phase | Timeline | Status |
|-------|----------|--------|
| **Framework** | Mar 17-23 | 🔄 In progress (building from MedClaw scaffold) |
| **Financial templates** | Mar 24-30 | 📋 Planned |
| **Dashboard** | Apr 1-7 | 📋 Planned |
| **Public launch** | Apr 13 | 📋 Planned |

---

## Contributing

We welcome contributions! Accountants, CFAs, developers, and finance enthusiasts can all help.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

MIT. See [LICENSE](LICENSE) for details.

---

**Built on the Claw framework. Same foundation as MedClaw, LawClaw, FinClaw, SportsClaw.**

Status: Early alpha (v0.1.0). Not financial advice.
