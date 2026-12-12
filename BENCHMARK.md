# Benchmark: backporty poprawek bezpieczeństwa dla wydania kirkstone

Dane o podatnościach z 2026-11-19, pomiar do 2026-11-25. Wersja polska; [English version](#english) niżej.

## Co zmierzono

142 pary (pakiet, CVE) z 14 pakietów w wersjach, które buduje wydanie kirkstone: wersja pakietu jest w zakresie podatnym według publicznej bazy podatności i źródło wskazuje commit naprawczy. Dla każdej pary sprawdzono, czy istnieje łatka na źródło receptury, która przechodzi pięciu sędziów: nakłada się po wcześniejszych łatkach serii, seria się buduje, testy pakietu dają ten sam wynik co bez łatek, sanitizery nie zgłaszają nic nowego, a pliki wynikowe builda się zmieniają.

## Wynik

„Nasza referencyjna konfiguracja builda” (po angielsku „our reference build configuration”) to ustawienia, w których budowaliśmy i testowaliśmy każdy pakiet.

| Status pary | Par |
|---|---|
| zamknięta: łatka w jednej serii warstwy, przechodzi sędziów | **91** |
| w tym: commit upstream, bez modelu | 42 |
| w tym: łatka dystrybucji | 35 |
| w tym: port wykonany przez model językowy | 14 |
| łatka nałożona, ale nieaktywna w naszej referencyjnej konfiguracji builda | 5 |
| otwarta: łatka przechodzi sędziów osobno, nie weszła do serii warstwy | 2 |
| otwarta: dystrybucja ocenia swoją wersję jako niedotkniętą | 7 |
| otwarta: poprawka upstream nie zmienia kodu | 1 |
| otwarta: bez odpowiedzi | 36 |
| **razem** | **142** |

| Pakiet | Par | Zamknięte | Nieaktywne | Otwarte |
|---|---|---|---|---|
| curl | 22 | 10 | 2 | 10 |
| expat | 24 | 12 | 2 | 10 |
| glibc | 8 | 7 | 0 | 1 |
| gnutls | 6 | 2 | 0 | 4 |
| libarchive | 4 | 3 | 0 | 1 |
| libpng | 3 | 2 | 0 | 1 |
| libxml2 | 11 | 9 | 0 | 2 |
| nghttp2 | 2 | 1 | 0 | 1 |
| openssh | 15 | 13 | 1 | 1 |
| openssl | 27 | 23 | 0 | 4 |
| sqlite3 | 12 | 5 | 0 | 7 |
| systemd | 3 | 1 | 0 | 2 |
| tiff | 2 | 0 | 0 | 2 |
| util-linux | 3 | 3 | 0 | 0 |

## Poziomy dowodu dla zamkniętych par

| Poziom | Par |
|---|---|
| 1: test poprawki pada przed łatką i przechodzi po niej | **11 + 1** |
| 2: testy wykonują zmienione linie i przechodzą, sanitizery bez zgłoszeń | 54 |
| 3: żaden test nie wykonuje zmienionego kodu | 21 |
| pokrycia nie zmierzono | 4 |

W poziomie 1 liczba po plusie to pary z dowodem z sanitizera: test poprawki przechodzi także bez łatki, ale sanitizer zgłasza wtedy błąd pamięci, a po łatce nic.

## Metoda w pięciu zdaniach

Skaner, dopasowanie CVE do wersji i wskazanie commitu naprawczego są deterministyczne; commit liczy się tylko wtedy, gdy wskazuje go źródło. Źródło łatki wybiera reguła: najpierw commit upstream, który nakłada się bez zmian, potem łatka dystrybucji o tej samej albo bliskiej wersji, na końcu port wykonany przez model językowy. Każda łatka jest sprawdzana w tym samym potoku: źródło receptury z jej własnymi łatkami, build natywny x86-64, testy pakietu przed serią i z nią, build z sanitizerami i licznikami pokrycia, porównanie plików wynikowych przed łatką i z nią. Poziom dowodu podnosi wyłącznie wynik potoku, nigdy ocena modelu ani recenzenta. Cała seria przechodzi zadanie nakładania łatek systemu budowania dla tego wydania.

## Ograniczenia

- To pomiar, nie deklaracja gotowości: nie twierdzimy, że łatki nadają się do produkcji. Nikt nie przeglądał ich pod kątem wdrożenia i żadna nie była uruchomiona na urządzeniu.
- „Zamknięta” znaczy „łatka przechodzi sędziów w tym potoku”, a nie „podatność usunięta”. Poziom 3 mówi wprost, że zmienionego kodu nie wykonał żaden test.
- Build i testy są natywne (x86-64), na źródle receptury z jej własnymi łatkami, systemem budowania upstream z kilkoma opcjami potoku: to nasza referencyjna konfiguracja builda, nie `PACKAGECONFIG` produktu (polecenia configure każdego pakietu są w `catalog-kirkstone.json`, w polu `builds`). Kompilacja systemem budowania dla architektury docelowej (qemuarm) przeszła dla 12 z 13 receptur warstwy i nie obejmuje testów.
- Zestawy testów części pakietów są okrojone, a sanitizery nie objęły wszystkich receptur; brak zgłoszeń znaczy tyle, ile wykonują testy.
- Poziom 2 liczy parę już przy jednej wykonanej zmienionej linii.
- W jednym pakiecie receptura buduje jeden wygenerowany plik źródłowy; commit upstream jest tam przenoszony po treści, bez zmiany linii, a jedynym testem są cztery zapytania.
- Pary i zakresy wersji pochodzą z publicznych danych o podatnościach; błędy w tych danych przechodzą do wyniku.
- Jedno wydanie, jeden moment w czasie, jedna osoba prowadząca pomiar.

**Nadal przygotowujesz wydania na Yocto 4.0?** Jeśli możesz udostępnić numer CVE, nazwę receptury i jej wersję, wyślij te trzy dane na <contact@patchprovenance.com>. Bezpłatnie sprawdzę jeden wpis. Raport z kompilacji nie jest potrzebny. W [PatchProvenance](https://patchprovenance.com/) oferuję też płatny przegląd jednego obrazu.

---

<a id="english"></a>

# Benchmark: security fix backports for the kirkstone release

Vulnerability data of 2026-11-19, measured up to 2026-11-25.

## What was measured

142 pairs (package, CVE) from 14 packages at the versions the kirkstone release builds: the package version is inside the vulnerable range of the public vulnerability database and a source names the fix commit. For every pair we checked whether a patch to the recipe's source exists that passes five judges: it applies after the earlier patches of the series, the series builds, the package's tests give the same result as without the patches, the sanitizers report nothing new, and the build's object files change.

## Result

"Our reference build configuration" below means the settings we used to build and test each package.

| Status of the pair | Pairs |
|---|---|
| closed: a patch in the layer's one series passes the judges | **91** |
| of which: upstream commit, no model | 42 |
| of which: distribution patch | 35 |
| of which: port by a language model | 14 |
| patch applied but inactive in our reference build configuration | 5 |
| open: a patch passes the judges on its own, not in the layer's series | 2 |
| open: a distribution rates its version as not affected | 7 |
| open: the upstream fix changes no code | 1 |
| open: no answer | 36 |
| **total** | **142** |

| Package | Pairs | Closed | Inactive | Open |
|---|---|---|---|---|
| curl | 22 | 10 | 2 | 10 |
| expat | 24 | 12 | 2 | 10 |
| glibc | 8 | 7 | 0 | 1 |
| gnutls | 6 | 2 | 0 | 4 |
| libarchive | 4 | 3 | 0 | 1 |
| libpng | 3 | 2 | 0 | 1 |
| libxml2 | 11 | 9 | 0 | 2 |
| nghttp2 | 2 | 1 | 0 | 1 |
| openssh | 15 | 13 | 1 | 1 |
| openssl | 27 | 23 | 0 | 4 |
| sqlite3 | 12 | 5 | 0 | 7 |
| systemd | 3 | 1 | 0 | 2 |
| tiff | 2 | 0 | 0 | 2 |
| util-linux | 3 | 3 | 0 | 0 |

## Evidence levels of the closed pairs

| Level | Pairs |
|---|---|
| 1: the fix's test fails before the patch and passes after it | **11 + 1** |
| 2: tests execute the changed lines and pass, no sanitizer report | 54 |
| 3: no test executes the changed code | 21 |
| coverage not measured | 4 |

In level 1 the number after the plus counts pairs proven by a sanitizer: the fix's test passes without the patch too, but the sanitizer then reports a memory error, and nothing with the patch.

## Method in five sentences

The scanner, the matching of a CVE to a version and the choice of the fix commit are deterministic; a commit counts only when a source names it. A rule picks the source of a patch: first the upstream commit that applies unchanged, then a distribution's patch for the same or a close version, last a port made by a language model. Every patch goes through the same pipeline: the recipe's source with the recipe's own patches, a native x86-64 build, the package's tests before the series and with it, a build with sanitizers and coverage counters, a comparison of object files before the patch and with it. Only the pipeline's result raises an evidence level, never the judgement of a model or of a reviewer. The whole series passes the build system's patch task for this release.

## Limits

- This is a measurement, not a statement of readiness: we do not claim the patches are fit for production. Nobody reviewed them for deployment and none ran on a device.
- "Closed" means "a patch passes the judges of this pipeline", not "the vulnerability is gone". Level 3 says plainly that no test executed the changed code.
- Build and tests are native (x86-64), on the recipe's source with its own patches, with the upstream build system and a few options of ours: our reference build configuration, not a product's `PACKAGECONFIG` (`catalog-kirkstone.json` lists the configure commands of every package under `builds`). The build system's compile task for the target architecture (qemuarm) passed for 12 of the layer's 13 recipes and runs no tests.
- The test suites of some packages are cut down and the sanitizers did not cover every recipe; no report means as much as the tests execute.
- Level 2 counts a pair as soon as one changed line was executed.
- For one package the recipe builds a single generated source file; the upstream commit is moved onto it by content, with no line changed, and four queries are its only test.
- The pairs and version ranges come from public vulnerability data; errors there carry over into the result.
- One release, one point in time, one person running the measurement.

**Still shipping Yocto 4.0?** Email one CVE ID, recipe name and version you can share to <contact@patchprovenance.com> for a free check. No build report needed. I also offer paid per-image reviews at [PatchProvenance](https://patchprovenance.com/).
