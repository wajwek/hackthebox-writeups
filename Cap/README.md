# Cap — write-up maszyny

## 1. Skanowanie portów

**Zaczynamy od rekonesansu dostarczonej maszyny** - skanujemy porty z pomocą `nmap`.

**Komenda:** `nmap -Av 10.129.224.3`

- `A` sprawdza:
  - rodzaj systemu operacyjnego
  - wersję usługi
  - korzysta z wbudowanych skryptów do wydobycia większej ilości informacji np. tytuły stron www
  - używa `traceroute`, aby prześledzieć trasy pakietów
- `v` - równolegle wypisuje informacje na ekran (większą ilość niż standardowo), dzięki temu możemy zacząć działać przed końcem skanowania jeśli już udało się coś ustalić

**Wynik skanowania**:

![Wynik skanowania nmap z otwartymi portami FTP, SSH i HTTP](Images/Pasted%20image%2020261202140247.png)

**Otwarte porty:**

- `21` - FTP
- `22` - SSH
- `80` - HTTP

## 2. Przegląd strony HTTP

**Przejrzenie wystawione zawartości strony HTTP** (otwarty port `80`)

1. **Rekonesans strony internetowej:**

   ![Strona główna aplikacji Security Dashboard](Images/Pasted%20image%2020261202140900.png)

2. **W jednej z zakładek na stronie znajdujemy zawartość do pobrania:**

   ![Pobieranie pliku PCAP z zakładki Security Snapshot](Images/Pasted%20image%2020261202185531.png)

## 3. Sprawdzenie pobranego pliku PCAP

**Pobrany plik ma rozszerzenie `pcap`**, więc używamy programu *wireshark* do analizy. Pobrany plik niestety jest pusty, zawiera jedynie `24` bajty - czyli tyle co standardowy nagłówek pliku `pcap`.  Jednak zauważamy, że pobrany plik ma związek z numerem podanym na końcu `url`.

![Pusty plik PCAP o rozmiarze 24 bajtów](Images/Pasted%20image%2020261202190106.png)

## 4. Wykorzystanie podatności IDOR

Wykorzystujemy podatność **IDOR** (_Insecure Direct Object Reference_), polegającą na braku weryfikacji uprawnień po stronie serwera podczas odwoływania się do obiektów za pomocą identyfikatorów przesyłanych przez użytkownika. Zmieniamy numer z końca `url` w pasku wyszukiwania z `1` na `0` (co odpowiada identyfikatorowi użytkownika `root` w systemie Linux), dzięki temu możemy pobrać inny plik:

![Zmiana identyfikatora na 0 i pobranie niepustego pliku PCAP](Images/Pasted%20image%2020261202190911.png)

Dodatkowo widzimy, że w porównaniu do ostatniego, plik `pcap` nie jest pusty, ponieważ zawiera `9,7` KB.

## 5. Analiza pliku w Wiresharku

**Analizujemy plik** w programie *wireshark*:

![Transmisja FTP w Wiresharku zawierająca dane logowania do laboratorium](Images/Pasted%20image%2020261202191539.png)

W pliku `0.pcap` wykrywamy wykorzystanie protokołu **FTP** (*File Transfer Protocol*), dzięki temu jesteśmy w stanie ustalić dane logowanie, które użytkownik `nathan` użył, aby skorzystać z usługi (pamiętamy, że wstępnie `nmap` wykrył m.in. otwarty port 21 czyli właśnie FTP).

**Login:** `nathan`  
**Hasło:** `Buck3tH4TF0RM3!`

## 6. Logowanie przez SSH

Wykorzystujemy dane logowania pozyskane z wykorzystanej podatności **IDOR** oraz pliku `pcap` zawierającego transmisję **FTP** z ostatnim z 3 otwartych portów, czyli **SSH** (*Secure Shell*) na porcie `22`:

![Udane logowanie SSH na konto nathan](Images/Pasted%20image%2020261202192848.png)

Udało nam się zalogować jako `nathan` z użyciem hasła znalezionego w transmisji **FTP**.

## 7. Flaga użytkownika

**Udaje nam się zdobyć flagę użytkownika:**

![Odczyt flagi użytkownika z pliku user.txt](Images/Pasted%20image%2020261202193343.png)

## 8. Sprawdzenie uprawnień plików

Sprawdzamy czy nasz użytkownik posiada jakieś **niestandardowe uprawnienia do plików w systemie**, w tym celu wykorzystamy `getcap` (skrót od *get capabilities*) z flagą `r` czyli rekurencyjnie po wszystkich katalogach pod katalogiem głównym `/`, błędy lub nieudane próby przekierowujemy do kosza `2>/dev/null`:

![Wynik getcap ze zwiększonymi uprawnieniami interpretera Python](Images/Pasted%20image%2020261202193759.png)

**Udaje nam się znaleźć zwiększone uprawnienia do interpretera Pythona:**

- `cap_setuid` - dzięki temu proces może sobie przypisać dowolny identyfikator (np. `0` czyli poziom konta `root`)
- `cap_net_bind_service` - proces ma pełny dostęp do zaufanych portów z zakresu 0 - 1023 (np. może wystawić własną fałszywą stronę na porcie `80`)
- `+e` (_Effective_) - uprawnienia są aktywne od razu w momencie uruchomienia Pythona
- `+i` (_Permitted_) - proces ma prawo z nich korzystać
- `+p` (_Inheritable_) - uprawnienia mogą być dziedziczone przez procesy potomne

## 9. Eskalacja uprawnień

Wykorzystujemy znalezione niestandardowe uprawnienia dla Pythona, konkretnie `setuid`, co pozwoli nam na **eskalację uprawnień**. W tym celu piszemy prosty skrypt w Pythonie:

![Skrypt Python ustawiający UID na 0 i uruchamiający bash](Images/Pasted%20image%2020261202200911.png)

**Komendy:**

- `import os` - pobiera funkcje lokalnego systemu operacyjnego
- `setuid(0)` - ustawiamy `uid` procesu na `0`, dzięki czemu mamy wszelkie dostępne uprawnienia
- `system(/bin/bash)` - uruchamiamy podpowłokę z dziedziczonymi uprawnieniami konta `root`

**Wykonujemy skrypt:**

![Potwierdzenie uprawnień root i procesu bash](Images/Pasted%20image%2020261202201932.png)

Udało nam się uruchomić podpowłokę `bash` (`PID`: `12296`) z użyciem konta `root` (`uid`: `0`)

## 10. Flaga roota

**Wykorzystujemy dostęp do konta `root`**, aby zlokalizować flagę i zrootować maszynę (znaleźć flagę `root-a`):

![Odnalezienie i odczyt flagi root](Images/Pasted%20image%2020261202203342.png)
