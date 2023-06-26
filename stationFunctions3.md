
<a id='anim_trigger' style=color:gray>
=== anim_trigger(<nowiki><</nowiki>block>) ===
</a>
Ta funkcja zwraca bieżący <!--[[pl///stationProperties#animationtriggers | wyzwalacz animacji ]]-->[[stationProperties#animationtriggers | wyzwalacz animacji ]] w wywołaniu zwrotnym [[stationCallbacks#cb-acontrol | CB_ACONTROL ]] .

 Przykład (animacja stacji uchwytów):

 def(8) anim_trigger(
 	animcontrol(0, SND_HORN) if(BUILT) // rozpocznij animację podczas budowy
 	ref(6) if(NEWCARGO)     // prawdopodobnie początek animacji, gdy nadejdzie ładunek
 	animcontrol(A_NOP) else // nic nie rób
 )

 def(9)callback(
 	ref(8) if(CB_ACONTROL) // kontrola animacji
 	ref(7) if(CB_AFRAME)   // klatki animacji
 	ref(1) else	       // grafika
 )


<a id='callback' style=color:gray>
=== callback(<nowiki><</nowiki>block>) ===
</a>

Ta funkcja sprawdza [[stationProperties#callbacks | <span title=incidence>wystąpienie</span> wywołania zwrotnego ]] , a jeśli tak, zwraca typ powstałego wywołania zwrotnego. Zobacz przykład powyżej.


<a id='cargo_trigger' style=color:gray>
=== cargo_trigger(<nowiki><</nowiki>block>) ===
</a>

Ta funkcja zwraca [http://www.ttdpatch.de/grfspecs/m4nfoManual/CargoTypes.html typ ładunku ] dla [[stationProperties#anim-triggers | wyzwalaczy animacji ]] ustawianych NEWCARGO lub NOCARGO.

Jeśli newGRF zainstalował [http://www.ttdpatch.de/grfspecs/m4nfoManual/TrainFunctions.html#cargotranslationtable tablicę translacji ładunku ] , typ ładunku będzie indeksem tej tabeli lub "255" (0xFF), jeśli ładunek nie jest uwzględniony w tabeli. Jeśli nie ma tabeli translacji ładunku, typ ładunku będzie po prostu [http://www.ttdpatch.de/grfspecs/m4nfoManual/CargoTypes.html typem ładunku ] zależnym od klimatu .


<span id='exclusiverights' style=color:gray>
=== exclusiverights(<nowiki><</nowiki>block>) ===
</a>

Ta funkcja zwraca liczbę miesięcy, przez które wyłączne prawa transportowe, które zostały zakupione na danym obszarze, będą nadal obowiązywać. Jeśli wartość niezerowa, stacja nie odbierze żadnego ładunku.


<a id='pbsinfo' style=color:gray>
=== pbsinfo(<nowiki><</nowiki>block>) ===
</a>

[http://www.ttdpatch.de/grfspecs/PatchManual/PathBasedSignalling.html Sygnalizacja oparta na ścieżce (PBS) ] to funkcja, która umożliwia wielu pociągom współdzielenie bloku sygnału, o ile ich trasy nie kolidują. Znacznie poprawia to wjazdy i zjazdy ze stacji, a także skrzyżowania.

Gdy pociąg zbliża się do skrzyżowania opartego na ścieżce, rezerwuje przez niego trasę. Jeśli pożądana trasa innego pociągu przecina trasę tego pociągu, czeka on na sygnał, aby zarezerwować trasę, zanim wjedzie na skrzyżowanie.

Ta funkcja zwraca następującą wartość:

{| border=1 align=left
!colspan=2 align=left|Wartość	!!Etykieta	!!Opis
|-
|7	||111	||PBSRESERVED	||zarezerwowany <span title=track>'tor'</span>
|-
|4	||100	||PBSUNRESERVED	||niezarezerwowany tor
|-
|2	||010	||PBS BRAK	||bez PBS
|}

Bity są definiowane w ten sposób, aby umożliwić łatwy powrót do przypadków innych niż PBS. Jeśli potrzebujesz grafiki pokazującej stan "niezarezerwowany" w przypadkach innych niż PBS, użyj bitu 0, ale jeśli potrzebujesz stanu "zarezerwowany" w przypadkach innych niż PBS, użyj bitu 1. Aby wyraźnie sprawdzić, czy PBS jest aktywny, czy nie, użyj bitu 2.

Wszystkie inne bity są zarezerwowane i nie wolno ich używać.

W tej chwili PBS on/off odnosi się do ustawienia przełącznika, w przyszłej wersji alfa będzie faktycznie odnosił się do tego, czy przełącznik jest włączony, a bieżący blok faktycznie korzysta z PBS.


<a id='plt' style=color:gray>
=== plt_*(<nowiki><</nowiki>block>) ===
</a>

Ten zestaw funkcji zwraca informacje o bieżącym kaflu, na której platformie się znajduje i jak daleko wzdłuż platformy. Współrzędne są zdefiniowane tak, jak pokazano na poniższym obrazku:

{| title="obraz w linku"
|-
| http://www.ttdpatch.de/grfspecs/m4nfoManual/img/stat_coord.png
|-
|}

* '''plt_axis()''' zwraca kierunek bieżącego kafla platformy, albo "0" dla kafle w kierunku x, albo "1" dla kierunku y
* '''plt_edges()''' sprawdza położenie bieżącego kafla wewnątrz stacji w odniesieniu do krawędzi stacji, [[ #plt-edges | patrz poniżej ]] .
* '''plt_even()''' zwraca "0" na parzystych numerach platform
* '''plt_index()''' zwraca indeks (pozycja na peronie, numer peronu) do stacji, licząc od północnego rogu (patrz zdjęcie po lewej). Aby uzyskać dostęp do zwracanej wartości, należy użyć funkcji pomocniczej nibble (x, y)
* '''plt_indexrev()''' zwraca indeks licząc od południowego rogu (patrz prawy obrazek)
* '''plt_length()''' zwraca długość platformy (zaczyna liczyć od północy - patrz zdjęcie po lewej)
* '''plt_midnum()''' zwraca liczbę aktualnie rysowanych platform, zaczynając od środka
* '''plt_midpos()''' zwraca pozycję na tej platformie, zaczynając od środka
* '''plt_num()''' zwraca liczbę aktualnie narysowanych platform (patrz zdjęcie po lewej)
* '''plt_numrev()''' zwraca liczbę aktualnie narysowanych peronów, zaczynając od najbardziej wysuniętej na południe krawędzi stacji (patrz prawy obrazek)
* '''plt_pos()''' zwraca pozycję na tej platformie (patrz zdjęcie po lewej)
* '''plt_posrev()''' zwraca pozycję wzdłuż tej platformy, zaczynając od najbardziej wysuniętej na południe krawędzi stacji (patrz zdjęcie po prawej)
* '''plt_size()''' zwraca rozmiar (numer peronu i długość peronu) całej stacji lub sekcji
* '''plt_tiletype()''' zwraca [[pl///stationProperties#tiletypelayout | typ kafla TTD ]] bieżącego kafla platformy
* '''plt_total()''' zwraca całkowitą liczbę platform

W zależności od typu stacji, powyższe funkcje dotyczą różnych sekcji danej stacji. W przypadku zwykłych stacji oceniana jest cała stacja; a w przypadku nieregularnych stacji liczona jest cała długość i wszystkie sąsiednie perony.

Termin  <span title="counting">"liczenie"</span> odnosi się tutaj do rozpoczynania od danego kafla i liczenia kafli we wszystkich czterech kierunkach. Dwa kierunki wyrównane z kierunkiem stacji będą długością stacji, a pozostałe dwa kierunki podają liczbę peronów, patrz rysunek. W przypadku wszystkich powyższych funkcji liczenie zatrzymuje się na krawędzi stacji, czyli na pierwszym kaflu bez stacji.

Jak pokazano na powyższym rysunku, funkcje liczą się od najbardziej wysuniętej na północ krawędzi stacji lub od jej najbardziej wysuniętej na południe krawędzi (plt_numrev(), plt_posrev() ). W przypadku funkcji plt_midpos() i plt_midnum() pozycja jest liczona od środka, tj. Środkowa kafel ma "numer platformy" = 0 i "położenie wzdłuż platformy" = 0. W przypadku parzystych długości i numerów platform środkowa kafel jest na pozycji <span title=length>długość</span>/2 <span title=resp.>odp.</span> liczba platform/2, np. dla długości = 6, jest to kafel 3 (czyli czwarty kafel ).

Aby rozróżnić między zliczaniem liczby peronów a pozycją na peronach na całej stacji lub tylko w odniesieniu do sekcji kafli stacji budowanych w powiązaniu z bieżącym kaflem, m4nfo używa funkcji nawiasu self(). Zobacz przykład poniżej.

 Przykład (sprawdź pozycję platformy i numery):

 // pojedynczy czy wieloskładnikowy?
 def(6) plt_total(
 	ref(24) if(1) // pojedynczy
 	ref(5) else   // nie pojedynczy
 )

 // pozycja na platformie
 def(7) plt_pos(
 	ref(6) if(0) // cofnij się
 	ref(3) else  // krawędź przednia lub środkowa
 )

 // indeks kafli stacji
 def(8) plt_index(
 	self(
 		cbr(2) if(nibble(0,0)) // x = 0, y = 0
 		cbr(4) if(nibble(0,1))
 		cbr(6) if(nibble(0,2))
 		cbr(8) if(nibble(1,0))
 		cbr(10) if(nibble(1,1))
 		cbr(12) else
 	)
 )

<span id='plt_edges' style=color:gray>'''plt_edges()'''</span> sprawdza położenie bieżącego kafla wewnątrz stacji względem krawędzi stacji. Funkcja zwraca półbajt z bitami ustawionymi dla każdej krawędzi stacji skojarzonej z bieżącym kaflem. Liczenie bitów rozpoczyna się zgodnie z ruchem wskazówek zegara od północno-wschodniej krawędzi, patrz rysunek:

{| title="obraz w linku"
|-
| http://www.ttdpatch.de/grfspecs/m4nfoManual/img/plt_edges.png
|}

 Przykład (użycie plt_edges do zlokalizowania kafli stacji):

 def(2) plt_edges(
 	cbr(0) if(0)
 	cbr(2) if(1)
 	cbr(4) if(2)
 	cbr(6) if(3)
 	cbr(8) if(4)
 	cbr(10) if(5)
 	cbr(12) if(6)
 	cbr(14) if(7)
 	cbr(16) if(8)
 	cbr(18) if(9)
 	cbr(20) if(10)
 	cbr(22) if(11)
 	cbr(24) if(12)
 	cbr(26) if(13)
 	cbr(28) if(14)
 	cbr(30) else
 )

{| title="obraz w linku"
| http://www.ttdpatch.de/grfspecs/m4nfoManual/img/plt_edges_2.png
|-
|}


<a id='servicedbytype' style=color:gray>
=== servicedbytype(<nowiki><</nowiki>block>) ===
</a>

Ta funkcja zwraca typ(y) pojazdów(u), które odwiedziły tę stację w przeszłości, POCIĄG, AUTOBUS, CIĘŻARÓWKA, SAMOLOT, STATEK lub dowolna kombinacja:

 Przykład (sprawdź typy pojazdów, które odwiedził):

 def(5) servicedbytype(
 	ref(4) if(BUS + TRUCK) // obsługa przez rvs
 	ref(3) else
 )


<a id='spritetype' style=color:gray>
=== spritetype(<nowiki><</nowiki>block>) ===
</a>

Ta funkcja zwraca informacje o aktualnym typie 'sprite' , tj. Czy jest to 'sprite' naziemny (GROUNDSPRITE), niestandardowy 'sprite' fundamentu (FOUNDATION) czy 'sprite' budujący (BUILDING). Aby to zadziałało, należy ustawić odpowiednią flagę ( flagi) w funkcji właściwości [[stationProperties#flags|flags() ]] stacji .

 Przykład (sprawdź nachylenie budynku):

 // naziemny sprite, fundament czy budynek?
 def(8) spritetype(
 	ref(__groundsprites) if(GROUNDSPRITE) // naziemne nakładki sprite'a
 	ref(__foundations) if(FOUNDATION)     // niestandardowe fundamenty
 	ref(__buildingsprites) else           // budowanie sprite'ów
 )

 def(9) callback(
 	ref(7) if(CB_LAYOUT)
 	ref(8) else
 )

Podczas korzystania z funkcji [[ #advanced | Advanced Sprite Layer ]] w OpenTTD dozwolony zakres wartości to 0 ... 7.


<a id='stationage' style=color:gray>
=== stationage(<nowiki><</nowiki>block>) ===
</a>

Ta funkcja zwraca wiek stacji w latach od 1920 r. Wynik jest zwracany jako WORD:

 Przykład (sprawdź wiek stacji):

 def(14) stationage(
 	ref(2) if(<40)
 	ref(4) if(41 .. 59)
 	ref(6) if(60 .. 79)
 	ref(10) else
 )


<a id='test_axis' style=color:gray>
=== test_pos(<nowiki><block>), test_posrev(<block>), test_num(<block>), test_numrev(<block>), test_length(<block>), test_total(<block>), test_axis(<block>), test_position(<block>), test_size(<block>), test_tiletype([<shift-mask>,] <</nowiki>block>) ===
</a>

Te funkcje zwracają informacje o sekcjach stacji do indywidualnego zbudowania w wywołaniu zwrotnym [[stationCallbacks#cb-tiletype | CB_TILETYPE ]] . Ten sam format, co [[ #plt | funkcje plt_* ]] powyżej, ale ponieważ te funkcje dotyczą tylko sekcji stacji, która jeszcze nie została zbudowana, nie byłoby potrzebne wywołanie funkcji self ) dla "sekcji budowanych indywidualnie".

* '''test_pos/posrev()''' zwraca pozycję kafli stacji, które mają zostać zbudowane, z kierunku NE na SW lub odwrotnie
* '''test_num/numrev()''' zwraca numer platformy kafli stacji, które mają być zbudowane, z kierunku północno-zachodniego do południowo-wschodniego lub odwrotnie
* '''test_pos/posrev()''' zwraca położenie kafla stacji, która ma zostać zbudowana, z kierunku NE na SW lub odwrotnie
* '''test_length()''' zwraca długość platform do zbudowania
* '''test_total()''' zwraca całkowitą liczbę platform do zbudowania
* '''test_axis()''' zwraca kierunek kafli platformy do zbudowania, "0" dla kierunku x lub "1" dla kierunku y
* '''test_position()''' ocenia położenie kafla do zbudowania (numer platformy i pozycja na platformie)
* '''test_size()''' zwraca rozmiar (numer platformy i długość platformy) sekcji do zbudowania
* '''test_tiletype([<shiftmask>])''' zwraca [[pl/m4nfo/Extrazi/database/stationProperties#tiletypelayout|typ kafla]] do zbudowania

Funkcje test_position() i test_size() wymagają funkcji pomocniczej [[stationProperties#tiletypelayout | nibble() ]] w celu wyodrębnienia pojedynczych zwracanych wartości.

 Przykład (traktuje kafel (0,0) jako kafel bez 'ścieżki'):

 definestation(
 	...
 	nontrack(TTD_ROOFBOTH) // Typ kafli TTD 4/5 i 6/7
 )

 ...

 def(3) test_position(
 	cbr(4) if(nibble(0,0)) // sprawia, że kafel x = 0 / y = 0 nie jest śledzony
 	cbfail() else
 )

 // menu
 def(13) callback(
 	cbr(18) if(CB_LAYOUT)
 	ref(3) if(CB_TILETYPE)
 	ref(ALL_ICON) else
 )


<a id='test_plt' style=color:gray>
=== test_plt*(<nowiki><</nowiki>block>) ===
</a>

Funkcje te umożliwiają dostęp do informacji o platformie w wywołaniu zwrotnym [[stationCallbacks#cb-slope | CB_SLOPE ]] , tj. Przed utworzeniem kafla stacji. Wszystkie funkcje liczą numery peronów i długości od najbardziej wysuniętego na północ narożnika stacji, jak pokazano [[ #plt |tutaj ]] .

* '''test_pltlength()''' całkowita długość budowanej stacji
* '''test_pltnum()''' aktualny numer platformy
* '''test_pltpos()''' przesunięcie bieżącego kafla na platformie
* '''test_plttotal()''' całkowita liczba budowanych platform

<!--===<span id='test_slope' style=color:gray>test_slope(<block>)</span>===-->
<a id='test_slope' style=color:gray>
=== test_slope(<nowiki><</nowiki>block>) ===
</a>

Podobnie jak powyżej, ale ta funkcja oblicza nachylenie pola, które ma zostać zbudowane, w powiązaniu z wywołaniem zwrotnym "sprawdzania nachylenia terenu" (CB_SLOPE). Zwracane wartości nachylenia są takie same, jak w [[ #tinfo-slope | tinfo_slope() ]] .

 Przykład (zbuduj stację na zboczach):

 def(45) test_slope(
 	ref(44) if(NORTH+WEST, NORTH+EAST) // in x: tył + przód
 	ref(44) if(SOUTH+WEST, SOUTH+EAST) // in y: tył + przód
 	DISALLOW else
 )


<a id='tinfo_flatwater' style=color:gray>
=== tinfo_flatwater(<nowiki><Coordinate>, <</nowiki>block>) ===
</a>

Ta funkcja zwraca wartość "32", jeśli kafel podana przez <współrzędna> jest kaflem płaskim/pełnym wody, w przeciwnym razie wartość nachylenia tego kafla jest zwracana w dolnych 5 bitach. Ponownie parametr współrzędnej musi być podany przez funkcję pomocniczą [[#pos | pos(<nowiki><x>, <</nowiki>y>,) ]]

Należy odnotować, że podane współrzędne nie odnoszą się do rzeczywistych współrzędnych-x/y mapy, ale są interpretowane w odniesieniu do ustawienia stacji. Oznacza to, że współrzędna y zawiera wartość ruchu na boki (między platformami), a współrzędna x jest interpretowana jako wielkość ruchu po platformie. Ujemne przesunięcia przesuwają się na północ, a dodatnie na południe.

Dotyczy to również funkcji tinfo_lclass(), tinfo_slope(), tinfo_statid() i tinfo_terrain().


<a id='tinfo_lclass' style=color:gray>
=== tinfo_lclass(<nowiki><Coordinate>, <</nowiki>block>) ===
</a>

Ta funkcja zwraca klasę krajobrazu kafla o podanych współrzędnych ('s.a.'):

{| align=left
!Wartość	!!Etykieta	!!Opis
|-
|0	||LC_TERRAIN	||<span title='bare land'>'teren'</span>, trawa, skały, pola
|-
|1	||LC_RAIL	||tory kolejowe z sygnalizacją i bez, ogrodzenia
|-
|2	||LC_ROAD	||droga, przejazdy kolejowe, zajezdnie
|-
|3	||LC_HOUSE	||budynki miejskie
|-
|4	||LC_TREES	||drzewa zależne od klimatu
|-
|5	||LC_STATIONTILE	||stacja kolejowa, lotnisko, dworzec dla ciężarówek i autobusów, dok statków
|-
|6	||LC_WATER	||woda, wybrzeże, brzeg rzeki, skład statków
|-
|7	||LC_VOID	||niewidoczne obramowanie na dolnych krawędziach mapy
|-
|8	||LC_INDUSTRYTILE	||typy kafli branżowych
|-
|9	||LC_TUNNELBRIDGE	||tunel kolejowy lub drogowy, most
|-
|10	||LC_OBJECT	||nadajnik, latarnia morska, pomnik, grunty należące do firmy, siedziba główna
|}


<a id='tinfo_slope' style=color:gray>
=== tinfo_slope(<nowiki><Coordinate>, [<shift-mask>,] <</nowiki>block>) ===
</a>

Ta funkcja zwraca upakowane bajtami informacje o nachyleniu dla kafla danej stacji. Podane informacje dotyczą najniższego narożnika kafla, np. ZACHÓD oznacza, że zachodni róg znajduje się nad najniższym rogiem itp.

Rysunek przedstawia rodzaj nachylenia, do którego należy podniesione narożniki:


[[http://www.ttdpatch.de/grfspecs/m4nfoManual/img/slopes.png | [http://www.ttdpatch.de/grfspecs/m4nfoManual/img/slopes.png link w obrazie] ]]

Równie dobrze możesz sprawdzić tak zwane "strome zbocza" (tj. Róg przeciwny do najniższego jest o dwie jednostki wyższy), używając wartości STEEP razem z trzema innymi rogami, ale pamiętaj, że stacje nie mogą być umieszczane na strome zbocze.

Dodatkowy parametr <shift-mask> może zostać zastosowany w celu dalszego udoskonalenia wyniku funkcji. Aby to zadziałało, pierwszy parametr funkcji [[ #shiftmask | shiftmask() ]] (parametr <nowiki><</nowiki>shift>) musi być ustawiony na zero (0), czyli nie ma żadnego przesunięcia. Parametr <mask> należy ustawić na rozsądną wartość, w zależności od celu, jaki ma zostać osiągnięty dzięki maskowaniu wyników.

 Przykład (sprawdź nachylenie kafla stacji):

 def(11) tinfo_slope(pos(0,0), shiftmask(0, NORTH+WEST+SOUTH+EAST),
 	cbr(10) if(0)	// płaski: w lewo <span title='ticket machine'>'automat biletowy'</span>
 	cbr(12) if(NORTH+WEST, NORTH+WEST+EAST, NORTH+WEST+SOUTH) // biletomat w lewo
 	cbr(10) if(SOUTH+EAST, SOUTH+EAST+WEST, SOUTH+EAST+NORTH) // ogrodzenie w lewo
 	cbr(40) else	// ogrodzenie po lewej i prawej stronie
 )

W tym przykładzie stoki do sprawdzenia są ograniczone do dowolnej kombinacji NORTH, WEST, SOUTH i EAST, tj. Stoki STEEP zostaną automatycznie wykluczone z gałęzi "else" .


<a id='tinfo_statid' style=color:gray>
=== tinfo_statid(<nowiki><Coordinate>, <</nowiki>block>) ===
</a>

Ta funkcja zwraca ID stacji o podanych współrzędnych kafla w stosunku do bieżącego kafla stacji w jego dolnym bajcie. Ponadto zwraca dodatkowe informacje w swoich starszych bajtach (sa):

{| align=left
! width=40 | Bit <!--&nbsp; &nbsp; &nbsp; &nbsp;-->	!!Znaczenie
|-
|0 .. 1	||<span title='Członkostwo'>'membership'</span> w kaflu (0: oryginalne TTD, 1: zdefiniowane w aktualnym newGRF, 2: zdefiniowane w zagranicznym newGRF)
|-
|2	||Kafel należy do bieżącej stacji, jeśli ustawiono bit
|-
|3	||Kafel jest równoległy (bit czysty) lub prostopadły (zestaw bitów) do bieżącej
|-
|4 .. 5	||Informacje o peronie typu TTD (0: platforma płaska; 1: platforma z budynkiem; 2: platforma z <span title=roof>'dachem'</span> po lewej stronie; 3: platforma z 'dachem' po prawej stronie)
|-
|6 .. 7	||Zastrzeżone, nie używaj
|}

Aby uzyskać dostęp do potrzebnych bitów, należy użyć funkcji pomocniczej [[ #shiftmask |shiftmask()]] . Np. Podczas sprawdzania ID kafla należy zawsze sprawdzić, czy został on zdefiniowany w aktualnym newGRF, stąd musiałbyś sprawdzić nie tylko sam ID, ale również wartość <font style=background:lightblue>0x100 + ID</font> .

Jeśli kafel w ogóle nie jest kaflem stacji, wartością zwracaną będzie 0xFFFF, tj. Wszystkie ustawione bity.

Prośba odnotowania, że pierwszy parametr tej funkcji musi być podany przez funkcję pomocniczą [[#pos|pos(<nowiki><x>, <</nowiki>y>)]]

 Przykład (sprawdź <span title="dachówki">"roof"</span> stacji):

 define(ROOFS,0x0E)
 define(_THISGRF,0x100)

 def(1) tinfo_statid(pos(0,-1), shiftmask(0,_THISGRF+ROOFS),
 	cbr(1) if(_THISGRF+ROOFS) // station-ID jest 0x0E
 	cbr(2) if(0xFFFF)         // niet stacja
 	cbr(0) else		  // inne station-ID
 )

Czasami trzeba również sprawdzić <span title="tile type">"typ kafla"</span> stacji (ponieważ <span title=identyfikatory>ID</span> mogą być takie same). Można to również zrobić:


 Przykład (sprawdź również typy kafli stacji):

 define(ROOFS,0x0E)

 def(1) tinfo_statid(pos(0,-1),
 shiftmask(0,_THISGRF+ROOFS),
	cbr(1) if(_THISGRF+ROOFS) //
station-ID is 0x0E
	cbr(2) if(0xFFFF)         // not station
	cbr(0) else		  // other station-ID
 )

<a id=tinfo-terrain>
tinfo_terrain([<nowiki><Coordinate> | REGISTER,] <</nowiki>block>)
</a>

Funkcja ta zwraca typ terenu dla bieżącej płytki stacji (s.a.). Wartości powrotu to NORMAL, DESERT, RAINFOREST i SNOW (na lub powyżej linii śniegu).

Jeśli podano dodatkowy parametr współrzędnych, zwraca się typ terenu danego kafla. Proszę odnotować, że współrzędne muszą być podane przez funkcję pomocniczą pos(<nowiki><x>, <</nowiki>y>,)

<a id=tinfo-trackconnect>
tinfo_trackconnect([<nowiki><shift-mask>,] <</nowiki>block>)
</a>

Funkcja ta zwraca bitowo zakodowane informacje o tym, czy tory kolejowe kontynuują w ośmiu kaflach przylegających do kafla stacji.

{|
!Bit	!!Wartość	!!Ustaw, jeśli kolej kontynuuje w kierunku:
|-
|0	||0x01	||+Length
|-
|1	||0x02	|| -Length
|-
|2	||0x04	||+Platforms
|-
|3	||0x08	|| -Platforms
|
|4-	||0x10	||+Length, +Platforms
|-
|5	||0x20	|| -Length, +Platforms
|-
|6	||0x40	||+Length, -Platforms
|-
|7	||0x80	|| -Length, -Platforms
|}

Poniższe zdjęcie ilustruje, jakie bity reprezentują kafle dla dwóch możliwych kierunków stacji:

[[http://ttdpatch.de/grfspecs/img/directions.png | [http://ttdpatch.de/grfspecs/img/directions.png  link w obrazie] ]]

Bits 0 do 3 jest ustawiony, jeśli jest utwór na danym kaflu i ma połączenie z kaflem stacji.Dla bitów 2, 3, stacja oczywiście nie ma połączenia z tymi kaflami, ale to nie ma znaczenia dla tej zmiennej. Bity 4 do 7 sprawdza połączenia z sąsiadującymi kaflami platform, tj. bity 4 i 5 lub <span title=resp.>p.</span>6 i 7 wskazują połączenie z tego kafla do kafla 2 lub 3.

Dodatkowy parametr <nowiki><<nowiki>shift-mask> może być stosowany w celu dalszego udoskonalania bitów wynikowych funkcji.Aby to zadziałało, pierwszy parametr funkcji shiftmes() (parametr <nowiki><</nowiki>shift>) musi być ustawiony na zero (0), tzn. nie ma żadnego przesunięcia. Parametr <nowiki><</nowiki>mask> powinien być ustawiony na rozsądną wartość, w zależności od celu osiągnięcia przy masce bitu.


 Przykład (określenie kierunku buffer'a):

 def(24) tinfo_trackconnect(
	ref(21) if(1)   // top
	ref(22) if(2)   // bottom
	ref(25) if(4,8) // sideways - only on (false) slope
	ref(23) else    // double buffer
 )

<a id=tinfo-trackexist>
tinfo_trackexist([<nowiki><shift-mask>,] <</nowiki>block>)
</a>

Funkcja ta zwraca bitowo zakodowane informacje o tym, czy na kaflu znajdują się szyny i pomija, czy szyna jest połączona ze stacją, czy też nie. Bit-zakodowane wyniki są obsługiwane w taki sam sposób, jak w przypadku tinfo_trackconnect().

<a id=tinfo-tracktype>
tinfo_tracktype(<nowiki><</nowiki>block>)
</a>

Funkcja ta zwraca typ toru kolejowego, z 0 = regularną szyną, 1 = elektryczna szyna, 2 = jednoszyna, 3 = maglev, i dowolną dodatkową szyną zgodnie z jego [http://ttdpatch.de/grfspecs/m4nfoManual/RailtypeProperties.html liczbą slotów] .

<a id=tinfo-water>
tinfo_water(<nowiki><Coordinate> | REGISTER, <</nowiki>block>)
</a>

Funkcja ta zwraca wartość "1", jeśli płytka podana przez <nowiki><</nowiki>coordinate> jest pełną wodą lub płytką wybrzeża, inaczej zwracana jest "0".Ponownie, parametr współrzędnych musi być podany przez funkcję pomocniczą [[stationFunctions#pos |pos(<nowiki><x>, <</nowiki>y>,) ]]


 Przykład (sprawdzenie wody w pobliżu stacji):

 def(47) tinfo_water(pos(-1,0), // back
	ref(2) if(1)           // is water
	ref(46) else
 )

<a id=tinfo-waterclass>
tinfo_waterclass(<nowiki><Coordinate> | REGISTER, <block</nowiki>>)
</a>

Funkcja ta zwraca "klasę wody" kafla podanej przez współrzędne. Wartości klasy wody są następujące::

{|
! colspan=2 | Wartość	!!Znaczenie
|-
|0	||WC_LAND	||Undefined / land
|-
|1	||WC_SEA	||Sea, ocean
|-
|2	||WC_CANAL	||Canal
|-
|3	||WC_RIVER	||River
|}

W przeciwieństwie do klasy krajobrazu "woda", "water class" nie zmienia się, gdy kafle wodne są budowane, np. przez obiekt pokazujący statek. Użycie tinfo_waterclass() może być przydatne w tym przypadku.

Ponownie, parametr współrzędnych musi być podany przez funkcję pomocniczą [[stationFunctions#pos |pos(<nowiki><x>, <</nowiki>y>) ]]

<a id=yearbuilt>
yearbuilt(<nowiki><</nowiki>block>)
</a>

Ta funkcja zwraca rok, w którym zbudowano stację. Podstawowy rok to 1920.


 Przykład (sprawdzanie lat budowania punktów trasy):

 def(4) yearbuilt(
	cbr(2) if(<1940)
	cbr(4) if(1940 .. 1959)
	cbr(6) if(1960 .. 1979)
	cbr(8) if(1980 .. 1999)
	cbr(10) else
 )

<a id=random>
random(<nowiki><list::trigger>, <randombit>, <</nowiki>list::reference>)
</a>

W przeciwieństwie do wyżej wymienionych funkcji, których wyniki są zawsze określane przez przewidywalną decyzję, można również użyć funkcji losowych do wybrania jednego z kilku zestawów graficznych lub wyników wywołania.

<a id=Description>
{|
| Opis
|}</a>

<a id=list-trigger>
<nowiki><</nowiki>list::trigger>
</a>

{|
!<span title=Trigger>'Uruchamianie'</span>	!!Znaczenie
|-
|BUILT	||when constructed (no trigger)
|-
|NEWCARGO	||new cargo waiting
|-
|NOCARGO	||no more cargo
|-
|ARRIVE	||train arrives (starts unloading/loading)
|-
|LEAVE	||train leaves (done unloading & loading)
|-
|LOADING	||train loads or unloads cargo
|-
|PBSRESERVE	||train reserves platform (using PBS)
|-
|ALLTRIGGERS	||re-randomize only if all triggers have occurred
|}

Nota również, że żaden z powyższych wyzwalaczy nie uruchomi się, chyba że funkcja właściwości [[stationProperties#setcargotriggers |setcargotriggers()]] ma co najmniej jeden zestaw wyzwalaczy. NEWCARGO zostanie uruchomiony dla każdego typu ładunku ustawionego w setcargotriggers(), ale NOCARGO zostanie uruchomiony tylko wtedy, gdy wszystkie typy ładunku nie będą już czekać. <span title=Triggers>'Wyzwalacze'</span> ARRIVE, LEVE i PBSRESERVE są uruchamiane bez względu na to, jakie typy ładunków transportują pociągi, o ile co najmniej jeden wyzwalacz został ustawiony.

Wyzwalacze 'Triggers' ARRIVE, LEVE, LOADING i PBSERVE mają wpływ tylko na platform ę, na której występują, jak również losowe bity stacji, ale nie na inne platformy.

Ponieważ już występujące <span title=triggers>'wyzwalacze'</span> są przechowywane tylko raz na stację (bez rozróżniania kafli lub typów ładunków), dodanie ALLTRIGGERS do losowych <spam title=triggers>'wyzwalaczy'</span> nie ma większego sensu dla stacji.

<a id=randombit>
<nowiki><</nowiki>randombit>
</a>

Stacje mają 16-losowe bity (bits 0 .. 15) dzielone dla całej stacji, i 4 losowe bity (bits 16 .. 19) na kafel stacji. TTDPatch wprowadza tylko 8 shared random bits, tj. bits 8 .. 15-tki zawsze zero.

Ustawianie randombitu określa pierwszy bit, który zostanie ponownie randomizowany, a także opiera się na losowej grafiki. Tylko te bity, które się uruchomią, zostaną ponownie randomizowane. Dzięki temu możliwe będzie posiadanie niezależnych zestawów bitów dla niezależnych wyzwalaczy.Łączna liczba użytych bitów to 2-logarytm liczby użytych odniesień, np. w przypadku odniesień 16, używa się 4-bitów.

Aby uzyskać losowość opartą na kaflach, należy użyć randombit=16 i kilku odniesień nie więcej niż 16 (ponieważ tylko cztery losowe bity są dostępne na kafla).

<a id=list-reference>
<nowiki><</nowiki>list::reference>
</a>

Liczba referencyjnych zestawów do wyboru musi być mocą 2, tj. 2, 4, 8, 16 itp.


 Przykład (4 różne stany ładunkowe):

 def(13)
 random(ARRIVE,16,ref(1),ref(2),ref(2),ref(3))

 def(13) random({ARRIVE, LEAVE},16,ref(1),ref(2),ref(2),ref(3))

<a id=re-randomisation>
re-randomisation
</a>

Należy odnotować, że powtórna randomizacja, zarówno w TTDPatch, jak i w OpenTTD, ma miejsce tylko w łańcuchu graficznym, ale nie w przypadku połączeń zwrotnych.Oznacza to, że jeżeli w ła ńcuchu Callbacka stosuje się losowe działanie i powinno ono ponownie randomizować bity wyzwalające, w łańcuchu graficznym musi być dodane "dummy" losowe działanie, tylko po to, by ponownie losować bity.

W związku z tym, do wykorzystania funkcji losowych w łańcuchach 'Callbacku', m4nfo zapewnia dwie specjalne funkcje:

<a id=randomcb>
randomcb(<nowiki><label>, <list::trigger>, <randombit>, <</nowiki>list::reference>)
</a>

Funkcja ta jest używana w łańcuchach Callback, podobnie jak normalna funkcja random() jest używana w łańcuchu graficznym, z wyjątkiem tego, że nigdy nie zmieni 'randomizy' określonego(nych) wyzwalacza(czy).Zamiast tego, jest to wykonywane przez funkcję

<a id=rerandom>
rerandom(<nowiki><label>, <</nowiki>block>)
</a>

który musi być umieszczony w łańcuchu graficznym. Poprzez określenie różnych etykiet, różne randomizacje mogą być stosowane równolegle. Patrz przykład.


 Przykład (2 różne re-randomizacje):

 // top platform
 def(6) randomcb(_TOP, ARRIVE, 16, ref(1), ref(2), ref(2), ref(3))

 // bottom platform
 def(7) randomcb(_BOTTOM, {ARRIVE, NOCARGO}, 16, ref(1), ref(2))

 def(8) plt_num(
	self(
		ref(6) if(0) // top platform
		ref(7) else  // bottom
	)
 )

 [...]

 def(9) rerandom(_TOP,
	ref(0) // graphics
 )

 def(10) rerandom(_BOTTOM,
	ref(0) // graphics
 )

 def(11) plt_num(
	self(
		ref(9) if(0) // top platform
		ref(10) else // bottom
	)
 )

 // check callbacks
 def(12) callback(
	ref(8) if(CB_LAYOUT) // callback
	ref(11) else	     // graphics/re-randomisation
 )

<a id=Auxiliary-functions>
==== Auxiliary functions =====
</a>

Funkcje pomocnicze są używane w kontekście niektórych z powyższych funkcji.Jako takie, nie dostają def() ani nie mają ref() niczego innego. Są one wykorzystywane głównie do oceny specjalnych parametrów dla funkcji wydajności.

<a id=addmodulo>
addmodulo(<nowiki><add>,<</nowiki>modulo>)
</a>

Funkcja ta dostosowuje wynik funkcji do bardziej użytecznego zakresu.Pierwszy parametr określa wartość dodaną do wyniku, a drugi parametr określa moduł (reszta podziału według) na sumę wyników funkcji i pierwszego parametru.


 Przykład (checking platform number):

 def(10) plt_midnum(addmodulo(1,2),
    self(
	ref(5) if(1)
	ref(6) else
    )
 )

<a id=nibble>
nibble(<nowiki><</nowiki>Coordinate>)
</a>

Ta funkcja służy do sprawdzania zwróconej wartości współrzędnych spakowanych w bajtach w zwykłej formie (<nowiki><x>, <</nowiki>y>). Zakres parametrów to [-8 ... +7], zarówno dla przesunięć x, jak i y. Na przykład zobacz tutaj.

<a id=pos>
pos(<nowiki><</nowiki>Coordinate>)
</a>

Ta funkcja dostarcza podane współrzędne w postaci upakowane bajtami do innej funkcji. Zakres parametrów to [-8 ... +7], zarówno dla współrzędnych x, jak i y. Prośba odnotowania, że współrzędna (0,0) odnosi się do samego kafa. Przykład patrz poniżej.

<a id=self>
self(<nowiki><</nowiki>Block>)
</a>

Funkcja ta definiuje poziom hierarchii.Zamiast całej stacji, tylko część kafli stacji budowana w połączeniu z bieżącym kaflem jest adresowana przez odpowiednią funkcję działania, zob. tutaj przykłady.

<a id=shiftmask>
shiftmask(<nowiki><shift>,<</nowiki>mask>)
</a>

Funkcja ta dostosowuje wynik funkcji do bardziej użytecznego zakresu.Pierwszy parametr definiuje wartość przesunięcia w prawo wyniku, a drugi parametr podaje wartość, z którą do <spam title=AND>I</span> wynik po przesunięciu.

Prośba odnotowania, że w danym kontekście parametr <nowiki><</nowiki>mask> może mieć rozmiar WORD.


 Przykład (sprawdzanie nachylenia kafla):

 //  (middle)
def(8)
 tinfo_slope(pos(0,0),shiftmask(0,NORTH+SOUTH),
	ref(5) if(NORTH)
	ref(6) if(SOUTH)
	ref(7) else
 )
