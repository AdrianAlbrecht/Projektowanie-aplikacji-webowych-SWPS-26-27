# Projektowanie aplikacji webowych — semestr 2026Z

## Lab 11 — Formularze Django i `ModelForm`

---

## 1. Cel zajęć

Na poprzednich zajęciach nauczyliśmy się:

- pobierać dane z bazy,
- filtrować je przez ORM,
- tworzyć strony szczegółów,
- korzystać z dynamicznych adresów URL.

Do tej pory dane dodawaliśmy jednak głównie przez:

```text
panel administratora Django
```

Dzisiaj przygotujemy pierwszy właściwy formularz działający bezpośrednio w naszej aplikacji.

Po zakończeniu laboratorium powinniśmy:

- rozumieć różnicę między zwykłym formularzem HTML a formularzem Django,
- utworzyć plik `forms.py`,
- utworzyć `ModelForm`,
- wygenerować pola formularza na podstawie modelu,
- rozumieć przepływ `GET` i `POST`,
- korzystać z `form.is_valid()`,
- zapisać poprawne dane przez `form.save()`,
- korzystać z `redirect()`,
- znać rolę `{% csrf_token %}`,
- wyświetlać błędy walidacji,
- dodać książkę z poziomu aplikacji bez korzystania z panelu administratora.

> [!CAUTION]
> **Biblioteka, katalog książek oraz system wypożyczania książek są tematami niedozwolonymi w projekcie zaliczeniowym.**
>
> Biblioteka jest wspólnym projektem ćwiczeniowym rozwijanym podczas laboratoriów.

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

Uruchom:

```bash
python manage.py check
```

---

# 3. Przykładowe rozwiązania z poprzedniego laboratorium

Na końcu `lab10` znajdowało się pięć nieobowiązkowych zadań.

Poniżej znajduje się przykładowe rozwiązanie każdego z nich.

---

## Zadanie 1 — wyszukiwanie po autorze

W:

```text
biblioteka/views.py
```

dodaj import:

```python
from django.db.models import Q
```

Następnie zmień fragment wyszukiwania:

```python
if query:
    books = books.filter(
        Q(title__icontains=query)
        |
        Q(author__last_name__icontains=query)
    )
```

Pełny fragment:

```python
def book_list(request):
    books = Book.objects.all().order_by(
        "title",
    )

    query = request.GET.get(
        "query",
        "",
    )

    available_filter = request.GET.get(
        "available",
        "",
    )

    if query:
        books = books.filter(
            Q(title__icontains=query)
            |
            Q(author__last_name__icontains=query)
        )

    if available_filter == "yes":
        books = books.filter(
            available=True,
        )

    elif available_filter == "no":
        books = books.filter(
            available=False,
        )

    context = {
        "books": books,
        "query": query,
        "available_filter": available_filter,
    }

    return render(
        request,
        "biblioteka/book_list.html",
        context,
    )
```

Teraz wyszukiwanie może znaleźć zarówno:

```text
Solaris
```

jak i:

```text
Lem
```

---

## Zadanie 2 — filtrowanie po roku

W formularzu dodaj:

```django
<div>
    <label for="year-from">
        Rok od:
    </label>

    <input
        type="number"
        id="year-from"
        name="year_from"
        value="{{ year_from }}"
    >
</div>
```

W widoku:

```python
year_from = request.GET.get(
    "year_from",
    "",
)
```

oraz:

```python
if year_from:
    books = books.filter(
        year__gte=year_from,
    )
```

Do `context` dodaj:

```python
"year_from": year_from,
```

Przykładowy adres:

```text
/books/?year_from=1950
```

---

## Zadanie 3 — sortowanie z formularza

W szablonie:

```django
<div>
    <label for="sort">
        Sortowanie:
    </label>

    <select
        id="sort"
        name="sort"
    >
        <option value="title">
            Tytuł A-Z
        </option>

        <option value="-title">
            Tytuł Z-A
        </option>

        <option value="year">
            Rok rosnąco
        </option>

        <option value="-year">
            Rok malejąco
        </option>
    </select>
</div>
```

W widoku:

```python
sort = request.GET.get(
    "sort",
    "title",
)
```

Dla bezpieczeństwa ograniczamy dopuszczalne wartości:

