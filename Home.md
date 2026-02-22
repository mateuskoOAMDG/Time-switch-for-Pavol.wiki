# Timer - Časový spínač do automobilu
## Popis
Časový spínač je určený na spínanie napájanie pre ohrievaciu podložku na sedadlo auta.
Napája sa napätím 12 V a pomocou elektromagnetického relé spína záťaž 12V / 8A.
Elektronika je navrhnutá tak, aby vo vypnutom stave zariadenie neodoberalo žiaden prúd.
## Ovládanie
Časovač sa ovláda štyrmi tlačítkami, na zobrazenie je použitý OLED displej.
Čas je možné nastaviť v rozsahu 1 - 99 minút.

* ON/OFF - dlhé podržanie (2 sek.)  - zapnutie a vypnutie, krátke stlačenie - zmena predvoľby
* Plus   - zmena času - zvýšenie
* Minus  - zmena času - zníženie
* Mode   - dlhé podržanie - uloženie času do predvoľby, krátke stlačenie - zmena intervalu zvyšovania a znižovania času.

## Elektronika
Časovač riadi mikrokontrolér ATtiny3224. Napätie 5V na jeho napájanie dodáva lineárny stabilizátor zo vstupného napätia 12 V. Spínanie napájania pripojeného spotrebiča zabezpečuje relé K1. Cievka relé je pripojená na kolektor tranzistora Q2 a je zopnutá, ak bázou tranzistora tečie prúd. To sa stane buď pri stlačení tlačidla S1, alebo keď mikrokontrolér dá napäťovú úroveň HIGH (5V) na pinu PA4. Dióda D4 chráni mikrokontrolér, na ktorého PIN PA4 by sa inak mohlo dostať napätie 12V zo stlačeného tlačidla S1. 
Signál stlačenia tlačidla S1 je tiež privedený na pin mikrokontroléra PA5 cez rezistor R1 a tranzistor Q1. Pri stlačení tlačidla sa tranzistor otvorí a na pine PA5 bude logická hodnota LOW (0 V). Dióda D3 oddeľuje obvod tlačidla S1 od signálu z pinu PA4. Toto na prvý pohľad komplikované riadenie napájania časovača zabezpečuje, že vo vypnutom stave elektronika neodoberá žiaden prúd. Vlastne 


