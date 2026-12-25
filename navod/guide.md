<link rel="stylesheet" href="navod.css">

<div class="navod" lang="en" markdown="1">

<div class="titulni" markdown="1">

<div class="hlavicka" markdown="1">

<img class="logo" src="obrazky/logo.png" alt="SAR Training Diary app icon">

# SAR Training Diary – user guide

<p class="podtitul">Training log for search and rescue dog handlers · app version 1.0<span class="jen-web"> · <a href="pdf/guide.pdf">Download PDF</a> · <a href="navod.html">Česká verze</a> · <a href="../#privacy-policy--sar-training-diary">Privacy policy</a> · <a href="../podpora.html#sar-training-diary--support">Support</a></span></p>

</div>

<p class="uvod-perex">SAR Training Diary is a training log for search and rescue dog handlers, for area and rubble search.</p>

<p class="uvod-nadpis">Why SAR Training Diary exists</p>

Good training of a search and rescue dog depends on knowing what the dog can already do, where it makes mistakes and what you have not practised for a while. After dozens of sessions that is hard to tell from memory or paper notes. SAR Training Diary was made as a simple way to record a session right in the field and come back to it later.

<p class="uvod-nadpis">How it helps</p>

- **Record** a session in moments, mostly by tapping tiles.
- **Find** similar situations, such as the same terrain, weather or type of victim.
- **See** how your dog is improving, where it makes mistakes and what needs practice.
- **Decide** on the next sessions from real records, not impressions.

It works without internet and without an account. Everything you record stays encrypted on your phone only. Data leave the phone only when you save a backup or a CSV export yourself.

<div class="obsah">
<strong>Contents</strong>
<p class="rychly"><a href="#start"><span class="nazev">Quick start</span><span class="strana"></span></a></p>
<ol>
<li><a href="#ch1"><span class="nazev">First start: profile and dogs</span><span class="strana"></span></a></li>
<li><a href="#ch2"><span class="nazev">Recording a training session</span><span class="strana"></span></a></li>
<li><a href="#ch3"><span class="nazev">Training overview</span><span class="strana"></span></a></li>
<li><a href="#ch4"><span class="nazev">Session detail and editing</span><span class="strana"></span></a></li>
<li><a href="#ch5"><span class="nazev">Find/Filter</span><span class="strana"></span></a></li>
<li><a href="#ch6"><span class="nazev">Statistics</span><span class="strana"></span></a></li>
<li><a href="#ch7"><span class="nazev">Profile settings</span><span class="strana"></span></a></li>
<li><a href="#ch8"><span class="nazev">Backups and moving to a new phone</span><span class="strana"></span></a></li>
<li><a href="#ch9"><span class="nazev">App settings</span><span class="strana"></span></a></li>
<li><a href="#ch10"><span class="nazev">FAQ</span><span class="strana"></span></a></li>
</ol>
</div>

<div class="opravneni">
<p><strong>Permissions the app asks for</strong></p>
<p><strong>Location, only while using the app.</strong> It is used only to store the place of a training session (GPS coordinates). The phone asks for it only when you first tap <em>Get location</em> in the <em>Place</em> step, never in advance. The coordinates are stored only in the training on your phone and are never sent anywhere. If you decline, the app keeps working: you enter the place by hand, pick a town or type the coordinates. You can allow it later in the phone settings. Android offers precise or approximate location; precise is better for the coordinates of a place.</p>
<p><strong>The app asks for nothing else:</strong> not for internet access (the Android version has no internet permission at all), background location, photos, camera, microphone, contacts, notifications or Face ID. You save backups and exports through the system file dialog or sharing, so the app needs no access to the phone’s storage. The database encryption key is kept in the system key store (Keychain on iPhone, Keystore on Android), which the phone does not ask about.</p>
</div>

</div>

## Quick start {#start}

Four steps are enough for your first session. Details are in chapters 1 to 8.

1. **Profile:** on the first start tap *+ New profile* and enter your name (chapter 1).
2. **Dog:** in the profile open *Profile settings* at the top right and choose *+ Add dog* under Dogs (chapter 1).
3. **Training:** in the overview tap *+ training* and go through the wizard. Skip what you don't know or don't want to enter. Finally tap *Save training* (chapter 2).
4. **Backup:** now and then save a backup outside the phone: *Profile settings* → *Save a backup to a file*, enter a password and save or send the file (chapter 8).

> **Tip:** Hide a step or value you don't use with *Don't show*; the wizard gets shorter (chapter 2).

## 1. First start: profile and dogs {#ch1}

