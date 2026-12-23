<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-light.svg">
    <img src="docs/assets/wordmark-light.svg" alt="MiniMax Code" width="760">
  </picture>
</p>

<h1 align="center">MiniMax Code</h1>
<p align="center">Open-Source Agentic Coding Harness &amp; lokale Laufzeitumgebung &mdash; mit interaktivem Terminal-TUI, Headless CLI, offiziellen TypeScript- und Python-SDKs, ACP-Server und Bunny-Mehrarbeitslinien-Koordinator.</p>
<p align="center">
  <a href="https://code.minimax.io/about"><strong>MCode herunterladen</strong></a> &middot;
  <a href="#schnellstart"><strong>CLI installieren</strong></a> &middot;
  <a href="#technischer-bericht">Technischer Bericht</a> &middot;
  <a href="#kernfunktionen">Kernfunktionen</a> &middot;
  <a href="#sdk--acp">SDKs &amp; ACP</a> &middot;
  <a href="#bunny-koordinator-vorschau">Bunny-Vorschau</a> &middot;
  <a href="docs/README.md">Dokumentation</a> &middot;
  <a href="CONTRIBUTING.md">Mitwirken</a>
</p>
<p align="center"><a href="README.md">English</a> &middot; <a href="README_ZH.md">简体中文</a> &middot; <strong>Deutsch</strong></p>
<p align="center">
  <a href="https://code.minimax.io/about"><img src="docs/assets/download.svg" alt="MiniMax Code herunterladen: macOS, Windows und CLI"></a>
  <a href="https://arxiv.org/abs/2612.13801"><img src="docs/assets/arxiv.svg" alt="arXiv: 2612.13801"></a>
  <img src="docs/assets/source-preview.svg" alt="Quellcode-Vorschau">
  <img src="docs/assets/node.svg" alt="Kompatibilität: Node.js 22.19+, 24.2+, 25 und 26">
  <a href="LICENSE-STATUS.md"><img src="docs/assets/license.svg" alt="Erstlinien-Standardlizenz: MIT"></a>
</p>

**MiniMax Code (`mcode`, v0.8.5)** kombiniert einen interaktiven Terminal-Coding-Agenten mit einer prozessinternen Agentic-Runtime. Sie können sich mit einem MiniMax-Account anmelden oder BYOK (Bring Your Own Key) mit OpenAI-, Anthropic- und nativen Google-Gemini-Protokollen nutzen &mdash; egal ob bei der interaktiven Terminal-Entwicklung, in CI-Pipelines, Node.js- und Python-Diensten oder in ACP-kompatiblen Editoren (Agent Client Protocol). Alles teilt sich dieselbe Sitzungs- und Werkzeuglaufzeit.

| Kernpfeiler | Open-Source-Funktionen im Repository |
| --- | --- |
| **Bunny-Koordinator (Vorschau)** | Ein auf Multi-Task-Parallelarbeit ausgelegter „AI Chief“-Langstrecken-Hauptdialog mit persistentem SQLite-Zustandsbuch, Segmentkomprimierung, Spaces-Arbeitslinien (`/space`), delegierten Aufgaben und einem Artefakt-Browser (`/library`). |
| **PTC &amp; Kontext-Engineering** | Standardmäßig aktiviertes QuickJS-WebAssembly-Sandbox-Tooling (`run_code`) mit sitzungsweitem `store` / `load` und Skripterweiterungen, gepaart mit cache-freundlicher automatischer Komprimierung unter Beibehaltung nutzbarer Befehle und Fehlpfade. |
| **Einheitliche Multi-Plattform-Laufzeit** | Interaktives Terminal-TUI (`mcode`), Headless-Ausführung &amp; Code-Reviews (`mcode exec` / `exec review`), offizielle [TypeScript](packages/code-sdk/README.md)- und [Python](packages/code-sdk-python/README.md)-SDKs sowie der [ACP](packages/code-acp/README.md)-Editor-Server. |
| **Offenes Modellökosystem, MCP &amp; Sandbox** | MiniMax-Account oder 4-Protokoll-BYOK, multimodale Budgets, Remote-MCP-OAuth + `tool_search`, Plugin V1 + Hooks, headless Chrome (`run_script`) und native OS-Sandbox. |