```python
allowed_sorting = [
    "title",
    "-title",
    "year",
    "-year",
]

if sort not in allowed_sorting:
    sort = "title"
```

Następnie:

```python
books = books.order_by(
    sort,
)
```

---

## Zadanie 4 — ostatnie książki na stronie głównej

Widok:

```python
def home(request):
    latest_books = Book.objects.order_by(
        "-id",
    )[:3]

    context = {
        "books_count": Book.objects.count(),
        "authors_count": Author.objects.count(),
        "latest_books": latest_books,
    }

    return render(
        request,
        "biblioteka/home.html",
        context,
    )
```

W:

```text
home.html
```

możemy dodać:

```django
<section>
    <h2>Ostatnio dodane książki</h2>

    <div class="book-list">

        {% for book in latest_books %}

            <article class="book-card">

                <h3>
                    {{ book.title }}
                </h3>

                <p>
                    {{ book.author }}
                </p>

                <a
                    class="button-link"
                    href="{% url 'book_detail' book.id %}"
                >
                    Szczegóły
                </a>

            </article>

        {% empty %}

            <p>
                Brak książek.
            </p>

        {% endfor %}

    </div>
</section>
```

---

## Zadanie 5 — linki między obiektami

Na stronie książki:

```django
<a href="{% url 'author_detail' book.author.id %}">
    {{ book.author }}
</a>
```

Na stronie autora:

```django
{% for book in author.books.all %}

    <a href="{% url 'book_detail' book.id %}">
        {{ book.title }}
    </a>

{% endfor %}
```

Możemy dzięki temu przejść:

```text
lista książek
   |
   v
szczegóły książki
   |
   v
autor
   |
   v
inne książki autora
```

---

# 4. Punkt wyjścia

Mamy model:

```python
class Book(models.Model):
    title = models.CharField(
        max_length=200,
    )

    author = models.ForeignKey(
        Author,
        on_delete=models.CASCADE,
        related_name="books",
    )

    year = models.PositiveIntegerField()

    category = models.CharField(
        max_length=100,
        blank=True,
    )

    available = models.BooleanField(
        default=True,
    )

    description = models.TextField(
        blank=True,
    )

    def __str__(self):
        return self.title
```

Chcemy przygotować formularz pozwalający utworzyć nowy obiekt:

```text
Book
```

bez korzystania z:

```text
/admin/
```

---

# 5. Dlaczego nie wystarczy zwykły formularz HTML?

Na `lab04` przygotowaliśmy:

```html
<form method="post">

    <input
        type="text"
        name="title"
    >

    ...
</form>
```

To jest poprawny interfejs HTML.

Backend musi jednak jeszcze:

```text
odebrać dane
sprawdzić dane
obsłużyć błędy
utworzyć obiekt
zapisać obiekt do bazy
```

Można to napisać ręcznie.

Django posiada jednak mechanizm, który znacząco to upraszcza:

```text
ModelForm
```

---

# 6. `forms.py`

W aplikacji:

```text
biblioteka/
```

utwórz nowy plik:

```text
forms.py
```

Struktura:

```text
biblioteka/
│
├── forms.py
├── models.py
├── views.py
├── urls.py
└── ...
```

---

# 7. Pierwszy `ModelForm`

Do:

```text
biblioteka/forms.py
```

wklej:

```python
from django import forms

from .models import Book


class BookForm(forms.ModelForm):

    class Meta:
        model = Book

        fields = [
            "title",
            "author",
            "year",
            "category",
            "available",
            "description",
        ]
```

To jest formularz powiązany z modelem:

```text
Book
```

---

# 8. `ModelForm`

Mamy:

```python
class BookForm(forms.ModelForm):
```

Dzięki temu Django może wykorzystać informacje zapisane wcześniej w modelu.

Przykład:

```python
title = models.CharField(
    max_length=200,
)
```

pozwala Django przygotować odpowiednie pole tekstowe.

Relacja:

```python
author = models.ForeignKey(...)
```

może zostać przedstawiona jako lista dostępnych autorów.

`BooleanField` może zostać przedstawione jako checkbox.

---

# 9. `class Meta`

W formularzu mamy:

```python
class Meta:
```

Tutaj określamy konfigurację formularza.

Najważniejsze elementy:

```python
model = Book
```

czyli:

> formularz jest związany z modelem `Book`.

oraz:

