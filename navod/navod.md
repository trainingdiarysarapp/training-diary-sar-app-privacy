<link rel="stylesheet" href="navod.css">

<div class="navod" lang="cs" markdown="1">

<div class="titulni" markdown="1">

<div class="hlavicka" markdown="1">

<img class="logo" src="obrazky/logo.png" alt="Ikona aplikace SAR Deník">

# SAR Deník – uživatelský návod

<p class="podtitul">Tréninkový deník psovoda záchranářského psa · verze aplikace 1.0<span class="jen-web"> · <a href="pdf/navod.pdf">PDF ke stažení</a> · <a href="guide.html">English version</a> · <a href="../">Zásady ochrany soukromí</a> · <a href="../podpora.html">Podpora</a></span></p>

</div>

<p class="uvod-perex">SAR Deník je tréninkový deník pro psovody záchranářských psů, pro plošné i sutinové vyhledávání.</p>

<p class="uvod-nadpis">Proč SAR Deník vznikl</p>

Dobrý trénink záchranářského psa stojí na tom, že víte, co už umí, kde chybuje a co dlouho netrénoval. Z paměti nebo z poznámek na papíře se to po desítkách tréninků zjišťuje těžko. SAR Deník proto vznikl jako jednoduchý způsob, jak si trénink zapsat hned v terénu a později se k němu vrátit.

<p class="uvod-nadpis">S čím vám pomůže</p>

- **Zapsat** trénink během chvilky, většinou jen klepnutím na dlaždice.
- **Najít** podobné situace, třeba stejný terén, počasí nebo typ figuranta.
- **Vidět**, jak se pes zlepšuje, kde chybuje a co je potřeba procvičit.
- **Rozhodovat** o dalších trénincích podle skutečných záznamů, ne podle dojmu.

Funguje bez internetu a bez účtu. Všechno, co zapíšete, zůstává zašifrované jen ve vašem telefonu. Ven se data dostanou jen tehdy, když sami uložíte zálohu nebo export do CSV.

<div class="obsah">
<strong>Obsah</strong>
<p class="rychly"><a href="#start"><span class="nazev">Rychlý start</span><span class="strana"></span></a></p>
<ol>
<li><a href="#kap1"><span class="nazev">První spuštění: profil a psi</span><span class="strana"></span></a></li>
<li><a href="#kap2"><span class="nazev">Zápis tréninku</span><span class="strana"></span></a></li>
<li><a href="#kap3"><span class="nazev">Přehled tréninků</span><span class="strana"></span></a></li>
<li><a href="#kap4"><span class="nazev">Detail tréninku a úpravy</span><span class="strana"></span></a></li>
<li><a href="#kap5"><span class="nazev">Najít a filtrovat</span><span class="strana"></span></a></li>
<li><a href="#kap6"><span class="nazev">Statistiky</span><span class="strana"></span></a></li>
<li><a href="#kap7"><span class="nazev">Nastavení profilu</span><span class="strana"></span></a></li>
<li><a href="#kap8"><span class="nazev">Zálohy a přenos na nový telefon</span><span class="strana"></span></a></li>
<li><a href="#kap9"><span class="nazev">Nastavení aplikace</span><span class="strana"></span></a></li>
<li><a href="#kap10"><span class="nazev">Časté otázky</span><span class="strana"></span></a></li>
</ol>
</div>

<div class="opravneni">
<p><strong>Oprávnění, o která aplikace žádá</strong></p>
<p><strong>Poloha, jen při používání aplikace.</strong> Slouží jen k uložení místa tréninku (GPS souřadnic). Telefon se na ni zeptá až ve chvíli, kdy v kroku <em>Místo</em> poprvé klepnete na <em>Načíst polohu</em>, nikdy předem. Souřadnice se uloží jen k tréninku v telefonu a nikam se neodesílají. Když přístup odmítnete, aplikace funguje dál: místo zadáte ručně, vyberete obec nebo napíšete souřadnice. Povolit ho jde i později v nastavení telefonu. Android nabídne přesnou nebo přibližnou polohu; pro souřadnice místa je vhodnější přesná.</p>
<p><strong>O nic dalšího aplikace nežádá:</strong> ani o internet (verze pro Android oprávnění k internetu vůbec nemá), polohu na pozadí, fotky, fotoaparát, mikrofon, kontakty, oznámení nebo Face ID. Zálohy a exporty ukládáte přes systémový dialog pro soubory nebo sdílení, takže aplikace nepotřebuje přístup k úložišti telefonu. Šifrovací klíč databáze leží v systémové schránce na klíče (Klíčenka na iPhonu, Keystore na Androidu) a na tu se telefon neptá.</p>
</div>

</div>

## Rychlý start {#start}

Na první trénink stačí čtyři kroky. Podrobnosti jsou v kapitolách 1 až 8.

1. **Profil:** při prvním spuštění klepněte na *+ Nový profil* a zadejte své jméno (kapitola 1).
2. **Pes:** v profilu otevřete vpravo nahoře *Nastavení profilu* a v části Psi zvolte *+ Přidat psa* (kapitola 1).
3. **Trénink:** v přehledu klepněte na *+ trénink* a projděte průvodce. Co nevíte nebo nechcete zadat, přeskočte. Nakonec klepněte na *Uložit trénink* (kapitola 2).
4. **Záloha:** občas uložte zálohu mimo telefon: *Nastavení profilu* → *Uložit zálohu do souboru*, zadejte heslo a soubor si uložte nebo pošlete (kapitola 8).

> **Tip:** Krok nebo údaj, který nepoužíváte, schovejte přes *Nezobrazovat*. Průvodce pak bude kratší (kapitola 2).

## 1. První spuštění: profil a psi {#kap1}

