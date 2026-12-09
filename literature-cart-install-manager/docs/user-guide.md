# Instrukcja użytkowania — Literature Cart Install Manager

Niniejszy dokument opisuje krok po kroku, jak pobrać, zainstalować, skonfigurować i używać aplikacji desktopowej **Literature Cart Install Manager**. Aplikacja służy do instalowania, aktualizowania i usuwania skryptu Google Apps Script (GAS) w wybranych arkuszach Google Sheets.

---

## Spis treści

1. [Wymagania systemowe](#wymagania-systemowe)
2. [Jak pobrać aplikację](#jak-pobrać-aplikację)
3. [Uruchamianie instalatora Windows](#uruchamianie-instalatora-windows)
4. [Kreator pierwszej konfiguracji](#kreator-pierwszej-konfiguracji)
5. [Główne okno aplikacji](#główne-okno-aplikacji)
6. [Instalacja Apps Script w arkuszu](#instalacja-apps-script-w-arkuszu)
7. [Zarządzanie istniejącymi instalacjami](#zarządzanie-istniejącymi-instalacjami)
8. [Ustawienia](#ustawienia)
9. [O aplikacji](#o-aplikacji)
10. [Aktualizacja aplikacji](#aktualizacja-aplikacji)
11. [Całkowite odinstalowanie](#całkowite-odinstalowanie)
12. [Rozwiązywanie problemów](#rozwiązywanie-problemów)

---

## Wymagania systemowe

- System operacyjny: **Windows 10/11** (64-bit)
- Dostęp do Internetu
- **Osobne, dedykowane konto GMail dla aplikacji** — zaleca się utworzenie osobnego konta Google przeznaczonego wyłącznie dla aplikacji Literature Cart Install Manager. Konto to służy do logowania się w wbudowanej przeglądarce aplikacji, wykonywania operacji `clasp push` oraz zarządzania arkuszami Google Sheets. Używanie dedykowanego konta izoluje sesję aplikacji od osobistego konta Google i zapobiega konfliktom sesji.
- Konto Google z dostępem do Google Drive / Google Sheets
- Wolne miejsce na dysku: około 250 MB (aplikacja + Node.js portable)

Aplikacja jest dostarczana jako instalator `Literature Cart Install Manager Setup.exe` przygotowany z użyciem `electron-builder` (NSIS).

---

## Jak pobrać aplikację

Najnowszą wersję instalatora możesz pobrać bezpośrednio z repozytorium artefaktów:

<https://github.com/literature-cart/literature-cart-artifactory/raw/refs/heads/main/literature-cart-install-manager/latest/Literature%20Cart%20Install%20Manager%20Setup.exe>

Kliknij powyższy link w przeglądarce — plik `.exe` zostanie pobrany na dysk lokalny. Zalecamy zapisanie go w łatwo dostępnym miejscu, np. na Pulpicie lub w folderze `Pobrane`.

---

## Uruchamianie instalatora Windows

1. Otwórz folder z pobranym plikiem `Literature Cart Install Manager Setup.exe`.
2. Kliknij dwukrotnie plik instalatora.

### 1. Ostrzeżenie SmartScreen

Instalator nie jest podpisany cyfrowo, dlatego przy pierwszym uruchomieniu system Windows może wyświetlić czerwone okno **„System Windows ochronił ten komputer”** (filtr Microsoft Defender SmartScreen).

![SmartScreen — pierwszy ekran ostrzeżenia](screenshots/setup_1.png)

Kliknij **Więcej informacji**, aby odsłonić dodatkowe opcje.

![SmartScreen — po kliknięciu „Więcej informacji”](screenshots/setup_2.png)

Kliknij **Uruchom mimo to** — instalator uruchomi się normalnie.

### 2. Kreator instalacji NSIS

Kreator instalacji poprowadzi Cię przez kolejne kroki. Interfejs kreatora jest w języku angielskim.

**Ekran powitalny** — kliknij **Next**, aby przejść dalej.

![Kreator instalacji — ekran powitalny](screenshots/setup_3.png)

**Wybór folderu docelowego** — domyślnie aplikacja zostanie zainstalowana w `C:\Users\<użytkownik>\AppData\Local\literature-cart-install-manager`. Aby zmienić lokalizację, kliknij **Browse**, a następnie **Install**.

![Kreator instalacji — wybór folderu docelowego](screenshots/setup_4.png)

**Postęp instalacji** — poczekaj, aż pasek postępu dojdzie do końca.

![Kreator instalacji — postęp instalacji](screenshots/setup_5.png)

**Zakończenie instalacji** — zostaw zaznaczoną opcję **Run Literature Cart Install Manager** i kliknij **Finish**, aby od razu uruchomić aplikację.

![Kreator instalacji — zakończenie](screenshots/setup_6.png)

Instalator tworzy również wpis w rejestrze Windows, który umożliwia pełne odinstalowanie aplikacji przez **Panel sterowania → Programy i funkcje**.

---

## Kreator pierwszej konfiguracji

Po pierwszym uruchomieniu aplikacji wyświetli się **Kreator pierwszej konfiguracji**. Działa on tylko wtedy, gdy w profilu użytkownika brakuje pliku `app-settings.json`.

![Kreator pierwszej konfiguracji — krok Witaj](screenshots/first-run-welcome.png)

Kreator składa się z sześciu kroków:

### 1. Witaj

Ekran powitalny z krótkim opisem aplikacji i informacją o wykryciu pierwszego uruchomienia.

### 2. Konto Google

Kliknij **Zaloguj się do Google**, aby otworzyć wbudowany widok przeglądarki i zalogować się na swoje konto Google. Logowanie jest konieczne, aby aplikacja mogła pobierać pliki GAS i wykonywać operacje `clasp push`.

![Kreator — konto Google](screenshots/first-run-google.png)

### 3. Tokeny clasp

Aplikacja automatycznie sprawdzi, czy tokeny OAuth dla narzędzia `clasp` zostały pobrane podczas logowania. Tokeny są przechowywane w bezpiecznym magazynie systemowym.

![Kreator — tokeny clasp](screenshots/first-run-clasp.png)

### 4. Środowisko Node.js

Aplikacja potrzebuje Node.js do stabilnego wykonywania operacji `clasp push`. Jeśli nie wykryje systemowej wersji Node.js, pobierze i wypakuje własną wersję portable. Kliknij **Pobierz Node.js**, jeśli przycisk jest aktywny.

![Kreator — środowisko Node.js](screenshots/first-run-node.png)

### 5. Wygląd

Wybierz jeden z trzech motywów: **Systemowy**, **Jasny** lub **Ciemny**.

![Kreator — wygląd](screenshots/first-run-theme.png)

### 6. Aktualizacje

Włącz lub wyłącz:

- Automatyczne sprawdzanie aktualizacji aplikacji
- Automatyczne pobieranie plików GAS
- Automatyczne aktualizowanie wszystkich zarejestrowanych instalacji

Możesz także ustawić interwał sprawdzania nowych plików GAS (od 1 do 60 minut).

![Kreator — aktualizacje](screenshots/first-run-updates.png)

Po zakończeniu kliknij **Zakończ** lub **Pomiń i zakończ**, aby przejść do głównego okna. Każdy z pominiętych kroków można później powtórzyć w zakładce **Ustawienia** lub **O aplikacji → Kreator instalacji**.

---

## Główne okno aplikacji

Główne okno aplikacji składa się z trzech części:

![Główne okno aplikacji](screenshots/main-window-with-mock.png)

- **Lewy panel (40%)** — wbudowany widok przeglądarki Chromium, w którym logujesz się do Google i przeglądasz Google Sheets / Apps Script. Szerokość panelu można zmieniać za pomocą uchwytu podziału.
- **Prawy panel (60%)** — panel sterowania z zakładkami i podstronami.
- **Konsola** (opcjonalna, po prawej) — wyświetla logi z operacji, błędy i informacje diagnostyczne. Można ją otworzyć / zamknąć przyciskiem **Otwórz konsolę** / **Zamknij konsolę**.

W górnej części prawego panelu znajdują się trzy zakładki:

- **Instalacje** — instalowanie i zarządzanie skryptami GAS.
- **Ustawienia** — konfiguracja konta, motywu, aktualizacji i innych opcji.
- **O aplikacji** — informacje o wersji, dziennik zmian, kod źródłowy i kreator.

Każda zakładka ma własny pasek boczny z podstronami.

---

## Instalacja Apps Script w arkuszu

Aby zainstalować skrypt GAS w nowym arkuszu Google:

1. Przejdź do zakładki **Instalacje** → **Zainstaluj w arkuszu**.

![Podstrona Zainstaluj w arkuszu](screenshots/install-to-sheet-clean.png)

2. Kliknij **Wybierz arkusz z Dysku Google**. Otworzy się okno wyboru pliku z Dysku Google.

![Wybór arkusza z Dysku Google](screenshots/google-drive-picker.png)

3. Znajdź i wybierz arkusz, do którego chcesz zainstalować skrypt, a następnie kliknij **Wybierz ten arkusz**. Aplikacja spróbuje automatycznie pobrać ID projektu Apps Script powiązanego z arkuszem.
4. W polu **Nazwa instalacji** wpisz czytelną nazwę, np. `Biblioteka Główna`.
5. Sprawdź lub uzupełnij pole **ID projektu Apps Script**. Identyfikator znajdziesz w: `Rozszerzenia → Apps Script → Ustawienia projektu → Identyfikator skryptu`.
6. Kliknij **Zainstaluj**. Aplikacja wykona `clasp push`, wypychając najnowsze pliki GAS do wskazanego projektu Apps Script.
7. Po pomyślnej instalacji pojawi się zielony komunikat **Zainstalowano pomyślnie**, a nowa pozycja zostanie zapisana w liście instalacji.
8. Po pomyślnej instalacji przycisk **Otwórz w przeglądarce** w Kroku 5 zostanie aktywowany. Kliknij go, aby otworzyć zainstalowany arkusz w domyślnej przeglądarce systemu (np. Chrome, Edge, Firefox). Przycisk pozostaje nieaktywny dopóki instalacja nie zakończy się sukcesem.

> **Wskazówka:** jeśli masz już istniejący projekt Apps Script powiązany z arkuszem, zaleca się wypchnięcie do niego kodu, aby nie tworzyć dodatkowych projektów.

---

## Zarządzanie istniejącymi instalacjami

Przejdź do zakładki **Instalacje** → **Istniejące instalacje**, aby zobaczyć listę wszystkich zarejestrowanych arkuszy.

![Lista istniejących instalacji](screenshots/existing-installations-clean.png)

Tabela zawiera następujące kolumny:

- **Nazwa arkusza** — nazwa nadana podczas instalacji.
- **ID arkusza** — identyfikator arkusza Google (można go skopiować).
- **Wersja** — ostatnio zainstalowana wersja plików GAS.
- **Akcje**:
  - **Zainstaluj ponownie** — ponownie wypycha aktualne pliki GAS do tego arkusza.
  - **Otwórz Projekt Apps Script** — otwiera projekt skryptu w lewym panelu przeglądarki.
  - **Otwórz Arkusz** — otwiera arkusz Google w lewym panelu.
  - **Usuń instalację z listy** — otwiera okno deinstalacji.

### Dostęp agentów MCP

Literature Cart może udostępniać wybraną instalację agentom AI przez protokół MCP. Dostęp jest wyłączony domyślnie i włączasz go osobno dla każdego arkusza przełącznikiem w kolumnie **MCP** na liście instalacji.

**Co dzieje się przy włączeniu:**

1. Install Manager sprawdza, czy instalacja ma wersję z mostkiem MCP. Starszą instalację trzeba najpierw zaktualizować; aplikacja zaproponuje **Zaktualizuj i włącz MCP**.
2. Do projektu Apps Script trafia mostek RPC z losowym sekretem HMAC, a stabilny deployment `/exec` jest tworzony albo aktualizowany.
3. Na końcu aplikacja wykonuje test health. Dopiero pozytywny test oznacza, że MCP jest gotowe.

**Logi wykonań przez Cloud Logging:**

Agent MCP może czytać wpisy `Logger.log` bez otwierania edytora Apps Script, ale wymaga to jednorazowego przełączenia skryptu na standardowy projekt Google Cloud:

1. W kolumnie **MCP** kliknij ikonę chmury przy wybranej instalacji.
2. W oknie konfiguracji kliknij **Otwórz ustawienia skryptu**. W ustawieniach Apps Script znajdź sekcję **Google Cloud Platform (GCP)** i przełącz projekt na standardowy projekt GCP. To ograniczenie po stronie Google — Install Manager nie może wykonać samego przełączenia przez API.
3. Skopiuj **ID projektu GCP** (nie numer projektu) do pola w Install Managerze i zapisz. Aplikacja sprawdzi od razu, czy zapisany token Google może czytać Cloud Logging w tym projekcie.
4. Po zapisaniu konfiguracji agent może używać narzędzia `lc_execution_logs` z filtrami czasu, severity, nazwy funkcji i stronicowaniem. Odczyt przechodzi przez lokalnego brokera; tokeny Google nie opuszczają Install Managera.

Jeśli projekt jest nowy, pierwsze wpisy pojawią się dopiero po kolejnym wykonaniu funkcji w skrypcie. Pozostawienie pola pustego czyści konfigurację logów.

**Bezpieczeństwo:**

- Sekret HMAC i tokeny Google pozostają w zaszyfrowanym magazynie Install Managera. Nie są zapisywane w konfiguracji klienta MCP.
- Lokalny broker nasłuchuje tylko na `127.0.0.1`. Agent MCP uwierzytelnia się osobnym, rotowanym tokenem discovery.
- Nowe instalacje mają domyślnie tryb tylko do odczytu. Agent może listować metody i wykonywać odczyty, ale mutacje są blokowane jako `installation_readonly`. Nadanie prawa zapisu jest świadomą zmianą konfiguracji MCP i powinno być używane tylko na czas testów.
- Przycisk rotacji przy kolumnie MCP generuje nowy sekret i aktualizuje deployment. Użyj go, jeśli podejrzewasz ujawnienie starego sekretu albo po testach z zewnętrzną konfiguracją direct.
- Zakładka aktywności MCP pokazuje metadane wywołań: czas, instalację, metodę, status i rozmiar odpowiedzi. Nie zapisuje argumentów ani wyników rekordów.

Wyłączenie przełącznika **MCP** blokuje nowe wywołania przez broker nawet jeśli agent nadal ma starą konfigurację. Nie usuwa to automatycznie istniejącego deploymentu Apps Script; usunięcie instalacji lub rotacja/aktualizacja zarządzane są osobno.

Drugi mały przełącznik w kolumnie MCP kontroluje osobny opt-in `mcpPushEnabled`. Pozwala on narzędziu `lc_push_gas_patch` wypchnąć kontrolowany patch plików `.js`/`.html` przez infrastrukturę clasp. Żądanie musi dodatkowo zawierać dokładne potwierdzenie `PUSH <scriptId>`; po pushu Install Manager weryfikuje zdrowie mostka MCP. Wynik pushu jest zapisywany w osobnym trwałym audycie `mcp-push-audit.jsonl` z digestami SHA-256, bez treści kodu. Zostaw ten przełącznik wyłączony, jeśli agent nie ma modyfikować kodu GAS.

> **Uwaga:** nie wklejaj do klientów AI sekretów HMAC, tokenów Google, tokenów discovery ani produkcyjnych adresów instalacji. Standardowa konfiguracja klienta MCP korzysta wyłącznie z brokera Install Managera. Tryb direct z ręcznie ustawianymi sekretami jest przeznaczony tylko dla CI i testów E2E.

### Wizard scripts.run dla power-userów

Przycisk **scripts.run** przy instalacji otwiera wznawialny wizard konfiguracji transportu API Executable. Jest to konfiguracja zaawansowana i nie jest wymagana dla zwykłego brokera MCP `/exec`. Wizard prowadzi przez kolejne kroki:

1. **Projekt GCP** — Install Manager tworzy albo wybiera projekt przez Cloud Resource Manager i włącza wymagane API Google: Apps Script API oraz API odpowiadające advanced services aplikacji (Calendar, Drive, Gmail i Sheets).
2. **Consent screen** — wizard otwiera właściwe strony Google Auth Platform już w kontekście wybranego projektu. Użytkownik sam konfiguruje branding, audience/Testing, test users i zakresy, a następnie świadomie potwierdza wykonanie kroku.
3. **Podpięcie projektu GCP** — krok jest potencjalnie nieodwracalny. Aplikacja wymaga potwierdzenia, a jeśli automatyczna obsługa widoku Apps Script napotka CAPTCHA, MFA, zmianę UI Google albo dodatkową zgodę, użyj przycisku **Pokaż okno i dokończę ręcznie / weryfikuj**. Google nie oferuje publicznego API do tego przełączenia.
4. **OAuth client** — Cloud Console jest otwierane w miejscu tworzenia klasycznego clienta typu Desktop. Wklej Client ID i Client Secret; secret trafia wyłącznie do safeStorage systemu operacyjnego, nie do `installations.json` ani logów.
5. **Zgoda OAuth** — zgoda zawsze otwiera się w widocznej systemowej przeglądarce. Install Manager nie klika zgód, ostrzeżeń o niezweryfikowanej aplikacji, CAPTCHA ani MFA za użytkownika.
6. **Deployment scripts.run** — aplikacja dodaje `executionApi` do manifestu, aktualizuje albo tworzy deployment, zachowuje istniejący webapp MCP `/exec` i wykonuje read-only smoke test `Controller.listClassMethods`.

Każdy krok zapisuje checkpoint i wpis audytu w lokalnej konfiguracji instalacji. Możesz zamknąć aplikację albo przerwać wizard w dowolnym kroku; po ponownym otwarciu przycisk **Wykonaj / wznów krok** zacznie od pierwszego niedokończonego kroku na podstawie zweryfikowanych checkpointów. Postęp, błędy i liczba wpisów audytu są widoczne w oknie wizarda.

Po zakończeniu klient MCP w trybie `LITERATURE_CART_MCP_TRANSPORT=script-api` nie potrzebuje access tokena ani deployment ID w zmiennych środowiskowych. Komunikuje się wyłącznie z lokalnym brokerem Install Managera (`/v1/script-api-rpc`), a Install Manager sam odświeża token scripts.run w safeStorage. Wyłączenie przełącznika **MCP** blokuje również ten transport; tryb tylko do odczytu obowiązuje tak samo jak przy webapp `/exec`.

> **Ważne:** podpięcie standardowego projektu GCP pod projekt Apps Script może być nieodwracalne i może unieważnić dotychczasowe autoryzacje użytkowników skryptu. Wykonuj wizard wyłącznie na instalacji, której konsekwencje rozumiesz. Zmienne `LITERATURE_CART_MCP_SCRIPT_API_ACCESS_TOKEN`/`DEPLOYMENT_ID` pozostają wyłącznie diagnostycznym trybem legacy i nie są potrzebne w docelowej konfiguracji.

### Usuwanie instalacji

Po kliknięciu ikony kosza przy wybranej instalacji pojawia się okno **Danger Zone: Usuwanie instalacji** z dwiema opcjami:

![Danger Zone — usuwanie instalacji](screenshots/danger-zone-uninstall-installation.png)

- **Odinstaluj pliki i Usuń** (zalecane) — aplikacja wypycha pusty projekt Apps Script, usuwając kod z arkusza, a następnie usuwa wpis z menedżera.
- **Tylko zapomnij** (miękkie) — usuwa tylko wpis z menedżera; kod w arkuszu pozostaje nienaruszony.

---

## Ustawienia

Zakładka **Ustawienia** dzieli się na cztery kategorie.

### Wygląd

Podstrona **Motyw** pozwala przełączać się między trzema motywami: **Jasny**, **Ciemny** i **Systemowy**. Wybór zapisuje się natychmiast.

![Ustawienia — Motyw](screenshots/settings-theme.png)

### Konto i System

#### Konto Google

Podstrona wyświetla stan zalogowania, adres e-mail i nazwę użytkownika. Umożliwia:

- ponowne zalogowanie lub zarządzanie kontem Google,
- twarde wylogowanie wszystkich modułów (usuwa ciasteczka sesji).

![Ustawienia — Konto Google](screenshots/settings-google-account.png)

#### Środowisko Node.js

Wskazuje aktywne źródło Node.js (systemowe, portable lub wbudowane w Electrona). Jeśli dostępne są zarówno Node.js systemowy, jak i portable, możesz wybrać preferencję:

- **Automatyczna** — kolejność: systemowy → portable → wbudowany.
- **Wymuś portable** — kolejność: portable → systemowy → wbudowany.

![Ustawienia — Node.js](screenshots/settings-node-runtime.png)

#### Pamięć podręczna

Wyświetla rozmiar głównego cache aplikacji oraz cache sesji Google. Kliknij **Wyczyść pamięć podręczną we wszystkich profilach**, jeśli napotkasz problemy z odświeżaniem interfejsu lub sesją.

![Ustawienia — Cache](screenshots/settings-cache.png)

### Automatyzacja

#### Automatyczne pobieranie plików GAS

Włącz automatyczne sprawdzanie najnowszych plików GAS w repozytorium i ustaw interwał w minutach.

![Ustawienia — Auto pobieranie GAS](screenshots/settings-auto-download-gas.png)

#### Automatycznie aktualizuj wszystkie moje instalacje

Gdy aplikacja pobierze nową wersję plików GAS, automatycznie wykona `clasp push` do wszystkich zarejestrowanych arkuszy. Opcja dostępna tylko przy włączonym automatycznym pobieraniu GAS.

![Ustawienia — Auto aktualizacja instalacji](screenshots/settings-auto-update-installations.png)

#### Automatyczna aktualizacja aplikacji

Włącz automatyczne sprawdzanie nowych wersji aplikacji desktopowej. Możesz wybrać kanał:

- **Stable** — stabilne wersje produkcyjne (`latest.txt`).
- **Test** — wersje testowe (`latest-test.txt`).

Kliknij **Sprawdź aktualizacje teraz**, aby ręcznie zweryfikować dostępność nowszej wersji.

![Ustawienia — Auto aktualizacja aplikacji](screenshots/settings-auto-update-application.png)

#### Autostart i tray

Zarządzaj uruchamianiem aplikacji wraz ze startem systemu oraz trybem **tray** (uruchamianie ukryte w zasobniku systemowym).

![Ustawienia — Autostart i tray](screenshots/settings-auto-start-tray.png)

### Deinstalacja

#### Całkowite odinstalowanie

Podstrona umożliwia całkowite usunięcie aplikacji. Przed uruchomieniem możesz zaznaczyć opcje:

- Odinstaluj wszystkie instalacje GAS z arkuszy Google.
- Usuń wszystkie lokalne dane aplikacji (ustawienia, lista instalacji, tokeny, cache, autostart).
- Uruchom deinstalator systemowy i zamknij aplikację.

![Ustawienia — Całkowite odinstalowanie](screenshots/settings-uninstall-application.png)

Po kliknięciu **Odinstaluj całkowicie** pojawi się okno potwierdzenia.

![Potwierdzenie całkowitego odinstalowania](screenshots/uninstall-application-confirm.png)

---

## O aplikacji

Zakładka **O aplikacji** zawiera cztery podstrony.

### Dziennik zmian

Wyświetla historię commitów repozytorium, ładowaną dynamicznie z pliku `changelog.json` wygenerowanego podczas budowania aplikacji.

![O aplikacji — Dziennik zmian](screenshots/about-changelog.png)

### Kod źródłowy

Zawiera link do publicznego repozytorium aplikacji na GitHub.

![O aplikacji — Kod źródłowy](screenshots/about-source-code.png)

### Folder Wirtualny GAS

Pokazuje drzewo plików GAS przechowywanych w pamięci aplikacji. Kliknij **Załaduj pliki GAS**, aby pobrać najnowszą wersję ręcznie, lub wybierz plik z drzewa, aby zobaczyć jego zawartość.

![O aplikacji — Folder Wirtualny GAS](screenshots/about-virtual-gas-folder.png)

### Kreator instalacji

Pozwala uruchomić kreator pierwszej konfiguracji ponownie, np. po usunięciu pliku `app-settings.json` lub gdy chcesz zmienić podstawowe ustawienia.

![O aplikacji — Kreator instalacji](screenshots/about-setup-wizard.png)

---

## Aktualizacja aplikacji

Gdy aplikacja wykryje nowszą wersję, wyświetli okno modalne **Dostępna aktualizacja aplikacji**.

![Okno aktualizacji aplikacji](screenshots/update-prompt-modal.png)

Masz trzy opcje:

- **Zaktualizuj teraz** — pobiera i instaluje nową wersję w tle, a następnie uruchamia aplikację ponownie.
- **Za godzinę** — planuje aktualizację za 60 minut. Jeśli zamkniesz aplikację wcześniej, aktualizacja zostanie zastosowana przy następnym uruchomieniu.
- **Anuluj** — zamyka okno; aplikacja ponownie sprawdzi dostępność aktualizacji później.

> **Uwaga:** proces pobierania i instalacji wyświetla się w osobnym oknie **Update in progress**. Po zakończeniu aplikacja uruchomi się ponownie automatycznie.

---

## Całkowite odinstalowanie

Aby całkowicie usunąć aplikację z systemu:

1. Przejdź do **Ustawienia** → **Całkowite odinstalowanie**.
2. Zaznacz odpowiednie opcje:
   - odinstalowanie skryptów GAS z arkuszy,
   - usunięcie lokalnych danych,
   - uruchomienie deinstalatora systemowego.
3. Kliknij **Odinstaluj całkowicie** i potwierdź w oknie dialogowym.

Aplikacja wykona wybrane operacje, uruchomi deinstalator systemowy (jeśli zaznaczono) i zamknie się. Możesz także odinstalować aplikację przez **Panel sterowania → Programy i funkcje** lub **Ustawienia Windows → Aplikacje**.

---


### Dodatkowe zakresy Google dla MCP

Historia wykonań (`lc_execution_history`), odczyt arkuszy (`lc_read_sheet_range`) i logi (`lc_execution_logs`) mogą korzystać z własnego klienta OAuth brokera. Google nie nadaje zakresów `script.processes`, `spreadsheets.readonly` ani `logging.read` wbudowanemu klientowi clasp, dlatego ponowne pobranie tokenów clasp ich nie doda.

Aby skonfigurować własnego klienta:

1. W Cloud Console utwórz projekt i włącz Apps Script API, Sheets API oraz Cloud Logging API.
2. Skonfiguruj ekran zgody OAuth i dodaj zakresy `script.processes`, `spreadsheets.readonly` oraz `logging.read`.
3. Utwórz OAuth client typu **Desktop app** i skopiuj Client ID oraz Client Secret.
4. W Install Managerze otwórz **Konfiguracja MCP** dla instalacji i kliknij **Klient OAuth brokera**.
5. Wklej Client ID i Client Secret, kliknij **Zapisz klienta**, a potem **Uruchom zgodę OAuth**. Zgoda otwiera się w lewym panelu przeglądarki.

Client Secret i refresh token trafiają wyłącznie do bezpiecznego magazynu systemu (safeStorage). Broker używa tego klienta, gdy jest skonfigurowany, a gdy go brak — wraca do tokena clasp. Klient OAuth brokera jest osobny od klienta scripts.run w kreatorze, więc możesz użyć tego samego projektu, ale z osobną konfiguracją.

## Rozwiązywanie problemów

### Aplikacja nie może się zalogować do Google

- Sprawdź połączenie internetowe.
- Upewnij się, że w lewym panelu przeglądarki załadowała się strona logowania Google.
- Wyczyść pamięć podręczną w **Ustawienia → Pamięć podręczna** i spróbuj ponownie.

### Błąd „IPC bridge ... is not available"

Komunikat ten może pojawić się, gdy interfejs React jest uruchamiany poza procesem Electrona (np. w przeglądarce). W pełnej aplikacji desktopowej oznacza to problem z mostem `preload.js` — zrestartuj aplikację.

### Operacja `clasp push` kończy się błędem

- Upewnij się, że masz aktywne tokeny clasp (sekcja **Konto Google**).
- Sprawdź, czy Node.js jest poprawnie skonfigurowane (sekcja **Środowisko Node.js**).
- Upewnij się, że wybrany arkusz ma powiązany projekt Apps Script i podany jest poprawny `scriptId`.

### Aplikacja nie widzi nowszej wersji

- Sprawdź, czy opcja **Automatyczna aktualizacja aplikacji** jest włączona.
- Upewnij się, że ustawiony kanał aktualizacji (Stable / Test) odpowiada tagowi nowszej wersji.
- W sekcji **Automatyczna aktualizacja aplikacji** kliknij **Sprawdź aktualizacje teraz**.

### Nie mogę znaleźć okna aplikacji po minimalizacji

Jeśli włączono opcję **Uruchamiaj ukrytą w zasobniku systemowym (tray)**, aplikacja działa w tle. Kliknij ikonę w zasobniku systemowym (obok zegara), aby przywrócić okno.

---

*Dokumentacja została przygotowana dla wersji `1.0.9-test` aplikacji Literature Cart Install Manager.*
