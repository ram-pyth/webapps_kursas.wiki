## Įžanga, projekto, aplikacijos kūrimas, failų sistema

Django – populiariausias Python web karkasas (*framework*), skirtas greitam saugių ir lengvai plečiamų svetainių kūrimui. 
Pagrindinis jo privalumas – *„batteries included“* principas: Django jau turi integruotą administratoriaus panelę, 
vartotojų valdymą ir apsaugą nuo dažniausių atakų.

### 1. Diegimas ir projekto kūrimas

Visų pirma terminale (PyCharm programoje `Alt+F12`) įdiegiame Django (5-ąją versiją):

```cmd
python -m pip install "Django<6"
```

Pirmą kartą naudodami Django, turėsite pasirūpinti pradinio karkaso inicijavimu (*initial setup*). 
<br>Komandos formatas - `python -m django startproject <projekto_pavadinimas> .`<br>

Taškas (`.`) pabaigoje reiškia, kad projektas kuriamas tiesiai dabar aktyviame aplanke (nesukuriant papildomo 
įdėtojo aplanko). Sekanti komanda sukurs projektą pavadinimu `mysite`:

```cmd
python -m django startproject mysite .
```

Konsolėje nieko neįvyko, tačiau atkreipkite dėmesį, kad aplanke atsirado valdymo failas ir projekto katalogas `mysite`:

![](MDs1/failai.png)

* `manage.py` – pagrindinis komandinės eilutės failas, per jį projektui siųsime komandas (serverio paleidimui, duomenų bazės migracijoms ir t. t.).
* `mysite/settings.py` – pagrindinis projekto nustatymų failas.
* `mysite/urls.py` – maršrutizatorius, jame surašomi svetainės URL adresai (*endpoints*).
* `mysite/asgi.py` ir `wsgi.py` – failai, naudojami talpinant paruoštą projektą į Linux serverį.
* `mysite/__init__.py` – tuščias failas, nurodantis Python, kad aplankas `mysite` yra paketas(package).

Mūsų projektas jau veikia lokaliame vystymo (*development*) serveryje. Pirmą kartą panaudokime `manage.py`:

```cmd
python manage.py runserver
```

Atsidarę naršyklėje `http://127.0.0.1:8000`, išvysite pradinį Django langą:

![](MDs1/rocket.png)

---

### 2. Aplikacijos (*app*) pavadinimu "library_app" kūrimas

Vienas iš Django ypatumų – didesnė failų struktūra, nes vienas projektas gali turėti daug atskirų aplikacijų (*apps*). 
Sukurkime pirmąją aplikaciją `library_app`, 
<br>komandos formatas - `python manage.py startapp <aplikacijos_pavadinimas>`<br>:

```cmd
python manage.py startapp library_app
```

Failų struktūra dabar atrodo taip:

![](MDs1/tree2.png)

**1. Užregistruojame aplikaciją.** Kad ateityje naudojami įrankiai atpažintų mūsų aplikaciją, įrašome 
ją į `mysite/settings.py`:

```python
INSTALLED_APPS = [
    'library_app',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

**2. Sukuriame rodinį (*view*).** Faile `library_app/views.py` sukuriame funkciją, kuri grąžins atsakymą naršyklei:

```python
from django.http import HttpResponse

def index(request):
    return HttpResponse("Labas, pasauli!")
```

**3. Susiejame maršrutus (URLs).** Kataloge `library_app/` sukuriame naują failą `urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

Į sąrašą `urlpatterns` dedame funkciją `path`, kurios parametruose nurodome:

* `''` (tuščias kabutes) – atsakymą gausime šios aplikacijos pradiniame hosto adrese (*endpoint'e*).
* `views.index` – nurodome funkciją `index` iš failo `views.py`, kuri apdoros užklausą.
* `name='index'` – suteikiame unikalų pavadinimą šiam adresui (ateityje tai bus naudinga sudarant nuorodas šablonuose).

**4. Prijungiame aplikacijos maršrutus prie projekto.** Faile `mysite/urls.py` įrašome:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('library_app.urls')),
]
```

> **💡 Kodėl čia naudojame kabutes (`'library_app.urls'`), o ne `import library_app.urls`?**
> Iš pirmo žvilgsnio gali pasirodyti keista, kad kelius iki failų rašome kaip paprastą tekstą (*string*). 
> Tačiau Django šias eilutes supranta kaip **Python modulių adresus** – taškas reiškia perėjimą į vidinį aplanką 
> ar failą (`library_app/urls.py` → `'library_app.urls'`).\
> Užuot importavęs viską iš karto, Django pasižymi šiuos adresus ir saugiai užkrauna failus tik tada, kai ateina jų eilė.


Paleidus serverį (`python manage.py runserver`) ir užėjus į `http://127.0.0.1:8000`, pamatysite mūsų tekstą:

![](MDs1/hello_world.png)

O nuėjus į `http://127.0.0.1:8000/admin` – vieną iš *„batteries included“* komponentų, integruotą administratoriaus svetainę:

![](MDs1/admin.png)

---

### 3. HTML šablono (*template*) prijungimas

Vietoj paprasto teksto atvaizduokime pilną HTML puslapį. Aplanke `library_app/` sukuriame katalogą `templates/`, o jame – failą `index.html`:

```html
<!DOCTYPE html>
<html lang="lt">
<head>
    <meta charset="UTF-8">
    <title>Mūsų biblioteka</title>
</head>
<body>
    <h1>Mūsų biblioteka</h1>
    <p>Sveiki atvykę į mūsų bibliotekos svetainę!</p>
</body>
</html>
```

Atnaujiname `library_app/views.py`, kad vietoj `HttpResponse` grąžintų šį HTML šabloną:

```python
from django.shortcuts import render

def index(request):
    return render(request, template_name='index.html')
```

---

## Užduotis

Pradėti kurti Django tęstinę užduotį:
* Sukurti naują Django projektą su appsu `autoservice_app`.
* Jame sukurti statinį puslapį `index.html` su norimu tekstu ir dizainu ;)