Než začnete zapisovat tréninky, založte si profil a přidejte psy.

### Profil

Při prvním spuštění vás aplikace přivítá. Klepněte na *+ Nový profil* a zadejte své jméno. Máte-li zálohu z jiného telefonu, zvolte místo toho *Obnovit ze zálohy* (kapitola 8). Pod profilem se ukládají vaši psi a tréninky. V jednom telefonu může mít profil víc psovodů <span class="ref-obr">(viz obr. <a class="obr" href="#obr-prvni-spusteni">níže</a>)</span>.

Na úvodní obrazovce <span class="ref-obr">(viz obr. <a class="obr" href="#obr-prvni-spusteni">níže</a>)</span>: <span class="znacka">1</span> *Nastavení aplikace*, <span class="znacka">2</span> *+ Nový profil*, <span class="znacka">3</span> *Obnovit ze zálohy*.

<div class="obrazky">
<figure id="obr-prvni-spusteni" class="znacky"><img src="obrazky/prvni-spusteni-znacky.png" alt="První spuštění bez profilu – očíslované značky jsou popsané v textu"><figcaption>První spuštění: + Nový profil nebo Obnovit ze zálohy</figcaption></figure>
<figure id="obr-profily"><img src="obrazky/profily.png" alt="Úvodní obrazovka s výběrem profilu"><figcaption>Úvodní obrazovka: výběr profilu a + Nový profil</figcaption></figure>
</div>

> **Tip:** Ozubené kolo na úvodní obrazovce otevírá *Nastavení aplikace* (jazyk, vzhled, zálohy, informace o aplikaci).

<h3 class="nova-strana">Psi</h3>

1. Otevřete profil. Vpravo nahoře klepněte na ikonu *Nastavení profilu* (postavička s ozubeným kolem) a v části *Psi* zvolte *+ Přidat psa*. Vyplňte jméno, nepovinně plemeno, datum narození a poznámku a vyberte barvu, kterou se jméno psa zvýrazní <span class="ref-obr">(viz obr. <a class="obr" href="#obr-nastaveni-profilu">níže</a>)</span>.
2. Máte-li víc psů, hvězdičkou označte *výchozího psa*. Ten se předvybere při zápisu tréninku. Šipkami změníte pořadí psů.

Psa otevřete klepnutím na jeho kartu v *Nastavení profilu*. Upravíte tam jméno, plemeno, datum narození (*Vymazat* ho odebere), poznámku a *barvu jména psa*, kterou se pes zvýrazní v přehledu, detailu a průvodci. Psa tu můžete i *archivovat* nebo smazat <span class="ref-obr">(viz obr. <a class="obr" href="#obr-uprava-psa">níže</a>)</span>.

V *Nastavení profilu* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-nastaveni-profilu">níže</a>)</span>: <span class="znacka">1</span> otevření psa, <span class="znacka">2</span> výchozí pes, <span class="znacka">3</span> pořadí psů, <span class="znacka">4</span> *+ Přidat psa*, <span class="znacka">5</span> *Smazaní psi a tréninky*.

<div class="obrazky">
<figure id="obr-nastaveni-profilu" class="znacky"><img src="obrazky/nastaveni-profilu-znacky.png" alt="Nastavení profilu se seznamem psů – očíslované značky jsou popsané v textu"><figcaption>Nastavení profilu: jméno profilu, psi a + Přidat psa</figcaption></figure>
<figure id="obr-uprava-psa"><img src="obrazky/uprava-psa.png" alt="Úprava psa"><figcaption>Úprava psa: údaje a barva jména psa</figcaption></figure>
</div>

## 2. Zápis tréninku {#kap2}

V přehledu klepněte na *+ trénink*. Průvodce vás provede krok po kroku. Nahoře vidíte, ve kterém kroku jste („Krok 8 z 15“) a u kterého psa, kola a figuranta <span class="ref-obr">(viz obr. <a class="obr" href="#obr-pruvodce">níže</a>)</span>.

### Jak se průvodce ovládá

<div class="obrazky vpravo">
<figure id="obr-pruvodce" class="znacky"><img src="obrazky/pruvodce-znacky.png" alt="Krok Figurant – očíslované značky jsou popsané v textu"><figcaption>Figurant: typ figuranta a odbíhající / již založen</figcaption></figure>
</div>

- Hodnoty vybíráte klepnutím na dlaždice. Druhým klepnutím výběr zrušíte.
- **Další** posune průvodce dál. Když v kroku nic nevyberete, tlačítko se jmenuje *Přeskočit*: krok se vynechá a údaj zůstane nezadaný. Nezadané údaje se nezapočítávají do filtrů ani do statistik, takže nic nezkreslí.
- **Jiné…** umožní napsat vlastní hodnotu. Aplikace si ji zapamatuje a příště ji nabídne mezi dlaždicemi (s ikonou tužky). Když vlastní dlaždici **podržíte prstem**, můžete ji přejmenovat nebo odebrat z nabídky.
- **Nezobrazovat** u kroku nebo pole ho schová ze všech příštích tréninků. Aplikace potvrdí „Skryto. Vrátíte v nastavení profilu.“ Vrátit ho jde v *Nastavení profilu* → *Zadávání tréninku* (kapitola 7<span class="ref-obr">, viz obr. <a class="obr" href="#obr-nastaveni-kroky">níže</a></span>).
- **Stejné jako předchozí kolo** nebo *Stejné jako u psa …* zkopíruje už zadané údaje (např. počasí nebo figuranty).
- Rozepsaný trénink se ukládá průběžně. Když průvodce zavřete, v přehledu najdete *Rozepsaný trénink* s volbou *Pokračovat* nebo *Zahodit* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-rozepsany">níže</a>)</span>.