Before you record sessions, create a profile and add your dogs.

### Profile

On the first start the app welcomes you. Tap *+ New profile* and enter your name. If you have a backup from another phone, choose *Restore from a backup* instead (chapter 8). Your dogs and training sessions are stored under the profile. Several handlers can each have a profile on one phone <span class="ref-obr">(see Fig. <a class="obr" href="#obr-prvni-spusteni">below</a>)</span>.

On the start screen <span class="ref-obr">(see Fig. <a class="obr" href="#obr-prvni-spusteni">below</a>)</span>: <span class="znacka">1</span> *App settings*, <span class="znacka">2</span> *+ New profile*, <span class="znacka">3</span> *Restore from a backup*.

<div class="obrazky">
<figure id="obr-prvni-spusteni" class="znacky"><img src="obrazky/en-prvni-spusteni-znacky.png" alt="First start without a profile – numbered markers are explained in the text"><figcaption>First start: + New profile or Restore from a backup</figcaption></figure>
<figure id="obr-profily"><img src="obrazky/en-profily.png" alt="Start screen with profiles"><figcaption>Start screen: choose a profile or + New profile</figcaption></figure>
</div>

> **Tip:** The gear on the start screen opens *App settings* (language, appearance, backups, about).

<h3 class="nova-strana">Dogs</h3>

1. Open the profile. Tap the *Profile settings* icon at the top right (a figure with a gear) and choose *+ Add dog* under *Dogs*. Enter the name, optionally the breed, date of birth and a note, and pick a colour for the dog's name <span class="ref-obr">(see Fig. <a class="obr" href="#obr-nastaveni-profilu">below</a>)</span>.
2. With several dogs, mark the *default dog* with the star; it is preselected when you record a session. The arrows change the order.

Tap a dog's card in *Profile settings* to edit the name, breed, date of birth (*Clear* removes it), note and *dog name colour*, which highlights the dog in the overview, the detail and the wizard. You can also *archive* or delete the dog there <span class="ref-obr">(see Fig. <a class="obr" href="#obr-uprava-psa">below</a>)</span>.

In *Profile settings* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-nastaveni-profilu">below</a>)</span>: <span class="znacka">1</span> open the dog, <span class="znacka">2</span> default dog, <span class="znacka">3</span> order of dogs, <span class="znacka">4</span> *+ Add dog*, <span class="znacka">5</span> *Deleted dogs and training sessions*.

<div class="obrazky">
<figure id="obr-nastaveni-profilu" class="znacky"><img src="obrazky/en-nastaveni-profilu-znacky.png" alt="Profile settings with dogs – numbered markers are explained in the text"><figcaption>Profile settings: profile name, dogs and + Add dog</figcaption></figure>
<figure id="obr-uprava-psa"><img src="obrazky/en-uprava-psa.png" alt="Editing a dog"><figcaption>Editing a dog: details and dog name colour</figcaption></figure>
</div>

## 2. Recording a training session {#ch2}

In the overview tap *+ training*. The wizard takes you step by step; the top shows the step ("Step 8 of 15") and the dog, round and victim you are on <span class="ref-obr">(see Fig. <a class="obr" href="#obr-pruvodce">below</a>)</span>.

### Using the wizard

<div class="obrazky vpravo">
<figure id="obr-pruvodce" class="znacky"><img src="obrazky/en-pruvodce-znacky.png" alt="Victim step – numbered markers are explained in the text"><figcaption>Victim: type and runaway / pre-placed</figcaption></figure>
</div>

- Choose values by tapping tiles; tap again to clear.
- **Next** moves on. When nothing is selected the button reads *Skip* and leaves the value empty. Values you skip are not counted in filters or statistics, so they distort nothing.
- **Other…** lets you type your own value; the app remembers it and offers it as a tile (with a pencil icon) next time. **Press and hold** a custom tile to rename it or remove it from the offer.
- **Don't show** hides a step or field from all future sessions ("Hidden. Bring it back in the profile settings."). Bring it back in *Profile settings* → *Entering a training* (chapter 7<span class="ref-obr">, see Fig. <a class="obr" href="#obr-nastaveni-kroky">below</a></span>).
- **Same as the previous round** or *Same as dog …* copies values you already entered (weather, victims).
- An unfinished session is saved as you go. If you close the wizard, the overview shows *Unfinished training* with *Continue* or *Discard* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-rozepsany">below</a>)</span>.

