---
date: '2026-12-31'
title: (Fókusz) STUDIO TOUR 2026
description: ''
video_id: 9qxHXxNR9Ls
video_url: https://www.youtube.com/watch?v=9qxHXxNR9Ls
channel_slug: kokusz-plusz
channel_name: Kókusz+
affiliation: independent
direction: liberal
notes: A Fókuszcsoport közösség extra csatornája
published_at: '2026-12-31T09:00:19+00:00'
duration_sec: 2332
tags:
- kókusz
- fókuszstúdió
- stúdiótechnika
- technológia
transcript_source: youtube_subtitle
summary_model: z-ai/glm-5.3-flash
---

<!-- SECTION:TLDR -->

- A Kókusz+ év végi „Studio Tour 2026" videójában a műsorvezető és Lali, a technikai vezető mutatja be a stúdiókomplexum változásait.
- Legnagyobb technikai újdonság a 10G hálózat: minden kamera távolról vezérelhető saját fejlesztésű appból, csak a fókusz nem (az optikákban nincs motor).
- A 02-es stúdióban szűnt meg a Világjegy-díszlet; a szoba fókuszcsoport- és vágószoba lett, felhőalapú, proxy-alapú közös vágással.
- Erős a backup-kultúra: backup Yamaha hangkeverő, óriás powerbankek kinti forgatáshoz, LED-fénycsövek a háttérvilágításhoz.
- A Világjegy ideiglenes helyre került, hosszú távon green screenre váltanak; a zöld hátteret külsős 3D-designer készítette Unreal Engine-ben, nem AI.
- A vezérlőszobában saját fejlesztésű programok váltották az összebugosodó OBS-rendszert: egy gombnyomásra átállnak a műsorok, a felvételek automatikusan a szerverre mentődnek.

> „Ez az életterünk, kezeljétek bizalmasan." – a vezérlőszobáról

- A Black Magic keyer valós időben választja le a zöld hátteret, így green screen élő adásban is használható.
- A hangot 32 bit floatban rögzítik, így a túlvezérelt jel utólag helyrehozható; az AI-t csak asszisztensi feladatokra használják (szinkronizálás, b-roll keresés).
- A túra arra a bejelentésre zárul, hogy új stúdió nyílt egy emelettel lejjebb; az irodát ismét kinőtték.

<!-- SECTION:DETAILS -->

A Kókusz+ csatorna év végi „Studio Tour 2026" videójában a stáb két tagja – a műsorvezető és Lali, a technikai vezető – végigvezeti a nézőket a 2026-os stúdiókomplexumon, bemutatva, mi változott az előző évhez képest. A túra a 03-as podcaststúdióval indul, majd a 02-es stúdió, a vezérlőszoba, az operatív iroda és egy új stúdió következik.

## Bevezetés: miért készült a túra

