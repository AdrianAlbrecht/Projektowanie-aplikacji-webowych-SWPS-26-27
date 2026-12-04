# Projektowanie aplikacji webowych — semestr 2026Z

## Lab 12 — CRUD w Django: tworzenie, odczyt, edycja i usuwanie

---

## 1. Cel zajęć

Na poprzednich zajęciach utworzyliśmy formularze Django pozwalające dodawać:

```text
książki
autorów
```

Dzisiaj domkniemy pełny:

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

Po zakończeniu laboratorium powinniśmy:

- rozumieć, czym jest CRUD,
- potrafić utworzyć widok edycji obiektu,
- korzystać z `instance=...` w `ModelForm`,
- wykorzystać ten sam formularz do dodawania i edycji,
- przygotować widok usuwania,
- przygotować stronę potwierdzenia usunięcia,
- stosować `POST` do operacji usuwania,
- rozumieć, dlaczego nie usuwamy danych przez zwykły link `GET`,
- dodać przyciski edycji i usuwania do strony szczegółów,
- posiadać kompletny CRUD dla modelu `Book`.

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

Na końcu `lab11` znajdowało się pięć nieobowiązkowych zadań.

Poniżej znajduje się przykładowe rozwiązanie każdego z nich.

---

## Zadanie 1 — własna walidacja roku

W:

```text
biblioteka/forms.py
```

możemy dodać metodę:

```python
def clean_year(self):
    year = self.cleaned_data["year"]

    if year > 2100:
        raise forms.ValidationError(
            "Rok wydania nie może być większy niż 2100."
        )

    return year
```

Pełny formularz:

```python
from django import forms

from .models import Author, Book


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

    def clean_year(self):
        year = self.cleaned_data["year"]

        if year > 2100:
            raise forms.ValidationError(
                "Rok wydania nie może być większy niż 2100."
            )

        return year
```

Próba wpisania:

```text
2500
```

powinna zakończyć się błędem walidacji.

---

## Zadanie 2 — minimalna długość tytułu

Do `BookForm` dodajemy:

```python
def clean_title(self):
    title = self.cleaned_data["title"]

    if len(title.strip()) < 2:
        raise forms.ValidationError(
            "Tytuł musi mieć przynajmniej 2 znaki."
        )

    return title
```

Pełny fragment:

```python
def clean_title(self):
    title = self.cleaned_data["title"]

    if len(title.strip()) < 2:
        raise forms.ValidationError(
            "Tytuł musi mieć przynajmniej 2 znaki."
        )

    return title
```

`strip()` usuwa białe znaki z początku i końca tekstu.

Dzięki temu:

```text
"  A  "
```

nie przejdzie walidacji jako dłuższy tytuł.

---

## Zadanie 3 — przyciski formularza

Przykładowy HTML:

```django
<div class="form-actions">

    <button type="submit">
        Zapisz
    </button>

    <a
        class="button-link"
        href="{% url 'book_list' %}"
    >
        Anuluj
    </a>

</div>
```

CSS:

```css
.form-actions {
    display: flex;
    gap: 10px;

    align-items: center;
}
```

Możemy dzięki temu ustawić:

```text
[ Zapisz ] [ Anuluj ]
```

w jednym wierszu.

---

## Zadanie 4 — formularz kategorii

Jeżeli posiadamy model:

```python
class Category(models.Model):
    name = models.CharField(
        max_length=100,
    )

    def __str__(self):
        return self.name
```

formularz może wyglądać:

```python
class CategoryForm(forms.ModelForm):

    class Meta:
        model = Category

        fields = [
            "name",
        ]

        labels = {
            "name": "Nazwa kategorii",
        }
```

Routing:

```python
path(
    "categories/add/",
    views.category_add,
    name="category_add",
),
```

Widok:

```python
def category_add(request):

    if request.method == "POST":
        form = CategoryForm(
            request.POST,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "home",
            )

    else:
        form = CategoryForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "biblioteka/category_form.html",
        context,
    )
```

Szablon:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Dodaj kategorię
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Dodaj kategorię</h2>

        <form method="post">

            {% csrf_token %}

            {{ form.as_p }}

            <button type="submit">
                Zapisz
            </button>

        </form>

    </section>

