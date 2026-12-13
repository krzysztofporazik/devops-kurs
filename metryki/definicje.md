# Definicje operacyjne metryk DORA (nasz zespół)
## Deployment Frequency
Liczymy wdrożenia na środowisko produkcyjne.
Źródło danych: lista tagów wydań w repozytorium.
Okres raportowania: tydzień kalendarzowy.
## Lead Time for Changes
Mediana czasu od commitu do wdrożenia tego commitu na produkcję.
## Change Failure Rate
Incydent = zdarzenie wymagające wycofania, poprawki na gorąco
lub wyłączenia funkcji w ciągu 24 h od wdrożenia.
Liczymy: (wdrożenia z incydentem / wszystkie wdrożenia) * 100%.
## Failed Deployment Recovery Time
Mediana czasu od wykrycia degradacji do przywrócenia usługi.
Uwaga: nie do znalezienia przyczyny źródłowej.
