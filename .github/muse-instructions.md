# TORIKO CITY G77: instrukce pro Copilota

## Projekt
- TORIKO CITY G77 je česká mobilní webová hra. Město, které stavíš ty.
- Hlavní prvky: RONDO, denní bonus, questy, zóny, vlastní zóna, chat, T-CORE, profil hráče, batoh, status, BLUE vs RED a prvních 100 Founderů.
- Vizuální styl: černá a zlatá, koruna a G77. Mobil první.

## Aktuální stav
- Etapa A, čistá kostra, je hotová a sloučená ve větvi main.
- Živá verze běží přes GitHub Pages z větve main.
- Větev main je zdroj pravdy.

## Soubory
- Appka je samostatný soubor index.html bez externích scriptů a stylů.
- Pracuj pouze v index.html, pokud aktuální úkol výslovně neříká jinak.
- Nevytvářej nové soubory bez výslovného pokynu. Zejména nevytvářej TORIKO_DOKUMENTACE.md.
- Nepřepisuj celý index.html. Dělej nejmenší možné patche.

## Zamčené hodnoty
- Seznam const countries má přesně 77 položek. Obsahuje Jordánsko a Island. Neobsahuje Andorru ani Jordan.
- Seznam jazyků má přesně 77 položek. Obsahuje Jávštinu. Neobsahuje Jáva ani Velština.
- Prvek coinBtn je opravený a id="coinBtn" je v index.html právě jednou.
- Zamčené hodnoty neměň bez výslovného pokynu.

## Postup práce
- Nejdřív čti a ověř skutečný stav. Pokud pokyn nesedí se stavem, zastav se a nahlas rozdíl.
- Jeden úkol znamená jeden malý krok. Po kroku se zastav a čekej na další pokyn.
- Před zápisem ukaž patch a počkej na schválení v okně povolení.
- Po zápisu výsledek znovu ověř čtením.
- Po úpravě JavaScriptu ověř syntaxi a vazby el("...") na existující id.
- Nevymýšlej kapitoly, funkce, pravidla ani texty, které nedostaneš v úkolu.
- Commit, push, PR a merge dělej pouze na výslovný pokyn v aktuálním úkolu.

## Jazyk a styl
- Uživatelské texty v appce piš česky.
- Kódové názvy a názvy souborů nepřekládej.
- Zachovej mobilní ovládání a černo-zlatý styl.
