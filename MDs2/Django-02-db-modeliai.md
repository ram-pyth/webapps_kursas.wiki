# Rajono biblioteka

Vystysime Django web aplikacijos projektą su duomenų baze, skirtą bibliotekos verslo procesui. Duomenų bazėje saugosime bibliotekos darbui reikalingus objektus. Tai bus autoriai, knygos, knygų egzemplioriai, vartotojai, vartotojų komentarai ir taip toliau. Aplikacija leis vartotojams prisiregistruoti, palikti komentarus, peržiūrėti bibliotekos turimas knygas ir daugiau.

Dizainas nėra šio Django kurso akcentas, todėl jis bus minimalistinis. Projekto vystymo eigoje bus prijungtas standartiniam dizainui skirtas Bootstrap CSS karkasas.

Projektas yra orientuotas į mokymosi ir Django pažinimo procesą, todėl bus parodyta keletas būdų tam pačiam rezultatui pasiekti.
Aplikacijos duomenų bazės schema:

![](MDs2/db_schema.png)

> ⚠️**DĖMESIO, DUOMENŲ BAZĖS MIGRACIJOS**
>
> Šioje paskaitoje modeliuosime duomenų bazės lenteles ir kursime Django ORM modelius. Parašius modelių klases arba jas pakeitus, būtina atlikti **migraciją**, kad pakeitimai būtų pritaikyti duomenų bazėje.
>
> Migracijoms naudojamos dvi komandos:
>
> ```bash
> python manage.py makemigrations
> python manage.py migrate
> ```
>
> - `makemigrations` – sukuria migracijų failus pagal modelių pakeitimus.
> - `migrate` – pritaiko migracijas duomenų bazei.
>
> **Kad modelius matytume Django administravimo svetainėje:**
>
> 1. Sukurkite administratoriaus paskyrą:
>    ```bash
>    python manage.py createsuperuser
>    ```
> 2. Užregistruokite modelių klases aplikacijos `admin.py` faile.
> 3. Paleiskite serverį ir prisijunkite prie `/admin/` naudodami administratoriaus paskyrą.

# Modeliai

Duomenų bazės modeliui imsime paprastą bibliotekos duomenų bazės pavyzdį, turintį visus reliacinius ryšius.

Django turi nuosavą ORM sistemą, kuri skiriasi nuo SQLAlchemy. 

Kiekviena Django modelio klasė aprašo SQL duomenų bazės lentelę.
Iš klasės pavadinimo Django sudaro lentelės pavadinimą.
Klasės atributai tampa lentelės stulpeliais, Field tipas
(CharField, IntegerField ir kt.) nurodo duomenų tipą.
id stulpelis(Integer tipo) kuriamas automatiškai, jeigu jis nenurodytas.

Django sukuria arba atnaujina atitinkamą duomenų bazės lentelės struktūrą pagal modelius ir migracijas.

Savo aplikacijos modelius kursime library_app/models.py faile. Pradėkime nuo tėvinių lentelių.
Pridėkime modelį Author: 
```python
from django.db import models

class Author(models.Model):
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)

    def __str__(self):
        return f"{self.first_name} {self.last_name}"
```
* Importavome modelių paketą (import models).
* Sukūrėme klasę paveldinčią iš *(models.Model)*.
* Nurodėme, kad stulpelių first_name ir last_name duomenų tipas bus iki 100 simbolių string'as.
* def __str__ nurodėme, kaip reprezentuosis modelis.

Pridėkime modelį Genre: 
```python
class Genre(models.Model):
    name = models.CharField(verbose_name="Žanras", max_length=20)

    def __str__(self):
        return self.name
```
* Panaudojome papildomą parametrą verbose_name, jis naudojamas admininstratoriaus svetainėje ir formose.

Pridėkime knygos modelį, klasę Book:
```python
class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.ForeignKey(to=Author, on_delete=models.SET_NULL, null=True, blank=True)
    summary = models.TextField(max_length=1000, help_text='Short Book Description')
    isbn = models.CharField(max_length=13)
    genre = models.ManyToManyField(to=Genre)

    def __str__(self):
        return self.title
```

Modelis iš esmės pats save aprašantis. Į ką reikėtų atkreipti dėmesį:

* author lauko parametruose *on_delete=models.SET_NULL* reiškia, kad ištrynus autorių, knygą neišsitrins, vietoje autoriaus bus nustatytas NULL laukas.
* *null=True* - leidžia duomenų bazėje nurodyti *NULL* reikšmę.
* *blank=True* -  leidžia lauką palikti neužpildytą Django formose ir validacijos metu.

Sukurkime dar vieną, atskirų knygos kopijų (egzempliorių), modelį:

```python
import uuid

class BookInstance(models.Model):
    uuid = models.UUIDField(default=uuid.uuid4)
    book = models.ForeignKey(to=Book, on_delete=models.SET_NULL, null=True, blank=True)
    due_back = models.DateField(verbose_name="Available On", null=True, blank=True)

    LOAN_STATUS = (
        ('d', 'Administered'),
        ('t', 'Taken'),
        ('a', 'Available'),
        ('r', 'Reserved'),
    )

    status = models.CharField(verbose_name="Status", max_length=1, choices=LOAN_STATUS, blank=True, default="d")

    def __str__(self):
        return str(self.uuid)
```

UUIDField generuos unikalų identifikacinį numerį, pvz. 81afcd8c-7544-4c0e-b2df-838c0c8c3446.

Jau turime keletą duomenų bazės modelių, taip pat django jau susikūrė keletą lentelių vidiniam vartojimui, todėl reikia paleisti migracijas:

```cmd
python manage.py makemigrations
python manage.py migrate
```

# Administratoriaus svetainė

Dabar, kai jau numigravome mūsų ilgai ruoštus duomenų bazės modelius, užregistruokime juos administratoriaus svetainėje. Atsidarykime admin.py ir pridėkime:

```python
from .models import Author, Genre, Book, BookInstance

admin.site.register(Book)
admin.site.register(Author)
admin.site.register(Genre)
admin.site.register(BookInstance)
```

Susikurkime supervartotoją (prisijungimas administratoriui) jei dar nesukūrėme:

```cmd
python manage.py createsuperuser
```

PAPILDOMAI:
Kad programa teisingai fiksuotų laiką, galime nustatyti laiko zoną faile settings.py:
```python
# TIME_ZONE = 'UTC'
TIME_ZONE = "Europe/Vilnius"

# USE_TZ = True
USE_TZ = False
```
Prisijunkime prie 127.0.0.1:8000/admin ir susiveskime po keletą objektų!

## Užduotis
Tęsti kurti Django užduotį – Autoservisas:
* Sukurti duomenų bazės schemą, pasitikrinti pas dėstytoją
* Sukurti visus modelius(klases) pagal sukurtą DB schemą
* Admin puslapyje sukurti meniu punktus visiems sukurtiems modeliams
* Susikurti superuser vartotoją, prisijungti ir išbandyti įrašyti visų modelių įrašus
