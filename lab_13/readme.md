# Projektowanie aplikacji webowych — semestr 2026Z

## Lab 13 — Użytkownicy, logowanie, kontrola dostępu i podstawy bezpieczeństwa

---

## 1. Cel zajęć

Na poprzednich zajęciach domknęliśmy pełny:

```text
CRUD
```

dla książek.

Nasza aplikacja potrafi już:

- wyświetlać dane,
- wyszukiwać,
- dodawać,
- edytować,
- usuwać.

Obecnie jednak **każdy użytkownik**, który zna adres aplikacji, może wejść np. na:

```text
/books/add/
/books/1/edit/
/books/1/delete/
```

Dzisiaj dodamy użytkowników i pierwszą kontrolę dostępu.

Po zakończeniu laboratorium powinniśmy:

- rozumieć różnicę między uwierzytelnianiem i autoryzacją,
- korzystać z wbudowanego systemu użytkowników Django,
- przygotować logowanie,
- przygotować wylogowanie,
- przygotować prostą rejestrację (tworzenie kont czytelników przez bibliotekarza),
- korzystać z `request.user`,
- korzystać z `user.is_authenticated`,
- ograniczać widoki przez `@login_required`,
- tworzyć grupy i przypisywać do nich uprawnienia w panelu administracyjnym Django,
- rozróżniać użytkownika niezalogowanego, czytelnika i bibliotekarza,
- nadawać dostęp do operacji CRUD przy pomocy `@permission_required`,
- wyświetlać elementy interfejsu w zależności od uprawnień użytkownika,
- rozumieć podstawową rolę sesji i cookies,
- rozumieć, dlaczego hasła nie powinny być przechowywane jako zwykły tekst,
- lepiej rozumieć mechanizm CSRF,
- znać kilka najważniejszych kodów odpowiedzi HTTP spotykanych podczas pracy z Django.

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

Na końcu `lab12` znajdowało się pięć nieobowiązkowych zadań.

Poniżej znajduje się przykładowe rozwiązanie każdego z nich.

Na tym etapie są to jeszcze widoki i szablony w stanie z końca `lab12`.
W kolejnych częściach dzisiejszego laboratorium zabezpieczymy pokazane tutaj operacje oraz przyciski.

---

## Zadanie 1 — pełna edycja autora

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

W:

```text
author_detail.html
```

dodajemy:

```django
<a
    class="button-link"
    href="{% url 'author_edit' author.id %}"
>
    Edytuj
</a>
```

W:

```text
author_form.html
```

możemy wykorzystać ten sam formularz dla dodawania i edycji:

```django
<h2>

    {% if author %}
        Edytuj autora
    {% else %}
        Dodaj autora
    {% endif %}

</h2>
```

---

## Zadanie 2 — usuwanie autora

Routing:

```python
path(
    "authors/<int:author_id>/delete/",
    views.author_delete,
    name="author_delete",
),
```

Widok:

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

Szablon:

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
                {{ author }}
            </strong>
        </p>

        <p>
            Uwaga: usunięte zostaną również książki
            powiązane z tym autorem.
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

Ostrzeżenie jest szczególnie ważne, ponieważ model `Book` wykorzystuje:

```python
on_delete=models.CASCADE
```

---

## Zadanie 3 — inny redirect po edycji

Po edycji możemy wykonać:

```python
return redirect(
    "book_detail",
    book_id=book.id,
)
```

lub:

```python
return redirect(
    "book_list",
)
```

Pierwsza wersja:

```text
edycja
   |
   v
szczegóły zmienionego obiektu
```

Druga:

```text
edycja
   |
   v
lista wszystkich obiektów
```

Obie mogą być poprawne.

W Bibliotece pozostawimy:

```python
return redirect(
    "book_detail",
    book_id=book.id,
)
```

ponieważ użytkownik od razu widzi efekt edycji konkretnej książki.

---

## Zadanie 4 — przyciski akcji na liście

W:

```text
book_list.html
```

możemy dodać:

```django
<div class="card-actions">

    <a
        class="button-link"
        href="{% url 'book_detail' book.id %}"
    >
        Szczegóły
    </a>

    <a
        class="button-link"
        href="{% url 'book_edit' book.id %}"
    >
        Edytuj
    </a>

    <a
        class="button-link danger-link"
        href="{% url 'book_delete' book.id %}"
    >
        Usuń
    </a>

</div>
```

CSS:

```css
.card-actions {
    display: flex;
    gap: 8px;

    flex-wrap: wrap;

    margin-top: auto;
}
```

Kliknięcie:

```text
Usuń
```

prowadzi jedynie do strony potwierdzenia.

Dopiero formularz `POST` na tej stronie wykonuje usunięcie.

---

## Zadanie 5 — CRUD własnego projektu

Przykład dla planera nauki:

```text
LIST
/tasks/

DETAIL
/tasks/1/

CREATE
/tasks/add/

UPDATE
/tasks/1/edit/

DELETE
/tasks/1/delete/
```

Nazwy widoków:

```text
task_list
task_detail
task_add
task_edit
task_delete
```

Możemy zauważyć, że schemat CRUD jest bardzo podobny niezależnie od rodzaju danych.

---

# 4. Uwierzytelnianie a autoryzacja

Dwa pojęcia, które łatwo pomylić:

## Uwierzytelnianie

Pytanie:

> Kim jesteś?

Przykład:

```text
login
hasło
```

Po poprawnym zalogowaniu Django wie, który użytkownik wysyła żądanie.

---

## Autoryzacja

Pytanie:

> Co wolno Ci zrobić?

Przykład:

```text
niezalogowany użytkownik (gość)
= może wejść na stronę główną i się zalogować

zalogowany użytkownik (czytelnik)
= może przeglądać książki i autorów

bibliotekarz
= może przeglądać, dodawać, edytować i usuwać książki i autorów
```

Najpierw ustalamy:

```text
kto?
```

a następnie:

```text
co może zrobić?
```

---

# 5. Django posiada system użytkowników

Nie musimy tworzyć od zera tabeli:

```text
User
```

Django posiada gotowy system:

```text
django.contrib.auth
```

Został on dodany do projektu już przy:

```bash
django-admin startproject
```

i korzystaliśmy z niego wcześniej, tworząc:

```bash
python manage.py createsuperuser
```

Konto administratora używane w:

```text
/admin/
```

jest użytkownikiem tego samego systemu.

---

# 6. Użytkownicy w panelu administratora

Uruchom:

```bash
python manage.py runserver
```

Otwórz:

```text
http://127.0.0.1:8000/admin/
```

W panelu powinna znajdować się sekcja związana z:

```text
Users
Groups
```

Możemy tam zobaczyć istniejące konta użytkowników.

Nie tworzymy własnego modelu użytkownika na potrzeby tego kursu.

Korzystamy z wbudowanego rozwiązania Django.

W naszym projekcie nie każdy użytkownik będzie miał takie same uprawnienia.

---

## 6.1. Użytkownik, grupa, uprawnienie

Django pozwala nam oddzielić trzy pojęcia:

```text
User
= konkretne konto użytkownika

Group
= grupa użytkowników

Permission
= prawo do wykonania określonej operacji
```

Wyobraźmy sobie, że w naszej Bibliotece pracuje trzech bibliotekarzy.

Każdy z nich ma osobne konto użytkownika, ale każdy powinien mieć takie same prawa do zarządzania katalogiem książek i autorów.

Zamiast przypisywać każdemu użytkownikowi po kolei każde uprawnienie, tworzymy jedną grupę:

```text
Bibliotekarz
```

a następnie przypisujemy do niej uprawnienia i użytkowników.

Możemy przedstawić to w następujący sposób:

```text
bibliotekarz1 ──┐
bibliotekarz2 ──┼──> Bibliotekarz ──> uprawnienia
bibliotekarz3 ──┘
```

Jeżeli w przyszłości dołączy czwarty bibliotekarz, wystarczy przypisać jego konto do tej samej grupy.

Jeżeli zmienimy uprawnienia grupy, zmienią się uprawnienia jej członków.

Użytkownik może należeć do więcej niż jednej grupy. Może również mieć przypisane uprawnienia bezpośrednio do swojego konta.

Na potrzeby naszego projektu nie musimy tworzyć osobnej grupy dla czytelników. Każdy zalogowany użytkownik, nawet bez przypisanej grupy, otrzyma możliwość przeglądania katalogu.

