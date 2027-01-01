# Cut These Folks

**Wersja 0.1.0 beta** · [Projekt na GitHubie](https://github.com/LittlePicaresque/cut-these-folks)

[English](README.md) · **Polski**

> Z jednego obrazu postaci robi PNG bez tła i kolorową figurkę 3D. Za darmo, w przeglądarce, bez internetu i bez AI w środku.

**[Uruchom program](https://littlepicaresque.github.io/cut-these-folks/)** · **[Pobierz](https://github.com/LittlePicaresque/cut-these-folks/releases)** (jeden plik HTML) · [Jak to działa](#jak-to-działa) · [Co nowego (po angielsku)](CHANGELOG.md)

![Po lewej namalowany matador, po prawej ten sam matador bez tła](assets/exports/readme/cutout-pl.webp)

*Wycięte bez żadnej poprawki. Obraz: Édouard Manet, [A Matador](https://www.metmuseum.org/art/collection/search/436960), The Met, CC0.*

Cut These Folks powstał dla osób, które grają w RPG przez internet, przede wszystkim na Alchemy RPG, i dla każdego, komu potrzebna jest postać bez tła.

**To pierwsza publiczna wersja próbna, 0.1.0-beta.1.** Gotową częścią jest PNG i scena. Figurki 3D to eksperyment. Najlepiej wychodzi jedna stojąca postać widziana z przodu.

**Dlaczego to repozytorium jest publiczne:** ze względów bezpieczeństwa. Kod gotowego programu da się przeczytać, więc każdy może sprawdzić, co robi, zanim go użyje. Publiczny nie znaczy open source: [licencja](#licencja-prostymi-słowami) nie pozwala kopiować ani zmieniać kodu.

## Zacznij w minutę
1. Uruchom program z linku powyżej. Możesz też otworzyć [listę wydań](https://github.com/LittlePicaresque/cut-these-folks/releases), wybrać najnowsze, czyli pierwsze od góry, pobrać plik z końcówką `.html` i otworzyć go w przeglądarce. Niczego nie instalujesz.
2. Upuść obraz na matę albo wybierz **Wypróbuj na przykładzie**.
3. Program wytnie postać. Zamaluj na zielono to, co ma zostać, a na czerwono to, co ma zniknąć.
4. Pod gotowym obrazem, obok napisu **Pobierz**, wybierz **PNG**. W wąskim oknie przycisk nazywa się **Zapisz PNG**.

## Co działa i jak dobrze

| Część | Stan | Czego się spodziewać |
|---|---|---|
| **PNG, WebP i scena** | Gotowe | W małej próbie na 15 obrazach postaci, ocenionej na oko przez asystenta AI, 8 wyszło dobrze bez żadnej poprawki, głównie na gładkim tle. Pozostałe wymagają kilku kresek albo kliknięć, najbardziej malowane sceny, w których postać ma kolory otoczenia. |
| **Kolorowa figurka 3D (GLB)** | Eksperyment | Najlepiej wychodzi jedna stojąca osoba. Głębokość, boki i tył program zgaduje. Jedne postacie po kilku kliknięciach wyglądają dobrze z każdej strony, inne wymagają poprawek. |
| **Figurka do druku 3D (STL)** | Eksperyment | Program robi zamknięte bryły i mówi, gdy figurka się rozpada albo ma otwarte krawędzie. Nikt jeszcze takiej nie wydrukował. |

### Obraz
- Zielone i czerwone kreski, pętla wokół fragmentu, cofanie i ponawianie.
- **Gładki papier za postacią:** białe ubranie na białej kartce zostaje, jeśli ma choć słaby kontur. Miękka plama farby albo koło za postacią znika samo.
- **Dziury:** te, których jest pewien, program wypełnia sam. Niepewne bierze w ramki, a Ty klikasz te, które należą do postaci.
- Nowe kolory całych części, na przykład płaszcza albo konia, z zachowaniem światła i cienia.
- Przezroczysty PNG, WebP w pełnym rozmiarze i kwadratowy portret WebP do 1360 × 1360 px.
- Obraz może mieć najwyżej 30 MB, 6000 px na boku i 25 megapikseli.

![Mężczyzna w zbroi z zielonymi i czerwonymi kreskami, obok gotowe wycięcie](assets/exports/readme/strokes-pl.webp)

*Trudniejszy obraz: złota zbroja na tle ciemnoczerwonych zasłon wymagała dziesięciu krótkich kresek. Obraz: Gaspar de Crayer, [Philip IV in Parade Armor](https://www.metmuseum.org/art/collection/search/436049), The Met, CC0.*

### Scena
Wybierz u góry **Scena** i postaw do sześciu postaci na własnym tle albo na jednolitym kolorze. Możesz je przesuwać, powiększać, odbijać i ustalać, kto stoi bliżej. Mają wspólny cień. Obraz może mieć kształt tła albo format 16:9, 4:3, 1:1, 3:4 lub 9:16. Zapiszesz go jako PNG, JPEG albo WebP.

![Mężczyzna w zbroi i matador stoją razem w malowanym krajobrazie](assets/exports/readme/scene-pl.webp)

*Obie postacie z obrazów powyżej na jednym tle. Tło: Philipp Hackert, [View of the Gulf of Pozzuoli from Solfatara](https://www.clevelandart.org/art/1983.14), The Cleveland Museum of Art, CC0.*

### Figurka
Nad figurką pracuj na komputerze, w oknie o szerokości co najmniej 1081 px. Kroki i większość narzędzi są tylko tam.

Wybierz u góry **Figurka 3D**. Nowa figurka człowieka zaczyna się od czterech krótkich kroków. **Pomiń kroki** otwiera od razu wszystkie narzędzia, a to, co znalazł program, zostaje:
1. **Punkty i poza:** program znajduje głowę, ręce i nogi. Przeciągnij punkty, które leżą w złym miejscu, i wskaż dłonie, gdy o nie pyta.
2. **Głowa i fryzura:** głowa dostaje własne boki i tył. Wybierz włosy, brak włosów albo kaptur lub hełm.
3. **Broń i rzeczy:** program szuka długiej broni i okrągłych tarcz i robi z nich osobne, gładkie bryły. To, co przeoczył, dodasz z listy 30 rzeczy.
4. **Głębia:** obejrzyj figurkę z boku i ustaw łokieć albo kolano bliżej lub dalej.

Potem widzisz przód i bok obok siebie i masz sześć narzędzi:
- **Postać i broń:** człowiek, szata, jeździec albo zwierzę, a także własny STL lub GLB jako szablon. Tu są też broń i rzeczy.
- **Ruszaj:** przeciągnij punkt, a ręka lub noga się zegnie albo wydłuży. **Oddziel sklejone** odcina to, co część ciągnie za sobą przez pomyłkę. W **Kawałek** jedno kliknięcie pisakiem **Sfera** bierze cały przedmiot, na przykład głowicę kiścienia.
- **Kształt:** głowa, ubranie, dłonie i plecy z kropkami do przeciągania. W **Rzeźb** ciągniesz, wypychasz, wciskasz i wygładzasz figurkę oraz dodajesz ćwieki i kolce.
- **Usuń i wygładź:** obrysuj kawałek albo narysuj linię w poprzek i go nie ma. Pętla wewnątrz postaci wygładza wypukłość.
- **Kolory:** nowe kolory części i wygląd pleców.
- **Rozmiar i pliki:** wysokość, podstawka, pliki do druku i do Tabletop Simulatora oraz zmniejszanie gotowego pliku STL lub GLB.

Zapiszesz GLB, STL, PLY, papierową figurkę, PNG figurki z dowolnej strony i ZIP do Tabletop Simulatora.

![Figurka mężczyzny w zbroi z przodu i z boku, z punktami na stawach](assets/exports/readme/figure-pl.webp)

*Figurka po czterech krokach, bez żadnej poprawki.*

![Ta sama figurka z przodu, z boku i z tyłu](assets/exports/readme/views.webp)

*Ta sama figurka: przód, bok, tył. Przód pochodzi z obrazu. Bok i tył są wyliczone i to widać: bogaty wzór zmienia się w plamy, a cienka buława wyszła za gruba.*

### Praca w jednym pliku
**Zapisz pracę** zapisuje obraz z kreskami, punktami, bronią, kolorami i sceną w jednym pliku `.cutfolks` na Twoim komputerze. **Otwórz pracę** na ekranie startowym ją przywraca. W tym pliku jest Twój obraz, więc dawaj go tylko osobom, które mogą ten obraz mieć.

### Na telefonie
Wytniesz postać, zapiszesz PNG i złożysz scenę. Zdjęcie do 64 megapikseli program najpierw zmniejsza. Do poprawiania figurki 3D potrzebny jest komputer: zapisz pracę na telefonie i otwórz ją tam.

## Jak to działa
**W skrócie:** program porównuje kolory na Twoim obrazie, szuka najkrótszej granicy, która biegnie po krawędziach postaci, a potem z jej kształtu wylicza bryłę. To wszystko są obliczenia, które wykonuje Twój komputer, zwykle w kilka sekund.

### Od obrazu do PNG
1. **Kolory stają się liczbami.** Każdy piksel jest przeliczany na przestrzeń barw CIE Lab, w której odległości między kolorami są bliskie temu, co widzi oko. Trzy kolejne liczby opisują otoczenie: średnią jasność i lokalny kontrast w dwóch skalach. Razem to sześć liczb na piksel.
2. **Dwa opisy.** Kolory postaci i kolory tła są opisane osobno, każde mieszaniną kilku rozkładów Gaussa. Dla każdego piksela program liczy, który opis pasuje lepiej, jako logarytm ilorazu obu prawdopodobieństw.
3. **Granica.** Program szuka podziału o najniższym łącznym koszcie. Kosztuje piksel po złej stronie i kosztuje każdy odcinek granicy, ale granica wzdłuż widocznej krawędzi jest tania. To *ciągłe minimalne cięcie* (ważona wariacja całkowita), rozwiązywane metodą Chambolle’a–Pocka. Kroki 2 i 3 powtarzają się kilka razy, najpierw na małej kopii obrazu, a potem dokładnie wzdłuż granicy.
4. **Twoje kreski.** To, co zamalujesz, zostaje tak, jak zamalowane. Wokół kreski jej wpływ maleje z *odległością geodezyjną*: droga przez podobne kolory jest krótka, a przez krawędź długa.
5. **Gładkie tło.** Na gładkim papierze program dodatkowo toczy od brzegów obrazu mały krążek. Krążek nie mieści się w małych przerwach konturu, więc biała suknia na białej kartce zostaje.
6. **Miękki brzeg.** *Filtr sterowany* (guided filter) robi granicę półprzezroczystą tam, gdzie włosy lub futro są cienkie. Potem te piksele przejmują kolor postaci tuż obok, żeby prawie nie było widać obwódki z dawnego tła.

### Od PNG do figurki
1. **Z płaskiego w okrągłe.** Wysokość `h` wewnątrz obrysu jest rozwiązaniem równania Poissona `∇²h = −c`, z `h = 0` na obrysie, a połowa grubości to `√h`. Przy `c = 2` długi pasek staje się okrągłym prętem, a przy `c = 4` koło staje się kulą.
2. **Ludzie.** Dla człowieka samo to nie wystarcza. Program znajduje stawy: sprawdza możliwe miejsca głowy, rąk i nóg i bierze układ o najniższym łącznym koszcie. Na tych stawach rozpina ciało i głowę, których widok z boku narysowano ręcznie. Twój obraz mówi, jak szeroka jest każda część.
3. **Broń.** Program mierzy na obrazie krawędzie miecza albo laski, wyjmuje tę rzecz i wstawia w jej miejsce osobną, gładką bryłę.
4. **Zamknięta bryła.** Przód i tył to dwie powierzchnie na jednej siatce, połączone ścianką na obrysie. Program liczy krawędzie. W zamkniętej bryle każda krawędź należy do dokładnie dwóch trójkątów.
5. **Kolory.** Przód bierze je wprost z obrazu. Boki przedłużają ubranie od brzegu obrazu w głąb i po drodze robią się spokojniejsze. Środek pleców wypełniają małe kawałki obrazu z tej samej wysokości, a zamiast twarzy są tam zwykle włosy.
6. **Pliki.** Trójkąty trafiają do pliku GLB z kolorami albo do STL w milimetrach. Żeby zmniejszyć plik, program łączy te punkty, których brak najmniej zmienia kształt (*quadric error metrics*).

### Dlaczego nie potrzebuje AI ani serwera
- **Bez AI:** model AI nauczył się z ogromnej liczby obrazów, jak zwykle wygląda człowiek. Ten program zna tylko Twój obraz i trochę zasad napisanych przez ludzi. Do wycięcia postaci to przeważnie wystarcza, bo kolory są na obrazie, a resztę możesz pokazać kreską. Nie trzeba więc pobierać żadnego modelu, a ten sam obraz z tymi samymi kreskami daje w tej samej przeglądarce ten sam wynik.
- **Bez serwera:** te obliczenia są na tyle małe, że radzi sobie z nimi zwykły komputer. Wszystko dzieje się w przeglądarce, więc nie ma czego wysyłać ani gdzie zakładać konta.
- **W czym AI jest lepsza:** program nie rozumie, co widzi. Może wziąć drzewo za część postaci, gdy mają podobne kolory. Nie wie też, jak wyglądają boki i tył. Zgaduje je prostymi zasadami, a wyuczony model często zgadłby lepiej.

## Działa bez internetu: sprawdź to
1. Pobierz plik HTML.
2. Wyłącz internet: Wi-Fi, kabel albo włącz tryb samolotowy.
3. Otwórz plik i zrób PNG. Wszystko działa.

Twoje obrazy nigdzie nie są wysyłane. Zabrania tego sam plik: reguła na jego początku (`Content-Security-Policy`, `default-src 'none'`) każe przeglądarce blokować zapytania programu do innych adresów. Program możesz też przeczytać. Otwórz plik w edytorze tekstu: kod nie jest skrócony ani zaciemniony i ma komentarze (po angielsku).

- Przeglądarka zapamiętuje wybrany język, kolor maty i modele 3D dodane jako szablony, tylko na Twoim komputerze.
- Gdy używasz programu ze strony internetowej, samą stronę podaje GitHub i widzi te odwiedziny, jak przy każdej stronie. Obrazy i tak zostają u Ciebie.
- Linki do innych stron otwierają się dopiero po kliknięciu.

## Czy mam właściwy plik?
Każde wydanie ma plik `SHA256SUMS` z sumą kontrolną, czyli czymś w rodzaju odcisku palca każdego pliku. Taka sama suma oznacza, że Twoja kopia jest dokładnie tą opublikowaną.

Otwórz terminal w folderze z pobranym plikiem i wpisz nazwę swojego pliku:

| System | Polecenie |
|---|---|
| Windows (PowerShell) | `Get-FileHash .\cut-these-folks-0.1.0-beta.1.html` |
| macOS | `shasum -a 256 cut-these-folks-0.1.0-beta.1.html` |
| Linux | `sha256sum cut-these-folks-0.1.0-beta.1.html` |

Porównaj wynik z linią w `SHA256SUMS`. Wielkość liter nie ma znaczenia. GitHub pokazuje też własną sumę SHA-256 każdego pliku na stronie wydania. Jeśli sumy się różnią, usuń plik i pobierz go jeszcze raz z tego repozytorium. Suma kontrolna pokazuje, że nikt nie zmienił pliku po drodze. Nie dowodzi, że program nie ma błędów.

## Za prawa do obrazów odpowiadasz Ty
Zanim przerobisz albo udostępnisz obraz, upewnij się, że Ci wolno. Program tego nie sprawdzi.

| Zwykle w porządku | Najpierw zapytaj lub sprawdź | Nie używaj |
|---|---|---|
| Własne prace | Prace na zamówienie: sprawdź, na co pozwala umowa | Grafiki z internetu bez podanej licencji |
| Domena publiczna i CC0 | CC BY i CC BY-SA: podaj autora i napisz, co zmieniasz; SA narzuca też licencję Twojej wersji | Prace na licencji „bez utworów zależnych” (ND), jeśli chcesz udostępnić wynik |
| Obrazy na licencji, która pozwala na zmiany | Licencje niekomercyjne (NC): nie do rzeczy na sprzedaż. Zdjęcia ludzi: zapytaj też te osoby | Cudze postacie, logo i grafiki bez zgody |

Usunięcie tła albo zrobienie figurki nie daje Ci nowych praw do oryginału. To proste przypomnienie, a nie porada prawna.

## Co już wypróbowano
- **Wypróbowane:** cała droga w Chrome na Windowsie i na telefonie z Androidem oraz figurka 3D wgrana do Alchemy RPG.
- **Jeszcze nie:** Safari, prawdziwy wydruk 3D oraz figurki w Blenderze i Tabletop Simulatorze. Jeśli coś z tego wypróbujesz, [napisz, jak poszło](https://github.com/LittlePicaresque/cut-these-folks/issues).

Safari może nie zapisać WebP. Program wtedy to mówi i proponuje PNG.

## Znane słabe miejsca
- Postać w kolorach tła wymaga kilku kresek, a czasem pętli. Najtrudniejsze jest tło pełne szczegółów, na przykład las albo pokój.
- Na scenie każda postać zachowuje światło i barwy swojego obrazu, więc na bardzo innym tle może wyglądać jak wklejona. Cień zakłada płaską podłogę.
- Jeździec, zwierzę, postać w przysiadzie i kilka postaci naraz dają gorsze figurki niż jedna stojąca osoba. Szablony zakładają, że człowieka widać z przodu, a jeźdźca i zwierzę z boku.
- Boki i tył figurki są zgadnięte. Bogate wzory zmieniają się tam w plamy, a gdy program nie jest pewny, kogo widzi, tył jest odbiciem przodu, czasem z twarzą. Twarz usuwa **Ukryj** w **Kolory**, **Plecy**.
- O dłonie program często musi pytać. Postacie z bardzo dużą głową, zgarbione albo w szerokim płaszczu dostają więcej błędnych punktów.
- Program poznaje zamknięty hełm, ale nie taki z odsłoniętą twarzą. Wybierz wtedy **Kaptur lub hełm**. Rogi i duże uszy zostają płaskie.
- Krótką broń, cepy, kusze, księgi, torby i tarcze schowane za ciałem trzeba dodać ręcznie.
- Płaszcz i włosy trzymają się ciała, także gdy ustawisz je przed postacią albo za nią.
- Głowy i ubrania nie da się kształtować razem z szablonem.
- Sfera bierze też kawałek ciała, którego przedmiot dotyka. **Odznacz** go zabiera. **Zrób kulę** jest tylko do okrągłych rzeczy: tarcza dostaje od tego wybrzuszenie.
- Ćwieki zachowują swój kolor, gdy zmieniasz kolory figurki.
- Plik z pracą nie ma kroków cofania. Duży obraz zapisany na komputerze może nie otworzyć się na iPhonie.

## Błędy i pomysły
Pisz w zakładce [Issues](https://github.com/LittlePicaresque/cut-these-folks/issues), po polsku albo po angielsku. Podaj przeglądarkę i wersję programu (**Ustawienia**, potem **O programie**; w wąskim oknie od razu **O programie**). Obraz dołącz tylko wtedy, gdy możesz go opublikować, bo zobaczy go tam każdy.

Problem z bezpieczeństwem? Nie zgłaszaj go publicznie. Użyj **Security → Report a vulnerability**.

## Licencja prostymi słowami
- **Używaj za darmo**, także zarobkowo.
- **To, co zrobisz, jest Twoje**, o ile pozwalają na to prawa do obrazu, z którego korzystasz. Autor programu nie rości sobie do tego praw.
- **Sprzedajesz albo publikujesz swoją pracę?** Napisz, że powstała w tym programie:
  > Made with Cut These Folks by LittlePicaresque: https://linktr.ee/littlepicaresque

  Gdy udostępniasz za darmo, wystarczy ta linijka bez adresu albo oznaczenie autora. Gra ze znajomymi nie wymaga podpisu.
- **Przekazuj program dalej** za darmo i bez zmian. Nie sprzedawaj go i nie usuwaj jego nazwy.
- **Czytaj kod**, ale nie kopiuj go ani jego części do innych projektów i nie twórz na jego podstawie zmienionych lub pochodnych wersji, ręcznie ani żadnym narzędziem, także AI.

To skrót, a pełne warunki są w pliku [LICENSE](LICENSE) (po angielsku). To nie jest projekt open source: w tym repozytorium jest gotowy program, a nie jego pliki robocze. Krój pisma i obrazy z ekranu startowego są opisane w [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) i [ASSETS.md](ASSETS.md).

## Jak powstał
Pomysł i decyzje należą do LittlePicaresque, podobnie jak próby programu. Kod powstał z pomocą asystentów AI, którzy też go testują. Sam program działa bez AI: wycina i buduje figurki zwykłymi obliczeniami na Twoim komputerze. Nie ma w nim obrazów wygenerowanych przez AI.

Cut These Folks to projekt niezależny. Twórcy Alchemy RPG i Tabletop Simulatora go nie robią ani nie polecają.

## Wsparcie
Program oszczędził Ci czasu albo uprzyjemnił grę? Możesz postawić mi kawę i zobaczyć inne moje prace: [linktr.ee/littlepicaresque](https://linktr.ee/littlepicaresque).
