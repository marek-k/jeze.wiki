#### 1. Logi z części _backendowej_ systemu są rejestrowane w ELK (`Elasticsearch / Logstash / Kibana`).

##### Uzasadnienie
> **Pozwala wyszukać informacje oraz błędy systemu pomiędzy maszynami, umożliwia stworzenie raportów obrazujących ogólny, globalny stan zdrowia systemu i zmian w czasie.**

##### Sposób weryfikacji
*  Dostępność logów w [`Kibanie`](https://kibana.pracuj.pl) w trakcie testów na środowisku **`BETA`.**

##### Kryteria akceptacji
-  Logi z systemu pojawiają się w rezultatach wyszukiwania logów w [`Kibanie`](https://kibana.pracuj.pl) lub na dashboardzie.
##### Kogo poprosić o pomoc w razie wątpliwości?
- Kibaną administruje zespół DevOps (devops@pracuj.pl)
##### Jak możemy to zweryfikować?
- Logi w Kibanie powinny być dostępne w trakcie testów na środowisku BETA. Zespół może pokazać np. na Review sprintu logi w zakładce discovery w Kibanie

***

#### 2. System (aplikacja) używa tylko instancji `RabbitMQ` utrzymywanych przez _Zespół Wsparcia_, dedykowanych dla danego środowiska (`DEV`, `BETA`, `PROD`). Konsumpcja zdarzeń jest realizowana przez `HAProxy`, a publikowanie odbywa się albo przez lokalną instancję `RabbitMQ` albo przez `HAProxy`. 

##### Uzasadnienie
> **Zwiększa poziom `Continuity of Business` poprzez zmniejszenie zależności od pojedynczej maszyny.**

##### Sposób weryfikacji
*  Sprawdzenie w [`Octopus`](https://octopus2.pracuj.pl) konfiguracji `deploymentu` dla danego systemu (aplikacji).

##### Kryteria akceptacji
*  _`Zespół wsparcia`_ potwierdził poprawność tej konfiguracji.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół wsparcia

##### Jak możemy to zweryfikować?
* Sprawdzenie w Octopus konfiguracji deploymentu dla danego systemu (aplikacji) wykonana przez Zespół Wsparcia.
* Min tydzień przed planowanym deployem mail do zespołu wsparcia (team.mightandmagic@pracuj.pl) z linkiem lub nazwą projektu w octopusie.

##### Ile czasu zajmuje weryfikacja?
Ok. 5 dni roboczych

_**Komentarz:** Trzeba ustalić, która instancja `RabbitMQ` ma być dedykowana dla środowiska `DEV`._

***

#### 3. _Consumery_ (aplikacje konsumujące zdarzenia) są hostowane w osobnych procesach niezależnie od `IIS`.

##### Uzasadnienie
> **Zwiększa stabilność i wydajność aplikacji hostowanej w `IIS`. Zapobiegamy wykorzystywaniu wątków z puli aplikacji na potrzeby inne niż obsługa żądań HTTP.**

##### Sposób weryfikacji
*  Sprawdzenie konfiguracji biblioteki [`Juno (EventStream)`](https://github.com/GrupaPracuj/juno) w kodzie aplikacji.

##### Kryteria akceptacji
*  _`Zespół`_ potwierdził, że konfiguracja jest właściwa.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Architektów

##### Jak możemy to zweryfikować?
Sprawdzenie konfiguracji biblioteki Juno (EventStream) w kodzie aplikacji.

***

#### 4. System używa wspólnego mechanizmu uwierzytelniania i autoryzacji – `Heimdallr`. Jeżeli system wymaga autoryzacji, to jest ona oparta na `claim'ach`. W wyjątkowych sytuacjach dopuszczalny jest brak uwierzytelniania.

##### Uzasadnienie
> **Sposób identyfikacji oraz nadawania i sprawdzania uprawnień jest spójny pomiędzy systemami, co umożliwia przekazywanie identyfikatorów zalogowanych użytkowników zgodnie ze standardem. Posiadamy jedno miejsce (logicznie) zarządzania uprawnieniami.**

##### Sposób weryfikacji
*  Sprawdzenie w konfiguracji `deploymentu` adresu do `Heimdallr'a`.
*  Dla nowego systemu sprawdzenie w konfiguracji `Heimdallr'a`, czy został skonfigurowany nowy klient.
*  Weryfikacja w kodzie aplikacji, czy nie ma autoryzacji opartej na `scope'ach`.

##### Kryteria akceptacji
*  _`Zespół wsparcia`_ potwierdził poprawność tej konfiguracji.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia

##### Jak możemy to zweryfikować?
* Sprawdzenie w konfiguracji deploymentu adresu do Heimdallr&#39;a.
* Dla nowego systemu sprawdzenie w konfiguracji Heimdallr&#39;a, czy został skonfigurowany nowy klient.
* Weryfikacja w kodzie aplikacji, czy nie ma autoryzacji opartej na scope&#39;ach.
* Min. tydzień przed planowanym deployem mail do zespołu wsparcia (team.mightandmagic@pracuj.pl) z linkiem do repo w których ta konfiguracja i użycie Heimdallra się znajduje
##### Ile czasu zajmuje weryfikacja?
5 dni roboczych
***

#### 5. Proces budowania i `deploymentu` jest w pełni automatyczny w oparciu o [`TeamCity`](https://teamcity.pracuj.pl), [`Octopus`](https://octopus2.pracuj.pl), `Jenkins` i nie wymaga ręcznych akcji ani nie wymaga dostępu (np. logowanie się poprzez `RDP` czy `ssh`) do środowiska produkcyjnego.

##### Uzasadnienie
> **Znacząco usprawnia i skraca proces dostarczania funkcjonalności do użytkowników końcowych. Podnosi stabilność procesu wdrożenia, przewidywalny rezultat.**

##### Sposób weryfikacji
*  Test procesu wdrożenia na środowisko inne niż `DEV`.

##### Kryteria akceptacji
*  Test procesu odbywa się w pełni automatycznie (bez potrzeby ręcznej interwencji) od momentu uruchomienia procesu wdrożenia do dostarczenia zmiany na środowisko.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół DevOps

##### Jak możemy to zweryfikować?
Zespół pokazuje wdrożenie na betę lub prod przy użyciu narzędzia np. Octopus, bez  konieczności logowania np. na zdalny pulpit

_**Komentarz:** Wyjątek stanowią: a) wdrażanie pracuj.pl, b) wyłączanie czujek w [`CheckMK`](https://checkmk.k2.pl) podczas wdrażania, c) wgrywanie certyfikatów przy pierwszym wdrożeniu na host dla usług odpytywanych przez aplikację mobilną, które wymagają pewnych manualnych interwencji._

***

#### 6. System jest skalowalny horyzontalnie. Działają przynajmniej _2_ instancje systemu na różnych hostach, dotyczy to zarówno _WebApi_ jak i _Consumerów_. Instancje _WebApi_ są gotowe by działać za `HAProxy`. Wszystkie systemy _WebApi_ są zarejestrowane w `Consulu`.

##### Uzasadnienie
> **Zwiększa poziom` Continuity of Business`. Zapewnia stabilne działanie przy wzroście obciążenia systemu.**

##### Sposób weryfikacji
*  Sprawdzenie konfiguracji `deploymentu`. 
*  Testy systemu z działającymi przynajmniej dwiema instancjami.
*  Sprawdzenie listy usług w `Consulu` (dla usług rejestrowanych w `Consulu`).

##### Kryteria akceptacji
*  _`Zespół`_ potwierdza, że konfiguracja `deploymentu` wdraża przynajmniej dwie instancje usług.
*  System działa przy uruchomionych przynajmniej dwóch instancjach.
*  `Consul` (dla usług rejestrowanych w `Consulu`) wskazuje przynajmniej dwa adresy instancji występujących pod tą samą nazwą usługi.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Architektów lub Managerowie Programistów.

##### Jak możemy to zweryfikować?
* Sprawdzenie konfiguracji deploymentu.
* Testy systemu z działającymi przynajmniej dwiema instancjami.
* Sprawdzenie listy usług w Consulu (dla usług rejestrowanych w Consulu).

_**Komentarz:** Do `best practice` warto dodać informacje o tym jakie `custom checki` definiować w `Consulu`._

***

#### 7. System zapewnia ciągłość działania usług np. poprzez redundancję komponentów hostowanych na różnych hostach w trybie `active-active`, brak `sticky session`. Ciągłość działania jest zapewniona także podczas `deploymentu`.

##### Uzasadnienie
> **Zwiększa poziom `Continuity of Business`. Zapewnia stabilne działanie w wypadku awarii jednego z hostów.**

##### Sposób weryfikacji
*  Sprawdzenie konfiguracji `deploymentu`.
*  Test symulujący awarię/wyłączenie jednej instancji usługi.
*  Sprawdzenie listy usług w `Consulu` (dla usług rejestrowanych w `Consulu`).*

##### Kryteria akceptacji
* _`Zespół wsparcia`_ potwierdza, że konfiguracja `deploymentu` wdraża przynajmniej dwie instancje usług.
*  System działa przy wyłączonej jednej instancji usługi.
* `Consul` (dla usług rejestrowanych w `Consulu`) wskazuje przynajmniej dwa adresy instancji występujących pod ta samą nazwą usługi.*

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia

##### Jak możemy to zweryfikować?
* Sprawdzenie konfiguracji deploymentu.
* Test symulujący awarię/wyłączenie jednej instancji usługi.
* Sprawdzenie listy usług w Consulu (dla usług rejestrowanych w Consulu).
* Min. tydzień przed planowanym deployem mail do zespołu wsparcia (team.mightandmagic@pracuj.pl) z linkiem  lub nazwą projektu w Octopusie.

##### Ile czasu zajmuje weryfikacja?
Ok. 5 dni roboczych

***

#### 8. Hosty i ich zasoby typu zużycie procesora, zajętość pamięci, zajętość dysku, stan podstawowych procesów są administrowane i monitorowane przez K2.

##### Uzasadnienie
> **Zapewnienie, że system operacyjny i jego zasoby są administrowane oraz monitorowane. Zespół może się skoncentrować na zadaniach programistyczno - devops'owych.**

##### Sposób weryfikacji
*  Sprawdzenie odpowiednich czujek na [`CheckMK`](https://checkmk.k2.pl).

##### Kryteria akceptacji
*  Czujki na [`CheckMK`](https://checkmk.k2.pl) prezentują stan zasobów hosta.
*  `Product owner` potwierdza z _`Zespołem Devops`_, że host został przekazany do administracji do K2.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół DevOps

##### Jak możemy to zweryfikować?
* Sprawdzenie odpowiednich czujek na CheckMK.
* Min. tydzień przed planowanym deployem mail do devops@pracuj.pl z nazwą hosta i listą podstawowych procesów które powinny być monitorowane.

_**Komentarz:** W `best practice` warto umieścić potrzebę definiowania polityki retencji dla plików z logami oraz aktualizowanie procedury czyszczenia dysku dla K2._

***

#### 9. Systemy zlokalizowane w jednym centrum danych komunikują się między sobą protokołem `HTTP` (nie `HTTPS`), a także nie komunikują się za pomocą interfejsów publicznych przez sieć Internet. Usługi udostępnione do Internetu są dostępne z zewnątrz po `HTTPS`.

##### Uzasadnienie
> **Unikamy dodatkowego narzutu związanego z zarządzaniem certyfikatami, unikamy dodatkowej złożoności w tworzeniu i konfiguracji środowisk. Bezpieczeństwo powinno być zapewnione na poziomie sieciowym.**

##### Sposób weryfikacji
*  Sprawdzenie adresów usług w kodzie i konfiguracji systemu.
*  Weryfikacja `bindingów HTTP`, czy są ograniczone do prywatnego interfejsu sieciowego.

##### Kryteria akceptacji
*  W kodzie jak i w konfiguracji nie znaleziono protokołu `HTTPS` w adresach usług.

### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia, Managerowie Programistów.

##### Jak możemy to zweryfikować?
* Sprawdzenie adresów usług w kodzie i konfiguracji systemu.
* Weryfikacja bindingów HTTP, czy są ograniczone do prywatnego interfejsu sieciowego.

##### Ile czasu zajmuje weryfikacja?
5 dni roboczych

***

#### 10. Systemy do komunikacji po `http` wykorzystują adresy dostarczone przez `Consula` lub `HaProxy`. Systemy nie używają wpisów w plikach `hosts` do rozwiązywania adresów.

##### Uzasadnienie
> **Możliwość łatwiejszego tworzenia środowisk. Wszelkie rekonfiguracje (np. zmiana adresacji), migracje między centrami danych są łatwiejsze do wdrożenia.**

##### Sposób weryfikacji
*  Uruchomienie usługi nie wymaga modyfikacji pliku `hosts`.
*  Sprawdzenie w kodzie i konfiguracji, czy nie ma adresów do hostów lub adresów IP.

##### Kryteria akceptacji
*  Zespół potwierdził, że tak jest.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia, Architekci, Managerowie Programistów.

##### Jak możemy to zweryfikować?
Uruchomienie usługi nie wymaga modyfikacji pliku hosts.
Sprawdzenie w kodzie i konfiguracji, czy nie ma adresów do hostów lub adresów IP.

##### Ile czasu zajmuje weryfikacja?
1 dzień roboczy

***

#### 11. Działanie komponentów (`onlineowych` i `batchowych`) jest sprawdzane po `deploymencie` przy użyciu [smoke testów](https://en.wikipedia.org/wiki/Smoke_testing_(software)).

##### Uzasadnienie
> **Zapewnienie odpowiednio wysokiej jakości dostarczanych systemów. Większa efektywność testów funkcjonalnych.**

##### Sposób weryfikacji
*  Lista `smoke testów` przygotowanych przez zespół.

##### Kryteria akceptacji
*  Wynik przeprowadzonych testów.

***

#### 12. Zespół jest w stanie zmienić wszystkie poświadczenia systemu (nie dotyczy poświadczeń użytkowników) w tym `client secret` we współpracy z Zespołem Wsparcia w przeciągu 60 minut. Żadne hasła dostępowe ani dane wrażliwe nie mogą być przechowywane w kodzie źródłowym w repozytorium (z wyjątkiem poświadczeń na środowisko `DEV`), w logach. Poświadczenia nie mogą być dostępne/ulokowane w aplikacjach działających na urządzeniach użytkowników. Poświadczenia powinny się znajdować w `Octopus` i muszą być zamaskowane. Na środowiskach `DEV-owych` mogą być tylko poświadczenia `DEV-owe`.

##### Uzasadnienie
> **Zapewnienie bezpieczeństwa, możliwość szybkiej zmiany poświadczeń w przypadku ich skompromitowania.**

##### Sposób weryfikacji
*  Dla każdej nowej aplikacji zmieniamy poświadczenia po miesiącu czasu od jej uruchomienia na produkcji.

##### Kryteria akceptacji
*  Zmiana poświadczeń nie zajęła więcej niż wskazana wyżej ilość minut, nie wymagała przebudowania źródeł.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia

##### Jak możemy to zweryfikować?
Dla każdej nowej aplikacji zmieniamy poświadczenia po miesiącu czasu od jej uruchomienia na produkcji.
Przed deployem deklaracja zespołu, po miesiącu od pierwszego deploya wymiana poświadczeń. 

##### Ile czasu zajmuje weryfikacja?
2h robocze

***

#### 13. Działanie produkcyjnych usług systemu Windows i pul w `IIS` jest monitorowane w `CheckMK`.

##### Uzasadnienie
> **Możliwość uzyskania wsparcia K2 oraz zespołu Dart w procesie monitoringu i utrzymania systemów.**

##### Sposób weryfikacji
*  Usługi widoczne w konsoli `CheckMK`.

##### Kryteria akceptacji
*  Wyłączenie usługi spowoduje zapalenie czujki w `CheckMK`

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia, Architektów, Zespół DevOps

##### Jak możemy to zweryfikować?
Zatrzymujemy usługę/ pulę, pojawia się alert w CheckMk.

##### Ile czasu zajmuje weryfikacja?
2h robocze

***

#### 14. Żaden z komponentów (`WebApi`, `Consumer`) nie może działać w kontekście konta użytkownika. Powinien działać w kontekście systemowego użytkownika.

##### Uzasadnienie
> **Zwiększenie bezpieczeństwa i niezawodności systemu.**

##### Sposób weryfikacji
*  Sprawdzenie konfiguracji `deploymentu`.

##### Kryteria akceptacji
*  Zespół potwierdza, że tak jest.

##### Kogo poprosić o pomoc w razie wątpliwości?
Architektów

##### Jak możemy to zweryfikować?
Sprawdzenie konfiguracji deploymentu.

##### Ile czasu zajmuje weryfikacja?
2h robocze

***

#### 15. Każdy system (`WebApi`, `Consumer`) wymagający bazy danych ma swojego dedykowanego użytkownika z minimalnym zestawem uprawnień.

##### Uzasadnienie
> **Zwiększenie bezpieczeństwa i niezawodności. Możliwość wykonania audytu wykorzystania zasobów bazy danych przez systemy. Ułatwia diagnostykę ewentualnych problemów z bazą danych.**

##### Sposób weryfikacji
*  Weryfikacja użytkowników w bazie danych.

##### Kryteria akceptacji
*  _`Zespół`_ oraz _`Zespół Wsparcia`_ potwierdza, że system ma dedykowanego użytkownika.

##### Kogo poprosić o pomoc w razie wątpliwości?
Zespół Wsparcia

##### Jak możemy to zweryfikować?
Weryfikacja użytkowników w bazie danych.

##### Ile czasu zajmuje weryfikacja?
ok 4h robocze

***

#### 16. Aplikacja najpóźniej przed pierwszym wdrożeniem lub w razie fundamentalnych zmian jest zweryfikowana pod kątem architektury, procesu `deploymentu`, bezpieczeństwa, integracji z `Heimdallrem`, `Consulem`, `RabbitMQ`, `Prometheus-em`, itp., oraz w/w wymagań przez Architektów, Zespół Wsparcia lub osoby przez nie wyznaczone.

##### Kogo poprosić o pomoc w razie wątpliwości?
Weryfikacji dokonuje Zespół Architektów

##### Jak możemy to zweryfikować?
Nie później niż 2 tygodnie przed planowanym deployem powino odbyć się spotkanie zespołu Scrumowego (Devs + PO + SM) z Architektami (Kamil Piechociak, Krzysiek Staruch, Piotr Marczewski) na którym zostanie zaplanowany przebieg proces weryfikacji dla oddawanego systemu

##### Ile czasu zajmuje weryfikacja?
do 10 dni roboczych

_**Komentarz:** Potrzebne jest ustalenie jak ten proces ma wyglądać. Nie musi to być jakiś jeden moment na etapie realizacji projektu, może być rozciągnięty w czasie. Jak taki proces powinien wyglądać, żeby np. osoby angażowane nie stały się wąskim gardłem dla wdrożenia projektu. Pomysł Kamila, żeby stworzyć `check listę`._
