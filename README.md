# Projekat 18: Traženje minimuma funkcije Bohačevskog

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bogdanrakic0777-netizen/Bohachevsky-function-minimization/blob/main/notebooks/projekat18.ipynb)

Projekat iz predmeta **Metode optimizacije**. Na funkciji Bohačevskog

$$f(x) = x_1^2 + 2x_2^2 + 0{,}3\,(1-\cos 3\pi x_1) + 0{,}4\,(1-\cos 4\pi x_2)$$

upoređujemo gde se zaustavljaju **metod najbržeg pada** (γ = 0,01) i **metod najbržeg pada sa momentom** (γ = 0,01, ω = 0,8), iz tri iste početne tačke:

| | x₀ |
|---|---|
| (a) | (−1,9; 1,5) |
| (b) | (−1,5; −1,5) |
| (c) | (1,3; 0,6) |

Funkcija ima globalni minimum u x\* = 0 (f(x\*) = 0) i ukupno 25 lokalnih minimuma u oblasti [−2, 2]².

## Struktura repoa

```
notebooks/projekat18.ipynb   glavni notebook: funkcija, gradijent, metode, grafici, tabela, komentari
figures/                     sačuvani grafici (PNG) za izveštaj
report/                      izveštaj (Word / LaTeX / PDF)
```

## Rad u Google Colabu

**Otvaranje:** klikni na „Open in Colab“ dugme iznad, ili u Colabu File → Open notebook → GitHub, pa unesi ovaj repo. Prvi put odobri Colabu pristup GitHub nalogu (uključi i privatne repoe ako je repo privatan).

**Čuvanje:** File → Save a copy in GitHub → izaberi ovaj repo, **svoju granu** i putanju `notebooks/projekat18.ipynb`, napiši jasnu commit poruku. Ostavi čekirano „Include a link to Colaboratory“.

**Pre čuvanja** uvek pokreni Runtime → Restart session and run all, da notebook u repou ima ispravne izlaze i grafike.

**Grafici:** notebook ih snima u folder `figures/` unutar Colab sesije. Preuzmi ih iz panela Files (levo) i dodaj u `figures/` na GitHub-u (Add file → Upload files).

## Kako da se ne gazimo

Notebook fajlovi se loše spajaju kad dvoje menja isti fajl, zato:

1. Svako radi na **svojoj grani** (npr. `bogdan-gd`, `kolega-momentum`) i spaja izmene u `main` preko Pull Requesta.
2. Pre rada uvek ponovo otvori notebook iz GitHub-a (ne iz Drive kopije), da radiš na poslednjoj verziji.
3. Posle rada odmah sačuvaj u GitHub sa jasnom commit porukom.
4. Ako dvoje mora da menja isti deo, dogovorite se ko prvi, pa drugi otvara tek posle spajanja.

## Zadatak

1. Nacrtati izohipse funkcije u oblasti [−2, 2]².
2. Iz svake početne tačke pokrenuti metod najbržeg pada sa γ = 0,01.
3. Iz istih tačaka pokrenuti metod sa momentom, γ = 0,01, ω = 0,8.
4. Za svaku početnu tačku prikazati putanje obe metode na izohipsama i f(xₖ) kroz iteracije; navesti tačke zaustavljanja i vrednosti funkcije.
5. Komentarisati rezultate i napisati zaključke.
