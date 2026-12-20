# Polityka prywatności

Wersja 11 — obowiązuje od 15 grudnia 2026 r.

> Ten dokument został napisany przez twórcę aplikacji na podstawie zasad udostępnionych na otwartych licencjach. Nie został sprawdzony przez prawnika.

> Ten dokument jest tłumaczeniem angielskiej polityki prywatności. Ma ułatwić Ci jej zrozumienie. Jeśli to tłumaczenie różni się od tekstu angielskiego, obowiązuje tekst angielski.

## 1. W skrócie

ChoirNote nie ma kont użytkowników i nie tworzy żadnego profilu osobowego. Twoje partytury pozostają na Twoim urządzeniu. Zdjęcie lub strona pliku PDF opuszcza Twoje urządzenie wyłącznie po to, aby serwer rozpoznawania je odczytał lub sprawdził; serwer usuwa je, gdy tylko udzieli odpowiedzi. Aby sprawdzić, czy na jednym zdjęciu nie ma dwóch pomieszanych utworów, zdjęcie jest wysyłane na serwer zaraz po dodaniu. Zdjęcia nie są przechowywane. Serwer rozpoznawania jest prowadzony przez twórcę aplikacji. Aplikacja wyświetla reklamy dostarczane przez Google, a Google zbiera w tym celu niektóre informacje z Twojego urządzenia (punkt 7). Jeśli w aplikacji wystąpi błąd, krótki raport o błędzie, bez Twoich partytur i zdjęć, jest wysyłany do twórcy aplikacji za pośrednictwem Google (punkt 5). Twórca aplikacji nie prowadzi własnych analiz i nie sprzedaje Twoich danych.

## 2. Kto odpowiada

ChoirNote tworzy i prowadzi jedna osoba, indywidualny twórca, a nie firma. Twórca aplikacji odpowiada za dane opisane w tym dokumencie.

Kontakt: jay.lee.public@gmail.com

## 3. Co jest przechowywane na Twoim urządzeniu

- Utwory utworzone z Twoich zdjęć oraz Twoje poprawki.
- Oryginalne zdjęcia, aby można je było porównać podczas poprawiania.
- Utwory z Biblioteki skopiowane do Twoich własnych partytur oraz Twoje zmiany w nich.
- Liczba, którą aplikacja utworzyła losowo i według której serwer liczy Twoje zdjęcia (zob. punkt 5).
- Twoje ustawienia (język, kolory, dźwięk, zbiory, wibracja przy dotyku, blokada obracania ekranu).
- Twoje wybory dla poszczególnych utworów, na przykład tempo.
- Pliki dźwiękowe i wideo, które zapiszesz, w folderze Pobrane (Download) na Twoim urządzeniu.
- Fakt, data i wersja Twojej zgody na warunki.

Dane te pozostają w prywatnej pamięci aplikacji, z wyjątkiem plików zapisanych przez Ciebie w folderze Pobrane. Twórca aplikacji nie ma wglądu w żadne z nich. Aplikacja nie kopiuje ich ani do twórcy, ani do usługi w chmurze.

Pliki kopii zapasowej są tworzone tylko wtedy, gdy o to poprosisz, i trafiają tylko tam, dokąd je wyślesz. Plik kopii zapasowej zawiera Twoje utwory i zdjęcia.

## 4. Co jest wysyłane na serwer rozpoznawania i w jakim celu

Gdy dodajesz partyturę, każde zdjęcie lub każda strona pliku PDF zamieniona na obraz jest wysyłana szyfrowanym połączeniem na serwer rozpoznawania. Celem jest zamiana jej na nuty i słowa dla Ciebie oraz sprawdzenie, czy na zdjęciu nie ma drugiego utworu (poniżej). Duże obrazy są najpierw zmniejszane. Obraz, który jest już mały, jest wysyłany bez zmian, więc razem z nim trafiają informacje, które Twój telefon lub aparat zapisał w pliku, takie jak data, model urządzenia lub — jeśli Twój aparat je zapisuje — miejsce; serwer ich nie odczytuje ani nie przechowuje.

Aby sprawdzić, czy na jednym zdjęciu nie ma dwóch pomieszanych utworów, każde zdjęcie jest wysyłane na serwer zaraz po dodaniu (kilka sekund później), zanim poprosisz o jego odczytanie, a także wtedy, gdy potem o to nie poprosisz. Serwer szuka tylko, gdzie na stronie stoją nagłówki utworów, takie jak numer pieśni i tytuł, odpowiada i od razu usuwa zdjęcie. Zdjęcia nie są przechowywane.

