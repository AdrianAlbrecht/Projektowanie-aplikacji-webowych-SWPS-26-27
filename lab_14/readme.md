# Projektowanie aplikacji webowych — semestr 2026Z

## Lab 14 — REST API, JSON i Django REST Framework

---

## 0. Ankieta o Biurze Karier Uniwersytetu SWPS

Jak dowiadujesz się o ofercie Biura Karier SWPS? Zespół studencki zaprasza Cię do krótkiej ankiety przygotowanej w ramach przedmiotu „Doskonalenie Organizacji”. Udział jest dobrowolny, a wypełnienie ankiety zajmuje około 7–8 minut.

[Otwórz slajd z kodem QR i linkiem do ankiety (PDF)](./ankieta_biuro_karier_slajd.pdf)

## 1. Cel zajęć

Na poprzednich zajęciach dodaliśmy:

```text
użytkowników
logowanie
wylogowanie
grupy
uprawnienia
kontrolę dostępu
podstawy bezpieczeństwa
```

Nasza aplikacja zwraca obecnie przede wszystkim:

```text
HTML
```

czyli strony przeznaczone bezpośrednio dla człowieka.

Dzisiaj zobaczymy drugi sposób udostępniania danych:

```text
REST API
```

Zamiast gotowej strony HTML serwer będzie zwracał dane, najczęściej w formacie:

```text
JSON
```

Po zakończeniu laboratorium powinniśmy:

- rozumieć, czym różni się strona HTML od API,
- znać pojęcie endpointu,
- rozpoznawać podstawową strukturę JSON,
- zainstalować Django REST Framework,
- utworzyć prosty serializer,
- zwrócić listę książek jako JSON,
- zwrócić pojedynczą książkę jako JSON,
- obsłużyć `GET` i `POST`,
- wykorzystać kody `200`, `201`, `400`, `404` i `405`,
- wykorzystać logowanie i sesję Django również w API,
- zabezpieczyć odczyt danych API przed niezalogowanymi użytkownikami,
- ograniczyć modyfikowanie danych API do osób posiadających odpowiednie uprawnienia,
- rozróżniać odmowę dostępu (`403`) od błędnych danych (`400`),
- rozumieć rolę serializacji i deserializacji.

> [!IMPORTANT]
> REST API jest na tym przedmiocie **tematem pokazowym**.
>
> **API nie jest obowiązkowym elementem projektu zaliczeniowego.**
>
> Projekt może otrzymać pełną ocenę bez implementowania REST API.

> [!CAUTION]
> **Biblioteka, katalog książek oraz system wypożyczania książek są tematami niedozwolonymi w projekcie zaliczeniowym.**

---

# 2. Początek pracy

Pobierz najnowszą wersję projektu:

```bash
git pull
```

Przejdź do katalogu:

```bash
cd paw_biblioteka
```

Aktywuj środowisko wirtualne.

Windows — CMD:

```cmd
.venv\Scripts\activate.bat
```

Windows — PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Jeżeli pracujesz na nowym komputerze:

```bash
python -m pip install -r requirements.txt
python manage.py migrate
```

Sprawdź projekt:

```bash
python manage.py check
```

---

# 3. Przykładowe rozwiązania z poprzedniego laboratorium

Na końcu `lab13` znajdowało się pięć nieobowiązkowych zadań.

Poniżej znajduje się przykładowe rozwiązanie każdego z nich.

Przypomnijmy przyjętą politykę z `lab13`: gość może korzystać ze strony głównej i logowania, czytelnik przegląda katalog, a bibliotekarz zarządza książkami i autorami oraz zakłada konta czytelników. Uprawnienia do operacji wynikają z grup, a nie z flagi `is_staff`.

Jeżeli pracujesz na nowej bazie danych, odtwórz grupę `Bibliotekarz` oraz konta `czytelnik1` i `bibliotekarz1` zgodnie z Lab 13. Konto bibliotekarza pozostaje zwykłym kontem bez statusu staff i superuser, z przypisaną grupą Bibliotekarz.

---

## Zadanie 1 — powitanie użytkownika

W:

```text
home.html
```

możemy dodać na początku bloku `content`, przed warunkiem chroniącym dotychczasową zawartość strony głównej, poniższy fragment:

```django
<section>

    {% if user.is_authenticated %}

        <h2>
            Witaj, {{ user.username }}!
        </h2>

        <p>
            Możesz przeglądać książki i autorów.
        </p>

        {% if perms.biblioteka.add_book %}

            <p>
                Masz również uprawnienie do dodawania książek.
            </p>

        {% endif %}

    {% else %}

        <h2>Witaj w Bibliotece</h2>

        <p>
            <a href="{% url 'login' %}">
                Zaloguj się
            </a>
            , aby móc przeglądać książki i autorów.
        </p>

    {% endif %}

</section>
```

Warunek:

```django
{% if user.is_authenticated %}
```

dotyczy wyłącznie sposobu wyświetlania strony.

Ochronę widoków nadal realizujemy po stronie backendu.

Jeżeli w `home.html` pozostawiłeś publiczny komunikat z poprzednich zajęć, usuń samą powtarzającą się gałąź `else` z dotychczasowego warunku otaczającego treść katalogu (usuń `{% else %}` i dotychczasową treść dla gościa, ale pozostaw końcowe `{% endif %}`). Powyższy nowy fragment wyświetla już odpowiednie powitanie.

Nie usuwaj jednak warunku otaczającego dane katalogu:

```django
{% if user.is_authenticated %}
```

Dane katalogu oraz odnośniki do chronionych stron nadal muszą pozostać w części przeznaczonej dla zalogowanych użytkowników.

---

## Zadanie 2 — ograniczenie przycisków

Zwykły czytelnik jest zalogowany, dlatego nie wystarczy sprawdzenie:

```django
{% if user.is_authenticated %}
```

Musimy sprawdzić, czy posiada konkretne uprawnienie. Jeżeli wykonałeś wszystkie zmiany z Lab 13, poniższy kod powinien już znajdować się w Twoich szablonach — nie dodawaj go drugi raz.

W:

```text
book_list.html
```

możemy użyć:

```django
{% if perms.biblioteka.add_book %}

    <a
        class="button-link"
        href="{% url 'book_add' %}"
    >
        Dodaj książkę
    </a>

{% endif %}
```

Wewnątrz pętli wyświetlającej książki sprawdź blok przycisków akcji:

```django
<div class="card-actions">

    <a
        class="button-link"
        href="{% url 'book_detail' book.id %}"
    >
        Szczegóły
    </a>

    {% if perms.biblioteka.change_book %}

        <a
            class="button-link"
            href="{% url 'book_edit' book.id %}"
        >
            Edytuj
        </a>

    {% endif %}

    {% if perms.biblioteka.delete_book %}

        <a
            class="button-link danger-link"
            href="{% url 'book_delete' book.id %}"
        >
            Usuń
        </a>

    {% endif %}

</div>
```

W:

```text
book_detail.html
```

```django
{% if perms.biblioteka.change_book %}

    <a
        class="button-link"
        href="{% url 'book_edit' book.id %}"
    >
        Edytuj
    </a>

{% endif %}

{% if perms.biblioteka.delete_book %}

    <a
        class="button-link danger-link"
        href="{% url 'book_delete' book.id %}"
    >
        Usuń
    </a>

{% endif %}
```

Backend nadal posiada odpowiednie dekoratory, np. dla edycji:

```python
@login_required
@permission_required("biblioteka.change_book", raise_exception=True)
def book_edit(request, book_id):
    ...
```

oraz usuwania:

```python
@login_required
@permission_required("biblioteka.delete_book", raise_exception=True)
def book_delete(request, book_id):
    ...
```

W powyższych przykładach wielokropek oznacza dotychczasową zawartość funkcji z Lab 13 — nie zastępujemy jej pustym widokiem.

Analogicznie dla autorów.

W:

```text
author_list.html
```

```django
{% if perms.biblioteka.add_author %}

    <a
        class="button-link"
        href="{% url 'author_add' %}"
    >
        Dodaj autora
    </a>

{% endif %}
```

Jeżeli w kartach autorów mamy przyciski akcji, w istniejącej pętli po autorach możemy zastosować:

```django
<div class="card-actions">

    <a
        class="button-link"
        href="{% url 'author_detail' author.id %}"
    >
        Szczegóły
    </a>

    {% if perms.biblioteka.change_author %}

        <a
            class="button-link"
            href="{% url 'author_edit' author.id %}"
        >
            Edytuj
        </a>

    {% endif %}

    {% if perms.biblioteka.delete_author and perms.biblioteka.delete_book %}

        <a
            class="button-link danger-link"
            href="{% url 'author_delete' author.id %}"
        >
            Usuń
        </a>

    {% endif %}

</div>
```

W:

```text
author_detail.html
```

```django
{% if perms.biblioteka.change_author %}

    <a
        class="button-link"
        href="{% url 'author_edit' author.id %}"
    >
        Edytuj
    </a>

{% endif %}

{% if perms.biblioteka.delete_author and perms.biblioteka.delete_book %}

    <a
        class="button-link danger-link"
        href="{% url 'author_delete' author.id %}"
    >
        Usuń
    </a>

{% endif %}
```