Popis obrazovky průvodce <span class="ref-obr">(viz obr. <a class="obr" href="#obr-pruvodce">níže</a>)</span>: <span class="znacka">1</span> krok, ve kterém jste, <span class="znacka">2</span> pes, kolo a figurant, ke kterým údaje zadáváte, <span class="znacka">3</span> dlaždice, <span class="znacka">4</span> *Jiné…* pro vlastní hodnotu, <span class="znacka">5</span> *Nezobrazovat*, <span class="znacka">6</span> *Zpět* a *Další* / *Přeskočit*.

### Kroky průvodce

Podle druhu hledání a nastavení se některé kroky neukazují.

| Krok | Co zadáváte |
| --- | --- |
| Druh hledání | Plošné nebo sutinové. Předvybere se druh posledního tréninku. Když trénujete jen jeden druh, otázku vypnete v *Nastavení profilu* → *Zadávání tréninku* → *Ptát se na druh hledání*: NE. |
| Datum a čas | Předvyplněné aktuálním časem, jde změnit <span class="ref-obr">(viz obr. <a class="obr" href="#obr-datum">níže</a>)</span>. |
| Místo tréninku | Obec nebo město. *Načíst polohu* uloží GPS souřadnice telefonu (zobrazí i UTM, jdou zkopírovat nebo otevřít v Mapy.com). Souřadnice jde i napsat ručně <span class="ref-obr">(viz obr. <a class="obr" href="#obr-misto">níže</a> a <a class="obr" href="#obr-poloha">níže</a>)</span>. |
| Psi | Kteří psi na tréninku byli. Trénink jde uložit i bez psa. |
| Počet kol | Další kolo jde přidat i později ve shrnutí. |

<div class="obrazky">
<figure id="obr-datum"><img src="obrazky/datum.png" alt="Krok Datum a čas"><figcaption>Datum a čas: předvyplněný aktuální čas</figcaption></figure>
<figure id="obr-misto"><img src="obrazky/misto.png" alt="Krok Místo tréninku"><figcaption>Místo tréninku: obce z dřívějších tréninků a Jiné…</figcaption></figure>
<figure id="obr-poloha"><img src="obrazky/poloha.png" alt="Načtená poloha GPS, souřadnice zakryté"><figcaption>Načtená poloha: kopírování GPS a UTM, Mapy.com (souřadnice zakryté)</figcaption></figure>
</div>

> **Poloha:** aplikace se na přístup k poloze zeptá až při prvním klepnutí na *Načíst polohu* a čte ji jen v tu chvíli. Když přístup odmítnete, místo zadáte ručně. Načtená poloha je poloha telefonu: pokud trénink zapisujete doma, polohu nenačítejte.

| Krok | Co zadáváte |
| --- | --- |
| Typ tréninku | Klasický trénink, dlouhodobá práce nebo vlastní typ. U dlouhodobé práce přidáváte části tlačítky (u plošného *+ Přesun*, *+ Sektor*, *+ Úsek*) a ke každé jde zapsat nepovinnou délku nebo plochu (m, km, m², ha). Přidané části řadíte šipkami, ✕ část odebere. U sutinového hledání se ke klasickému tréninku přidává typ sutiny, viz níže <span class="ref-obr">(obr. <a class="obr" href="#obr-dlouhodoba-prace">níže</a>)</span>. |
| Zaměření tréninku | Např. samostatnost, značení, rušivky, motivace. Platí pro celý trénink <span class="ref-obr">(viz obr. <a class="obr" href="#obr-zamereni">níže</a>)</span>. |
| Počasí a teplota | Počasí, vítr, pravidelnost větru, teplota, denní doba <span class="ref-obr">(viz obr. <a class="obr" href="#obr-pocasi">níže</a>)</span>. |

<div class="obrazky">
<figure id="obr-dlouhodoba-prace"><img src="obrazky/dlouhodoba-prace.png" alt="Typ tréninku Dlouhodobá práce s tlačítky pro části"><figcaption>Dlouhodobá práce: části se přidávají tlačítky + Přesun, + Sektor, + Úsek</figcaption></figure>
<figure id="obr-zamereni"><img src="obrazky/zamereni.png" alt="Krok Zaměření tréninku"><figcaption>Zaměření tréninku: lze vybrat víc možností</figcaption></figure>
<figure id="obr-pocasi"><img src="obrazky/pocasi.png" alt="Krok Počasí a teplota"><figcaption>Počasí a teplota: počasí, vítr, teplota, denní doba</figcaption></figure>
</div>

| Krok | Co zadáváte |
| --- | --- |
| Figuranti | Počet figurantů v kole (0 = prázdné kolo, nejvýš 50). U plošného i počet předmětů (věc, kterou pes hledal a označil, např. bota) a u obou druhů počet falešných nálezů (pes značil místo, kde osoba není). Každý figurant, předmět a falešný nález má pak svůj krok <span class="ref-obr">(viz obr. <a class="obr" href="#obr-figuranti">níže</a>)</span>. |
| Figurant | Údaje o figurantovi, podrobně níže v části Figurant, předmět a falešný nález. |
| Předmět, falešný nález | Údaje o každém předmětu a falešném nálezu, viz níže. |
| Výsledek kola | Smajlík: V pořádku, Neutrální, Špatný. |
| Shrnutí a uložení | Kontrola všeho zadaného a uložení, viz níže. |

<div class="obrazky">
<figure id="obr-figuranti"><img src="obrazky/figuranti.png" alt="Krok Figuranti s počty"><figcaption>Figuranti: počet figurantů, předmětů a falešných nálezů</figcaption></figure>
</div>

### Figurant, předmět a falešný nález

U každého figuranta průvodce postupně nabídne tyto údaje (každý jde přeskočit nebo vypnout přes *Nezobrazovat*):

