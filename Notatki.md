# Notatki do zajęć

## 28 lutego 2018.

### Na początek - motywacja

Zadanie i jego rozwiązanie (niepełne).

> **1.** Dane są proste k, l, m. Wyznacz środek ciężkości trójkąta, którego boki zawarte są w tych prostych.
> Prosta k zadana jest równaniem `2x-3y+4=0`, prosta l zadana jest równaniem `y = -x + 10`, prosta m przechodzi przez punkty `(0,0)` i `(-1,5)`.

```c++
int main()
{
	Line k(2,-3,4);
	Line l(1,1,-10);
	Point X(0,0);
	Point Y(-1,5);
	Line m(X,Y);

	Point A = k.intersection(l);
	Point B = l.intersection(m);
	Point C = m.intersection(k);

	Point Bp(A,C);	// srodek boku AC
	Point Ap(B,C);

	Line sb(B,Bp);	// srodkowa z wierzcholka B
	Line sa(A,Ap);

	Point S = sa.intersection(sb);

	cout << "S(" << S.getX() << "," << S.getY() << ")" << endl;

	return 0;
}
```

### Klasy i obiekty. Kapsułkowanie. Konstruktory.

* Klasy i obiekty - [prezentacja](https://github.com/anagorko/zpk2017/blob/master/z2/obiekty.pdf).

### Przykład - punkty, proste, okręgi

Naszym celem jest utworzenie klas, które mogą reprezentować podstawowe obiekty płaskiej geometrii analitycznej i za pomocą których można rozwiązać proste zadania rachunkowe, takie jak dwa zadania podane poniżej.

> **1.** Dane są proste k, l, m. Wyznacz środek ciężkości trójkąta, którego boki zawarte są w tych prostych.
> Prosta k zadana jest równaniem `2x-3y+4=0`, prosta l zadana jest równaniem `y = -x + 10`, prosta m przechodzi przez punkty `(0,0)` i `(-1,5)`.

> **2.** Wyznacz środek i promień okręgu opisanego na tym trójkącie.

#### Krok 1. Plan.

* Jakiego typu dane chcemy reprezentować? (jasne: punkty, proste, okręgi; coś jeszcze? odcinki, ...?)
* Jakie chcemy wykonać operacje?
  * punkty: definiowanie punktu, odległość pomiędzy punktami, środek odcinka
  * proste: definiowanie (za pomocą równania, dwóch punktów, ...), wyznaczanie punktu przecięcia z inną prostą
  * okręgi: definiowanie (trzy punkty, promień i środek, ...), wyznaczanie środka, promienia, równania

#### Krok 2. Interfejsy klas

```c++
class Point
{
public:
	Point(float, float);	// tworzymy punkt o zadanych współrzędnych
	Point(Point, Point);	// tworzymy punkt na środku pomiędzy dwoma innymi

	float dist(Point);	// obliczamy odległość od drugiego punktu

	float getX();
	float getY();

	void setX(float);
	void setY(float);
};

// możliwa alternatywa:
Point mid_point(Point, Point);

class Line
{
public:
	Line(float, float, float);
	Line(Point, Point);

	Point intersection(Line l);
};

class Circle
{
public:
	Circle(Point, Point, Point);
	Circle(Point, float);

	Point getCenter();
	float getRadius();
	string getEquation();
};
```

Jak za pomocą tych klas możemy rozwiązać pierwsze zadanie? Spodziewamy się, że zadziała np. następujący kod:

```c++
int main()
{
	Line k(2,-3,4);
	Line l(1,1,-10);
	Point X(0,0);
	Point Y(-1,5);
	Line m(X,Y);

	Point A = k.intersection(l);
	Point B = l.intersection(m);
	Point C = m.intersection(k);

	Point Bp(A,C);	// srodek boku AC
	Point Ap(B,C);

	Line sb(B,Bp);	// srodkowa z wierzcholka B
	Line sa(A,Ap);

	Point S = sa.intersection(sb);

	cout << "S(" << S.getX() << "," << S.getY() << ")" << endl;

	return 0;
}
```

#### Krok 3. Implementacja

Specyfikacja może zawierać pewne luki - była pisana na sucho. Zapełnimy je podczas implementacji.

Implementacja klasy `Point` nie nastręcza trudności:

```c++
#include<math.h>

class Point
{
	float x,y;

public:
	// tworzymy punkt o zadanych współrzędnych
	Point(float x, float y) {
		setX(x);
		setY(y);
	}
	// tworzymy punkt na środku pomiędzy dwoma innymi
	Point(Point A, Point B) {
		x = (A.getX() + B.getX()) / 2;
		y = (A.getY() + B.getY()) / 2;
	}

	float dist(Point);	// obliczamy odległość od drugiego punktu

	float getX() { return x; }
	float getY() { return y; }

	void setX(float _x) { x = _x; }
	void setY(float _y) { y = _y; }
};

float Point::dist(Point B) 
{
	return sqrt((x-B.x)*(x-B.x) + (y-B.y)*(y-B.y));
}
```

Jak widać definicje metod można zawrzeć w deklaracji klasy, ale nie trzeba tego robić.Implementacja metody wymaga ponazywania arumentów.

Kilka uwag:

* Dlaczego używamy zmiennej `_x`?
* Dlaczego `B.x` działa w implementacji metody `dist`? `x` jest prywatnym polem obiektu `B`.
* Czy nie lepiej byłoby użyć `B.getX()`?

Implementacja metod klasy Line wymaga przypomnienia sobie kilku wzorów z liceum.

```c++
class Line
{
	float A,B,C;

public:
	Line(float _A, float _B, float _C) : A(_A), B(_B), C(_C) {}
	// użyliśmy tu listy inicjalizacyjnej

	Line(Point, Point);

	Point intersection(Line l);
};

Line::Line(Point P, Point Q)
{
	float ux = P.getX() - Q.getX();
	float uy = P.getY() - Q.getY();

	A = -uy;
	B = ux;		// współczynniki tworzą wektor prostopadły do wektora PQ

	C = -(A * P.getX() + B * P.getY()); // dobieramy C tak, by punkt P leżał na prostej
}

Point Line::intersection(Line l)
{
	// wyznacznik macierzy
	// A B
	// l.A l.B

	float W = A * l.B - B * l.A;

	// wyznacznik macierzy
	// -C B
	// -l.C l.B
	float Wx = -C*l.B + l.C*B;

	// wyznacznik macierzy
	// A -C
	// l.A -l.C
	float Wy = -A*l.C + C*l.A;

	// co, gdy W == 0?
	// (zwracamy nienazwany obiekt)
	return Point(Wx/W, Wy/W);
}
```

### Zadanie

Zaimplementuj metody klasy `Circle` i za jej pomocą rozwiąż zadanie nr 2.

Być może będziesz chciał/chciała rozszerzyć klasę `Line` o konstruktor tworzący prostą prostopadłą do danej przechodzącą przez zadany punkt.

## 21 lutego 2018. 
### Sprawy organizacyjne. 

* [[Zasady zaliczenia|zasady-zaliczenia]]
* [[Rozkład materiału|tematy-zajęć]]
* [[Literatura|literatura]]
* Konfiguracja kont (github, MAIN2)

### Wymagania wstępne (co trzeba już umieć) i krótki kurs wyrównawczy.

Zakładam znajomość materiału z pięciu pierwszych rozdziałów "Symfonii C++" oraz rozdziału siódmego - instrukcje sterujące, typy (w tym klasa `string`), operatory (w tym operacje wejścia/wyjścia na strumieniach), funkcje i tablice.

* [[Stół*|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/sto/]] (zaokrąglanie w dół, zaokrąglanie w górę)
* [[Silnia|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/sil/]]:
        układ dwójkowy, zakresy typów całkowitoliczbowych, [[przekroczenie zakresu|https://www.ima.umn.edu/~arnold/disasters/ariane.html]]
* [[Na przemian|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/nap/]]:
        jednoczesne wypisywanie i czytanie danych, obliczenia na bieżąco
* [[Pierwszy i ostatni|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/pie/]]:
        [[dlaczego pieniędzy nie reprezentujemy za pomocą typu float?|http://stackoverflow.com/questions/3730019/why-not-use-double-or-float-to-represent-currency/3730040#3730040]], [[błędy zaokrągleń|https://www.ima.umn.edu/~arnold/disasters/patriot.html]], schemat blokowy rozwiązania
* [[Liczby pierwsze|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/lic/]]:
        liczba złożona ma dzielnik nie większy od jej pierwiastka, jak sprawdzić, że d <= pierwiastek(l)?
* [[Palindrom|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/pal/]]:
        klasa string i jej metody ([], .length())
* [[Oceny|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/oce/]]:
        kubełki (przykład - zliczanie samogłosek); litery jako liczby, arytmetyka na literach
* [[Wicemistrz|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/wic/]]:
        napisz funkcję int najwieksza_mniejsza(int t[], int m) 
        obliczającą największą liczbę w tablicy t mniejszą od m.
* [[Ostatnia cyfra|http://main2.edu.pl/c/konkurs-wstepu-do-programowania/p/ost/]]:
        przepełnianie zakresu, obliczenia modulo 10, jak można wykorzystać cykl w ciągu ostatnich cyfr?

### Zadanie

1. Rozwiązać zadanie <strong>Liczby pierwsze</strong> i przetestować rozwiązanie w serwisie MAIN2.
1. Umieścić rozwiązanie w [[odpowiednim katalogu w repozytorium|Organizacja repozytorium]].