Przypomnijmy, że w przypadku usuwania autora wymagamy obu uprawnień, ponieważ usunięcie autora w naszym modelu powoduje również usunięcie przypisanych do niego książek.

W taki sam sposób sprawdź odnośniki do dodawania, edycji lub usuwania danych, jeżeli znajdują się na stronie głównej albo przy listach wyświetlanych w innych szablonach.

Wszystkie operacje CRUD pozostają zabezpieczone w Pythonie:

| Widok | Wymaganie oprócz logowania |
|---|---|
| `book_add` | `biblioteka.add_book` |
| `book_edit` | `biblioteka.change_book` |
| `book_delete` | `biblioteka.delete_book` |
| `author_add` | `biblioteka.add_author` |
| `author_edit` | `biblioteka.change_author` |
| `author_delete` | `biblioteka.delete_author` i `biblioteka.delete_book` |

Dlatego ręczne wpisanie:

```text
/books/1/edit/
```

przez niezalogowanego użytkownika nadal prowadzi do logowania.

Z kolei zalogowany czytelnik otrzyma:

```text
403 Forbidden
```

Bibliotekarz może wejść na ten adres i zmodyfikować dane (jeżeli książka istnieje).

> Ukrycie przycisku jest elementem interfejsu. Dekorator w widoku odpowiada za rzeczywiste zabezpieczenie.

---

## Zadanie 3 — nowa grupa Redaktor

W poprzednim laboratorium zbudowaliśmy system, w którym uprawnienia do operacji można przypisywać grupom.

Zadanie polegało na utworzeniu kolejnej grupy:

```text
Redaktor
```

która może dodawać i edytować książki i autorów, ale nie może usuwać obiektów ani tworzyć kont nowych użytkowników.

Nie będziemy sprawdzać:

```django
{% if user.is_staff %}
```

ponieważ status staff dotyczy dostępu do panelu administratora Django, a nie prawa do wykonywania danych operacji w Bibliotece.

### Utworzenie grupy

Otwórz:

```text
http://127.0.0.1:8000/admin/
```

jako superuser.

Przejdź do:

```text
Groups
```

Kliknij **Add group** i wpisz:

```text
Redaktor
```

W polu **Permissions** dodaj:

| Model | Uprawnienie w panelu | Nazwa w kodzie |
|---|---|---|
| Book | Can view book | `biblioteka.view_book` |
| Book | Can add book | `biblioteka.add_book` |
| Book | Can change book | `biblioteka.change_book` |
| Author | Can view author | `biblioteka.view_author` |
| Author | Can add author | `biblioteka.add_author` |
| Author | Can change author | `biblioteka.change_author` |

Uprawnienia `view` istnieją w systemie Django, choć w naszym katalogu do odczytu nadal wystarczy samo zalogowanie.

Nie dodawaj:

```text
biblioteka.delete_book
biblioteka.delete_author
auth.add_user
```

Zapisz grupę.

### Utworzenie konta testowego

W sekcji **Users** utwórz użytkownika:

```text
redaktor1
```

Ustaw hasło przeznaczone wyłącznie do lokalnego ćwiczenia.

W edycji użytkownika:

- przypisz wyłącznie grupę Redaktor,
- pozostaw konto aktywne,
- pozostaw **Staff status** i **Superuser status** odznaczone,
- nie nadawaj dodatkowych indywidualnych uprawnień.

Jeżeli masz już konto z poprzednich zajęć, nie twórz drugiego — sprawdź tylko przypisane grupy i uprawnienia.

### Dlaczego nie trzeba zmieniać kodu?

Przypomnijmy, jak zabezpieczyliśmy widok usuwania książki w `views.py`:

```python
@login_required
@permission_required("biblioteka.delete_book", raise_exception=True)
def book_delete(request, book_id):

    book = get_object_or_404(
        Book,
        id=book_id,
    )

    if request.method == "POST":
        book.delete()

        return redirect(
            "book_list",
        )

    context = {
        "book": book,
    }

    return render(
        request,
        "biblioteka/book_confirm_delete.html",
        context,
    )
```

Powyższy widok nie wymaga zmian.

Nie sprawdza nazwy grupy, do której należy użytkownik. Sprawdza jedynie:

```text
biblioteka.delete_book
```

Redaktor nie posiada tego uprawnienia.

W szablonie nadal mamy:

```django
{% if perms.biblioteka.delete_book %}

    <a
        class="button-link danger-link"
        href="{% url 'book_delete' book.id %}"
    >
        Usuń
    </a>

{% endif %}
```

Dlatego użytkownik należący do grupy Redaktor:

```text
nie widzi przycisku usuwania
```

i jednocześnie:

```text
nie może ręcznie wejść na widok usuwania
```

Ale może dodawać i edytować obiekty, ponieważ ma odpowiadające tym operacjom uprawnienia.

### Porównanie kont

| Operacja | Czytelnik | Redaktor | Bibliotekarz |
|---|---:|---:|---:|
| Przeglądanie książek i autorów | Tak | Tak | Tak |
| Dodawanie książek i autorów | Nie | Tak | Tak |
| Edycja książek i autorów | Nie | Tak | Tak |
| Usuwanie książek i autorów | Nie | Nie | Tak |
| Tworzenie kont czytelników | Nie | Nie | Tak |
| Dostęp do panelu administratora | Nie | Nie | Nie |

Wynika to z tych samych dekoratorów, których użyliśmy na poprzednich zajęciach.

Zaloguj się jako `redaktor1` i sprawdź dodawanie oraz edycję.

Następnie spróbuj otworzyć:

```text
/books/1/delete/
/authors/1/delete/
/register/
```

Jeżeli obiekty mają inne identyfikatory, użyj odpowiednich ID.

W każdym przypadku powinieneś otrzymać odmowę dostępu.

Dzisiaj skorzystamy z tej samej logiki uprawnień podczas tworzenia API. Redaktor, tak samo jak bibliotekarz, będzie mógł dodać książkę przez API, ponieważ posiada uprawnienie `biblioteka.add_book`.

---

## Zadanie 4 — informacja o braku uprawnień

W:

```text
book_detail.html
```

możemy dodać:

```django
{% if user.is_authenticated and not perms.biblioteka.change_book %}

    <p>
        Nie posiadasz uprawnień do edycji tej książki.
    </p>

{% endif %}
```

Komunikat zobaczy zwykły czytelnik, ale nie bibliotekarz ani redaktor posiadający uprawnienie do edycji książek.

Nie wyświetlamy na stronie szczegółów książki zachęty do logowania, ponieważ gość w ogóle nie może wejść na ten widok.

Przycisk edycji pozostaje natomiast dostępny wyłącznie dla osób z odpowiednim uprawnieniem:

```django
{% if perms.biblioteka.change_book %}

    <a
        class="button-link"
        href="{% url 'book_edit' book.id %}"
    >
        Edytuj
    </a>

{% endif %}
```

Na stronie głównej, we fragmencie przeznaczonym dla niezalogowanego użytkownika (w gałęzi `else` istniejącego warunku lub w publicznym powitaniu z zadania 1), możemy wyświetlić:

```django
<p>
    <a href="{% url 'login' %}">
        Zaloguj się
    </a>
    , aby przeglądać katalog.
</p>
```

Zwróć uwagę, że zalogowanie umożliwia przeglądanie, ale samo w sobie nie nadaje uprawnień do edycji danych.

---

## Zadanie 5 — polityka bezpieczeństwa własnego projektu

Przykład dla planera zadań:

| Operacja | Dostęp |
|---|---|
| Rejestracja | każdy niezalogowany |
| Logowanie | każdy niezalogowany |
| Lista własnych zadań | zalogowany użytkownik |
| Szczegóły zadania | właściciel zadania |
| Dodawanie | zalogowany użytkownik |
| Edycja | właściciel zadania |
| Usuwanie | właściciel zadania |
| Panel administratora | `staff` |

Najważniejsze pytanie brzmi:

> kto powinien mieć prawo wykonać konkretną operację?

Nie każdy projekt musi posiadać rozbudowany system ról.

Publiczna rejestracja i dostęp właściciela do własnych zadań są tu przykładową polityką innej aplikacji, a nie zmianą zasad obowiązujących w Bibliotece.

Możemy również zaplanować system oparty o grupy, np.:

| Operacja | Gość | Uczestnik | Koordynator |
|---|---:|---:|---:|
| Strona główna | Tak | Tak | Tak |
| Lista zadań i szczegóły | Nie | Tak | Tak |
| Dodawanie | Nie | Nie | Tak |
| Edycja | Nie | Nie | Tak |
| Usuwanie | Nie | Nie | Tak |

W przypadku uprawnień zależnych od właściciela konkretnego obiektu sama grupa nie wystarczy — w widoku trzeba również sprawdzić, do kogo należy dany obiekt.

---

# 4. Strona HTML a API

Obecnie wejście na:

```text
/books/
```

