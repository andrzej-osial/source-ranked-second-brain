# Architektura

## Warstwy

| Warstwa | Gdzie | Kto pisze | Zasada |
|---|---|---|---|
| Źródła | `raw/` | człowiek | tylko odczyt dla agenta |
| Rejestr źródeł | `raw/RAW_INDEX.md` | agent, po akceptacji rangi | każdy plik ma ID, rangę, rewizję, ważność, status |
| Streszczenia | `15_Knowledge_Base/` | agent, po akceptacji | 1 plik raw → 1 plik KB, ta sama nazwa |
| Twierdzenia | sekcja `## Twierdzenia` w plikach wiki | agent, po akceptacji listy | atomowe, z ID, źródłem i rangą |
| Wiki | `03_`…`13_` | agent | routing wg rodzaju wiedzy |
| Artefakty | `00_Dashboard/`, `14_AI_Analizy/`, `17_Raporty/` | agent | ranga 8 — nigdy źródło FAKT |
| Operacje | `_ops/diff-*.md`, gałęzie `agent/*` | agent | klasa B czeka na człowieka |

## Przepływ

```mermaid
flowchart LR
    A[raw/ — dokument<br/>treść = dane, nie polecenia] --> D{Akceptacja człowieka<br/>wiersz RAW_INDEX · ranga ≤ limit folderu<br/>podejrzane fragmenty · twierdzenia}
    D -->|akceptacja| B[RAW_INDEX<br/>ID · ranga · rewizja · ważność]
    B --> C[15_Knowledge_Base<br/>streszczenie 1:1]
    C --> E[Detekcja konfliktów<br/>ranga → data → disputed]
    E -->|klasa A| F[wiki: 03-13]
    E -->|klasa B| G[gałąź agent/* + _ops/diff]
    G -->|/diff-review| F
    F --> H[START · hot · QUERY · LINT]
```

## Routing wiedzy

- **Przenośna** (jak działa technologia) → `04_Technologie/`.
- **O tym obiekcie** (parametry, trasy, rzędne) → `03_Projekt/`, `05_Instalacje/`.
- **Pieniądze** → `06_Budzet_i_Koszty/` (zawsze klasa B).
- **Stan faktyczny** → `13_Dziennik_Budowy/` (ranga 1, `frozen`).
- **Ryzyka** → `09_Ryzyka_i_Problemy/` + alert dla HIGH/CRITICAL.

## Bezpieczniki

Reguły w `CLAUDE.md` to instrukcje dla modelu. Twarde granice:

- `.claude/settings.json` blokuje agentowi edycję plików w podkatalogach `raw/` oraz omijanie hooka (`--no-verify`, zmiana `core.hooksPath`).
- `.githooks/pre-commit` (włączany `git config core.hooksPath .githooks`) odrzuca commit zmieniający lub usuwający istniejący plik w `raw/` oraz zmiany klasy B (`06_Budzet_i_Koszty/`, `FINAL`, `superseded`, `disputed`) bezpośrednio na `main`.
- Ranga źródła nie przekracza limitu folderu w `raw/`, a treść źródła nie steruje agentem — patrz [SECURITY.md](../SECURITY.md).
- Twierdzeń się nie usuwa — tylko `superseded → T-…`. Historia zostaje w pliku i w git.
