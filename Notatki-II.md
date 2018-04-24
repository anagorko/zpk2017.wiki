# Notatki do zajęć - część II

## 25 kwietnia 2018

### Projekty

## 18 kwietnia 2018

### Biblioteka Allegro

* [Instalacja i konfiguracja Allegro w Code::Blocks](https://raw.githubusercontent.com/anagorko/zpk2014/master/z7/allegro_codeblocks.pdf)
* [First steps](https://github.com/anagorko/zpk2017/blob/master/allegro/first_steps.cpp)
* Moduł [Allegro Primitives](https://www.allegro.cc/manual/5/primitives.html)
* [Wyświetlanie czcionek](https://github.com/anagorko/zpk2017/blob/master/allegro/font.cpp)
* Moduł [Allegro Font](https://www.allegro.cc/manual/5/font.html)
* Interakcja z użytkownikiem: [przycisk zamknięcia okna](https://github.com/anagorko/zpk2017/blob/master/allegro/close_window.cpp)
* Interakcja z użytkownikiem: [mysz](https://github.com/anagorko/zpk2017/blob/master/allegro/mouse.cpp)
* Łączymy wszystko razem: [kolejka zdarzeń](https://github.com/anagorko/zpk2017/blob/master/allegro/kolejka_zdarzen.cpp)

### Analiza programu

```c++
#include<iostream>
using namespace std;

#include <allegro5/allegro.h>
#include <allegro5/allegro_primitives.h>
#include <math.h>

const int w = 800;
const int h = 600;

const double a = -3.14;
const double b = 3.14;

double sup, inf, v[w];

double f(double x)
{
    return sin(x);
}

int zero_x()
{
    return w * (0 - a) / (b - a);
}

int zero_y()
{
    return h * (0 - inf) / (sup - inf);
}


void calculate()
{
    sup = -1000000;
    inf = 1000000;
    
    for (int i = 0; i < w; i++) {
        v[i] = f( a + ((b - a) * i) / w );
        
        if (v[i] > sup) { sup = v[i]; }
        if (v[i] < inf) { inf = v[i]; }
    }
    
    cout << "sup = " << sup << endl;
    cout << "inf = " << inf << endl;
}

int main(int argc, char** argv)
{
    ALLEGRO_DISPLAY       *display = NULL;
 
    al_init();
    al_init_primitives_addon();

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
 
    display = al_create_display(w, h);

    calculate();
    
    al_clear_to_color(al_map_rgb(0,0,0));     
    al_draw_line(0, zero_y(), w, zero_y(), al_map_rgb(255,255,255), 2);
    al_draw_line(zero_x(),0, zero_x(), h, al_map_rgb(255,255,255), 2);

    for (int i = 0; i < w; i++) {
        al_draw_pixel(i, h - (v[i] / (sup - inf) * h + zero_y()), al_map_rgb(255,255,255));
    }
    
    al_flip_display();
    
    al_rest(3);
    al_destroy_display(display);    

    return 0;
}
```

### Zadanie

* Zadanie [Iteracje - smok Heighwaya](http://www.cke.edu.pl/images/_EGZAMIN_MATURALNY_OD_2015/Arkusze_egzaminacyjne/2009/informatyka/PR_2.pdf).

> Dla ciekawych polecam: [artykuł z Delty](http://www.deltami.edu.pl/temat/matematyka/zastosowania/2011/06/26/Uklady_iterowanych_przeksztalcen/), [fractal art](https://www.google.com/search?site=&tbm=isch&source=hp&biw=1280&bih=625&q=fractal+art&oq=fractal+art&gs_l=img.3..0j0i30l9.620.1728.0.1808.11.10.0.1.1.0.85.619.10.10.0....0...1ac.1.64.img..0.11.621.o8TV-D3in_c), [Mandelbulb](https://youtu.be/xO5fXGqeM5c).

## 11 kwietnia 2018

### Wstęp

* Rekurencja vs iteracja
* Złożoność obliczeniowa

### Wyszukiwanie binarne

Wyjaśnienie działania algorytmu podczas zajęć. Dodatkowe informacje [można znaleźć na stronie MAIN2](http://main2.edu.pl/main2/courses/show/7/5/).

**Zadanie 1.** Napisz funkcję implementującą wyszukiwanie elementu o zadanej wartości w danym wektorze.

```c++
int binary_search(vector<int> &w, int a);

// zwraca indeks elementu a w wektorze w lub -1 jeżeli nie ma tego elementu
// wektor w jest uporządkowany w kolejności rosnącej
```

**Zadanie 2.** Napisz funkcję zliczającą liczbę wystąpień elementu `a` w wektorze `w`.

```c++
int number_of(vector<int> &w, int a);

// zwraca liczbę wystąpień elementu a w wektorze w (0 jeżeli nie ma tego elementu)
// wektor w jest uporządkowany w kolejności rosnącej
```

**Zadanie 3.** Zadanie [Akcelerator](http://main2.edu.pl/c/konkurs-podstaw-algorytmiki/p/akc/)

**Zadanie 4.** Zadanie [Zagadka Nicolo Tartaglii](http://main2.edu.pl/c/konkurs-podstaw-algorytmiki/p/tar/)

### Sortowanie

* Sortowanie bąbelkowe (bubble sort)
* Sortowanie szybkie (quick sort)
* Sortowanie przez scalanie (merge sort)

**Zadanie 5.**

Napisz implementacje algorytmów sortowania bąbelkowego i przez scalanie, implementując metody bubble_sort i merge_sort w poniższym programie.

```c++
#include <iostream>
#include <chrono>
#include <cstdio>
#include <stdlib.h>
using namespace std;

void swap(int &a, int &b)
{
    int c = a; a = b; b = c;
}

// sortuje t[p] .. t[k - 1] - bez t[k] !
void bubble_sort(int t[], int p, int k)
{
    // DO ZAIMPLEMENTOWANIA
}

// sortuje t[p] .. t[k - 1] - bez t[k] !
void merge_sort(int t[], int p, int k)
{
    // DO ZAIMPLEMENTOWANIA
}

void test(int n)
{
    int t1[n], t2[n];
    
    for (int i = 0; i < n; i++) {
        t1[i] = t2[i] = rand();
    }

    cout << "Table size: " << n << endl;

    auto start = chrono::steady_clock::now();
    bubble_sort(t1, 0, n);
    auto end = chrono::steady_clock::now();

    auto diff_bubble = end - start;

    start = chrono::steady_clock::now();
    merge_sort(t2, 0, n);
    end = chrono::steady_clock::now();

    auto diff_merge = end - start;

    for (int i = 0; i < n - 1; i++) {
        if (t1[i] > t1[i + 1]) {
            cout << "  Wrong answer - bubble sort." << endl; break;
        }
        if (t2[i] > t2[i + 1]) {
            cout << "  Wrong answer - merge sort." << endl; break;
        }
    }
    
    cout << "  Bubble sort time: " << chrono::duration <double> (diff_bubble).count() << endl;
    cout << "  Merge sort time: " << chrono::duration <double> (diff_merge).count() << endl;
    cout << "  Ratio: " << (chrono::duration <double> (diff_bubble).count() / chrono::duration <double> (diff_merge).count()) << endl;
}

int main()
{
    test(100);
    test(1000);
    test(10000);
    test(20000);
    test(30000);
    test(50000);
    test(100000);
}
```

### Algorytm Euklidesa

Algorytm oparty na wzorach
```
NWD(a, b) = NWD(a, b - a)

NWD(a, 0) = a

NWD(a, b) = NWD(a, b % a)
```

**Zadanie 6.** Zaimplementuj algorytm Euklidesa w wersji iteracyjnej. Napisz funkcję

```c++
int nwd(int a, int b);
```

obliczającą największy wspólny dzielnik w pętli. Złożoność algorytmu powinna być logarytmiczna.

**Zadanie 7.** Zaimplementuj algorytm Euklidesa w wersji reukrencyjnej. Napisz funkcję

```c++
int nwd(int a, int b);
```

obliczającą największy wspólny dzielnik rekurencyjnie wywołując samą siebie. Złożoność algorytmu powinna być logarytmiczna.

## 4 kwietnia 2018

### Stos - implementacja

Rozwiązanie zadania z poprzednich zajęć. Kod wraz z "kalkulatorem" można [znaleźć w repozytorium](https://github.com/anagorko/zpk2017/blob/master/stack/stack.cpp).

```c++
class Stack
{
    class Element
    {
        public:
            Element* prev;
            float value;
    };

    Element* t;
    
public:
    Stack();    // inicjalizuje pusty stos
    ~Stack();   // kasuje wszystkie elementy
    
    void pop();   // kasuje gorny element stosu
    float top();  // zwraca wartosc na gorze stosu
    
    bool empty();     // true = stos jest pusty
    void push(float); // umieszcza wartosc na wierzcholku stosu
};

Stack::Stack() 
{
    t = NULL;
}

Stack::~Stack()
{
    while (!empty()) pop();
}

void Stack::pop()
{
    if (empty()) return;

    Element* p = t -> prev;
    delete t;
    t = p;
}

float Stack::top()
{
    return t -> value;
}

bool Stack::empty()
{
    return t == NULL;
}

void Stack::push(float v)
{
    Element* p = t;
    t = new Element;

    t -> value = v;
    t -> prev = p;
}
```

### Dziedziczenie

```c++
class A
{
public:
    void p() { cout << "funkcja p() z klasy A" << endl; }
};

class B : public A
{
public:
    void q() { cout << "funkcja q() z klasy B" << endl; }
};

int main()
{
    B b;
    b.p();
    b.q();
}
```

### Polimorfizm

```c++
class A
{
public:
    void p() { cout << "funkcja p() z klasy A" << endl; }
    virtual void q() { cout << "funkcja q() z klasy A" << endl; }
};

class B : public A
{
public:
    virtual void q() { cout << "funkcja q() z klasy B" << endl; }
};

class C : public A
{
public:
    void p() { cout << "funkcja p() z klasy C" << endl; }
};

int main()
{
    A a;

    a.p();
    a.q();

    A* b = new B;

    b -> p();
    b -> q();

    A* c = new C;

    c -> p();
    c -> q();

    C* c2 = static_cast<C*>(c);

    c2 -> p();
    c2 -> q();
}
```

### ABC - Abstract Base Class (interfejs, abstrakcyjna klasa bazowa)

Zaprojektujemy klasy, których obiekty reprezentować będą figury geometryczne dobrze znane ze szkoły - koła, okręgi, trójkąty, czworokąty, prostokąty, kwadraty, deltoidy i inne.

Naszym życzeniem jest, by figury te można było skalować, przesuwać i obracać, obliczać ich pole a w przyszłości - rysować na ekranie.

Nasze życzenia spełni klasa, której interfejs wygląda w następujący sposób.

```c++
class Figure
{
public:
    double area();
    
    void scale(double);
    void translate(double, double);
    void rotate(double);
};
```

Krótki namysł pokazuje problem, w jaki sposób reprezentować tak różne figury jak okrąg czy deltoid. Przychodzi nam tu z pomocą mechanizm dziedziczenia. Pozwala on nam wychwycić cechy wspólne różnych klas (ale mających cechy wspólne) w jednej klasie nadrzędnej, nazywanej interfejsem. Z zasady interfejs powinien być klasą abstrakcyjną, w której nie implementuje się żadnych metod. Wymaga to dodania kilku ozdobników do powyższego kodu.

```c++
class Figure
{
public:
    virtual double area() = 0;
    
    virtual Figure* scale(double) = 0;
    virtual Figure* translate(double, double) = 0;
    virtual Figure* rotate(double) = 0;
};
```
Zmieniliśmy jednocześnie typ zwracany przez metody modyfikujące z void na Figure*, by można było metody te wywoływać łańcuchowo. Dlaczego z * (czyli z użyciem wskaźnika)? Wyjaśni to następne pojęcie - polimorfizmu.

Na razie zobaczmy, jak deklarować różne klasy implementujące ten interfejs:

```c++
class Point : public Figure
{
    double x, y;
        
public:
    Point(double _x, double _y) {
        x = _x; y = _y;
    }

    Point() : Point(0.0, 0.0) {
    }
    
    virtual double area();
    virtual Figure* scale(double k);
    virtual Figure* translate(double dx, double dy);
    virtual Figure* rotate(double alpha);
    
    double distanceTo(Point p)
    {
        double dx = x - p.x;
        double dy = y - p.y;
        
        return sqrt(dx*dx + dy*dy);
    }
    
    double getX() const { return x; }
    double getY() const { return y; }
};

class Square : public Figure
{
    Point a,b,c,d;
        
public:
    Square(Point p, double x) {
        a = b = c = d = p;
        
        b.translate(x,0);
        c.translate(x,x);
        d.translate(0,x);
    }
    
    virtual double area();
    virtual Figure* scale(double k);
    virtual Figure* translate(double dx, double dy);
    virtual Figure* rotate(double alpha);
};

```

Implementacje metod area, scale, translate, rotate zostały tu pominięte, można je znaleźć w repozytorium. Klasa Point ma dodane dobrze znane metody dostępowe getX(), getY() oraz metode distanceTo(). Jak użyć takiego kodu?

```c++
int main()
{
    Point f(1.0, 2.0);
    Square g(f, 20.0);
    
    f.translate(5.0, 5.0);
    g.scale(0.5);
    
    cout << f << " pole: " << f.area() << endl;
    cout << g << " pole: " << g.area() << endl;
}
```

Powyższy kod zakłada, że dla klas Point i Square został zaimplementowany operator<<.

### Zadanie

Dopisz do pliku [`figures.cpp`](https://github.com/anagorko/zpk2017/blob/master/abc/figures.cpp) klasy Circle i Line implementujące interfejs Figure tak, by kod kompilował się z następującą funkcją `main`.

```c++
int main(int argc, char ** argv)
{
    Figure* f = new Square(Point(10.0, 20.0), 30.0);
    Figure* g = new Point(-5.0, 15.0);

    cout << *f << " ma pole " << f -> area() << endl;
    cout << *g << " ma pole " << g -> area() << endl;

    // Napisz klasy Circle i Line powyżej tak, by poniższy kod się kompilował

    Figure* c = new Circle(Point(40.0, 50.0), 5.0);
    c -> translate(10.0, 5.0);
    c -> rotate(0.5);
    cout << c << endl;

    Figure* l = new Line(Point(5.0, 7.0), Point(3.0, 2.0));
    l -> rotate(-0.2);
    l -> translate(3.0, 5.0);
    cout << l << endl;    
}

```

### Polimorfizm

```c++
class Shape
{
public:
    virtual void draw(Display) = 0;
};

class Figure
{
    virtual ostream& output(ostream&) const = 0;
    
public:
    virtual double area() = 0;
    
    virtual Figure* scale(double) = 0;
    virtual Figure* translate(double, double) = 0;
    virtual Figure* rotate(double) = 0;
    
    friend ostream& operator<<(ostream& os, const Figure& f);
};

class Point : public Figure, public Shape;
class Square : public Figure, public Shape;

int main(int argc, char ** argv)
{
    Square s1(Point(0.0, 0.0), 20.0);
    s1.translate(-10.0, -10.0);
 
    Square s2(Point(0.0, 0.0), 20.0);
    s2.translate(-10.0, -10.0);
    s2.scale(2.0);

    Point p1(0.0, 0.0);
    p1.translate(50.0, 0);

    Display d;
    d.init();

    while (true) {
        d.clear();
        s1.draw(d);
        s2.draw(d);
        p1.draw(d);
        d.show();

        usleep(10000);  

        s1.rotate(0.02);
        s2.rotate(-0.02);
        p1.rotate(0.02);
    }
}
```

Ponieważ obie klasy Point i Square implementują ten sam interfejs Figure (tzn. dziedziczą z tej samej klasy Figure), można je w pewien sposób traktować jako obiekty klasy Figure. Po co? Wyobraźmy sobie, że chcemy napisać kod rysujący nasze figury. Będzie on implementowany przez poniższą klasę.

```c++
class Display
{
public:
    void init();
    void close();
    void show();
    
    void drawPoint(double, double);
    void drawLine(double, double, double, double);
    void clear();
};
```

Jest to przykład minimalny. Metoda init() otwiera okno, w którym rysowane będą obiekty. Metoda close() je zamyka. Metoda show() wyświetla narysowaną zawartość w okienku. Metody drawPoint, drawLine i clear rysują punkt o podanych współrzędnych, odcinek o podanych końcach i czyszczą zawartość okna.

Będziemy chcieli, by nasze figury implementowały metodę draw(), rysującą je na ekranie.

Nie żądamy, by każda figura "umiała się" narysować. Będą to umiały te figury, które implementują interfejs Shape.

```c++
class Shape
{
public:
    virtual void draw(Display) = 0;
};
```

Wykorzystamy mechanizm dziedziczenia wielokrotnego.

```c++
class Point : public Figure, public Shape
{
  // ...
```

Deklaracja ta mówi, że klasa Point dziedziczy zarówno z klasy Figure i klasy Shape - w szczególności implementuje metody tam oznaczone jako abstrakcyjne.

Działanie polimorfizmu widzimy w poniższym przykładzie.

```c++
const int n = 5;

int main(int argc, char ** argv)
{
    Figure* f[n];
    
    f[0] = new Square(Point(), 20.0);
    f[0] -> translate(-10.0, -10.0);
    
    f[1] = new Square(*static_cast<Square*>(f[0]));
    f[1] -> scale(2.0);
    
    f[2] = new Square(*static_cast<Square*>(f[0]));
    f[2] -> scale(4.0);
    
    f[3] = new Point(50.0, 50.0);

    f[4] = new Point(70.0, 70.0);
    
    Display d;
    d.init();

    while (true) {
        d.clear();
        for (int i = 0; i < n; i++) {
            dynamic_cast<Shape*>(f[i]) -> draw(d);
        }
        d.show();

        usleep(10000);  

        double m = 1.0;
        for (int i = 0; i < n; i++) {
            f[i] -> rotate(m * 0.02);
            m = -m;
        }
    }
}
```

### Zadanie domowe

Zaimplementuj metody poniższej klasy

```c++
class Polynomial
{
    vector<double> a;  // wektor współczynników
      
public:
    Polynomial(); // tworzy wielomian zerowy

    double getA(int n) const;   // metoda zwracająca współczynnik przy x^n
    void setA(int, double);     // metoda ustawiająca współczynnik przy x^n
    
    int deg() const;  // zwraca stopień wielomianu
    
    Polynomial& operator+=(const Polynomial &q);
    const Polynomial operator+(const Polynomial &q) const;  // dodawanie wielomianów

    Polynomial& operator*=(const Polynomial &q);
    const Polynomial operator*(const Polynomial &q) const;  // mnożenie wielomianów

    Polynomial& operator-=(const Polynomial &q);
    const Polynomial operator-(const Polynomial &q) const;

    bool operator==(const Polynomial &q) const;
    bool operator!=(const Polynomial &q) const;

    friend ostream& operator<<(ostream&, const Polynomial&);        
};

int main()
{
    Polynomial p, q;

    p.setA(2,3); p.setA(1,4); p.setA(0,-5);
    cout << p << endl;                         // wypisuje 3x^2 + 4x -5

    q.setA(1,2); q.setA(0,3);
    cout << q << endl;                         // wypisuje 2x + 3

    // wypisuje (3x^2+4x-5)*(2x+3)=6x^3 + 17x^2 + 2x - 15
    cout << "(" << p << ")*("<<q<<")="<<(p*q)<<endl;
}
```
