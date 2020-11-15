**Dátum:** 13.11.2020

**Čas:** 16:00 - 17:00

**Prítomní:** Všetci

## Úlohy, ktoré boli spravené za minulý týždeň
* Ondrej- UML class diagram front-end.
* Simona- Začať Component diagram.   
* Timotej- Prerobiť State diagram.
* Dávid- UML class diagram front-end. 

## Agenda
* Kontrolovanie minulo-týždňových úloh
* Návrh úloh na ďalší týždeň
* Rozdelenie úloh

## Výsledky stretnutia
* Pripravenie tabuľky v databáze pre TimeSlot, export
* Pripravenie tabuľky v databáze pre GateCalendar, export sql kódu
* Pripravenie tabuľky v databáze pre Truck, export sql kódu
* Pripravenie tabuľky v databáze pre TruckDriver, export sql kódu
* Stránka kontaktných informácií - s využitím Bootstrap-u
* Fungovanie tlačidla odhlásenia používateľa
* Treba pozrieť ako sa enabluje designer view v PHPMYADMIN
* Prebehla úprava spisu požiadaviek - to že aplikácia komunikuje s MYSQL databázou treba niekam nápisať ale v spise požiadaviek nemusí byť to, čo bolo v katalógu požiadaviek.
* Do spisu požiadaviek treba napísať testovacie scenáre. Tie čo sme tam napísali neboli dobré.
* Konfig - bude textový súbor. V konfigu je iba nejaký defaultný čas.
* Automatické spúšťanie kódu - Windows ma nejaký scheduler, v ktorom čase má spustiť čo. Bude to samostatný program.
* Alebo nebude konfig ale bude sa toto riešiť na stránke.
* Bude tam musieť byť pravdepodobne nejaké potvrdenie time-slotu na ďalší týždeň.
* Nemôžeme zverejniť time-sloty, ktoré nie sú potvrdené, aby sa nám tam neprihlasovali ex. dispečeri.
* Kalendár - bude tam nejaký download box, ktorým si stiahne nejaký zakladný json a potom tam bude možnosť upload a tam vlastne pridá ten upravený json a to sa vygeneruje.
* Do budúceho týždna treba spraviť návrh kalendáru pre externého dispečera, interného.. a generáciu time-slotov(Teda buď Ondrejov nápad alebo Pána Petroviča). 
* V kalendári bude teda prepared, requested, booked, finished
* Find_by bude fungovať ako vyhľadávanie v LISTE

## Otázky na zadávateľa 
* Bude time-slot dočasne rezervovaný?
* Kedy vznikajú voľné time-sloty?
* Majú sa time-sloty generovať len na základe akcie používateľa alebo automaticky?


## Úlohy na nasledujúci týždeň
* Simona - prerobiť Komponent diagram
* Timotej - dorobiť State diagram
* Ondrej - dorobiť UML front-end class diagram
* David - dorobiť UML front-end class diagram
* Všetci - Rozdelenie implementácie, spraviť návrh 