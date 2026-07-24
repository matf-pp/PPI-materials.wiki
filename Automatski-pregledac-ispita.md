Detalji pregledanja Haskell kodova:
- Haskell zadaci se pregledaju **isključivo automatski** putem testera
- Svaka Haskell funkcija se zasebno boduje u okviru izvornog fajla
- Zadatak koji se ne prevodi se ne evaluira (iako se neke funkcije zasebno prevode!) i nosi 0 poena
- U startu tester pretpostavlja da imate maksimalan broj stecenih poena na zadatku
- Za svaki test primer koji ne prodje, uzima se u obzir njegova tezina (razlicita za svaki test primer) i `tezina * ukupan_moguc_broj_poena_na_zadatku` se oduzima od broja stecenih poena. Na primer, ako pada test primer sa tezinom 0.1 na zadatku koji nosi 10 poena, gubite `0.1 x 10 = 1` poen i sad imate 9 poena. Ova procedura se ponavlja za svaki test primer.
- To sto odredjeni broj test primera (pa cak i vecina) prolazi **ne znaci da cete dobiti poene na zadatku** - ako padne deset testova tezine 0.1, rezultat je 0 poena. Ovo pravilo, iako kontra-intuitivno na prvi pogled, sprecava netacne implementacije koje igrom slucaja prolaze za vecinu zadatih test primera (ukljucujuci specijalne i degenerisane slucajeve), ali ne prolaze znacajne test primere 
- Specijalni slucajevi obicno imaju veoma malu tezinu (recimo 0.01 ili 0.02), dok ozbiljniji test primeri koji testiraju osnovnu funkcionalnost imaju vecu tezinu (recimo 0.25)
- Testovi se pokrecu dvaput - jednom sa manjim brojem test primera koji testiraju samo osnovnu funkcionalnost (npr 5 ili 6 testova). Ako na njima rezultat bude 0 poena (npr zato sto nije prosao eliminacioni test primer), nema smisla pokretati drugi krug testova. U drugom krugu se, uz testove iz prethodnog kruga, pokrecu ostali testovi kojih ima dosta vise i testiraju sve funkcionalnosti.