Gość natomiast nie jest grupą ani kontem w bazie danych — to osoba, która nie jest zalogowana.

---

## 6.2. Jakie uprawnienia tworzy Django?

Dla każdego naszego modelu Django domyślnie tworzy cztery rodzaje uprawnień podczas wykonywania migracji:

| Uprawnienie | Znaczenie |
|---|---|
| `view` | przeglądanie |
| `add` | dodawanie |
| `change` | edycja |
| `delete` | usuwanie |

Dla modelu:

```python
Book
```

otrzymamy m.in.:

```text
view_book
add_book
change_book
delete_book
```

Analogicznie dla modelu:

```python
Author
```

```text
view_author
add_author
change_author
delete_author
```

Pełna nazwa uprawnienia, której będziemy używać w kodzie Python, zawiera również nazwę aplikacji.

Przykład:

```python
"biblioteka.add_book"
```

```text
biblioteka
= nazwa aplikacji

add_book
= nazwa uprawnienia dla modelu Book
```

Na razie Django posiada już te uprawnienia, ale nasze własne widoki ich nie sprawdzają.

To właśnie zmienimy w dalszej części laboratorium.

---

## 6.3. Tworzymy grupę Bibliotekarz

W panelu administratora:

```text
/admin/
```

zaloguj się swoim kontem administratora.

Jeżeli pracujesz na świeżej bazie danych i nie masz konta administratora, wykonaj:

```bash
python manage.py createsuperuser
```

Następnie w panelu:

1. Otwórz sekcję **Groups** (Grupy).
2. Kliknij **Add group** (Dodaj grupę).
3. W polu **Name** wpisz:

```text
Bibliotekarz
```

4. W polu **Permissions** odszukaj uprawnienia naszych modeli i przenieś je do listy wybranych uprawnień (**Chosen permissions**).

Wybierz następujące uprawnienia:

| Model | Uprawnienie widoczne w panelu | Pełna nazwa w kodzie |
|---|---|---|
| Book | Can view book | `biblioteka.view_book` |
| Book | Can add book | `biblioteka.add_book` |
| Book | Can change book | `biblioteka.change_book` |
| Book | Can delete book | `biblioteka.delete_book` |
| Author | Can view author | `biblioteka.view_author` |
| Author | Can add author | `biblioteka.add_author` |
| Author | Can change author | `biblioteka.change_author` |
| Author | Can delete author | `biblioteka.delete_author` |
| User | Can add user | `auth.add_user` |

Ostatnie uprawnienie będzie potrzebne do zachowania omawianej dzisiaj funkcjonalności rejestracji: w naszej Bibliotece to bibliotekarz będzie mógł założyć konto nowemu czytelnikowi.

Nie nadajemy bibliotekarzowi uprawnień do zmiany użytkowników, grup ani do nadawania uprawnień.

Nazwy widoczne w panelu mogą być przetłumaczone na język polski albo różnić się zależnie od nazw opisowych modeli. Zwróć uwagę na aplikację i rodzaj uprawnienia.

Jeżeli lista nie zawiera uprawnień dotyczących modeli, sprawdź, czy wykonano:

```bash
python manage.py migrate
```

5. Kliknij **Save** (Zapisz).

Mamy teraz grupę, ale jeszcze żaden użytkownik do niej nie należy.

---

## 6.4. Tworzymy dwa konta użytkowników

W panelu administratora przejdź do:

```text
Users
```

Kliknij **Add user** i utwórz dwa konta.

Pierwsze:

```text
Username: czytelnik1
```

Drugie:

```text
Username: bibliotekarz1
```

Ustaw hasła używane wyłącznie na potrzeby naszego lokalnego ćwiczenia.

Dla obu użytkowników sprawdź w formularzu edycji:

```text
Active: Tak
Staff status: Nie
Superuser status: Nie
```

Konto `czytelnik1` pozostaw bez grup i indywidualnych uprawnień.

W przypadku konta `bibliotekarz1`:

1. Wejdź w edycję użytkownika.
2. Odszukaj sekcję **Permissions**.
3. Znajdź pole **Groups**.
4. Przenieś grupę `Bibliotekarz` do listy wybranych grup.
5. Zapisz użytkownika.

Po zakończeniu powinniśmy mieć:

| Użytkownik | Grupa | Staff | Superuser |
|---|---|:---:|:---:|
| `czytelnik1` | brak | Nie | Nie |
| `bibliotekarz1` | Bibliotekarz | Nie | Nie |

W kolejnych częściach laboratorium będziemy się logować tymi dwoma kontami i porównywać efekty.

> [!IMPORTANT]
> Grupa Bibliotekarz nie jest tym samym co administrator Django.
>
> Bibliotekarz będzie mógł zarządzać katalogiem w naszej aplikacji, ale nie otrzymuje dostępu do panelu administratora wyłącznie z powodu członkostwa w grupie.
>
> Do testowania ról nie używamy konta superusera, ponieważ aktywny superuser posiada wszystkie uprawnienia.

Utworzone konta i grupy są zapisane w bazie danych. Jeżeli na innym komputerze korzystasz z nowej, pustej bazy po migracji, odtwórz grupę oraz konta testowe. Nie udostępniaj w publicznym repozytorium bazy zawierającej konta ani ich haseł.

---

# 7. Logowanie

Django posiada gotowy widok:

```text
LoginView
```

Nie musimy ręcznie:

- pobierać hasła,
- wyszukiwać użytkownika,
- porównywać hasła,
- tworzyć sesji.

Skorzystamy z mechanizmu dostarczonego przez framework.

---

# 8. Routing logowania

W:

```text
biblioteka/urls.py
```

dodaj import:

```python
from django.contrib.auth import views as auth_views
from django.contrib.auth.decorators import login_required
```

Import `login_required` wykorzystamy podczas konfiguracji wylogowania.

Następnie dodaj:

```python
path(
    "login/",
    auth_views.LoginView.as_view(
        template_name="registration/login.html",
    ),
    name="login",
),
```

---

# 9. Szablon logowania

Utwórz katalog:

```text
biblioteka/templates/registration/
```

oraz plik:

```text
login.html
```

Struktura:

```text
biblioteka/
└── templates/
    ├── biblioteka/
    │   └── ...
    │
    └── registration/
        └── login.html
```

---

# 10. `login.html`

Wklej:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Logowanie — Biblioteka
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Logowanie</h2>

        <form method="post">

            {% csrf_token %}

            {{ form.as_p }}

            {% if next %}

                <input
                    type="hidden"
                    name="next"
                    value="{{ next }}"
                >

            {% endif %}

            <button type="submit">
                Zaloguj
            </button>

        </form>

    </section>

{% endblock %}
```

Django automatycznie przekazuje do szablonu formularz logowania jako:

```text
form
```

---

# 11. Gdzie użytkownik trafia po zalogowaniu?

Domyślne zachowanie Django nie odpowiada naszej aplikacji.

Dlatego w:

```text
config/settings.py
```

na końcu dodaj:

```python
LOGIN_URL = "login"

LOGIN_REDIRECT_URL = "home"

LOGOUT_REDIRECT_URL = "home"
```

Teraz po poprawnym zalogowaniu/wylogowywaniu użytkownik automatycznie wraca do strony głównej. Aplikacja również wie, że stroną do logowania jest podstrona o nazwie referencyjnej `login`.

---

# 12. Test logowania

Otwórz:

```text
http://127.0.0.1:8000/login/
```

Zaloguj się kontem utworzonym wcześniej w panelu administratora:

```text
czytelnik1
```

Pamiętaj, że panel administratora i nasza aplikacja korzystają z tego samego mechanizmu logowania. Jeżeli masz już otwartą sesję superusera, wyloguj się z niej lub skorzystaj z osobnego okna prywatnego.

Po poprawnym zalogowaniu powinniśmy zostać przekierowani do strony głównej.

Na razie strona nie pokazuje jeszcze, że jesteśmy zalogowani.

Za chwilę to zmienimy.

---

# 13. `request.user`

Każde żądanie Django posiada informację:

```python
request.user
```

Jeżeli użytkownik jest zalogowany:

```python
request.user
```

reprezentuje jego konto.

Jeżeli użytkownik nie jest zalogowany, Django korzysta z użytkownika anonimowego.

W szablonach mamy dostęp do:

```django
{{ user }}
```

oraz:

```django
user.is_authenticated
```

---

# 14. Informacja o zalogowanym użytkowniku

W:

```text
base.html
```

możemy dodać:

```django
{% if user.is_authenticated %}

    <span>
        Zalogowany:
        {{ user.username }}
    </span>