W przypadku pliku PDF wysyłany jest również tekst wydrukowany na jego stronach, taki jak tytuł, słowa oraz nazwiska kompozytora i autora tekstu, ponieważ pomaga to serwerowi poprawnie odczytać słowa.

Poza tym i poza własnym kodem dostępu aplikacji nic nie jest wysyłane: ani imię i nazwisko, ani konto, ani dane kontaktowe. Serwer:

- przechowuje zdjęcie tylko podczas jego odczytywania lub sprawdzania, a potem je usuwa,
- zwraca do aplikacji rozpoznane nuty i słowa,
- nie zachowuje kopii zdjęcia ani wyniku,
- nie używa Twoich zdjęć do trenowania systemów sztucznej inteligencji.

Zdjęcia są odczytywane wyłącznie przez oprogramowanie; nikt ich nie ogląda.

Zdjęcie nut zwykle nie zawiera żadnych danych osobowych. Prosimy nie wysyłać zdjęć, na których widać ludzi, ani stron z prywatnymi odręcznymi notatkami, które nie powinny opuszczać Twojego urządzenia.

Biblioteka jest zawarta w aplikacji. Otwieranie, odtwarzanie, kopiowanie i edytowanie utworów z Biblioteki nie powoduje wysłania niczego na serwer.

Po otwarciu aplikacja odczytuje też krótki publiczny komunikat z GitHub, serwisu do udostępniania plików. Komunikat wymienia utwory usunięte z Biblioteki oraz najstarszą wersję aplikacji, której można jeszcze używać. Aby go odczytać, nie jest wysyłane nic o Tobie ani o Twoich utworach; jak przy każdym pobieraniu, GitHub widzi adres IP żądania.

## 5. Szczegóły techniczne żądań

Jak w przypadku każdej usługi internetowej, serwer i sieć przed nim widzą szczegóły techniczne każdego żądania, takie jak czas i adres IP. Serwer ich nie zapisuje. Pamięta jedynie, przez około godzinę i w swojej pamięci roboczej, ile zdjęć przyszło z danego adresu, aby nikt nie mógł go przeciążyć. Notatki, które zapisuje w celu wykrywania błędów, nie zawierają adresu ani żadnej części Twojego zdjęcia. Z każdym zdjęciem aplikacja wysyła też liczbę, którą utworzyła losowo na Twoim urządzeniu. Liczba ta nie mówi nic o Tobie ani o Twoim urządzeniu. Serwer używa jej wyłącznie po to, by osobno liczyć zdjęcia z każdego urządzenia, tak aby osoby korzystające z jednego łącza internetowego nie zużywały nawzajem swojego limitu, i również tę liczbę zapomina po około godzinie.

Połączenie dociera do serwera przez Cloudflare, firmę sieciową, która chroni serwer przed atakami i przeciążeniem. Szyfrowane połączenie z Twojego urządzenia kończy się w Cloudflare, który przekazuje każde żądanie, łącznie ze zdjęciem, do serwera. Systemy Cloudflare przetwarzają więc zdjęcie w drodze i widzą szczegóły techniczne żądania. Cloudflare robi to zgodnie z własną polityką prywatności: https://www.cloudflare.com/privacypolicy/

Służy to wyłącznie utrzymaniu działania usługi i zapobieganiu nadużyciom. Nie jest używane do ustalenia Twojej tożsamości, nie jest łączone z innymi danymi i nie jest sprzedawane. Firmy internetowe, które przenoszą połączenie, mogą prowadzić własne zapisy według własnych zasad.

### Raporty o błędach

Jeśli w aplikacji coś pójdzie nie tak, wysyła ona krótki raport o błędzie do twórcy aplikacji za pośrednictwem Firebase Crashlytics, usługi Google, aby można było znaleźć i naprawić usterkę. Raport mówi, co poszło nie tak i w którym miejscu własnego kodu aplikacji, jaka jest wersja aplikacji i jaki ekran był otwarty. Mówi też niektóre rzeczy o urządzeniu: jego model, wersję systemu, język, ilość wolnej pamięci i wolnego miejsca na dane oraz to, jak urządzenie było obrócone. Crashlytics nadaje każdej instalacji aplikacji losowy numer, aby raporty z tego samego telefonu można było liczyć razem; nie jest to Twoje imię i nazwisko ani Twój identyfikator reklamowy.

Raport nigdy nie zawiera Twoich partytur, zdjęć, tytułów i słów utworów, nazw plików ani odpowiedzi serwera. Tekst cytowany w komunikacie o błędzie jest usuwany przed wysłaniem.

