## **1. Failų būsenos Git sistemoje**

Tai viena svarbiausių Git temų.

Git failai gali būti skirtingose būsenose, priklausomai nuo to, kas su jais buvo atlikta.

Pagrindinės būsenos:

1. **Untracked** – naujas failas, kurio Git dar nestebi.
2. **Unmodified** – failas, kuris nesiskiria nuo paskutinio commit.
3. **Modified** – failas, kuris buvo pakeistas.
4. **Staged** – failas, kurio pakeitimai paruošti commit.

![Git Tutorial · GitHub](https://images.openai.com/static-rsc-4/PstgID8dumlIL3mpixQKy0Kb1gen1hXwoQEjEQbzy8WUG9-ZgbFEMnf9PHGDVmFwMuANHYmfF7zR9-O-8Crf3lXgNC6c1BcB_kNTDPQ_FjDtYp-ObDe24eWg7nusGdIYWn_Pz1f2sSACgqASedKhL4VzjRq2aAoH5QaDiiRLS_c?purpose=inline)

![gist.github.com](https://gist.github.com/phamducminh/10d794e2cf382e13dfa863467da29fcc?utm_source=chatgpt.com)

### **1.1. Untracked**

Sukurkite projekto kataloge failą `main.py`:

```
print("Sveiki, Git!")
```

Įvykdykite:

```
git status
```

Git parodys, kad `main.py` yra naujas failas, kurio jis dar nestebi.

### **1.2. Modified**

Pakeiskite `main.py`:

```
print("Sveiki, Git!")print("Tai mano pirmasis projektas.")
```

Vėl įvykdykite:

```
git status
```

Dabar Git parodys, kad failas buvo pakeistas.

Šiuo atveju failas vis dar yra Untracked, jeigu dar nebuvo įtrauktas į Git. Modified būsena taikoma jau stebimam failui.

## **2. Failų pridėjimas prie Stage**

**Stage (staging area)** – tarpinė vieta, kurioje paruošiami pakeitimai, kuriuos norime įtraukti į kitą commit.

Kitaip tariant, galime pasirinkti, kuriuos pakeitimus norime išsaugoti kaip vieną projekto versiją.

### **2.1. Pridėkite konkretų failą**

```
git add main.py
```

Ši komanda įtraukia failą į Stage.

Patikrinkite:

```
git status
```

Failas dabar turėtų būti pažymėtas kaip paruoštas commit (staged).

### **2.2. Pridėkite visus pakeitimus**

```
git add .
```

Prideda visus dabartiniame kataloge ir jo pakatalogiuose esančius tinkamus failų pakeitimus.

### **2.3. Pašalinkite failą iš Stage**

Jeigu failą pridėjote per klaidą:

```
git restore --staged main.py
```

Failas bus pašalintas iš Stage, tačiau jo turinio pakeitimai nebus prarasti.

## **3. Commit – pakeitimų išsaugojimas**

**Commit** – užregistruota projekto būsena, kuri išsaugoma Git pakeitimų istorijoje.

Kiekvienas commit turi:

- Unikalų identifikatorių.
- Autoriaus informaciją.
- Sukūrimo datą.
- Aprašymą.
- Užregistruotų pakeitimų informaciją.

### **3.1. Sukurkite pirmąjį commit**

Įsitikinkite, kad failai pridėti prie Stage:

```
git status
```

Tuomet vykdykite:

```
git commit -m "Pradinis projekto variantas"
```

Parametras `-m` leidžia nurodyti commit aprašymą.

![The git add command for beginners](https://images.openai.com/static-rsc-4/kcP7JgrNE4G6LL4st8LxXwMFI-KYZh-Y8nL53fDOIYEZbW5KwFZhOgwHLK4v7y8-GaK8s_HyBwFrsuAClaWdoQ_y47EnFUV-7iu4wbCWu5IQo_LZ1AfEBTFMADmL8swtMAIkFcZRk668mkr-B3t_m9gcc1U_f48PWNNEGhcUcVc?purpose=inline)

![theserverside.com](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/git-add-index-stage-file-staging-commit-combine-untracked-staging-status?utm_source=chatgpt.com)

### **3.2. Peržiūrėkite commit istoriją**

```
git log
```

Trumpesnis variantas:

```
git log --oneline
```

Pamatysite užregistruotus pakeitimus.

### **4.3. Atlikite dar vieną pakeitimą**

Papildykite `main.py`:

```
print("Sveiki, Git!")print("Tai mano pirmasis projektas.")print("Mokausi naudotis Git.")
```

Patikrinkite būseną:

```
git status
```

Pamatysite, kad failas yra Modified.

Pridėkite pakeitimus prie Stage:

```
git add main.py
```

Ir užregistruokite naują commit:

```
git commit -m "Pridėtas papildomas pranešimas"
```

Dabar jūsų repositorija turi du commit.

## **5. Svarbiausių komandų santrauka**

| Komanda                                      | Paskirtis                                    |
| -------------------------------------------- | -------------------------------------------- |
| `git --version`                              | Git versija                                  |
| `git config --global user.name "Vardas"`     | Vardo nustatymas                             |
| `git config --global user.email "el.pastas"` | El. pašto nustatymas                         |
| `git config --list`                          | Konfigūracijos peržiūra                      |
| `git init`                                   | Repositorijos sukūrimas                      |
| `git status`                                 | Repositorijos būsenos peržiūra               |
| `git add main.py`                            | Failo pridėjimas prie Stage                  |
| `git add .`                                  | Visų tinkamų pakeitimų pridėjimas prie Stage |
| `git restore --staged main.py`               | Failo pašalinimas iš Stage                   |
| `git commit -m "Aprašymas"`                  | Commit sukūrimas                             |
| `git log`                                    | Commit istorijos peržiūra                    |
| `git log --oneline`                          | Trumpa commit istorija                       |
| `git diff`                                   | Neįtrauktų į Stage pakeitimų peržiūra        |

## **6. Pagrindinė Git darbo eiga**

## **Kasdienis darbas su Git**

**1. Pakeičiame projekto failus**

Kuriame naują kodą arba redaguojame esamą.

**2. git status**

Patikriname, kokie pakeitimai atlikti.

**3. git add .**

Paruošiame pakeitimus commit.

**4. git commit -m "Aprašymas"**

Užregistruojame naują projekto versiją.

**5. git log**

Peržiūrime pakeitimų istoriją.

**Svarbiausia mintis:** `git add` ir `git commit` yra du skirtingi veiksmai. Pirmuoju pasirenkame pakeitimus, kuriuos norime įtraukti, o antruoju užregistruojame juos kaip naują projekto versiją.

*Pastaba dėl kurso tęstinumo:* šioje įvadinėje paskaitoje sąmoningai apsiribojama lokaliu Git darbu. Nuotolinės repositorijos, GitHub, `push`, `pull`, `clone`, šakos (`branch`) ir sujungimai (`merge`) gali būti nagrinėjami kitoje paskaitoje.

## **7. Praktinė užduotis**

Praktinis darbas

**Tikslas:** savarankiškai sukurti Git repositoriją ir atlikti kelis pakeitimų išsaugojimus.

1. Sukurkite katalogą `studentu_projektas`.
2. Inicijuokite jame Git repositoriją.
3. Sukurkite `.gitignore` failą, kuriame ignoruojami:
   - `__pycache__/`
   - `*.pyc`
   - `venv/`
4. Sukurkite Python failą `main.py`.
5. Įrašykite į jį bent vieną `print()` komandą.
6. Patikrinkite repositorijos būseną su `git status`.
7. Pridėkite `main.py` prie Stage.
8. Sukurkite pirmąjį commit su prasmingu aprašymu.
9. Pakeiskite `main.py` turinį.
10. Patikrinkite, kaip pasikeitė failo būsena.
11. Pridėkite pakeitimus prie Stage ir sukurkite antrą commit.
12. Peržiūrėkite commit istoriją naudodami `git log --oneline`.

**Papildoma užduotis:** sukurkite failą `test.py`, tačiau nepridėkite jo prie Stage. Patikrinkite, kaip Git parodo šį failą naudodamas `git status`.