{% else %}

    <a href="{% url 'login' %}">
        Zaloguj
    </a>

{% endif %}
```

Po odświeżeniu strony zalogowany użytkownik powinien zobaczyć swoją nazwę.

---

# 15. Wylogowanie

Django posiada:

```text
LogoutView
```

Dodaj do:

```text
urls.py
```

```python
path(
    "logout/",
    login_required(auth_views.LogoutView.as_view()),
    name="logout",
),
```

Dodatkowo opakowaliśmy widok w `login_required`, aby wylogowanie było dostępne wyłącznie dla zalogowanego użytkownika. Do tego dekoratora wrócimy dokładniej w części poświęconej kontroli dostępu.

W aktualnym Django wylogowanie przez ten widok wykonujemy żądaniem:

```text
POST
```

Dlatego nie tworzymy zwykłego:

```html
<a href="/logout/">
```

---

# 16. Formularz wylogowania

W:

```text
base.html
```

dla zalogowanego użytkownika dodaj:

```django
<form
    class="logout-form"
    method="post"
    action="{% url 'logout' %}"
>

    {% csrf_token %}

    <button type="submit" style="padding: 0px;">
        Wyloguj
    </button>

</form>
```

Fragment może wyglądać:

```django
{% if user.is_authenticated %}

    <span>
        Zalogowany:
        {{ user.username }}
    </span>

    <form
        class="logout-form"
        method="post"
        action="{% url 'logout' %}"
    >

        {% csrf_token %}

        <button type="submit" style="padding: 0px;">
            Wyloguj
        </button>

    </form>

{% else %}

    <a href="{% url 'login' %}">
        Zaloguj
    </a>

{% endif %}
```

---

# 17. Dlaczego wylogowanie przez POST?

Wylogowanie zmienia stan aplikacji:

```text
użytkownik zalogowany
        |
        v
użytkownik wylogowany
```

Podobnie jak:

```text
dodawanie
edycja
usuwanie
```

nie powinno być wykonywane przez zwykłe wejście na link `GET`.

Utrwalamy więc zasadę:

```text
GET
= pobieranie / wyświetlanie

POST
= zmiana stanu
```

---

# 18. Mała poprawa CSS

Możesz dodać do CSS do:

```text
styles.css
```

fragment który zmodyfikuje nowy formularz, np.:

```css
.logout-form {
    display: inline;
    margin: 0;
}

.logout-form button {
    padding: 8px 12px;
}
```

Jeżeli `nav` korzysta z Flexbox, formularz może znajdować się obok pozostałych elementów. Nie jest to jednak wymagane, ponieważ zmieniliśmy style bezpośrednio w znaczniku.

---

# 19. Rejestracja użytkownika — tworzenie kont przez bibliotekarza

Na potrzeby naszej Biblioteki przyjmujemy, że użytkownik niezalogowany może jedynie wejść na stronę główną i się zalogować. Osobny panel /admin/ pozostaje narzędziem administracyjnym Django, a nie częścią interfejsu katalogu.

Nie będzie więc miał dostępu do publicznego formularza rejestracji.

Nie rezygnujemy jednak z samej możliwości utworzenia konta w naszej aplikacji. Wykorzystamy ją tak, aby bibliotekarz mógł utworzyć konto nowemu czytelnikowi.

Django posiada gotowy formularz:

```text
UserCreationForm
```

Pozwala utworzyć użytkownika z:

```text
username
password
password confirmation
```

Nie musimy ręcznie obsługiwać haseł.

Utworzone w ten sposób konto będzie zwykłym kontem użytkownika, bez grupy Bibliotekarz, statusu staff i uprawnień administratora. Bibliotekarz nie będzie mógł za pomocą tego formularza nadać komuś dodatkowych uprawnień.

---

# 20. Import `UserCreationForm`

W:

```text
biblioteka/views.py
```

dodaj:

```python
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.decorators import login_required, permission_required
```

Pierwszy dekorator będzie wymagał logowania, a drugi uprawnienia `auth.add_user` (nadaliśmy je grupie Bibliotekarz podczas konfiguracji).

W dalszych częściach laboratorium dokładniej omówimy ich działanie.

---

# 21. Widok rejestracji

Dodaj:

```python
@login_required
@permission_required("auth.add_user", raise_exception=True)
def register(request):

    if request.method == "POST":
        form = UserCreationForm(
            request.POST,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "home",
            )

    else:
        form = UserCreationForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "registration/register.html",
        context,
    )
```

Po utworzeniu konta bibliotekarz pozostaje zalogowany na swoim koncie.

Nowy użytkownik nie jest logowany automatycznie. Może zalogować się przy użyciu danych, które zostały dla niego utworzone.

---

# 22. Routing rejestracji

W:

```text
urls.py
```

dodaj:

```python
path(
    "register/",
    views.register,
    name="register",
),
```

---

# 23. `register.html`

Utwórz:

```text
biblioteka/templates/registration/register.html
```

Wklej:

```django
{% extends "biblioteka/base.html" %}


{% block title %}
    Tworzenie konta czytelnika — Biblioteka
{% endblock %}


{% block content %}

    <section class="form-section">

        <h2>Utwórz konto czytelnika</h2>

        <form method="post">

            {% csrf_token %}

            {{ form.as_p }}

            <button type="submit">
                Utwórz konto
            </button>

        </form>

    </section>

{% endblock %}
```

---

# 24. Link do rejestracji

Link do formularza tworzenia konta nie będzie widoczny dla gościa ani zwykłego czytelnika.

W:

```text
base.html
```

możemy dodać go w części menu przeznaczonej dla zalogowanych użytkowników:

```django
{% if perms.auth.add_user %}

    <a href="{% url 'register' %}">
        Utwórz konto czytelnika
    </a>

{% endif %}
```

`perms` to zmienna dostępna w szablonach Django, która pozwala sprawdzać uprawnienia aktualnego użytkownika.

W tym przypadku przycisk zobaczy użytkownik posiadający:

```text
auth.add_user
```

a więc m.in. członek grupy Bibliotekarz.

Dostęp do formularza zabezpieczony jest już w widoku `register`, a nie tylko przez ukrycie linku.

Do zmiennej `perms` wrócimy przy przyciskach dodawania, edycji i usuwania książek.

---

# 25. Test rejestracji

Wyloguj się.

Otwórz:

```text
/register/
```

Gość zostanie przekierowany do logowania.

Zaloguj się kontem:

```text
czytelnik1
```

Spróbuj ponownie wejść na `/register/`. Django powinno odmówić dostępu, ponieważ czytelnik nie posiada uprawnienia `auth.add_user`.

Następnie wyloguj się i zaloguj kontem:

```text
bibliotekarz1
```

Otwórz formularz i utwórz konto testowe.

Przykład:

```text
username:
student1
```

Ustaw hasło przeznaczone wyłącznie do lokalnego ćwiczenia.

Po utworzeniu konta powinniśmy zostać przekierowani do:

```text
/
```

Bibliotekarz pozostanie zalogowany.

Wyloguj się i zaloguj nowym użytkownikiem. Po wdrożeniu wszystkich zabezpieczeń w dalszej części zajęć użytkownik ten będzie miał takie same możliwości jak `czytelnik1`.

---

# 26. Hasła

Bardzo ważna zasada:

> Hasła użytkowników nie powinny być przechowywane w bazie jako zwykły tekst.

Django nie zapisuje hasła:

```text
MojeHaslo123!
```

bezpośrednio.

Zamiast tego przechowuje wynik odpowiedniego mechanizmu hashowania wraz z informacjami potrzebnymi do jego weryfikacji.

Dzięki temu aplikacja podczas logowania nie musi:

```text
odczytać prawdziwego hasła z bazy
```

tylko sprawdza, czy wprowadzone hasło odpowiada zapisanej reprezentacji.

Dlatego nie tworzymy własnego pola:

```python
password = models.CharField(...)
```

w zwykłym modelu użytkownika tylko po to, aby przechowywać hasła.

---

# 27. Kontrola dostępu — `login_required`

Teraz ograniczymy dostęp do widoków.

Nasza docelowa polityka:

```text
gość
= strona główna, kontakt i logowanie

