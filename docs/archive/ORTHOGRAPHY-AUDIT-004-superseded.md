# task-meguva-004 — ortografijos auditas

## Sprendimo statusas

Tai yra **redakcinio standarto pasiūlymas**, ne senovės kuršių rašybos atkūrimas. Senosios kuršių kalbos korpusas per menkas, kad iš šių 112 įrašų būtų galima nustatyti savarankišką ilgųjų balsių, minkštumo ar dvibalsių sistemą. Dabartinės formos daugiausia paremtos latvių ir lietuvių atitikmenimis; todėl žemiau diakritikai pirmiausia normalizuoja **latvišką lyginamąją formą**, o ne automatiškai perrašo `forma` į autentišką xcu.

Svarbiausia taisyklė: **latviškas diakritikas nėra automatinis senovės kuršių fonemos įrodymas**. `RECONSTRUCTED` lieka rekonstrukcija, `CREATED` – naujadaras, `ATTESTED` – tik konkrečiai šaltinyje paliudyta forma. Statusai šiame audite nekeičiami.

## Siūlomas rašybos standartas

1. **Ilgumas (`ā ē ī ū`)** – vartoti xcu rekonstrukcijoje tik tada, kai ilgumą remia tiesioginis fonetinis šaltinis arba aiškiai pagrįsta reguliari baltų kalbų korespondencija. Vien latviško atitikmens macronas nepakankamas. Jei ilgumas nežinomas, rašyti paprastą balsę ir pažymėti `quantity=unknown` (metaduomenyse, ne pačiame žodyje).
2. **Minkštumas** – nerašyti latviškų `ļ ņ ķ ģ` kaip savaime suprantamų xcu ženklų. Juos galima vartoti tik xcu transkripcijos sluoksnyje, kai minkštumas pagrįstas; kol kas naudoti `lʲ, nʲ, kʲ, gʲ` fonetinėse pastabose arba `palatalization=unknown`. Nenaudoti `j` kaip spėjamo minkštumo ženklo be įrodymo.
3. **`an/en/in/un`** – išlaikyti kaip raidžių sekas. Nelaikyti jų automatiškai nosiniais balsiais ar dvibalsiais; nosiškumas/sonanto realizacija turi būti įrodytas atskirai.
4. **`ei`** – rašyti `ei`, kai šaltinis ar rekonstrukcija rodo dvibalsį /ei/. Nekeisti į `ie` pagal latvių ar lietuvių atitikmenį. Jei kokybė ir fonologinis statusas nežinomi, palikti `ei` ir pažymėti kaip nepatikrintą seką.
5. **`š ž č dž`** – šiuos ženklus galima naudoti tik tada, kai atitinkami garsai pagrįsti xcu rekonstrukcija arba tiesioginiu užrašu. Latviškos lyginamosios formos pateikiamos latviška rašyba.
6. **Originali forma** – šaltinio rašyba visada saugoma atskirame lauke; normalizuota forma jos niekada nepakeičia.

## Kodėl tokia atsarga?

- Latvų standartinėje ortografijoje macronai žymi ilgąsias balses, o `ļ ņ ķ ģ` – minkštuosius priebalsius; tai aprašyta LaVA korpuso publikacijoje (LREC 2022). Tai apibrėžia latvių rašybą, ne xcu.
- Rudzātės tyrime apie kuršininkų medžiagą pabrėžiama, kad skirtingi užrašymo principai ir diakritikų nebuvimas gali neleisti spręsti apie fonetines ypatybes; naujosios kuršininkų atmainos neturi vienos standartizuotos ortografijos. Tai dar viena, atskira kalba/geolektas, todėl jos žymėjimo negalima perkelti į senąją kuršių kalbą.
- Kardelis (2017) pabrėžia, kad mažųjų baltų kalbų skiriamiesiems bruožams trūksta patikimų kalbinių duomenų; vietovardžiai ir istorinės sritys vieni patys neįrodo kalbos tapatybės.

## Pilna core-100 v1 lentelė: latvių lyginamųjų formų diakritikų normalizavimas

`Forma v1` – esamas CSV įrašas. `Latvių kontrolinė forma` – tik taisyklingai užrašytas latviškas atitikmuo pagal CSV pagrindą, jei toks aiškiai nurodytas. Tai **nėra siūloma xcu forma**. Jei įrašo pagrindas nėra latviškas arba neleidžia tiksliai nustatyti formos, pažymėta `—`.

