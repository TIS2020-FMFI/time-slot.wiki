## Zápisnica zo stretnutia so zadávateľom

**Dátum:** 16.10.2020

**Čas:** 10:00 - 10:45

**Prítomní:** David Vachálek, Timotej Zimka

## Agenda

Stretnutie členov tímu so zadávateľom, prediskutovanie najnovších otázok ohľadom funkcií softvéru.

## Výsledky stretnutia

* Rozdelenie role *Dispečer* na dve - *Interný dispečer* a *Dispečer dopravcu*. Dispečer dopravcu by cez aplikáciu vedel hlásiť údaje o kamióne, vodičovi a príchode internému dispečerovi. Teda aj dispečer dopravcu bude mať možnosť rezervovať si jednotlivé time-sloty. To je vlastne status, ktorý je cieľom tohto projektu.

  * Interný dispečer by vytváral voľné časové okná (do ktorých sa môžu následne hlásiť dispečeri dopravcov).
  * Dispečer dopravcu má možnosť si vybrať z voľných time-slotov a zarezervovať si ho.
  * Túto komunikáciu a žiadosť o pridelenie time-slotu by následne interný dispečer potvrdil (teda z jeho strany ide o validáciu).
  * Možná je ale aj komunikácia "opačným smerom" - teda aj interný dispečer môže zaregistrovať dopravcu na konkrétny time-slot, napr. po predošlej telefonickej komunikácii (toto je pre prípad, ak napr. dopravca nemá k dispozícii pripojenie a pod.)

* Systém ratingov je skôr považovaný za rozšírenie (zrejme by bolo vhodné zaradiť ho do B-čkových požiadaviek), nutná implementácia je pre možnosť komunikácie medzi dispečerom dopravcu a interným dispečerom.

* V areáli je jedna vrátnica, v ktorej sa striedajú vrátnici. V jednej chvíli bude mať ale vždy službu iba jeden vrátnik, teda stačí iba jeden používateľ s rolou vrátnika.

* Jedná sa o aplikáciu, ktorú budú využívať aj tretie strany (nie iba pracovníci GEFCO), teda klient-server riešenie nie je úplne ideálne. Lepšou alternatívou by bola webová aplikácia, na ktorú by externý dopravca dostal link, pomocou ktorého by dostal prístup na stránku s možnosťou rezervácie time-slotov.

  * Riešenie klient-server by nepripadalo do úvahy, nakoľko by bolo ťažké presvedčiť všetkých dopravcov a klientov o inštalácii dodatočnej aplikácie.
  * Aplikácia klient-server by musela jedine fungovať s nejakou webovou nadstavbou, určenou pre dopravcov.
  * Pre dopravcov by mal byť proces jednoduchý, teda pošle sa dopravcovi link, zarezervujú si okno a tým to pre nich končí.

* Webová aplikácia musí byť samostatná - teda nie implementovaná do nejakej existujúcej stránkovej štruktúry firmy GEFCO. Mala by fungovať na samostatných serveroch (firmy GEFCO).

   * Za nich asi riešenie od Microsoftu, databáza ideálne taktiež SQL.. keď budeme mať detaily, treba im ich poslať.
   * Registrácia by nemala byť - tú by riešil admininstrátor, ktorý by v databáze vytvoril dopravcu a vygeneroval mu prístupové údaje. Tie by sa poskytli danému dopravcovi spolu s adresou, kde sa má prihlasovať.

* Počty dodávateľov sa pohybujú v stovkách (momentálne zhruba 150-200 dodávateľov). Testovanie aplikácie by bolo možné na nejakej množine "zodpovedných" dodávateľov, s počtom možno 10, avšak plné nasadenie do prevádzky malo fungovať pre všetkých, tj. 150-200 dodávateľov.

* Evidujú zhruba 900-1000 kamiónov týždenne. To činí zhruba 4 objednávky na dodávateľa na týždeň, avšak rozmedzie je veľké.