<p align="center"><a href="https://arxiv.org/abs/2612.13801">Technischer Bericht auf arXiv lesen &rarr;</a> &middot; <a href="docs/MiniMax_Code_Technical_Report.pdf">PDF (EN) &rarr;</a> &middot; <a href="docs/architecture.md">Laufzeitarchitektur &rarr;</a> &middot; <a href="packages/tui/CHANGELOG.md">Changelog &rarr;</a> &middot; <a href="docs/demo.md">Demos &rarr;</a></p>

## Technischer Bericht

**MiniMax Code: Harness Engineering for Agent Efficiency** &mdash; [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) &middot; [PDF (EN)](docs/MiniMax_Code_Technical_Report.pdf) &middot; [PDF (ZH)](docs/MiniMax_Code_Technical_Report_ZH.pdf)

Agent Harnesses werden oft als einfache dünne Wrapper betrachtet; bei einer Evaluierung von 8 führenden Coding Harnesses über 230 Aufgaben mit demselben M4-Checkpoint zeigte sich jedoch, dass bei ähnlicher Leistung der Token-Verbrauch um fast das Dreifache variiert. Wenn ein Agent Rechenleistung auf Kosten des menschlichen Aufwands spart, wird die Rechnung lediglich auf die menschliche Aufmerksamkeit verlagert. Daher definieren wir die Gesamtsystemeffizienz unter Nicht-Inferioritäts-Qualitätsleitplanken als „angenommene Arbeitsleistung pro knapper Ressource“ und modellieren drei menschzentrierte Ebenen: **Token-Effizienz** (Eliminierung quadratischer Kontextwiederholung), **Aufmerksamkeitseffizienz** (Befreiung von manuellem Multi-Window-Monitoring durch asymmetrische Modellkoordination) und **Hebelwirkung** (Verstetigung bewährter Workflows in wiederverwendbaren Skills, Plugins und Mini-Apps). MiniMax Code liegt an der Pareto-Front &mdash; mit **57 % weniger Token** bei gleicher Qualität wie Claude Code &mdash; und ist unter der MIT-Lizenz Open Source.

![MiniMax Code Gesamtsystemeffizienz](docs/assets/technical-report-overview.png)

## Kernfunktionen

### Agentic Harness &amp; Programmatic Tool Orchestration (PTC)

- **QuickJS-Sandbox-Tooling (`run_code`) standardmäßig aktiv**: Statt einzelner Tool-Roundtrips führt der Agent JavaScript-Programme in einer sicheren QuickJS-Sandbox aus, kombiniert `read`, `grep`, `glob`, `web_fetch` in einem Durchlauf, filtert große Ausgaben vor und gibt kompakte Ergebnisse zurück. Unterstützt sitzungsweites `store` / `load` und wiederverwendbare Skripte (`beta.ptcScripts`). Abschaltbar mit `--no-ptc`.
- **Cache-freundliches Kontext-Engineering**: Automatische Komprimierung basierend auf Token-Budgets mit Unterstützung für Prompt-Caching-Präfixe, wodurch lange Dialoge zusammengefasst und gleichzeitig nützliche Befehle erhalten bleiben. Steuerung über `/context`, `/compact`, `/fork`, `/rewind`.
- **Resiliente Langstreckenturns**: Einheitliche Wiederholungsbudgets honorieren `Retry-After`- und Rate-Limit-Header, stellen unterbrochene Streams wieder her und erkennen Wiederholungsschleifen.

### Multi-Agenten-Ausführung, Side-Questions &amp; Bunny-Koordinator

- **Subagenten &amp; 24-Stunden-Hintergrundarbeit**: Delegieren Sie Aufgaben an integrierte (`explore`, `worker`, `verifier`), benutzerdefinierte oder Plugin-definierte Subagenten. Führen Sie Hintergrundprozesse bis zu 24 Stunden (`86400000` ms) aus (`/tasks`).
- **Parallele Side-Questions (`/btw`)**: Stellen Sie Rückfragen zum letzten Committ-Boundary während ein langer Turn läuft &mdash; im TUI (`/btw`) und in ACP-Editoren (`mcode/session/btw`) ohne die Hauptkonversation zu unterbrechen.
- **Plan, Review &amp; Autonomous Goal Mode**: Nutzen Sie den Plan-Modus (`Shift+Tab` / `/plan`), prüfen Sie Diffs mit `/review` oder `mcode exec review`, setzen Sie Token-Budgets mit `/goal` und nutzen Sie ein optionales zweites Modell für Architekturentscheidungen (`/advisor`).
- **Bunny-Koordinator (Vorschau)**: Open-Source-AI-Chief-Laufzeit (`packages/local-runtime-v2/src/service/bunny`) mit persistentem SQLite-Zustand, Spaces-Arbeitslinien (`/space`), delegierten Assignments und Artefakt-Browser (`/library`).