przez zalogowanego użytkownika zwraca stronę HTML.

Niezalogowany użytkownik zostaje przekierowany do logowania, tak jak ustaliliśmy na Lab 13.

Przeglądarka otrzymuje np.:

```html
<h2>Lista książek</h2>

<article>
    <h3>Solaris</h3>
</article>
```

Taki wynik jest przeznaczony głównie dla:

```text
człowieka
```

API może zwrócić te same informacje jako dane:

```json
[
    {
        "id": 1,
        "title": "Solaris",
        "year": 1961
    }
]
```

Taki wynik może wykorzystać np.:

```text
aplikacja mobilna
frontend napisany w JavaScript
inna aplikacja webowa
program w Pythonie
```

---

# 5. API

API oznacza:

> **Application Programming Interface**

W naszym przypadku będzie to zestaw adresów HTTP pozwalających innemu programowi korzystać z danych aplikacji.

Przykładowo:

```text
GET /api/books/
```

może oznaczać:

> pobierz listę książek.

A:

```text
POST /api/books/
```

może oznaczać:

> utwórz nową książkę.

Obie operacje muszą respektować zasady dostępu z naszej Biblioteki. Odczyt wymaga zalogowania, a utworzenie książki wymaga również odpowiedniego uprawnienia.

---

# 6. Endpoint

Adres udostępniony przez API często nazywamy:

```text
endpoint
```

Przykładowe endpointy:

```text
/api/books/
/api/books/1/
/api/authors/
```

W naszym ćwiczeniu przygotujemy:

```text
GET  /api/books/
POST /api/books/
GET  /api/books/<id>/
```

---

# 7. JSON

JSON oznacza:

> **JavaScript Object Notation**

Jest popularnym tekstowym formatem wymiany danych.

Przykład jednego obiektu:

```json
{
    "id": 1,
    "title": "Solaris",
    "year": 1961,
    "available": true
}
```

Lista obiektów:

```json
[
    {
        "id": 1,
        "title": "Solaris"
    },
    {
        "id": 2,
        "title": "Lalka"
    }
]
```

---

# 8. JSON a Python

JSON przypomina struktury znane z Pythona.

Python:

```python
{
    "title": "Solaris",
    "available": True,
}
```

JSON:

```json
{
    "title": "Solaris",
    "available": true
}
```

Warto zauważyć m.in.:

```text
Python: True
JSON: true

Python: None
JSON: null
```

---

# 9. Po co Django REST Framework?

API można utworzyć przy użyciu samego Django.

W praktyce wiele powtarzalnych elementów musielibyśmy jednak napisać samodzielnie:

```text
zamiana modeli na JSON
odczytywanie JSON z requestu
walidacja danych
kody odpowiedzi
obsługa metod HTTP
```

Dlatego wykorzystamy:

```text
Django REST Framework
```

w skrócie:

```text
DRF
```

REST API to skrót od Representational State Transfer Application Programming Interface (interfejs programistyczny oparty na transferze stanu reprezentatywnego). Każde żądanie zawiera komplet informacji potrzebnych serwerowi — serwer nie „pamięta” poprzedniego kroku sesji.

Warto poczytać o tym [więcej](https://justjoin.it/blog/rest-api-czym-jest-i-jak-z-niego-korzystac).

---

# 10. Instalacja Django REST Framework

W aktywnym środowisku wykonaj:

```bash
python -m pip install djangorestframework
```

Następnie zaktualizuj:

```text
requirements.txt
```

```bash
python -m pip freeze > requirements.txt
```

Dzięki temu na innym komputerze ponownie wystarczy:

```bash
python -m pip install -r requirements.txt
```

---

# 11. Dodajemy DRF do projektu

Otwórz:

```text
config/settings.py
```

Znajdź:

```python
INSTALLED_APPS = [
```

Dodaj:

```python
"rest_framework",
```

Przykład:

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    "rest_framework",

    "biblioteka",
]
```

Sprawdź:

```bash
python manage.py check
```

---

## 11.1. Korzystamy z logowania z poprzednich zajęć

Nie będziemy tworzyć odrębnego systemu użytkowników tylko dla REST API.

Chcemy wykorzystać:

```text
użytkownicy Django
grupy Django
uprawnienia Django
sesja zalogowanego użytkownika
```

Django REST Framework potrafi odczytać istniejącą sesję użytkownika poprzez:

```python
SessionAuthentication
```

Dzięki temu, po zalogowaniu się w:

```text
/login/
```

ta sama przeglądarka może korzystać z chronionych endpointów API pod tym samym hostem.

W:

```text
config/settings.py
```

na końcu pliku dodaj:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.BasicAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

Jeżeli masz już słownik `REST_FRAMEWORK`, dopisz lub zaktualizuj w nim te dwa klucze zamiast tworzyć drugi słownik.

Co oznaczają te ustawienia?

```text
DEFAULT_AUTHENTICATION_CLASSES
= domyślny sposób identyfikacji użytkownika API
```

```text
DEFAULT_PERMISSION_CLASSES
= domyślne wymagania dotyczące uprawnień dla endpointów
```

Wybraliśmy uwierzytelnianie sesyjne, ponieważ korzystamy z własnego, klasycznego logowania poznanego na poprzednich zajęciach. Nie potrzebujemy na tym etapie tokenów API, oddzielnych haseł ani dodatkowej strony logowania.

Dodatkowo dodaliśmy BasicAuth, aby móc pokazać działanie bezpośrednio poprzez przekazanie tokenu autoryzacyjnego w zapytaniu HTTP na przykładzie oprogramowanie Postman.

Ważne jest również ustawienie:

```text
IsAuthenticated
```

Dzięki niemu nowy endpoint jest domyślnie dostępny tylko dla zalogowanego użytkownika, nawet jeżeli nie dopiszemy osobnego dekoratora.

Ale uwaga:

> Jeżeli w widoku jawnie ustawimy `@permission_classes(...)`, zastąpimy domyślną listę klas dostępu. Dlatego w widokach, które zabezpieczymy dodatkowymi uprawnieniami, nadal podamy `IsAuthenticated`.

## 11.2. Sesja i ochrona CSRF

Na poprzednich zajęciach oglądaliśmy:

```text
sessionid
csrftoken
```

Django REST Framework podczas korzystania z uwierzytelniania sesyjnego również sprawdza ochronę CSRF dla żądań zmieniających stan aplikacji, np. POST zalogowanego użytkownika.

W interfejsie Browsable API framework przygotuje formularz potrzebny do wykonania takiej operacji.

Nie musimy wyłączać ochrony CSRF ani usuwać zabezpieczeń w aplikacji.

Jeżeli korzystamy z ustawionego wyżej `SessionAuthentication`, odmowa dostępu do API bez zalogowania zwraca zwykle:

```text
403 Forbidden
```

zamiast przekierowania na `/login/` znanego z widoków HTML. Inny sposób uwierzytelniania API może zwracać kod 401, ale nie zmieniamy konfiguracji tylko po to, aby uzyskać ten kod.

Sprawdź po zmianach:

```bash
python manage.py check
```

---

# 12. Serializer

Model Django jest obiektem Pythona.

Nie możemy bezpośrednio zwrócić:

```python
Book.objects.all()
```

jako JSON.

Musimy zamienić obiekty na prostą reprezentację danych.

Ten proces nazywamy:

```text
serializacją
```

W DRF służą do tego:

```text
serializers
```

---

# 13. `serializers.py`

W katalogu:

```text
biblioteka/
```

utwórz:

```text
serializers.py
```

Struktura:

```text
biblioteka/
│
├── forms.py
├── models.py
├── serializers.py
├── urls.py
├── views.py
└── ...
```

---

# 14. Pierwszy `ModelSerializer`

W:

```text
biblioteka/serializers.py
```

wklej:

```python
from rest_framework import serializers

from .models import Book


class BookSerializer(serializers.ModelSerializer):

    author_name = serializers.StringRelatedField(
        source="author",
        read_only=True,
    )

    class Meta:
        model = Book

        fields = [
            "id",
            "title",
            "author",
            "author_name",
            "year",
            "category",
            "available",
            "description",
        ]
```

---

# 15. `ModelForm` a `ModelSerializer`

Na `lab11` poznaliśmy:

```python
forms.ModelForm
```

Dzisiaj mamy:

```python
serializers.ModelSerializer
```

Możemy zauważyć podobieństwo.

## `ModelForm`

Pomaga zamienić:

```text
dane z formularza HTML
```

na:

```text
obiekt modelu
```

## `ModelSerializer`

Pomaga zamienić:

```text
obiekt modelu
```

na:

```text
dane możliwe do zwrócenia np. jako JSON
```

oraz działa również w drugą stronę przy przyjmowaniu danych.

---

# 16. Pole `author`

W serializerze mamy:

```python
"author",
```

Podczas odczytu może ono zawierać:

```text
id autora
```

Przykład:

```json
"author": 1
```

Przy tworzeniu nowej książki również możemy przesłać:

```json
"author": 1
```

czyli:

> przypisz książkę do autora o `id=1`.

---

# 17. `author_name`

Dodaliśmy też:

```python
author_name = serializers.StringRelatedField(
    source="author",
    read_only=True,
)
```

Dzięki temu odpowiedź może zawierać jednocześnie:

```json
"author": 1,
"author_name": "Stanisław Lem"
```

Pole:

```text
author_name
```

jest:

```text
read_only
```

czyli jest zwracane przez API, ale użytkownik nie podaje go podczas tworzenia książki.

---

# 18. Pierwszy widok API

Zanim utworzymy widok, przygotujemy zasady autoryzacji odpowiednie dla katalogu książek.

## 18.1. Uprawnienia dla API książek

Dla widoku obsługującego kilka metod HTTP musimy rozróżnić odczyt i zapis.

```text
GET
= odczyt książek przez zalogowanych użytkowników