* História objednávok - zobrazovanie histórie time-slotov v kalendári nie je dôležité, avšak padá do úvahy export starých dát. Aplikácia by teda mohla obsahovať funkciu exportu dát na ich uchovávanie na dlhú dobu (týždne, mesiace, príp. aj roky), napr. vo forme dokumentov formátu `xlsx`.

   * Možný nástroj pre túto funkciu je Power BI.
   * Táto funkcia je skôr považovaná za nadstavbu (zrejme by bolo vhodné zaradiť ju do B-čkových požiadaviek).

* Príjem nových rezervácií zvykne fungovať na týždennej báze, teda v stredu alebo vo štvrtok sa posiela dopravcom zoznam nákladov a čas, kedy by mali byť vyrobené (napr. "budúci týždeň zobrať nákladku do Paríža"), od dopravcu sa následne požaduje spätná väzba - "áno, vyzdvihnem s kamiónom číslo 123 tento náklad". Je tam teda týždenný planning vopred, ale dopravca by mal mať možnosť si to upravovať.

   * Scenár môže byť že sa dohodnú na vyzdvihnutie nákladky, ktorá ešte nie je vyrobená, ale v naplánovaný deň vyrobená bude.

* Mailom by nám mal poslať mapu areálu, na ktorej budú vidieť jednotlivé nákladné plošiny. Ich počet je fixný a nemení sa (aplikácia s tým môže počítať).

* Potrebné údaje zadávané pri vytváraní objednávky - *meno dopravcu* (to by bolo automaticky, keďže daný dopravca bude mať k aplikácii prístup (teda bude jej používateľom)), *evidenčné číslo kamiónu*, *meno a priezvisko vodiča* (vodiči môžu byť aj dvaja, v takom prípade sú potrebné mená oboch).

* Vrátnik by mal mať možnosť spätného potvrdzovania príchodov. Avšak nemá zmysel aby si spätne dohľadával kamióny ktoré neprišli, pre vrátnika to musí byť jednoduché riešenie, mal by iba vidieť zoznam kamiónov, evidenčné čísla kamiónov ktoré prichádzajú a akonáhle príde niekto mimo svojho planningu, mal by ho poslať preč a následne daný dopravca by mal vykomunikovať nový time-slot s interným dispečerom, aby sa znovu obrátil k vrátnikovi na nový čas, kedy príde.

* Nákladka trvá 1,5h - 2h. S rezervou by mal byť čas nakladania nastavený na 2,5h pre kamión.

   * Teda ak si dopravca zarezervuje čas príchodu o 11:00, okno sa automaticky zabookuje do 13:30.

* Administrátorov môže byť viacero (napr. pre prípad choroby). Systém by mal fungovať tak, aby pre každú rolu bolo možné nadefinovať viacero používateľov.

* Ilustráciu procesu akým to všeobecne funguje nám všetkým poslal na mail (obsahujúci obrázok `timeslot.JPG`).

* Pre ilustráciu ukázali [TimeSlotControl](https://www.timeslotcontrol.com/) - zhruba ako vypadá systém na inšpiráciu.

* Ohľadom možných časov nakladania nám ešte pošlú presné informácie. Väčšinou to býva od pondelka do piatku, víkendy sú výnimočné, v softvéri by mohol byť celý týždeň (v nedeľu sa avšak nejazdí), dispečer by podľa potreby vedel otvoriť ďalší nákladkový deň, teda napríklad v sobotu.

   * Dispečer by teda vedel pridať sobotu a dopravcovia by sa tak vedeli prihlasovať aj na sobotu. 
   * V bežnej prevádzke je to iba pondelok - piatok.

###### Zostávajúce otázky

* Po zanalyzovaní týchto požiadaviek zrejme ďalšie otázky na IT oddelenie.

   * Kontakt: IT manažér Ján Šifta, jan.sifta@gefco.net