Raporty są wysyłane dopiero wtedy, gdy zgodzisz się na te warunki. W każdej chwili możesz je wyłączyć w ustawieniach aplikacji, w pozycji Raporty o błędach; raporty, które nie zostały jeszcze wysłane, są wtedy usuwane. Google przechowuje raporty przez 90 dni i postępuje z nimi zgodnie z własną polityką prywatności: https://policies.google.com/privacy  Jak Firebase postępuje z danymi: https://firebase.google.com/support/privacy

## 6. Wiadomości e-mail, które wysyłasz

Jeśli napiszesz do twórcy aplikacji, na przykład z pytaniem lub zgłoszeniem naruszenia praw autorskich, twórca otrzyma Twój adres e-mail i wszystko, co napiszesz. Jest to używane wyłącznie do odpowiedzi i do załatwienia Twojej sprawy. Zgłoszenia dotyczące praw autorskich są przechowywane tak długo, jak mogą być potrzebne do wykazania, co zgłoszono i co zrobiono. Inne wiadomości są usuwane, gdy nie są już potrzebne. Możesz poprosić o usunięcie swoich wiadomości.

Treść zgłoszenia dotyczącego praw autorskich może zostać przekazana źródłu materiału, jak wyjaśniają Zasady dotyczące praw autorskich. Twoje dane kontaktowe są przekazywane tylko za Twoją zgodą.

## 7. Reklamy

Aplikacja wyświetla reklamy dostarczane przez Google AdMob, usługę Google. Reklama pełnoekranowa może pojawić się, gdy otwierasz aplikację, i co jakiś czas, gdy wracasz do listy swoich partytur, ale nie wtedy, gdy aplikacja odczytuje nuty, i nie na ekranie, na którym czytasz i odtwarzasz partyturę. Gdy chcesz więcej darmowych stron, możesz zdecydować się obejrzeć jedną reklamę do końca, za co aplikacja odczytuje dla Ciebie za darmo więcej stron, a niektóre reklamy nie pojawiają się przez kilka godzin. Aplikacja liczy wyłącznie na Twoim urządzeniu, ile stron odczytała dziś dla Ciebie, ile odczyta za darmo i kiedy ostatnio wyświetlono reklamę; te dane nie są nigdzie wysyłane. Twoje partytury, zdjęcia i tytuły utworów nigdy nie są przekazywane Google.

Aby wyświetlać i liczyć reklamy oraz zapobiegać oszustwom, oprogramowanie Google w aplikacji może zbierać:

- identyfikator reklamowy Twojego urządzenia,
- Twój adres IP, na podstawie którego można ustalić przybliżoną lokalizację (kraj lub miasto),
- informacje o Twoim urządzeniu, takie jak model, wersja systemu, język i rozmiar ekranu,
- które reklamy zostały wyświetlone i czy zostały dotknięte,
- informacje techniczne o działaniu oprogramowania reklamowego, w tym o awariach.

Google otrzymuje te informacje bezpośrednio; twórca aplikacji ich nie widzi i otrzymuje jedynie dane zbiorcze, na przykład ile reklam wyświetlono i ile one przyniosły. Google wykorzystuje je zgodnie z własną polityką prywatności: https://policies.google.com/privacy  Jak Google wykorzystuje informacje z aplikacji, które wyświetlają jego reklamy: https://policies.google.com/technologies/partner-sites

Twoje możliwości wyboru:

- Tam, gdzie wymaga tego prawo, aplikacja prosi o Twój wybór przed wyświetleniem reklam, a później możesz go zmienić w ustawieniach aplikacji.
- W ustawieniach urządzenia (Google, a następnie Reklamy) możesz zresetować lub usunąć swój identyfikator reklamowy. Bez niego reklamy nie są dobierane na podstawie Twoich zainteresowań.
- W zależności od Twojego wyboru i regionu reklamy mogą być dobierane na podstawie Twoich zainteresowań albo tylko na podstawie ogólnych informacji, takich jak aplikacja, z której korzystasz, i Twoja przybliżona lokalizacja.

Niektóre przepisy nazywają przekazywanie danych usłudze reklamowej „sprzedażą” lub „udostępnianiem”. Twórca aplikacji nie otrzymuje pieniędzy za same Twoje dane, a jedynie za wyświetlone reklamy. Jeśli obowiązujące Cię prawo daje Ci prawo do sprzeciwu wobec takiego udostępniania, skorzystaj z powyższych możliwości wyboru lub napisz do twórcy aplikacji.

