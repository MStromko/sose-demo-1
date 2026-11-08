# sose-demo-1

SOSE prezentácia – demo 1: AI agent upravuje existujúcu webovú aplikáciu (Todo List).

## Čo je to za aplikáciu

Jednoduchý Todo List v čistom HTML/CSS/JS (bez frameworku, bez build kroku, bez závislostí):

| Súbor | Úloha |
|---|---|
| [index.html](index.html) | Štruktúra stránky (formulár na pridanie úlohy, pole na vyhľadávanie, zoznam) |
| [app.js](app.js) | Logika – pridanie, zmazanie a filtrovanie úloh |
| [style.css](style.css) | Vzhľad |

Úlohy sa držia len v pamäti (po obnovení stránky zmiznú).

## Ako demo spustiť

Aplikácia je statická, stačí ju servírovať ľubovoľným HTTP serverom. Z koreňa repozitára:

```bash
python3 -m http.server 8006
```

Potom otvor <http://localhost:8006>.

Alternatíva: otvoriť [index.html](index.html) priamo v prehliadači. Odporúča sa však `localhost`, lebo `app.js` používa `crypto.randomUUID()`, ktoré vyžaduje „secure context“ (`localhost` ním je).

## Úloha pre agenta (to, čo sa bude demovať)

### Východiskový stav (bod 0)

Vyhľadávanie v [app.js](app.js) je **striktné, s rozlišovaním veľkosti písmen**:

```js
tasks.filter((task) => task.text.includes(query))
```

Ak je v zozname úloha `Kúpiť mlieko` a do vyhľadávania sa zadá `mlieko`, nájde sa. Ak sa zadá `MLIEKO` alebo `kúpiť`, **nenájde sa nič**.

### Dva prompty na rovnakú úlohu

Demo ukazuje, že **kvalita zadania ovplyvňuje rýchlosť a cenu**. Oba prompty chcú to isté (vyhľadávanie bez rozlišovania veľkosti písmen), líšia sa len spôsobom zadania. Pred každým behom sa spustí reset (viď nižšie).

#### Prompt 1 – všeobecný (zlý)

```text
Vyhľadávanie v tej todo aplikácii je nejaké divné, niekedy nič nenájde.
Pozri sa na to a oprav to.
```

Prečo je zlý:

- Nehovorí, **čo** je zlé (veľkosť písmen) ani **aký** má byť výsledok.
- Neuvádza súbor ani funkciu, takže agent musí prehľadať repozitár, čítať súbory a hádať príčinu.
- Viac krokov a tokenov = pomalší a drahší beh, s rizikom zbytočných alebo nesprávnych zmien.

#### Prompt 2 – špecifický (technický)

Štruktúra správneho promptu: **Context, Instruction, Input, Output, DoD**.

```text
Context:
Todo List webová aplikácia v čistom HTML/CSS/JS (bez frameworku a build kroku).
Vyhľadávanie úloh je v súbore app.js vo funkcii renderTasks() a dnes rozlišuje
veľkosť písmen, takže pri zadaní "MLIEKO" nenájde úlohu "Kúpiť mlieko".

Instruction:
Uprav vyhľadávanie tak, aby ignorovalo veľkosť písmen. Zmeň len filter
v renderTasks(). Neupravuj iné súbory ani iné správanie aplikácie
a nepridávaj závislosti.

Input:
- Súbor: app.js
- Funkcia: renderTasks()
- Aktuálny kód: tasks.filter((task) => task.text.includes(query))

Output:
- Upravený súbor app.js, v ktorom filter vyzerá takto:
  tasks.filter((task) => task.text.toLowerCase().includes(query.toLowerCase()))
- Stručný popis zmeny (1–2 vety). Nič iné sa nemení.

DoD (Definition of Done):
- Po pridaní úlohy "Kúpiť mlieko" ju nájde dotaz "MLIEKO" aj "mlieko".
- Prázdne vyhľadávanie zobrazí všetky úlohy.
- Pridanie a zmazanie úlohy funguje ako predtým.
- Zmenený je iba app.js, a to jeden riadok.
```

Prečo je lepší:

- **Context** hovorí, o akú aplikáciu ide a v čom je problém, takže agent nič nehádá.
- **Instruction** a **Input** určujú presný **súbor**, **funkciu** a **riadok**, takže agent nič nehľadá.
- **Output** hovorí, čo má agent vrátiť, takže nevzniknú zbytočné zmeny ani rozsiahle vysvetlenia.
- **DoD** dáva merateľné kritériá, podľa ktorých sa dá výsledok overiť.
- Menej čítania a uvažovania = rýchlejší a lacnejší beh.

#### Čo sa pri demo porovnáva

| | Prompt 1 (všeobecný) | Prompt 2 (špecifický) |
|---|---|---|
| Hľadanie príčiny | agent ju musí nájsť sám | zadaná v prompte |
| Prečítané súbory | pravdepodobne všetky | `app.js` |
| Rozsah zmeny | nejasný | 1 riadok |
| Čas a cena behu | vyššie | nižšie |

### Očakávaný výsledok

- Zmena je v podstate jednoriadková v `renderTasks()` v [app.js](app.js) (porovnanie oboch strán cez `toLowerCase()` / `toLocaleLowerCase()`).
- Ostatné súbory a správanie (pridanie, zmazanie, prázdne vyhľadávanie = všetky úlohy) ostávajú nezmenené.

### Ako overiť, že to funguje (live na demo)

1. Pridaj úlohy: `Kúpiť mlieko`, `Zavolať Janovi`, `Napísať report`.
2. Do vyhľadávania zadaj `MLIEKO` → zobrazí sa len `Kúpiť mlieko`.
3. Zadaj `janovi` → zobrazí sa len `Zavolať Janovi`.
4. Vymaž vyhľadávanie → zobrazia sa všetky tri úlohy.

Pred zmenou (bod 0) kroky 2 a 3 nevrátia nič, po zmene áno.

## Reset dema do bodu 0

Pre opakované predvádzanie existuje (resp. má existovať) reset script **`reset-demo.sh`** v koreni repozitára. Jeho úlohou je vrátiť repozitár do stavu **pred zmenou agenta**, aby sa demo dalo pustiť odznova.

Špecifikácia:

- Referenčný bod 0 je commit, ktorý obsahuje Todo List so striktným vyhľadávaním, tento README aj `reset-demo.sh`, označený git tagom **`demo-start`**. Tag sa vytvára ručne (`git tag demo-start`) až po commite týchto súborov, inak by reset zmazal aj README a script. Ak tag neexistuje, script skončí s chybou.
- Script zahodí všetky lokálne zmeny (necommitnuté aj commitnuté po `demo-start`) a vráti `main` na `demo-start`.
- Zmaže lokálne pracovné vetvy, ktoré agent počas dema vytvoril.
- Pracuje **len lokálne** – nič nepushuje ani neprepisuje na vzdialenom repozitári (`origin`). Prípadné PR/vetvy vytvorené agentom na GitHube sa po demo zatvárajú/mažú ručne.
- Pred zmazaním zmien vypíše, čo sa zahodí, a vypýta si potvrdenie (alebo sa spustí s `--yes`).

Použitie:

```bash
./reset-demo.sh          # interaktívne, s potvrdením
./reset-demo.sh --yes    # bez potvrdenia (tesne pred prezentáciou)
```

### Príprava pred prvým použitím

```bash
git add README.md reset-demo.sh
git commit -m "Add demo description and reset script"
git tag demo-start
```