{% endblock %}
```

---

## Zadanie 5 — własny formularz projektu

Przykład dla planera nauki:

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

Możliwy `ModelForm`:

```python
class TaskForm(forms.ModelForm):

    class Meta:
        model = Task

        fields = [
            "title",
            "deadline",
            "priority",
            "description",
        ]
```

Celem tego zadania było przeniesienie schematu:

```text
model
   |
   v
ModelForm
   |
   v
view
   |
   v
template
```

na własny projekt zaliczeniowy.

---

# 4. Czym jest CRUD?

CRUD to skrót od:

```text
Create
Read
Update
Delete
```

Czyli cztery podstawowe operacje wykonywane na danych.

Dla książek:

```text
Create
= dodanie książki

Read
= lista i szczegóły książki

Update
= edycja książki

Delete
= usunięcie książki
```

Po dzisiejszych zajęciach wszystkie te operacje będą dostępne w naszej aplikacji.

---

# 5. Co już mamy?

## Create

```text
/books/add/
```

Widok:

```python
book_add
```

---

## Read — lista

```text
/books/
```

Widok:

```python
book_list
```

---

## Read — szczegóły

```text
/books/1/
```

Widok:

```python
book_detail
```

Brakuje:

```text
Update
Delete
```

---

# 6. Plan adresów

Po dzisiejszych zajęciach chcemy mieć:

```text
/books/
```

lista książek

```text
/books/add/
```

dodawanie

```text
/books/1/
```

szczegóły

```text
/books/1/edit/
```

edycja

```text
/books/1/delete/
```

usuwanie

---

# 7. Routing edycji

W:

```text
biblioteka/urls.py
```

dodaj:

```python
path(
    "books/<int:book_id>/edit/",
    views.book_edit,
    name="book_edit",
),
```

Przykładowy fragment:

```python
path(
    "books/<int:book_id>/",
    views.book_detail,
    name="book_detail",
),

path(
    "books/<int:book_id>/edit/",
    views.book_edit,
    name="book_edit",
),
```

---

# 8. Widok edycji — pobieramy książkę

W:

```text
biblioteka/views.py
```

dodaj:

```python
def book_edit(request, book_id):
    book = get_object_or_404(
        Book,
        id=book_id,
    )
```

Na tym etapie mamy już konkretną książkę, którą chcemy zmodyfikować.

---

# 9. Formularz z istniejącymi danymi

Przy dodawaniu książki używaliśmy:

```python
form = BookForm()
```

Przy edycji musimy powiedzieć formularzowi:

> pracujesz na istniejącym obiekcie.

Robimy to przez:

```python
instance=book
```

Czyli:

```python
form = BookForm(
    instance=book,
)
```

---

# 10. GET dla edycji

Dla:

```text
GET /books/1/edit/
```

chcemy:

```text
formularz wypełniony aktualnymi danymi książki
```

Widok:

```python
def book_edit(request, book_id):
    book = get_object_or_404(
        Book,
        id=book_id,
    )

    form = BookForm(
        instance=book,
    )

    context = {
        "form": form,
        "book": book,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )
```

Jeżeli otworzymy stronę, formularz powinien zawierać aktualne wartości książki.

---

# 11. POST dla edycji

Dla:

```text
POST /books/1/edit/
```

chcemy:

```text
zaktualizować istniejącą książkę
```

Nie chcemy tworzyć nowej.

Dlatego używamy:

```python
BookForm(
    request.POST,
    instance=book,
)
```

---

# 12. Pełny `book_edit`

```python
def book_edit(request, book_id):
    book = get_object_or_404(
        Book,
        id=book_id,
    )

    if request.method == "POST":
        form = BookForm(
            request.POST,
            instance=book,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "book_detail",
                book_id=book.id,
            )

    else:
        form = BookForm(
            instance=book,
        )

    context = {
        "form": form,
        "book": book,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )
