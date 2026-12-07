# OpenGenTree — zmiany w plikach Stroma

Nowy kod OpenGenTree żyje w osobnych miejscach (`src/ogt/`, `scripts/ogt/`, `docs/ogt/`, testy `src/__tests__/ogt-*.test.ts`). Pliki z upstreamu zmieniamy tylko w punktach wymienionych niżej; każda linia jest oznaczona komentarzem `OGT`. Po scaleniu nowego wydania Stroma sprawdź, czy te punkty nadal pasują.

| Plik | Zmiana | Zadanie |
| --- | --- | --- |
| `src/types.ts` | `AppMode` dostaje wartość `'server'` | OGT-009 |
| `src/pwa.ts` | import `isOgtHost`; w `appModeFor` domeny OpenGenTree zwracają `'server'` | OGT-009 |
| `package.json` | skrypt `build:public` | OGT-009 |
| `package.json` | skrypt `deploy:joton` (build + publikacja do `public_html`) | OGT-010 |
| `src/main.ts` | import `./ogt/index.js` (od 3.36.0 `APP_VERSION` jest w `src/version.ts`, nie w `types.ts`) — wszystkie dodatki OpenGenTree ładowane przy starcie (`src/ogt/index.ts`: marka, formularz osoby) | OGT-011, OGT-041 |
| `src/given-names.ts` | polskie formy w grupach imion, nowe grupy śląskie, `ł` jako `l`, eksport `givenNameKey` | OGT-040 |
| `src/merge/matching.ts` | `givenNameSimilarity` (grupy imion + słownik); imiona porównywane przez klucz grupy; nazwiska (`lastNamesSimilar`, rodzice, partnerzy, `quickMatch`) i miejsce urodzenia przez słownik wariantów — linie oznaczone `OGT-040` | OGT-040 |
| ~~`src/person-picker.ts`~~ | ~~`filterAndSort` w jednym przebiegu `withSurnameRules`~~ — od Strom 3.36.0 poprawione w upstreamie tak samo; łatka usunięta przy scaleniu | ~~OGT-060~~ |
| `src/name-search.ts` | `searchableSurnames` dodaje nazwiska mężów i ojca (`derivedSurnames` z `src/ogt/search-names.ts`) | OGT-061 |
| `src/person-name.ts` | `setShownSurnameFallback`: osoba bez nazwiska i bez nazwiska po ślubie wyświetla nazwisko podane przez OpenGenTree (ostatni mąż, `src/ogt/married-name.ts`); bez ustawionego hooka zachowanie Stroma bez zmian | OGT-061 |
| `src/person-picker.ts` | lista wyników: dopisek „po mężu / z domu / mąż / ojciec” (`personContextLine`) — od 3.36.0 w `matchHtml`, jako zapas, gdy Strom nie pokazuje własnego dopisku ani trafienia z wyszukiwania pełnotekstowego | OGT-061 |
| `src/windows/window-title.ts` | `appTitleName` zwraca `BRAND_NAME` („OpenGenTree”, „OpenGenTree Beta”) zamiast „Strom” — Strom 3.36 ustawia tytuł okna sam, przy każdej zmianie drzewa; oczekiwania w `src/windows/__tests__/window-title.test.ts` i `section-window.test.ts` zmienione na „OpenGenTree” | OGT-070 |
| `.gitignore` | `/public/` (katalog generowany) | OGT-009 |
| `.github/workflows/deploy.yml` | **usunięty**: publikował na GitLab autora i tworzył jego wydania; zastępuje go `.github/workflows/ci.yml` (sprawdzenia bez publikacji) | OGT-009 |

Przy scalaniu wydania Stroma, które zmienia `deploy.yml`, git zgłosi konflikt „zmieniony u nich / usunięty u nas”. Rozwiązanie: zostawić plik usunięty (`git rm .github/workflows/deploy.yml`); ewentualne nowe kroki sprawdzające warto przenieść do `ci.yml`.

Drzewo wzorcowe (OGT-050, `src/ogt/reference-tree.ts`) korzysta z publicznych metod Stroma (`DataManager.importAsNewTree`, `TreeManager.duplicateTree`, `deleteTree`, `saveTreeData`, `getTreeMetadata`) i przy starcie podmienia w pamięci `TreeManager.toggleTreeLock`, żeby drzewa wzorcowego nie dało się odblokować. Jeśli upstream zmieni te metody, sprawdź `src/ogt/reference-tree.ts` (test w przeglądarce opisany w `docs/ogt/REFERENCE-TREE.md`).

Daty i miejscowości (OGT-060, `src/ogt/date-input.ts`, `src/ogt/place-suggest.ts`) działają na stronie zbudowanej przez Stroma: każde pole `input.flex-date` dostaje przycisk kalendarza i podgląd, a polom z `list="places-datalist"` zdejmowany jest atrybut `list` (zamiast podpowiedzi przeglądarki pokazuje się lista OpenGenTree). Klawisze listy (strzałki, Enter, Escape) są przechwytywane na dokumencie, zanim zobaczy je obsługa „Enter = następne pole” Stroma — tylko gdy lista jest otwarta. Szczegóły: `docs/ogt/FORMS.md`.

Formularz osoby (OGT-041, `src/ogt/person-form.ts`) zmienia kolejność i widoczność pól na stronie zbudowanej przez Stroma, bez zmian w `index.html` ani `person-modal.ts`. Uwaga dla testów e2e Stroma: pola daty i miejsca zgonu są ukryte, dopóki „Nie żyje” jest wyłączone — test, który wpisuje datę zgonu bez włączenia przełącznika, trzeba będzie dostosować.

`index.html` w repozytorium pozostaje bez zmian: link do źródeł forka i markę OpenGenTree (tytuł, favicon, znak w pasku i w oknie „O programie”, paleta — `docs/ogt/BRANDING.md`) dopisuje skrypt `scripts/ogt/prepare-public.mjs` w kopii publikowanej. Jeśli upstream zmieni któryś z podmienianych fragmentów, skrypt przerwie build z czytelnym komunikatem.

## Aktualizacja z upstreamu

```sh
git remote add upstream https://github.com/ACiDekCZ/strom.git   # raz
git fetch upstream
git checkout -b update/strom-X.Y.Z main
git merge upstream/main
npm ci --ignore-scripts && npm run typecheck && npm test && npm run build:public
```