czytelnik
= przeglądanie książek i autorów

bibliotekarz
= przeglądanie, dodawanie, edycja i usuwanie
```

Zaczniemy od sprawdzania, czy użytkownik jest zalogowany.

Na tym etapie nie rozróżniamy jeszcze czytelnika i bibliotekarza w widokach katalogu. W drugiej części ćwiczenia dołożymy kontrolę konkretnych uprawnień.

---

# 28. Import dekoratora

W:

```text
views.py
```

dodaj:

```python
from django.contrib.auth.decorators import login_required, permission_required
```

Jeśli zaimportowałeś już dekoratory podczas przygotowania widoku tworzenia konta, nie musisz tego robić ponownie.

---

# 29. Ograniczamy dodawanie książek

Nad:

```python
def book_add(request):
```

dodaj:

```python
@login_required
```

Czyli:

```python
@login_required
def book_add(request):
    ...
```

Jeżeli niezalogowany użytkownik wejdzie na:

```text
/books/add/
```

Django przekieruje go do logowania.

---

# 30. Parametr `next`

Jeżeli niezalogowany użytkownik otworzy:

```text
/books/add/
```

może zostać przekierowany do adresu podobnego do:

```text
/login/?next=/books/add/
```

Fragment:

```text
next=/books/add/
```

oznacza:

> po poprawnym zalogowaniu wróć do strony, do której użytkownik próbował wejść.

Warto zauważyć, że przekierowanie nie omija uprawnień. Gdy docelowy widok wymaga konkretnego uprawnienia, zostanie ono sprawdzone niezależnie od tego, jak użytkownik trafił pod jego adres.

Dlatego w naszym:

```text
login.html
```

pozostawiliśmy:

```django
{% if next %}

    <input
        type="hidden"
        name="next"
        value="{{ next }}"
    >

{% endif %}
```

---

# 31. Ograniczamy pozostałe operacje

Dodaj:

```python
@login_required
```

również przed:

```python
book_edit
book_delete
author_add
author_edit
author_delete
```

Ponieważ gość nie powinien móc przeglądać katalogu, dodaj ten sam dekorator również przed widokami:

```python
book_list
book_detail
author_list
author_detail
```

Nie zmieniaj zawartości tych funkcji — umieść dekorator bezpośrednio nad ich definicjami.

Dotychczasowe strony informacyjne (O nas i Kontakt) będą również dostępne dla zalogowanych użytkowników.

Przykład:

```python
@login_required
def book_edit(request, book_id):
    ...
```

oraz:

```python
@login_required
def book_delete(request, book_id):
    ...
```

---

# 32. Czego nie blokujemy?

Nie dodajemy dekoratora do:

```python
home
contact
```

Strona główna, kontakt oraz widok logowania pozostają publiczne.

Dzięki temu niezalogowany użytkownik może otworzyć Bibliotekę, ale nie może jeszcze przeglądać katalogu.

## 32.1. Dostosowanie menu nawigacyjnego

Nie chcemy pokazywać niezalogowanym użytkownikom odnośników do stron, do których nie mają dostępu.

W:

```text
base.html
```

zastąp zawartość głównego elementu `nav` poniższym fragmentem. Nie usuwaj pozostałych elementów układu strony ani klas CSS.

```django
<a href="{% url 'home' %}">
    Strona główna
</a>

{% if user.is_authenticated %}

    <a href="{% url 'book_list' %}">
        Książki
    </a>

    <a href="{% url 'author_list' %}">
        Autorzy
    </a>
{% endif %}
<a href="{% url 'contact' %}">
    Kontakt
</a>
{% if user.is_authenticated %}
    {% if perms.auth.add_user %}

        <a href="{% url 'register' %}">
            Utwórz konto czytelnika
        </a>

    {% endif %}

    <span>
        Zalogowany:
        {{ user.username }}
    </span>

    <form
        class="logout-form"
        method="post"
        action="{% url 'logout' %}"
    >

        {% csrf_token %}

        <button type="submit" style="padding: 0px;">
            Wyloguj
        </button>

    </form>

{% else %}

    <a href="{% url 'login' %}">
        Zaloguj
    </a>

{% endif %}
```

Jeżeli informację o zalogowanym użytkowniku lub formularz wylogowania dodałeś wcześniej w innym miejscu nagłówka, usuń ich powtórzenie.

## 32.2. Treść strony głównej dla gościa

Strona główna pozostaje publiczna, ale nie powinna ujawniać niezalogowanemu użytkownikowi danych o książkach i autorach.

W:

```text
home.html
```

wewnątrz istniejącego bloku:

```django
{% block content %}
```

przed dotychczasową zawartością umieść:

```django
{% if user.is_authenticated %}
```

Na końcu tej zawartości (przed `{% endblock %}`) dodaj:

```django
{% else %}

    <section>
        <h2>Witaj w Bibliotece!</h2>

        <p>
            Zaloguj się, aby przeglądać książki i autorów.
        </p>

        <a
            class="button-link"
            href="{% url 'login' %}"
        >
            Zaloguj się
        </a>
    </section>

{% endif %}
```

Dotychczasowa treść strony głównej (np. informacje o katalogu, odnośniki do list) będzie teraz wyświetlana tylko zalogowanym użytkownikom.

Jeżeli zawiera przyciski do dodawania, edycji lub usuwania danych, za chwilę zastosujemy w nich właściwe warunki uprawnień, tak samo jak na pozostałych stronach.

---

# 33. Ukrywamy przyciski dla niezalogowanych

Backend jest najważniejszy.

Najpierw pokażemy prosty warunek oparty tylko na zalogowaniu. W dalszej części laboratorium doprecyzujemy te warunki tak, aby przyciski dodawania, edycji i usuwania widział bibliotekarz, a nie każdy zalogowany użytkownik.

Nawet jeżeli schowamy przycisk:

```text
Edytuj
```

użytkownik może ręcznie wpisać adres:

```text
/books/1/edit/
```

Dlatego:

```text
login_required w widoku
```

jest właściwą ochroną przed użytkownikiem niezalogowanym.

Aby zabezpieczyć się również przed zalogowanym użytkownikiem bez odpowiednich uprawnień, w dalszej części dodamy `permission_required`.

Dodatkowo możemy jednak poprawić interfejs.

W:

```text
book_detail.html
```

otocz akcje:

```django
{% if user.is_authenticated %}

    <a
        class="button-link"
        href="{% url 'book_edit' book.id %}"
    >
        Edytuj
    </a>

    <a
        class="button-link danger-link"
        href="{% url 'book_delete' book.id %}"
    >
        Usuń
    </a>

{% endif %}
```

---

# 34. Przycisk „Dodaj książkę”

W:

```text
book_list.html
```

również możemy użyć:

```django
{% if user.is_authenticated %}

    <a
        class="button-link"
        href="{% url 'book_add' %}"
    >
        Dodaj książkę
    </a>

{% endif %}
```

Niezalogowany użytkownik nie widzi przycisku.

Ale nawet jeśli zna adres, backend nadal chroni widok przez:

```python
@login_required
```

Pamiętajmy, że na tym etapie zwykły czytelnik po zalogowaniu nadal zobaczy ten przycisk. To ograniczenie poprawimy po omówieniu sesji i dodatkowych uprawnień.

---

# 35. Interfejs to nie zabezpieczenie

To bardzo ważna zasada.

Nie wystarczy:

```text
ukryć przycisk
```

Nie wystarczy również:

```text
wyłączyć pole w HTML
```

Użytkownik może:

- ręcznie wpisać URL,
- zmodyfikować HTML w DevTools,
- wysłać własne żądanie HTTP.

Dlatego zasady bezpieczeństwa muszą być sprawdzane po stronie:

```text
backendu
```

---

# 36. Sesja

Po zalogowaniu użytkownik przechodzi na kolejne strony:

```text
/
/books/
/authors/
```

i Django nadal wie:

```text
to ten sam zalogowany użytkownik
```

Jednym z mechanizmów wykorzystywanych do tego celu jest:

```text
sesja
```

Możemy uprościć proces:

```text
login + hasło
      |
      v
