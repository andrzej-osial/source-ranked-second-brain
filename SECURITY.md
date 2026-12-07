# Security Policy

*Polska wersja poniżej.*

## Reporting a vulnerability

Please report security issues **privately** via GitHub:
**Security → Report a vulnerability** on this repository
(private vulnerability reporting). Do not open a public issue for
weaknesses that could be used against people who already run this template.

I will acknowledge the report within 7 days and credit you in the release
notes unless you prefer otherwise.

## Scope

This is a template for a Claude Code–driven knowledge base. In scope:

- prompt injection through source documents (`raw/`) — e.g. text in a PDF that
  makes the agent raise a source's rank or write false claims,
- ways the agent can bypass the human review steps (`/ingest` acceptance,
  `/diff-review`, `.githooks/pre-commit`, `.claude/settings.json`),
- template defaults that leak private data (`.gitignore`, documentation).

Out of scope: vulnerabilities in Claude Code, Obsidian or git themselves —
report those to their maintainers.

## Threat model in short

`CLAUDE.md` rules are **instructions to a model**, not enforcement. Hard limits are:

| Protection | Mechanism |
|---|---|
| `raw/` is read-only for the agent's file tools | `.claude/settings.json` (deny) |
| existing files in `raw/` cannot be changed or deleted in a commit | `.githooks/pre-commit` |
| class B changes (budget, `FINAL`, `superseded`, `disputed`) cannot be committed directly to `main` | `.githooks/pre-commit` |
| a source's rank cannot exceed its `raw/` folder limit; nothing is written before human acceptance | `CLAUDE.md` (instruction) + human review in `/ingest` and `/diff-review` |

Enable the hook once per clone: `git config core.hooksPath .githooks`.

---

# Polityka bezpieczeństwa

## Zgłaszanie podatności

Problemy bezpieczeństwa zgłaszaj **prywatnie**: w tym repozytorium
**Security → Report a vulnerability**. Nie zakładaj publicznego issue dla słabości,
które można wykorzystać przeciw osobom już używającym szablonu.

Potwierdzę zgłoszenie w ciągu 7 dni i wymienię Cię w opisie wydania,
chyba że wolisz pozostać anonimowy/a.

## Zakres

W zakresie: wstrzykiwanie poleceń przez dokumenty źródłowe (`raw/`), obejście
kroków przeglądu przez człowieka, domyślne ustawienia szablonu ujawniające dane
prywatne. Poza zakresem: podatności samego Claude Code, Obsidiana lub gita.

Reguły w `CLAUDE.md` to instrukcje dla modelu, nie zabezpieczenie. Twarde granice
opisuje tabela wyżej. Hook włączasz raz na klon: `git config core.hooksPath .githooks`.