```python
fields = [
    ...
]
```

czyli:

> te pola modelu mają pojawić się w formularzu.

---

# 10. Dlaczego jawnie podajemy `fields`?

Można spotkać:

```python
fields = "__all__"
```

co oznacza:

> użyj wszystkich pól modelu.

Na tych zajęciach wolimy jawnie zapisać:

```python
fields = [
    "title",
    "author",
    "year",
    "category",
    "available",
    "description",
]
```

Dzięki temu dokładnie widzimy:

```text
jakie dane może wprowadzać użytkownik
```

---

# 11. Routing formularza

Chcemy przygotować adres:

```text
/books/add/
```

W:

```text
biblioteka/urls.py
```

dodaj:

```python
path(
    "books/add/",
    views.book_add,
    name="book_add",
),
```

Ważna jest kolejność.

Najlepiej umieścić go przed:

```python
path(
    "books/<int:book_id>/",
    ...
)
```

Pełny fragment:

```python
urlpatterns = [
    path(
        "",
        views.home,
        name="home",
    ),

    path(
        "books/",
        views.book_list,
        name="book_list",
    ),

    path(
        "books/add/",
        views.book_add,
        name="book_add",
    ),

    path(
        "books/<int:book_id>/",
        views.book_detail,
        name="book_detail",
    ),

    ...
]
```

---

# 12. Pierwszy widok `book_add`

W:

```text
biblioteka/views.py
```

dodaj import:

```python
from .forms import BookForm
```

Następnie utwórz:

```python
def book_add(request):
    form = BookForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )
```

Na razie widok tylko tworzy pusty formularz i przekazuje go do szablonu.

---

# 13. Szablon formularza

Utwórz:

```text
biblioteka/templates/biblioteka/book_form.html
```

Wklej:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Dodaj książkę — Biblioteka
{% endblock %}


{% block content %}

    <section>

        <h2>Dodaj książkę</h2>

        <form method="post">

            {{ form.as_p }}

            <button type="submit">
                Zapisz
            </button>

        </form>

    </section>

{% endblock %}
```

---

# 14. `{{ form.as_p }}`

Zapis:

```django
{{ form.as_p }}
```

oznacza:

> wygeneruj pola formularza i umieść każde z nich w elemencie `<p>`.

Django automatycznie przygotuje m.in.:

```text
label
input
select
textarea
checkbox
```

Na tym etapie nie musimy ręcznie pisać każdego pola.

---

# 15. Pierwsze uruchomienie

Uruchom:

```bash
python manage.py runserver
```

Otwórz:

```text
http://127.0.0.1:8000/books/add/
```

Powinien pojawić się formularz zawierający pola modelu `Book`.

Nie klikaj jeszcze `Zapisz`.

Brakuje nam ważnego elementu.

---

# 16. CSRF

Dla formularza:

```html
<form method="post">
```

Django wymaga ochrony:

```text
CSRF
```

CSRF oznacza:

> Cross-Site Request Forgery

Nie będziemy jeszcze szczegółowo analizowali całego ataku. Na tą chwilę powinniśmy wiedzieć, że ta flaga będzie nas chronić przed wstrzyknięciem formularza z innego żródła niż nasza strona.

Na tym etapie zapamiętujemy:

> formularz POST w szablonie Django powinien zawierać `{% csrf_token %}`.

Zmień:

```django
<form method="post">

    {{ form.as_p }}

    <button type="submit">
        Zapisz
    </button>

</form>
```

na:

```django
<form method="post">

    {% csrf_token %}

    {{ form.as_p }}

    <button type="submit">
        Zapisz
    </button>

</form>
```

---

# 17. Formularz nadal nie zapisuje danych

Jeżeli teraz klikniemy:

```text
Zapisz
```

formularz wysyła:

```text
POST
```

ale widok nadal zawsze wykonuje:

```python
form = BookForm()
```

czyli tworzy pusty formularz.

Musimy rozróżnić:

```text
GET
```

i:

```text
POST
```

---

# 18. GET i POST w jednym widoku

Dla:

```text
GET /books/add/
```

chcemy:

```text
wyświetlić pusty formularz
```

Dla:

```text
POST /books/add/
```

chcemy:

```text
odebrać dane
sprawdzić dane
zapisać książkę
```

Schemat:

```text
GET
 |
 v
