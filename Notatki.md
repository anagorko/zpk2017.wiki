# Notatki do zajęć

## 28 marca 2018

* sterta i stos
* zmienne lokalne, pamięć alokowana i zwalniana dynamicznie; `new` i `delete`
* wskaźniki, dereferencja

### Struktura danych - stos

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
```

### Zastosowanie stosu - kalkulator

Kalkulator działa w notacji *prefiksowej*, zwanej też *odwrotną notacją polską*.

```c++
#include<stdlib.h>

int main()
{
    Stack s;
    
    while (!cin.eof()) {
        string token;
        cin >> token;
        
        if (token == "+") {
            float l, r;
            
            r = s.top(); s.pop();
            l = s.top(); s.pop();
            
            s.push(l + r);
        } else if (token == "*") {
            float l, r;
            
            r = s.top(); s.pop();
            l = s.top(); s.pop();
            
            s.push(l * r);
        } else if (token == "=") {
            cout << s.top() << endl;
        } else {
            s.push(atof(token.c_str()));
        }
    }
}
```

Test przykładowy: po wpisaniu z konsoli

> 2 3 + 4 * =

program powinien wypisać

> 20

### Bonus

[Czy wskaźniki są łaciną i greką informatyki?](http://local.joelonsoftware.com/wiki/Niebezpieczne_Java-Szko%C5%82y)

## 21 marca 2018

Tematem dzisiejszych zajęć są sprawy techniczne: czytanie i pisanie do pliku oraz klasy `vector` i `string`.

* [Klasa `vector`](http://cpp0x.pl/kursy/Kurs-STL-C++/Kontener-tablicy-std-vector/119)
* [Klasa `string`](https://www.cprogramming.com/tutorial/string.html)

### Operatory - mała powtórka

```c++
class Ulamek {
	int p,q;
public:
	Ulamek(int _p, int _q) : p(_p), q(_q) {}
	Ulamek() : Ulamek(0,1) {}

	Ulamek& operator*=(const Ulamek& rhs) {
		p = p * rhs.p;
		q = q * rhs.q;

		return *this;
	}

	friend ostream& operator<<(ostream&, const Ulamek&);
	friend istream& operator>>(istream&, Ulamek&);
};

ostream& operator<<(ostream& os, const Ulamek& u) {
	return os << u.p << "/" << u.q;
}

istream& operator>>(istream& is, Ulamek& u) {
	is >> u.p;
	char tmp; is >> tmp;
	is >> u.q;

	return is;
}
```

### Strumienie

#### Zapis i odczyt danych z pliku

##### Odczyt linijka po linijce

```c++
#include<iostream>
#include<fstream>
using namespace std;

int main(int argc, char* argv[])
{
	// Otwarcie pliku i wypisanie zawartości linijka po linijce
	fstream f;
	string l;
	int i = 0;

	f.open("test1.txt", ios::in);

	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku test1.txt" << endl;
		return 1;
	}

	while (getline(f,l)) {
		i++;
		cout << "Linia " << i << ": " << l << endl;
	}
	f.close();

	return 0;
}
```

##### Zapis na końcu pliku

```c++
#include<iostream>
#include<fstream>
using namespace std;

int main(int argc, char* argv[])
{
	// Zapis danych do pliku bez zamazywania zawartości
	fstream f;

	f.open("test2.txt", ios::out | ios::app);

	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku test2.txt" << endl;
		return 1;
	}

	for (int i = 1; i <= 10; i++) {
		f << i << " ";
	}
	f << endl;

	f.close();

	return 0;
}
```

##### Odczytanie, modyfikacja i zapis z powrotem

```c++
#include<iostream>
#include<fstream>
#include<vector>
using namespace std;

class Ulamek {
	int p,q;
public:
	Ulamek(int _p, int _q) : p(_p), q(_q) {}
	Ulamek() : Ulamek(0,1) {}

	Ulamek& operator*=(const Ulamek& rhs) {
		p = p * rhs.p;
		q = q * rhs.q;

		return *this;
	}

	friend ostream& operator<<(ostream&, const Ulamek&);
	friend istream& operator>>(istream&, Ulamek&);
};

ostream& operator<<(ostream& os, const Ulamek& u) {
	return os << u.p << "/" << u.q;
}