### Offenes Modellökosystem, multimodale Eingaben &amp; Extensibility

- **MiniMax-Account oder 4-Protokoll-BYOK**: Anmeldung per MiniMax-Account oder Einbindung von OpenAI-, Anthropic- und Google-Gemini-konformen Endpunkten mit Multi-Key-Rotation (`options.apiKeys`).
- **Multimodale Medienbudgets**: Verarbeitung von Bildern, PDFs, Audio und Video mit automatischer HTTP-413-Wiederherstellung.
- **Remote-MCP-OAuth &amp; progressive Werkzeugfreigabe**: Autorisierung von OAuth-MCP-Servern via `/mcp` oder `mcode mcp login <name>`. Bei über 64 MCP-Tools werden Schemas bedarfsgesteuert per `tool_search` geladen.
- **Plugin V1, Hooks &amp; OS-Sandboxing**: Offizielle Marktplatz- und lokale Plugins ([Plugin V1 Spezifikation](docs/plugins/package-format-v1.md)), synchrone [Hooks](docs/hooks.md), Headless Chrome Automation (`run_script`) und native OS-Sandboxes.

## Programmatische Schnittstellen: CLI, SDKs und ACP

| Schnittstelle | Einstiegspunkt | Bestens geeignet für |
| --- | --- | --- |
| **Interaktives TUI** | `mcode [prompt]` | Tägliche Terminal-Entwicklung, Plan-/Diff-Reviews, interaktive Berechtigungen und `/btw`. |
| **Headless CLI** | `mcode exec [prompt]` | CI-Pipelines, Shell-Automatisierung, strukturierte `--output-schema`-Läufe. |
| **Headless Diff Review** | `mcode exec review` | Automatisierte Code-Reviews von Git-Änderungen. |
| **TypeScript SDK** | [@minimax-ai/code-sdk](packages/code-sdk/README.md) | Einbettung in Node.js-Dienste oder CI-Bots ohne Runtime-Abhängigkeiten. |
| **Python SDK** | [minimax-code-sdk](packages/code-sdk-python/README.md) | Asynchrone (`MCode`) oder synchrone (`SyncMCode`) Python 3.10+ Workflows. |
| **ACP Server** | `mcode acp` / [@minimax-ai/code-acp](packages/code-acp/README.md) | Verbindung von Editoren und Clients, die das Agent Client Protocol unterstützen. |

## Schnellstart

### 1. MCode installieren

**macOS / Linux / WSL**
```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irms https://filecdn.minimax.chat/public/install.ps1 | iex
```

**npm** (Node.js 22.19+, 24.2+, 25 oder 26):
```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

Überprüfen Sie die Installation:
```bash
mcode --version
mcode --help
```

### 2. Anmelden oder API-Key hinterlegen

Für China: `mcode login`  
Für Global: `mcode login --region global`

### 3. Im Projekt arbeiten

```bash
mcode "Find a failing test, fix the implementation, and run relevant tests."
```

## Dokumentation und Mitwirken

- **Anleitungen**: [Installation und Updates](docs/installation.md) &middot; [Beispiele](docs/examples.md) &middot; [TUI Changelog](packages/tui/CHANGELOG.md)
- **Erweiterbarkeit**: [Plugin erstellen](docs/plugins/README.md) &middot; [Plugin V1 Format](docs/plugins/package-format-v1.md)
- **SDKs &amp; ACP**: [TypeScript SDK](packages/code-sdk/README.md) &middot; [Python SDK](packages/code-sdk-python/README.md) &middot; [ACP Launcher](packages/code-acp/README.md)
- **Projekt**: [Technischer Bericht](https://arxiv.org/abs/2612.13801) &middot; [Dokumentationsindex](docs/README.md) &middot; [Architektur](docs/architecture.md) &middot; [Mitwirkenden-Leitfaden](CONTRIBUTING.md) &middot; [Sicherheitsrichtlinie](SECURITY.md)

Englisch ist die primäre Dokumentationssprache. Die [deutsche README](README_DE.md) ergänzt diese Seite.

## Lizenz

Erstinfolgender Code ist unter [MIT](LICENSE) lizenziert. Siehe [Third-Party-Hinweise](THIRD_PARTY_NOTICES.md) und [Lizenzstatus](LICENSE-STATUS.md).
