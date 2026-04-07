# Timer - Časový spínač do automobilu
 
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
<img alt="Schéma" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/Schematics-1.3.png" />

## Doska s plošnými spojmi
DPS je obojstranná s rozmermi 96 x 60 mm Masky na výrobu DPS aj výrobné Gerber súbory sú v repozitári.

<img alt="DPS vrch" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/PCB-Top-1.3.png" />
<img alt="DPS spodok" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/PCB-Bottom-1.3.png" />
<img alt="Osadenie" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/Assembly-1.3.png" />

## Softvér
Program pre mikrokontrolér je vytvorený v prostredí Arduino, do ktorého bola doinštalovaná podpora pre tento typ mikrokontroléra. Rozširujúca doska sa volá MegaTinyCore od Spence Konde (http://drazzy.com/package_drazzy.com_index.json)

Zobrazovanie na displeji je ovládané knižnicou U2G8, ktorú treba nainštalovať cez Library Manager.

Program je napísaný s ohľadom na bezpečné vypnutie časovača. Pri ladení sa stávalo, že mikrokontrolér po vypnutí sa znova zapol a zamrzol, hlavne vtedy, keď za kontaktom relé K1 bol bol elektrolytický kondenzátor s kapacitou niekoľko desiatok až stoviek uF. Tento "bug" s napájaním je vyriešený zapnutím Watchdog a BOD (brown out detector - detekcia poklesu napätia pod bezpečnú hodnotu), ktoré mikrokontrolér pri probléme bezpečne reštartujú. Zároveň hneď na začiatku behu programu je na pine PA4 udržiavaná 2 sekundy hodnota LOW, čo zabráni náhodnému zapnutiu časovača. Časovač sa zapína podržaním tlačidla S1 On/Off aspoň 2 sekundy.

Program do mikrokontroléra sa nahráva cez rozhranie UPDI vyvedené na konektor X1. Teda je potrebný programátor, ktorý sa na jednej strane zapojí do USB portu počítača a na druhej strane do konektora X1. 
Programátor sa dá jednoducho vyrobiť z prevodníka USB-to-Serial.

## Mechanická konštrukcia

<img alt="image" src="https://github.com/mateuskoOAMDG/Time-switch-for-Pavol/blob/main/images/case-thumb.png" />

Krabička na časovač je vyrobená z dvoch dielov (case-top.stl, case-bottom.stl), ktoré sa spoja štyrmi skrutkami 3x25 so zapustenou hlavou a maticami M3.
Displej je podopretý dielom (spacer-for-display.stl) ktorý sa prilepí sa DPS v mieste displeja. 
Na tlačidlá sú nasadené okrúhle hmatníky s priemerom 12 mm na dištančných dieloch (button-spacer.stl).

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/matth/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/matth/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:windowtext;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->

</head>

<body link="#467886" vlink="#96607D">


Name | Timer v 1.3 v1 |   |   |  
-- | -- | -- | -- | --
Exported by | mattheusko |   |   |  
Time of Export | 7. 4. 2026 12:21 |   |   |  
  |   |   |   |  
Reference Designators | Quantity | Value | Package |  
  | 1 |   | Board |  
12V | 1 | TERMINAL_2X_5MM_10A |   | terminal
C1 | 1 | 330n |   | ceramic capacitor
C2, C3 | 2 | 100n |   | ceramic capacitor
D1, D2 | 2 | 1N4007 |   | diode
D3, D4, D5 | 3 | 1N5818 |   | schottky diode
IC1 | 1 | ATtiny3224 | SOIC14 | MCU
IC2 | 1 | L78L05 | TO92 | stabilizer 5V
K1 | 1 | G6C-1117P-US |   | relay
LED1 | 1 | LED red 3mm |   | led
Q1, Q2 | 2 | BC337 | TO92 | transistor NPN
R1, R2, R4 | 3 | 1k | 0207/10 | resistor
R3 | 1 | 10k | 0207/10 | resistor
S1, S2, S3, S4 | 4 | B3F-4050 |   | switch TACT 12mm
U1 | 1 | OLED 128x64 0,91' |   | OLED display I2C, 0,91'
X1 | 1 | UPDI | 1X03 | pin strip; 3 pins
X2 | 1 | TERMINAL_2X_5MM_10A |   | terminal



</body>

</html>

