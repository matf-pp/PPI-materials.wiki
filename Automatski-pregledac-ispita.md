# Detalji pregledanja Haskell zadataka

- Haskell zadaci se pregledaju **isključivo automatski** putem testera.
- Svaka Haskell funkcija se zasebno boduje u okviru izvornog fajla.
- Zadatak koji se ne prevodi se ne evaluira (iako se neke funkcije zasebno prevode!) i nosi 0 poena.
- U startu tester pretpostavlja da imate maksimalan broj stečenih poena na zadatku.
- Za svaki test primer koji ne prođe, uzima se u obzir njegova težina (različita za svaki test primer) i `tezina * ukupan_moguć_broj_poena_na zadatku` se oduzima od broja stečenih poena. Na primer, ako pada test primer sa težinom 0.1 na zadatku koji nosi 10 poena, gubite `0.1 × 10 = 1` poen i sad imate 9 poena. Ova procedura se ponavlja za svaki test primer.
- To što određen broj test primera (pa čak i većina) prolazi **ne znači da ćete dobiti poene na zadatku** - ako padne deset testova težine 0.1, rezultat je 0 poena. Ovo pravilo, iako kontra-intuitivno na prvi pogled, sprečava netačne implementacije koje igrom slučaja prolaze za većinu zadatih test primera (uključujući specijalne i degenerisane slučajeve), ali ne prolaze značajne test primere. Videti pitanje **1** ispod.
- Specijalni slučajevi obično imaju veoma malu težinu (recimo 0.01 ili 0.02), dok ozbiljniji test primeri koji testiraju osnovnu funkcionalnost imaju veću težinu (recimo 0.25).
- Testovi se pokreću dvaput - jednom sa manjim brojem test primera koji testiraju samo osnovnu funkcionalnost (npr. 5 ili 6 testova). Ako na njima rezultat bude 0 poena (npr. zato što nije prošao eliminacioni test primer), nema smisla pokretati drugi krug testova. U drugom krugu se, uz testove iz prethodnog kruga, pokreću ostali testovi kojih ima dosta više i testiraju sve funkcionalnosti.

---

## Često postavljena pitanja

### 1. _"Zašto imam 0 poena na zadatku ako mi prolazi veliki broj test primera?"_

Na primer, neka je potrebno implementirati funkciju koja sortira listu po apsolutnoj vrednosti elemenata:

```haskell
sortByAbsValue :: [Int] -> [Int]
```

Ispravna implementacija može izgledati ovako:

```haskell
import Data.List (sortOn)

sortByAbsValue :: [Int] -> [Int]
sortByAbsValue = sortOn abs
```

Međutim, neko može napisati pogrešnu implementaciju:

```haskell
import Data.List (sort)

sortByAbsValue :: [Int] -> [Int]
sortByAbsValue = sort
```

Ovakva implementacija će slučajno proći veliki broj testova, na primer:

```haskell
sortByAbsValue []         == []              -- specijalni slučajevi
sortByAbsValue [1]        == [1]             -- degenerisani slučajevi
sortByAbsValue [1,4,3]    == [1,3,4]         -- liste pozitivnih brojeva
sortByAbsValue [-1,1,2]   == [-1,1,10]       -- liste već sortirane po zadatom kriterijumu
sortByAbsValue [3,-1,2]   == [-1,2,3]        -- !!! slučajno je rezultat isti kao i za običan sort !!!
```

Međutim, pada na značajnim test primerima nalik na:

```haskell
sortByAbsValue [-2,1]         == [1,-2]
sortByAbsValue [-3,-1,2]      == [-1,2,-3]
sortByAbsValue [2,-2,1,-1]    == [1,-1,2,-2]
```

Recimo da ima barem deset takvih značajnih test primera i da svaki od njih ima težinu `0.1`. To znači da svaki od njih oduzima `0.1 × ukupan broj poena, pa će konačan rezultat biti 0 poena na zadatku, iako ostali test primero prolaze. 
Na ovaj način se sprečava da delimično ispravne ili slučajno uspešne implementacije dobiju značajan broj poena za zadatak koji suštinski nije rešen.