Django sprawdza dane
      |
      v
tworzy / aktualizuje sesję
      |
      v
przeglądarka otrzymuje identyfikator sesji
      |
      v
kolejne requesty
      |
      v
Django rozpoznaje użytkownika
```

---

# 37. Cookies

Przeglądarka może przechowywać niewielkie informacje w:

```text
cookies
```

W przypadku sesji Django przeglądarka przechowuje cookie zawierające identyfikator sesji.

Domyślna nazwa może wyglądać:

```text
sessionid
```

Ważne:

> Cookie sesyjne nie powinno zawierać hasła użytkownika.

Jest ono identyfikatorem pozwalającym serwerowi powiązać przeglądarkę z odpowiednią sesją.

---

# 38. Cookies w DevTools

Przy zalogowanym użytkowniku otwórz:

```text
F12
```

W zależności od przeglądarki znajdź sekcję typu:

```text
Application
Storage
Cookies
```

Dla:

```text
127.0.0.1
```

możemy zobaczyć m.in. cookies o nazwach podobnych do:

```text
sessionid
csrftoken
```

> [!IMPORTANT]
> Nie kopiuj i nie udostępniaj innym osobom wartości swoich cookies sesyjnych.
>
> Identyfikator aktywnej sesji może być informacją wrażliwą.

---

# 39. Co dzieje się przy wylogowaniu?

Po wykonaniu:

```text
POST /logout/
```

Django kończy sesję użytkownika.

Po odświeżeniu strony:

```django
user.is_authenticated
```

powinno być fałszywe.

Przy próbie wejścia na:

```text
/books/add/
```

zostaniemy ponownie skierowani do logowania.

---

# 40. CSRF — teraz trochę dokładniej

Od `lab11` używamy:

```django
{% csrf_token %}
```

w formularzach POST.

CSRF to atak, w którym obca strona próbuje nakłonić przeglądarkę zalogowanego użytkownika do wysłania niechcianego żądania do naszej aplikacji.

Przykładowo użytkownik jest zalogowany do:

```text
nasza-aplikacja.pl
```

i odwiedza złośliwą stronę.

Złośliwa strona próbuje wysłać:

```text
POST
```

do naszej aplikacji w imieniu użytkownika.

Token CSRF pomaga Django sprawdzić:

> czy żądanie formularza pochodzi z oczekiwanego źródła i posiada poprawny token.

---

# 41. Co się stanie bez `csrf_token`?

Zaloguj się jako bibliotekarz, aby mieć dostęp do formularza dodawania książki.

W tym formularzu POST usuń **tylko na chwilę**:

```django
{% csrf_token %}
```

Spróbuj wysłać formularz.

Django powinno odrzucić żądanie.

Po ćwiczeniu natychmiast przywróć:

```django
{% csrf_token %}
```

Nie wyłączamy ochrony CSRF w ustawieniach.

---

# 42. Kilka kodów HTTP, które już spotkaliśmy

Na początku kursu celowo nie omawialiśmy całej listy kodów odpowiedzi.

Teraz znamy już konkretne sytuacje, w których mają znaczenie.

## 200 — OK

Strona została poprawnie zwrócona.

Przykład:

```text
GET /books/
```

---

## 302 — Redirect

Serwer mówi przeglądarce:

> przejdź pod inny adres.

Spotkaliśmy to przy:

```python
redirect(...)
```

oraz przy:

```python
@login_required
```

---

## 403 — Forbidden

Serwer rozumie żądanie, ale odmawia jego wykonania.

Możemy spotkać taki kod np. przy problemach z ochroną CSRF albo braku odpowiednich uprawnień.

---

## 404 — Not Found

Zasób nie istnieje.

Przykład:

```text
/books/999999/
```

przy:

```python
get_object_or_404(...)
```

---

## 405 — Method Not Allowed

Adres istnieje, ale dana metoda HTTP nie jest obsługiwana.

Przykładowo niektóre widoki mogą akceptować:

```text
POST
```

dla konkretnej operacji, ale nie wykonywać jej dla:

```text
GET
```

---

# 43. Authentication to nie to samo co permissions

Na razie:

```python
@login_required
```

sprawdza jedynie:

> czy użytkownik jest zalogowany?

Nie sprawdza:

> czy jest właścicielem książki?

Nie sprawdza:

> czy jest administratorem?

Nie sprawdza:

> czy posiada konkretne uprawnienie?

To znaczy, że każdy zalogowany użytkownik naszej Biblioteki może teraz:

```text
dodawać
edytować
usuwać
```

To dopiero pierwszy etap naszego ćwiczenia. Teraz rozbudujemy kontrolę dostępu na podstawie grupy Bibliotekarz, którą przygotowaliśmy w panelu administratora.

Zwykły czytelnik będzie mógł tylko przeglądać dane, a bibliotekarz będzie mógł nimi także zarządzać.

---

# 44. `is_staff`

Django posiada m.in. informację:

```python
user.is_staff
```

Użytkownik oznaczony jako:

```text
Staff status
```

może logować się do panelu administratora Django (jeżeli konto jest również aktywne).

Samo `is_staff` nie nadaje wszystkich uprawnień do modeli. Nie jest też informacją o przynależności do konkretnej grupy.

Możemy to zobaczyć i zmieniać w:

```text
/admin/
```

W naszej Bibliotece bibliotekarz nie musi mieć dostępu do panelu administratora.

Dlatego konto:

```text
bibliotekarz1
```

ma `is_staff=False`, ale należy do grupy Bibliotekarz i otrzymuje od niej konkretne uprawnienia.

Inny użytkownik może mieć `is_staff=True`, ale nie posiadać uprawnień do edycji książek.

Nie utożsamiamy więc statusu staff z rolą bibliotekarza.

---

# 45. Przykład dodatkowej kontroli

Jeżeli chcielibyśmy pokazywać element interfejsu tylko użytkownikom `staff`, technicznie w szablonie moglibyśmy napisać:

```django
{% if user.is_staff %}

    <a
        class="button-link danger-link"
        href="{% url 'book_delete' book.id %}"
    >
        Usuń
    </a>

{% endif %}
```

Ten fragment jest wyłącznie przykładem sprawdzenia flagi `is_staff` — **nie wklejamy go do naszej Biblioteki**, ponieważ członkowie grupy Bibliotekarz nie muszą być użytkownikami staff.

Ale ponownie:

> samo ukrycie linku nie chroni backendu.

W prawdziwej aplikacji odpowiednie uprawnienie należy sprawdzać także w widoku.

Zamiast statusu staff użyjemy uprawnień modelu i grupy Bibliotekarz.

---

## 45.1. Sprawdzanie uprawnień użytkownika

Wróćmy do grupy, którą wcześniej utworzyliśmy w panelu administratora.

```text
Bibliotekarz
```

Użytkownik należący do tej grupy posiada m.in. uprawnienie:

```text
biblioteka.add_book
```

W Pythonie możemy sprawdzić, czy aktualny użytkownik je posiada:

```python
request.user.has_perm("biblioteka.add_book")
```

Wynik to:

```text
True
```

jeżeli użytkownik posiada to uprawnienie, lub:

```text
False
```

jeżeli go nie posiada.

Nie musimy sprawdzać, czy uprawnienie zostało nadane użytkownikowi bezpośrednio, czy otrzymał je dzięki przynależności do grupy.

Django zajmuje się tym za nas.

Możemy również sprawdzić samą przynależność do grupy:

```python
request.user.groups.filter(
    name="Bibliotekarz",
).exists()
```

Taki zapis odpowiada na pytanie:

> Czy użytkownik należy do grupy o nazwie Bibliotekarz?

Nie jest to jednak to samo pytanie co:

> Czy użytkownik może dodać książkę?

W widokach naszej Biblioteki będziemy sprawdzać konkretne uprawnienia, a nie nazwę grupy.

Dzięki temu w przyszłości możemy np. utworzyć grupę:

```text
Redaktor
```

która może dodawać i edytować książki, ale nie może ich usuwać.

Jeżeli otrzyma odpowiednie uprawnienia, korzystając z tego samego kodu widoków, nie będziemy musieli dopisywać kolejnych warunków sprawdzających nazwy grup.

---

## 45.2. Dekorator `permission_required`

Django dostarcza drugi dekorator:

```python
@permission_required
```

Pozwala on wymagać konkretnego uprawnienia przed wykonaniem funkcji widoku.

Wykorzystaliśmy go już przy rejestracji, a teraz dodamy go w widokach katalogu.

W:

```text
biblioteka/views.py
```

upewnij się, że masz import:

```python
from django.contrib.auth.decorators import login_required, permission_required
```

Przypomnijmy, że wcześniej nad widokiem dodawania książki mieliśmy:

```python
@login_required
def book_add(request):
    ...