pusty formularz


POST
 |
 v
formularz z danymi
 |
 v
walidacja
 |
 +--- błędy ---> pokaż formularz
 |
 +--- poprawne ---> zapisz
```

---

# 19. `request.method`

Widok możemy zmienić na:

```python
def book_add(request):

    if request.method == "POST":
        form = BookForm(
            request.POST,
        )

    else:
        form = BookForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )
```

Teraz:

```text
GET
```

tworzy pusty formularz.

Natomiast:

```text
POST
```

tworzy formularz wypełniony danymi użytkownika.

---

# 20. `request.POST`

`request.POST` zawiera dane wysłane formularzem metodą:

```text
POST
```

Przykładowo może zawierać:

```text
title=Solaris
author=1
year=1961
category=Science fiction
available=on
description=...
```

Nie musimy ręcznie odczytywać każdego pola.

Przekazujemy cały:

```python
request.POST
```

do:

```python
BookForm
```

---

# 21. `form.is_valid()`

Django musi sprawdzić, czy dane formularza są poprawne.

Dodaj:

```python
if form.is_valid():
```

Widok:

```python
def book_add(request):

    if request.method == "POST":
        form = BookForm(
            request.POST,
        )

        if form.is_valid():
            form.save()

    else:
        form = BookForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )
```

---

# 22. Co sprawdza `is_valid()`?

Django wykorzystuje informacje z formularza i modelu.

Przykładowo:

```text
czy wymagane pole ma wartość?
czy rok jest liczbą?
czy wybrany autor istnieje?
czy tekst mieści się w określonych ograniczeniach?
```

Jeżeli dane są poprawne:

```python
form.is_valid()
```

zwraca:

```text
True
```

Jeżeli nie:

```text
False
```

---

# 23. `form.save()`

Dla poprawnego `ModelForm` możemy wykonać:

```python
form.save()
```

Django:

```text
tworzy obiekt Book
        |
        v
uzupełnia pola
        |
        v
zapisuje obiekt do bazy
```

Nie musimy pisać:

```python
Book.objects.create(...)
```

ręcznie.

---

# 24. Problem po zapisie

Po:

```python
form.save()
```

widok nadal dochodzi do:

```python
return render(...)
```

Czyli użytkownik po zapisie ponownie widzi formularz.

Co gorsza, odświeżenie strony może spowodować ponowne wysłanie tych samych danych.

Dlatego po poprawnym zapisie wykonujemy:

```text
redirect
```

---

# 25. `redirect()`

Zmień import:

```python
from django.shortcuts import get_object_or_404, redirect, render
```

Następnie:

```python
if form.is_valid():
    form.save()

    return redirect(
        "book_list",
    )
```

Pełny widok:

```python
def book_add(request):

    if request.method == "POST":
        form = BookForm(
            request.POST,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "book_list",
            )

    else:
        form = BookForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )
```

---

# 26. Pełny przepływ dodawania książki

Mamy:

```text
GET /books/add/
      |
      v
pusty BookForm
      |
      v
book_form.html
```

Użytkownik wypełnia formularz.

Następnie:

```text
POST /books/add/
      |
      v
BookForm(request.POST)
      |
      v
is_valid()
      |
      +---- False
      |       |
      |       v
      |   pokaż formularz
      |   z błędami
      |
      +---- True
              |
              v
          form.save()
              |
              v
           SQLite
              |
              v
          redirect
              |
              v
           /books/
```

To jeden z najważniejszych schematów całego kursu.

---

# 27. Dodajemy link „Dodaj książkę”

W:

```text
book_list.html
```

dodaj:

```django
<a
    class="button-link"
    href="{% url 'book_add' %}"
    style="width: 100%; box-sizing: border-box; text-align: center; margin-bottom: 1rem;"
>
    Dodaj książkę
</a>
```

Możemy umieścić go np. pod nagłówkiem:

```django
<h2>Lista książek</h2>

<p>
    <a
        class="button-link"
        href="{% url 'book_add' %}"
        style="width: 100%; box-sizing: border-box; text-align: center; margin-bottom: 1rem;"
    >
        Dodaj książkę
    </a>
</p>
```

---

# 28. Testujemy dodawanie

Otwórz:

```text
/books/add/
```

Dodaj przykładową książkę:

```text
Tytuł:
Cyberiada