- **Typ figuranta** (sedící, ležící, stojící, chodící, ve výšce, skupinka) a *Odbíhající / Již založen*.
- **Nalezení** (nalezen / nenalezen), u nalezeného *délka práce do nalezení* a *jak ho pes našel* (nosem, na oči<span class="ref-obr">, viz obr. <a class="obr" href="#obr-figurant-nalezeni">níže</a></span>).
- **Psovod znal polohu figuranta** (ano, ne, orientačně).
- **Prostor** (les, louka, pole) a *druh cesty*, *viditelnost* (zakrytý, nezakrytý) a *druh zákrytu* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-figurant-viditelnost">níže</a>)</span>.
- **Nestandardní situace** a které (mluvící, pohybující se, osoby blízko sebe, míchání pachů, za překážkou; pod *Další situace* jsou další, např. u stroje, u budovy, jídlo, krev<span class="ref-obr">, viz obr. <a class="obr" href="#obr-figurant-situace">níže</a></span>).
- **Štěky** (počet, tlačítky + a − nebo vlastní číslo 0–300), *typ odměny* a zda ji *figurant měl u sebe* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-figurant-steky">níže</a>)</span>.
- **Známost** figuranta pro psa, *pohlaví*, *věk* a nepovinně *jméno* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-figurant-znamost">níže</a>)</span>.
- **Výsledek označení** (v pořádku, problém, nevím). U problému vyberete, *co bylo problémem* (např. odešel, přestal štěkat, kouká po psovodovi, kontakt<span class="ref-obr">, viz obr. <a class="obr" href="#obr-figurant-oznaceni">níže</a></span>).
- **Kdo ukončil a odměnil značení** a *poznámka*.

*Předmět* má typ (bota, čepice, batoh, rukavice, oblečení, klíče, telefon, doklady / peněženka) a podobné údaje jako figurant: nalezení, délku práce, prostor, známost, výsledek označení a poznámku. U *falešného nálezu* zadáte, *kdo ho vyhodnotil* (pes, psovod), jaké bylo *značení psa* (přesvědčivé, nejisté, jen mírná reakce) a poznámku <span class="ref-obr">(viz obr. <a class="obr" href="#obr-predmet">níže</a> a <a class="obr" href="#obr-falesny-nalez">níže</a>)</span>.

<div class="obrazky">
<figure id="obr-figurant-nalezeni"><img src="obrazky/figurant-nalezeni.png" alt="Nalezení a délka práce"><figcaption>Nalezení, délka práce do nalezení a jak pes nalezl</figcaption></figure>
<figure id="obr-figurant-viditelnost"><img src="obrazky/figurant-viditelnost.png" alt="Viditelnost a druh zákrytu"><figcaption>Viditelnost a druh zákrytu</figcaption></figure>
<figure id="obr-figurant-situace"><img src="obrazky/figurant-situace.png" alt="Další nestandardní situace"><figcaption>Nestandardní situace: rozbalené Další situace</figcaption></figure>
<figure id="obr-figurant-steky"><img src="obrazky/figurant-steky.png" alt="Štěky a odměna"><figcaption>Štěky a typ odměny</figcaption></figure>
<figure id="obr-figurant-znamost"><img src="obrazky/figurant-znamost.png" alt="Známost, pohlaví a věk"><figcaption>Známost, pohlaví a věk figuranta</figcaption></figure>
<figure id="obr-figurant-oznaceni"><img src="obrazky/figurant-oznaceni.png" alt="Výsledek označení a co bylo problémem"><figcaption>Výsledek označení Problém a co bylo problémem</figcaption></figure>
<figure id="obr-predmet"><img src="obrazky/predmet.png" alt="Krok Předmět"><figcaption>Předmět: typ předmětu a nalezení</figcaption></figure>
<figure id="obr-falesny-nalez"><img src="obrazky/falesny-nalez.png" alt="Krok Falešný nález"><figcaption>Falešný nález: kdo vyhodnotil a značení psa</figcaption></figure>
</div>

### Sutinové hledání

Průvodce je stejný, liší se nabídky:

- **Typ tréninku:** u klasického tréninku přidáte *typ sutiny* tlačítky *+ Sutinový trenažér*, *+ Reálná sutina*, *+ Budova*, s nepovinnou plochou (m², ha<span class="ref-obr">, viz obr. <a class="obr" href="#obr-sutiny-typ">níže</a></span>).
- **Zaměření** navíc nabízí např. uzavřené úkryty, založení bez stopy, pohyb hasičů a pohyb psa.
- **Typ figuranta** je pod úrovní, na úrovni nebo nad úrovní sutiny a *nestandardní situace* jsou sutinové (neprodyšně zakryto, hluboko založeno, osoby pod sebou, osoba pod a nad úrovní a další<span class="ref-obr">, viz obr. <a class="obr" href="#obr-sutiny-figurant">níže</a> a <a class="obr" href="#obr-sutiny-situace">níže</a></span>).
- Předměty se u sutin nezadávají, falešné nálezy ano.

<div class="obrazky">
<figure id="obr-sutiny-typ"><img src="obrazky/sutiny-typ.png" alt="Sutinový trénink: typ sutiny"><figcaption>Klasický trénink na sutinách s typem sutiny</figcaption></figure>
<figure id="obr-sutiny-figurant"><img src="obrazky/sutiny-figurant.png" alt="Sutinový figurant"><figcaption>Typ figuranta podle úrovně sutiny</figcaption></figure>
<figure id="obr-sutiny-situace"><img src="obrazky/sutiny-situace.png" alt="Sutinové nestandardní situace"><figcaption>Nestandardní situace na sutinách</figcaption></figure>
</div>

### Shrnutí a uložení

