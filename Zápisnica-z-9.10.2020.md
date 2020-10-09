## Zápisnica zo stretnutia s vyučujúcim

**Dátum:** 9.10.2020

**Čas:** 17:00

**Prítomní:** Všetci

## Agenda

Hrubé zreferovanie informácií z prvého meetingu so zadávateľom + diskusia o problémoch, ktoré môžu pri spolupráci vznikať.

## Výsledky stretnutia

Zhrnutie zistených problémov o chýbajúcich informáciach zo strany zadávateľa:
* chýbajúce informácie o najbližšom termíne stretnutia,
* chýbajúci kontakt na IT oddelenie spoločnosti.

Diskusia na tému socketovej komunikácie na webe, jej problémov a znalostí tímu o navrhovaných technológiách:
* MySQL (Ondrej, Simona, Timo, David),
* PostgreSQL (Ondrej, David),
* Oracle,
* JavaScript (Ondrej),
* React,
* PHP (Ondrej, Simona, Timo, David),
* Bootstrap (Ondrej).

Vyriešenie problému prihlasovania / registrácie do systému za pomoci interného kódu poskytnutého administrátorom.

Problém manipulácie s rezervovaným time-slotom v prípade nepríchodu kamionistu. Riešenie - nastaviť všetky time-sloty na hodnotu "Nie" (nedošiel), v prípade príchodu sa len zmení na "Áno". Tým vznikne možnosť odstránenia `while (true)` cyklu, ktorý by musel bežať na databáze každodenne v určitých hodinách.