Autor:
Stanisław Lem

Rok:
1965

Kategoria:
Science fiction

Dostępna:
Tak

Opis:
Zbiór opowiadań science fiction o przygodach dwóch konstruktorów, Trurla i Klapaucjusza, łączący fantastykę naukową, humor, satyrę oraz refleksje filozoficzne.
```

Kliknij:

```text
Zapisz
```

Powinniśmy zostać przekierowani do:

```text
/books/
```

Nowa książka powinna pojawić się na liście.

Sprawdź również:

```text
/admin/
```

Ta sama książka powinna być widoczna w panelu administratora.

---

# 29. Walidacja w praktyce

Spróbuj wysłać formularz bez tytułu.

Pole modelu:

```python
title = models.CharField(...)
```

jest wymagane.

Django nie powinno zapisać obiektu.

Przy polu pojawi się komunikat błędu.

Dzięki temu przy:

```python
form.is_valid()
```

niepoprawne dane:

```text
nie trafiają do bazy
```

---

# 30. Błędy formularza

`{{ form.as_p }}` automatycznie wyświetla błędy poszczególnych pól.

Możemy jednak dodatkowo wyświetlić błędy niezwiązane z konkretnym polem:

```django
{{ form.non_field_errors }}
```

Przykład:

```django
<form method="post">

    {% csrf_token %}

    {{ form.non_field_errors }}

    {{ form.as_p }}

    <button type="submit">
        Zapisz
    </button>

</form>
```

---

# 31. Etykiety pól

Domyślne etykiety Django wynikają z nazw pól.

Możemy je zmienić w:

```text
forms.py
```

Dodaj:

```python
labels = {
    "title": "Tytuł",
    "author": "Autor",
    "year": "Rok wydania",
    "category": "Kategoria",
    "available": "Dostępna",
    "description": "Opis",
}
```

Pełny formularz:

```python
from django import forms

from .models import Book


class BookForm(forms.ModelForm):

    class Meta:
        model = Book

        fields = [
            "title",
            "author",
            "year",
            "category",
            "available",
            "description",
        ]

        labels = {
            "title": "Tytuł",
            "author": "Autor",
            "year": "Rok wydania",
            "category": "Kategoria",
            "available": "Dostępna",
            "description": "Opis",
        }
```

---

# 32. `widgets`

Możemy także wpływać na generowany HTML.

Przykład:

```python
widgets = {
    "description": forms.Textarea(
        attrs={
            "rows": 5,
        }
    ),
}
```

Pełny fragment:

```python
class Meta:
    model = Book

    fields = [
        "title",
        "author",
        "year",
        "category",
        "available",
        "description",
    ]

    labels = {
        "title": "Tytuł",
        "author": "Autor",
        "year": "Rok wydania",
        "category": "Kategoria",
        "available": "Dostępna",
        "description": "Opis",
    }

    widgets = {
        "description": forms.Textarea(
            attrs={
                "rows": 5,
            }
        ),
    }
```

---

# 33. Dodajemy klasy CSS do pól

Możemy przekazać atrybut:

```text
class
```

do widgetu.

Przykład:

```python
widgets = {
    "title": forms.TextInput(
        attrs={
            "class": "form-control",
        }
    ),

    "year": forms.NumberInput(
        attrs={
            "class": "form-control",
        }
    ),

    "category": forms.TextInput(
        attrs={
            "class": "form-control",
        }
    ),

    "description": forms.Textarea(
        attrs={
            "class": "form-control",
            "rows": 5,
        }
    ),
}
```

Nie jest to obowiązkowe.

Nasz wcześniejszy CSS już styluje:

```text
input
select
textarea
```

więc formularz powinien wyglądać przyzwoicie również bez dodatkowych klas.

---

# 34. `forms.py` po zmianach

Przykładowa wersja:

```python
from django import forms

from .models import Book


class BookForm(forms.ModelForm):

    class Meta:
        model = Book

        fields = [
            "title",
            "author",
            "year",
            "category",
            "available",
            "description",
        ]

        labels = {
            "title": "Tytuł",
            "author": "Autor",
            "year": "Rok wydania",
            "category": "Kategoria",
            "available": "Dostępna",
            "description": "Opis",
        }

        widgets = {
            "description": forms.Textarea(
                attrs={
                    "rows": 5,
                }
            ),
        }
