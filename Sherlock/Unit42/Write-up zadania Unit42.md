
*Sysmon* to skrót od System Monitor i jedno z narzędzi z pakietu *Microsoft Sysinternals*. Jego rola sprowadza się do zapisywania w dzienniku zdarzeń Windows informacji o aktywności systemu. Mowa między innymi o uruchamianiu procesów, połączeniach sieciowych i operacjach na plikach. Do przeglądania i filtrowania tych zdarzeń służy **Event Viewer**. Aby go otworzyć, korzystamy ze skrótu `WIN + R` i wpisujemy `eventvwr.msc`.

## 1. Wczytanie dziennika zdarzeń

Uruchamiamy **Podgląd zdarzeń** poleceniem `eventvwr.msc` i otwieramy dziennik Sysmona dostarczony w zadaniu.

## 2. Utworzone pliki

Ustawiamy filtr na **Event ID `11`**, który rejestruje utworzenie lub nadpisanie pliku. Po odfiltrowaniu dziennika widzimy **`56` zdarzeń**:

![Filtrowanie dziennika po Event ID 11 i liczba zdarzeń](Images/image_1.png)

## 3. Uruchomienie złośliwego procesu

Filtrujemy dziennik po **Event ID `1`**, który rejestruje utworzenie procesu. Zdarzenie zawiera m.in. linię poleceń, skróty pliku oraz ścieżki procesu i jego procesu nadrzędnego. Dzięki temu możemy sprawdzić, jakie programy uruchomiono w systemie, i szukać podejrzanych procesów.

![Zdarzenie uruchomienia procesu Preventivo24.02.14.exe.exe](Images/image_2.png)

Procesem nadrzędnym jest `explorer.exe`. Sugeruje to ręczne uruchomienie pliku przez użytkownika, najprawdopodobniej dwuklikiem:

![Proces explorer.exe jako proces nadrzędny złośliwego programu](Images/image_3.png)

## 4. Źródło pobrania pliku

Sprawdzamy, z jakiej usługi chmurowej pobrano program, kto go pobrał i jakiej przeglądarki użył. Filtrujemy dziennik po **Event ID `22`**, który rejestruje zapytania DNS:

![Zapytanie DNS do domeny Dropboxa z procesu przeglądarki Firefox](Images/image_4.png)

Na screenie widzimy domenę `d.dropbox.com`, proces `firefox.exe` oraz konto `CyberJunkie`.

Następnie sprawdzamy **Event ID `15`**, który rejestruje utworzenie nazwanego strumienia danych pliku. W tym przypadku jest to alternatywny strumień danych **`Zone.Identifier`**:

![Strumień Zone.Identifier pobranego pliku z wartością ZoneId równą 3](Images/image_5.png)

Wartość **`ZoneId=3`** oznacza strefę Internet. W strumieniu widzimy też adresy `ReferrerUrl` i `HostUrl` wskazujące na Dropboxa. W połączeniu z zapytaniem DNS potwierdza to źródło pobrania pliku.

## 5. Zmiana czasu utworzenia pliku

Sprawdzamy ewentualne manipulacje metadanymi pliku. Filtrujemy dziennik po **Event ID `2`**, który rejestruje zmianę czasu utworzenia pliku przez proces:

![Zdarzenie zmiany czasu utworzenia pliku](Images/image_6.png)

## 6. Pliki utworzone przez program

Przeglądamy przykładowe pliki utworzone przez program:

![Przykładowe pliki utworzone przez złośliwy program](Images/image_7.png)

## 7. Zapytania DNS skryptu

Sprawdzamy, do jakich domen odwoływał się później skrypt:

![Domeny widoczne w zapytaniach DNS skryptu](Images/image_8.png)

## 8. Połączenia sieciowe

Sprawdzamy, z jakimi adresami IP łączył się złośliwy program. Filtrujemy dziennik po **Event ID `3`**, który rejestruje połączenia sieciowe:

![Połączenie wychodzące procesu Preventivo24.02.14.exe.exe](Images/image_9.png)

**Pola widoczne w zdarzeniu:**

- **`tcp`** (`Protocol`) - protokół transportowy użyty do połączenia.
- **`True`** (`Initiated`) - lokalny proces `Preventivo24.02.14.exe.exe` zainicjował połączenie wychodzące.
- **`False`** (`SourceIsIpv6`) - adres źródłowy jest adresem IPv4.
- **`172.17.79.132`** (`SourceIp`) - lokalny adres IP maszyny ofiary.
- **`-`** (`SourceHostname`) - brak nazwy hosta źródłowego w zdarzeniu.
- **`61177`** (`SourcePort`) - lokalny port efemeryczny, z którego wyszło połączenie.
- **`-`** (`SourcePortName`) - brak nazwy usługi dla portu źródłowego.
- **`False`** (`DestinationIsIpv6`) - adres docelowy jest adresem IPv4.
- **`93.184.216.34`** (`DestinationIp`) - zewnętrzny adres IP serwera, z którym połączył się malware (w tym przypadku jest to adres należący do `example.com`, często używany przez malware do sprawdzania połączenia z internetem).
- **`-`** (`DestinationHostname`) - brak nazwy hosta docelowego w zdarzeniu.
- **`80`** (`DestinationPort`) - port docelowy, standardowo używany przez HTTP.
- **`-`** (`DestinationPortName`) - brak nazwy usługi dla portu docelowego.

## 9. Ślady UltraVNC i sprawdzenie persystancji

Sprawdzamy, czy atakujący zostawił sobie furtkę i zastosował metodę persystancji, czyli utrzymania dostępu do systemu:

![Zmiana czasu utworzenia pliku konfiguracyjnego UltraVNC.ini](Images/image_10.png)

Na screenie widzimy zmianę czasu utworzenia pliku **`UltraVNC.ini`** przez złośliwy proces. Potwierdza to obecność konfiguracji UltraVNC, ale samo zdarzenie nie wystarcza do potwierdzenia uruchomienia programu ani mechanizmu persystancji.

**UltraVNC** to bezpłatne oprogramowanie open source dla Windows. Pozwala uzyskać zdalny dostęp do pulpitu i sterować myszą oraz klawiaturą komputera. Obsługuje też połączenia zwrotne (*reverse connection*), które mogą ułatwiać połączenie zza zapory, jeśli jej reguły pozwalają na taki ruch wychodzący. Program pozwala również współdzielić aktywną sesję bez wylogowywania użytkownika. Takie możliwości mogą zostać nadużyte do zdalnego sterowania zainfekowanym systemem.

Połączenie zwrotne (*reverse connection*) polega na tym, że serwer lub host docelowy, np. zainfekowany komputer, sam inicjuje połączenie wychodzące do klienta, w tym przypadku atakującego.

**Dokumentacja:** [Zdarzenia Sysmona](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#events), [strumień Zone.Identifier](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/6e3f7352-d11c-4d76-8c39-2516a9df36e8), [połączenia zwrotne UltraVNC](https://uvnc.com/docs/ultravnc-server/51-ultravnc-server-commandline-parameters.html).