POST
= dodawanie książki przez użytkownika posiadającego biblioteka.add_book
```

Na poprzednich zajęciach w widokach HTML wykorzystywaliśmy:

```python
@permission_required("biblioteka.add_book", raise_exception=True)
```

W DRF możemy określić analogiczny warunek przy pomocy klasy uprawnień.

Utwórz w katalogu aplikacji:

```text
biblioteka/permissions.py
```

Wklej:

```python
from rest_framework.permissions import BasePermission, SAFE_METHODS


class BookAPIPermission(BasePermission):
    message = "Nie masz uprawnień do wykonania tej operacji."

    def has_permission(self, request, view):

        if request.method in SAFE_METHODS:
            return True

        permissions = {
            "POST": "biblioteka.add_book",
            "PUT": "biblioteka.change_book",
            "PATCH": "biblioteka.change_book",
            "DELETE": "biblioteka.delete_book",
        }

        required_permission = permissions.get(
            request.method,
        )

        if required_permission is None:
            return False

        return request.user.has_perm(
            required_permission,
        )
```

Omówimy dokładniej tę klasę w sekcji 21.

Mamy w niej warunki również dla PUT, PATCH i DELETE, ale to nie znaczy, że endpoint automatycznie obsługuje te metody. O metodach, które są rzeczywiście dostępne, decyduje dekorator `@api_view`.

Na tych zajęciach będziemy korzystać wyłącznie z GET i POST.

## 18.2. Importy w widokach

W:

```text
biblioteka/views.py
```

dodaj importy:

```python
from rest_framework import status
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response

from .permissions import BookAPIPermission
from .serializers import BookSerializer
```

---

# 19. `book_api_list`

Dodaj na końcu pliku `views.py`, zachowując istniejące widoki HTML i ich dekoratory:

```python
@api_view(["GET", "POST"])
@permission_classes([IsAuthenticated, BookAPIPermission])
def book_api_list(request):

    if request.method == "GET":
        books = Book.objects.all().order_by(
            "title",
        )

        serializer = BookSerializer(
            books,
            many=True,
        )

        return Response(
            serializer.data,
        )

    serializer = BookSerializer(
        data=request.data,
    )

    if serializer.is_valid():
        serializer.save()

        return Response(
            serializer.data,
            status=status.HTTP_201_CREATED,
        )

    return Response(
        serializer.errors,
        status=status.HTTP_400_BAD_REQUEST,
    )
```

---

# 20. `@api_view`

Dekorator:

```python
@api_view(["GET", "POST"])
```

oznacza:

> ten endpoint obsługuje metody GET i POST.

Jeżeli spróbujemy wysłać np.:

```text
DELETE
```

DRF może odpowiedzieć:

```text
405 Method Not Allowed
```

o ile żądanie najpierw przejdzie sprawdzenie logowania i uprawnień.

Przykładowo bibliotekarz posiada prawo do usuwania książek, ale nasz endpoint listy nie implementuje metody DELETE, więc otrzyma 405. Użytkownik bez odpowiedniego uprawnienia może wcześniej otrzymać 403.

Samo posiadanie uprawnienia w grupie nie powoduje, że metoda HTTP zostaje automatycznie zaimplementowana.

---

# 21. `IsAuthenticatedOrReadOnly` a uprawnienia naszej Biblioteki

Django REST Framework posiada kilka gotowych klas określających dostęp do widoku.

Jedną z nich jest:

```python
IsAuthenticatedOrReadOnly
```

Przykładowy zapis (nie używamy go w naszym projekcie):

```python
@permission_classes(
    [IsAuthenticatedOrReadOnly]
)
```

Oznacza w uproszczeniu:

```text
niezalogowany użytkownik
= może tylko czytać

zalogowany użytkownik
= może również modyfikować dane
```

Czyli:

```text
GET
= publiczny

POST
= wymaga zalogowania
```

Taka polityka nie pasuje jednak do ustaleń z poprzednich zajęć.

Po pierwsze, gość nie powinien móc przeglądać katalogu — również przez API.

Po drugie, zwykły zalogowany czytelnik nie powinien móc dodawać książek.

Jeżeli zabezpieczylibyśmy tylko formularz HTML, a pozostawili taki endpoint API, czytelnik mógłby ominąć nasze zasady, wykonując operację bezpośrednio przez API.

---

## 21.1. `IsAuthenticated`

Zamiast tego używamy gotowej klasy:

```python
IsAuthenticated
```

Oznacza ona:

```text
tylko zalogowany użytkownik może skorzystać z widoku
```

Za sprawdzenie dodatkowych uprawnień do modyfikowania danych odpowiada przygotowana w pliku `permissions.py` klasa:

```python
BookAPIPermission
```

W naszym widoku listy książek mamy:

```python
@api_view(["GET", "POST"])
@permission_classes([IsAuthenticated, BookAPIPermission])
```

DRF sprawdzi wszystkie klasy z listy przed wykonaniem kodu funkcji.

Pierwsza klasa odpowiada na pytanie:

> Czy użytkownik jest zalogowany?

Druga klasa odpowiada na pytanie:

> Czy może wykonać daną operację na książkach?

---

## 21.2. Własna klasa uprawnień

Przyjrzyjmy się kodowi z sekcji 18.

```python
class BookAPIPermission(BasePermission):
```

`BasePermission` jest klasą dostarczaną przez Django REST Framework. Dziedziczymy po niej, żeby przygotować własną regułę autoryzacji.

W naszej klasie implementujemy metodę:

```python
def has_permission(self, request, view):
```

DRF wywoła tę metodę automatycznie podczas sprawdzania dostępu do widoku.

Metoda zwraca:

```text
True
= warunek tej klasy został spełniony

False
= warunek tej klasy nie został spełniony
```

Na początku sprawdzamy:

```python
if request.method in SAFE_METHODS:
    return True
```

Stała `SAFE_METHODS` oznacza:

```text
GET
HEAD
OPTIONS
```

Są to metody, których w naszym API nie wykorzystujemy do modyfikowania danych. Sam warunek uprawnień do metod bezpiecznych nie powoduje, że wszystkie te metody muszą być obsługiwane przez dany endpoint.

Jeżeli użytkownik jest zalogowany (sprawdziła to już klasa `IsAuthenticated`), może wykonać odczyt.

Następnie korzystamy ze słownika:

```python
permissions = {
    "POST": "biblioteka.add_book",
    "PUT": "biblioteka.change_book",
    "PATCH": "biblioteka.change_book",
    "DELETE": "biblioteka.delete_book",
}
```

Kluczem jest metoda HTTP, a wartością odpowiadające jej uprawnienie Django.

Przykład:

```text
POST
      |
      v
biblioteka.add_book
```

W tej części:

```python
required_permission = permissions.get(
    request.method,
)
```

pobieramy nazwę wymaganego uprawnienia z naszego słownika.

Jeżeli metoda nie została opisana w słowniku i nie jest jedną z metod bezpiecznych, odmawiamy dostępu:

```python
if required_permission is None:
    return False
