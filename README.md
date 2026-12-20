 : ![fotka displaye](foto6.jpeg)
  H H  �� �Exif  MM *                  V       ^(              �i       f       H      H    �     0221�     �     0100�       �      Р      ��              ��(ICC_PROFILE   appl   mntrRGB XYZ �        acspAPPL    APPL                  ��     �-appl                                               
desc   �   0cprt  ,   Pwtpt  |   rXYZ  �   gXYZ  �   bXYZ  �   rTRC  �    chad  �   ,bTRC  �    gTRC  �    mluc          enUS       D i s p l a y   P 3mluc          enUS   4    C o p y r i g h t   A p p l e   I n c . ,   2 0 2 2XYZ       ��     �,XYZ       ��  =�����XYZ       J�  �7  
�XYZ       (8    ȹpara        ff  �  
Y  �  
[sf32     B  ����&
# RocnikovyProjekt
Fotbalový informační displej s Raspberry Pi Pico 2 W, který zobrazuje výsledky a tabulky fotbalových soutěží.
Fotbalový informační displej s Raspberry Pi Pico 2 W
1. Cíl ročníkového projektu
Cílem mého ročníkového projektu je vytvořit vlastní fotbalový informační displej, který bude zobrazovat aktuální fotbalové tabulky a výsledky odehraných zápasů.
Projekt je postaven na mikrokontroléru Raspberry Pi Pico 2 W s Wi-Fi modulem a barevném LCD displeji Waveshare Pico-LCD-1.8.
Zařízení získává fotbalová data z internetu pomocí rozhraní API Football-data.org. Stažená data následně zpracovává a zobrazuje na malém LCD displeji.
Displej je určen především pro fanoušky fotbalu, kteří chtějí mít přehled o výsledcích a pořadí týmů v několika soutěžích.
2. Co má projekt umět
Zařízení zobrazuje informace ze čtyř fotbalových soutěží:
Premier League
La Liga
Bundesliga
Liga mistrů
Hlavní funkce projektu:
Zobrazování tabulek jednotlivých soutěží.
Zobrazování posledních osmi odehraných zápasů.
Zobrazování výsledků zápasů.
Automatické přepínání mezi jednotlivými soutěžemi a obrazovkami.
Připojení k internetu pomocí Wi-Fi.
Automatické obnovování fotbalových dat každou hodinu.
Ukládání posledních stažených dat do paměti zařízení, aby se mohla zobrazit i při výpadku internetu.
Zobrazování klubových log na displeji.
3. Použitý hardware a software
Hardware
Součástka
Využití
Raspberry Pi Pico 2 W
Hlavní řídicí jednotka
Waveshare Pico-LCD-1.8
Barevný LCD displej
Powerbanka
Přenosné napájení zařízení
USB kabel
Napájení a programování
Software a programovací prostředí
Thonny IDE – prostředí pro psaní a nahrávání programu.
MicroPython – programovací jazyk použitý v zařízení.
Python 3 – použitý také při přípravě klubových log na počítači.
Football-data.org API – zdroj fotbalových dat.
GitHub – ukládání dokumentace a zdrojových souborů projektu.
4. Popis funkčnosti zařízení
Po zapnutí se nejprve načtou uložená data ze souboru football_data.json.
Následně se zařízení pokusí připojit k Wi-Fi síti. Pokud je připojení úspěšné, synchronizuje čas a stáhne aktuální fotbalové tabulky a výsledky zápasů.
Data se ukládají do paměti zařízení, takže při výpadku internetu může displej zobrazovat poslední uložené informace.
Na displeji se střídají obrazovky s tabulkami a výsledky zápasů. Obrazovky se automaticky přepínají po 15 sekundách.
Nová data se stahují každou hodinu.
Zobrazování tabulek
Tabulky zobrazují pořadí týmů, jejich zkratky, klubová loga a počet získaných bodů.
Zobrazování zápasů
Obrazovka zápasů zobrazuje posledních osm odehraných zápasů dané soutěže. Výsledky jsou rozdělené do dvou sloupců.
Názvy týmů jsou zobrazeny bíle a skóre fialovou barvou, aby bylo lépe rozeznatelné.
Klubová loga
Klubová loga jsou uložena přímo v Raspberry Pi Pico. Díky tomu není nutné je při každém spuštění znovu stahovat z internetu.
Loga byla pomocí samostatného Python skriptu upravena na malé rozměry a převedena do formátu RGB565, který používá LCD displej.
5. Postup realizace projektu
1. Seznámení s hardwarem
Nejprve jsem zapojil Raspberry Pi Pico 2 W s LCD displejem Waveshare Pico-LCD-1.8.
Poté jsem připravil potřebný ovladač displeje lcd.py a vyzkoušel základní zobrazování textu a barev.
2. Připojení k Wi-Fi
Dalším krokem bylo vytvoření programu pro připojení k bezdrátové síti.
Ověřil jsem, že se Raspberry Pi Pico 2 W dokáže připojit k internetu.
3. Získávání fotbalových dat
Pro získávání fotbalových informací jsem použil Football-data.org API.
Pomocí API jsem získal tabulky a výsledky zápasů ze čtyř vybraných soutěží.
4. Zobrazování dat na LCD
Následně jsem vytvořil funkce pro zobrazování tabulek a výsledků zápasů.
Upravoval jsem také rozložení textu, velikost jednotlivých prvků a barvy tak, aby byly informace na malém displeji dobře čitelné.
5. Ukládání dat
Přidal jsem ukládání dat do souboru football_data.json.
Tím jsem zajistil, že se poslední stažené informace zobrazí i v případě, že zařízení není připojené k internetu.
6. Přidání klubových log
Dalším vylepšením bylo přidání klubových log.
Protože displej má malé rozlišení, bylo nutné loga zmenšit a převést do vhodného grafického formátu.
Loga se ukládají do adresáře loga.
7. Grafické úpravy
Nakonec jsem upravoval vzhled displeje.
Přidal jsem barevné pruhy pro jednotlivé soutěže, upravil rozložení tabulek a výsledků a změnil barvu skóre zápasů na fialovou.
6. Problémy během realizace a jejich řešení
Během vývoje jsem narazil na několik problémů.
Problém s displejem
Na začátku bylo nutné správně nastavit ovladač LCD displeje a ověřit zapojení jednotlivých pinů.
Problém se podařilo vyřešit pomocí správného ovladače lcd.py.
Problém s barvami
Při testování jsem zjistil, že některé barevné hodnoty se na displeji zobrazují jinak, než jsem očekával.
Proto jsem jednotlivé barvy prakticky otestoval a upravil jejich hodnoty podle skutečného zobrazení.
Problém s diakritikou
Některé znaky nebyly na displeji správně zobrazovány.
Řešením bylo používat názvy bez diakritiky a kratší zkratky týmů.
Problém s klubovými logy
Původní loga byla při zmenšení na velmi malé rozměry špatně rozpoznatelná.
Proto jsem vytvořil více velikostí log a připravil je ve formátu RGB565.
Problém s prostředím Thonny
Při přípravě log jsem potřeboval použít klasický Python 3 a knihovnu Pillow. Thonny byl ale původně nastavený na MicroPython v Raspberry Pi Pico.
Musel jsem proto přepnout interpret na Local Python 3, vytvořit loga a následně se vrátit k MicroPythonu.
7. Cenová rozvaha
Následující tabulka obsahuje orientační ceny použitých součástek. Přesné ceny se mohou lišit podle prodejce a data nákupu.
Součástka
Orientační cena
Raspberry Pi Pico 2 W
200 Kč
Waveshare Pico-LCD-1.8
250 Kč
USB kabel
50 Kč
Powerbanka
300 kč
Celkem
800 Kč
Poznámka: Jedná se o orientační rozpočet, nikoliv o ověřené účtenkové ceny. Powerbanka a USB kabel mohou být již dostupné, takže skutečné dodatečné náklady mohou být nižší.
Použití API Football-data.org je závislé na podmínkách a limitech zvoleného tarifu. Při vývoji jsem využíval jeho dostupné rozhraní.
9. Současný stav projektu
V současnosti je funkční základní verze fotbalového informačního displeje.
Zařízení dokáže:
Připojit se k Wi-Fi.
Stahovat fotbalová data ze čtyř soutěží.
Zobrazovat tabulky a výsledky zápasů.
Zobrazovat uložená data i bez připojení k internetu.
Automaticky přepínat jednotlivé obrazovky.
Obnovovat data každou hodinu.
Zobrazovat klubová loga uložená v zařízení.
Projekt je naprogramovaný v MicroPythonu a spouští se automaticky po zapnutí Raspberry Pi Pico.
10. Možná budoucí vylepšení
Do budoucna bych chtěl projekt dále rozšířit například o:
Přidání dalších fotbalových soutěží.
Zlepšení grafického vzhledu a čitelnosti displeje.
Větší klubová loga.
Zobrazování dalších statistik týmů.
Zobrazení nadcházejících zápasů.
Vylepšení úspory energie při napájení z powerbanky.
11. Použité zdroje
KONTAKT’S. Installing MicroPython on RPi Pico 2 W | Download, Flash, and Program in Thonny IDE! [online]. YouTube, 12. 3. 2025. Dostupné z: https://www.youtube.com/watch?v=Vb35xoWKr1M [cit. 17. 12. 2026].
RONSTECHHUB. Raspberry Pi Pico 2W Setup | MicroPython | Circuit Python | Thonny IDE | 2026 [online]. YouTube, 17. 2. 2025. Dostupné z: https://www.youtube.com/watch?v=3qTxBXVQ4yo [cit. 17. 12. 2026].
OPENAI. ChatGPT [online]. Dostupné z: https://chatgpt.com/ [cit. 17. 12. 2026].Využito jako pomocný nástroj při tvorbě programu, řešení problémů a přípravě dokumentace.
Football-data.org – API a dokumentace: https://www.football-data.org/documentation/quickstart
Waveshare – stránky výrobce a dokumentace displeje: https://www.waveshare.com/
13. Poděkování
Při realizaci projektu jsem využíval pomoc AI asistenta ChatGPT při řešení programovacích problémů, návrhu grafiky a úpravách zdrojového kódu.
Vlastní realizace zahrnovala sestavení zařízení, nastavení hardwaru, testování displeje, přípravu dat, tvorbu a úpravy programu a řešení problémů během vývoje.