```

---

# 35. Lepszy `book_form.html`

Możemy wykorzystać:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Dodaj książkę — Biblioteka
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Dodaj książkę</h2>

        <form method="post">

            {% csrf_token %}

            {{ form.non_field_errors }}

            {{ form.as_p }}

            <button type="submit">
                Zapisz
            </button>

            <a
                class="button-link"
                href="{% url 'book_list' %}"
            >
                Anuluj
            </a>

        </form>

    </section>

{% endblock %}
```

---

# 36. Ręczne renderowanie pól

`{{ form.as_p }}` jest wygodne.

Czasem jednak chcemy mieć pełną kontrolę nad HTML.

Możemy zamiast:

```django
{{ form.as_p }}
```

napisać:

```django
<div>
    {{ form.title.label_tag }}
    {{ form.title }}
    {{ form.title.errors }}
</div>

<div>
    {{ form.author.label_tag }}
    {{ form.author }}
    {{ form.author.errors }}
</div>
```

Dla wszystkich pól byłoby to jednak dość długie.

Na tym etapie zostajemy głównie przy:

```django
{{ form.as_p }}
```

Ważniejsze jest zrozumienie działania formularza niż ręczne stylowanie każdego pola.

---

# 37. Formularz a model

Zwróć uwagę, że nie powtarzamy całej definicji danych.

Model:

```python
class Book(models.Model):
```

opisuje:

```text
jak dane są przechowywane
```

Formularz:

```python
class BookForm(forms.ModelForm):
```

opisuje:

```text
jak użytkownik może je wprowadzić
```

Widok:

```python
def book_add(request):
```

opisuje:

```text
co zrobić z żądaniem
```

Szablon:

```text
book_form.html
```

opisuje:

```text
jak formularz pokazać użytkownikowi
```

---

# 38. Rozdzielenie odpowiedzialności

Mamy więc:

```text
models.py
= struktura danych

forms.py
= formularz i walidacja

views.py
= obsługa żądania

urls.py
= adres

template
= prezentacja

database
= zapis danych
```

To bardzo ważna struktura aplikacji Django.

---

# 39. Dodajemy formularz autora

Przyda nam się możliwość utworzenia autora bez korzystania z panelu administratora.

W:

```text
forms.py
```

zmień import:

```python
from .models import Author, Book
```

Dodaj:

```python
class AuthorForm(forms.ModelForm):

    class Meta:
        model = Author

        fields = [
            "first_name",
            "last_name",
        ]

        labels = {
            "first_name": "Imię",
            "last_name": "Nazwisko",
        }
```

---

# 40. Routing dodawania autora

W:

```text
urls.py
```

dodaj:

```python
path(
    "authors/add/",
    views.author_add,
    name="author_add",
),
```

Ponownie umieść tę ścieżkę przed:

```text
authors/<int:author_id>/
```

---

# 41. Widok `author_add`

Import formularza:

```python
from .forms import AuthorForm, BookForm
```

Widok:

```python
def author_add(request):

    if request.method == "POST":
        form = AuthorForm(
            request.POST,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "author_list",
            )

    else:
        form = AuthorForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "biblioteka/author_form.html",
        context,
    )
```

---

# 42. `author_form.html`

Utwórz:

```text
biblioteka/templates/biblioteka/author_form.html
```

Wklej:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Dodaj autora — Biblioteka
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Dodaj autora</h2>

        <form method="post">

            {% csrf_token %}

            {{ form.as_p }}

            <button type="submit">
                Zapisz
            </button>

            <a
                class="button-link"
                href="{% url 'author_list' %}"
            >
                Anuluj
            </a>

        </form>

    </section>

{% endblock %}
```

---

# 43. Link na liście autorów

W:

```text
author_list.html
```

dodaj:

```django
<a
    class="button-link"
    href="{% url 'author_add' %}"
    style="width: 100%; box-sizing: border-box; text-align: center; margin-bottom: 1rem;"
>
    Dodaj autora
