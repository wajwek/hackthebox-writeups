Na jednym z wewnętrznych serwerów deweloperskich w DevNotes.org zaobserwowano podejrzany ruch. Do analizy otrzymujemy logi serwera oraz zapis ruchu sieciowego z jego podsieci.

## 1. Sprawdzenie wersji PHP

Sprawdzamy wersję PHP działającą na serwerze:

![Wersja PHP w nagłówku odpowiedzi HTTP](Images/image_1.png)

Ustawiamy wyszukiwanie na `X-Powered-By`, co często pozwala nam ustalić wersję PHP. Tego nagłówka szukamy w odpowiedzi `HTTP`.

**Wersja PHP:** `8.4.26`

W tym momencie warto sprawdzić znane podatności tej wersji, co ułatwi nam stawianie hipotez:

![Przegląd informacji o podatnościach PHP 8.4.26](Images/image_2.png)

Przegląd od AI wskazuje na podatności **CVE-2026-109618** i **CVE-2026-109619**, obie z oceną `9,2/10`. Traktujemy to jako punkt wyjścia do analizy:

1. **Przygotowanie:** Zawieszone żądania `multipart` zajęły workery Apache, dzięki czemu kolejne istotne żądania trafiały do tego samego procesu.
2. **CVE-2026-109619 - wyciek adresu:** PHP użyło wskaźnika pozostałego po poprzednim żądaniu, co w tym scenariuszu pozwoliło ujawnić adres ze sterty tego procesu.
3. **CVE-2026-109618 - uszkodzenie pamięci:** Gdy PHP nie mogło przydzielić pamięci, przerwało obsługę żądania, a procedura sprzątania użyła częściowo przygotowanej struktury.
4. **Efekt łańcucha:** Ujawniony adres dostarczył informacji o pamięci workera, a wykorzystanie błędu pamięci pozwalało doprowadzić do zdalnego wykonania kodu z uprawnieniami tego procesu.

Format `multipart` pozwala wysłać w jednym żądaniu wiele niezależnych pól formularza i plików. Atakujący wykorzystuje je do kontrolowania sterty `Zend`:

- jednymi polami zapełnia pamięć, by wywołać kontrolowany błąd braku pamięci (OOM) w określonym momencie,
- w kolejnym żądaniu innymi polami `multipart` wstrzykuje surowe bajty, w tym sfałszowane struktury `HashTable` i wskaźniki na funkcje, w miejsce po zwolnionej pamięci.

## 2. Pierwsze podejrzane żądanie

Przy analizie pliku `access.log` widzimy wiele żądań `POST` do `index.php`, co pasuje do potencjalnych działań adwersarza związanych z próbą zajęcia workerów:

![Seria podejrzanych żądań POST w access.log](Images/image_3.png)

Żądania pojawiają się w bardzo krótkim czasie i pochodzą z jednego adresu IP. Rozmiar odpowiedzi wynosi `0`, co może pasować do zawieszonych połączeń, np. gdy serwer czeka na komplet danych od użytkownika. Sam rozmiar odpowiedzi nie potwierdza jednak przyczyny.

Wpisy w logu nie są ułożone chronologicznie, więc najpierw je sortujemy:

![Sortowanie wpisów access.log według czasu](Images/image_4.png)

Dzięki temu możemy ustalić czas pierwszego podejrzanego żądania:

![Najwcześniejsze podejrzane żądanie po posortowaniu logu](Images/image_5.png)

**Czas pierwszego podejrzanego żądania:** `2026-10-28 08:42:52`

## 3. Separator boundary w żądaniach multipart

Korelujemy wpisy z drugiego pliku, `error.log`, według czasu i ustalamy szczegóły potencjalnego ataku:

![Wartość boundary w nagłówku Content-Type](Images/image_6.png)

`boundary`, w zaznaczonym polu równy **`ZZZZZZZZZZZZ`**, to znacznik rozdzielający części jednego żądania HTTP. Na przykład gdy formularz wysyła nazwę użytkownika i plik, obie rzeczy mogą trafić do serwera w jednym żądaniu `POST`, oddzielone ustalonym separatorem. Charakterystyczna wartość `boundary` może pomóc rozpoznać dany exploit.