```

Teraz rozbudujemy ten zapis:

```python
@login_required
@permission_required(
    "biblioteka.add_book",
    raise_exception=True,
)
def book_add(request):
    ...
```

Wartość:

```python
"biblioteka.add_book"
```

oznacza wymagane uprawnienie.

Parametr:

```python
raise_exception=True
```

powoduje, że zalogowany użytkownik, który nie posiada uprawnienia, otrzyma odmowę dostępu (**403 Forbidden**) zamiast ponownego przekierowania do logowania.

Kolejność dekoratorów jest istotna.

```text
żądanie użytkownika
       |
       v
czy użytkownik jest zalogowany?
       |
       +-- NIE --> strona logowania
       |
       TAK
       |
       v
czy użytkownik posiada wymagane uprawnienie?
       |
       +-- NIE --> odmowa dostępu (403)
       |
       TAK
       |
       v
wykonanie funkcji widoku
```

Prześledźmy trzy sytuacje.

**Gość** wpisuje w przeglądarce:

```text
/books/add/
```

Pierwszy dekorator wykryje, że użytkownik nie jest zalogowany. Django przekieruje go na stronę logowania.

**Czytelnik** wpisuje ten sam adres.

Pierwszy dekorator przepuści go, bo użytkownik jest zalogowany.
Drugi dekorator zatrzyma go, bo nie posiada uprawnienia `biblioteka.add_book`.

**Bibliotekarz** wpisuje ten sam adres.

Posiada aktywną sesję oraz uprawnienie otrzymane dzięki grupie Bibliotekarz. Oba sprawdzenia zakończą się poprawnie i Django wyświetli formularz dodawania książki.

> [!IMPORTANT]
> Dekoratory sprawdzają dostęp do całego widoku, a nie wyłącznie do wyświetlenia formularza.
>
> Osoba bez uprawnień nie może ani wyświetlić formularza, ani wykonać operacji dodawania, edycji lub usuwania poprzez samodzielnie wysłane żądanie POST.

---

## 45.3. Uprawnienia do pozostałych operacji CRUD

Dla każdego widoku zmieniającego dane potrzebujemy odpowiedniego uprawnienia.

| Widok | Wymagane uprawnienie |
|---|---|
| `book_add` | `biblioteka.add_book` |
| `book_edit` | `biblioteka.change_book` |
| `book_delete` | `biblioteka.delete_book` |
| `author_add` | `biblioteka.add_author` |
| `author_edit` | `biblioteka.change_author` |
| `author_delete` | `biblioteka.delete_author` oraz `biblioteka.delete_book` |

W przypadku usuwania autora pamiętamy o zależności:

```python
on_delete=models.CASCADE
```

Usunięcie autora spowoduje również usunięcie jego książek. Dlatego w naszym przykładzie wymagamy zarówno uprawnienia do usunięcia autora, jak i książek. Dekorator `permission_required` może przyjąć krotkę uprawnień — wszystkie muszą być spełnione.

Każdy z tych widoków nadal posiada również:

```python
@login_required
```

Dla widoków odczytu:

```text
book_list
book_detail
author_list
author_detail
```

pozostawiamy wyłącznie `@login_required`, ponieważ każdy zalogowany użytkownik powinien móc przeglądać katalog. Uprawnienia `view_book` i `view_author` istnieją w Django, ale nie wymagamy ich osobno w tych widokach przy przyjętej polityce dostępu.

---

## 45.4. Sprawdzanie uprawnień w szablonach

Dotychczas sprawdzaliśmy m.in.:

```django
{% if user.is_authenticated %}
```

co odpowiada pytaniu:

> Czy użytkownik jest zalogowany?

Teraz chcemy sprawdzić:

> Czy użytkownik ma konkretne uprawnienie?

W szablonach Django mamy dostęp do:

```django
perms
```

Przykładowy warunek:

```django
{% if perms.biblioteka.add_book %}

    <p>
        Możesz dodawać książki.
    </p>

{% endif %}
```

Jest to odpowiednik sprawdzania:

```python
request.user.has_perm("biblioteka.add_book")
```

w Pythonie.

Zwróć uwagę, że w szablonie zapisujemy:

```django
perms.biblioteka.add_book
```

bez wywoływania funkcji `has_perm()`.

To pozwala dostosować interfejs do rzeczywistych uprawnień użytkownika.

---

## 45.5. Zmieniamy przycisk dodawania książki

W:

```text
book_list.html
```

w części poświęconej ukrywaniu przycisków użyliśmy:

```django
{% if user.is_authenticated %}
```

To nie wystarczy, ponieważ zwykły czytelnik również jest zalogowany.

Zastąp poprzedni blok dodawania książki:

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

Teraz przycisk zobaczy użytkownik posiadający uprawnienie do dodawania książek.

---

## 45.6. Zmieniamy przyciski na liście książek

Przypomnijmy, że na początku laboratorium dodaliśmy przyciski akcji w kartach książek.

W:

```text
book_list.html
```

wewnątrz pętli wyświetlającej książki zastąp dotychczasowy blok `card-actions`:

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

Przycisk Szczegóły pozostawiliśmy poza warunkami dotyczącymi uprawnień do modyfikacji danych.

Każda osoba mogąca wejść na listę książek jest zalogowana i zgodnie z naszą polityką może również otworzyć szczegóły.

---

## 45.7. Zmieniamy przyciski w szczegółach książki

W:

```text
book_detail.html
```

zastąp poprzedni blok edycji i usuwania (oparty o `user.is_authenticated`):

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

Pozostałą treść strony i przycisk powrotu do listy pozostaw bez zmian.

---

## 45.8. Przyciski dotyczące autorów

Analogicznie w:

```text
author_list.html
```

zastąp przycisk dodawania autora:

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

Jeżeli w kartach autorów mamy przyciski akcji, wewnątrz pętli po autorach ich blok powinien wyglądać następująco:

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

zastąp przyciski edycji i usuwania:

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

W przypadku usuwania autora sprawdzamy oba uprawnienia, tak jak w widoku, ze względu na usuwanie powiązanych książek.

Sprawdź też, czy w innych szablonach (np. na stronie głównej lub przy liście książek danego autora) nie pozostawiłeś niezabezpieczonych przycisków dodawania, edycji lub usuwania.

Jeżeli takie elementy istnieją, zastosuj odpowiedni warunek `perms`, identyczny jak w przykładach powyżej.

Pamiętaj:

```text
perms w szablonie
= dostosowanie wyglądu interfejsu

permission_required w widoku
= rzeczywista kontrola dostępu
```

W kolejnych częściach znajduje się pełny kod zabezpieczonych funkcji widoków, który musimy jeszcze wprowadzić, aby backend odpowiadał nowemu interfejsowi.

---

# 46. Pełny fragment importów `views.py`

Po dzisiejszych zmianach początek:

```text
biblioteka/views.py
```

może wyglądać:

```python
from django.contrib.auth.decorators import login_required, permission_required
from django.contrib.auth.forms import UserCreationForm
from django.db.models import Q
from django.shortcuts import get_object_or_404, redirect, render

from .forms import AuthorForm, BookForm
from .models import Author, Book
```

Jeżeli nie wykorzystywałeś:

```python
Q
```

możesz pominąć ten import.

---

# 47. Fragment widoków z kontrolą dostępu

W pliku `biblioteka/views.py` zastąp dotychczasowe funkcje `book_add`, `book_edit` oraz `book_delete` poniższymi wersjami.

Nie usuwaj pozostałych funkcji widoków, w szczególności list, szczegółów i wyszukiwania z poprzednich laboratoriów.

Przykład:

```python
@login_required
@permission_required("biblioteka.add_book", raise_exception=True)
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


@login_required
@permission_required("biblioteka.change_book", raise_exception=True)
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

---

## 47.1. Widoki autorów z kontrolą dostępu