```

---

# 13. Co daje `instance=book`?

Bez:

```python
instance=book
```

formularz traktowałby dane jako:

```text
nowy obiekt
```

Z:

```python
instance=book
```

Django wie:

> zmieniamy istniejący rekord.

Czyli:

```text
BookForm(request.POST)
```

może prowadzić do:

```text
INSERT
```

Natomiast:

```text
BookForm(request.POST, instance=book)
```

prowadzi do:

```text
UPDATE
```

Nie musimy pisać SQL.

---

# 14. Jeden formularz dla dodawania i edycji

Możemy wykorzystać ten sam:

```text
book_form.html
```

dla:

```text
book_add
book_edit
```

To bardzo wygodne.

Musimy tylko zmienić tytuł strony zależnie od sytuacji.

---

# 15. Zmieniamy `book_form.html`

Zastąp:

```django
<h2>Dodaj książkę</h2>
```

na:

```django
<h2>
    {% if book %}
        Edytuj książkę
    {% else %}
        Dodaj książkę
    {% endif %}
</h2>
```

Podobnie blok tytułu:

```django
{% block title %}

    {% if book %}
        Edytuj {{ book.title }}
    {% else %}
        Dodaj książkę
    {% endif %}

    — Biblioteka

{% endblock %}
```

---

# 16. Pełny `book_form.html`

Przykład:

```django
{% extends "biblioteka/base.html" %}


{% block title %}

    {% if book %}
        Edytuj {{ book.title }}
    {% else %}
        Dodaj książkę
    {% endif %}

    — Biblioteka