The wizard screen <span class="ref-obr">(see Fig. <a class="obr" href="#obr-pruvodce">below</a>)</span>: <span class="znacka">1</span> the step you are on, <span class="znacka">2</span> the dog, round and victim you are entering, <span class="znacka">3</span> tiles, <span class="znacka">4</span> *Other…* for your own value, <span class="znacka">5</span> *Don't show*, <span class="znacka">6</span> *Back* and *Next* / *Skip*.

### Wizard steps

Depending on the search type and your settings, some steps are not shown.

| Step | What you enter |
| --- | --- |
| Search type | Area or rubble. The type of the last session is preselected. If you train only one type, turn the question off in *Profile settings* → *Entering a training* → *Ask for the search type*: NO. |
| Date and time | Prefilled with the current time, can be changed <span class="ref-obr">(see Fig. <a class="obr" href="#obr-datum">below</a>)</span>. |
| Place | Town or village. *Get location* stores the phone's GPS position (also shown in UTM, can be copied or opened in Mapy.com). Coordinates can also be typed <span class="ref-obr">(see Fig. <a class="obr" href="#obr-misto">below</a> and <a class="obr" href="#obr-poloha">below</a>)</span>. |
| Dogs | Which dogs took part. A session can be saved without a dog. |
| Number of rounds | More rounds can be added later in the summary. |

<div class="obrazky">
<figure id="obr-datum"><img src="obrazky/en-datum.png" alt="Date and time step"><figcaption>Date and time: prefilled with the current time</figcaption></figure>
<figure id="obr-misto"><img src="obrazky/en-misto.png" alt="Place step"><figcaption>Place: towns from earlier sessions and Other…</figcaption></figure>
<figure id="obr-poloha"><img src="obrazky/en-poloha.png" alt="Location read, coordinates covered"><figcaption>Location: copy GPS and UTM, open in Mapy.com (coordinates covered)</figcaption></figure>
</div>

> **Location:** the app asks for permission only the first time you tap *Get location* and reads it only then. If you deny it, enter the place by hand. It is the phone's position: don't read it when recording a session at home.

| Step | What you enter |
| --- | --- |
| Type of training | Classic training, extended search or a custom type. For extended search you add parts with buttons (for area search *+ Transit on foot*, *+ Sector search*, *+ Linear search*), each with an optional length or area (m, km, m², ha). Reorder parts with the arrows, ✕ removes a part. For rubble search, classic training gets a kind of rubble, see below <span class="ref-obr">(Fig. <a class="obr" href="#obr-dlouhodoba-prace">below</a>)</span>. |
| Training focus | E.g. independence, indication, distractions, motivation. Applies to the whole session <span class="ref-obr">(see Fig. <a class="obr" href="#obr-zamereni">below</a>)</span>. |
| Weather and temperature | Weather, wind, wind regularity, temperature, time of day <span class="ref-obr">(see Fig. <a class="obr" href="#obr-pocasi">below</a>)</span>. |

<div class="obrazky">
<figure id="obr-dlouhodoba-prace"><img src="obrazky/en-dlouhodoba-prace.png" alt="Extended search with part buttons"><figcaption>Extended search: add parts with the + buttons</figcaption></figure>
<figure id="obr-zamereni"><img src="obrazky/en-zamereni.png" alt="Training focus step"><figcaption>Training focus: several options can be chosen</figcaption></figure>
<figure id="obr-pocasi"><img src="obrazky/en-pocasi.png" alt="Weather and temperature step"><figcaption>Weather and temperature: weather, wind, temperature, time of day</figcaption></figure>
</div>

| Step | What you enter |
| --- | --- |
| Victims | Number of victims in the round (0 = blank round, up to 50). For area search also the number of objects (an item the dog searched for and indicated, e.g. a shoe) and for both types the number of false alerts (the dog indicated a place with no person). Each victim, object and false alert then has its own step <span class="ref-obr">(see Fig. <a class="obr" href="#obr-figuranti">below</a>)</span>. |
| Victim | Details of the victim, see Victim, object and false alert below. |
| Object, false alert | Details of each object and false alert, see below. |
| Round result | Smiley: Good, Neutral, Bad. |
| Summary | Check everything and save, see below. |

<div class="obrazky">
<figure id="obr-figuranti"><img src="obrazky/en-figuranti.png" alt="Victims step with counts"><figcaption>Victims: number of victims, objects and false alerts</figcaption></figure>
</div>

### Victim, object and false alert

