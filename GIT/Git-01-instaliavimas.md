## **1. Kas yra Git ir kam jis reikalingas?**

**Git** – versijų kontrolės sistema (Version Control System), skirta stebėti programinio kodo pakeitimus ir valdyti skirtingas projekto versijas.

Git leidžia:

- Išsaugoti projekto pakeitimų istoriją.
- Peržiūrėti, kas ir kada buvo pakeista.
- Grįžti prie ankstesnės projekto versijos.
- Dirbti su projektu kartu su kitais programuotojais.
- Eksperimentuoti nebijant prarasti veikiančio kodo.

**Git ir GitHub – ne tas pats.**

- Git – programa, kuri veikia lokaliame kompiuteryje ir valdo projekto versijas.
- GitHub – internetinė platforma, kurioje galima saugoti Git repositorijas ir bendradarbiauti su kitais programuotojais.

Šioje paskaitoje dirbsime su Git lokaliai, be GitHub.

## **2. Git diegimas Windows aplinkoje**

![Install 1](https://images.openai.com/static-rsc-4/5cblBA2HM8wZe6-h5cuaRN4mticuymNgVPW3Ij9QztYGhwtgAK5mfJL6KMxo4F1SW-RzuoWAh8WdN94-iFL8ZdzPgN2-9aF0gri8N1cYVnPGO-d11mBJrXziCanPuZF67xDRG2Sr158c7QIMHT9JZfqnsGc__FK6cChLw8mJ3co?purpose=inline)

![Install 2](https://images.openai.com/static-rsc-4/RslSvsRK0btzRzud7EmEHIclW0FA8o0rQAXGmw02I7P9-aCIeztxhSWx45w0Z4II9Scqhq3ZjR2xYRsWIXDEaCTgKHbvs6qIQcHn4gTfTjTa9aPP6ML51QSHl4-CmUG9A3GliQwqsFKbRv3vkD5w9Rc9TG9w_mgYjKyaF-cGlQE?purpose=inline)

![Install 3](https://images.openai.com/static-rsc-4/yigOTHhXRdFiF7DIlVE-iwRcEkA5ikW3eF1JRkyPrddb2S_Ev9PhLfDxZDDJVbjQf5p3X8xAKkdnAc5xjbWBVGbpFkvi85Ga9MbhtMErsxy7H_y1W0kiwykeGJD3uzmQ4v0OsIKuI8BZIspKHsaVGl8CfxG9a9khYnB_fBjmPfg?purpose=inline)

### **2.1. Programos atsisiuntimas**

1. Atidarykite oficialią svetainę: [git-scm.com](https://git-scm.com/).
2. Pasirinkite Windows versiją.
3. Atsisiųskite diegimo failą.
4. Paleiskite diegimo programą.

### **2.2. Diegimo nustatymai**

Daugumą nustatymų galima palikti numatytuosius.

Svarbu atkreipti dėmesį į:

- **Git Bash** – terminalas, kuriame galima vykdyti Git komandas.
- **Git from the command line and also from 3rd-party software** – leidžia naudoti Git ne tik Git Bash, bet ir Windows terminale bei kitose programose.
- **Use bundled OpenSSH** – įdiegia SSH įrankius, reikalingus saugiam prisijungimui prie nuotolinių serverių.

Baigę diegimą, atidarykite Git Bash.

### **2.3. Patikrinkite, ar Git įdiegtas**

Terminale įvykdykite:

```
git --version
```

Turėtumėte pamatyti įdiegtos Git versijos numerį.