```

Na koniec:

```python
return request.user.has_perm(
    required_permission,
)
```

sprawdzamy posiadanie uprawnienia przez użytkownika.

To dokładnie ten sam mechanizm `has_perm()`, o którym mówiliśmy na Lab 13.

Użytkownik może otrzymać to uprawnienie przez grupę, np.:

```text
Bibliotekarz
```

lub:

```text
Redaktor
```

Nie musimy ponownie tworzyć grup i przypisywać osobnych uprawnień tylko dla API.

Nie musimy też sprawdzać nazwy użytkownika ani statusu staff.

> [!IMPORTANT]
> Klasy `IsAuthenticated` i `BookAPIPermission` stosujemy razem. Sama `BookAPIPermission` zezwala na metody odczytu, ponieważ zakłada, że pierwsza klasa wcześniej sprawdziła logowanie.

---

## 21.3. Polityka dostępu do API

| Operacja | Gość | Czytelnik | Redaktor | Bibliotekarz |
|---|---:|---:|---:|---:|
| GET listy książek | Nie | Tak | Tak | Tak |
| GET szczegółów książki | Nie | Tak | Tak | Tak |
| POST nowej książki | Nie | Nie | Tak | Tak |

Redaktor jest dodatkową rolą z zadania samodzielnego, dlatego pojawi się w ostatnich dwóch kolumnach testów, jeśli utworzyłeś takie konto.

Zarówno bibliotekarz, jak i redaktor otrzymują uprawnienie `biblioteka.add_book`, więc obie role mogą korzystać z POST.

Czytelnik nie posiada tego uprawnienia, niezależnie od tego, czy korzysta z klasycznego formularza HTML, czy z API.

API ma na dzisiejszych zajęciach tylko odczyt i tworzenie książek. Nie implementujemy jeszcze PUT, PATCH ani DELETE. Słownik uprawnień w klasie nie dodaje tych metod automatycznie.

---

# 22. GET — lista książek

Dla:

```python
if request.method == "GET":
```

pobieramy książki:

```python
books = Book.objects.all().order_by(
    "title",
)
```

Następnie:

```python
serializer = BookSerializer(
    books,
    many=True,
)
```

`many=True` oznacza:

> serializujemy wiele obiektów.

---

# 23. `serializer.data`

Po serializacji:

```python
serializer.data
```

zawiera prostą reprezentację danych gotową do przekazania do:

```python
Response(...)
```

DRF następnie może zwrócić ją jako JSON.

---

# 24. POST — tworzenie książki

Dla `POST` mamy:

```python
serializer = BookSerializer(
    data=request.data,
)
```

`request.data` zawiera dane przesłane do API.

Następnie:

```python
serializer.is_valid()
```

sprawdza dane.

To bardzo podobny schemat do:

```python
form.is_valid()
```

poznanego przy `ModelForm`.

---

# 25. `serializer.save()`

Jeżeli dane są poprawne:

```python
serializer.save()
```

tworzy nowy:

```text
Book
```

w bazie danych.

Czyli:

```text
JSON
   |
   v
serializer
   |
   v
walidacja
   |
   v
Book
   |
   v
SQLite
```

---

# 26. Routing API

W:

```text
biblioteka/urls.py
```

dodaj:

```python
path(
    "api/books/",
    views.book_api_list,
    name="book_api_list",
),
```

Uruchom:

```bash
python manage.py runserver
```

Najpierw zaloguj się w tej samej przeglądarce przy użyciu konta:

```text
czytelnik1
```

pod adresem:

```text
http://127.0.0.1:8000/login/
```

Jeżeli jesteś zalogowany jako superuser po pracy w panelu administratora, wyloguj się i użyj konta czytelnika.

Następnie otwórz:

```text
http://127.0.0.1:8000/api/books/
```

Używaj konsekwentnie tego samego adresu hosta (np. 127.0.0.1), ponieważ przeglądarka przechowuje sesję dla określonej domeny. Nie przechodź między localhost a 127.0.0.1 w trakcie testu.

---

# 27. Pierwsza odpowiedź API

Zamiast naszej zwykłej strony Biblioteki powinniśmy zobaczyć dane książek.

Czytelnik może odczytać dane, ponieważ jesteśmy już zalogowani. Jeżeli otworzymy ten sam endpoint w oknie prywatnym bez logowania, API odmówi dostępu.

Przykładowo:

```json
[
    {
        "id": 2,
        "title": "Hobbit",
        "author": 3,
        "author_name": "J.R.R. Tolkien",
        "year": 1937,
        "category": "Fantasy",
        "available": true,
        "description": ""
    },
    {
        "id": 1,
        "title": "Solaris",
        "author": 1,
        "author_name": "Stanisław Lem",
        "year": 1961,
        "category": "Science fiction",
        "available": true,
        "description": "..."
    }
]
```

---

# 28. Browsable API

Django REST Framework potrafi wyświetlać dane nie tylko jako surowy JSON.

W przeglądarce może pojawić się:

```text
Browsable API
```

czyli interfejs ułatwiający testowanie endpointów podczas tworzenia aplikacji.

Możemy zobaczyć m.in.:

```text
adres
metodę
odpowiedź
dane
kod odpowiedzi
```

To narzędzie deweloperskie.

Nie jest to frontend przeznaczony dla końcowego użytkownika aplikacji.

Browsable API wykorzystuje te same reguły dostępu co odpowiedź JSON. W przypadku czytelnika formularz POST nie powinien być udostępniony, a próba wykonania POST bezpośrednio przez klienta API także zakończy się odmową.

Do logowania nadal korzystamy z naszego adresu `/login/`.

Jeżeli chcesz zobaczyć sam JSON, będąc zalogowanym otwórz:

```text
/api/books/?format=json
```

Parametr formatu nie zmienia uprawnień do endpointu.

---

# 29. Kod odpowiedzi `200`

Dla poprawnego żądania zalogowanego użytkownika:

```text
GET /api/books/
```

powinniśmy otrzymać:

```text
200 OK
```

czyli:

> żądanie zostało poprawnie obsłużone.

---

# 30. Test POST

Czytelnik może przeglądać książki, ale nie może ich dodawać.

Wróć do zwykłej aplikacji, wyloguj się przyciskiem z poprzedniego laboratorium i zaloguj się pod adresem:

```text
/login/
```

kontem:

```text
bibliotekarz1
```

Nie używamy superusera, ponieważ chcemy zweryfikować uprawnienia otrzymane dzięki grupie Bibliotekarz.

Następnie przejdź do:

```text
/api/books/
```

Browsable API pozwala testować również metodę:

```text
POST
```

Na koncie bibliotekarza powinien pojawić się formularz umożliwiający przesłanie danych. Framework skorzysta z naszej aktywnej sesji i obsłuży ochronę CSRF.

Przykładowo możesz skorzystać z formularza HTML dostępnego w Browsable API albo wybrać w nim formularz surowych danych (Raw data) i typ application/json.

Przykładowe dane:

```json
{
    "title": "Eden",
    "author": 1,
    "year": 1959,
    "category": "Science fiction",
    "available": true,
    "description": "Powieść Stanisława Lema."
}
```

Pamiętaj:

```text
author
```

to `id` istniejącego autora.

Jeżeli w Twojej bazie nie ma autora o ID 1, użyj identyfikatora rzeczywiście istniejącego autora.

Zalogowany redaktor może wykonać tę samą operację, jeżeli wykonałeś zadanie 3. Obie grupy posiadają uprawnienie `biblioteka.add_book`.

---

# 31. `201 Created`

Jeżeli książka zostanie poprawnie utworzona, zwracamy:

```python
status=status.HTTP_201_CREATED
```

czyli:

```text
201 Created
```

Kod:

```text
201
```

oznacza, że nowy zasób został utworzony.

Sprawdź potem:

```text
/books/
```

Nowa książka powinna być widoczna również w zwykłym interfejsie HTML.

To ta sama baza danych.

---

# 32. Jeden model — dwa interfejsy

Mamy teraz:

```text
Book
```

i dwie drogi dostępu.

## HTML

```text
/books/
```

zwraca:

```text
gotową stronę
```

## API

```text
/api/books/
```

zwraca:

```text
dane
```

Obydwa korzystają z:

```text
tego samego modelu
tej samej bazy danych
tego samego systemu uprawnień
```

Dostęp do formularza dodawania książki w HTML i wykonanie POST przez API to dwie różne drogi do zmiany tej samej bazy danych. Dlatego w obu przypadkach sprawdzamy uprawnienie `biblioteka.add_book`.

---

# 33. Błąd walidacji

Pozostań zalogowany jako bibliotekarz (lub redaktor posiadający uprawnienie do dodawania książek).

Spróbuj wysłać:

```json
{
    "title": "",
    "author": 1,
    "year": 1959
}
```

Serializer powinien odrzucić dane.

Zwracamy wtedy:

```python
status=status.HTTP_400_BAD_REQUEST
```

czyli:

```text
400 Bad Request
```

Odpowiedź może zawierać informacje o błędach pól.

Użytkownik bez uprawnień otrzyma wcześniej 403, ponieważ sprawdzenie dostępu odbywa się przed uruchomieniem kodu widoku i walidacją serializera.

---

# 34. `400 Bad Request`

Kod:

```text
400
```

oznacza, że żądanie nie może zostać poprawnie przetworzone z powodu przesłanych danych.

Przykładowo:

```text
brak wymaganego pola
niepoprawna wartość
nieistniejący autor
```

---

# 35. Niezalogowany POST

Wyloguj się z aplikacji.

Otwórz:

```text
/api/books/
```

Przy:

```python
@permission_classes([IsAuthenticated, BookAPIPermission])
```

operacja modyfikująca powinna zostać zablokowana.

Czytanie przez:

```text
GET
```

również powinno zostać zablokowane.

Przy naszym ustawieniu uwierzytelniania sesyjnego otrzymamy odpowiedź:

```text
403 Forbidden
```

W odpowiedzi API możemy zobaczyć komunikat podobny do:

```json
{
    "detail": "Authentication credentials were not provided."
}
```

Treść zależy m.in. od języka aplikacji.

To pokazuje, że API również posiada:

```text
kontrolę dostępu
```

Nie oznacza to, że strona główna i ekran logowania przestały być publiczne — ograniczamy tutaj dostęp do danych udostępnianych przez API.

---

## 35.1. POST jako zalogowany czytelnik

Zaloguj się ponownie w zwykłej aplikacji:

```text
czytelnik1
```

i przejdź na:

```text
/api/books/
```

Teraz GET zadziała, ale formularz POST nie powinien być dostępny.

Zwróć uwagę na różnicę:

```text
niezalogowany użytkownik
= IsAuthenticated odmawia dostępu