For each victim the wizard offers these values in turn (each can be skipped or switched off with *Don't show*):

- **Type of victim** (sitting, lying, standing, walking, elevated, group) and *Runaway / Pre-placed*.
- **Found** or not found; for a found victim the *search time until found* and *found by* (by nose, by sight<span class="ref-obr">, see Fig. <a class="obr" href="#obr-figurant-nalezeni">below</a></span>).
- **Handler knew the victim's location** (yes, no, roughly).
- **Terrain** (forest, meadow, field) and *kind of path*, *visibility* (hidden, visible) and *cover type* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-figurant-viditelnost">below</a>)</span>.
- **Unusual situation** and which (talking, moving, persons close together, mixed scents, out of reach; *More situations* has more, e.g. by a machine, by a building, food, blood<span class="ref-obr">, see Fig. <a class="obr" href="#obr-figurant-situace">below</a></span>).
- **Barks** (a number, with + and − or your own number 0–300), *reward type* and whether the *victim had the reward on them* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-figurant-steky">below</a>)</span>.
- The victim's *familiarity* to the dog, *sex*, *age* and an optional *name* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-figurant-znamost">below</a>)</span>.
- **Indication result** (OK, problem, don't know). For a problem you choose *what was the problem* (e.g. walked away, stopped barking, looks back at the handler, physical contact<span class="ref-obr">, see Fig. <a class="obr" href="#obr-figurant-oznaceni">below</a></span>).
- **Who ended and rewarded** the indication and a *note*.

An *object* has a type (shoe, cap, backpack, gloves, clothing, keys, phone, documents / wallet) and values like a victim's: found, search time, terrain, familiarity, indication result and a note. For a *false alert* you enter *who evaluated it* (dog, handler), the *dog's indication* (convincing, uncertain, only a mild reaction) and a note <span class="ref-obr">(see Fig. <a class="obr" href="#obr-predmet">below</a> and <a class="obr" href="#obr-falesny-nalez">below</a>)</span>.

<div class="obrazky">
<figure id="obr-figurant-nalezeni"><img src="obrazky/en-figurant-nalezeni.png" alt="Found and search time"><figcaption>Found, search time until found and found by</figcaption></figure>
<figure id="obr-figurant-viditelnost"><img src="obrazky/en-figurant-viditelnost.png" alt="Visibility and cover type"><figcaption>Visibility and cover type</figcaption></figure>
<figure id="obr-figurant-situace"><img src="obrazky/en-figurant-situace.png" alt="More unusual situations"><figcaption>Unusual situation with More situations open</figcaption></figure>
<figure id="obr-figurant-steky"><img src="obrazky/en-figurant-steky.png" alt="Barks and reward"><figcaption>Barks and reward type</figcaption></figure>
<figure id="obr-figurant-znamost"><img src="obrazky/en-figurant-znamost.png" alt="Familiarity, sex and age"><figcaption>Familiarity, sex and age of the victim</figcaption></figure>
<figure id="obr-figurant-oznaceni"><img src="obrazky/en-figurant-oznaceni.png" alt="Indication result and problem"><figcaption>Indication result Problem and what was the problem</figcaption></figure>
<figure id="obr-predmet"><img src="obrazky/en-predmet.png" alt="Object step"><figcaption>Object: type of object and found</figcaption></figure>
<figure id="obr-falesny-nalez"><img src="obrazky/en-falesny-nalez.png" alt="False alert step"><figcaption>False alert: who evaluated it and the dog's indication</figcaption></figure>
</div>

### Rubble search

The wizard is the same; the options differ:

- **Type of training:** for classic training you add the *kind of rubble* with *+ Training rubble site*, *+ Real rubble*, *+ Building*, with an optional area (m², ha<span class="ref-obr">, see Fig. <a class="obr" href="#obr-sutiny-typ">below</a></span>).
- **Training focus** also offers e.g. closed hides, placed without a ground trail, firefighter activity and dog movement.
- **Type of victim** is below, at or above the rubble level, and the *unusual situations* are rubble ones (airtight cover, deep hide, people stacked, person below and above level and more<span class="ref-obr">, see Fig. <a class="obr" href="#obr-sutiny-figurant">below</a> and <a class="obr" href="#obr-sutiny-situace">below</a></span>).
- Objects are not recorded for rubble; false alerts are.

<div class="obrazky">
<figure id="obr-sutiny-typ"><img src="obrazky/en-sutiny-typ.png" alt="Rubble training: kind of rubble"><figcaption>Classic rubble training with a kind of rubble</figcaption></figure>
<figure id="obr-sutiny-figurant"><img src="obrazky/en-sutiny-figurant.png" alt="Rubble victim"><figcaption>Type of victim by rubble level</figcaption></figure>
<figure id="obr-sutiny-situace"><img src="obrazky/en-sutiny-situace.png" alt="Rubble unusual situations"><figcaption>Unusual situations on rubble</figcaption></figure>
</div>

### Summary and saving

The last step shows everything you entered. *Edit* next to a value jumps to its step, *Edit round …* opens the whole round. *+1 round for …* adds a round, *Remove … from the training* removes a dog. Under *Add another dog* you add a dog; it gets 1 round and the wizard opens it right away. Finally you can write a *note on the training* and tap *Save training* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-shrnuti">below</a> and <a class="obr" href="#obr-shrnuti-dalsi-pes">below</a>)</span>.

On the summary <span class="ref-obr">(see Fig. <a class="obr" href="#obr-shrnuti">below</a> and <a class="obr" href="#obr-shrnuti-dalsi-pes">below</a>)</span>: <span class="znacka">1</span> *Edit* a value, <span class="znacka">2</span> *Edit round …*, <span class="znacka">3</span> *+1 round for …*, <span class="znacka">4</span> *Remove … from the training*, <span class="znacka">5</span> *Add another dog*, <span class="znacka">6</span> *Save training*.

<div class="obrazky">
<figure id="obr-shrnuti" class="znacky"><img src="obrazky/en-shrnuti-znacky.png" alt="Training summary – numbered markers are explained in the text"><figcaption>Summary: Edit for each value and round</figcaption></figure>
<figure id="obr-shrnuti-dalsi-pes" class="znacky"><img src="obrazky/en-shrnuti-dalsi-pes-znacky.png" alt="Add another dog and note – numbered markers are explained in the text"><figcaption>Add another dog, note and Save training</figcaption></figure>
</div>

## 3. Training overview {#ch3}

Saved sessions are shown as cards, newest first: date and place, dogs, round results (smileys), finds (e.g. "found 2/3"), weather, work time and focus. The coloured strip on the left marks area and rubble sessions; extended search is shaded <span class="ref-obr">(see Fig. <a class="obr" href="#obr-prehled">below</a>)</span>.

- **Show training sessions:** all dogs by date, by dog, or selected dogs only.
- Tap a card to open the session detail.
- **Find/Filter** and *Statistics* are above the list.

On the overview <span class="ref-obr">(see Fig. <a class="obr" href="#obr-prehled">below</a>)</span>: <span class="znacka">1</span> *+ training*, <span class="znacka">2</span> *Show training sessions*, <span class="znacka">3</span> *Find/Filter* and *Statistics*, <span class="znacka">4</span> a session card.

<div class="obrazky">
<figure id="obr-prehled" class="znacky"><img src="obrazky/en-prehled-znacky.png" alt="Training overview with cards – numbered markers are explained in the text"><figcaption>Overview: + training, Find/Filter, Statistics and session cards</figcaption></figure>
<figure id="obr-rozepsany"><img src="obrazky/en-rozepsany.png" alt="Overview with an unfinished training"><figcaption>Unfinished training: Continue or Discard</figcaption></figure>
<figure id="obr-nastaveni-prehled"><img src="obrazky/en-nastaveni-prehled.png" alt="Training overview settings"><figcaption>Profile settings → Training overview: card contents and colours</figcaption></figure>
</div>

> **Tip:** What the card shows and its colours are set in *Profile settings* → *Training overview* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-nastaveni-prehled">below</a>)</span>.

## 4. Session detail and editing {#ch4}

The detail shows everything you entered, by dog, round and victim <span class="ref-obr">(see Fig. <a class="obr" href="#obr-detail">below</a>)</span>.

- **Edit** on any part opens just that part (e.g. one victim) with the same tiles as the wizard; tap *Done* when finished <span class="ref-obr">(see Fig. <a class="obr" href="#obr-uprava">below</a>)</span>.
- **Delete training** moves it to the trash, where it can be **restored for 30 days** (*Profile settings* → *Deleted dogs and training sessions*). Then it is deleted for good, also from automatic backups.
- Coordinates can be copied or opened in Mapy.com.

<div class="obrazky">
<figure id="obr-detail"><img src="obrazky/en-detail.png" alt="Session detail"><figcaption>Session detail with Edit for each part</figcaption></figure>
<figure id="obr-uprava"><img src="obrazky/en-uprava.png" alt="Editing a session"><figcaption>Editing a victim: type and people in the group, confirmed with Done</figcaption></figure>
</div>

## 5. Find/Filter {#ch5}

Search finds sessions by text or by almost any value.

- At the top choose the search type: *area*, *rubble* or *all* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-hledani">below</a>)</span>.
- **Search training sessions:** any text (place, note, victim's name…); case and accents don't matter.
- **Quick filters:** last 30 days, victim not found, rounds rated Bad, indication problem, more than 50 barks, extended search, unusual situation. Choose and order them in *Profile settings* → *Search*.
- **Detailed filter** covers almost every value: dog, period, place, training type, weather, victim type, area, barks, indication result and more. Tap a section name to expand it <span class="ref-obr">(see Fig. <a class="obr" href="#obr-filtr">below</a>)</span>.
- Active filters appear as chips at the top; tap a chip to remove it, *Clear all* removes all.
- Below the filters you see the number of matching sessions and their cards, each saying what matches (e.g. "Matches: 1 round, 1 victim"<span class="ref-obr">, see Fig. <a class="obr" href="#obr-vysledky-filtru">below</a></span>).
- **Statistics for this selection** computes statistics from the filtered sessions only; *☑ Pick training sessions* lets you pick sessions by hand.
- **Export to CSV** saves the filtered sessions as a spreadsheet (chapter 8).

On the search screen <span class="ref-obr">(see Fig. <a class="obr" href="#obr-hledani">below</a>)</span>: <span class="znacka">1</span> search type, <span class="znacka">2</span> text search, <span class="znacka">3</span> quick filters, <span class="znacka">4</span> *Detailed filter*. With the results <span class="ref-obr">(see Fig. <a class="obr" href="#obr-vysledky-filtru">below</a>)</span>: <span class="znacka">1</span> *Statistics for this selection*, <span class="znacka">2</span> *Pick training sessions*, <span class="znacka">3</span> *Export to CSV*.

<div class="obrazky">
<figure id="obr-hledani" class="znacky"><img src="obrazky/en-hledani-znacky.png" alt="Find/Filter – numbered markers are explained in the text"><figcaption>Find/Filter: search type, text and quick filters</figcaption></figure>
<figure id="obr-filtr"><img src="obrazky/en-filtr.png" alt="Detailed filter"><figcaption>Detailed filter: dog, period, place and more</figcaption></figure>
<figure id="obr-vysledky-filtru" class="znacky"><img src="obrazky/en-vysledky-filtru-znacky.png" alt="Actions for the selection and matching sessions – numbered markers are explained in the text"><figcaption>Actions for the selection and matching sessions</figcaption></figure>
</div>

## 6. Statistics {#ch6}

Statistics are computed from the profile's sessions or from a search selection. At the top, under *Selection*, choose the search type (area, rubble, all), the dog and the period (whole period, 1, 3 or 6 months, year, or custom). Tap a section name to expand or collapse it <span class="ref-obr">(see Fig. <a class="obr" href="#obr-statistiky-vyber">below</a>)</span>.

1. **Overview:** sessions, rounds and victims, days since the last session, sessions per month <span class="ref-obr">(see Fig. <a class="obr" href="#obr-statistiky-mesice">below</a>)</span>.
2. **Where mistakes happen:** the top 3 problems (under which conditions the dog does not find or indicates badly), for a profile with both training types also for *Classic training* and *Extended search* on their own, and round results <span class="ref-obr">(see Fig. <a class="obr" href="#obr-statistiky">below</a>)</span>.
3. **Training variety:** training types, focus, victim types, terrain, unusual situations and what you have **not trained for a long time** <span class="ref-obr">(see Fig. <a class="obr" href="#obr-statistiky-pestrost">below</a>)</span>.
4. **Success and its trend:** find rate, indication result, what went wrong in the indication, indication of false alerts and who evaluated them, trend by month (*Details by month* shows the numbers). Tap a bar to open that month's sessions <span class="ref-obr">(see Fig. <a class="obr" href="#obr-statistiky-uspesnost">below</a>, <a class="obr" href="#obr-statistiky-falesne">below</a> and <a class="obr" href="#obr-statistiky-trend">below</a>)</span>.
5. **Search time until found.**
6. **Barks.**
7. **Dog comparison** (with several dogs).

<div class="obrazky">
<figure id="obr-statistiky-vyber"><img src="obrazky/en-statistiky-vyber.png" alt="Statistics selection"><figcaption>Selection: search type, dog and period</figcaption></figure>
<figure id="obr-statistiky-mesice"><img src="obrazky/en-statistiky-upravy.png" alt="Overview and sessions per month while editing statistics"><figcaption>Overview and sessions per month while editing: arrows change the order, <em>Show</em> hides a part</figcaption></figure>
<figure id="obr-statistiky"><img src="obrazky/en-statistiky.png" alt="Statistics, Where mistakes happen"><figcaption>Where mistakes happen: top problems, also by training type</figcaption></figure>
<figure id="obr-statistiky-pestrost"><img src="obrazky/en-statistiky-pestrost.png" alt="Training variety"><figcaption>Training variety: victim types, terrain and situations</figcaption></figure>
<figure id="obr-statistiky-uspesnost"><img src="obrazky/en-statistiky-uspesnost.png" alt="Success and its trend"><figcaption>Success: find rate, indication result and what went wrong</figcaption></figure>
<figure id="obr-statistiky-falesne"><img src="obrazky/en-statistiky-falesne.png" alt="False alerts"><figcaption>False alerts: per round, indication and who evaluated them</figcaption></figure>
<figure id="obr-statistiky-trend"><img src="obrazky/en-statistiky-trend.png" alt="Trend by month"><figcaption>Trend by month, Details by month and results by round order</figcaption></figure>
</div>

> **Tip:** Shares count only sessions where the value was entered; small samples are marked *not enough data*. *✎ Edit statistics* hides sections you don't need and changes their order with the ↑ ↓ arrows (*Default order* brings it back)<span class="ref-obr"> (see Fig. <a class="obr" href="#obr-statistiky-mesice">below</a>)</span>.

## 7. Profile settings {#ch7}

Opened with the icon at the top right of the overview. Changes are saved immediately; there is no Save button. Tap a section name to expand it.

<div class="obrazky vpravo">
<figure id="obr-nastaveni-kroky"><img src="obrazky/en-nastaveni-kroky.png" alt="Entering a training with switched-off steps"><figcaption>Entering a training: switched-off steps and Show all steps and fields again</figcaption></figure>
</div>

- **Profile name** and *Dogs*: add, edit, default dog, order. A dog that no longer trains can be *archived*: it is not offered when recording, its sessions and statistics stay.
- **Deleted dogs and training sessions:** the trash, restore within 30 days.
- **Training overview:** card contents, default view with several dogs, colours of area and rubble sessions.
- **Entering a training:** which steps and fields the wizard shows, separately for area and rubble search. Switched-off steps are not highlighted and the heading shows their number. Tap a step to switch it on or off; *Show all steps and fields again* brings back everything hidden with *Don't show* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-nastaveni-kroky">below</a>)</span>.
- **Search:** quick filters and their order. Tap to hide or add a filter, use the arrows to reorder.
- **Custom values:** values typed with *Other…* can be renamed (also in saved sessions), merged, removed from the offer, or offered for area, rubble or both. Victim names removed from the offer are here too.
- **Backups and data:** save a backup to a file, backup and restore, *Export all training sessions to CSV*, backup reminder.
- **App:** *Language, appearance and about* (opens *App settings*).
- **Delete profile:** can be restored for 30 days in *App settings* → *Deleted profiles* (the gear on the start screen); the app offers to save a backup first.

## 8. Backups and moving to a new phone {#ch8}

### Automatic backups

After every change the app saves an encrypted backup on the phone and keeps it for 30 days. It cannot be turned off. *Backup and restore* shows when the last one was made. Extra backups are saved before deleting a dog or profile and before a restore <span class="ref-obr">(see Fig. <a class="obr" href="#obr-zaloha-a-obnova">below</a>)</span>.

> **Caution:** Automatic backups stay on the phone. If you lose or replace the phone, only a manual backup saved elsewhere helps.

### Manual backup

Save one outside the phone from time to time.

1. *Profile settings* → *Save a backup to a file*, or *Backup and restore* → *Create a manual backup*.
2. Enter a *password* (at least 8 characters with lower- and upper-case letters and a digit); the file is encrypted with it. **A forgotten password cannot be recovered** and nobody can open the backup. Without a password anyone who gets the file can read it.
3. Tap *Save or share backup* and save the file to Files / Drive or send it to yourself (e-mail, cloud<span class="ref-obr">, see Fig. <a class="obr" href="#obr-rucni-zaloha">below</a></span>).

The app reminds you if you have not saved a backup outside the phone for 30 days (can be turned off).

In *Backup and restore* <span class="ref-obr">(see Fig. <a class="obr" href="#obr-zaloha-a-obnova">below</a>)</span>: <span class="znacka">1</span> *Create a manual backup*, <span class="znacka">2</span> *Restore from a file*, <span class="znacka">3</span> *Restore from an automatic backup*.

<div class="obrazky">
<figure id="obr-zaloha-a-obnova" class="znacky"><img src="obrazky/en-zaloha-a-obnova-znacky.png" alt="Backup and restore – numbered markers are explained in the text"><figcaption>Backup and restore: last automatic backup and restore options</figcaption></figure>
<figure id="obr-rucni-zaloha"><img src="obrazky/en-rucni-zaloha.png" alt="Create a manual backup"><figcaption>Manual backup: password and Save or share backup</figcaption></figure>
</div>

### Moving to a new phone

1. Move the backup file to the new phone.
2. On the start screen tap *Restore from a backup* (or *Backup and restore* → *Restore from a file*), pick the file and enter the password.
3. The file is checked completely first and a preview is shown: the profile, when the backup was made, the number of dogs and sessions. Confirm with *Restore as profile …* or tap *Cancel*.
4. If the profile already exists on the phone, you choose *Overwrite profile …* or *Save as … 2* (a new profile next to the existing one<span class="ref-obr">, see Fig. <a class="obr" href="#obr-obnova-nahled">below</a></span>). Before overwriting, the current state is kept as an automatic backup.

<div class="obrazky">
<figure id="obr-obnova-nahled"><img src="obrazky/en-obnova-nahled.png" alt="Restore from a file with a backup preview"><figcaption>Restore from a file: backup preview, Overwrite profile … or Save as … 2</figcaption></figure>
<figure id="obr-obnova-automaticka"><img src="obrazky/en-obnova-automaticka.png" alt="Restore from an automatic backup"><figcaption>Restore from an automatic backup: the same choice for an existing profile</figcaption></figure>
</div>

### Restoring an automatic backup

*Backup and restore* → *Restore from an automatic backup* lists the backups of the last 30 days with profile, date and kind. Backups of a deleted profile stay there too, so a profile deleted by mistake can be brought back from here as well. After you pick a backup, the app shows the same preview and choice as for a file <span class="ref-obr">(see Fig. <a class="obr" href="#obr-obnova-automaticka">below</a>)</span>.

When there is no profile in the app, open *Backup and restore* with the gear on the start screen (*App settings*). The *Restore from a backup* button on the start screen only restores from a file.

### CSV export

All or filtered sessions (one row per victim) for Excel or Google Sheets.

> **Caution:** The CSV file is not encrypted and contains places, coordinates and victim names. Share it only where it belongs.

## 9. App settings {#ch9}

The gear on the start screen (or *Profile settings* → *Language, appearance and about*<span class="ref-obr">, see Fig. <a class="obr" href="#obr-nastaveni-aplikace">below</a></span>):

<div class="obrazky vpravo">
<figure id="obr-nastaveni-aplikace"><img src="obrazky/en-nastaveni-aplikace.png" alt="App settings"><figcaption>App settings: language, appearance, backups and about</figcaption></figure>
</div>

- **Language:** Czech or English.
- **Appearance:** light, dark, or system.
- **Backup and restore.**
- **Deleted profiles:** only when you have deleted a profile. *Restore* brings it back with its dogs and sessions (within 30 days).
- **About:** version, licences of the libraries used and the privacy policy.

## 10. FAQ {#ch10}

**Do I need internet or an account?** No. The app works fully offline and sends nothing anywhere.

**Where are my data?** Only on your phone, in an encrypted database; not in iCloud or Google backups either. Move them to another phone only with an app backup.

**I deleted a session by mistake.** *Profile settings* → *Deleted dogs and training sessions* → *Restore* (within 30 days).

**I deleted my profile and have no other. How do I get it back?** Tap the gear on the start screen. *App settings* has a *Deleted profiles* section with a *Restore* button (within 30 days). *Backup and restore* → *Restore from an automatic backup* works too. The *Restore from a backup* button on the start screen is only for restoring from a file.

**The wizard skips a step I want.** You probably hid it with *Don't show*; bring it back in *Profile settings* → *Entering a training*.

**How do I fix a typo in a custom value?** Press and hold its tile in the wizard, or *Profile settings* → *Custom values* → *Edit*. The change applies to all sessions.

**I don't want to record victims' names at all.** In *Profile settings* → *Entering a training*, switch off the field *Full name*.

**Where can I find support and the privacy policy?**

- Support and contact: <https://trainingdiarysarapp.github.io/training-diary-sar-app-privacy/podpora.html>
- Privacy policy: <https://trainingdiarysarapp.github.io/training-diary-sar-app-privacy/>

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
