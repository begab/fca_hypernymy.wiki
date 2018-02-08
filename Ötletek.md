* nézzük meg mindenképp ha odaérünk (és a szervezők kiadják a tesztre vonatkozó gold hipernímákat), hogy a teszt hipernímái mennyire fedtek át a teszt illetve dev gold hipernímáival, mert ugye mi azzal (adott esetben) nagyon lekorlátozhattuk megunkat, hogy csak azok közül válogattunk, ha ez az átfedés alacsony volt

# Ennek a shared tasknak a keretein kívül

## ritkaembedding

* a ritkaembedding normalizált sűrű vektorokból készült. Enélkül, nagyobb regularizációs együtthatóval?
* speciálisan: Borbély Gábor-féle kifordított (projektív) embeddingből kiindulni (hogy a gyakori szavaknak legyen kevés komponense), erős regularizációval
* struktúrált ritkaság: adott a szavak fölött egy fa (IS_A), ha w_1 dominálja w_2-t, akkor amelyik komponensben w_2 nulla, ott w_1 is. A fát egy meglevő ontológiából véve

## Fogalomháló

* a fogalomhálóban mint irányítatlan gráfban legrövidebb utat nézni
* a 100 leggyakoribb szóból készített fogalomhálót nézegetni
* [az először használ Formal Concept Anal eszköz](http://ceur-ws.org/Vol-1637/paper_1.pdf) kimenetét megérteni (mert gyorsabb, mint Péteréké)
* a fogalmakat megnevezni klaszterközépponttal