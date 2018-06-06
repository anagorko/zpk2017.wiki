## Tematy projektów

Symbol (2) obok tematu oznacza, że projekt może być realizowany przez dwie osoby.

***

### Game of Life (2) 

Krótki film na temat reguł gry w życie: [Stephen Hawkings The Meaning of Life (John Conway's Game of Life segment)](https://www.youtube.com/watch?v=CgOcEZinQ2I).

[Symulator](http://www.bitstorm.org/gameoflife/) działający w przeglądarce.

Oprócz kanonicznych istnieją [inne zestawy reguł](http://robert.nowotniak.com/pl/artificial-intelligence/GameOfLife/), które też można implementować.

#### Implementacje

##### Marek Sztyk, Robert Soczewica

Wstępne ustalenia: rozbudowany interfejs (implementowany przez jedną osobę) + własny zestaw reguł pozwalający na mieszanie komórek rozwijających się według innych reguł na jednej planszy (implementowany przez drugą osobę)

##### O. Voronkova

Wstępne ustalenia: predefiniowana lista zestawów reguł; predefiniowana lista pozycji startowych; prosty edytor (możliwość zatrzymana/wznowienia symulacji i zmiany stanu komórki)

##### K. Chyrowicz

Wstępne ustalenia: implementacja Wire World

Prototyp (23.05): implementacja za pomocą Qt Creator (nie Allegro); sama symulacja odbywa się w widget-cie QGraphicsScene

***
### Mrówka Langtona 

Zasady: [[https://www.youtube.com/watch?v=nF7AGa7CV8s]]  

#### Implementacje

##### K. Kleszcz

Wstępne ustalenia: skalowane pole symulacji, edytor pozycji: kilka mrówek, zmiana koloru pola; dwa kolory

Prototyp (23.05): potrzebna jest separacja funkcjonalności klas Plansza, Mrówka (np. metoda .wykonajRuch(Plansza) w klasie Mrówka)

##### K. Prus 

Wstępne ustalenia: kilka kolorów, ale jedna mrówka

***
### Symulator fizyki 2D
  
Poglądowa demonstracja: [[https://www.youtube.com/watch?v=YJHAiUFs6IQ&spfreload=10]]

***
### Traffic Simulator

Poglądowa demonstracja: [[https://www.youtube.com/watch?v=iHzzSao6ypE]]

***
### Fraktal Mandelbrota, IFS 

[Mandelbrot fractal zoom](https://www.youtube.com/watch?v=G_GBwuYuOOs)

[Iterated Function System](https://www.youtube.com/watch?v=53AOzJsGizA)

Temat z trzema gwiazdkami: [Mandelbulb](https://www.youtube.com/watch?v=xO5fXGqeM5c)

#### Implementacje

##### Piotr Sadura

Wstępne ustalenia: fraktale Mandelbrota i Julii (zaimplementowane jako obiekty dziedziczace ze wspolnej klasy) wraz z interfejsem pozwalajacym na skalowanie i zapisywanie obrazu.

***
### Wykresy funkcji 2D 

[Przykład](http://www.qtiplot.com/doc/manual-en/pics/direct-function-plot.png)

#### Implementacje

##### K. Żurawska

Wstępne ustalenia (23.05): rysowanie wykresów wielomianów; osobna klasa reprezentująca wielomiany; osobna klasa rysująca wykresy.

***
### Wykresy funkcji 3D (2)
 
[Przykład](https://www.google.pl/#q=sin(x)*cos(y))

***
### Bryły w 3D 

[Przykład](https://www.youtube.com/watch?v=DHPLn2fH2UI)

#### Implementacje

##### A. Głowacka

Wstępne ustalenia: obracanie, skalowanie; w środku: klasa bazowa Bryla + podklasy implementujące różne bryły.

***
### Bryły w 3D z przesłanianiem (2)

Jak wyżej, ale bryły ze ścianami

#### Implementacje

##### A. Boiko, V. Sukhovetskyi 

Wstępne ustalenia: bryły wypukłe, kolor ściany zależny od kąta, ściany z tyłu przesłonięte, możliwość skalowania i obracania; kilka różnych brył

Kolejne ustalenia (23.05): klasy Wierzchołek, Krawędź, Ściana, Bryła. Transformacje na wierzchołkach

***
### Flashcard Application

Inspiracja: [Mnemosyne](http://mnemosyne-proj.org/features), Super Memo

***
### Flappy Bird 

#### Implementacje

##### M. Lamus

Wstępne ustalenia (06.06): klasy przeszkoda, gracz, scena. Sama gra.

***
### Uwaga zakręt (2)

[Achtung Die Kurve! ESL Night Cup Finals](https://www.youtube.com/watch?v=3klMMYqXTpA&spfreload=10)

***
### Lunar Lander 

[Lunar Lander](https://www.youtube.com/watch?v=IA00gtKia5s&spfreload=10)

***
### Space Invaders 

#### Implementacje

##### N. Stopyra

Wstępne ustalenia (23.05): osobne klasy reprezentują gracza, stworki, pociski i bomby

***
### Asteroids

(temat nie wybrany)

***
### Sokoban (2)

[Level 50](https://www.youtube.com/watch?v=TgWibgp2NwM)

***
### Arkanoid (2) 

#### Implementacje

##### J. Stankiewicz, M. Tsuman

Wstępne ustalenia (23.05): klasy Paddle, Brick, Ball; detekcja kolizji piłeczki z klockami - prostokąt z kołem

***
### Boulder Dash (2)

[c64 longplay](https://www.youtube.com/watch?v=FiEVfa1OK_o)

***
### Lazarus (2)

[Lazarus game](https://www.youtube.com/watch?v=XXHWNhzhGXc)

***
### Tetris 

#### Implementacje

##### Sz. Lesiak, W. Mazur

Wstępne ustalenia: tetris dwuosobowy

Prototyp (23.05): klasy Plansza, Klocek z dziedziczeniem

##### P. Stępień

Wstępne ustalenia (23.05): ekran początkowy, gra, ekran końcowy (nie zapisujemy wyników); Obiekty: klocki, reprezentowane tablicą 4x4 zero-jedynkową, obrót wokół środka tablicy; w podklasach konstruktory tworzące różne kształty klocków

##### A. Rokicka

Wstępne ustalenia (06.06): gra, tabela wyników; Obiekty: klocki, reprezentowane tablicą 4x4 zero-jedynkową, obrót wokół środka tablicy; w podklasach konstruktory tworzące różne kształty klocków

***
### Graph war 

***
### Tower Defense 

#### Implementacje

##### B. Kościug, C. Czerwiński

Prototyp (23.05, C. Czerwiński): czytanie sceny z pliku; obiekty reprezentujące wieże, stworki, ataki; panel informacyjny z prawej strony ekranu; kierunek poruszania się po ścieżce zakodowany w pliku

***
### Side scroller

#### Implementacje

##### P. Raczkowski

Wstępne ustalenia (23.05): klasy gracz, przeszkody, bonusy, powierzchnia

***
### Frogger

(temat nie wybrany)

***
### Lemmings

#### Implementacje

#####  A. Jarzębska 

Prototyp (23.05): kafelki, czytanie sceny z pliku, abstrakcyjna klasa bazowa Leming, podklasy reprezentujące różne lemingi

***
### Symulacja grawitacji

#### Implementacje

#####  M. Walczyński

Wstępne ustalenia: interfejs pozwalający na dodawanie/usuwanie obiektów

***
### Saper

#### Implementacje

##### A. Kravtsova

Wstępne ustalenia (23.05): klasy plansza, interfejs; flood fill po kliknięciu pustego pola

***
### Warcaby

#### Implementacje

##### M. Bylicki, M. Lapina

Prototyp (23.05): do dodania klasy Plansza, Ruch (skąd-dokąd, nie sekwencja), generowanie ruchów; reguły gry: wykonujemy półruchy, plansza pamięta czyj ruch i ewentualnie którym pionkiem trzeba bić

***
### Analiza techniczna indeksu

#### Implementacje

##### P. Malicki, A. Kozdój

Wstępne ustalenie: pobieranie danych z internetu, wybór indeksu i analiza techniczna; wykres, statystyki

***
### Zombie Game

#### F. Szubzda

Wstępne ustalenie (30.05): [inspiracja](https://www.youtube.com/watch?v=QJ_bFOqtTzY)

***
### Pac Man

#### B. Paszko

Wstępne ustalenie (30.05): oparty na kafelkach