istream& operator>>(istream& is, Ulamek& u) {
	is >> u.p;
	char tmp; is >> tmp;
	is >> u.q;

	return is;
}

int main(int argc, char* argv[])
{
	fstream f;

	// Czytanie danych
	f.open("test3.txt", ios::in);
	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku test3.txt do odczytu: tworzę nowy plik." << endl;

		f.open("test3.txt", ios::out | ios::trunc);
		if (!f.is_open()) {
			cout << "Nie mogłem utworzyć pliku test3.txt" << endl;
			return 1;
		}
	}

	vector<Ulamek> dane;
	Ulamek tmp;
	while (f >> tmp) {
		dane.push_back(tmp);
	}
	f.close();

	cout << "Liczba odczytanych obiektów: " << dane.size() << "." << endl;

	// Modyfikacja danych
	for (Ulamek &u: dane) { // uwaga na konstrukcję pętli for i referencję
		u *= Ulamek(3,4);
	}
	dane.push_back(Ulamek(1,2));

	// Zapisanie danych
	f.open("test3.txt", ios::out);
	if (!f.is_open()) {

		cout << "Nie mogłem otworzyć pliku test3.txt do zapisu" << endl;
		return 1;
	}
	for (const Ulamek& u: dane) {
		f << u << endl;
	}
	f.close();

	return 0;
}
```
### Mini-projekt `Addressbook`

```c++
#include<string>
#include<iostream>
#include<fstream>
#include<vector>
#include<algorithm>
using namespace std;

class Person
{
public:
	Person() {}

	void setName(string _name);
	void setSurname(string _surname);
	void setPhone(string _phone);
	void setEmail(string _email);
	void setId(int _id);

	string getName() const;
	string getSurname() const;
	string getPhone() const;
	string getEmail() const;
	int getId() const;

	bool operator<(const Person& p) const {
		return name < p.name;
	}

	friend ostream& operator<<(ostream&, const Person&);
	friend istream& operator>>(istream&, Person&);
};

class Addressbook
{
	vector<Person> p;

	int getFreeId()
	{
		int max_id = 0;
		for (auto &r: p) {
			if (r.getId() > max_id) { max_id = r.getId(); }
		}
		return max_id+1;
	}

public:
	Addressbook() {}

	void read(string filename) {
		Person r;

		fstream f;
		f.open(filename, ios::in);

		while (f>>r) {
			p.push_back(r);
		}
		f.close();
	}

	void write(string filename) {
		fstream f;

		f.open(filename, ios::out | ios::trunc);

		for (auto& r: p) {
			f << r;
		}
		f.close();
	}

	void add(Person &r) {
		r.setId(getFreeId());
		p.push_back(r);
	}

	void remove(int id) {
		for (auto i = p.begin(); i < p.end(); i++) {
			if (i -> getId() == id) {
				p.erase(i); return;
			}
		}
	}

	Person& get(int id) {
		for (auto &r: p) {
			if (r.getId() == id) return r;
		}
		Person r;
		r.setId(id);
		p.push_back(r);
		return p.back();
	}

	vector<Person>& getAll() { return p; }
};

string rekord(int liczba)
{
	if (liczba == 0 || liczba >= 5) {
		return "rekordów";
	} else if (liczba == 1) {
		return "rekord";
	} else {
		return "rekordy";
	}
}

void askForData(Person &p)
{
	string tmp;
	getline(cin,tmp);

	cout << "Podaj imie: ";
	if (p.getName() != "") { cout << "[" << p.getName() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setName(tmp); }

	cout << "Podaj nazwisko: ";
	if (p.getSurname() != "") { cout << "[" << p.getSurname() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setSurname(tmp); }

	cout << "Podaj telefon: ";
	if (p.getPhone() != "") { cout << "[" << p.getPhone() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setPhone(tmp); }

	cout << "Podaj email: ";
	if (p.getEmail() != "") { cout << "[" << p.getEmail() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setEmail(tmp); }
}