Poslední krok ukáže všechno zadané. *Upravit* u údaje skočí přímo na jeho krok, *Upravit kolo …* otevře celé kolo. Tlačítkem *+1 kolo pro psa …* přidáte kolo, *Odebrat psa … z tréninku* psa odebere. V části *Přidat dalšího psa* přidáte psa, který dostane 1 kolo a průvodce ho hned otevře. Nakonec můžete napsat *poznámku k tréninku* a klepnout na *Uložit trénink* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-shrnuti">níže</a> a <a class="obr" href="#obr-shrnuti-dalsi-pes">níže</a>)</span>.

Na shrnutí <span class="ref-obr">(viz obr. <a class="obr" href="#obr-shrnuti">níže</a>)</span>: <span class="znacka">1</span> *Upravit* u údaje, <span class="znacka">2</span> *Upravit kolo …*, <span class="znacka">3</span> *+1 kolo pro psa …*, <span class="znacka">4</span> *Odebrat psa … z tréninku*, <span class="znacka">5</span> *Přidat dalšího psa*, <span class="znacka">6</span> *Uložit trénink*.

<div class="obrazky">
<figure id="obr-shrnuti" class="znacky"><img src="obrazky/shrnuti-znacky.png" alt="Shrnutí tréninku – očíslované značky jsou popsané v textu"><figcaption>Shrnutí: Upravit u každého údaje a kola</figcaption></figure>
<figure id="obr-shrnuti-dalsi-pes"><img src="obrazky/shrnuti-dalsi-pes.png" alt="Přidat dalšího psa a poznámka"><figcaption>Přidat dalšího psa, poznámka a Uložit trénink</figcaption></figure>
</div>

## 3. Přehled tréninků {#kap3}

Po otevření profilu vidíte uložené tréninky jako karty, od nejnovějšího. Karta ukazuje datum a místo, psy, výsledky kol (smajlíky), nálezy (např. „nález 2/3“), počasí, délku práce a zaměření. Barevný proužek vlevo rozlišuje plošné a sutinové tréninky, dlouhodobá práce je podbarvená <span class="ref-obr">(viz obr. <a class="obr" href="#obr-prehled">níže</a>)</span>.

- **Zobrazit tréninky:** všech psů podle data, podle psů, nebo jen vybraných psů.
- Klepnutím na kartu otevřete detail tréninku.
- **Najít/Filtrovat** a *Statistiky* jsou nad seznamem.

Na přehledu <span class="ref-obr">(viz obr. <a class="obr" href="#obr-prehled">níže</a>)</span>: <span class="znacka">1</span> *+ trénink*, <span class="znacka">2</span> *Zobrazit tréninky*, <span class="znacka">3</span> *Najít/Filtrovat* a *Statistiky*, <span class="znacka">4</span> karta tréninku.

<div class="obrazky">
<figure id="obr-prehled" class="znacky"><img src="obrazky/prehled-znacky.png" alt="Přehled tréninků s kartami – očíslované značky jsou popsané v textu"><figcaption>Přehled tréninků: + trénink, Najít/Filtrovat, Statistiky a karty tréninků</figcaption></figure>
<figure id="obr-rozepsany"><img src="obrazky/rozepsany.png" alt="Přehled s rozepsaným tréninkem"><figcaption>Rozepsaný trénink: Pokračovat nebo Zahodit</figcaption></figure>
<figure id="obr-nastaveni-prehled"><img src="obrazky/nastaveni-prehled.png" alt="Nastavení přehledu tréninků"><figcaption>Nastavení profilu → Přehled tréninků: co karta ukazuje a barvy</figcaption></figure>
</div>

> **Tip:** Co karta ukazuje a jaké mají tréninky barvy, nastavíte v *Nastavení profilu* → *Přehled tréninků* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-nastaveni-prehled">níže</a>)</span>.

## 4. Detail tréninku a úpravy {#kap4}

Detail ukazuje všechno, co jste u tréninku zadali, rozdělené podle psů, kol a figurantů <span class="ref-obr">(viz obr. <a class="obr" href="#obr-detail">níže</a>)</span>.

- **Upravit** u kterékoli části otevře jen tuto část (např. jednoho figuranta) se stejnými dlaždicemi jako v průvodci. Až budete hotovi, klepněte na *Hotovo* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-uprava">níže</a>)</span>.
- **Smazat trénink** ho přesune do koše. Odtud ho jde **30 dní obnovit** (*Nastavení profilu* → *Smazaní psi a tréninky*). Potom se smaže natrvalo, i z automatických záloh.
- Souřadnice jde zkopírovat nebo otevřít v Mapy.com.

<div class="obrazky">
<figure id="obr-detail"><img src="obrazky/detail.png" alt="Detail tréninku"><figcaption>Detail tréninku s tlačítky Upravit u každé části</figcaption></figure>
<figure id="obr-uprava"><img src="obrazky/uprava.png" alt="Úprava tréninku"><figcaption>Úprava: nestandardní situace a kdo je blízko, potvrzení Hotovo</figcaption></figure>
</div>

## 5. Najít a filtrovat {#kap5}

Vyhledávání najde tréninky podle textu nebo podle téměř libovolného údaje.

