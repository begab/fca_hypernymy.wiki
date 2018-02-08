* az 1A adatbázison csináltuk azt a szűrést, hogy a 25-ös gyakoriság alatti szavakat kidobáltuk (ez a többinél nem kerül alkalmazásra, mert ott enélkül a szűrés nélkül is el tudtak jó időben készülni a dag-ok), és a 
* a more_permissive kitétel azt jelenti, hogy nem dobtam el azokat a szavakat, amik nem szerepeltek a gyakorisági listában, mert ilyenkor nem volt explicit evidencia arra, hogy az adott szó 25ös gyakoriság alatti
* a more_restrictive verzió az volt, amikor eldobtam azokat a szavakat, amik 25 alatti gyakoriságúak voltak és azokat is, amik nem szerepeltek a gyakorisági listában

de mivel sokszor csak a kapitalizáció miatt nem szerepelt egy egyébként teljesen valid és sokszor goldként szereplő hiperníma a gyakorisági szótárban (pl. tv show vs. TV show), ezért ezt a more_permissive módot követtem
a goldok ugye kisbetűsen lettek kiadva, míg a gyakoriságos lista meg case sensitive volt

# Vocab files

egyik train_data_filen, train_gold_filen, vocab, freq_file = generate_file_names()
de ez nincs használva, hanem
i2w = {i: w.strip() for i, w in enumerate(open('data/{}.vocab'.format(args.dataset_id)))} (edited)
berend11:47 AM
mindkettő hasznos csak más értelemben
az i2w alapján készül egy w2i, az viszont sokat van használva
az i2w csak debuggolási céllal hoztam külön létre hogy meg lehessen nézni hogy egy id az melyik szót kódolja
a vocab annyiban különbözik az i2w/w2i-ktől, hogy abban csak a szervezők által kiadott szótár elemei szerepelnek (potenciálisan szóba jövő hipernímák)
az i2w ezzel szemben egy kibővített (másrészt pedig meg is szűrt) verziója ennek, mert ebbe benne vannak a train/dev/test query szavai is, hogy azok is lekérdezhetők legyenek
azért volt erre szükség mert a query szavaknak nem kell feltétlen a potenciális hipernímák között is szerepeljenek
és a w2i mondja azt meg, hogy az embeddingmátrix melyik sorában található az adott szó reprezentációja
viszont hiába tartalmazza a w2i a query szavakat is, mégis hiányozhatnak róla olyan elemek, amik a szervezők vocabularyjában meg benne voltak, pl. mert mi az adott szóra/frázisra nem tanultunk embeddinget (jellemzően tokenizációs és/vagy gyakorisági okokra visszavezethető okokból)