Kiedy atakujący wysyła żądanie `multipart/form-data` zawierające pole `PHP_SESSION_UPLOAD_PROGRESS`, PHP zaczyna je przetwarzać jeszcze przed uruchomieniem kodu aplikacji, podczas parsowania żądania w warstwie C. Mechanizm śledzenia postępu przesyłania plików (`session.upload_progress`) przydziela wtedy struktury pamięci. W analizowanym scenariuszu przekroczenie limitu pamięci na tym etapie wiąże się z dalszym przebiegiem ataku.

## 4. Liczba zajętych workerów

Ustalamy, ile workerów zajął atakujący:

![Liczba żądań odpowiadających zajęciu workerów Apache](Images/image_7.png)

Atakujący zajął **`149` workerów** zawieszonymi połączeniami.

## 5. Identyfikacja wykorzystanych podatności

Mamy już mocne dowody na to, że atakujący wykorzystuje podatności **CVE-2026-109618** oraz **CVE-2026-109619**, aby osiągnąć **RCE** (*Remote Code Execution*), czyli zdalne wykonanie kodu. Analizowany łańcuch jest określany jako `php2shell`.

## 6. Limit pamięci i błąd OOM

Exploit wykorzystał błąd braku pamięci, czyli **OOM** (*Out of Memory*), który wiązał się z wywołaniem funkcji `longjmp`.

![Komunikat o wyczerpaniu limitu pamięci PHP](Images/image_8.png)

**Limit pamięci przekroczony przez atakującego:** `134217728` bajtów.

## 7. Wyciek informacji w ciasteczku PHPSESSID

Znajdujemy ciasteczko, w którym wyciekły adresy sterty:

![Dane ujawnione w ciasteczku PHPSESSID](Images/image_9.png)

Ciasteczko `PHPSESSID` jest nienaturalnie duże: ma aż **`773518` bajtów**. W analizowanym scenariuszu wynika to z manipulacji wartością `len`, przez co w ciasteczku znalazły się informacje o stercie.

## 8. Ślady zdalnego wykonywania poleceń

Sprawdzamy, kiedy w przechwyconym ruchu pojawiły się ślady zdalnego wykonywania poleceń:

![Pakiety zawierające www-data w analizowanym przedziale czasu](Images/image_10.png)

Filtrujemy ruch w ustalonym wcześniej oknie czasowym. Wiemy, że atakujący zaczął zajmować workery o godz. 08:42, więc skupiamy się na kolejnych minutach. Dodatkowo korzystamy z filtra `tcp contains "www-data"`, który wyszukuje pakiety zawierające ciąg `www-data`, czyli nazwę użytkownika serwera widoczną w przechwyconej sesji.

Pierwszy pasujący pakiet na screenie ma czas **`2026-10-28 08:43:02,458047 UTC`**.

## 9. Porty połączenia zwrotnego

Sprawdzamy, na jakich portach zestawiono połączenie:

![Porty źródłowy i docelowy połączenia zwrotnego](Images/image_11.png)

- **Port docelowy po stronie atakującego:** `4444`
- **Port źródłowy po stronie serwera:** `55914`

## 10. Polecenia wykonane przez atakującego

Ustalamy, jakie polecenia wprowadził adwersarz:

![Polecenia rozpoznania systemu widoczne w sesji](Images/image_12.png)

![Wyszukiwanie plików baz danych i dalsze polecenia](Images/image_13.png)

Widzimy przeszukanie całego drzewa katalogowego `/` pod kątem baz danych. Intencją atakującego może być eksfiltracja bazy danych.

## 11. Późniejsza awaria procesu

Sprawdzamy błędy procesu w `error.log`, wyszukując frazę `Segmentation fault (11)`:

![Awaria procesu z komunikatem Segmentation fault o 08:47:42](Images/image_14.png)

Screen pokazuje awarię o **`08:47:42`**, czyli późniejszą niż pierwszy widoczny ślad wykonywania poleceń. `Segmentation fault` oznacza błąd dostępu do pamięci, więc sam ten komunikat nie potwierdza OOM. Na podstawie tego zrzutu nie możemy ustalić czasu drugiego wyczerpania limitu pamięci.

## 12. Techniczny łańcuch ataku

### Faza 0: Przygotowanie i rozpoznanie