- Nahoře zvolíte druh hledání: *plošné*, *sutinové* nebo *vše* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-hledani">níže</a>)</span>.
- **Hledat v trénincích:** píšete libovolný text (místo, poznámku, jméno figuranta…). Velikost písmen ani diakritika nehrají roli, „lisen“ najde „Lišeň“.
- **Rychlé filtry** jedním klepnutím: posledních 30 dní, nenalezený figurant, špatné kolo, problém s označením, víc než 50 štěků, dlouhodobá práce, nestandardní situace. Které se ukazují a v jakém pořadí, nastavíte v *Nastavení profilu* → *Vyhledávání*.
- **Podrobný filtr** umí skoro každý údaj: psa, období, místo, typ tréninku, počasí, typ figuranta, prostor, štěky, výsledek označení a další. Jeho části se rozbalují klepnutím na název, *Skrýt podrobný filtr* ho zase sbalí <span class="ref-obr">(viz obr. <a class="obr" href="#obr-filtr">níže</a>)</span>.
- Aktivní filtry jsou nahoře jako štítky. Klepnutím na štítek filtr zrušíte, *Zrušit vše* zruší všechny.
- Pod filtry je počet odpovídajících tréninků a jejich karty. U každé je napsané, co filtru odpovídá (např. „Odpovídá: 1 kolo, 1 figurant“<span class="ref-obr">, viz obr. <a class="obr" href="#obr-vysledky-filtru">níže</a></span>).
- **Statistiky pro tento výběr** spočítají statistiky jen z vyfiltrovaných tréninků. *☑ Vybrat tréninky* umožní vybrat jednotlivé tréninky ručně.
- **Exportovat do CSV** uloží vyfiltrované tréninky jako tabulku pro Excel (kapitola 8).

Na obrazovce hledání <span class="ref-obr">(viz obr. <a class="obr" href="#obr-hledani">níže</a>)</span>: <span class="znacka">1</span> druh hledání, <span class="znacka">2</span> hledání textu, <span class="znacka">3</span> rychlé filtry, <span class="znacka">4</span> *Podrobný filtr*. U výsledků <span class="ref-obr">(viz obr. <a class="obr" href="#obr-vysledky-filtru">níže</a>)</span>: <span class="znacka">1</span> aktivní filtr (× ho zruší), <span class="znacka">2</span> *Zrušit vše*, <span class="znacka">3</span> *Statistiky pro tento výběr*, <span class="znacka">4</span> *Vybrat tréninky*, <span class="znacka">5</span> *Exportovat do CSV*.

<div class="obrazky">
<figure id="obr-hledani" class="znacky"><img src="obrazky/hledani-znacky.png" alt="Najít a filtrovat – očíslované značky jsou popsané v textu"><figcaption>Najít a filtrovat: druh hledání, text a rychlé filtry</figcaption></figure>
<figure id="obr-filtr"><img src="obrazky/filtr.png" alt="Podrobný filtr"><figcaption>Podrobný filtr: pes, období, místo a další údaje</figcaption></figure>
<figure id="obr-vysledky-filtru" class="znacky"><img src="obrazky/vysledky-filtru-znacky.png" alt="Aktivní filtr a odpovídající tréninky – očíslované značky jsou popsané v textu"><figcaption>Aktivní filtr, akce pro výběr a odpovídající tréninky</figcaption></figure>
</div>

## 6. Statistiky {#kap6}

Statistiky se počítají z tréninků profilu, nebo z výběru z vyhledávání. Nahoře v části *Výběr* zvolíte druh hledání (plošné, sutinové, vše), psa a období (celé období, 1, 3 nebo 6 měsíců, rok, nebo vlastní rozmezí). Části statistik se rozbalují a sbalují klepnutím na název <span class="ref-obr">(viz obr. <a class="obr" href="#obr-statistiky-vyber">níže</a>)</span>.

1. **Přehled:** počet tréninků, kol a figurantů, dní od posledního tréninku, tréninky po měsících <span class="ref-obr">(viz obr. <a class="obr" href="#obr-statistiky-mesice">níže</a>)</span>.
2. **Kde se chybuje:** 3 nejčastější problémy (za jakých podmínek pes nenachází nebo špatně značí), u profilu s oběma typy tréninku zvlášť pro *Klasický trénink* a *Dlouhodobou práci*, a výsledky kol <span class="ref-obr">(viz obr. <a class="obr" href="#obr-statistiky">níže</a>)</span>.
3. **Pestrost tréninku:** typy tréninku, zaměření, typy figurantů, prostor, nestandardní situace a co jste **dlouho netrénovali** <span class="ref-obr">(viz obr. <a class="obr" href="#obr-statistiky-pestrost">níže</a>)</span>.
4. **Úspěšnost a její vývoj:** úspěšnost nalezení, výsledek označení, co bylo problémem při označení, značení falešných nálezů a kdo je vyhodnotil, vývoj po měsících (*Podrobnosti po měsících* ukáže čísla). Klepnutím na sloupec grafu otevřete tréninky toho měsíce <span class="ref-obr">(viz obr. <a class="obr" href="#obr-statistiky-uspesnost">níže</a> a <a class="obr" href="#obr-statistiky-falesne">níže</a>)</span>.
5. **Délka práce do nalezení.**
6. **Štěky.**
7. **Srovnání psů** (máte-li víc psů).

<div class="obrazky">
<figure id="obr-statistiky-vyber"><img src="obrazky/statistiky-vyber.png" alt="Výběr pro statistiky"><figcaption>Výběr: druh hledání, pes a období</figcaption></figure>
<figure id="obr-statistiky-mesice"><img src="obrazky/statistiky-upravy.png" alt="Přehled a tréninky po měsících při úpravě statistik"><figcaption>Přehled a tréninky po měsících při úpravě: šipky mění pořadí, <em>Zobrazit</em> část skryje</figcaption></figure>
<figure id="obr-statistiky"><img src="obrazky/statistiky.png" alt="Statistiky, část Kde se chybuje"><figcaption>Kde se chybuje: nejčastější problémy, i zvlášť podle typu tréninku</figcaption></figure>
<figure id="obr-statistiky-pestrost"><img src="obrazky/statistiky-pestrost.png" alt="Pestrost tréninku"><figcaption>Pestrost: typy figurantů, prostor a situace</figcaption></figure>
<figure id="obr-statistiky-uspesnost"><img src="obrazky/statistiky-uspesnost.png" alt="Úspěšnost a její vývoj"><figcaption>Úspěšnost: nalezení, výsledek označení a co bylo problémem</figcaption></figure>
<figure id="obr-statistiky-falesne"><img src="obrazky/statistiky-falesne.png" alt="Falešné nálezy a vývoj po měsících"><figcaption>Falešné nálezy a vývoj úspěšnosti po měsících</figcaption></figure>
</div>

