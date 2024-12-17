
první byte 0x93 - pravděpodobně identifikár typu
dále je soubor rozdělen do sekcí prefixem FF 89 44

**Section 1**
informace o turnaji, prvních od pozice 0004 do 006B pravděpodobně pevná struktura, dále pole s variabilní délkou, první dva byte značí délku pole, následuje daný počet dWord znaků - pro řetezce a tak dále

**Section 2**\
první byte je počet kol 
další zatím netuším co tam je 

**Section 3**\
Termíny jednotlivých kol

**Section 4**\
hráči turnaje, ihned následuje počet DWord příjmění prvního hráče, další pole hráče, asi pevný počet polí, protože mezi hráči není oddělovač

**Section 5**\
zatím netuším, asi výsledky?
