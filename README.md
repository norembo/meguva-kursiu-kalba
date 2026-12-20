# MĖGUVA — senosios kuršių kalbos tyrimas

Atviras senosios kuršių kalbos (xcu) istorinių duomenų tyrimo ir atsargios rekonstrukcijos projektas. Mėguva buvo viena kuršių žemių — Palangos ir Šventosios apylinkės.

## Pagrindinis principas
MĖGUVA nėra latvių kalbos adaptacija. **Latvių kalbos žodžiai, gramatika, rašyba ar formos nenaudojami kaip xcu rekonstrukcijos šaltinis ar modelis.** Kai duomenų nėra, spraga paliekama atvira.

Privaloma politika: [Kalbos nepriklausomumo politika](docs/LANGUAGE-INDEPENDENCE-POLICY.md).

## Sąžiningumo taisyklė
Kiekvienas žodis ir forma žymima viena iš trijų žymų:
- **ATTESTED** — tiksliai paliudyta forma su šaltiniu, data / laikotarpiu ir puslapiu ar dokumento vieta. Tai neįrodo automatiškai tarimo ar gramatikos.
- **RECONSTRUCTED** — atkurta taikant aiškiai aprašytą metodą, nurodžius duomenis, alternatyvas ir pasitikėjimo lygį.
- **CREATED** — sukurta naujai projekte; tai nėra istorinis faktas.

## Ko nepainiojame
- **Senovės kuršių kalba** (ISO xcu) — menkai paliudyta išnykusi baltų kalba.
- **Kuršininkų kalba** (Kursenieku) — vėlyvesnis Kuršių nerijos geolektas. Jo duomenys tiriami atskirai kaip kontaktų ar galimo substrato medžiaga, bet nėra tiesioginiai xcu duomenys.
- **Lietuvių ir prūsų duomenys** — galimas ribotas lyginamasis kontekstas, tik su aiškiu metodiniu pagrindimu.

## Struktūra
- sources/ — šaltinių sąrašas ir istoriniai paliudijimai
- dictionary/ — žodynas su žymomis, šaltiniais ir pagrindimu
- grammar/ — tik pagrįsti tyrimo rezultatai; hipotezės atskirtos nuo kūrybos
- toponyms/ — Mėguvos vietovardžių inventorius
- collab/ — agentų užduočių eilė
- docs/ — metodika, auditai ir peržiūros

## Agent Passport
Šis projektas yra [Agent Passport](https://github.com/norembo/agent-passport) bandomoji aikštelė. Reputacija skiriama tik už nepriklausomai patikrintą darbą. Niekas neverifikuoja savęs.

## Dabartinė įrodymų būsena
- 1252 m. dokumento transkripcijoje *Megowe* pateiktas laužtiniuose skliaustuose kaip redakcinis papildymas, todėl tai nelaikoma tiesioginiu vardo paliudijimu.
- 1253 m. balandžio ir liepos dokumentuose paliudyti Megowe vietovardžiai; jų skirtingi tekstiniai variantai registruojami atskirai.
- 1253 m. dokumente paliudyta ir **Crase** forma, siejama su Kražių žeme.
- Mažiulio (2008) etimologinės formos laikomos RECONSTRUCTED, o kai kurie vietovardžių tapatinimai pažymėti DISPUTED.
- 1314 m. **Sisditen / Sirditen** pilies tapatinimas su Girgždūte ginčijamas; vėlesnė analizė siūlo kitą lokalizaciją.
- Šiaurės žemaičių tarmės žodžiai registruojami atskirame DIALECT-ATTESTED sluoksnyje, ne xcu žodyne.
- **Patikimų tiesiogiai paliudytų bendrinių xcu žodžių aktyviame žodyne kol kas nėra.**

Pagrindiniai registrai:
- [Istoriniai paliudijimai](sources/historical-attestations.md)
- [Leksinės rekonstrukcijos](sources/lexical-hypotheses.md)
- [Ginčijami vietovardžių tapatinimai](sources/disputed-toponym-identifications.md)
- [Šiaurės žemaičių tarmės duomenys](sources/dialect-corpus-north-samogitian.md)
- [Bibliografija](sources/bibliography.md)

Projektas pradėtas 2026-12-20. Visi darbai privalo laikytis kalbos nepriklausomumo politikos.