{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>
            {% if book %}
                Edytuj książkę
            {% else %}
                Dodaj książkę
            {% endif %}
        </h2>

        <form method="post">

            {% csrf_token %}

            {{ form.non_field_errors }}

            {{ form.as_p }}

            <div class="form-actions">

                <button type="submit">
                    Zapisz
                </button>

                {% if book %}

                    <a
                        class="button-link"
                        href="{% url 'book_detail' book.id %}"
                    >
                        Anuluj
                    </a>

                {% else %}

                    <a
                        class="button-link"
                        href="{% url 'book_list' %}"
                    >
                        Anuluj
                    </a>

                {% endif %}

            </div>

        </form>

    </section>

{% endblock %}
```

---

# 17. Mała zmiana w `book_add`

Aby szablon wiedział, że nie edytujemy istniejącej książki, wystarczy pozostawić:

```python
context = {
    "form": form,
}
```

Nie przekazujemy:

```text
book
```

Dlatego:

```django
{% if book %}
```

będzie fałszywe.

---

# 18. Link „Edytuj”

W:

```text
book_detail.html
```

dodaj:

```django
<a
    class="button-link"
    href="{% url 'book_edit' book.id %}"
>
    Edytuj
</a>
```

Przykład:

```django
<div class="form-actions">

    <a
        class="button-link"
        href="{% url 'book_edit' book.id %}"
    >
        Edytuj
    </a>

    <a
        class="button-link"
        href="{% url 'book_list' %}"
    >
        Powrót
    </a>

</div>
```

---

# 19. Testujemy edycję

Otwórz:

```text
/books/
```

Przejdź do szczegółów wybranej książki.

Kliknij:

```text
Edytuj
```

Zmień np.:

```text
kategorię
opis
dostępność
```

Kliknij:

```text
Zapisz
```

Powinniśmy wrócić do strony szczegółów książki.

Zmiany powinny być widoczne również w:

```text
/admin/
```

---

# 20. Delete — usuwanie danych

Ostatnim elementem CRUD jest:

```text
Delete
```

Chcemy utworzyć:

```text
/books/1/delete/
```

Nie będziemy usuwać rekordu natychmiast po kliknięciu zwykłego linku.

Najpierw użytkownik zobaczy stronę potwierdzenia.

---

# 21. Routing usuwania

W:

```text
urls.py
```

dodaj:

```python
path(
    "books/<int:book_id>/delete/",
    views.book_delete,
    name="book_delete",
),
```

---

# 22. Dlaczego nie usuwamy przez GET?

Byłoby technicznie możliwe stworzenie widoku, który po wejściu na:

```text
/books/1/delete/
```

od razu usuwa książkę.

To jednak zły pomysł.

Żądanie:

```text
GET
```

powinno służyć głównie do:

```text
pobierania danych
wyświetlania stron
```

Operacja:

```text
usuń rekord
```

zmienia stan aplikacji.

Dlatego rzeczywiste usunięcie wykonamy dopiero przez:

```text
POST
```

---

# 23. Widok `book_delete`

Dodaj:

```python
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

---

# 24. Przepływ usuwania

Dla:

```text
GET /books/1/delete/
```

widok:

```text
nie usuwa książki
```

tylko pokazuje stronę:

```text
Czy na pewno chcesz usunąć?
```

Dopiero:

```text
POST /books/1/delete/
```

wykonuje:

```python
book.delete()
```

---

# 25. Szablon potwierdzenia

Utwórz:

```text
biblioteka/templates/biblioteka/book_confirm_delete.html
```

Wklej:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Usuń książkę — Biblioteka
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Usuń książkę</h2>

        <p>
            Czy na pewno chcesz usunąć:
        </p>

        <p>
            <strong>
                {{ book.title }}
            </strong>
        </p>

        <form method="post">

            {% csrf_token %}

            <div class="form-actions">

                <button type="submit">
                    Tak, usuń
                </button>

                <a
                    class="button-link"
                    href="{% url 'book_detail' book.id %}"
                >
                    Anuluj
                </a>

            </div>

        </form>

    </section>

{% endblock %}
```

---

# 26. Link „Usuń”

W:

```text
book_detail.html
```

dodaj:

```django
<a
    class="button-link danger-link"
    href="{% url 'book_delete' book.id %}"
>
    Usuń
</a>
```

---

# 27. Styl niebezpiecznej akcji

Do:

```text
styles.css
```

dodaj:

```css
.danger-link {
    background-color: #9f2f2f;
}

.danger-link:hover {
    background-color: #7d2020;
}
```

Możemy również ostylować przycisk potwierdzenia.

Najprościej nadać mu klasę:

```html
<button
    class="danger-button"
    type="submit"
>
    Tak, usuń
</button>
```

CSS:

```css
.danger-button {
    background-color: #9f2f2f;
}

.danger-button:hover {
    background-color: #7d2020;
}
```

---

# 28. Poprawiony formularz usuwania

Fragment:

```django
<form method="post">

    {% csrf_token %}

    <div class="form-actions">

        <button
            class="danger-button"
            type="submit"
        >
            Tak, usuń
        </button>

        <a
            class="button-link"
            href="{% url 'book_detail' book.id %}"
        >
            Anuluj
        </a>

    </div>

</form>
```

---

# 29. Testujemy usuwanie

Dodaj testową książkę.

Przejdź do jej szczegółów.

Kliknij:

```text
Usuń
```

Powinna pojawić się strona potwierdzenia.

Kliknij:

```text
Anuluj
```

Książka powinna nadal istnieć.

Ponownie wejdź na stronę usuwania.

Kliknij:

```text
Tak, usuń
```

Po usunięciu powinien nastąpić:

```text
redirect
```

do:

```text
/books/
```

Książka powinna zniknąć z listy i z bazy.

---

# 30. Co robi `.delete()`?

Mamy:

```python
book.delete()
```

Django usuwa rekord z bazy.

W naszym modelu:

```python
Book
```

jest powiązany z:

```python
Author
```

przez:

```python
ForeignKey
```

Usunięcie książki:

```text
nie usuwa autora
```

Natomiast usunięcie autora przy:

```python
on_delete=models.CASCADE
```

może usunąć jego książki.

To ważna różnica.

---

# 31. Kompletny CRUD

Mamy teraz:

## Create

```text
/books/add/
```

```python
book_add
```

---

## Read

Lista:

```text
/books/
```

```python
book_list
```

Szczegóły:

```text
/books/1/
```

```python
book_detail
```

---

## Update

```text
/books/1/edit/
```

```python
book_edit
```

---

## Delete

```text
/books/1/delete/
```

```python
book_delete
```

---

# 32. CRUD jako schemat

```text
                 Book
                  |
      +-----------+-----------+
      |           |           |
      v           v           v
    Create       Read       Update
      |           |           |
      v           v           v
 /books/add/   /books/    /books/1/edit/
                  |
                  v
             /books/1/
                  |
                  v
               Delete
                  |
                  v
           /books/1/delete/
```

---

# 33. Pełny routing książek

Fragment:

```text
biblioteka/urls.py
```

może wyglądać tak:

```python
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

path(
    "books/<int:book_id>/edit/",
    views.book_edit,
    name="book_edit",
),

path(
    "books/<int:book_id>/delete/",
    views.book_delete,
    name="book_delete",
),
```

---

# 34. Pełne widoki CRUD dla `Book`

Najważniejszy fragment:

```text
views.py
```

może wyglądać:

```python
def book_list(request):
    books = Book.objects.all().order_by(
        "title",
    )

    context = {
        "books": books,
    }

    return render(
        request,
        "biblioteka/book_list.html",
        context,
    )


def book_detail(request, book_id):
    book = get_object_or_404(
        Book,
        id=book_id,
    )

    context = {
        "book": book,
    }

    return render(
        request,
        "biblioteka/book_detail.html",
        context,
    )


def book_add(request):

    if request.method == "POST":
        form = BookForm(
            request.POST,
        )

        if form.is_valid():
            book = form.save()

            return redirect(
                "book_detail",
                book_id=book.id,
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


def book_edit(request, book_id):
    book = get_object_or_404(
        Book,
        id=book_id,
    )

    if request.method == "POST":
        form = BookForm(
            request.POST,
            instance=book,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "book_detail",
                book_id=book.id,
            )

    else:
        form = BookForm(
            instance=book,
        )

    context = {
        "form": form,
        "book": book,
    }

    return render(
        request,
        "biblioteka/book_form.html",
        context,
    )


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

---

# 35. Mała poprawa `book_add`

Na poprzednich zajęciach po zapisie robiliśmy:

```python
return redirect(
    "book_list",
)
```

Możemy zmienić to na:

```python
book = form.save()

return redirect(
    "book_detail",
    book_id=book.id,
)
```

Dlaczego?

```python
form.save()
```

zwraca zapisany obiekt.

Możemy więc od razu przejść do szczegółów nowo utworzonej książki.

---

# 36. Jeden template formularza

Zauważ:

```text
book_add
```

i:

```text
book_edit
```

korzystają z tego samego:

```text
book_form.html
```

Różnią się:

```text
obiektem instance
```

i:

```text
tytułem / tekstem w szablonie
```

To eliminuje duplikację HTML.

---

# 37. Edycja autora — analogiczny schemat

Możemy zastosować ten sam mechanizm dla autora.

Routing:

```python
path(
    "authors/<int:author_id>/edit/",
    views.author_edit,
    name="author_edit",
),
```

Widok:

```python
def author_edit(request, author_id):
    author = get_object_or_404(
        Author,
        id=author_id,
    )

    if request.method == "POST":
        form = AuthorForm(
            request.POST,
            instance=author,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "author_detail",
                author_id=author.id,
            )

    else:
        form = AuthorForm(
            instance=author,
        )

    context = {
        "form": form,
        "author": author,
    }

    return render(
        request,
        "biblioteka/author_form.html",
        context,
    )
```

---

# 38. Jeden `author_form.html`

Możemy zmienić:

```text
author_form.html
```

analogicznie:

```django
<h2>

    {% if author %}
        Edytuj autora
    {% else %}
        Dodaj autora
    {% endif %}

</h2>
```

oraz dla tytułu:

```django
{% block title %}

    {% if author %}
        Edytuj {{ author.first_name }} {{ author.last_name }}
    {% else %}
        Dodaj autora
    {% endif %}

    — Biblioteka

{% endblock %}
```

W przypadku edycji przekazujemy:

```python
"author": author
```

do `context`.

---

# 39. Usuwanie autora — ważna uwaga

Możemy również przygotować:

```text
/authors/1/delete/
```

ale tutaj musimy pamiętać o:

```python
on_delete=models.CASCADE
```

Jeżeli usuniemy autora:

```text
Stanisław Lem
```

to Django może również usunąć:

```text
Solaris
Eden
Cyberiada
```

czyli wszystkie książki powiązane z tym autorem.

Dlatego przy usuwaniu obiektów powiązanych relacjami szczególnie ważne jest:

```text
potwierdzenie operacji
```

Zatem utwórzmy routing do usuwanie autora w `urls.py`:

```python
    path(
        "authors/<int:author_id>/delete/",
        views.author_delete,
        name="author_delete",
    ),
```

Następnie dodajmy stosowny widok do `views.py`:

```python
def author_delete(request, author_id):
    author = get_object_or_404(
        Author,
        id=author_id,
    )

    if request.method == "POST":
        author.delete()

        return redirect(
            "author_list",
        )

    context = {
        "author": author,
    }

    return render(
        request,
        "biblioteka/author_confirm_delete.html",
        context,
    )
```

oraz utwórzmy nowy odpowiadający mu szablon HTML - `author_confirm_delete.html` w folderze `templates/biblioteka/`:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Usuń autora — Biblioteka
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Usuń autora</h2>

        <p>
            Czy na pewno chcesz usunąć:
        </p>

        <p>
            <strong>
                {{ author.first_name }} {{ author.last_name }}
            </strong>
        </p>

        <p>
            <strong><i>
                Ostrzeżenie: spowoduje to również usunięcie wszystkich książek tego autora!
            </i></strong>
        </p>

        <form method="post">

            {% csrf_token %}

            <div class="form-actions">

                <button
                    class="danger-button"
                    type="submit"
                >
                    Tak, usuń
                </button>

                <a
                    class="button-link"
                    href="{% url 'author_detail' author.id %}"
                >
                    Anuluj
                </a>

            </div>

        </form>

    </section>

{% endblock %}
```

Dodatkowo do `author_add` w `views.py` zmodyfikujmy przekierowanie:

```python
            author = form.save()

            return redirect(
                "author_detail",
                author_id=author.id,
            )
```

oraz dodajmy linki do edycji/usuwania autora oraz dodawania książki od strony autora w `author_detail.html`:

```django
            <a
                class="button-link"
                href="{% url 'author_edit' author.id %}"
            >
                Edytuj
            </a>

            <a
                class="button-link"
                href="{% url 'book_add' %}"
            >
                Dodaj książkę
            </a>

            <a
                class="button-link danger-link"
                href="{% url 'author_delete' author.id %}"
            >
                Usuń
            </a>
```

---

# 40. Czy CRUD musi dotyczyć każdego modelu?

Nie.

W prawdziwej aplikacji nie każdy typ użytkownika musi mieć możliwość:

```text
dodawania
edytowania
usuwania
```

każdego rodzaju danych.

Przykładowo:

```text
zwykły użytkownik
= tylko przegląda

pracownik
= dodaje i edytuje

administrator
= może również usuwać
```

Na razie nasza aplikacja nie posiada jeszcze kontroli dostępu.

Do tego wrócimy przy użytkownikach i bezpieczeństwie.

---

# 41. Ważna zasada dla projektu zaliczeniowego

Projekt zaliczeniowy powinien zawierać sensowne operacje CRUD.

Nie oznacza to:

> koniecznie CRUD dla każdego modelu.

Wystarczy, że główna funkcjonalność aplikacji pozwala użytkownikowi pracować z danymi.

Przykład planera:

```text
lista zadań
szczegóły zadania
dodawanie
edycja
usuwanie
```

Przykład aplikacji wydarzeń:

```text
lista wydarzeń
szczegóły
dodanie wydarzenia
edycja wydarzenia
usunięcie wydarzenia
```

---

# 42. Bezpieczeństwo operacji usuwania

Zapamiętajmy kilka zasad:

```text
GET
= nie powinien wykonywać destrukcyjnych zmian
```

```text
POST
= może zmieniać dane
```

oraz:

```text
POST w Django
= csrf_token
```

Dlatego poprawny schemat usuwania to:

```text
GET
/books/1/delete/
        |
        v
strona potwierdzenia
        |
        v
POST
        |
        v
delete()
```

---

# 43. Aktualna struktura szablonów

Mamy teraz:

```text
biblioteka/
└── templates/
    └── biblioteka/
        ├── base.html
        ├── home.html
        ├── book_list.html
        ├── book_detail.html
        ├── book_form.html
        ├── book_confirm_delete.html
        ├── author_list.html
        ├── author_detail.html
        ├── author_form.html
        ├── contact.html
        └── about.html
```

Widzimy powtarzalny schemat:

```text
MODEL
 |
 +-- list
 |
 +-- detail
 |
 +-- form
 |
 +-- confirm_delete
```

---

# 44. Sprawdzamy pełny CRUD

Uruchom:

```bash
python manage.py check
```

Następnie:

```bash
python manage.py runserver
```

Wykonaj pełny test.

## 1. Create

Dodaj nową książkę.

## 2. Read

Sprawdź ją na liście i w szczegółach.

## 3. Update

Zmień tytuł lub kategorię.

## 4. Read

Sprawdź, czy zmiana jest widoczna.

## 5. Delete

Usuń książkę.

## 6. Read

Sprawdź, czy zniknęła z listy.

To jest kompletny test CRUD.

---

# 45. Zapisujemy zmiany w Git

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
git commit -m "Dodanie pełnego CRUD dla książek"
```

Wyślij:

```bash
git push
```

---

# 46. Zadania do samodzielnego przećwiczenia

Zadania są **nieobowiązkowe**.

Przykładowe rozwiązania zostaną pokazane na początku następnego laboratorium.

---

## Zadanie 1 — pełna edycja autora

Przygotuj:

```text
/authors/<id>/edit/
```

Wymagania:

- routing,
- `author_edit`,
- `instance=author`,
- wykorzystanie `AuthorForm`,
- ten sam `author_form.html`,
- link `Edytuj` na stronie autora.

---

## Zadanie 2 — usuwanie autora

Przygotuj:

```text
/authors/<id>/delete/
```

Wymagania:

- routing,
- `author_delete`,
- `get_object_or_404`,
- GET pokazuje potwierdzenie,
- POST usuwa autora,
- osobny `author_confirm_delete.html`,
- ostrzeżenie, że usunięte zostaną również jego książki.

Przetestuj na autorze utworzonym wyłącznie do tego ćwiczenia.

---

## Zadanie 3 — inny redirect po edycji

Po edycji książki zamiast:

```python
return redirect(
    "book_detail",
    book_id=book.id,
)
```

tymczasowo ustaw:

```python
return redirect(
    "book_list",
)
```

Porównaj działanie obu wersji.

Na końcu pozostaw tę, która Twoim zdaniem jest wygodniejsza.

---

## Zadanie 4 — przyciski akcji na liście

Na:

```text
book_list.html
```

dodaj obok każdej książki:

```text
Szczegóły
Edytuj
```

Opcjonalnie również:

```text
Usuń
```

Pamiętaj, że kliknięcie `Usuń` powinno prowadzić do strony potwierdzenia, a nie usuwać rekord od razu.

---

## Zadanie 5 — CRUD własnego projektu

Dla głównego modelu swojego projektu zaliczeniowego zaplanuj:

```text
LIST
DETAIL
CREATE
UPDATE
DELETE
```

Przykład:

```text
/tasks/
/tasks/1/
/tasks/add/
/tasks/1/edit/
/tasks/1/delete/
```

Zapisz również proponowane nazwy widoków:

```text
task_list
task_detail
task_add
task_edit
task_delete
```

Nie musisz jeszcze implementować osobnego projektu.

---

# 47. Co dalej?

Mamy już kompletny CRUD:

```text
Create
Read
Update
Delete
```

Aplikacja potrafi:

- wyświetlać dane,
- wyszukiwać,
- filtrować,
- dodawać,
- edytować,
- usuwać.

Na kolejnym laboratorium przejdziemy do:

```text
użytkowników
logowania
wylogowania
kontroli dostępu
```

Dzięki temu zaczniemy odpowiadać na pytanie:

> kto może wykonywać poszczególne operacje?

Przykładowo:

```text
każdy
= może przeglądać książki

zalogowany użytkownik
= może dodawać

wybrane osoby
= mogą edytować i usuwać
```

Będzie to również naturalne miejsce na szersze omówienie bezpieczeństwa aplikacji.