</a>
```

Teraz zarówno książki, jak i autorów możemy dodawać bez korzystania z admina.

---

# 44. Panel administratora nadal jest potrzebny?

Tak.

Panel:

```text
/admin/
```

jest bardzo wygodny podczas tworzenia i testowania aplikacji.

Nie oznacza to jednak, że zwykły użytkownik powinien pracować bezpośrednio w panelu administratora.

Nasza aplikacja zaczyna posiadać własny interfejs:

```text
/books/add/
/authors/add/
```

---

# 45. Sprawdzamy aplikację

Uruchom:

```bash
python manage.py check
```

oraz:

```bash
python manage.py runserver
```

Sprawdź:

```text
/books/
```

```text
/books/add/
```

```text
/authors/
```

```text
/authors/add/
```

Dodaj:

1. nowego autora,
2. nową książkę tego autora.

Sprawdź, czy dane:

- pojawiają się na listach,
- są widoczne w szczegółach,
- są widoczne w `/admin/`.

---

# 46. Aktualna struktura projektu

Najważniejsze nowe elementy:

```text
biblioteka/
│
├── forms.py
│
├── models.py
├── urls.py
├── views.py
│
└── templates/
    └── biblioteka/
        ├── book_form.html
        ├── author_form.html
        └── ...
```

Mamy już pełny przepływ:

```text
formularz
   |
   v
POST
   |
   v
Form
   |
   v
walidacja
   |
   v
Model
   |
   v
SQLite
```

---

# 47. Zapisujemy zmiany w Git

Sprawdź:

```bash
git status
```

Dodaj:

```bash
git add .
```

Commit:

```bash
git commit -m "Dodanie formularzy Django do tworzenia danych"
```

Wyślij:

```bash
git push
```

---

# 48. Zadania do samodzielnego przećwiczenia

Zadania są **nieobowiązkowe**.

Przykładowe rozwiązania zostaną pokazane na początku następnego laboratorium.

---

## Zadanie 1 — własna walidacja roku

W `BookForm` przygotuj metodę:

```python
clean_year
```

która sprawdzi, czy rok wydania nie jest większy niż np.:

```text
2100
```

Przykładowy schemat:

```python
def clean_year(self):
    year = self.cleaned_data["year"]

    if year > 2100:
        raise forms.ValidationError(
            "Rok wydania nie może być większy niż 2100."
        )

    return year
```

Sprawdź formularz z wartością:

```text
2500
```

---

## Zadanie 2 — minimalna długość tytułu

Dodaj walidację:

```text
tytuł musi mieć przynajmniej 2 znaki
```

Możesz przygotować:

```python
clean_title
```

i wykorzystać:

```python
len(title)
```

---

## Zadanie 3 — komunikat po anulowaniu

Na stronie:

```text
book_form.html
```

dodaj czytelniejszą sekcję zawierającą:

```text
Zapisz
Anuluj
```

Ułóż przyciski za pomocą istniejącego CSS albo Flexbox.

---

## Zadanie 4 — formularz kategorii

Jeżeli wykonałeś dodatkowy model:

```text
Category
```

przygotuj:

```text
CategoryForm
/category/add/
category_add()
category_form.html
```

Jeżeli nie masz modelu `Category`, przygotuj analogiczny formularz dla dowolnego prostego modelu ze swojego projektu ćwiczeniowego.

---

## Zadanie 5 — własny formularz projektu

Dla własnego projektu zaliczeniowego zapisz:

```text
nazwa modelu
pola modelu
pola widoczne w ModelForm
adres formularza
nazwa widoku
```

Przykład:

```text
Model:
Task

Pola:
title
deadline
priority
description

ModelForm:
title
deadline
priority
description

URL:
/tasks/add/

Widok:
task_add
```

Nie trzeba jeszcze implementować osobnego projektu.

---

# 49. Co dalej?

Potrafimy już:

```text
wyświetlać dane
wyświetlać szczegóły
wyszukiwać
filtrować
dodawać dane
```

Brakuje nam dwóch podstawowych operacji:

```text
edycja
usuwanie
```

Na następnym laboratorium przygotujemy pełny:

```text
CRUD
```

czyli:

```text
Create
Read
Update
Delete
```

Dla książki otrzymamy:

```text
/books/          -> lista
/books/add/      -> dodawanie
/books/1/        -> szczegóły
/books/1/edit/   -> edycja
/books/1/delete/ -> usuwanie
```

Wykorzystamy ten sam:

```text
BookForm
```

zarówno podczas tworzenia, jak i edycji danych.
