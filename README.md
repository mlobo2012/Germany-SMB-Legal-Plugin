# Germany SMB Legal Plugin for Claude Code

[![License](https://img.shields.io/badge/License-Apache%202.0%20%2B%20Commons%20Clause-blue.svg)](LICENSE)
[![Claude Code Compatible](https://img.shields.io/badge/Claude%20Code-Compatible-blueviolet)](https://claude.ai)

A comprehensive AI-powered German legal assistant for small and medium-sized businesses (KMU), built as a plugin for [Claude Code](https://claude.ai). Covers all major practice areas of German federal law (Bundesrecht) with key state-level (Landesrecht) variations. Features 16+ interactive calculators and compliance checkers for employment law, tax, data protection, contract review, and more.

> **Haftungsausschluss / Disclaimer:** Dieses Tool stellt keine Rechtsberatung im Sinne des § 2 Abs. 1 RDG dar. Bitte konsultieren Sie einen zugelassenen Rechtsanwalt. This plugin assists with German legal workflows but does not constitute legal advice. Always verify conclusions with qualified legal professionals (Rechtsanwalt/Rechtsanwaltin).

---

## Built by AI Heroes

This plugin was created by **[AI Heroes](https://www.ai-heroes.co)** — building intelligent tools for the modern enterprise.

---

## 12 Practice Areas (Rechtsgebiete)

| # | Practice Area | German Term | Key Laws |
|---|---------------|-------------|----------|
| 1 | Contract Law | Vertragsrecht / Schuldrecht | BGB Books 1-2, AGB-Recht |
| 2 | Employment Law | Arbeitsrecht | KSchG, BetrVG, TzBfG, MiLoG, AGG |
| 3 | Data Protection | Datenschutzrecht | DSGVO, BDSG 2018, TTDSG |
| 4 | Company Law | Gesellschaftsrecht | GmbHG, AktG, HGB, GwG |
| 5 | Intellectual Property | Geistiges Eigentum | UrhG, MarkenG, PatG, UWG |
| 6 | Property Law | Immobilienrecht | BGB, GBO, GrEStG, MietR |
| 7 | Financial Services | Finanzrecht | KWG, WpHG, ZAG, KAGB, MiCAR |
| 8 | Competition Law | Wettbewerbsrecht | GWB, UWG |
| 9 | Consumer Law | Verbraucherrecht | BGB, ProdHaftG, PAngV, VSBG |
| 10 | Civil Procedure | ZPO / Prozessrecht | ZPO, GVG, GKG, RVG |
| 11 | Tax Law | Steuerrecht | EStG, KStG, GewStG, UStG, AO |
| 12 | Regulatory Bodies | Behoerdenfinder | BaFin, BKartA, BfDI, DPMA |

## 16+ Interactive Calculators & Checkers

| # | Calculator / Checker | Command / Skill |
|---|---------------------|-----------------|
| 1 | AGB-Klauselpruefer (standard terms clause checker) | `/check-agb` |
| 2 | Verjährungsrechner (limitation period calculator) | `/check-fristen` |
| 3 | Streitwert to GKG/RVG Fee Calculator (court & attorney fees) | `/calculate-fees` |
| 4 | Mindestlohnrechner (minimum wage calculator) | Employment Law skill |
| 5 | Kuendigungsfristrechner (notice period calculator) | `/check-kuendigung` |
| 6 | KSchG-Pruefer (dismissal protection checker) | `/check-kuendigung` |
| 7 | Kurzarbeitergeld-Rechner (short-time work benefit calculator) | Employment Law skill |
| 8 | Betriebsrat-Zustaendigkeitspruefer (works council jurisdiction checker) | Employment Law skill |
| 9 | Sozialauswahl-Rechner (social selection calculator) | Employment Law skill |
| 10 | DSGVO-Compliance-Checker (GDPR compliance checker) | `/check-dsgvo` |
| 11 | Gewerbesteuerrechner (trade tax calculator) | `/calculate-tax` |
| 12 | Grunderwerbsteuer-Rechner (real estate transfer tax calculator) | `/calculate-tax` |
| 13 | Grundsteuerwertberechnung 2025 (property tax value 2025) | Property Law skill |
| 14 | ELSTER-Fristenkalender (tax deadline calendar) | Tax Law skill |
| 15 | Transparenzregister-Pflicht-Checker (transparency register checker) | Company Law skill |
| 16 | Insolvenzantragsfrist-Tracker (insolvency filing deadline tracker) | Company Law skill |
| 17 | beA/ERV-Pflicht-Checker (electronic legal filing checker) | Civil Procedure skill |

## 7 Interactive Commands (Slash Commands)

| Command | Description |
|---------|-------------|
| `/review-vertrag` | Review a contract against German law (BGB, HGB) |
| `/check-agb` | Analyze AGB clauses against §§305-310 BGB |
| `/calculate-fees` | Calculate court (GKG) and attorney (RVG) fees from Streitwert |
| `/check-kuendigung` | Check dismissal protection under KSchG and related laws |
| `/check-dsgvo` | Run a DSGVO/BDSG compliance check |
| `/calculate-tax` | Calculate GewSt, GrESt, ESt, KSt, and more |
| `/check-fristen` | Track deadlines and limitation periods |

## Installation

### Option 1: Claude Code Plugin (recommended)

```bash
claude plugins add germany-legal-plugin
```

### Option 2: Drag and Drop

Download this repository and drag the `germany-legal-plugin` folder into your Claude Code workspace.

### Option 3: Git Clone

```bash
git clone https://github.com/ai-heroes/germany-legal-plugin.git
cd germany-legal-plugin
claude plugins add .
```

## Quick Start

1. **Install the plugin** using one of the methods above.
2. **Connect your tools** (optional): Configure MCP servers in `.mcp.json` for Slack, Box, MS365, DATEV, etc. See [CONNECTORS.md](CONNECTORS.md).
3. **Run a command**: Try `/review-vertrag` to review a contract, or `/calculate-tax` for a tax calculation.

## File Structure

```
germany-legal-plugin/
├── .claude-plugin/plugin.json
├── .mcp.json
├── README.md
├── CONNECTORS.md
├── LICENSE
├── commands/
│   ├── review-vertrag.md
│   ├── check-agb.md
│   ├── calculate-fees.md
│   ├── check-kuendigung.md
│   ├── check-dsgvo.md
│   ├── calculate-tax.md
│   └── check-fristen.md
└── skills/
    ├── contract-law/SKILL.md
    ├── employment-law/SKILL.md
    ├── data-protection/SKILL.md
    ├── company-law/SKILL.md
    ├── intellectual-property/SKILL.md
    ├── property-law/SKILL.md
    ├── financial-services/SKILL.md
    ├── competition-law/SKILL.md
    ├── consumer-law/SKILL.md
    ├── civil-procedure/SKILL.md
    ├── tax-law/SKILL.md
    └── regulatory-bodies/SKILL.md
```

## MCP Integration

The plugin connects to your tools through MCP (Model Context Protocol) servers:

| Category | Examples | Purpose |
|----------|----------|---------|
| Chat | Slack, Teams | Team requests, notifications |
| Cloud storage | Box, Egnyte | Document storage, templates |
| Office suite | Microsoft 365 | Email, calendar, documents |
| Project tracker | Atlassian (Jira/Confluence) | Matter tracking, tasks |
| DMS | DATEV DMS, d.velop, ELO | German document management |
| E-signature | DocuSign | Contract signing |

See [CONNECTORS.md](CONNECTORS.md) for the full list of supported integrations.

## Legal Accuracy

- All statutory references cite the official Gesetz by name and paragraph (§, Abs., Nr.)
- All monetary thresholds and tax rates reflect **Rechtsstand: Maerz 2025**
- German legal terminology is used throughout, with English translations in brackets
- Every skill includes the mandatory **RDG disclaimer** (Rechtsdienstleistungsgesetz)
- State-level (Landesrecht) variations are flagged with a Foederalismus warning
- Links to [gesetze-im-internet.de](https://www.gesetze-im-internet.de/) for primary sources

## Contributing

Contributions are welcome. Please ensure all legal content is accurate and up-to-date with current German law (Bundesrecht).

## Das Beste aus diesem Plugin herausholen?

Wenn Sie Hilfe bei der Einrichtung benötigen, das Plugin an die Arbeitsabläufe Ihrer Kanzlei anpassen möchten oder einfach besprechen möchten, was möglich ist — [kontaktieren Sie AI Heroes](https://www.ai-heroes.co/contact). Wir entwickeln diese Tools, um so viel Mehrwert wie möglich zu schaffen, und Ihr Feedback treibt das an.

## License

[Apache 2.0 + Commons Clause](LICENSE) — free for private and internal business use. Commercial resale is not permitted.

---

**Built by [AI Heroes](https://www.ai-heroes.co)** | Apache 2.0 + Commons Clause | Claude Code Compatible