| # | Forma v1 | Reikšmė | Žyma | Latvių kontrolinė forma | Pakeitimo / nepakeitimo paaiškinimas |
|---:|---|---|---|---|---|
| 1 | es | as | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 2 | tu | tu | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 3 | mes | mes | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 4 | jums | jus | CREATED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 5 | vins | jis | RECONSTRUCTED | viņš | š – Latvijos sibilanto žymuo; ņ – minkštasis n. Tai latvių kontrolinė forma, ne xcu įrodymas. |
| 6 | vina | ji | RECONSTRUCTED | viņa | ņ – latvių minkštasis n. Galūnė -a paliekama. |
| 7 | kas | kas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 8 | kur | kur | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 9 | kad | kada | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 10 | kaip | kaip | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 11 | viens | vienas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 12 | du | du | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 13 | tris | trys | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 14 | cetri | keturi | RECONSTRUCTED | četri | c → č: latvių afrikatos rašyba. |
| 15 | pieci | penki | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 16 | sesi | sesi | RECONSTRUCTED | seši | s → š: latvių šnypščiamasis priebalsis. |
| 17 | septini | septyni | RECONSTRUCTED | septiņi | n → ņ: latvių minkštasis n. |
| 18 | astoni | astuoni | RECONSTRUCTED | astoņi | n → ņ: latvių minkštasis n. |
| 19 | devini | devyni | RECONSTRUCTED | deviņi | n → ņ: latvių minkštasis n. |
| 20 | desmit | desimt | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 21 | saule | saule | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 22 | menes | menulis | RECONSTRUCTED | mēness | e → ē: latvių ilgoji balsė; dvigubas -ss išsaugomas. |
| 23 | zvaigzne | zvaigzde | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 24 | debes | debesis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 25 | udens | vanduo | RECONSTRUCTED | ūdens | u → ū: latvių ilgoji balsė. |
| 26 | uguns | ugnis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 27 | zeme | zeme | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 28 | jura | jura | RECONSTRUCTED | jūra | u → ū: latvių ilgoji balsė. |
| 29 | upe | upe | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 30 | ezers | ezaras | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 31 | mezs | miskas | RECONSTRUCTED | mežs | z → ž: latvių žymėtas šnypščiamasis. |
| 32 | koks | medis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 33 | akmens | akmuo | RECONSTRUCTED | — | Latvių `akmens` neturi diakritikų; `kūlis` CSV įrašytas kaip atskiras ATTESTED kuronizmas, jo nekeisti pagal šį žodį. |
| 34 | kalns | kalnas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 35 | lauks | laukas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 36 | cela | kelias | RECONSTRUCTED | ceļš | l → ļ; -a pakeista į leksikografinę latvių vardininko formą ceļš. Dabartinė forma cela dviprasmė. Dėl neatitikimo tarp `cela` ir lemos `ceļš` įrašą būtina peržiūrėti atskirai. |
| 37 | cels | kelias (vyr.) | CREATED | ceļš | l → ļ; -s išsaugomas. Tai latvių kontrolinė forma, ne kuršių liudijimas. |
| 38 | pilskalns | piliakalnis | CREATED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 39 | pils | pilis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 40 | ciems | kaimas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 41 | maja | namas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 42 | durvis | durys | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 43 | logs | langas | RECONSTRUCTED | — | Latvių kontrolinė forma `logs` neturi diakritikų; CSV atskirai nurodo kuršininkų `luogs`, kuris nėra xcu forma. |
| 44 | galds | stalas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 45 | krasts | krantas | ATTESTED | — | Forma pažymėta ATTESTED pagal kuršininkų kalbos kuronizmą `krants`; tai nėra senosios kuršių kalbos tiesioginis paliudijimas. Palikti kaip šaltinio formą, diakritikų nekurti. |
| 46 | vilnis | banga | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 47 | vejs | vejas | RECONSTRUCTED | vējš | e → ē; s → š: latvių ilgoji balsė ir šnypščiamasis. |
| 48 | lietus | lietus | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 49 | sniegs | sniegas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 50 | ledus | ledas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 51 | diena | diena | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 52 | nakts | naktis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 53 | rits | rytas | RECONSTRUCTED | rīts | i → ī: latvių ilgoji balsė. |
| 54 | vakars | vakaras | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 55 | ziema | ziema | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 56 | vasara | vasara | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 57 | pavasars | pavasaris | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 58 | rudens | ruduo | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 59 | gads | metai | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 60 | laiks | laikas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 61 | cilveks | zmogus | RECONSTRUCTED | cilvēks | e → ē: latvių ilgoji balsė. |
| 62 | virs | vyras | RECONSTRUCTED | vīrs | i → ī: latvių ilgoji balsė. |
| 63 | sieviete | moteris | CREATED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 64 | berns | vaikas | RECONSTRUCTED | bērns | e → ē: latvių ilgoji balsė. |
| 65 | tevs | tevas | RECONSTRUCTED | tēvs | e → ē: latvių ilgoji balsė. |
| 66 | mate | motina | RECONSTRUCTED | māte | a → ā: latvių ilgoji balsė. |
| 67 | bralis | brolis | RECONSTRUCTED | brālis | a → ā: latvių ilgoji balsė. |
| 68 | masa | sesuo | RECONSTRUCTED | māsa | a → ā: latvių ilgoji balsė. |
| 69 | draugs | draugas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 70 | kungs | ponas/vadovas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 71 | zivs | zuvis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 72 | zirgs | arklys | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 73 | suns | suo | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 74 | kakis | kate | RECONSTRUCTED | kaķis | k → ķ: latvių minkštasis k. |
| 75 | putns | paukstis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 76 | maize | duona | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 77 | piens | pienas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 78 | gala | mesa | RECONSTRUCTED | gaļa | l → ļ: latvių minkštasis l. |
| 79 | sals | druska | RECONSTRUCTED | sāls | a → ā: latvių ilgoji balsė. |
| 80 | alus | alus | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 81 | roka | ranka | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 82 | kaja | koja | RECONSTRUCTED | kāja | a → ā: latvių ilgoji balsė. |
| 83 | galva | galva | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 84 | acs | akis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 85 | auss | ausis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 86 | deguns | nosis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 87 | mute | burna | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 88 | sirds | sirdis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 89 | asins | kraujas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 90 | dziviba | gyvybe | CREATED | dzīvība | i → ī abiejose pozicijose: latvių ilgosios balsės. |
| 91 | nave | mirtis | RECONSTRUCTED | nāve | a → ā: latvių ilgoji balsė. |
| 92 | labs | geras | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 93 | slikts | blogas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 94 | liels | didelis | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 95 | mazs | mazas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 96 | jauns | jaunas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 97 | vecs | senas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 98 | silts | siltas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 99 | auksts | saltas | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 100 | iet | eiti | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 101 | nakt | ateiti | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 102 | redzet | matyti | RECONSTRUCTED | redzēt | e → ē: latvių ilgoji balsė. |
| 103 | dzirdet | girdeti | RECONSTRUCTED | dzirdēt | e → ē: latvių ilgoji balsė. |
| 104 | runat | kalbeti | RECONSTRUCTED | runāt | a → ā: latvių ilgoji balsė. |
| 105 | domat | galvoti | RECONSTRUCTED | domāt | a → ā: latvių ilgoji balsė. |
| 106 | zinat | zinoti | RECONSTRUCTED | zināt | a → ā: latvių ilgoji balsė. |
| 107 | milet | myleti | RECONSTRUCTED | mīlēt | i → ī ir e → ē: latvių ilgosios balsės. |
| 108 | stradat | dirbti | CREATED | strādāt | a → ā abiejose pozicijose: latvių ilgosios balsės. |
| 109 | est | valgyti | RECONSTRUCTED | ēst | e → ē: latvių ilgoji balsė. |
| 110 | dzert | gerti | RECONSTRUCTED | — | Diakritikas nepridedamas: CSV pagrindas nepatvirtina konkrečios latviškos diakritinės formos arba įrašas remiasi lietuvių/baltų lyginamuoju pagrindu. Xcu ilgumas ir minkštumas lieka nenustatyti. |
| 111 | gulet | miegoti | RECONSTRUCTED | gulēt | e → ē: latvių ilgoji balsė. |
| 112 | dzivot | gyventi | RECONSTRUCTED | dzīvot | i → ī: latvių ilgoji balsė. |