czytelnik
= IsAuthenticated zezwala na dostęp,
  ale BookAPIPermission odmawia wykonania POST
```

Jeżeli ktoś wyśle żądanie POST bezpośrednio do API z sesją czytelnika, kontrola uprawnień nadal odmówi dostępu.

---

## 35.2. Praktyczne sprawdzenie zabezpieczeń bez interfejsu

Brak formularza nie jest zabezpieczeniem — tak samo jak brak przycisku w poprzednim laboratorium.

Możemy wykonać dodatkową, krótką demonstrację za pomocą klienta testowego dostarczanego przez Django REST Framework.

Otwórz osobny terminal w katalogu projektu i aktywuj środowisko wirtualne.

Uruchom:

```bash
python manage.py shell
```

Wklej najpierw:

```python
from django.contrib.auth import get_user_model
from rest_framework.test import APIClient

from biblioteka.models import Author, Book

User = get_user_model()

client = APIClient(HTTP_HOST="127.0.0.1")
```

To narzędzie wykonuje żądania do aplikacji w środowisku testowym Pythona.

Nie zmieniamy konfiguracji uruchomionego serwera.

Upewnij się, że masz w bazie co najmniej jednego autora, a następnie przygotuj dane:

```python
author_id = Author.objects.first().id

data = {
    "title": "Test uprawnien API",
    "author": author_id,
    "year": 2020,
    "category": "Science fiction",
    "available": True,
    "description": "Dane testowe.",
}

before = Book.objects.count()
```

Spróbuj wykonać GET i POST jako gość:

```python
response = client.get("/api/books/")
print(response.status_code)

response = client.post(
    "/api/books/",
    data,
    format="json",
)
print(response.status_code)
```

W obu przypadkach oczekujemy:

```text
403
```

Następnie w kliencie testowym ustaw konto czytelnika:

```python
client.force_login(
    User.objects.get(username="czytelnik1"),
)
```

`force_login()` to funkcja wyłącznie klienta testowego, która przygotowuje zalogowanie wskazanego użytkownika na potrzeby testu, bez konieczności wpisywania hasła w skrypcie. Nie jest elementem API publicznej aplikacji.

Powtórz operacje:

```python
response = client.get("/api/books/")
print(response.status_code)

response = client.post(
    "/api/books/",
    data,
    format="json",
)
print(response.status_code)
```

Oczekujemy:

```text
200
403
```

Sprawdź również, czy nie została dodana żadna książka:

```python
print(Book.objects.count() == before)
```

Powinniśmy otrzymać:

```text
True
```

W ten sposób testujemy rzeczywistą odmowę zapisu po stronie backendu, a nie tylko obecność przycisku.

Na koniec wyjdź z konsoli Django:

```python
exit()
```

> [!NOTE]
> Domyślny klient testowy DRF nie wymusza sprawdzania CSRF, ponieważ w tym ćwiczeniu sprawdzamy wyłącznie autoryzację (uprawnienia). Nie wyłączamy ochrony CSRF w działającej aplikacji — prawidłowe żądania z sesji przeglądarkowej nadal podlegają tej ochronie.

---

## 35.3. Zmiana uprawnienia grupy

Tak jak na Lab 13, możemy zmienić dostęp bez modyfikowania kodu.

Zaloguj się w osobnym oknie jako superuser do panelu administratora. Otwórz grupę Bibliotekarz i tymczasowo usuń:

```text
Can add book
```

Zapisz grupę i odśwież:

```text
/books/
/api/books/
```

w oknie, w którym jesteś zalogowany jako `bibliotekarz1`.

Przycisk dodawania powinien zniknąć w klasycznej aplikacji, a formularz POST w Browsable API nie powinien być dostępny. Oba interfejsy odczytują to samo uprawnienie Django.

Przywróć grupie `Can add book` i odśwież strony.

Dodawanie powinno ponownie działać.

Nie zmieniliśmy ani kodu widoków HTML, ani kodu API.

Na koniec pozostaw poprawnie skonfigurowaną grupę Bibliotekarz zgodnie z Lab 13.

---

# 36. Szczegóły jednej książki

Przygotujemy kolejny chroniony endpoint tylko do odczytu:

```text
GET /api/books/1/
```

W:

```text
views.py
```

dodaj:

```python
@api_view(["GET"])
@permission_classes([IsAuthenticated])
def book_api_detail(request, book_id):

    book = get_object_or_404(
        Book,
        id=book_id,
    )

    serializer = BookSerializer(
        book,
    )

    return Response(
        serializer.data,
    )
```

Do odczytu jednej książki wystarczy klasa `IsAuthenticated`. Dzięki temu każdy zalogowany użytkownik może otworzyć szczegóły, ale anonimowy nie ma bezpośredniego dostępu do danych.

Nie potrzebujemy klasy `BookAPIPermission` w tym widoku, ponieważ obsługujemy wyłącznie odczyt i nie implementujemy zapisu.

---

# 37. Routing szczegółów API

W:

```text
urls.py
```

dodaj:

```python
path(
    "api/books/<int:book_id>/",
    views.book_api_detail,
    name="book_api_detail",
),
```

Zaloguj się jako czytelnik (lub inne konto posiadające dostęp do katalogu).

Otwórz:

```text
/api/books/1/
```

Jeżeli książka ma inny identyfikator, wpisz jej istniejące ID.

Przykładowa odpowiedź:

```json
{
    "id": 1,
    "title": "Solaris",
    "author": 1,
    "author_name": "Stanisław Lem",
    "year": 1961,
    "category": "Science fiction",
    "available": true,
    "description": "..."
}
```

---

# 38. Nieistniejąca książka

Pozostań zalogowany jako czytelnik lub bibliotekarz, aby żądanie przeszło kontrolę dostępu.

Spróbuj:

```text
/api/books/999999/
```

Ponieważ wykorzystujemy:

```python
get_object_or_404(...)
```

otrzymamy odpowiedź:

```text
404 Not Found
```

Podobnie jak w zwykłym widoku HTML.

Różni się głównie format odpowiedzi.

Jeżeli wykonamy to samo żądanie bez zalogowania, może ono zostać odrzucone wcześniej (403), zanim dojdziemy do wyszukiwania książki w bazie.

---

# 39. HTML 404 a API 404

Zwykła strona może zwrócić użytkownikowi:

```text
stronę HTML z informacją o błędzie
```

API może zwrócić np. dane opisujące błąd.

Kod HTTP pozostaje:

```text
404
```

To kolejny przykład, że:

```text
HTTP
```

jest wspólną podstawą zarówno dla:

```text
HTML
```

jak i:

```text
API
```

---

# 40. Serializacja

Dla:

```text
GET
```

proces wygląda:

```text
Book z bazy
     |
     v
BookSerializer
     |
     v
proste dane Pythona
     |
     v
JSON
     |
     v
response
```

To nazywamy:

```text
serializacją
```

---

# 41. Deserializacja

Dla:

```text
POST
```

idziemy w drugą stronę:

```text
JSON
  |
  v
request.data
  |
  v
BookSerializer
  |
  v
walidacja
  |
  v
Book
  |
  v
baza
```

Możemy mówić o:

```text
deserializacji
```

czyli przekształceniu przesłanych danych w formę, na podstawie której możemy utworzyć obiekt.

---

# 42. Serializer a walidacja

Serializer nie tylko zamienia format danych.

Może również sprawdzać dane.

Przykład:

```python
serializer = BookSerializer(
    data=request.data,
)
```

następnie:

```python
serializer.is_valid()
```

i:

```python
serializer.errors
```

To bardzo podobny sposób pracy do:

```text
ModelForm
```

---

# 43. ModelForm i ModelSerializer obok siebie

## Formularz HTML

```text
BookForm
```

```python
form = BookForm(
    request.POST,
)
```

```python
form.is_valid()
```

```python
form.save()
```

---

## API

```text
BookSerializer
```

```python
serializer = BookSerializer(
    data=request.data,
)
```

```python
serializer.is_valid()
```

```python
serializer.save()
```

Podobieństwo nie jest przypadkowe.

---

# 44. GET i POST

W jednym endpointcie:

```text
/api/books/
```

obsługujemy dwie metody.

## GET

```text
pobierz dane
```

## POST

```text
utwórz dane
```

Możemy więc opisywać operację nie tylko adresem, ale parą:

```text
metoda HTTP + URL
```

Przykład:

```text
GET  /api/books/
POST /api/books/
```

To są dwie różne operacje.

---

# 45. Co z PUT, PATCH i DELETE?

W pełnym CRUD API często spotkamy:

```text
GET
POST
PUT
PATCH
DELETE
```

W uproszczeniu:

```text
GET
= odczyt