int main(int argc, char* argv[])
{
	string filename;

	cout << "Podaj nazwę książki adresowej: ";
	cin >> filename;

	Addressbook a;
	a.read(filename);

	cout << endl << "Odczytałem " << a.getAll().size() << " " << rekord(a.getAll().size()) << "." << endl;


	while(true) {
		string cmd;

		cout << "? "; cin >> cmd;

		if (cmd == "list") {
			string tmp; getline(cin, tmp);

			vector<Person>& p = a.getAll();
			for (const auto &r: p) {
				cout << r.getId() << ": " << r.getName() << " " << r.getSurname() << " "
				     << r.getPhone() << " " << r.getEmail() << endl;
			}

		} else if (cmd == "add") {
			Person r;
			askForData(r);
			a.add(r);
		} else if (cmd == "modify") {
			int id;
			cin >> id;
			Person &r = a.get(id);
			askForData(r);
		} else if (cmd == "remove") {
			int id;
			cin >> id;
			a.remove(id);
		} else if (cmd == "quit") {
			break;
		} else if (cmd == "sort") {
			sort(a.getAll().begin(), a.getAll().end());
		} else {
			cout << "Podaj instrukcję: list, add, modify, remove, sort, quit" << endl;
		}

	}

	a.write(filename);

	cout << "Zapisałem " << a.getAll().size() << " " << rekord(a.getAll().size()) << "." << endl;

	return 0;
}
```

### Zadanie

Zaimplementuj brakujące metody klasy `Person`.

## 7 marca 2018.

### Implementacja klasy `Circle`

[Pełna implementacja jest zamieszczona w repozytorium](https://github.com/anagorko/zpk2017/blob/master/geom/geom.cpp)

```c++
// DODANE - tworzy prostą prostopadłą do danej i przechodzącą przez dany punkt
Line::Line(Line l, Point P) // DODANE
{
	A = -l.B;
	B = l.A;	// kierunek prostopadły

	C = -(A*P.getX()+B*P.getY()); // punkt P leży na prostej
}

// DODANE - implementacja metod klasy Circle
Circle::Circle(Point A, Point B, Point C)
{
	Point Cp = Point(A,B);
	Point Ap = Point(B,C); // srodki bokow

	Line SAB = Line(Line(A,B),Cp); // symetralna boku AB
	Line SBC = Line(Line(B,C),Ap); // symetralna boku BC

	S = SAB.intersection(SBC); // srodek - punkt przeciecia symetralnych

	r = S.dist(A); // promien - odleglosc srodka od wierzcholka
}

Circle::Circle(Point _S, float _r)
{
	S=_S; r=_r;
}
Point Circle::getCenter()
{
	return S;
}
float Circle::getRadius()
{
	return r;
}
```

### Zmienne - zasięg, przekazywanie argumentu funkcji przez zmienną i przez wartość

Omówimy znaczenie instrukcji
```c++
int a;
```
oraz funkcje
```c++
void swap(int a, int b)
{
    int c = a;
    a = b;
    b = c;
}

void swap(int &a, int &b)
{
    int c = a;
    a = b;
    b = c;
}
```

Co wypisze poniższy program?

```c++

int a = 13;

int g(int x)
{
    return a + x;
}

void f(int a, int &b)
{
    a = b + 7;
    b = g(a);
}