> **Tip:** Podíly se počítají jen z tréninků, kde byl údaj zadaný (např. „z 12 figurantů, u 3 nezadáno“). U malého počtu dat aplikace upozorní *málo dat*. *✎ Upravit statistiky* umožní skrýt části, které nepotřebujete, a šipkami ↑ ↓ změnit jejich pořadí (*Výchozí pořadí* ho vrátí)<span class="ref-obr"> (viz obr. <a class="obr" href="#obr-statistiky-mesice">níže</a>)</span>.

## 7. Nastavení profilu {#kap7}

Otevřete ho ikonou vpravo nahoře v přehledu tréninků. Změny se ukládají hned, tlačítko Uložit tu není. Jednotlivé části se rozbalují klepnutím na název.

<div class="obrazky vpravo">
<figure id="obr-nastaveni-kroky"><img src="obrazky/nastaveni-kroky.png" alt="Zadávání tréninku s vypnutými kroky"><figcaption>Zadávání tréninku: vypnuté kroky a Znovu zobrazit všechny kroky a pole</figcaption></figure>
</div>

- **Jméno profilu** a *Psi*: přidání, úprava, výchozí pes, pořadí. Pes, který už netrénuje, jde *archivovat*: nenabízí se při zápisu, ale jeho tréninky a statistiky zůstanou.
- **Smazaní psi a tréninky:** koš, obnovení do 30 dní.
- **Přehled tréninků:** co ukazuje karta, výchozí zobrazení při víc psech, barvy plošných a sutinových tréninků.
- **Zadávání tréninku:** které kroky a údaje průvodce ukazuje, zvlášť pro plošné a sutinové hledání. Vypnuté kroky jsou bez zvýraznění a u nadpisu je jejich počet („vypnuto: 5“). Klepnutím krok zapnete nebo vypnete. *Znovu zobrazit všechny kroky a pole* vrátí vše, co jste skryli přes *Nezobrazovat* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-nastaveni-kroky">níže</a>)</span>.
- **Vyhledávání:** výběr a pořadí rychlých filtrů. Klepnutím filtr skryjete nebo přidáte, šipkami změníte pořadí.
- **Vlastní hodnoty:** hodnoty napsané přes *Jiné…* jde přejmenovat (změní se i v uložených trénincích), sloučit s jinou hodnotou, odebrat z nabídky nebo určit, jestli se nabízejí u plošného, sutinového nebo obou hledání. Jsou tu i jména figurantů odebraná z nabídky.
- **Zálohy a data:** uložení zálohy do souboru, záloha a obnova, *Exportovat všechny tréninky do CSV*, připomínání zálohy.
- **Aplikace:** *Jazyk, vzhled a o aplikaci* (otevře *Nastavení aplikace*).
- **Smazání profilu:** profil jde 30 dní obnovit v *Nastavení aplikace* → *Smazané profily* (ozubené kolo na úvodní obrazovce). Aplikace nabídne nejdřív uložit zálohu.

## 8. Zálohy a přenos na nový telefon {#kap8}

### Automatické zálohy

Aplikace si po každé změně sama ukládá šifrovanou zálohu do telefonu a drží ji 30 dní. Vypnout nejde. Kdy byla poslední, uvidíte v *Záloha a obnova dat*. Před smazáním psa nebo profilu a před obnovou ze zálohy uloží zálohu navíc <span class="ref-obr">(viz obr. <a class="obr" href="#obr-zaloha-a-obnova">níže</a>)</span>.

V *Záloha a obnova dat* <span class="ref-obr">(viz obr. <a class="obr" href="#obr-zaloha-a-obnova">níže</a>)</span>: <span class="znacka">1</span> *Vytvořit ruční zálohu*, <span class="znacka">2</span> *Obnovit ze souboru*, <span class="znacka">3</span> *Obnovit z automatické zálohy*.

> **Pozor:** Automatická záloha je jen v telefonu. Při ztrátě nebo výměně telefonu vám pomůže jen ruční záloha uložená mimo telefon.

### Ruční záloha

Doporučujeme ji občas uložit mimo telefon.

1. *Nastavení profilu* → *Uložit zálohu do souboru*, nebo *Záloha a obnova dat* → *Vytvořit ruční zálohu*.
2. Zadejte *heslo* (aspoň 8 znaků, malé i velké písmeno a číslice). Soubor se jím zašifruje. **Zapomenuté heslo nejde obnovit** a zálohu pak nikdo neotevře. Bez hesla bude soubor čitelný pro každého, kdo ho dostane.
3. Klepněte na *Uložit nebo sdílet zálohu* a soubor uložte do Souborů / na Disk nebo si ho pošlete (e-mail, cloud<span class="ref-obr">, viz obr. <a class="obr" href="#obr-rucni-zaloha">níže</a></span>).

Pokud zálohu mimo telefon neuložíte déle než 30 dní, aplikace vám to připomene (jde vypnout).

<div class="obrazky">
<figure id="obr-zaloha-a-obnova" class="znacky"><img src="obrazky/zaloha-a-obnova-znacky.png" alt="Záloha a obnova dat – očíslované značky jsou popsané v textu"><figcaption>Záloha a obnova dat: poslední automatická záloha a volby obnovy</figcaption></figure>
<figure id="obr-rucni-zaloha"><img src="obrazky/rucni-zaloha.png" alt="Vytvořit ruční zálohu"><figcaption>Ruční záloha: heslo a Uložit nebo sdílet zálohu</figcaption></figure>
</div>