Analogicznie zmieniamy widoki obsługujące autorów.

W:

```text
biblioteka/views.py
```

zastąp istniejące funkcje `author_add`, `author_edit` i `author_delete`:

```python
@login_required
@permission_required("biblioteka.add_author", raise_exception=True)
def author_add(request):

    if request.method == "POST":
        form = AuthorForm(
            request.POST,
        )

        if form.is_valid():
            author = form.save()

            return redirect(
                "author_detail",
                author_id=author.id,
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


@login_required
@permission_required("biblioteka.change_author", raise_exception=True)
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


@login_required
@permission_required(
    ("biblioteka.delete_author", "biblioteka.delete_book"),
    raise_exception=True,
)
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

Zwróć uwagę, że ciało funkcji nadal realizuje wcześniej poznane operacje formularzy i CRUD.

Zmiany dotyczą przede wszystkim dodatkowych sprawdzeń przed uruchomieniem funkcji. Dzięki temu nie musimy przebudowywać całej aplikacji, aby uzyskać kontrolę dostępu.

## 47.2. Podsumowanie zabezpieczeń widoków

Upewnij się, że zastąpiłeś stare wersje funkcji, a nie dopisałeś drugich funkcji o tej samej nazwie.

Po zakończeniu laboratorium nasze widoki powinny mieć następujące wymagania:

| Widok | Zabezpieczenie |
|---|---|
| `home` | brak — publiczna strona główna |
| `book_list` | `login_required` |
| `book_detail` | `login_required` |
| `author_list` | `login_required` |
| `author_detail` | `login_required` |
| `about` | `login_required` |
| `contact` | `login_required` |
| `book_add` | logowanie + uprawnienie `add_book` |
| `book_edit` | logowanie + uprawnienie `change_book` |
| `book_delete` | logowanie + uprawnienie `delete_book` |
| `author_add` | logowanie + uprawnienie `add_author` |
| `author_edit` | logowanie + uprawnienie `change_author` |
| `author_delete` | logowanie + uprawnienia `delete_author` i `delete_book` |
| `register` | logowanie + uprawnienie `auth.add_user` |

---

# 48. Fragment routingu po laboratorium

W:

```text
biblioteka/urls.py
```

mamy m.in. poniższy fragment. Pozostałe istniejące adresy książek, autorów, strony głównej i stron informacyjnych pozostawiamy w liście `urlpatterns`.

```python
from django.contrib.auth import views as auth_views
from django.contrib.auth.decorators import login_required
from django.urls import path

from . import views


urlpatterns = [
    path(
        "login/",
        auth_views.LoginView.as_view(
            template_name="registration/login.html",
        ),
        name="login",
    ),

    path(
        "logout/",
        login_required(auth_views.LogoutView.as_view()),
        name="logout",
    ),

    path(
        "register/",
        views.register,
        name="register",
    ),

    # pozostałe adresy aplikacji...
]
```

---

# 49. Widok rejestracji — pełna wersja

```python
@login_required
@permission_required("auth.add_user", raise_exception=True)
def register(request):
    if request.method == "POST":
        form = UserCreationForm(
            request.POST,
        )

        if form.is_valid():
            form.save()

            return redirect(
                "home",
            )

    else:
        form = UserCreationForm()

    context = {
        "form": form,
    }

    return render(
        request,
        "registration/register.html",
        context,
    )
```

Zastosowaliśmy tutaj:

```python
@login_required
@permission_required("auth.add_user", raise_exception=True)
```

ponieważ konto nowego czytelnika musi być utworzone przez osobę posiadającą odpowiednie uprawnienie. Po utworzeniu konta bibliotekarz pozostaje zalogowany jako dotychczasowy użytkownik.

---

# 50. Proponowana polityka dostępu Biblioteki

Na koniec przyjmujemy:

| Operacja | Niezalogowany (gość) | Zalogowany (czytelnik) | Bibliotekarz |
|---|---:|---:|---:|
| Strona główna | Tak | Tak | Tak |
| Logowanie | Tak | Tak | Tak |
| Wylogowanie | Nie | Tak | Tak |
| Lista książek | Nie | Tak | Tak |
| Szczegóły książki | Nie | Tak | Tak |
| Lista autorów | Nie | Tak | Tak |
| Szczegóły autora | Nie | Tak | Tak |
| O nas i Kontakt | Nie | Tak | Tak |
| Dodawanie książek i autorów | Nie | Nie | Tak |
| Edycja książek i autorów | Nie | Nie | Tak |
| Usuwanie książek i autorów | Nie | Nie | Tak |
| Tworzenie kont czytelników | Nie | Nie | Tak |

To stosunkowo prosty model, ale pokazuje różnicę między uwierzytelnianiem i rzeczywistą autoryzacją.

Uprawnienia nie wynikają bezpośrednio z nazwy użytkownika.

Nie sprawdzamy też, czy jest administratorem Django.

Odpowiednie prawa do operacji wynikają z tej grupy i jej przypisanych uprawnień:

```text
Bibliotekarz
```

W bardziej rozbudowanej aplikacji moglibyśmy mieć:

```text
właścicieli danych
role
grupy
permissions
pracowników
administratorów
```

Na przykład w aplikacji do organizowania zadań uprawnienie do edycji zadania może zależeć również od tego, kto jest jego właścicielem.

W naszej Bibliotece bibliotekarz może zarządzać całym katalogiem, niezależnie od tego, kto dodał daną książkę.

---

# 51. Test kontroli dostępu

Wykonaj test krok po kroku.

Przygotowaliśmy wcześniej dwa zwykłe konta użytkowników:

```text
czytelnik1
bibliotekarz1
```

Do poniższych testów nie wykorzystuj superusera.

Jeżeli w poprzedniej części zajęć korzystałeś z panelu administratora, wyloguj się z niego albo otwórz aplikację w osobnym oknie prywatnym.

---

## 1. Wyloguj się

Wejdź na stronę główną:

```text
/
```

Powinieneś widzieć zaproszenie do zalogowania, ale nie dane katalogu.

W menu powinny znajdować się tylko odnośniki do strony głównej oraz logowania.

Spróbuj wejść na:

```text
/books/
/authors/
```

Powinno nastąpić przekierowanie do logowania.

---

## 2. Wejdź na:

```text
/books/add/
```

Powinno nastąpić przekierowanie do logowania.

Możemy otrzymać adres podobny do:

```text
/login/?next=/books/add/
```

---

## 3. Zaloguj się jako czytelnik

Wprowadź dane:

```text
czytelnik1
```

Po poprawnym logowaniu Django spróbuje otworzyć adres wskazany w parametrze `next`.

Tym razem nie przejdziemy do formularza dodawania. Zobaczymy:

```text
403 Forbidden
```

Użytkownik jest zalogowany, ale nie ma odpowiedniego uprawnienia.

Wróć na:

```text
/books/
/authors/
```

Czytelnik nadal może przeglądać listy i strony szczegółów, ale nie powinien widzieć przycisków:

```text
Dodaj
Edytuj
Usuń
Utwórz konto czytelnika
```

---

## 4. Sprawdź ręcznie adresy operacji CRUD

Wpisz w przeglądarce:

```text
/books/add/
/books/1/edit/
/books/1/delete/
/authors/add/
/authors/1/edit/
/authors/1/delete/
/register/
```

Identyfikator `1` zastąp rzeczywistym identyfikatorem istniejącej książki lub autora, jeśli korzystasz z innego numeru.

Dla czytelnika każda z tych operacji powinna spowodować odmowę dostępu.

To pokazuje, że ukrycie przycisków jest jedynie dodatkiem — za ochronę odpowiadają dekoratory.

---

## 5. Wyloguj się i zaloguj jako bibliotekarz

Zaloguj się kontem:

```text
bibliotekarz1
```

Sprawdź ponownie listy książek i autorów.

Przyciski dodawania, edycji oraz usuwania powinny być widoczne.

Utwórz nowego testowego autora i dodaj przypisaną do niego książkę.

Następnie:

1. Zmień dane książki.
2. Zmień dane autora.
3. Usuń testową książkę.
4. Usuń testowego autora.
5. Otwórz formularz tworzenia kont czytelników.

Nie usuwaj danych, które chcesz wykorzystać na następnych zajęciach.

---

## 6. Wyloguj się ponownie

Spróbuj ręcznie wpisać:

```text
/books/
/books/1/edit/
```

Powinno nastąpić przekierowanie do logowania, ponieważ zakończyliśmy sesję.

---

## 7. Sprawdzamy znaczenie grup i uprawnień

Wcześniej utworzyliśmy grupę Bibliotekarz.

Zobaczmy, co stanie się, jeżeli zmienimy jej uprawnienia.

W osobnym oknie (zalogowany jako superuser) wejdź do:

```text
/admin/
```

Otwórz sekcję:

```text
Groups
```

i wybierz:

```text
Bibliotekarz
```

W uprawnieniach grupy usuń tymczasowo:

```text
Can add book
```

Zapisz grupę.

W oknie aplikacji zaloguj się kontem `bibliotekarz1` albo, jeśli jest już zalogowane, odśwież stronę z listą książek.

Sprawdź:

- dostęp do przeglądania książek,
- możliwość edytowania książek,
- widoczność przycisku dodawania,
- bezpośrednie wejście na `/books/add/`.

Przycisk dodawania książek powinien zniknąć, a wejście na chroniony widok powinno spowodować odmowę dostępu.

Następnie przywróć grupie:

```text
Can add book
```

Zapisz grupę i ponownie odśwież listę książek.

Dodawanie powinno być znowu dostępne.

> Nie zmieniliśmy ani jednej linijki kodu Python i ani jednej linijki HTML. Zmieniliśmy tylko uprawnienia przypisane grupie.

Po wykonaniu ćwiczenia upewnij się, że grupa Bibliotekarz ponownie posiada wszystkie uprawnienia opisane w sekcji 6.3.

---

## 8. Podsumowanie wyników testów

| Adres / operacja | Gość | Czytelnik | Bibliotekarz |
|---|---|---|---|
| `/` | Działa | Działa | Działa |
| `/books/` i `/authors/` | Logowanie | Działa | Działa |
| Szczegóły książki i autora | Logowanie | Działa | Działa |
| `/books/add/` i `/authors/add/` | Logowanie | 403 | Działa |
| Edycja istniejącej książki i autora | Logowanie | 403 | Działa |
| Usunięcie istniejącej książki i autora | Logowanie | 403 | Działa |
| `/about/` i `/contact/` | Logowanie | Działa | Działa |
| `/register/` | Logowanie | 403 | Działa |

---

# 52. Sprawdzamy cookies i sesję

Przy zalogowanym użytkowniku:

1. otwórz DevTools,
2. znajdź Cookies / Storage,
3. odszukaj `sessionid`,
4. zapamiętaj, że **nie interesuje nas jego konkretna wartość**,
5. wyloguj się,
6. sprawdź ponownie stan cookies,
7. spróbuj wejść na chroniony widok.

Celem nie jest analizowanie kryptografii.

Celem jest połączenie pojęć:

```text
login
session
cookie
request.user
logout
```

---

# 53. Sprawdzamy projekt

Uruchom:

```bash
python manage.py check
```

Sprawdź:

```text
/
/login/
/register/
/books/
/books/add/
```

Sprawdź również:

- logowanie poprawnymi danymi,
- logowanie błędnym hasłem,
- tworzenie nowego konta czytelnika jako bibliotekarz,
- odmowę dostępu do tworzenia konta dla czytelnika,
- wylogowanie,
- wejście na chronione strony bez logowania,
- przeglądanie katalogu jako czytelnik,
- odmowę dostępu do operacji zmieniających dane jako czytelnik,
- pełny CRUD jako bibliotekarz,
- odebranie i przywrócenie uprawnienia grupie Bibliotekarz.

---

# 54. Zapisujemy zmiany w Git

Pamiętaj, że grupy i konta zapisane są w lokalnej bazie, a nie w kodzie aplikacji. Nie dodawaj do publicznego repozytorium bazy zawierającej konta użytkowników, haseł ani środowiska wirtualnego.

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
git commit -m "Dodanie użytkowników i kontroli dostępu"
```