POST
= utworzenie

PUT / PATCH
= aktualizacja

DELETE
= usunięcie
```

Na tych zajęciach implementujemy jedynie:

```text
GET
POST
```

żeby zrozumieć ideę API.

Nie potrzebujemy budować pełnego API CRUD.

Bibliotekarz i redaktor nadal mogą edytować książki za pomocą widoków HTML, a bibliotekarz również je usuwać. Na dzisiejszych zajęciach nie udostępniamy jeszcze tych operacji przez API.

Gdybyśmy w przyszłości dodawali PUT, PATCH i DELETE dla książek, klasa `BookAPIPermission` zawiera już odpowiednie mapowania uprawnień. Dodatkowo musielibyśmy zaimplementować obsługę tych metod w widokach i dopuścić je w `@api_view`.

---

# 46. REST

Termin:

```text
REST
```

opisuje styl projektowania interfejsów sieciowych.

Na tym kursie nie będziemy analizowali całej teorii REST.

Wystarczy praktyczna idea:

```text
zasób
= książka

kolekcja zasobów
= książki
```

i adresy:

```text
/api/books/
```

oraz:

```text
/api/books/1/
```

Operację określa również:

```text
metoda HTTP
```

---

# 47. Endpointy naszej aplikacji

Mamy obecnie:

| Metoda | Adres | Zastosowanie | Wymagania |
|---|---|---|---|
| `GET` | `/api/books/` | lista książek | zalogowanie |
| `POST` | `/api/books/` | utworzenie książki | zalogowanie + `biblioteka.add_book` |
| `GET` | `/api/books/<id>/` | szczegóły książki | zalogowanie |

To wystarczy, żeby zobaczyć podstawowy sposób działania API.

---

# 48. `views.py` — fragment API

Pełny fragment może wyglądać następująco.

Jest to fragment dotyczący wyłącznie REST API. W pliku `views.py` zachowujemy wszystkie dotychczasowe widoki HTML, ich dekoratory z Lab 13 oraz istniejące importy (m.in. `Book` z `.models` i `get_object_or_404` z `django.shortcuts`).

Jeżeli implementacje `book_api_list` oraz `book_api_detail` już znajdują się w pliku, zastąp ich dotychczasowe wersje zamiast tworzyć kolejne funkcje o tych samych nazwach:

```python
from rest_framework import status
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response

from .permissions import BookAPIPermission
from .serializers import BookSerializer


@api_view(["GET", "POST"])
@permission_classes([IsAuthenticated, BookAPIPermission])
def book_api_list(request):

    if request.method == "GET":
        books = Book.objects.all().order_by(
            "title",
        )

        serializer = BookSerializer(
            books,
            many=True,
        )

        return Response(
            serializer.data,
        )

    serializer = BookSerializer(
        data=request.data,
    )

    if serializer.is_valid():
        serializer.save()

        return Response(
            serializer.data,
            status=status.HTTP_201_CREATED,
        )

    return Response(
        serializer.errors,
        status=status.HTTP_400_BAD_REQUEST,
    )


@api_view(["GET"])
@permission_classes([IsAuthenticated])
def book_api_detail(request, book_id):

    book = get_object_or_404(
        Book,
        id=book_id,
    )

    serializer = BookSerializer(
        book,
    )

    return Response(
        serializer.data,
    )
```

---

## 48.1. `permissions.py` — pełna wersja

Dla przypomnienia, zawartość pliku:

```text
biblioteka/permissions.py
```

powinna wyglądać następująco:

```python
from rest_framework.permissions import BasePermission, SAFE_METHODS


class BookAPIPermission(BasePermission):
    message = "Nie masz uprawnień do wykonania tej operacji."

    def has_permission(self, request, view):

        if request.method in SAFE_METHODS:
            return True

        permissions = {
            "POST": "biblioteka.add_book",
            "PUT": "biblioteka.change_book",
            "PATCH": "biblioteka.change_book",
            "DELETE": "biblioteka.delete_book",
        }

        required_permission = permissions.get(
            request.method,
        )

        if required_permission is None:
            return False

        return request.user.has_perm(
            required_permission,
        )
```

## 48.2. `settings.py` — konfiguracja dostępu

Na końcu pliku:

```text
config/settings.py
```

powinniśmy mieć wcześniej dodane ustawienia:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.BasicAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

Nie tworzymy dodatkowej kopii tych ustawień, jeśli zostały już dodane w sekcji 11.1.

Pamiętajmy, że nie zmieniamy konfiguracji logowania z Lab 13:

```python
LOGIN_URL = "login"
LOGIN_REDIRECT_URL = "home"
LOGOUT_REDIRECT_URL = "home"
```

Nadal korzystamy ze zwykłego formularza logowania Django.

## 48.3. Jak współpracują te pliki?

```text
settings.py
= wybór sposobu uwierzytelniania i domyślnej kontroli dostępu

permissions.py
= określenie specjalnych uprawnień do operacji na książkach

views.py
= wskazanie, jakie reguły sprawdzić, i obsługa żądania

serializers.py
= przekształcenie i walidacja danych
```

Dzięki wydzieleniu reguł uprawnień do osobnego pliku logika zapisu danych w widoku pozostaje taka sama jak w pierwszym przykładzie API.

---

# 49. `serializers.py` — pełna wersja

```python
from rest_framework import serializers

from .models import Book


class BookSerializer(serializers.ModelSerializer):

    author_name = serializers.StringRelatedField(
        source="author",
        read_only=True,
    )

    class Meta:
        model = Book

        fields = [
            "id",
            "title",
            "author",
            "author_name",
            "year",
            "category",
            "available",
            "description",
        ]
```

---

# 50. `urls.py` — fragment API

Poniższe dwa adresy powinny znajdować się w istniejącej liście `urlpatterns` w pliku `biblioteka/urls.py`, obok tras HTML i logowania z poprzednich laboratoriów.

Nie zastępujemy całej listy adresów tym fragmentem.

```python
path(
    "api/books/",
    views.book_api_list,
    name="book_api_list",
),

path(
    "api/books/<int:book_id>/",
    views.book_api_detail,
    name="book_api_detail",
),
```

---

# 51. Test API w DevTools

Zaloguj się jako czytelnik, a następnie otwórz:

```text
/api/books/
```

Następnie:

```text
F12
```

i:

```text
Network
```

Odśwież stronę.

Znajdź request.

Sprawdź:

```text
Request Method
Status
Content-Type
Response
```

Dla odpowiedzi API możemy zobaczyć typ związany z:

```text
application/json
```

w zależności od wybranego sposobu renderowania odpowiedzi.

Aby otrzymać odpowiedź JSON w przeglądarce, możesz dodatkowo otworzyć:

```text
/api/books/?format=json
```

Następnie wyloguj się za pomocą interfejsu HTML i powtórz odczyt tego adresu w DevTools.

Sprawdź różnicę w polu Status oraz w treści Response.

Pierwsze żądanie powinno zostać obsłużone poprawnie (200), drugie powinno otrzymać odmowę dostępu (403) przy naszej konfiguracji sesyjnej.

---

# 52. Content-Type

Nagłówek:

```text
Content-Type
```

informuje:

> jaki rodzaj danych znajduje się w odpowiedzi lub żądaniu.

Dla zwykłej strony HTML możemy spotkać:

```text
text/html
```

Dla JSON:

```text
application/json
```

To dobry moment, aby wrócić do pojęcia:

```text
nagłówków HTTP
```

które celowo pominęliśmy na pierwszych zajęciach.

---

# 53. Accept

Klient może również informować serwer, jaki format odpowiedzi preferuje.

Służy do tego m.in. nagłówek:

```text
Accept
```

Django REST Framework posiada mechanizm:

```text
content negotiation
```

który może dobrać sposób reprezentacji odpowiedzi.

Nie będziemy konfigurowali go ręcznie.

Ważne jest samo zauważenie, że:

```text
ten sam endpoint
```

może być reprezentowany przez różne renderery podczas pracy deweloperskiej.

Zmiana formatu odpowiedzi (np. Browsable API albo JSON) nie zmienia polityki dostępu. Zabezpieczony endpoint nie staje się publiczny po zmianie nagłówka Accept.

---

# 54. Czy API zastępuje HTML?

Nie.

Możemy mieć jednocześnie:

```text
HTML
```

dla użytkownika korzystającego ze strony

oraz:

```text
API
```

dla innych aplikacji.

Przykład:

```text
Django + templates
= klasyczna aplikacja webowa
```

ale jednocześnie:

```text
Django REST Framework
= API dla aplikacji mobilnej
```

Oba rozwiązania mogą działać na:

```text
tej samej bazie
```

---

# 55. Czy projekt zaliczeniowy musi mieć API?

Nie.

W projekcie zaliczeniowym znacznie ważniejsze są:

```text
poprawna struktura Django
modele
baza danych
formularze
CRUD
HTML
CSS
logika aplikacji
kontrola dostępu
zrozumienie własnego kodu
```

REST API jest:

```text
opcjonalnym rozszerzeniem
```

Jeżeli ktoś chce je dodać i potrafi wyjaśnić jego działanie — bardzo dobrze.

Nie warto jednak dodawać API tylko po to, aby:

```text
projekt wyglądał na bardziej skomplikowany
```

---

# 56. Aktualna architektura aplikacji

Mamy już dwa równoległe przepływy.

## HTML

```text
request
   |
   v