## 8. Kto jeszcze bierze w tym udział

- **Hosting i sieć.** Serwer rozpoznawania działa na własnym komputerze twórcy aplikacji, a nie w firmie hostingowej. Firmy internetowe, które go łączą z siecią, w tym Cloudflare, przenoszą żądania i widzą szczegóły techniczne opisane w punkcie 5.
- **E-mail.** Adres kontaktowy jest adresem Gmail, więc wysyłane przez Ciebie wiadomości są przetwarzane przez Google jako dostawcę poczty e-mail.
- **Sklep z aplikacjami.** Sklep, z którego zainstalowano aplikację, prowadzi własne zapisy dotyczące instalacji i aktualizacji zgodnie z własną polityką prywatności. Twórca aplikacji może widzieć dane zbiorcze ze sklepu, takie jak liczba instalacji i raporty o awariach, ale nie to, kim jesteś.
- **Organy władzy.** Informacje są przekazywane organom tylko wtedy, gdy wymaga tego prawo. Twórca aplikacji posiada bardzo niewiele, co mogłoby zostać przekazane.

- **Reklamy.** Google, jak opisano w punkcie 7.
- **Raporty o błędach.** Google, za pośrednictwem Firebase Crashlytics, jak opisano w punkcie 5.
- **Komunikat.** GitHub, który udostępnia krótki publiczny komunikat opisany w punkcie 4.

Poza tym twórca aplikacji nie sprzedaje, nie wynajmuje ani nie udostępnia danych nikomu.

## 9. Gdzie znajduje się serwer

Serwer rozpoznawania może znajdować się w innym kraju niż Twój. Możesz zapytać twórcę aplikacji, gdzie obecnie się znajduje.

Z ChoirNote korzystają ludzie na całym świecie. Gdy dodajesz partyturę, Twoje zdjęcie trafia na serwer, aby zostało sprawdzone i odczytane, i za każdym razem jest tam usuwane zaraz potem. W kraju, w którym znajduje się serwer, mogą obowiązywać inne zasady ochrony danych niż w Twoim. Ponieważ zdjęcie nie jest przechowywane i nie jest tworzony żaden profil osobowy, twórca aplikacji uważa, że ryzyko jest niewielkie. Jeśli nie chcesz, aby zdjęcie opuszczało Twój kraj, nie dodawaj partytur za pomocą zdjęć; Biblioteka i utwory, które już są na Twoim urządzeniu, działają bez serwera.

## 10. Czego się nie zbiera

Aplikacja nie prosi o Twoje imię i nazwisko, adres e-mail, kontakty ani lokalizację. Twórca aplikacji nie prowadzi własnych analiz. Jedynym zewnętrznym oprogramowaniem, które zbiera informacje, jest oprogramowanie reklamowe opisane w punkcie 7 oraz raporty o błędach opisane w punkcie 5.

## 11. Uprawnienia i funkcje urządzenia

- **Aparat i zdjęcia:** aplikacja korzysta z aparatu lub narzędzia do wyboru zdjęć Twojego urządzenia. Otrzymuje tylko te zdjęcia partytury, które wybierzesz.
- **Sieć:** aby połączyć się z serwerem rozpoznawania, odczytać komunikat i wczytać reklamy.
- **Identyfikator reklamowy:** używany przez oprogramowanie reklamowe, jak wyjaśnia punkt 7.
- **Wibracja:** do krótkiej wibracji przy dotyku. Możesz ją wyłączyć w ustawieniach. Żadne dane nie są zbierane.
- **Praca w tle:** aby odczytywanie Twoich zdjęć nie zostało przerwane, gdy opuścisz ekran. Żadne dane nie są zbierane.
- **Blokada obracania ekranu:** zapobiega obracaniu się ekranu podczas ćwiczenia. Żadne dane nie są zbierane.

## 12. Pliki, które udostępniasz

Pliki utworów, pliki dźwiękowe, filmy i pliki kopii zapasowej opuszczają aplikację tylko wtedy, gdy je wyeksportujesz lub udostępnisz za pomocą funkcji udostępniania Twojego urządzenia, do wybranego przez Ciebie miejsca. To, co się z nimi tam dzieje, zależy od tej usługi i od osoby, która je otrzymuje. Udostępniony przez Ciebie plik utworu zawiera tylko nuty i słowa; Twoje zdjęcia nie są do niego dołączane. Plik kopii zapasowej zawiera Twoje utwory i Twoje zdjęcia.

## 13. Jak długo dane są przechowywane

