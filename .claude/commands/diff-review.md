---
description: Przedstawia zmiany agenta z bieżącej gałęzi do zatwierdzenia przez człowieka.
---
Wczytaj najnowszy `_ops/diff-*.md` i `git diff main...HEAD`.

Przedstaw w tej kolejności:
1. Konflikty z `frozen` — osobno, na początku, wyróżnione
2. Alerty `ALERT_Podejrzana_Tresc_Zrodla_*` — dosłowny cytat podejrzanego fragmentu
3. Nowe i zmienione wiersze `raw/RAW_INDEX.md` — każdy osobno: plik, folder, ranga,
   uzasadnienie rangi, flagi `⚠️`. Ranga wyższa niż limit folderu = błąd, wyróżnij.
4. Supersession — każda osobno: co przegrało, z jakiego powodu, jaka ranga
5. `disputed` — do mojej decyzji
6. Pozostałe zmiany klasy A — zbiorczo, liczbowo

Dla grup 1-5 czekaj na: AKCEPTUJ / ODRZUĆ / ZMIEŃ.
Merge do main proponujesz dopiero po przejściu wszystkich pozycji.
