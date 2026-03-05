# Timer - Časový spínač do automobilu
**pracovná verzia** 
Na PCB je bug - cievka relé je polarizovaná(!) a a ako na potvoru sú prívody + a - cievky relé prehodené.
Dám tu opravenú verziu, zatiaľ je tu chybná PCB,
 
## Popis
Časový spínač je určený na spínanie napájania pre ohrievaciu podložku na sedadlo auta.
Napája sa napätím 12 V a pomocou elektromagnetického relé spína záťaž 12V / 8A.
Elektronika je navrhnutá tak, aby vo vypnutom stave zariadenie neodoberalo žiaden prúd.
## Ovládanie
Časovač sa ovláda štyrmi tlačítkami, na zobrazenie je použitý OLED displej.
Čas je možné nastaviť v rozsahu 1 - 99 minút.

* On/Off - dlhé podržanie (2 sek.)  - zapnutie a vypnutie, krátke stlačenie - zmena predvoľby
* Plus   - zmena času - zvýšenie
* Minus  - zmena času - zníženie
* Mode   - dlhé podržanie - uloženie času do predvoľby, krátke stlačenie - zmena intervalu zvyšovania a znižovania času.

## Elektronika
Časovač riadi mikrokontrolér IC1 ATtiny3224. Napätie 5V na jeho napájanie dodáva lineárny stabilizátor IC2 typu L78L05 zo vstupného napätia 12 V. Spínanie napájania pripojeného spotrebiča a elektroniky časovača zabezpečuje relé K1. Požiadavka na napájanie časovača bola, aby vo vypnutom stave neodoberal z batérie žiaden prúd. Týmto sa napájacia časť stala trochu zložitejšou. 

Napájanie zapína kontakt relé K1. Cievka relé K1 je pripojená na kolektor tranzistora Q2 a je zopnutá, ak bázou tranzistora tečie prúd. To sa stane buď pri stlačení tlačidla S1, alebo keď mikrokontrolér "pridrží" napájanie napäťovou úrovňou HIGH (5V) na pine PA4. Dióda D4 chráni mikrokontrolér, na ktorého pin PA4 by sa inak dostalo napätie 12V zo stlačeného tlačidla S1. 

Signál stlačenia tlačidla S1 je tiež privedený na pin mikrokontroléra PA5 cez rezistor R1 a tranzistor Q1. Pri stlačení tlačidla sa tranzistor otvorí a na pine PA5 bude logická hodnota LOW (0 V). Pin PA5 má zapnutý interný pull-up rezistor. Dióda D3 oddeľuje obvod tlačidla S1 od signálu HIGH (5 V) z pinu PA4.

Zostávajúce tri tlačidlá spínajú pripojením na zem (GND) príslušné piny mikrokontroléra. Tieto piny majú tiež interný pull-up rezistor.

OLED displej je pripojený k mikrokontroléru cez I2C. 

Červená LED1 indikuje zopnuté relé.

## Schéma zapojenia
<img alt="image" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/sch-thumb.png" />

## Doska s plošnými spojmi - na PCB je bug, dám tu správnu verziu
DPS je obojstranná s rozmermi 96 x 60 mm Masky na výrobu DPS aj výrobné Gerber súbory sú v repozitári.

<img alt="image" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/pcb-top-thumb.png" />
<img alt="image" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/pcb-bottom-thumb.png" />
<img alt="image" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/pcb-assembly-thumb.png" />

## Softvér
Program pre mikrokontrolér je vytvorený v prostredí Arduino, do ktorého bola doinštalovaná podpora pre tento typ mikrokontroléra. Rozširujúca doska sa volá MegaTinyCore od Spence Konde (http://drazzy.com/package_drazzy.com_index.json)

Zobrazovanie na displeji je ovládané knižnicou U2G8, ktorú treba nainštalovať cez Library Manager.

Program je napísaný s ohľadom na bezpečné vypnutie časovača. Pri ladení sa stávalo, že mikrokontrolér po vypnutí sa znova zapol a zamrzol, hlavne vtedy, keď za kontaktom relé K1 bol bol elektrolytický kondenzátor s kapacitou niekoľko desiatok až stoviek uF. Tento "bug" s napájaním je vyriešený zapnutím Watchdog a BOD (brown out detector - detekcia poklesu napätia pod bezpečnú hodnotu), ktoré mikrokontrolér pri probléme bezpečne reštartujú. Zároveň hneď na začiatku behu programu je na pine PA4 udržiavaná 2 sekundy hodnota LOW, čo zabráni náhodnému zapnutiu časovača. Časovač sa zapína podržaním tlačidla S1 On/Off aspoň 2 sekundy.

Program do mikrokontroléra sa nahráva cez rozhranie UPDI vyvedené na konektor X1. Teda je potrebný programátor, ktorý sa na jednej strane zapojí do USB portu počítača a na druhej strane do konektora X1. 
Programátor sa dá jednoducho vyrobiť z prevodníka USB-to-Serial.

## Mechanická konštrukcia

<img alt="image" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/case-thumb.png" />

Krabička na časovač je vyrobená z dvoch dielov (top.stl, bottom.stl), ktoré sa spoja štyrmi skrutkami 3x25 so zapustenou hlavou a maticami M3.
Displej je podopretý dielom (support.stl) ktorý sa prilepí sa DPS v mieste displeja. 
Na tlačidlá sú nasadené okrúhle hmatníky s priemerom 12 mm na dištančných dieloch (dist.stl).