- **Na Twoim urządzeniu:** dopóki nie usuniesz utworu, nie wyczyścisz danych aplikacji lub nie odinstalujesz aplikacji. Pliki w folderze Pobrane i pliki kopii zapasowej pozostają, dopóki ich samodzielnie nie usuniesz.
- **Zdjęcia na serwerze:** tylko przez chwilę, w której są odczytywane lub sprawdzane.
- **Szczegóły techniczne żądania:** około godziny, wyłącznie w pamięci roboczej; zob. punkt 5.
- **E-mail:** zob. punkt 6.
- **Raporty o błędach:** przechowywane przez Google przez 90 dni; zob. punkt 5.
- **Informacje reklamowe:** przechowywane przez Google według jego własnych zasad; zob. punkt 7.

## 14. Bezpieczeństwo

- Zdjęcia są przesyłane szyfrowanym połączeniem do Cloudflare, który przekazuje je do serwera (punkt 5).
- Serwer nie przechowuje zdjęć ani wyników, więc nie ma zbioru partytur użytkowników, który mógłby wyciec.
- Dane na Twoim urządzeniu znajdują się w prywatnej pamięci aplikacji, chronionej przez Twoje urządzenie. Aby je chronić, używaj blokady ekranu.
- Pliki kopii zapasowej i wyeksportowane pliki nie są szyfrowane przez aplikację. Przechowuj je w bezpiecznym miejscu.

Żaden system nie jest całkowicie bezpieczny. Jeśli twórca aplikacji dowie się o problemie, który dotyczy danych użytkowników, usunie go i poinformuje użytkowników w odpowiedni sposób, na przykład w aplikacji lub na stronie z kodem źródłowym.

## 15. Twoje możliwości wyboru i Twoje prawa

Większość Twoich danych jest w Twoich rękach:

- **Wgląd i zmiana:** Twoje utwory, zdjęcia i ustawienia są w aplikacji, gdzie możesz je przeglądać i edytować.
- **Zabranie ze sobą:** utwórz plik kopii zapasowej lub udostępnij plik utworu.
- **Usunięcie:** usuń utwór w aplikacji lub odinstaluj aplikację, aby usunąć wszystko, co jest w niej zapisane.

W odniesieniu do niewielkiej ilości danych, które może posiadać twórca aplikacji (wysłanych przez Ciebie wiadomości e-mail oraz raportów o błędach), możesz zwrócić się do twórcy o poniższe. W przypadku informacji przechowywanych przez Google na potrzeby reklam skorzystaj z możliwości wyboru opisanych w punkcie 7 lub z narzędzi Google.

- informację, jakie dane o Tobie są przechowywane,
- ich kopię,
- ich sprostowanie,
- ich usunięcie,
- zaprzestanie lub ograniczenie ich wykorzystywania.

Napisz na adres jay.lee.public@gmail.com. Twórca aplikacji odpowiada tak szybko, jak to możliwe, zwykle w ciągu kilku dni, a w każdym razie w ciągu miesiąca. Serwer nie prowadzi zapisów żądań, więc zwykle nie ma nic na temat korzystania przez Ciebie z aplikacji, co twórca mógłby sprawdzić.

Korzystanie z tych praw jest bezpłatne i nikt nie potraktuje Cię z tego powodu inaczej. W zależności od miejsca zamieszkania możesz mieć również prawo do złożenia skargi do lokalnego organu ochrony danych.

## 16. Dzieci

Aplikacja jest przeznaczona dla dorosłych i nie jest skierowana do dzieci. Reklamy są ograniczone do treści odpowiednich dla ogółu odbiorców. Twórca aplikacji nie prosi nikogo o dane osobowe. Dzieci powinny korzystać z aplikacji za zgodą rodzica lub opiekuna, jak stanowią Warunki korzystania. Jeśli uważasz, że dziecko wysłało twórcy aplikacji dane osobowe pocztą e-mail, napisz do twórcy, a zostaną one usunięte.

## 17. Zmiany

Niniejsza polityka może być aktualizowana. Numer wersji i data na górze wskazują, która wersja obowiązuje. Jeśli zostaną dodane analizy, konta, kopia zapasowa online, serwer przechowujący dane lub inna usługa reklamowa, ta polityka zostanie zaktualizowana przed wydaniem tych wersji, a aplikacja ponownie poprosi o zgodę, jeśli zmiana będzie istotna.

## 18. Kontakt

Pytania, prośby i skargi dotyczące prywatności: jay.lee.public@gmail.com

Częściowo na podstawie zasad open source Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