### Přenos na nový telefon

1. Soubor zálohy dostaňte do nového telefonu.
2. V aplikaci na úvodní obrazovce zvolte *Obnovit ze zálohy* (nebo *Záloha a obnova dat* → *Obnovit ze souboru*), vyberte soubor a zadejte heslo.
3. Aplikace soubor nejdřív celý zkontroluje a ukáže náhled: profil, kdy byla záloha vytvořena, počet psů a tréninků. Obnovu potvrdíte tlačítkem *Obnovit jako profil …*, nebo ji zrušíte <span class="ref-obr">(viz obr. <a class="obr" href="#obr-obnova-nahled">níže</a>)</span>.
4. Pokud profil v telefonu už je, můžete ho *přepsat*, nebo zálohu *uložit jako nový profil*. Před přepsáním se stávající stav uloží jako automatická záloha *Před obnovou ze zálohy*.

<div class="obrazky">
<figure id="obr-obnova-nahled"><img src="obrazky/obnova-nahled.png" alt="Obnovit ze souboru s náhledem zálohy"><figcaption>Obnovit ze souboru: náhled zálohy a Obnovit jako profil …</figcaption></figure>
</div>

### Obnova z automatické zálohy

*Záloha a obnova dat* → *Obnovit z automatické zálohy*. Seznam ukazuje zálohy z posledních 30 dní s profilem, datem a druhem (automatická, před smazáním psa nebo profilu, před obnovou ze zálohy). Zálohy smazaného profilu tu zůstávají také, takže omylem smazaný profil jde vrátit i odsud.

Když v aplikaci žádný profil není, otevřete *Záloha a obnova dat* přes ozubené kolo na úvodní obrazovce (*Nastavení aplikace*). Tlačítko *Obnovit ze zálohy* na úvodní obrazovce otevře jen obnovu ze souboru.

### Export do CSV

Tabulka všech nebo vyfiltrovaných tréninků (jeden řádek na figuranta) pro Excel nebo Tabulky Google.

> **Pozor:** Soubor CSV není šifrovaný a obsahuje místa, souřadnice a jména figurantů. Sdílejte ho jen tam, kam patří.

## 9. Nastavení aplikace {#kap9}

Ozubené kolo na úvodní obrazovce (nebo *Nastavení profilu* → *Jazyk, vzhled a o aplikaci*<span class="ref-obr">, viz obr. <a class="obr" href="#obr-nastaveni-aplikace">níže</a></span>):

<div class="obrazky vpravo">
<figure id="obr-nastaveni-aplikace"><img src="obrazky/nastaveni-aplikace.png" alt="Nastavení aplikace"><figcaption>Nastavení aplikace: jazyk, vzhled, zálohy a o aplikaci</figcaption></figure>
</div>

- **Jazyk:** čeština nebo angličtina.
- **Vzhled:** světlý, tmavý, nebo podle systému.
- **Záloha a obnova dat.**
- **Smazané profily:** jen pokud nějaký profil smažete. *Obnovit* ho vrátí i se psy a tréninky (do 30 dní).
- **O aplikaci:** verze, licence použitých knihoven a zásady ochrany soukromí.

## 10. Časté otázky {#kap10}

**Potřebuji internet nebo účet?** Ne. Aplikace funguje úplně offline a nic nikam neposílá.

**Kde jsou moje data?** Jen ve vašem telefonu, v šifrované databázi. Nejsou ani v záloze iCloudu nebo Googlu. Na jiný telefon je přenesete jen zálohou aplikace.

**Smazal(a) jsem trénink omylem.** *Nastavení profilu* → *Smazaní psi a tréninky* → *Obnovit* (do 30 dní).

**Smazal(a) jsem profil a žádný jiný nemám. Jak ho vrátím?** Klepněte na ozubené kolo na úvodní obrazovce. V *Nastavení aplikace* je část *Smazané profily* s tlačítkem *Obnovit* (do 30 dní). Jde to i přes *Záloha a obnova dat* → *Obnovit z automatické zálohy*. Tlačítko *Obnovit ze zálohy* na úvodní obrazovce slouží jen k obnově ze souboru.

**Proč průvodce přeskakuje krok, který chci?** Nejspíš jste ho skryli přes *Nezobrazovat*. Vrátíte ho v *Nastavení profilu* → *Zadávání tréninku*.

**Jak opravím překlep ve vlastní hodnotě?** Podržte její dlaždici v průvodci, nebo *Nastavení profilu* → *Vlastní hodnoty* → *Upravit*. Změna se projeví ve všech trénincích.

**Chci jméno figuranta nevyplňovat vůbec.** V *Nastavení profilu* → *Zadávání tréninku* vypněte údaj *Jméno a příjmení*.

**Kde najdu podporu a zásady ochrany soukromí?**

- Podpora a kontakt: <https://trainingdiarysarapp.github.io/training-diary-sar-app-privacy/podpora.html>
- Zásady ochrany soukromí: <https://trainingdiarysarapp.github.io/training-diary-sar-app-privacy/>

</div>

<script>
// Numbers the "(viz obr. …)" links the same way the stylesheet numbers the figures.
(function () {
  var numbers = {};
  document.querySelectorAll('.navod figure').forEach(function (figure, i) {
    if (figure.id) numbers[figure.id] = i + 1;
  });
  document.querySelectorAll('.navod a.obr').forEach(function (link) {
    var n = numbers[link.getAttribute('href').slice(1)];
    if (n) link.textContent = n;
    else link.classList.add('chybi');
  });
})();
</script>