Wyślij:

```bash
git push
```

---

# 55. Zadania do samodzielnego przećwiczenia

Zadania są **nieobowiązkowe**.

Przykładowe rozwiązania zostaną pokazane na początku następnego laboratorium.

---

## Zadanie 1 — powitanie użytkownika

Na stronie głównej dodaj:

```text
Witaj, username!
```

wyłącznie dla zalogowanego użytkownika.

Dla niezalogowanego użytkownika wyświetl:

```text
Zaloguj się, aby móc przeglądać książki i autorów.
```

Wykorzystaj:

```django
{% if user.is_authenticated %}
```

---

## Zadanie 2 — ograniczenie przycisków

Upewnij się, że zwykły zalogowany użytkownik (czytelnik) nie widzi:

```text
Dodaj
Edytuj
Usuń
```

na stronach książek i autorów.

Sprawdź również ewentualne skróty do tych operacji na stronie głównej.

Następnie ręcznie wpisz adres:

```text
/books/1/edit/
```

i sprawdź, czy ochrona backendu nadal działa.

---

## Zadanie 3 — nowa grupa Redaktor

Rozbuduj system uprawnień o dodatkową grupę:

```text
Redaktor
```

Użytkownik należący do tej grupy powinien móc:

```text
przeglądać książki i autorów
dodawać książki i autorów
edytować książki i autorów
```

ale nie powinien móc:

```text
usuwać książek i autorów
tworzyć kont nowych użytkowników
```

Utwórz grupę w panelu administratora i przypisz do niej odpowiednie uprawnienia.

Utwórz konto testowe i przypisz je wyłącznie do grupy:

```text
Redaktor
```

Nie nadaj temu kontu statusu staff ani superuser.

Porównaj wygląd strony oraz dostęp do operacji dla trzech kont:

```text
czytelnik
redaktor
bibliotekarz
```

Sprawdź także, czy redaktor, który wpisze bezpośrednio adres usuwania książki lub autora, otrzyma odmowę dostępu.

> Nie musisz zmieniać kodu Python ani HTML. Sprawdź, czy samo nadanie właściwych uprawnień grupie wystarczy.

---

## Zadanie 4 — informacja o braku uprawnień

Dodaj na stronie szczegółów książki tekst:

```text
Nie posiadasz uprawnień do edycji tej książki.
```

widoczny dla zalogowanego użytkownika, który nie posiada uprawnienia:

```django
perms.biblioteka.change_book
```

Na stronie głównej, w części dostępnej dla niezalogowanego użytkownika, możesz również umieścić tekst:

```text
Zaloguj się, aby przeglądać katalog.
```

Tekst:

```text
Zaloguj się
```

powinien prowadzić do:

```django
{% url 'login' %}
```

---

## Zadanie 5 — polityka bezpieczeństwa własnego projektu

Dla projektu zaliczeniowego przygotuj prostą tabelę:

```text
Operacja
Kto może ją wykonać?
```

Przykład:

```text
Lista zadań
-> każdy zalogowany użytkownik

Szczegóły zadania
-> właściciel

Dodawanie zadania
-> zalogowany użytkownik

Edycja
-> właściciel

Usuwanie
-> właściciel
```

Jeżeli projekt nie wymaga kont użytkowników dla wszystkich funkcji, zaplanuj prostszy model.

Najważniejsze jest świadome określenie:

```text
kto ma dostęp do jakich operacji
```

---

# 56. Co dalej?

Mamy już:

```text
frontend
Django
routing
templates
modele
bazę danych
ORM
formularze
CRUD
użytkowników
logowanie
grupy
uprawnienia
kontrolę dostępu
podstawy bezpieczeństwa
```

Na następnym laboratorium zobaczymy inny sposób udostępniania danych:

```text
REST API
```

Nie będzie ono obowiązkowym elementem projektu zaliczeniowego.

Chodzi przede wszystkim o zrozumienie różnicy pomiędzy:

```text
widokiem HTML dla człowieka
```

a:

```text
API zwracającym dane dla innej aplikacji
```

Zobaczymy m.in.:

```text
JSON
endpoint
GET
POST
```

i przygotujemy bardzo prosty interfejs API dla książek.

Przy tworzeniu API będziemy pamiętali o naszej polityce dostępu — zabezpieczenia widoków HTML nie zabezpieczają automatycznie oddzielnych endpointów API.

Będzie to ostatni nowy większy temat przed pracą projektową.