- A stúdiótúra nem volt betervezve; a nézői igényre (Ádám információja alapján, „legalábbis rétegszinten") döntöttek mellette.
- Nagy, látványos változások nincsenek, de a háttérben sok minden komfortosabbá vált.

## A 03-as podcaststúdió

- Ez a legkisebb stúdió, mégis innen forog a legtöbb műsor; a „csapó" mostanában itt forog, a társasos műsorokhoz elkészült egy top view kameraállítás, a válságstáb és a célnagyár-tartalmak jelentős része is itt készül.
- A kamerák továbbra is Black Magic 6K stúdiókamerák.
- **10G hálózat**: a legnagyobb technikai újdonság – az összes kamera Etherneten keresztül vezérelhető (fehéregyensúly, színhőmérséklet stb.) távolról, saját fejlesztésű alkalmazásból telefonról vagy gépről. A fókuszt nem lehet távolról állítani, mert a cine-optikákban nincs motor; a Canon optikás „totál" kamera viszont távolról vezérelhető.
- Új mini setup került a stúdióba egy Macekkel: a célnagyár-forgatásokhoz rögzítésre, bejátszók kezelésére (ezt Csaba szokta intézni), backup-rögzítésre.
- A társasos top view kamera felszerelése „jó nagy szopás volt" – a lefestett csőre fél óráig rángatták fel a bilincseket.
- Ádám számára egy kis bidirekcionális átalakítón keresztül kijelzőt kapott, hogy lássa a top view kamera képét, miközben a társast tolja be – így tudja, benne van-e a képben.
- A multiview-képernyőket kiváltották: a stúdióban lévő emberek ugyanis folyton a tévét nézték, ami rosszul nézett ki; helyette csak egy nagyított nézet megy ki órával és a vezérlőből írt jegyzetekkel a forgatás állásáról.

## A 02-es stúdió

- Itt változott a legtöbb: a Világjegy-díszlet teljesen megszűnt, „kinőttük az irodát egy év alatt". A szobából fókuszcsoport- és vágószoba lett; Pali és Sanyi ide jön vágni, Bencének is van asztala.
- Egy mozgó setup készült a Geogessernek, amit a podcastből szoktak kihordani.
- A régi Kókusz+ PSS-setup is ide került, bár kábeles internet van húzva, nem használják.
- **Felhőalapú vágás**: a Black Magic saját felhőszolgáltatására proxy-k kerülnek fel, így párhuzamosan tudnak dolgoznak hangon, fényen, váágáson, és könnyen adják át egymásnak az anyagokat. Az eredeti fájlok az irodai hálózatról érhetők el, csak a végső exporthoz kellenek. A nagy anyagok proxyval 50–60 GB helyett kezelhetők (a legdurvább stúdión kívüli anyag 1,12 TB volt). A projekt közepén álltak át – a Potyondi-adásnál muszáj volt egyszerre csinálni a hangot és a fényt –, de simán sikerült.
- **LED-fénycsövek**: a hátteret most már ezekkel világítják meg, távolról vezérelhetők, Bluetooth-on mennek (DMX-et is tudnának, de nem használják). Két szett, összesen nyolc cső – „az egyik legjobb befektetésünk volt". Hátrányuk, hogy csak felfelé fognak, műanyagból idővel törnek, és nem lehet őket függőlegesen elfordítani.
- **Óriás powerbank-ek**: kameraállványra szerelhetők, FX3-mal, lámpákkal, softboxokkal összeszerelhető kint forgatáshoz; egy FX3 állítólag 28–30 órát bírna így.
- Új hosszú teleobjektiv (600 mm, full frame-en) – Ádám vásárolta, mert szarvasokat akart fotózni; a stáb szerint „GTA-ban több szarvas fotózott", és a Dürer-közönségforgatáson sem volt hasznavehető, mert túl közel volt a kamera.
- Backup hangkeverő: a fő keverő két hónap alatt elromlott (megjavították), ezért lett backup Yamaha DM3. A raktárból egy kisebb keverő is került elő, de a nagyobb Yamaha a „házi podcasttezés teteje" – több kimenet-bemenet, jobban routolható.
- A backup-kultúra fontos: „egyik pillanatról a másikra be tud szarni" egy eszköz, és nem tehető meg, hogy két hétig nincs adás. Gyakorlatilag mindenből van backup, csak a streamergépnek nincs (bár PC-n minden rögzül backupként).
- **Dekatlanos kiskocsi** – „a legjobban elköltött 20x000 Ft-os dolgunk", Anitának hála; könyvek szállításához, eseményekre is hasznos.

## A Világjegy-stúdió (ideiglenes hely)

- A Világjegy (a három leányzó műsora) ideiglenesen ide került – ez vészmegoldás; hosszú távon green screenes technológiára váltanak.
- A zöld háttér kísérleti jelleggel Julcsihoz készült, de nem ők csinálták: külsős 3D-designer készítette Unreal Engine-ben. „Ez nem AI háttér, hiába írták sokan."
- A másik két műsorvezetővel közösen kell még kitalálni a hátterüket; remélhetőleg jövő év első felében megugrik a projekt.
- A szoba nagyon zsúfolt, a fotózások macerásak; itt is ugyanolyan Black Magic kamera van, 35 mm-es változatban.
- A Kókusz Pluszon Ádám kifejtette, miért nem lett háromrészes a pilot-adás háttere.

## Apróbb újdonságok, relikviák

- Kallxpcó-szekrények kerültek a raktárhelyiségbe (Ildi másfél héten át pakolt nyáron, „egy hétig élveztük, aztán ugyanolyan dsumbuy lett").
- A régi raktárból igazgatói iroda lett – Ádám hóbortja.
- Könyvbemutatóra készült floknyomásos póló, Vái Pistától kapott dugattyús (állítólag hamutartó) relikvia.
- A kandalló 100%-ban eszik (ízlopálja desztillált vizet), de még nem működik. Lali tavaly Ádám félrekommunikációja miatt vett céges számlás KP-ért desztillált vizet – „abba a KP-mennyiségben, amennyi kijön, annyit vegyek" –, míg Ádám szerint csak hármat kellett volna; a készlet még mindig ott van.

## A vezérlőszoba

- „Ez az életterünk, kezeljétek bizalmasan" – minden kamera és hang ide fut be.
- Az ATEM-pult megvan mióta a csapat itt van, de bugos, és egyre kevesebbre használják (a meghang fut bele).
- A fő hangpult a Yamaha, ebbe fut be minden hang; a hang a falakból a Fókus Ride-ba, onnan a recording gépbe (piros gép) megy, Reaperben rögzül sávonként. Az OBS-ben csak a master rögzíthető volna – a pluginok „olyan hitványak voltak", hogy nem tudtak sávonkénti hangot megoldani benne.
- A streamgép Hag-ként hangkártyaként is működik; a bejátszó hangját is innen tologatják.
- **Black Magic „lyukasztó" (keyer)**: a Világjegy green screenjéhez kell – real-time választja le a zöld hátteret a hajról stb., nem utómunkában, így élőben is mehet green screennel, jobb minőséggel. Key és matte fájlokat külön is rögzít. Még ők is tanulják: eddig egy adásnál használták, most kettő jön.
- **Saját fejlesztésű programok (a „Clóddal")**: az OBS legnagyobb problémája volt, hogy négy kamerához négy OBS kellett, ami folyamatosan összebugolt. Ezért saját programot íratott a stáb: a kamerák befutnak, a Stream Deckre minden programozva van, és egy gombnyomásra (pl. „fókuszcsoport") minden átvált – két műsor közötti rövid átállásnál óriási időnyerés. A program a gépet (tárhely stb.) is monitorozza.
- Egy másik saját program a kamerákat is vezérli (Canon fókusz stb.), és a felvétel leállításakor automatikusan a szerverre menti, mappát készít – nem kell SSD-t húzkodni. Heti menübeosztás és minden „szar" is egy helyre került bele.
- A meglévő gyári programokkal kapcsolatos tapasztalat: „sokkal többet tudnak, mint amire szükségünk van", ezért bonyolultabbak és kevésbé stabilak – ezért jöttek a saját megoldások.
- Lali Ádámtól kapott kötelet – „mindenki bízza a fantáziájára, miért kapta".

## Hangtechnika és utómunka

- A hangmérnök fülében élőben kontrollálja a hangot; kint forgatáskor frusztráló, ha nem hallja, hogy elveszik a jel. A Kubinál 5–6 óra anyagból pár másodperc darálódott el a Dunaparton; múltkor fél perc nem lett felvéve – „de ahhoz képest, hogy mennyit forgatunk, nagyon kevés a gond".
- 32 bit floatban rögzítenek: ha túlvezérlik a jelet, utólag vissza lehet húzni, mint a RAW fotón a kiégetést – „több a meló, de kevésbé baj".
- A stáb mottója önkritikus: „mi a szarból csináltuk a legtöbbször utómunkában a kármentést" – az lenne a jó, ha a nyersanyag lenne jó, és az utómunka csak porcukor; de kármentésben „egész ügyesek vagyunk".
- A legproblémásabb eszközök: az OBS (szoftver) és a streamgép (hardver). Egy Sony alfa 10 bites kamerát túlmelegedés miatt kiraktak; a Samsung T7 SSD-k egy típushiba miatt haltak meg (4 TB), ezért most M.2-es belső SSD-s házban használnak külső meghajtókat – stabilabb és gyorsabb.

## AI az utómunkában

- Nem generatív tartalomhoz használják, hanem „asszisztensi feladatokra": letölti az anyagot, összeszinkronizálja, b-rollt keres a netről. Példa: egy 4 órás videóból a Világjyeghez használható 15 másodpercet gyorsan megtalálja és kiszedi.
- Jövőre komplex Kókusz Plusz-epizódot terveznek a vágós AI-tanulságokról.

## Iroda és egyéb

- Az iroda kinőtték: nagyon sokan lettek, plusz asztalok kerültek be, de „már ezt is megint kinőjük".
- Új stúdió nyílt egy emelettel lejjebb – a túra erre a bejelentésre zárul.
- Apróságok: öntapadós tépőzár-hengerek (drága, de kamerákra, mikrofonokra vevők rögzítéséhez jó), pici, meglepően jól szóló mikrofonok (MK2 már kijött belőlük), polcok és fiókok – korábban minden az asztalokon hevert.
- Lali elvett „hálószobájából" irodát csináltak Ádámnak/Borkának – „nagyon súlyos sérelmem"; a szobát többen „sírószobaként" szeretik.

<!-- SECTION:UNCERTAIN -->

- Több eszköznév ASR-torzult: „kallxpcó" (szekrény/szerver típus?), „Clód"/„Cllud" (valószínűleg egy személy beceneve, aki a saját programokat írta), „Fókus Ride" (valószínűleg egy audio interface/pult neve), „totál" kamera megnevezés bizonytalan.
- A „sineoptikák" kifejezés valószínűleg cine-optikákra utal, de a pontos alak bizonytalan.
- A videó eleji „be kéne köszönnöd" poén után a beszélők nevei (Ildi, Lali, Ádám, Csaba, Pali, Sanyi, Bence, Anita, Julcsi, Borka) csak keresztnéven szerepelnek, teljes azonosításuk a csatorna kontextusán kívül nem lehetséges.

## Átirat

<details>
<summary>Teljes átirat megjelenítése</summary>

[00:00:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1) Annyira ügyes vagy, Ildi.

[00:00:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2) Yes.

[00:00:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=3) Most már csak be kéne köszönnöd valamit.

[00:00:05](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=5) Nekem miért?

[00:00:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=11) Üdv [zene] mindenkinek újra itt a 2026-os stúdióban.

[00:00:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=13) Engedtünk a nyomásotoknak, mert ez nem volt betervezve.

[00:00:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=17) Van elég bajunk így is, de Ádámtól azt az infót kaptam, kaptuk, hogy erre igény volna, legalábbis ilyen rétegszinten.

[00:00:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=25) Úgyhogy gyorsan körbejárjuk idén is, hogy mi változott.

[00:00:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=30) olyan nagy látványos változások nincsenek, de de azért nekünk így a háttérben elég sok minden komfortosabb lett, vagy kényelmi szempontból jobb lett.

[00:00:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=37) Kezdeném itt.

[00:00:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=37) Itt vagyunk a podcastben, a 03-as stúdiónk, azért ezt már láttátok jó sok műsorban.

[00:00:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=42) Mostanában itt a csapó forog, a társasos token lett végre ilyen top view nézetünk, nem a legjobb, de majd fejlődik.

[00:00:52](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=52) A válságstámos pénőpályán van, de az is itt forgott, illetve a célnagyár contentek nagyon nagy százaléka, az tulajdonképpen itt forog mostanában.

[00:01:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=60) A kamerasupunk az ugyanaz, Black Magic stúdió kamerákat használunk.

[00:01:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=66) 6K.

[00:01:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=66) Itt van Lali is.

[00:01:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=66) Ő az egyik legnagyobb komfort fejlesztésünk.

[00:01:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=69) De viccet félretéve, itt ami változott tavalyhoz képest, az a 10G hálózat, ami kiépült.

[00:01:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=75) Várjat mutatom most.

[00:01:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=77) Tényleg nem már.

[00:01:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=77) Könyörgöm Lali, miért miért szopatsz minket tehát?

[00:01:20](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=80) Csak a izét mutatom meg.

[00:01:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=81) Aha.

[00:01:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=81) Csak a csak csak csak azt.

[00:01:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=83) Jó, ezt már kivágod.

[00:01:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=85) Ez ne látszódjon csak az.

[00:01:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=87) Mi?

[00:01:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=88) Na tessék.

[00:01:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=88) Itt van.

[00:01:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=88) Itt van jó.

[00:01:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=90) Ott ott a 10G hálózatunk, de már ez mondják, hogy k management.

[00:01:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=92) Na mindegy.

[00:01:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=95) Ó, azt úgy is mondják.

[00:01:36](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=96) Igen.

[00:01:36](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=96) Tehát ez az a lényeg, hogy a összes kamera megkapja a Ethernet porton keresztül az infókat.

[00:01:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=100) Tudjuk vezérelni a kamerát.

[00:01:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=102) Jelenleg igazából csak a kameratestet tudjuk vezérelni, mint gondolok itt a színhőmérsék lehet.

[00:01:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=107) Mik voltak?

[00:01:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=111) Hát tudunk rárakni.

[00:01:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=111) Hát amit a Black Magic kamerából be lehet állítani, azt be tudjuk állítani távolról is a vezérlőből.

[00:01:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=119) jósága az lenne, hogyha fókuszt is tudnánk állítani, de ezek a sineoptikák, ebben nincsen motor, tehát ezt csak manuálisan tudjuk.

[00:02:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=124) Majd kitalálunk valami szerkezetet rá, hogy ami tudja vezérelni.

[00:02:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=128) Cserébe ott a totál, amin Canon optika van.

[00:02:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=133) Ez távolról vezér vezérelhető.

[00:02:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=133) Erre majd később Lali kitér, mert ő a nagy mágus ilyenekben, és lett egy ilyen saját applikációnk ilyen vezérlő szinten, és tulajdonképpen telefonról, gépről, bárhonnan elérjük a kamerákat, és ezt tudjuk állítani.

[00:02:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=148) Amúgy ebben a szobában szerintem az egyetlen újítás tavaly óta az a hálózaton kívül az ez az asztal.

[00:02:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=152) Hát meg a meg a Mac, tehát ide kábé be lett költöztetve egy mini egy mini setup, mert itt a célnagyár forgatások miatt ugye azért nekünk itt a Fókus stúdióban mindig a saját cuccunk lesz a prioritás, de elindult a szénnagyár forgatás, ami mi felelünk és ezért kellett egy setup, ami hát bekap rögzítést tud tenni.

[00:02:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=175) Asztal.

[00:02:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=175) Ez így vanikó.

[00:02:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=178) Tessék, várjál, kinyitom.

[00:03:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=180) Mindegy csúnyaságot megmutat.

[00:03:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=181) De nem, nem, nem, ez nem csúnya, ez egy Mac.

[00:03:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=182) Igazából Csaba szokott itt ülni a forgatásoknál, ő intézi bejátszókat meg ilyesmi, meg néha a backup backup is rögzül ide, hogyha telítődés van a vezérlőben.

[00:03:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=191) De itt igazából igen, nem sok minden változott.

[00:03:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=194) Tulajdonképpen tényleg ez a 10G, a Mac meg esetleg a Topu, amit elkezdtünk használni ugye a társasos felvételek miatt.

[00:03:20](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=200) Ú, az jó nagy szopás volt.

[00:03:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=202) Igen, azt jó volt fölrakni, emlékszem az asztal tetejére kellett a létrát föltenni, hogy fel tudjunk mászni.

[00:03:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=208) És ugye a bilincsek fel voltak téve, és utána lett lefestve a cső, mikor már fel lettek téve a bilincsek, úgyhogy nem lehetett lehúzni.

[00:03:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=215) Úgyhogy szerintem arra ráment egy fél óránk, mire így végigrángattuk a lefestett csövön a bilincseket, de megoldottuk.

[00:03:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=223) Még annyi fejlesztés, hát hatalmas fejlesztés.

[00:03:45](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=225) Ildi, ezt neked címzem ezt a fejlesztést ez annyira unalmas, hogy elmondani nem tudom.

[00:03:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=229) Ádám amikor itt társasozni szokott, ugye ez az asztal szétszedhető és le szoktuk emelni.

[00:03:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=235) Ott szoktott ott szokta fölvenni a társasokat.

[00:03:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=236) És mivel fogalma sincs, hogy a to kamera hol van, amikor betolja a társast, ugye nem tudja, hogy medtől meddig tart a kép, ezért itt szokott, most nincs kiépítve, de itt szokott jönni egy ilyen kis bidirection átalakító, és SD-n keresztül megjön a kép a vezérlőből, és ilyen pici ici pici kijelzőn látja azt a nézetet, ami fönti kamera.

[00:04:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=256) Ühüm betolja a társast, akkor legalább látja, hogy most akkor benne van a képben, vagy nincs.

[00:04:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=262) Most én is rengeteg újdonságot fogok tanulni.

[00:04:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=264) Egyébként, hogyha most viccet félretéve, ha van kérdésed, mármint ilyen most ezt nehés félre, tényleg jó értelemben vett, hogy laikusként nem értesz hozzá.

[00:04:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=271) Hogyha van kérdés, akkor nyugodtan meg, hogy mi minek van itt egyáltalán.

[00:04:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=275) Aztán valószínűleg 10-ből nyolcra úgy se tudunk válaszolni.

[00:04:39](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=279) [nevetés] Na ez a fejlesztés hatalmas dolog.

[00:04:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=282) rájöttünk, hogyha kirakunk, kint hagyunk ilyen multiview cuccokat, akkor akaratlanul is az itt szereplő emberek mindig a tévét nézik nagyon durván.

[00:04:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=288) És az nem néz ki jó a kamerában, hogy mindig kitekintnek, ezért igazából csak ez a nézetet, ezt a nézetet szoktuk kinagyítani.

[00:04:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=296) Ez egy óra meg jegyzetet tudunk hagyni a vezérlőből, tehát lássák, hogy hol tart a forgatást.

[00:05:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=303) Ez szokott nagyon nagyba kint lenni, de azt legalább nem nézegetik, úgyhogy ennyi változás van.

[00:05:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=309) Hova megyünk, Lali?

[00:05:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=309) Hát, hát jövünk a kettes stúdióba.

[00:05:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=311) Egyébként szerintem stúdió szinten ez változott a legtöbbet tavaly óta, mert ugye itt volt régen a világjegynek a díszlete.

[00:05:18](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=318) Ez gyakorlatilag egy az egyben megszűnt, meg kinőttük az irodát gyakorlatilag egy év alatt.

[00:05:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=325) És ugye most itt Pali meg Sanyi szokott ide bejönni vágni.

[00:05:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=328) A túloldalt még ott van egy asztal Bencének is, és gyakorlatilag ebből a szobából lett egy fókuszcsoport per vágó szoba, illetve itt van még most egy setup.

[00:05:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=342) Ez most a Geogessernek van megcsinálva, de ez ugye nagyon mozgó setup, tehát mondjuk a podcastből szoktuk kihordani ide a kamerákat.

[00:05:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=347) Ez nincsenek dedikáltan.

[00:05:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=351) Ami ott volt régen, volt ott egy kókus plusos PSS setup.

[00:05:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=354) Az most azt is felejtettem már.

[00:05:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=356) Tényle.

[00:05:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=357) Az ugye átkerült.

[00:05:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=357) Na várjál.

[00:05:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=359) Kázi ide.

[00:05:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=359) Várjál, várjál.

[00:05:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=359) átkerült onnan a PSS szatap ide.

[00:06:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=362) Hol van a PS?

[00:06:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=364) Lali, Hol a PS?

[00:06:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=366) Eltűnt.

[00:06:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=366) Ide is be van húzva kábelesen az internet, de nem használják szerintem.

[00:06:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=371) De igen.

[00:06:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=372) Aha.

[00:06:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=372) Hát most már mióta, mert vágás terén áttértünk arra, hogy most már felhőben vannak a nagyobb projektek, hogy tudjunk párhuzamosan egyszerre hangot csinálni, fényelni, mert vágni, meg könnyen át tudjuk egymásnak adni.

[00:06:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=383) Mondd el, hogy mi ez, mert kérdés lesz, hogy milyen izébe.

[00:06:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=386) Hát ez ugye a Black Magicnek van a saját felhőszolgáltatása.

[00:06:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=388) Most ott van létrehozva a projekt, oda minden nyersanyból fel van töltve egy proxi a Black Magicnek a szerverére, és akkor gyakorlatilag mindenki csak a proxit kell letöltenie, és itt az irodán belül medik hálózatról eléri mindenki a az original fáokat, de az igazából csak a végső exporthoz kell, és így sokkal könnyebben át tudjuk adni az anyagot egymásnak.

[00:06:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=411) párhuzamosan tudunk benne dolgozni, úgyhogy ez nagy könnyítés.

[00:06:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=414) Viszont ehhez meg ugye kell a kábeles net, hogy stabilabb legyen, amikor felhőből dolgozunk.

[00:07:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=420) Hát de nekem otthon nagyon ócska internetem van, és otthon is tudok dolgozni.

[00:07:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=423) De azért, mert letöltöd a proxi.

[00:07:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=424) Ja, én az SSD Na jó, csak azért jó a proxi is, hogy az 50-60 gig egy nagy anyagnál is.

[00:07:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=428) Ha meg nem proxi, akkor meg ilyen fé tera volt szerintem.

[00:07:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=432) Pont a túróci szabi is stúdión kívül, valami 1,12 ter az volt a legdurvább.

[00:07:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=439) És azt azért hurcibálni meg nem tudom.

[00:07:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=441) Egyébként én féltem ettől a felhős melótól, hogy mennyire lesz fluid.

[00:07:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=448) Szinte semmit nem veszek észre belőle, hogy nem teljes offline csinálom.

[00:07:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=449) Tök jó.

[00:07:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=452) Én különösen feltűn, mert hát ezt is ilyen jól oldottuk meg, hogy egy projekt közepén álltunk át felfre.

[00:07:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=455) [nevetés] Tehát a potyondit azt Pali megvágta egyszer, csak egyszerűen annyira nem volt idő, hogy muszáj volt tek egyszerre csinálnunk a hangot meg a fényt.

[00:07:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=462) Úgyhogy így a projekt közepén úgy döntöttünk, hogy akkor ebből csináljunk egy felhő alapú projektet, de sikerült simán.

[00:07:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=467) Ugye itt van még Ádámnak a fókuszcsoportja, amiben semmi változás nem volt.

[00:07:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=476) De hogy nem lett füst lett.

[00:07:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=477) Ja, hát az volt eddig is, csak nem [nevetés] itt volt.

[00:07:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=479) De egyébként igen, ezen a téren semmi nem változott.

[00:08:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=483) Ugyanúgy benyomjuk.

[00:08:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=483) Hát ebbe ami változott, de ez nem csak ebbe a szatába, de ugye, hogy lettek ezek a ledfények, most már ezekkel szoktuk megvilágítani a hátteret.

[00:08:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=493) Igen, ez vezérelhető távolról, és ezt használjuk itt Geogesser podcastes műsorokban, illetve a legfontosabb, hogy ott indult előtt, hogy így tényleg használtuk műsorszinten a TK.

[00:08:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=502) A ott ráadásul négy fény is bent van, tehát fölül is van kettő állványon, meg földön is.

[00:08:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=510) Nagyon jó cucc, nem olcsó, de nagyon jó.

[00:08:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=512) És ilyen fotózásokhoz is jó fotózásokhoz tök jó stúdión kívül is szállítható.

[00:08:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=517) Ilyen dobozba megy, amikor ezt a kisbuszból kiveszem.

[00:08:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=520) Így.

[00:08:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=520) Ez úgy néz ki, kin is megyek már, mint egy mesterlövész.

[00:08:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=524) Tehát [nevetés] kéne ilyen feketébe mennem, és ezzel végigmennék az utcán.

[00:08:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=528) Lehet, hogy azért néznének, de nekem azért egy hátrányt elt szeretnék mondani, mert ez nagyon idegesít, hogy csak ilyen felfogatók jönnek hozzá.

[00:08:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=537) Egyrészt műanyag, törnek idővel.

[00:08:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=537) És ezt, hogyha azt szeretném, hogy elfordítani függőbe, ezt nem tudom megtenni.

[00:09:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=542) Az sokszor jó tett volna.

[00:09:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=544) Gondolom kell kiegészítő hozzá.

[00:09:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=546) Vagy most megírja valaki kommentbe, hogy olyan hülyék vagyunk, hogy meg kéne egy izét nyomni, vagy fordítva fölrakni, és lehetne.

[00:09:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=550) De amúgy nagyon hasznos és jó cucc.

[00:09:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=552) Aksiról is megy mindenhogy.

[00:09:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=554) DMX-et is tud egyébként.

[00:09:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=556) DMX-es nem használjuk, tehát most simán Bluetooth-on keresztül, ugye Bluetooth-on keresztül.

[00:09:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=562) Aha.

[00:09:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=562) Igen.

[00:09:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=562) Megy.

[00:09:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=562) De ez az egyik legjobb befektetésünk volt, ezért is két szett is van ebből.

[00:09:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=567) Tehát összesen nyolc ilyen fénycsövünk volt.

[00:09:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=569) Ez valóban ezt szerintem tavaly még nem volt.

[00:09:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=572) Nem, szerint szerintem legalábbis nem.

[00:09:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=575) Meg ami most eszembe jutott a pultról, hogy amik lettek még eszközök tavaly óta, lettek ilyen csodás óriás powerbankjeink.

[00:09:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=583) Ezek ugye azért nagyon jók, mert rohadt nagyok.

[00:09:45](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=585) rá lehet ugye tenni a kamera állványára, és gyakorlatilag ugye össze lehet úgy szerelni például az FX3-akkal, de akár Igen, [zihálás] így, de gyakorlatilag össze lehet szerelni akár lámpákkal is, softboxokkal, bármivel és ezekkel például egy kinti forgatással, amikor egész nap állványon van a kamera, akkor nincs az, hogy folyamatosan aksit kell cserélgetni, hanem végig tud menni.

[00:10:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=611) Én úgy tudom, hogy egy FX3-at, amivel most is forgatsz, az legalábbis, hogyha elindítom, azt írja ki, hogy egy 28-30 órát képes lenne felvenni, vagy igaz, vagy nem, de akkor is sokkal több, mint hogyha van nálunk egy csomó aksik.

[00:10:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=623) Ja, meg lehet még egy FX3-unk.

[00:10:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=625) Lehet még egy FX3-unk.

[00:10:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=625) És ez csak nagyon távolról tényleg Ildi.

[00:10:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=628) Tessék.

[00:10:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=628) Várjál, ezt majd meg tudom mutatni.

[00:10:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=630) Igen, mert így már meg tudjuk az FX3-at is mutatni.

[00:10:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=633) Igen, mert sose tudjuk, mert mindig azzal fortuk.

[00:10:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=634) Hoppá, majdnem egy FX3-unk lett újra.

[00:10:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=637) [nevetés] De igen, az ennyi.

[00:10:39](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=639) Igazából ez lett egy kamer igazából ami még változott, csak már fel se tűnik, hogy ez változott, mert nekem ez egy fájópont, mert amikor nyáron mindenki nyaralgatott meg minden, akkor itt pakoltam másfél héten keresztül, és igazából ezt egy hétig élveztük, mert ugyanolyan dsumbuy lett.

[00:10:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=657) Itt lett berakva két ilyen kallxpcó ahol rengeteg szírszar van.

[00:10:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=659) Most egyébként ez mikor megy ki?

[00:11:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=664) Micsoda?

[00:11:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=664) Ez hát nem tudom.

[00:11:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=666) Na mindegy.

[00:11:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=667) Csak akartam mondani, hogy lesz csütörtökön egy forgatásunk, vagy kivágod, nem a ruf bálintos forgatás.

[00:11:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=672) Arra van előkészülve.

[00:11:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=672) Tehát most nagyobb a kupi meg töltve van minden.

[00:11:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=673) De itt egyébként majd szépen felcímkéz, ezt mindig elmondom, felcímkéz, minden szépen lesz, hogy optikák, hang, nem tudom.

[00:11:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=681) Tehát lehet egy ilyen falunk.

[00:11:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=684) Ugyanis a régi raktárunkból igazgatói iroda lett, vagy mi?

[00:11:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=686) Á, [horkantás] mutasd meg a főnököd hóbortjait.

[00:11:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=692) Ádám megvette.

[00:11:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=695) Ez az, amit ő Ádám azt mondta, hogy az az jó lesz.

[00:11:38](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=698) Azt egyszer megöttük.

[00:11:38](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=698) Azt amúgy lehet megvolt már tavaly is, nem tudom, de a válságstáb amikor kint volt, akkor akkor vettük.

[00:11:46](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=706) Meg mondta Ádám, hogy jó lesz, mert majd ő szarvasokat fog fotózni.

[00:11:50](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=710) GTA-ban több szarvas fotózott.

[00:11:50](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=710) De tudod mi a jó?

[00:11:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=713) amikor volt a nyári évadzárónk a Dűrerbe, és ugye kellett felvételt készíteni.

[00:11:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=719) Na mondom, végre tudjuk használni, mert a kamera közönség megett olyan messze lesz, hogy nem igaz.

[00:12:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=724) Fölraktuk ezt, [nevetés] és és Ádámnak í a pofáját lehetett látni, olyan közelre vitte, úgyhogy sokkal kisebb nem tudtuk.

[00:12:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=734) De egyébként tényleg nagyon jó, csak egyszerűen 600-as nem full frameen.

[00:12:18](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=738) Várjál.

[00:12:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=739) 600 hat 600 200-as igen 200 de nekünk ez sok tehát ezt gyakorlatilag ezt sose tudjuk kihasználni.

[00:12:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=746) Viszont lett egy backup hangkeverőnk, mert ez tulajdonképpen két hónap alatt beszart.

[00:12:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=751) Nagyon szeretjük, csak beszart, de megjavították és visszaküldték, úgyhogy van egy backup Yamaha DM 3-Spó.

[00:12:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=757) Ez meg még a izé.

[00:12:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=757) Ez viszont biztos nem volt meg tavaly, mert ez meg a Igen.

[00:12:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=762) A roachóra lett véve egy ilyen kis ó keverő, ami egyébként nem is volt használva a rócsó, hanem backupnak lett csak elvíve.

[00:12:50](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=770) Has de ez most ilyen ilyen kic de végül miért nem akkor azt használ?

[00:12:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=773) Mert azért ez sokkal tehát több kimenete bemenete van, sokkal jobban rootolható.

[00:12:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=778) Hát azért ez egy komolyabb cucc jóval ez ilyen házi podcasttezés teteje, mondjuk így.

[00:13:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=782) Tök jó kis cucc, de azért ez más liga.

[00:13:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=787) És egyébként ez ilyen emlékszem, amikor mondjuk még nem ezekben voltam benne, és akkor láttam ilyen stúdió túrokat, meg hogy meg, ebből is van még egy, abból és mondom, meg, de jó megy, meg hogy ez milyen nagyszolás.

[00:13:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=797) Ez tűnhet így egyébként tényleg, hogy basszus két ilyen van.

[00:13:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=802) Egyébként nem ez a legdrágább cucc, de hogy két ilyen van.

[00:13:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=803) Mióta itt dolgozunk, látjuk, hogy mennyire sérülékenyek és ilyen nem megbízhatóak a cuccok.

[00:13:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=811) Tehát itt adás nem maradhat el meg állhat.

[00:13:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=814) Hát igen, mer az a baj, hogy egyik pillanatra a másikra be tud szarni, és akkor nem tehetjük meg azt egyszerűen, hogy akkor most két hétig nem lesz adáson, addig megjön az új.

[00:13:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=823) És sok esetben egyébként igen, várni kell, tehát ez a külföldről jönnek és még hogyha raktárom van, akkor jó, akkor nagy eséllyel pár nap, de érted most akkor fél izé, tehát nem tudunk hangot felvenni.

[00:13:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=833) Igen, meg nem tudom.

[00:13:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=834) Szóval hát gyakorlatilag most már szerintem mindenből van backup.

[00:13:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=839) Gyakorlatilag szerintem egyed a streamergép az ami az amiből nincs jelenleg plusz egy backup PC-n minden.

[00:14:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=847) De hogyha az teljesen lehalna, akkor is tudnánk azt venni.

[00:14:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=849) A recording PC az meg elég erős, de lehet itt mondani a legdrágább dolog, a legjobban elköltött 20x000 Ft-os dolgunk.

[00:14:18](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=858) Az ez Anitának hála.

[00:14:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=863) Ez egy megváltás.

[00:14:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=863) Ez egy dekatlanos kiskocsi.

[00:14:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=866) Köszi Anita.

[00:14:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=868) Nézd, ez a legjobb.

[00:14:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=869) Amúgy annyira szeretnénk beleülni, hogy tudjatok húzni benne.

[00:14:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=871) Mit csinálni?

[00:14:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=872) Húzni.

[00:14:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=873) Hát it [nevetés] húzni.

[00:14:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=875) Elhúzlak.

[00:14:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=877) [zihálás] De ez nagyon vagány.

[00:14:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=877) És és hányszor jól jött már, amikor sok könyvet le kellett pakolni, már mentünk valami eseményre, úgyhogy nekünk is nagyon hasznos, nem csak nektek.

[00:14:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=888) Na hát igen, ez nagyon sűrű lett és kupis, de azért itt van a legnagyobb élet ugye napí.

[00:14:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=895) Meg egyébként ez a legkisebb stúdiónk és innen forog a legtöbb műsorunk egyébként.

[00:14:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=899) Amit előbb láttátok, hogy a kettes stúdióban teljesen megszűnt a világjegy setup.

[00:15:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=903) ideglenesen át lett ide rakva.

[00:15:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=903) Ez egy ilyen vészmegoldás úgymond.

[00:15:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=906) Ugye itt az a ikonikus fehér háttér, amit sokan nem tudtatok értelmezni, de nem néztetek elég.

[00:15:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=913) Mi az a csatornal?

[00:15:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=913) Hogy wir W wired ott a ott azért láthattatok ilyet.

[00:15:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=917) Meg Ádámnak ezzel nem volt baja, de azért ezt valamennyire, ha jól tudom, lehet kommunikálva, hogy ez egy átmeneti időszak, mert az összes világjegy, tehát a három leányzó műsora, az green screenes dologba megy majd át.

[00:15:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=934) készült ugye a Julcsihoz kísérleti jelleggel, csak hát ez is azért komolyabb projekt volt, mert nem is mi csináltuk a hátteret, hanem ugye Unreal Engine-ben csinálták meg, és az meg lett bízve egy külsős kifejezetten olyan ember, aki érte ez.

[00:15:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=949) Nem tudom ennek mi a neve.

[00:15:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=953) Hát 3D deszigner nem tudom nem tudom rá lehet hú, de az a lényeg igen, hogy ez külsős ember csinálta meg nekünk ezt a hátteret.

[00:15:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=958) Nem, ez nem AI háttér.

[00:16:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=960) Hiába írták sokan.

[00:16:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=962) Igen, hanem ezt rendesen ember megterze, és nyilván még a másik kettő műsorvezetőn is össze kell rakni.

[00:16:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=967) A műsorvezetőkkel közösen kitaláljuk majd, hogy milyen legyen.

[00:16:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=970) És ez folyamatban hát remélhetőleg jövő év első felében azért ezt megugorjuk.

[00:16:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=974) És ez még mindig csak ha green screen ide vagy oda, még annak is ideglenes ez a hely.

[00:16:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=981) Igen.

[00:16:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=982) Tehát ez ez például kicsit macer, hogy amikor fotózás macera az túlzás azért, de hogyha fotózás van ugye hát meg ez azért eszméletlen zsúfolt ez a szoba.

[00:16:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=992) Tehát most ez nem tudom mennyire jön át így kamerán, de ez hát próbálom úgy, hogy ne, [nevetés] de gyakorlatilag itt itt nem lehet lépni gyakorlatilag az asztaloktól már kamerák ugy itt is egy ugyanolyan Black Magic kamera van, ugyanaz a melyike csak 35 ms változat.

[00:16:45](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1005) Itt nagy változás nem volt.

[00:16:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1007) Ben van egy verkamera, amit én itt szerettem, de az is kábé tényleg két hétig volt, mert ezt is kipucoltam annak idején én.

[00:16:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1015) Tényleg ilyen tök rend meg semmi nem volt itt, hogy igyekeztem még nyáron megcsinálni, csak a gravitáció hát erősebb tőlem, hogy az asztal aljára fölszereltem mindent, mikor a KVM switch csomó kábelezés.

[00:17:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1031) Nem is tudtam, hogy ilyet csináltak.

[00:17:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1033) Hát hogy mi sok nagyon sok kábel futott itt az asztal helyén, de hogyha ide benézem, most nagyon csúnya, csak nézd megfogom itt a izéket, de itt rengeteg minden fut a kábel menedzment, azt nem mondom, hogy van.

[00:17:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1044) [nevetés] De de sokkal, na mert az volt, hogy ugye itt a lábukkal taszogatták a a izét.

[00:17:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1049) Néha megképmentel, nem tudom, mert hozzáértek és tényleg ncces volt.

[00:17:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1054) Azt próbáltam, de nem olyan egyszerű, mármint hogy föl van fúrva kábelrendező meg nem tudom, de gravitáció erős és néha potyognak le kábelek, de erre figyelünk.

[00:17:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1063) Té se volt itt még tavaly szerintem.

[00:17:45](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1065) Ezt is nyáron toltam be.

[00:17:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1067) Ezt tulajdonképpen csak amit a podcastban is mutattam, órát szoktuk kirakni.

[00:17:52](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1072) Szóval, hogy itt a világes lányok nyomják annak a kamerának a műsort, akkor nyilván ide van fordítva.

[00:17:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1078) Látszik az a kamera, de nem baj.

[00:18:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1080) Hát ugyanaz.

[00:18:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1080) Itt meg látható a pont mondta Ádám is a Kókusz Plusban, hogy a három emberes jól van ez így.

[00:18:05](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1085) Ez gyakorlatilag annak a egy pilot adásnak a kísérleti átmeneti háttere lett volna, de ugye ebből nem lett semmi és nem lett háromes.

[00:18:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1096) De ezt Ádám pont kifejtette a kókusz pluszon, ami változás lehet gondolom a háttérben annak, de én arra már nem emlékszem sok kis aprós.

[00:18:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1102) Ez biztos, hogy új, mert ezt most a könyvbemutató.

[00:18:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1104) Igen, a könyvbemutató nekünk.

[00:18:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1109) Várjál, arra lehetok egy kis fényt, hogy lát.

[00:18:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1110) Ja basszus, ez nem volt felnyomva.

[00:18:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1114) Jaj, ez meg van csinálva úgy mint ami ahogy a pólón is van.

[00:18:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1117) Igen.

[00:18:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1117) Floknyomás.

[00:18:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1120) [nevetés] Hát így van.

[00:18:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1120) De ez rohadt menő.

[00:18:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1120) Ezt nagyon szeretem.

[00:18:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1123) Kedvencem ez, hogy ezt a Vái Pistától miért kaptuk ezt?

[00:18:45](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1125) Még Ádám mindig nem mondta el nekem.

[00:18:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1127) De itt van egy nagy dugattyú, [nevetés] ami amúgy egy hamutartó szerintem.

[00:18:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1134) Mennyire állat?

[00:18:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1134) Meg hüvely szerintem a a Edinás forgatásra.

[00:19:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1140) Szóval itt azért vannak relikviák meg egyébként.

[00:19:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1142) Igen, nagyon menő dolgok vannak, mert folyamatosan kerülnek ki, de egyébként nekem se tűnik föl mindig.

[00:19:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1148) Sőt, lehet, hogy a nézőknek több dolog tűnik föl belőle, mint nekem.

[00:19:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1151) Nézzétek, 100-on 100-at eszik a kandallónk, ami amúgy nem működik még.

[00:19:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1155) Ezt meg lehet mutatni.

[00:19:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1155) ízlopálja desztilált vizet.

[00:19:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1157) Emlékszel, Lali, te mentél tavaly le a Igen, mert ott Ádámmal volt egy kis félekommunikáció.

[00:19:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1164) Nem szokott ilyen történni.

[00:19:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1165) Á hát igen, ott az az volt a mondás, hogy hozzak desztinált vizet, vegyek céges számlára, és akkor kaptam KP-t.

[00:19:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1174) Na hát én ezt úgy értelmeztem, hogy akkor abba a KP mennyiségben, amennyi kijön, annyit vegyek.

[00:19:41](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1181) [nevetés] Ánább úgy értelmezte, hogy hát ho hármat.

[00:19:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1183) Úgyhogy [zihálás] tavaly óta még nézd, [nevetés] ott még mindig van.

[00:19:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1188) És ez tavaly tél elején lett megvéve.

[00:19:50](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1190) Ez az ad mit mondott a kutas?

[00:19:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1193) A kutas az gyakorlatilag kipakolták a hátsó raktárból is az összes [nevetés] létező 5 literes desztilált tűzkészletüket.

[00:19:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1199) meg, a hangot ott hagytuk.

[00:20:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1201) Mi az?

[00:20:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1201) Hát csak vesz.

[00:20:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1203) Maradj itt.

[00:20:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1204) Jó.

[00:20:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1204) [nevetés] él.

[00:20:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1206) Jó eddig ezt majd kiderül.

[00:20:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1209) Ú az tényleg nehezebb, mint gondoltam.

[00:20:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1212) Pedig én izmos lány vagyok.

[00:20:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1215) Megmutatom.

[00:20:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1216) Micsoda ez?

[00:20:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1217) Nem.

[00:20:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1217) [nevetés] Ja, hogy milyen iz de amúgy fáj akarom.

[00:20:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1221) [nevetés] Ádám mennyit lát, látja a chatetnél a az időt.

[00:20:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1226) Itt hogyha ha szponzor van, vagy bármi plusz jegyzet, hogy srácok le kell állnunk, vagy előbb kell végezni, akkor itt ez arrébb csúszik, és ide egy jegyzetet tudunk írni, illetve saját magukat látják.

[00:20:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1237) Illetve hogyha átváltanak, ugye adott, hogyha egy bejátszót néznek, akkor látja, hogy mit lát a néző.

[00:20:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1244) Meg itt ugye ez műsorvezetőnként elté, hogy van aki szereti látni a chatet, nem szereti látni a chatet, magát szereti látni és akkor ugye ezt gyakorlatilag itt mindent ki tudunk egyesével kapcsolni, hogy mi látszódjon, mi ne látszódjon.

[00:20:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1256) Ennek a három stúdiónak az összefogója a vezérlő Lalival itt vagyunk ketten.

[00:20:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1259) Ez az életterünk, úgyhogy kezeljétek bizalmasan.

[00:21:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1266) Mennyi nézzük?

[00:21:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1266) Ja, köszönöm, de kedves vagy.

[00:21:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1269) Na, mi van itt?

[00:21:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1269) Ő hát ez a rész az, ami gyakorlatilag a stúdiónak a az agya, ha lehet így mondani.

[00:21:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1275) Gyakorlatilag minden ide fut be, az összes kamera, hang, tehát gyakorlatilag tényleg minden, ami nem kézikamerás felvétel, de ebből szerintem sok minden egyébként ismerős maradt, [zihálás] mert ugye az Atempult az megvolt, megvan, mióta itt vagyunk.

[00:21:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1293) Egy kicsit bugos, kicsit szar a kijelzője.

[00:21:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1294) Meg egyébként egyre kevesebb dologra használjuk.

[00:21:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1297) Az az igazság, mert most már csak szerintem a meghang fut bele.

[00:21:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1302) Igen.

[00:21:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1302) Viszont most lesz egy [torokköszörülés] hát nekünk real time holnap holnap holnap egy társasos felvétel, amiből nem lesz videó meg semmi, csak stream lesz.

[00:21:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1314) Azt szerintem itt élőben elnyomogatom a több kamerásba, hogy ott láttátok, hogy van a top view meg minden szírszar.

[00:21:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1319) Hát igen, az élővágáshoz tud jó lenni, meg meg belefut a meghang.

[00:22:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1321) meg, én holnapig össze akarom rakni, hogy a gimbal leessen így ú ja élőben.

[00:22:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1326) Na mindegy.

[00:22:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1328) Itt a másik Yama pult, ami most a főpult.

[00:22:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1330) Gyakorlatilag ebbe fut be minden hang.

[00:22:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1333) De egyébként erről valószínűleg tei többet tud.

[00:22:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1336) Én annyit tudok erről, hogy megnyomod a gombokat, akkor így.

[00:22:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1344) Ú és ez menő.

[00:22:25](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1345) Messék.

[00:22:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1346) Én erről ezt tudom.

[00:22:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1347) Én tudok jobbat.

[00:22:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1347) Oda se kell mennem.

[00:22:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1349) Nézd, néz várj most az menj.

[00:22:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1351) Nem, azt kell nézni.

[00:22:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1351) Én csak így távolról a ládú [zihálás] vá.

[00:22:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1357) Úristen.

[00:22:39](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1359) Ja, úgyhogy itt mi is látunk egy multijutwt, ami a bejövőelk igazából itt szoftveresen látjuk az összes stúdióból a bejövő kamerákat, megképet bármit.

[00:22:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1368) Itt látni is, hogy mennyi minden van.

[00:22:52](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1372) Ezeket tudjuk rootolni.

[00:22:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1373) Nem tudom mennyire látszik.

[00:22:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1375) Nem is baj.

[00:22:55](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1375) És ő kezeli tulajdonképpen a benne.

[00:22:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1379) De gyakorlatilag az is megvan, mióta itt vagyunk.

[00:23:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1382) Igen.

[00:23:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1382) Ami itt új és nem volt tavaly biztosan még be sincs szerelve, mert annyit setupoltunk meg kicseteztünk vele.

[00:23:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1388) Egy ilyen black magic lyukasztó.

[00:23:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1392) Ez a világes green screenhez kell tulajdonképpen.

[00:23:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1395) Nem.

[00:23:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1397) Tehát amikor ugye ez egy lyukasztó, ez a nem, amikor green screen van, ugye zöld a háttér, de az, hogy azt a zöldet leválassza mondjuk a hajról, hogy szépen leválassza és ne látszódjon ez a cucc, nem szoftveresen válasszuk le utómunkába, hanem ő már real time össze gyakorlatilag ezzel lehet elérni azt, hogy gyakorlatilag élőben is mehetnek már green screennel a felvételek, meg hát sokkal jobb lesz a minősége, mintogyha utómunkában választanánk le.

[00:23:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1423) Ja, amúgy emlékszem is, van egy videóm, amikor az Ádám felvette a parókát, és akkor Igen, így, így azt teszteltük és élőben leválasztja, illetve külön tudjuk rögzíteni a ezeket a key meg mi a másik mindig elfele matte meg egy csomó ilyen fil csomó ilyen plusz dolgot, hogy utómunkába is tudjunk vele dolgozni.

[00:24:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1442) Hát ez meg olyan, hogy mi is abszolút most tanuljuk.

[00:24:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1446) Szerintem egy igen mostanáig egy ilyen adás volt használva volt és most lesz még kettő.

[00:24:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1451) Tehát az nekünk is abszolút új még.

[00:24:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1454) Igen, de most egyébként ami tavaly óta szerintem akkor még változott, hogy most ugye bejönnek a Yamaha pultba a hangok és innen bemennek.

[00:24:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1467) Téneg is így van, de az nem volt még tavaly így.

[00:24:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1468) Az biztos.

[00:24:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1470) és Hogyha nem volt itt a Yamault, akkor nem tudom, hogy itt volt-e, csak most rámondtam.

[00:24:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1473) Ó, mindegy.

[00:24:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1473) Nem, akkor mindegy, azért elmondjuk, hogy most bemennek a Fócus Ride-ba a Yamahaból, onnan bemegy a recording gépbe, igen, a piros.

[00:24:41](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1481) Igen, ebbe, innen a recording gépbe, és ugye Reaperben rögzítjük a hangot egészen pontosan.

[00:24:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1487) Mármint ezt így van, ahogy Lali mondta, de hogy a mínusz egyedik lépés az, hogy a falakból ide jönnek be.

[00:24:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1493) Igen, itt vannak a stúdiók, hogy jól van, Fókus podcast, és innen ki van kábelezve minden, ami ide megy, oda bemegy abba ebbe a púba.

[00:25:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1502) Itt ha írjátok, hogy Ádám Hulk meg a bejátszó Hag, akkor én itt tolok a bejátszó és tulajdonképpen ő egy hangkártyaként is működik.

[00:25:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1510) Tehát a stream streamben ezt halljátok, amikor onnan kijönnek és ide átjönnek, ő már csak a backup, tehát hogy legyen meg a streamen kívül külön sávonként rögzítve.

[00:25:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1521) reapert használunk, oda fölvesszük is.

[00:25:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1523) Hát igen, meg az OBS-ben ugye az a hátrány, hogy mastert tudunk rögzíteni, mert azzal is kísérletezgettünk, hogy még emlékszem, hogy a pluginok az OBS-hez, de egyszerűen olyan hitványak voltak, hogy nem tudtuk megoldani azt, hogy sávonként fusson be normálisan OBS-be a hang.

[00:25:39](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1539) Néha olyan vicces, amikor így felét nem értem [nevetés] beszélt.

[00:25:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1544) Na de, de nem baj.

[00:25:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1544) Na na de most Lali itt elkezd a nagy megfejtéseket.

[00:25:50](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1550) Ugyanis az egyik legnagyobb dolog a backup gépünkkel eddig OBS-be rögzítettünk mindent decklin kártyán keresztül, tehát hogy legyen backup négy kameráról.

[00:25:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1558) Itt látjátok viszont ez már nem OBS.

[00:26:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1560) És átadnám átadnám a szót Lali vezér.

[00:26:03](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1563) Az OBS-el egyébként az volt az alapvető baj, hogy ugye négy kamerához négy OBS kellett.

[00:26:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1571) Azt gyakorlatilag úgy lehetett megcsinálni, hogy hivatosan nem lehet négy OBS-t megnyitni és akkor mindig ilyen jobb klikkel megnyitottad, viszont a Windows továbbra is úgy érzékelte, hogy egy OBSként fut.

[00:26:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1582) Úgyhogy az a lényeg, hogy folyamatosan összebugolt, eldobált nem működött stabilan.

[00:26:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1586) És akkor jött az ötlet, hogy hát igazából a Cllud azt tud programozni, [nevetés] akkor próbáljunk meg csinálni egy programot.

[00:26:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1594) De egyébként ez nem tudom mennyire látszik.

[00:26:38](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1598) majd maximum veszek fel rull rendesen screen recordingot is, de hogy gyakorlatilag csinált egy olyan programot, hogy befutnak a kamerák, föl van minden programozva a stream deckre, és gyakorlatilag, hogyha így veszed oldalról az egészet, akkor most, hogyha mondjuk megnyomom, hogy fókuszcsoport, akkor minden átvált.

[00:26:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1619) Tehát tulajdonköpön előbb.

[00:26:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1619) Tehát tehát gyakorlatilag most ilyenkor várnék 10 másodpercet, mert összebugol, de most hogyha megnyomom, hogy jól van ez így, akkor itt a szobában minden visszavált.

[00:27:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1629) Ez a maj nem tűnik soknak, de amikor nagyon rövid idő van átállni két műsor között, akkor egyébként nagyon sokat számít, hogy a nynyomásra mindent átrúol, és nem kell ezzel baszakodni.

[00:27:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1642) Ö ja, ez monitorozza nekünk ez a program a gépet is, mennyi tárhely van, minden egyebet.

[00:27:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1646) És a másik, ami újítás, itt dolgozik a leli.

[00:27:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1653) Itt dolgozok én.

[00:27:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1655) Szerintem egyébként itt sok minden nem változott a vajút.

[00:27:36](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1656) Maximum az, hogy felfúrtuk a tévét.

[00:27:39](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1659) Meg a kötél.

[00:27:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1660) Ja, meg a kötél.

[00:27:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1660) Igen, kaptam egy kötelet Ádámtól.

[00:27:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1663) Ez ez fontos.

[00:27:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1663) Meg mindenki [nevetés] bízza a fantáziáriára, hogy miért kapta ezt?

[00:27:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1668) Úgyhogy igen, itt szerintem annyi változott.

[00:27:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1669) viszont készült egy másik program is a clóddal, mert hát akkor már bepörögtem, hogyha lehet ilyeneket csinálni, hogy gyakorlatilag ugye innen is vezérelhető minden, amit a stream decken mutattam, illetve ennek ami fontos része még, hogy a kamerák vezérelhetőek innen.

[00:28:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1689) Tehát gyakorlatilag itt lehet a Canonobikon ugye a fókuszt állítani, lehet minden egyebet, és egyébként erre is van dedikált meglévő program.

[00:28:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1696) Csak igazából mindegyiknek azt tapasztaltuk, hogy sokkal többet tudnak a programok, mint amire nekünk szükségünk van, és emiatt sokkal bonyolultabban érjük el azt a kevés funkciót, és kevésbé stabilan, mint ami nekünk konkrétan kell.

[00:28:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1713) És ezért lett az, hogy mindenből inkább ez a saját megoldás jött be.

[00:28:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1715) De itt például tudja azt a program, hogy beállítom, hogy mondjuk most egy mit tudom én, csapó van felvéve, beírom neki mondjuk, hogy a mit tudom én, dűne a címe.

[00:28:47](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1727) És akkor hogyha elindul a felvétel, most már engem, [nevetés] hogyha hogyha elindul a felvétel, akkor utána már gyakorlatilag ez rögtön fel is menti a szerverre.

[00:29:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1742) Tehát leállítjuk a felvételt, és nekünk nem kell már azzal baszakodni, hogy kihúzni az SSD-t, áthni ide mentegetni, hanem elmegyünk, hogy leállítás, és rögtön megcsinálja a szerveren a mappát, és menti föl.

[00:29:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1754) Úgyhogy ez is nagy könnyebbség így.

[00:29:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1756) Illetve ebbe még most egyéb dolgot is beletettünk ebbe a kis abba magunknak.

[00:29:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1761) Tehát mit tudom én, ilyen heti menű beosztástól kezdve ilyen minden szar, mert kicsit így akkor azt tudjuk mondani, hogy így összefoglalunk mindent egy helyre, és akkor mindent egy helyen megtalálunk.

[00:29:33](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1773) illetve hát nyilván vágásterén is nagyon sokat segít a Clód most már azt még amúgy amúgy azt azt tudod honnan van?

[00:29:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1784) Hát igen, New Yorkban Ádám hozta, úgyhogy remélem ez remélem előbb jön ki, mint a New Yorki vlog és akkor basztathatjátok Ádámot, [nevetés] hogy hol van a New Yorki vlog második része.

[00:29:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1796) Hogy nem tetszik a hangod?

[00:29:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1797) Nem tetszik.

[00:29:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1798) Nem jó.

[00:29:58](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1798) Most így, hogy végigvettük már az egészet.

[00:30:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1801) Mi nem tetszik?

[00:30:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1802) ilyen a hangod, mert ugye bent van az egész.

[00:30:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1804) Hát nem azért nem ennyire ilyen, de mondjuk ez ki hát most már most már mindegy, mert végeztük.

[00:30:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1809) Jó, majd megcsinálom utóm munkába.

[00:30:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1810) Jó vagy te amúgy mert te a szankhoz hol tartot?

[00:30:13](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1813) Ja, de egyébként a az AI-ról valószínűleg egyszer majd úgy is jövőre azt beszélt, úgy fogunk csinálni egy vágós tanulságokat, úgyhogy abban most nagyon nem megy vele, de de hát nagyon sokat használjuk így utómunkában olyan téren, hogy hát kvázi ilyen asszisztensi feladatokat lát el, tehát hogy nem generatív tartalmakhoz használjuk, hanem arra, hogy mondjuk mit tudom én, letölti az anyagot, összeszinkronizálja, leválogatja, bírólokat keres a netről, nekünk már akkor csak le kell válogatni, hogy mondjuk és például egy gyakorlati példával talán ezt úgy tudom legjobban érzékeltetni, hog mondjuk van egy négy órás videó és abban van egy 15 másodperc egy világjegyhez, ami jól bírolnak, ezt ő megtalálja nagyon hamar, kiszedi azt a 15 másodpercet, és nekünk már csak ezeket kell végignézni.

[00:30:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1859) cserébe ez rengeteg idő lenne mindig ilyen két-három órás videóban kikeresgélni a hasznos anyagot, de erről majd úgy is lesz szerintem egy egy komplex kókusz plusz, ami most eszembe jutott, hogy mi nem volt itt tavaly még.

[00:31:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1872) Ezek a pici hangfalak annak nem tudom hol a dobozom.

[00:31:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1879) Igen, azt néztem ezt a tiét.

[00:31:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1879) Ez a inak a mikrója, azt hiszem ezek ilyen nagyon picike, és emiatt nekem nagyon jó, mert elférnek, viszont cserébe meglepően jól szólnak.

[00:31:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1888) Úgyhogy így tök jól lehet használni.

[00:31:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1890) Tudo pont most jött ki az MK2 belőle, tehát egy fejlett verzió.

[00:31:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1894) Itt pont lecsúsztunk róla, mert nekem azok otthon vannak, de az a nagy tesója, ami a doboza ott van.

[00:31:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1902) De de mond meglepően jó kis cuccok.

[00:31:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1902) És valószínűleg az MK2 még jobb, de azt nem hallottam még.

[00:31:48](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1908) Ja, és tudom, mi lett még bugyitás?

[00:31:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1909) Amúgy eszembe jutott.

[00:31:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1909) Eszembe jutott.

[00:31:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1911) Lett egy polcunk.

[00:31:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1911) Igen, tetek fiókjaink, mert egyébként minket itt úgy tartottak, hogy egy saját fiókunk nem volt, és minden itt az asztalunk hevert.

[00:32:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1920) Úgyhogy igen.

[00:32:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1920) De egyébként ez is izéből lett, amikor elvett Ja, igen.

[00:32:05](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1925) Ez ez egy nagyon súlyos sérelmem.

[00:32:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1928) Ajjaj.

[00:32:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1929) Elvették a hálószobámat.

[00:32:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1931) M hát kiköltöztettek, mert neki kell ilyen [nevetés] iroda Ádámnak vagy Borkának, úgyhogy igen.

[00:32:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1937) Kiköltöztettek a hálószobámból.

[00:32:18](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1938) egyébként elmondanám, hogy Lali Lali az hálószobaként hivatkozik rá.

[00:32:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1943) Mi azért így többen sírószobaként szerett mire volt szükség?

[00:32:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1949) [nevetés] Fannak az SSD, csak most be van fogva minden.

[00:32:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1952) Figyelj, nagyon jó.

[00:32:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1952) Ide fölrak, látni, hogy mi hiányzik egyébként.

[00:32:34](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1954) Igen, amúgy ez tén amúgy ez ez jó dolog.

[00:32:36](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1956) Ezek a ht ilyen henger van így kitaláltátok, hogy így fel Ja, láttam valahol.

[00:32:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1962) Aztam megmutatom.

[00:32:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1964) Ez rohadt jó dolog.

[00:32:44](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1964) Ez ilyen öntaós tépőzár.

[00:32:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1971) Ja ja.

[00:32:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1971) Ez ez és ez menő.

[00:32:52](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1972) Ez nagyon sok mindenre jó.

[00:32:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1974) drága is.

[00:32:54](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1974) Hát drága any kamerákra, mikrofonokat azzal tesszük föl a vevőket.

[00:32:59](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1979) Hát nagyon sok mindenre jó.

[00:33:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1984) Úgyhogy ennyi.

[00:33:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1984) Nem tudom mit van-e még.

[00:33:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1986) Itt megy a hangunk.

[00:33:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1987) Hát igen, csak most ez egy ilyen nem az, hogy szar, hanem frus, hát szar is, de hogy [nevetés] frusztrál, ugye, hogy amikor bármilyen felvétel van, én ezt benne van a fülemben és live-ba kontrollá.

[00:33:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=1997) Tudom, amikor a Tomy videóját csináltuk, akkor iszkoltál, hogy jó lenne?

[00:33:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2001) Igen.

[00:33:21](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2001) És és nagyon rossz úgy forgatni, hogy tudom, hogy nem hallja senki, ha elveszti a jelet, ha túlvezérrel, tehát és ilyenkor meg is történik.

[00:33:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2007) Na igen, azt akartam kérdezni, hogy mennyire gyakori, hogy most tudom, hogy általában amúgy figyelni szoktad, de hogy az, hogy valami gebasz van így a hanggal, az amúgy jelvesztő szokott lenni kint néha.

[00:33:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2022) Például a Kubinál is volt hangutómunkáztam és hallottam, hogy egy jó most a érted az egész mit tudom 5-6 óra nettó forgatott anyagból pár másodperc így bedarál.

[00:33:52](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2032) Kint voltunk a Dunaparton és valami bezavart.

[00:33:53](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2033) Olyankor gyorsan csatornát kell váltanom, hogy ne legyen zavar.

[00:34:00](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2040) Múltkor volt, hogy egy fél perc nem lett fölvéve, ilyenek megtörténnek.

[00:34:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2047) De egyébként ahhoz képest, hogy mennyit forgatunk, nagyon hál istennek kevés a dolog.

[00:34:09](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2049) Meg meg olyan van, hogy igen, amikor így Ádám megy és ilyen elkezd zielni, akkor nyilván túlvezérelt a dolog.

[00:34:17](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2057) De szerencsére egyébként 32 bitbe rögzít ez a kis cucc, ami annyit jelent, a fotósoknak úgy tudnám mondani, hogy ha mint amikor róba fotózol, hogyha kiég a kép, vissza tudod húzni.

[00:34:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2068) Itt ha túlvezérled, nem egy recsegés lesz, hanem vissza tudod annyira húzni, hogy nem levágja a jelet, hanem ha visszahúzod a gényt, akkor visszajönnek az visszajön az információt tartalom is.

[00:34:41](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2081) úgyhogy itt kevésbé baj, csak több a meló vele.

[00:34:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2083) Tehát most is, hogyha jól beszinteztem volna, hogy ki, mert na ez is, mi is ilyenek vagyunk, meg mindenki ugye bedögtem a fülembe, mondom, beszéljél, beszéljél alé, beszélek én jó lesz így a hangszín.

[00:34:52](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2092) És hogy belelendül az ember, vagy mondja, vagy így hétköznapjén elkezd beszélni, kiderül, hogy nem úgy ül, nem úgy mondja, és most is látom, hogy többször túlvezérel volt, de majd vissza lesz húzogatva egy picit.

[00:35:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2106) Ilyenkor.

[00:35:06](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2106) Ennyi.

[00:35:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2107) Maj oldjuk.

[00:35:07](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2107) De amúgy hát igen, mi volt az ézlogenje?

[00:35:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2110) Az ez az a mottónunk egyébként, hogy sokkal könnyebb nekünk.

[00:35:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2114) Nekünk nem amúgy.

[00:35:15](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2115) Amúgy nyilván nem, de nekünk sokkal könnyebb általában utómunkában helyrehozni a szart, mert egyszerűen annyival nagyobb rutinunk lett már abban, hogy hogy kármentsünk utólag, hogy egyszerűen sokkal profibbak vagyunk abban, mintogy a felvétel már önmagában jó legyen.

[00:35:30](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2130) Sajnos de ez nem jó.

[00:35:31](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2131) Mármint az lenne a jó, hogyha jó a nyersanyag és a utómunka az már csak porcukor.

[00:35:35](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2135) Mi meg a szarból csáltalában a legtöbbször utómunkában kárt mentünk.

[00:35:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2140) Viszont ebbe szerintem egész ügyesek vagyunk.

[00:35:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2142) Hát igen.

[00:35:43](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2143) Amúgy mi az az eszköz, amivel a legtöbb probléma van?

[00:35:46](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2146) Tehát az OBS volt az nem eszköz, hanem szoftver szinten eszköz.

[00:35:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2149) Az meg a mai napig a stream így hardveres szinten, tehát ilyen megfogható cucc.

[00:35:51](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2151) Hál istennek én most azért nem tudok olyat, hogy hú ez mindig rossz.

[00:35:56](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2156) Ühüm.

[00:35:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2157) A de azt nem is használjuk azóta.

[00:35:57](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2157) Vagy hát amire mi használtuk, arra nem volt megfelelő.

[00:36:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2162) Van egy Sony alfánk, most nem tudom a izét, de 10 bit sbaedett túlmelegedett mindig, és akkor azt kiraktuk.

[00:36:10](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2170) De az az az nekünk a preferencia nem felelt meg, azért használunk FX 3-akat, de a hétköznapi izékbe hál istennek nincs ilyen meg hát ezért nincs ilyen, mert hogyha valami szar nem használja és utána helyettesít.

[00:36:22](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2182) Ilyen meglepő dolgok voltak, amikor az SSD például egyik pillanatra a másikra a Samsung SSD lehalt.

[00:36:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2187) 4 TA emlékszem.

[00:36:27](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2187) Amikor mesél és és egyébként nyilván egyébként azt hittük laikusként, hogy hát azért a Samsung T7-ek azok jó SSD-k, de de az Shieldes voltam.

[00:36:38](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2198) Ja, nem az a sima.

[00:36:38](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2198) A sima T7 volt.

[00:36:40](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2200) És kiderült, hogy hát ez típus hibája ennek az SSD-nek, úgyhogy annak annyira nem örültünk nyilván, de egyébként azóta már például külső SSD-nél is lett olyan fejlesztés, hát ezt nem fogunk tudni most kivenni, mert be van dugva, megy róla, de ugye lett egy ilyen ház, és ebbe ugye van egy rendes M2-es belső SSD.

[00:37:01](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2221) Ühüm.

[00:37:02](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2222) És ez Ühüm, mint a tudom.

[00:37:04](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2224) És ez ugye stabilabban [zihálás] működik jelentősen, meg gyorsabb is, mint ugye a sima T7-ek.

[00:37:11](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2231) szeretnék neked eltadni valamit.

[00:37:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2232) Jaj, most eléggé felfoglalt a kezem, de mutasd.

[00:37:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2239) Elfoglalt a keze felc [nevetés] kézzel.

[00:37:23](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2243) Köszi ir nem fog nem fog rá.

[00:37:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2246) Hogy kell, hogy fókuszba legyen?

[00:37:29](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2249) Hát na most zoomolj rá akkor Lali a optikával.

[00:37:32](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2252) Azt megfogod.

[00:37:37](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2257) Je az operatőrséget.

[00:37:38](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2258) egyébként itt is átalakult egy csomó minden.

[00:37:42](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2262) Vannak ám képeink, nem tudom, ez most technikai stúdió túre amúgy.

[00:37:46](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2266) De egyébként ott is átalakult egy csomó, mivel mennünk kell azért az mekk itt kinőttük, csak azt gyorsan elvonoltuk, mert kin rohadt sokan lettünk az utóbbi időben, vagy legalábbis így a mi léptékünkben nagyon sokan ide ugye bekerült egy csomó plusz asztal meg ugye innen és igazából már ezt is megint ugyanúgy kinőjük lassan, sőt már igazából ki van nőve, de még elvagyunk itt.

[00:38:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2288) Ez a operatív szoba.

[00:38:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2288) Igen.

[00:38:08](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2288) Operatí.

[00:38:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2292) Operatí.

[00:38:12](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2292) [nevetés] [zihálás] Leesett a V betű.

[00:38:14](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2294) Ez a mai stáb, gyerekek.

[00:38:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2296) Gyertek már ide.

[00:38:16](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2296) [nevetés] Hát azt nem mondtad.

[00:38:18](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2298) Azt mondta, hogy te az a tükörben.

[00:38:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2299) Nem azt mond.

[00:38:19](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2299) Én amúgy én nem vagyok a tükördőlünk.

[00:38:24](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2304) De benne vagy Ja és a legnagyobb fejlesztés.

[00:38:26](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2306) Ez pedig az, hogy lett még egy stúdiónk itt egy emelettel lejjebb.

[00:38:28](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2308) [zene] [zene] [zene] He.

[00:38:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2329) He.

[00:38:49](https://www.youtube.com/watch?v=9qxHXxNR9Ls&t=2329) เฮ

</details>