## Konkretūs pakeitimai įrašų grupėmis

Latvių lyginamųjų formų normalizavime siūlomi šie aiškūs ženklų atkūrimai (ne xcu garsų teiginiai):

- `vins` → **viņš** — š – Latvijos sibilanto žymuo; ņ – minkštasis n. Tai latvių kontrolinė forma, ne xcu įrodymas.
- `vina` → **viņa** — ņ – latvių minkštasis n. Galūnė -a paliekama.
- `cetri` → **četri** — c → č: latvių afrikatos rašyba.
- `sesi` → **seši** — s → š: latvių šnypščiamasis priebalsis.
- `septini` → **septiņi** — n → ņ: latvių minkštasis n.
- `astoni` → **astoņi** — n → ņ: latvių minkštasis n.
- `devini` → **deviņi** — n → ņ: latvių minkštasis n.
- `menes` → **mēness** — e → ē: latvių ilgoji balsė; dvigubas -ss išsaugomas.
- `udens` → **ūdens** — u → ū: latvių ilgoji balsė.
- `jura` → **jūra** — u → ū: latvių ilgoji balsė.
- `mezs` → **mežs** — z → ž: latvių žymėtas šnypščiamasis.
- `cela` → **ceļš** — l → ļ; -a pakeista į leksikografinę latvių vardininko formą ceļš. Dabartinė forma cela dviprasmė.
- `cels` → **ceļš** — l → ļ; -s išsaugomas. Tai latvių kontrolinė forma, ne kuršių liudijimas.
- `vejs` → **vējš** — e → ē; s → š: latvių ilgoji balsė ir šnypščiamasis.
- `rits` → **rīts** — i → ī: latvių ilgoji balsė.
- `cilveks` → **cilvēks** — e → ē: latvių ilgoji balsė.
- `virs` → **vīrs** — i → ī: latvių ilgoji balsė.
- `berns` → **bērns** — e → ē: latvių ilgoji balsė.
- `tevs` → **tēvs** — e → ē: latvių ilgoji balsė.
- `mate` → **māte** — a → ā: latvių ilgoji balsė.
- `bralis` → **brālis** — a → ā: latvių ilgoji balsė.
- `masa` → **māsa** — a → ā: latvių ilgoji balsė.
- `kakis` → **kaķis** — k → ķ: latvių minkštasis k.
- `gala` → **gaļa** — l → ļ: latvių minkštasis l.
- `sals` → **sāls** — a → ā: latvių ilgoji balsė.
- `kaja` → **kāja** — a → ā: latvių ilgoji balsė.
- `dziviba` → **dzīvība** — i → ī abiejose pozicijose: latvių ilgosios balsės.
- `nave` → **nāve** — a → ā: latvių ilgoji balsė.
- `redzet` → **redzēt** — e → ē: latvių ilgoji balsė.
- `dzirdet` → **dzirdēt** — e → ē: latvių ilgoji balsė.
- `runat` → **runāt** — a → ā: latvių ilgoji balsė.
- `domat` → **domāt** — a → ā: latvių ilgoji balsė.
- `zinat` → **zināt** — a → ā: latvių ilgoji balsė.
- `milet` → **mīlēt** — i → ī ir e → ē: latvių ilgosios balsės.
- `stradat` → **strādāt** — a → ā abiejose pozicijose: latvių ilgosios balsės.
- `est` → **ēst** — e → ē: latvių ilgoji balsė.
- `gulet` → **gulēt** — e → ē: latvių ilgoji balsė.
- `dzivot` → **dzīvot** — i → ī: latvių ilgoji balsė.

