* az 1A adatbázison csináltuk azt a szűrést, hogy a 25-ös gyakoriság alatti szavakat kidobáltuk (ez a többinél nem kerül alkalmazásra, mert ott enélkül a szűrés nélkül is el tudtak jó időben készülni a dag-ok), és a 
* a more_permissive kitétel azt jelenti, hogy nem dobtam el azokat a szavakat, amik nem szerepeltek a gyakorisági listában, mert ilyenkor nem volt explicit evidencia arra, hogy az adott szó 25ös gyakoriság alatti
* a more_restrictive verzió az volt, amikor eldobtam azokat a szavakat, amik 25 alatti gyakoriságúak voltak és azokat is, amik nem szerepeltek a gyakorisági listában

de mivel sokszor csak a kapitalizáció miatt nem szerepelt egy egyébként teljesen valid és sokszor goldként szereplő hiperníma a gyakorisági szótárban (pl. tv show vs. TV show), ezért ezt a more_permissive módot követtem
a goldok ugye kisbetűsen lettek kiadva, míg a gyakoriságos lista meg case sensitive volt