## Zápisnica zo stretnutia so zadávateľom

**Dátum:** 23.10.2020

**Čas:** 16:00 - 17:00

**Prítomní:** Všetci

## Úlohy, ktoré boli spravené za minulý týždeň
* Ondrej- Návrh dizajnu, vytvorenie UML class diagramu pre aplikáciu
* Simona- Štylizácia katalógu požiadaviek, dohodnutie ďalšieho stretnutia so zadávateľom 
* Timotej- Vytvorenie zápisnice, úprava katalógu požiadaviek.
* Dávid- Dokončovanie katalógu požiadaviek, vytvorenie UML class diagramu pre aplikáciu

## Agenda
* Kontrolovanie minulo-týždňových úloh
* Návrh úloh na ďalší týždeň
* Rozdelenie úloh

## Výsledky stretnutia
* Členovia tímu boli oboznámení s class diagramom, jeho funkcie a jeho celková funkčnosť.
* Prebehla kontrola katalógu požiadaviek a dohodli sme sa, čo treba ešte upraviť. Úprava prebehla počas komunikácie s vyučujúcim.
* Do katalógu požiadaviek treba doplniť, či môže mat ten istý dopravca viacerých dispečerov.
* Boli pripravené prvé dizajnové návrhy aplikácie a následné boli tieto návrhy vysvetlené.
* Hodnotenie kamionistov bude zmenené, nebude tam Prišiel-Neprišiel ale bude tam len či prišiel.
* Boli sme upozornený, že zápisnica musí vyzerať inak a že sa píše už počas stretnutia. Agendu si treba pripraviť ešte pred stretnutím. 
* V návrhu sa musí objaviť: ** Používateľské rozhranie 
                            ** Dátový model.
                            ** Aké knižnice budeme používať.
                            ** Konfig, popísať jeho formát.

* Treba prediskutovať na aké časti sa projekt delí a z toho by nám malo vyplynúť, ktorá architektúra je najlepšia.
* V aplikácií budeme používať nasledovné programovanie jazyky: class PHP, Javascript, HTML, boostrepové CSS, Ajax
* Treba v aplikácií identifikovať, ktoré časti sú na sebe závislé a ktoré nie.
* Treba prediskutovať Komponent diagram. 
* Class diagram - rola sa  vymaže. Metódy, ktoré sú v Role sa dajú userovi, následne, čo je napr. Externý pracovník alebo admin a pod. budú podtriedou 
  usera. 
  Create Time-slot je aj v adminovi aj internom dispečerovi. Treba sa vyvarovať duplicitného kódu. Treba to zmeniť. 
  Dá sa to spraviť nasledovne: spoločné veci treba vytiahnuť do nadtriedy. Napr: Admin je poskladaný z interného dispečera, vrátnika atď.
  Trieda kalendár: nemôže mať id time-slot, id nákladka.
* Buttuny na role tam nebudú.
* Odstránenie používateľa: nezruší ho ale len ho deaktivuje.


## Úlohy na nasledujúci týždeň
* Ondrej- UML class diagram. Dizajn a návrh aplikácie.
* Simona- Poslanie katalógu požiadaviek zadávateľovi na jeho schválenie. Spraviť UML diagram.  
* Timotej- Zápisnica, spraviť UML diagram.
* Dávid- UML class diagram. Náčrt stránky.

