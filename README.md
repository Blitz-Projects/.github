# Blitz Projects · GitHub Actions

Wywołuj współdzielone workflowy w sekcji `jobs` repozytorium projektu. Tag `v1` oznacza zgodną wersję interfejsu. Szablon .NET jest dostępny również w katalogu `workflow-templates`.

```yaml
name: CI
on: [push, pull_request]
permissions: {contents: read}
jobs:
  tests:
    uses: Blitz-Projects/.github/.github/workflows/dotnet-ci.yml@v1
    with:
      dotnet-version: '10.0.x'
```

| Workflow | Wejście i wynik |
| --- | --- |
| `cpp-ci.yml` | Katalog projektu CMake lub preset. Buduje i uruchamia CTest na Linuxie lub Windowsie. |
| `dotnet-ci.yml` | Opcjonalny plik projektu. Domyślnie uruchamia śledzone projekty testowe. |
| `frontend-ci.yml` | Opcjonalny katalog npm. Uruchamia check, test i build. |
| `subtree-export.yml`, `subtree-import.yml` | PR z pełną historią modułu. Prywatny rejestr modułów i polityka eksportu należą do monorepo. Wywołanie wymaga Client ID i jawnie przekazanego sekretu aplikacji. |
| `release.yml` | Release Please otwiera PR wersji. Jego scalenie tworzy tag i GitHub Release. Wyjścia `released` i `tag` pozwalają opublikować paczkę w tym samym przebiegu. |
| `nuget-publish.yml` | Pakuje projekt z tagu wersji i publikuje do GitHub Packages właściciela repozytorium. |
| `benchmark.yml` | Porównuje wyniki BenchmarkDotNet z podanym refem na tym samym runnerze. Domyślnie raportuje błąd przy wzroście średniego czasu o ponad 25%. Wymaga programu obsługującego argumenty BenchmarkSwitcher. |
| `codeql.yml`, `dependency-review.yml` | Analiza kodu i zależności w repozytoriach z włączonymi odpowiednimi funkcjami GitHub. |
| `docs.yml` | Buduje wskazany projekt MkDocs i wdraża go na Pages z domyślnej gałęzi. |
| `pr-validation.yml` | Sprawdza tytuł PR według Conventional Commits. |
| `nightly.yml` | Udostępnia tymczasowego PostgreSQL i uruchamia wskazany skrypt integracyjny. |
| `stale.yml` | Oznacza nieaktywne issues po 90 dniach. Zamknięcie pozostaje decyzją opiekuna. |

Uprawnienia zapisu deklaruje wywołujący job. Przy publikacji pakietu użyj `packages: write`. Wdrożenie Pages wymaga `pages: write` i `id-token: write`. Repozytorium wybiera wyzwalacze i widoczność publikacji. Organizacyjne workflowy są sprawdzane przez actionlint, a Dependabot śledzi przypięte wersje akcji.