int main()
{
    int a = 5, b = 7;

    f(b,a);

    cout << a << " " << b;
    return 0;
}
```

Jak działa poniższa funkcja? Jak wykona się wywołanie `cout << f(4)`?

```c++
int f(int n)
{
    if (n == 0) return 1;

    return n * f(n-1);
}
```

### Modyfikator `const`

#### Stałe zmienne :)

```c++
const int liczbaPowtorzen = 100;
const float pi = 3.14;
```

Stałej, zadeklarowanej w ten sposób używa się jak zmiennej. Słowo kluczowe *const* mówi, że wartość tej zmiennej nie jest modyfikowana. Próba podstawienia innej wartości zakończy się błędem kompilacji.

#### *const* i wartości przekazywane przez zmienną (referencję)

Czasami chcemy przekazać referencję jako argument funkcji nie po to, by modyfikować wartość zmiennej lecz ze względu na wydajność. Kopiowanie wartości zmiennej może być czasochłonne, zwłaszcza, gdy operacja wykonywana jest wielokrotnie (np. milion razy na sekundę). Możemy wtedy użyć słowa kluczowego *const*, by uniemożliwić zmianę wartości przekazywanej zmiennej.

```c++
double Point::distanceTo(Point &p); // metoda może zmienić p, co nie jest pożądane
double Point::distanceTo(const Point &p); // metoda nie może zmienić wartości p
```

Jeżeli chcesz przekazać zmienną (obiekt) przez referencję a nie chcesz zmieniać jej wartości, powinieneś zawsze używać modyfikatora *const*.

Modyfikator *const* jest uznawany jako część typu i następujące dwie instrukcje deklarują różne metody klasy Point. W szczególności deklarując metodę (w pliku .h) i definiując ją (w pliku .cpp) sygnatury metod nie mogą się różnić - w obu trzeba powtórzyć słowo *const*.

#### *const*, metody i ich skutki uboczne

Można użyć operatora *const*, by zadeklarować, że metoda nie zmienia obiektu. W następującej definicji metody distanceTo

```c++
double Point::distanceTo(const Point &p)
{
    double dx = getX() - p.getX();
    double dy = getY() - p.getY();
    double dz = getZ() - p.getZ();

    return sqrt(dx * dx + dy * dy + dz * dz);
}
```

jest problem: wywołujemy metodę getX() na obiekcie p, która być może obiekt ten modyfikuje. Za pomocą słowa kluczowego *const* możemy zadeklarować, że metoda nie modyfikuje obiektu i tylko takie metody można wywołać na obiektach zadeklarowanych jako *const*.

```c++
double Point::getX() const;
```

W takim przypadku słowo kluczowe const dopisujemy na końcu, po nawiasie zamykającym listę argumentów.

#### *const* i zwracana wartość

Ostatnim miejscem, w którym możemy użyć modyfikatora *const* jest zwracana wartość:

```c++
const Point originPoint();
```

Obiekt zwrócony przez funkcję originPoint() nie może być modyfikowany.

### Operatory

* Operatory - notacja prefiksowa / infiksowa
* [W C++ możemy definiować własne operatory](https://en.wikibooks.org/wiki/C%2B%2B_Programming/Operators/Operator_Overloading)

### Zadanie - przykład

Zaimplementuj metody klasy o następującym interfejsie, reprezentującej liczby wymierne

```c++
class Ulamek {
  int l, m; // licznik , mianownik 
public:
  Ulamek ();
  Ulamek(int _l, int _m);
  Ulamek& operator+=(const Ulamek &w);
  Ulamek operator+(const Ulamek &w);
  friend ostream& operator<<(ostream& os, const Ulamek &w);
};
```

Masz do zaimplementowania metody

```c++
Ulamek :: Ulamek ()
Ulamek::Ulamek(int _l, int _m)
Ulamek& Ulamek::operator+=(const Ulamek &w) 
Ulamek Ulamek::operator+(const Ulamek &w) 
ostream& operator <<(ostream& os, const Ulamek &w)
```

Klasa powinna być zaimplementowana tak, by efektem wykonania instrukcji

```c++
Ulamek a(3,8), b(1,8); cout << (a + b) << endl;
```

było

```c++
32 / 64
```

Rozwiążemy wspólnie to zadanie.

### Zadanie domowe

Zaimplementuj następujące operatory:

```c++
Point Line::operator*(const Line &) const; // znajduje punkt przecięcia dwóch prostych
bool Line::operator||(const Line &) const; // testuje równoległość dwóch prostych
bool Line::operator==(const Line &) const; // sprawdza równość dwóch prostych
ostream& operator<<(ostream&, const Point&);
```

tak, by następujący kod mógł posłużyć do rozwiązywania układów równań
```c++
int main()
{
    float a,b,c;

    cout << "Podaj współczynniki pierwszego równania (ax+by=c): ";
    cin >> a >> b >> c;
    Line k(a,b,-c);


    cout << "Podaj współczynniki drugiego równania (ax+by=c): ";
    cin >> a >> b >> c;

    Line l(a,b,-c);

    if (k == l) {
      cout << "Istnieje nieskończenie wiele rozwiązań." << endl;
    } else if (k || l) {
      cout << "Układ jest sprzeczny." << endl;
    } else {
      cout << "Rozwiązanie układu to " << (k*l) << endl;
    }
    return 0;
}
```

Dla osób chcących zgłębić temat - [What are the basic rules and idioms for operator overloading?](https://stackoverflow.com/questions/4421706/what-are-the-basic-rules-and-idioms-for-operator-overloading).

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