### Neišspręsti klausimai

- `cela` ir `cels` dubliuoja tą pačią latvišką leksinę šaknį, tačiau CSV formos nesutampa su latvių lemos rašyba. Reikia nuspręsti, ar tai dvi skirtingos xcu rekonstrukcijos, ar viena klaidinga/inflekcinė forma.
- `krasts` statusas `ATTESTED` turi būti tikslinamas: CSV nurodo kuršininkų kalbos `krants`, o ne tiesioginį senosios kuršių kalbos dokumentą. Pagal projekto taisyklę tai neturi būti pateikiama kaip xcu tiesioginis paliudijimas.
- `vins`, `vina`, `cetri`, `sesi`, `septini`, `astoni`, `devini` ir kiti latviški pavidalai rodo, kad dalis žodyno šiuo metu yra latvių palyginimo bazė. Jų negalima be papildomo fonologinio argumento laikyti atkurtais senovės kuršių žodžiais.
- `ei` ir `an/en/in/un` šiame CSV neleidžia nustatyti xcu fonologijos; jų rašyba paliekama nepakitusi.

## Šaltiniai

1. LaVA corpus paper (LREC 2022), Latvian orthography: macronai `ā ē ī ū`, palatalizacijos ženklai `ģ ķ ļ ņ`, sibilantų ženklai `š ž č dž`. https://www.lrec-conf.org/proceedings/lrec2022/pdf/2022.lrec-1.77.pdf
2. Rudzāte, disertacija apie Kuršių nerijos kuršininkų kalbą, p. 56: skirtingų užrašymo principų ir diakritikų reikšmė; naujosios kuršininkų atmainos ortografijos nestandartiškumas. https://www.ku.lt/uploads/documents/files/mokslas/disertacijos/Rudzate_disertacija_Final.pdf
3. Kardelis, V. 2017. „Mažosios baltų kalbos?“ *Kalbotyra* 68, 42–66. https://www.journals.vu.lt/kalbotyra/en/article/view/10318
4. Vaba, L. 2012. „Kura kaja liivi keeles“. *Philologia Estonica Tallinnensis* 14, 177–202. https://publications.tlulib.ee/index.php/philologia/article/view/407

## Siūlomas priėmimo sprendimas

Šį dokumentą priimti kaip **ortografijos politiką ir lyginamųjų latviškų formų normalizavimo auditą**. Kol nepriklausomas agentas nepatikrino kiekvienos formos kilmės, nekeisti `dictionary/core-100.csv` `forma` lauko ir nekelti latviškų kontrolinių formų į xcu žodyną. Kitas žingsnis – kiekvienam RECONSTRUCTED įrašui pateikti atskirą garso atitikmenų grandinę ir aiškiai parodyti, kodėl pasirinktas konkretus xcu pavidalas.