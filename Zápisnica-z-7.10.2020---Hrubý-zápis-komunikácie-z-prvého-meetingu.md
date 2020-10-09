## Zápisnica zo stretnutia so zadávateľom

**Dátum:** 7.10.2020

**Čas:** 11:30 - 12:15

**Prítomní:** Všetci

## Agenda

Stretnutie členov tímu so zadávateľom, prediskutovanie požiadaviek a našich otázok.

## Výsledky stretnutia

Všeobecné oboznámenie s problematikou projektu time-slot booking, niektoré z hlavných (nezaradených) prediskutovaných bodov:

* v projekte ide o plánovanie dochádzky kamiónov do firmy,
* nezáleží na druhu aplikácie (môže byť aj webová),
* firma sa venuje expedícii vozidiel (import - export),
* aplikácia bude slúžiť len na export,
* aplikácia by mala fungovať pre viacerých dispečerov a vrátnikov,
* firma operuje so zhruba 50 nákladnými rampami,
* *firma by nám mala poskytnúť údaje s ktorými budeme pracovať.*

###### Funkcionalita

K aplikácii bude mať prístup:
* dispečer, 
* vrátnik, 
* dopravca, 
* administrátor,

kamionisti nebudú mať prístup k aplikácii, nakoľko komunikujú iba s dispečermi.

Do aplikácie sa budú môcť zaregistrovať dispečeri, vrátnik a dopravcovia, pričom k aplikácii sa bude pristupovať pomocou prihlasovacieho mena a hesla, podľa ktorého bude pridelený stupeň oprávnení manipulácie so softvérom.

Dispečeri musia potvrdiť objednávky od dopravcov na základe telefonickej / emailovej komunikácie. Potom bude pomocou dispečera, po dohode s dopravcom, pridelený dopravcovi / kamionistovi konkrétny time-slot.

O príchode kamionistu rozhoduje vrátnik, ktorý potvrdzuje rezervovaný time-slot. V prípade že vodič kamiónu nestihne svoj zarezervovaný time-slot, má možnosť zaregistrovať si nový. V opačnom prípade, ak príde vodič skôr, musí počkať na čas, na ktorý má registrovanú rezerváciu. Hodnotenie kamionistov / dopravcov bude fungovať formou áno / nie (teda došiel / nedošiel).

###### Dizajn

* priblíženie navrhovaného dizajnu na spôsob kalendáru v MS Teams,
* cieľová hlavička formátu objednávky od dopravcu bude obsahovať:
  * dopravca / názov kamiónu,
  * typ nákladu,
  * hodnotenie,
* funkcionalita pridávania možnosti výberu rampy.