view
   |
   v
ORM
   |
   v
model
   |
   v
template
   |
   v
HTML
```

## API

```text
request
   |
   v
API view
   |
   v
ORM
   |
   v
model
   |
   v
serializer
   |
   v
JSON
```

Model i baza danych są wspólne.

Do obu przepływów musimy dodać także kontrolę dostępu.

Dla chronionych widoków HTML:

```text
request
   |
   v
login_required
   |
   v
permission_required (dla operacji modyfikujących)
   |
   v
view
```

Dla chronionych widoków API:

```text
request
   |
   v
SessionAuthentication
   |
   v
IsAuthenticated
   |
   v
BookAPIPermission (dla endpointu listy GET/POST)
   |
   v
API view
```

Te mechanizmy korzystają z tego samego systemu użytkowników, grup i uprawnień Django.

Nie chcemy tworzyć sytuacji, w której użytkownik bez odpowiednich uprawnień nie może wykonać operacji w HTML, ale może wykonać ją przez API.

---

# 57. Sprawdzamy aplikację

Uruchom:

```bash
python manage.py check
```

Następnie:

```bash
python manage.py runserver
```

Sprawdź:

```text
/books/
/api/books/
/api/books/1/
```

W API sprawdź:

1. `GET` listy bez logowania,
2. `GET` szczegółów bez logowania,
3. `GET` listy po zalogowaniu jako czytelnik,
4. `GET` szczegółów po zalogowaniu,
5. `GET` nieistniejącej książki po zalogowaniu,
6. `POST` bez logowania,
7. `POST` po zalogowaniu jako czytelnik,
8. `POST` poprawnych danych jako bibliotekarz,
9. `POST` błędnych danych jako bibliotekarz,
10. `POST` jako redaktor, jeżeli wykonałeś zadanie 3,
11. odczyt danych po ponownym wylogowaniu.

W przypadku testów POST dla gościa i czytelnika, którzy nie powinni mieć dostępu do formularza, możesz skorzystać z klienta testowego pokazanego w sekcji 35.2.

Oczekiwane wyniki po zakończeniu laboratorium:

| Żądanie | Gość | Czytelnik | Redaktor | Bibliotekarz |
|---|:---:|:---:|:---:|:---:|
| GET /api/books/ | 403 | 200 | 200 | 200 |
| GET /api/books/1/ (istniejąca książka) | 403 | 200 | 200 | 200 |
| GET nieistniejącej książki | 403 | 404 | 404 | 404 |
| POST /api/books/ (poprawne dane) | 403 | 403 | 201 | 201 |
| POST /api/books/ (błędne dane) | 403 | 403 | 400 | 400 |

W tabeli przy żądaniach z sesją zakładamy poprawną ochronę CSRF (np. korzystanie z Browsable API) i że odpowiednie konto jest aktywne. ID książki dostosuj do swojej bazy danych.

Redaktora uwzględniamy, ponieważ nadaliśmy mu uprawnienie `biblioteka.add_book` w ramach zadania samodzielnego.

Pamiętaj, że o dostępie decydują konkretne uprawnienia, nie nazwy grup.

Na zakończenie sprawdź również, czy widoki HTML oraz formularz tworzenia kont czytelników nadal zachowują zasady z Lab 13. Dodanie API nie powinno zmieniać dotychczasowej funkcjonalności aplikacji.

---

# 58. Zapisujemy zmiany w Git

Pamiętaj, że użytkownicy, grupy i ich uprawnienia przechowywane są w lokalnej bazie danych. Nie dodawaj do publicznego repozytorium bazy zawierającej konta testowe, haseł ani środowiska wirtualnego.

Sprawdź:

```bash
git status
```

Powinniśmy zobaczyć m.in.:

```text
biblioteka/permissions.py
biblioteka/serializers.py
biblioteka/views.py
biblioteka/urls.py
config/settings.py
requirements.txt
```

Dodaj:

```bash
git add .
```

Commit:

```bash
git commit -m "Dodanie prostego REST API dla książek z kontrolą dostępu"
```

Wyślij:

```bash
git push
```

---

# 59. Zadania do samodzielnego przećwiczenia

Zadania są **nieobowiązkowe**.

Przykładowe rozwiązania zostaną pokazane na początku następnego laboratorium.

---

## Zadanie 1 — API autorów

Utwórz:

```text
AuthorSerializer
```

oraz endpoint:

```text
GET /api/authors/
```

Odpowiedź powinna zawierać minimum:

```text
id
first_name
last_name
```

Nie trzeba implementować `POST`.

Endpoint ma być dostępny wyłącznie dla zalogowanych użytkowników, tak samo jak odczyt książek.

Wykorzystaj:

```python
@api_view(["GET"])
@permission_classes([IsAuthenticated])
```

bezpośrednio nad definicją funkcji widoku listy autorów.

Wykorzystaj istniejące importy DRF w `views.py` i nie używaj klasy `IsAuthenticatedOrReadOnly`.

Przetestuj żądanie jako gość (403), czytelnik (200) oraz bibliotekarz (200).

---

## Zadanie 2 — liczba książek autora

Rozbuduj:

```text
AuthorSerializer
```

o pole tylko do odczytu:

```text
books_count
```

które pokazuje liczbę książek autora.

Możesz wykorzystać:

```python
serializers.IntegerField(
    source="books.count",
    read_only=True,
)
```

Sprawdź wynik dla kilku autorów, będąc zalogowanym.

Zmiana serializera nie zmienia reguł dostępu do endpointu. Nie usuwaj zabezpieczenia z zadania 1.

---

## Zadanie 3 — filtrowanie API przez GET

Rozbuduj:

```text
GET /api/books/
```

tak, aby obsługiwał:

```text
?available=yes
```

oraz:

```text
?available=no
```

Podobnie jak wcześniej w zwykłym widoku HTML wykorzystaj:

```python
request.GET.get(...)
```

lub odpowiedni obiekt requestu DRF:

```python
request.query_params.get("available")
```

Filtr zastosuj w części obsługującej GET i zachowaj dotychczasowe dekoratory:

```python
@api_view(["GET", "POST"])
@permission_classes([IsAuthenticated, BookAPIPermission])
```

Sprawdź filtrowanie jako zalogowany czytelnik. Następnie sprawdź, czy dodanie parametrów do adresu nie umożliwia przeglądania książek bez zalogowania.

---

## Zadanie 4 — API szczegółów autora

Przygotuj:

```text
GET /api/authors/<id>/
```

Wykorzystaj:

```text
get_object_or_404
serializer
Response
```

Nieistniejący autor powinien zwracać:

```text
404
```

dla zalogowanego użytkownika.

Tak jak przy szczegółach książki, zabezpiecz widok:

```python
@api_view(["GET"])
@permission_classes([IsAuthenticated])
```

Upewnij się, że anonimowy użytkownik nie może odczytać szczegółów autorów, nawet jeżeli zna ich identyfikatory.

---

## Zadanie 5 — API we własnym projekcie

Dla projektu zaliczeniowego zaplanuj **opcjonalnie** jeden endpoint, który mógłby mieć sens.

Przykłady:

```text
GET /api/tasks/
GET /api/events/
GET /api/movies/
```

Zapisz:

```text
jakie dane zwraca?
kto mógłby z niego korzystać?
jakie zalogowanie lub uprawnienia będą wymagane?
czy API rzeczywiście jest potrzebne?
```

Jeżeli odpowiedź brzmi:

```text
API nie jest potrzebne
```

to również jest poprawny wniosek.

Jeśli zdecydujesz się dodać API, pamiętaj, że powinno przestrzegać tych samych zasad dostępu co pozostałe funkcjonalności Twojego projektu.

---

# 60. Co dalej?

Na tym etapie poznaliśmy wszystkie główne elementy techniczne wymagane na przedmiocie:

```text
HTML
CSS
Flexbox
HTTP
Django
routing
views
templates
models
SQLite
ORM
formularze
CRUD
użytkowników
grupy i uprawnienia
bezpieczeństwo
REST API
JSON
```

Od kolejnego laboratorium przechodzimy do:

```text
pracy projektowej
```

Najbliższe zajęcia będą przeznaczone na:

- uporządkowanie własnego projektu,
- sprawdzenie modeli,
- sprawdzenie routingu,
- sprawdzenie CRUD,
- konsultacje,
- rozwiązywanie problemów,
- przygotowanie projektu do oddania.

Podczas konsultacji najważniejsze będzie pytanie:

> Czy potrafisz wyjaśnić, jak działa kod Twojego projektu?

Projekt nie musi być bardzo skomplikowany.

Powinien przede wszystkim być:

```text
działający
uporządkowany
zrozumiały dla autora
```