1. **Identyfikacja celu i weryfikacja warunków wstępnych**: Potwierdzenie, że serwer działa na Apache z mod_php w trybie prefork (nie PHP-FPM, który zabija proces potomny przy błędzie OOM, gubiąc stan szczątkowy). Konieczna jest również znajomość wersji PHP oraz architektury (x86_64/aarch64), aby dobrać poprawne offsety symboli `zif_system` i `zval_ptr_dtor` z `libphp.so`.
   
2. **Pozyskanie offsetów z lokalnego pliku binarnego**: Atakujący pobiera odpowiadający wersji celu plik `libphp.so` i odczytuje z niego przesunięcia (offsety) funkcji `zif_system` oraz `ZVAL_PTR_DTOR` względem bazy biblioteki. Są to wartości stałe dla danego builda, niezależne od ASLR.

### Faza 1: Zajęcie workerów (wymuszenie kolizji)

3. **Wysłanie serii żądań zawieszenia (stalled requests)**: Atakujący otwiera wiele połączeń HTTP i wysyła nagłówki żądań `multipart/form-data` z dużym `Content-Length`, ale **nie wysyła pełnego ciała żądania**, pozostawiając połączenia w stanie półotwartym. Apache przydziela każdemu z nich osobny proces potomny (worker), który czeka na resztę danych.
   
4. **Wyczerpanie puli workerów**: Celem jest zajęcie **wszystkich pozostałych** workerów poza jednym, który będzie użyty do ataku. Dzięki temu możemy przewidzieć, gdzie trafi nasze żądanie.

### Faza 2: Żądanie A - Wywołanie OOM (utworzenie wiszącego wskaźnika)

5. **Konstrukcja żądania A (multipart z `PHP_SESSION_UPLOAD_PROGRESS`)**: Wysyłane jest żądanie POST zawierające pole `PHP_SESSION_UPLOAD_PROGRESS` (włączające śledzenie postępu przesyłania sesji) oraz dużą liczbę pól, które podczas parsowania przez PHP powodują gwałtowny wzrost zużycia pamięci (np. głęboko zagnieżdżone nazwy pól, wiele pustych kontrolek plików).
   
6. **OOM podczas parsowania i `longjmp()`**: Gdy alokacja pamięci przekroczy `memory_limit`, PHP wywołuje `zend_bailout()` → `longjmp()`, które **przerywa przetwarzanie żądania** i pomija normalne czyszczenie (w tym `php_request_shutdown`). Wywołanie wspomnianego OOM jest kluczowe, ponieważ potem otrzymamy dostęp do tej samej pamięci (wiszący wskaźnik po `longjump`) po wysłaniu odpowiedniej ilości danych (zostanie nam przydzielony zwolniony slot ten sam co w żądaniu A)
   
7. **Pozostawienie wiszącego wskaźnika sesji**: W wyniku pominięcia czyszczenia globalny wskaźnik `PS(http_session_vars)` (oraz ewentualnie `PS(id)`) **nie zostaje wyzerowany** i nadal wskazuje na pamięć, która została zwolniona, ale nie usunięta. Proces roboczy mod_php **nie kończy się** po tym błędzie, więc ten „zatruty" stan pozostaje w pamięci procesu.

### Faza 3: Żądanie B - Etap 1: Wyciek adresu bazy sterty (Zend MM chunk base)

8. **Wysłanie żądania B (konsument - pierwszy wyciek)**: Kolejne żądanie trafia do **tego samego workera** (dzięki zajęciu innych w Fazie 1). Jego dane zajmują zwolniony obszar pamięci, tworząc **sfałszowany `zend_string`** z nadmiernie dużym polem `len` (np. 4096 co spowoduje wyjście poza przewidziany slot dzięki czemu będziemy mogli potem ustalić adres całego chunka).
   
9. **Odczyt poza granicami przy generowaniu Cookie**: PHP, generując nagłówek `Set-Cookie` dla sesji, wywołuje `php_url_encode()` na wiszącym wskaźniku `PS(id)`. Funkcja ta ufa polu `len` ze sfałszowanej struktury i odczytuje znacząco więcej bajtów, niż wynosi rzeczywisty rozmiar bloku.
   
