# HexaturnOS — zgłoszenia · reports

[Polski](#polski) · [English](#english)

## Polski

To repozytorium zbiera zgłoszenia HexaturnOS: błędy, pomysły i pytania. **Nie ma tu kodu** — kod systemu jest zamknięty, w tym repozytorium są tylko zgłoszenia i rozmowy.

HexaturnOS jest przeznaczony do rozwoju i testów, nie do produkcji. Trzymaj kopie ważnych danych także poza serwerem.

### Gdzie co zgłosić

- **Błąd** — [nowe zgłoszenie](../../issues/new/choose), formularz „Błąd / Bug”. Najpierw zajrzyj do [znanych problemów](KNOWN-ISSUES.md) i poszukaj, czy ktoś już tego nie zgłosił.
- **Pomysł** — [nowe zgłoszenie](../../issues/new/choose), formularz „Pomysł / Idea”, albo rozmowa w [Discussions](../../discussions), gdy chcesz go najpierw omówić.
- **Pytanie, pomoc, pokaz własnego serwera** — [Discussions](../../discussions).
- **Luka bezpieczeństwa — nigdy publicznie.** Zgłoś ją prywatnie: [„Report a vulnerability”](../../security/advisories/new) w tym repozytorium albo mailem na security@hexaturnos.org; więcej w [SECURITY.md](SECURITY.md).

### Plik zgłoszenia z panelu

Panel serwera przygotuje mały plik, który mówi nam najwięcej: wersje systemu i pakietów, sprzęt, to, co nie przeszło w ostatnim teście zgodności, i błędy z ostatnich 2 godzin — a przy „Zgłoś ten problem” od pół godziny przed sprawą. Nazwy serwera, kont, adresy, e-maile, klucze i numery seryjne dysków z niego znikają, a nazwy pul, maszyn, udziałów i aplikacji mają stałe zastępniki, np. `[pool-1]`.

1. **System → Stan systemu → „Zgłoś problem…”** — albo **„Zgłoś ten problem”** przy tym, czego dotyczy problem: przy alercie, nieudanym zadaniu, sprawdzeniu testu zgodności z błędem lub ostrzeżeniem albo nieudanej aktualizacji w Historii aktualizacji.
2. Dopisz, co robiłeś, zanim to się stało, i kliknij „Dołącz opis do pliku”.
3. Okno pokazuje **cały plik**, zanim go pobierzesz, i listę tego, co z niego usunięto: nazwę serwera, konta, adresy IP i MAC, e-maile, hasła, klucze, numery seryjne dysków oraz nazwy pul, maszyn, udziałów i aplikacji spoza katalogu (zastępniki). Nazwy aplikacji z katalogu zostają — przejrzyj plik przed wysłaniem.
4. „Pobierz plik” zapisuje plik, „Kopiuj opis” kopiuje krótki opis, a „Otwórz społeczność” otwiera tutaj formularz błędu z tytułem i wersją. Wklej opis i dołącz plik.

**Pełny stan systemu** („Dołącz pełny stan systemu” w tym samym oknie: cały raport testu zgodności z dziennikami i wszystkie błędy z ostatnich 24 godzin albo 7 dni) nie jest do publicznego zgłoszenia — nie dołączaj go tutaj. Gdy będziemy go potrzebować, poprosimy o niego w zgłoszeniu i powiemy, jak go wysłać prywatnie.

Serwer niczego nie wysyła sam — plik wysyłasz Ty. Na pytanie „Czy to może być luka bezpieczeństwa?” odpowiedz „Tak, może”, a okno poprowadzi do kontaktu bezpieczeństwa zamiast tutaj.

Nie wklejaj haseł, kluczy ani adresów swojego serwera.

## English

This repository collects HexaturnOS reports: bugs, ideas and questions. **There is no code here** — the system's code is closed, and this repository holds only reports and conversations.

HexaturnOS is meant for development and testing, not for production. Keep copies of important data outside the server too.

### Where to report what

- **A bug** — [a new report](../../issues/new/choose), the “Błąd / Bug” form. First look at the [known issues](KNOWN-ISSUES.md) and search whether somebody has already reported it.
- **An idea** — [a new report](../../issues/new/choose), the “Pomysł / Idea” form, or a conversation in [Discussions](../../discussions) when you want to talk it over first.
- **A question, help, showing your own server** — [Discussions](../../discussions).
- **A security vulnerability — never in public.** Report it privately: [“Report a vulnerability”](../../security/advisories/new) in this repository or by e-mail to security@hexaturnos.org; more in [SECURITY.md](SECURITY.md).

### The report file from the panel

Your server's panel makes a small file that tells us the most: the versions of the system and its packages, the hardware, what did not pass in the latest compatibility test and the errors of the last 2 hours — with “Report this problem”, from half an hour before the matter. The server's name, accounts, addresses, e-mails, keys and disks' serial numbers disappear from it, and the names of pools, machines, shares and applications get fixed stand-ins, e.g. `[pool-1]`.

1. **System → System state → “Report a problem…”** — or **“Report this problem”** next to what the problem is about: an alert, a failed task, a compatibility test check with an error or a warning, or a failed update in the Update history.
2. Add what you were doing before it happened and click “Add the description to the file”.
3. The window shows **the whole file** before you download it, and the list of what was removed from it: the server's name, accounts, IP and MAC addresses, e-mails, passwords, keys, disks' serial numbers and the names of pools, machines, shares and applications from outside the catalogue (stand-ins). The names of applications from the catalogue stay — review the file before you send it.
4. “Download the file” saves the file, “Copy the description” copies a short description, and “Open the community” opens the bug form here with the title and the version. Paste the description and attach the file.

**The full system state** (“Add the full system state” in the same window: the whole compatibility test report with its logs and every error of the last 24 hours or 7 days) is not for a public report — do not attach it here. When we need it, we ask for it in the report and say how to send it privately.

The server sends nothing by itself — you send the file. To “Could this be a security vulnerability?” answer “Yes, it may”, and the window leads to the security contact instead of here.

Do not paste passwords, keys or your server's addresses.
