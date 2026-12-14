
## **1. Git konfigūravimas**

Prieš pradedant naudoti Git reikia nurodyti programuotojo vardą ir el. pašto adresą.

Ši informacija bus naudojama registruojant pakeitimus (commit).

### **1.1. Vardo nustatymas**

```
git config --global user.name "Vardenis Pavardenis"
```

### **1.2. El. pašto nustatymas**

```
git config --global user.email "vardas@example.com"
```

Parametras `--global` reiškia, kad nustatymai bus taikomi visoms šio vartotojo Git repositorijoms.

### **1.3. Konfigūracijos peržiūra**

```
git config --list
```

Konkretaus nustatymo peržiūra:

```
git config user.name
git config user.email
```

**Svarbu:** šiuos nustatymus paprastai reikia atlikti tik vieną kartą, nebent norite pakeisti savo tapatybės informaciją.
