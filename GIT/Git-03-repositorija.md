## **1. Repositorijos iniciavimas**

**Repositorija (repository)** – projekto katalogas, kuriame Git saugo pakeitimų istoriją ir kitą versijų kontrolės informaciją.

Kiekvienas projektas, kurio versijas norime valdyti su Git, turi turėti savo repositoriją. Repositorija vienam projektui kuriama VIENĄ KARTĄ.

### **1.1. Sukurkite projekto katalogą(TIK JEIGU NETURIME JAU SUKŪRĘ)**

Pavyzdžiui, sukurkime katalogą `biblioteka`.

```
mkdir biblioteka
cd biblioteka
```

Čia `mkdir` sukuria katalogą, o `cd` pereina į jį.

### **1.2. Inicijuokite Git repositoriją**

```
git init
```

Ši komanda inicijuoja Git repositoriją dabartiniame kataloge.

Git sukurs paslėptą katalogą `.git`, kuriame bus saugoma visa versijų kontrolės informacija.

![Git Made Simple - DEV Community](https://images.openai.com/static-rsc-4/cyUYxSbN6Hf7ZG7CzgttOm_KZrcWmiU1cg02GwUMCM_pUVTDh1Mi831V3ipciwWDJcG2gvYIjrQ9Y1_V6wMXscbNytCz8MXhidEWx-ZBMYgWvRNnbhKZUlrTmZTNrtxvx9bZ7Fukw_ufCu3zRy5KHvz1Yx9Hoez0o-9mGc0QYA4?purpose=inline)

![dev.to](https://dev.to/makwaka/git-made-simple-548a)

Nuo šiol Git gali stebėti šio projekto failų pakeitimus.

**Pastaba:** pats projekto failų turinys dėl `git init` nesikeičia.

## **2. Informacinės Git komandos**

Prieš pradedant dirbti verta susipažinti su keliomis komandomis, kurios padeda suprasti repositorijos būseną.

| Komanda             | Paskirtis                                  |
| ------------------- | ------------------------------------------ |
| `git --version`     | Parodo Git versiją.                        |
| `git config --list` | Parodo Git konfigūraciją.                  |
| `git status`        | Parodo repositorijos būseną.               |
| `git log`           | Parodo pakeitimų istoriją.                 |
| `git log --oneline` | Trumpai parodo pakeitimų istoriją.         |
| `git diff`          | Parodo dar neįtrauktus į stage pakeitimus. |

Šiuo metu svarbiausia komanda yra:

```
git status
```

Ji parodo, kokie failai yra pakeisti, naujai sukurti arba paruošti commit.

## **3. .gitignore failas**

Ne visus projekto failus norime įtraukti į Git versijų kontrolę.

Pavyzdžiui:

- Python sugeneruoti `__pycache__` katalogai.
- Virtualios aplinkos (`venv`).
- Laikini failai.
- Programų konfigūracijos failai su slapta informacija.
- IDE generuojami failai.

Tam naudojamas specialus failas `.gitignore`.

### **3.1. Sukurkite .gitignore failą**

Projekto pagrindiniame kataloge sukurkite failą:

```
.gitignore
```

Įrašykite:

```
# Python generuojami failai
__pycache__/
*.pyc

# Virtuali aplinka
venv/
.venv/

# IDE failai
.idea/

# Laikini failai
*.tmp
```

### **3.2. Kaip veikia .gitignore?**

| Įrašas         | Ką ignoruoja                      |
| -------------- | --------------------------------- |
| `*.pyc`        | Visus `.pyc` failus.              |
| `__pycache__/` | Visus katalogus tokiu pavadinimu. |
| `venv/`        | Katalogą `venv`.                  |
| `.idea/`       | Katalogą `.idea`.                 |
| `*.tmp`        | Visus `.tmp` failus.              |

**Svarbu:** `.gitignore` ignoruoja naujus, dar Git nestebimus failus. Jei failas jau buvo įtrauktas į Git ir užregistruotas commit, vien jo įrašymas į `.gitignore` nepašalins iš versijų kontrolės.