10. **Wyciek w nagłówku `Set-Cookie`**: Nadmiarowe bajty (sąsiednia pamięć sterty, wychodzimy poza nasz slot) zostają zakodowane w URL i umieszczone w odpowiedzi `Set-Cookie: PHPSESSID=...`, ujawniając atakującemu **adres bazowy chunka Zend MM** (adres wyrównany do 2 MB). Na podstawie tych ujawnionych adresów atakujący **oblicza**, gdzie znajduje się chunk.

### Faza 4: Etap 2 - Wyciek adresu bazy libphp (kod)

11. **Przygotowanie drugiego żądania OOM (A2)**: Atakujący ponownie wywołuje OOM (podobnie jak w kroku 5-7), aby **ponownie zawiesić (odświeżyć)** wiszący wskaźnik `PS(id)` i umożliwić precyzyjne umieszczenie kolejnej struktury (o odpowiedniej wielkości, aby otrzymać slot o wymaganym rozmiarze, np. 56-bajtowy dla fałszywej HashTable).

12. **Umieszczenie struktury HashTable (etap 2 - wyciek adresu libphp)**: W żądaniu trafiającym do tego samego workera atakujący wysyła dane o **rozmiarze dopasowanym do zwolnionego slotu** (np. 56 bajtów). Dane te powodują, że PHP podczas parsowania multipart **tworzy prawdziwą strukturę `HashTable`**, która zajmuje ten slot. PHP **samo inicjalizuje** jej pole `pDestructor` i wypełnia je prawdziwym adresem funkcji `ZVAL_PTR_DTOR` z `libphp.so`. Atakujący **nie wpisuje tego adresu ręcznie** - jedynie precyzyjnie aranżuje rozmiar i układ danych, aby to pole `pDestructor` (z prawdziwym adresem) znalazło się dokładnie w pozycji, która zostanie ujawniona w `Set-Cookie` podczas odczytu poza granicami.

13. **Wyrównanie i odczyt `pDestructor`**: Dzięki znajomości bazy sterty z kroku 10 atakujący precyzyjnie pozycjonuje tę fałszywą strukturę tak, aby odczyt poza granicami (wywołany długim `len` z `PS(id)`) objął pole `pDestructor` (chcemy trafić w `PS(id)+0x18`). W Cookie wycieka **adres funkcji `ZVAL_PTR_DTOR`**.

14. **Obliczenie bazy libphp**: Atakujący odejmuje znane przesunięcie `ZVAL_PTR_DTOR` (z kroku 2) od wyciekłego adresu, otrzymując **adres bazowy biblioteki `libphp.so`** w pamięci procesu.

### Faza 5: Etap 3 - Wykonanie kodu (RCE)

15. **Obliczenie adresu `zif_system`**: Mając bazę libphp (krok 14) i znane przesunięcie `zif_system` (krok 2), atakujący oblicza dokładny adres funkcji `zif_system` w pamięci procesu.

16. **Skonstruowanie końcowego ładunku**: Atakujący wysyła żądanie, którego dane tworzą **sfabrykowaną strukturę `HashTable` + `execute_data`**, umieszczoną w zwolnionym obszarze pamięci, na który wskazuje wiszący `PS(http_session_vars)`. W tej strukturze pole `pDestructor` zostaje ustawione na **obliczony adres `zif_system`**, a argument (np. polecenie `cat /etc/passwd`) jest osadzony w odpowiednim miejscu struktury

17. **Wywołanie destruktora przez proces sprzątający**: Gdy proces roboczy PHP kończy przetwarzanie żądania i przechodzi do fazy sprzątania (`RSHUTDOWN`), napotyka wiszący wskaźnik `PS(http_session_vars)`. Podąża za nim do sfabrykowanej struktury i wywołuje `pDestructor`.

18. **Wykonanie polecenia**: Ponieważ `pDestructor` wskazuje na `zif_system`, PHP wywołuje tę funkcję C z argumentem kontrolowanym przez atakującego. Polecenie systemowe zostaje wykonane z uprawnieniami użytkownika `www-data` (lub innego użytkownika SAPI).

19. **Opcjonalnie: Utrwalenie dostępu**: W niektórych wariantach zamiast bezpośredniego `zif_system` atakujący wykorzystuje mechanizm do zapisania webshella na dysku (np. poprzez nadpisanie `auto_prepend_file` w `.htaccess` lub zapis pliku sesji), co pozwala na późniejsze wielokrotne wykonywanie poleceń bez powtarzania całego łańcucha.
