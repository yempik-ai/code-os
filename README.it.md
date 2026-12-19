<div align="center">

<img src="docs/banner.png" alt="code-os, il sistema operativo multi-provider per agenti di coding" width="100%" />

<sub><a href="README.md">English</a> · <b>Italiano</b></sub>

# `code-os`

**Abbiamo lanciato 253 child thread in 14 giorni. Il collo di bottiglia era staging.**

I nostri agenti facevano merge ogni circa sette minuti. Staging impiegava sette-dieci minuti a fare deploy. Abbiamo cancellato cinque deploy in 31 minuti.

Ora gli agenti lavorano in parallelo. Una sola persona o un solo agente gestisce il rilascio.

<br>

![Built by yempik.](https://img.shields.io/badge/built%20by-yempik.-E35B2D?style=for-the-badge)
![T3 Code | Claude | Codex | Gemini](https://img.shields.io/badge/T3%20Code%20%7C%20Claude%20%7C%20Codex%20%7C%20Gemini-111827?style=for-the-badge)
![Release](https://img.shields.io/badge/v3.0.0-Dicembre%202026-2D6CDF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-6B7280?style=for-the-badge)

<sub><b>In produzione, non in slide.</b> · by <a href="https://yempik.com"><b>yempik.</b></a> · curato da <a href="https://www.linkedin.com/in/simone-bova/"><b>Simone Bova</b></a></sub>

</div>

---

Questa repository raccoglie le regole rimaste in piedi dopo sei mesi di lavoro quotidiano con Claude Code, OpenAI Codex e Antigravity (Gemini) dentro [T3 Code](https://github.com/pingdotgg/t3code). Documenta cosa abbiamo rimosso, cosa si è rotto in produzione e quali regole abbiamo spostato nel codice per poterle cancellare dai prompt.

Le sessioni e i log originali sono in [`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send): **51 prompt in otto sessioni (36 testuali, 15 con modifiche visibili)** e **253 child thread distinti** su una sola macchina coordinatrice in 14 giorni.

---

## La riga migliore in `AGENTS.md` è quella che puoi cancellare

Se un reviewer trova due volte lo stesso stato invalido, cambia il tipo. Se un agente continua a violare un confine di modulo, aggiungi una regola di lint. Se un rilascio deve coincidere con il commit verificato, vincola il merge allo SHA. Appena esiste il controllo meccanico, cancella la frase dal file Markdown.

Questo principio adatta la **Trust Pyramid** di Lauren Tan (`@poteto`) ([talk](https://www.youtube.com/watch?v=O_zcc6Xl12g) · [`pstack`](https://github.com/cursor/plugins/tree/main/pstack)): architettura e analisi statica reggono gli invarianti, verifica runtime e controlli formali stanno sopra, la prosa resta il più corta possibile.

Altre quattro regole hanno retto sul campo:

1. **Spegni la memoria automatica integrata ovunque.** Le memorie nascoste per singola macchina invecchiano in silenzio e creano verità divergenti tra harness diversi. Disattiva sia Claude Code (`autoMemoryEnabled: false`) sia Codex (`memories = false`). I file versionati in `docs/` (`docs/README.md`, `docs/internals/00-glossary.md`, `docs/operations/`, `docs/archive/`, ispirati a [T3 Code](https://github.com/pingdotgg/t3code)) governano il codice; il vault Obsidian custodisce le decisioni trasversali.
2. **Una sola policy globale generata per ogni harness.** Modifica un unico `GLOBAL.md` più tre piccoli adapter e lancia `sync.sh` per generare `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` e `~/.gemini/GEMINI.md`, con `--check` per verificare zero drift tra macchine. Collega i nostri nove adattamenti locali di [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack) di Theo Browne (MIT) sia in `~/.claude/skills/` sia in `~/.agents/skills/`.
3. **Usa un control plane reale al posto della colla in shell.** [T3 Code](https://github.com/pingdotgg/t3code) gestisce Claude Code, Codex e Antigravity fianco a fianco con delega cross-provider nativa, git worktree isolati, anteprima browser condivisa, simulatori mobili e macchine collegate via Tailscale. Il runbook CLI (`codex exec`, `claude -p`) resta solo per chi lavora da terminale, fuori da T3 Code.
4. **Lavora in parallelo. Affida il rilascio a un solo agente.** Dimostra un primo percorso reale end-to-end prima del fan-out. Mantieni un unico release owner per ambiente condiviso. Limita ogni review cross-family a uno SHA fisso e a un solo recheck sul delta. Traccia per ID worktree, port forward e dev server temporanei per non lasciare nove dev server orfani accesi in cartelle eliminate giorni prima.

---

## Cosa abbiamo rimosso e perché

| Strumento rimosso | Perché l'abbiamo tolto | Cosa lo sostituisce |
|---|---|---|
| **Auto-memory integrata** (Claude + Codex) | Invecchia in silenzio e crea verità divergenti tra macchine e harness. | Disabilitata nelle impostazioni; `docs/` versionati nelle repo più vault Obsidian. |
| **Wrapper Opus sottile su `codex exec`** | Esisteva solo perché gli script mono-vendor non supportavano figli cross-provider. | Delega nativa in [T3 Code](https://github.com/pingdotgg/t3code) (`codex exec` solo da terminale, fuori da T3 Code). |
| **GitNexus** | Costo di indice e hook superiore al beneficio con tipi strict e LSP attivi. | Language server nativi (`typescript-lsp`), TypeScript strict e `git grep`. |
| **Context7 MCP** | Tassa fissa di contesto a ogni turno con segnale altalenante. | Verifica diretta su changelog ufficiali, lockfile e `npm view`. |
| **Plugin `superpowers` / `feature-dev`** | Cerimonia rigida che rallenta i modelli frontier sul lavoro quotidiano. | Cerimonia a livelli in `GLOBAL.md` e spec semplici solo sul lavoro multi-giorno. |
| **`claude-mem` / `remember` / `codex@openai-codex`** | Hook sovrapposti, cache stantie e wrapper ridondanti. | Una repo `agent-policy` sincronizzata, `rtk` sugli output rumorosi e nove skill mirate. |

---

## Sette moduli autonomi

> Ogni cartella in [`modules/`](modules/) funziona da sola. Adotta il modulo che risolve il problema che hai davanti.

| Modulo | Cartella | Cosa include |
|:--|:--|:--|
| **Global policy e workflow** | [`modules/global-policy/`](modules/global-policy/index.md) | **Parti da qui.** Il nostro adattamento della Trust Pyramid, spegnimento auto-memory, `GLOBAL.md` renderizzato su Claude Code / Codex / Gemini con `sync.sh`, layout `docs/` stile T3 Code e guida ai nostri nove adattamenti locali di `tstack` (`file-pr`, `full-stop`, `full-send`, `council`, `sol-loop`, `leaving-pr-comments`, `catch-up`, `modernize`, `takeover`). |
| **Orchestrazione multi-modello e flotta** | [`modules/multi-model-orchestration/`](modules/multi-model-orchestration/index.md) | Control plane [T3 Code](https://github.com/pingdotgg/t3code), routing modelli Dicembre 2026 (GPT-6.3 Astra, Gemini 4 Neon, Opus 5.5, Fable 5.2, GPT-6.2 Sol), handoff con benchmark per tagliare il diff, regole di rilascio, review cross-family limitate e fallback `codex exec` / `claude -p` da terminale. |
| **Agentic repo harness** | [`modules/agentic-harness/`](modules/agentic-harness/index.md) | Drop-in agnostico dallo stack per repository git multi-sessione: parità `AGENTS.md` + `CLAUDE.md`, `docs/` per dominio, cinque hook shell verificati e survival kit su file. |
| **Second brain (vault Obsidian)** | [`modules/second-brain/`](modules/second-brain/index.md) | Vault Obsidian dual-harness per Claude Code e Codex: `raw/` immutabile protetto da `.githooks/pre-commit`, hook identici in `.claude/` e `.codex/`, briefing di avvio limitato a 120 righe e igiene rigorosa dei segreti. |
| **Skill, plugin e security audit** | [`modules/skills-guide/`](modules/skills-guide/useful-skills.md) | Costo in token delle skill (`/doctor`, `/skill-doctor`), Retirement Ledger completo, strumenti confermati (`tstack`, `pstack`, `rtk`, QA browser/preview, LSP) e procedura di audit anti prompt-injection. |
| **Tech references e pattern** | [`modules/tech-references/`](modules/tech-references/index.md) | Stack di riferimento Dicembre 2026 per web app AI in TypeScript, compendio citato di tool orchestration, pattern e anti-pattern di produzione e workflow a brief. |
| **AI tools e persone** | [`modules/ai-tools/`](modules/ai-tools/useful-ai-tools.md) · [`modules/personas/`](modules/personas/people-to-follow.md) | Strumenti che ripagano il loro costo (T3 Code, RTK e strumenti creativi/ops) e i praticanti da seguire (Theo Browne, Lauren Tan / `@poteto`, Andrej Karpathy, Thariq Shihipar, Sean Goedecke). |

---

## Repository gemello sul campo: `full-send`

Per le sessioni, le configurazioni pronte e gli script dietro `code-os` v3 guarda **[`sim0wastaken/full-send`](https://github.com/sim0wastaken/full-send)**: **51 prompt in otto sessioni (36 testuali, 15 con modifiche visibili)** dal bridge Garmin ai cinque deploy di staging cancellati in 31 minuti, fino a una ricerca sintetica portata da 30.016 ms a 11 ms con risultati identici su 7.802 confronti accoppiati e verifica CI mediana ridotta da 543 s a 173 s, con starter T3 Code, generatore di vault vuoto e script di retrospettiva locale.

---

## Installazione

**Come plugin di Claude Code** (skill `code-os-core` a scoperta automatica più sette slash command):

```bash
/plugin marketplace add yempik-ai/code-os
/plugin install code-os@code-os
```

**Come kit completo**, clona la repository e segui [`GETTING_STARTED.md`](GETTING_STARTED.md) per ogni percorso guidato o manuale.

---

## Il progetto gemello per i team business

`code-os` fa coppia con [`cowork-os`](https://github.com/yempik-ai/cowork-os) sotto **yempik.**

| | [`cowork-os`](https://github.com/yempik-ai/cowork-os) · [Raffaele Zarrelli](https://raffaelezarrelli.com) | **`code-os`** · [Simone Bova](https://www.linkedin.com/in/simone-bova/) |
|:--|:--|:--|
| **Superficie** | Claude **Cowork** | **T3 Code**, **Claude Code**, **Codex**, **Gemini** |
| **Per chi** | Team business e operations | Ingegneri che portano software in produzione |
| **Risultato** | Un workspace aziendale che conserva le decisioni operative | Un sistema operativo multi-provider con guardrail deterministici, review limitate e prove ancorate al commit |

---

<div align="center">
<sub>Built by <a href="https://yempik.com"><b>yempik.</b></a> · <i>In produzione, non in slide.</i> · Parti da <a href="GETTING_STARTED.md"><code>GETTING_STARTED.md</code></a></sub>
</div>
