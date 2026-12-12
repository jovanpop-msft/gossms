# Research: Object Explorer childovi iz Details rezultata

Status: research i objedinjeni implementacioni plan; bez produkcionih izmena.
Aktuelna source provera: main `28fa9d64`; detalji primenljivosti su u 14.
Produkcioni kod nije promenjen u okviru ovog dokumenta.
Korisnik je odobrio retention kompletnog raw listinga iz validnog Details
rezultata, ukljucujuci kasniji expand i cache hit. Definitivni ugovori su u 13.
Strogi review ispod razradjuje obavezni full-tree-loader fallback i testove;
test matrica je specifikacija buduce implementacije, ne vec dodat test kod.

## 1. Cilj i direktan odgovor

### Autoritativni minimalni implementacioni plan

Promena ostaje app-only. Izabran je typed sidecar u postojecem Details
cache/result-u, direct scoped lookup i mali coordinator samo za aktivni posao.
Ne dodavati completed ready index, manualni cache refcount, novi SDK API,
name-only SQL, prefetch, privremene node-ove ili enrichment framework.

**Podaci i stanje.** `detailResult` dobija immutable child-ready sidecar:
label/data records, captured query/filter/connection scope, source-generation
stamp i rich projection podatke samo gde su potrebni. Stamp je zaseban UI-owned
identitet source-a sa retired stanjem, bez SDK ctx ili per-scope epoch mape.
Trenutni prikaz ima
zaseban raw rezultat nezavisan od run.pending i rich cacheability. Completed
podaci zive kroz postojece cache/current reference i GC. Samo pending producer
ima waiter accounting; tree load registration ostaje aktivan kroz fallback
da App shutdown/disconnect mogu da ga otkazu. Isti coordinator ima samo privremeni
tree-reload queue za postojecu batch operaciju, ne paralelni completed cache.

**Jedan put.** loadChildren izdaje originalni BeginTimeout i snapshot, zatim
na UI trazi matching current raw, main cache ili canonical embedded cache.
Lookup poredi puni captured scope i criteria sadrzaj, ne pointer. Cache hit
ipak ide kroz worker materijalizaciju, restoreFilters/filterChildren i
postojeci Done/SetChildren; ne instalira velike liste sinhrono na UI.
Ako nema validnog raw, join odgovarajuci producer ili pokrenuti verified
primary. Ako adapter ne postoji ili primary ne uspe, jedan originalni
fetchChildren fallback na istom zivom ctx/tokenu, pre Done.

**Granice.** Svi realni childLoaders entry-ji prolaze kroz isti gateway.
Staticni host moze imati legacy-direct route bez listing SQL-a. Loaded virtualni
SchemaGroup/SchemaPermissions su derived redisplay, bez source read-a; leaf
ServerRole* tabovi nisu child liste. Ne suzavati coverage na Tables/Logins.
Svaki primary adapter mora imati full label/data/shape parity fixture; sve
neproverene kolekcije ostaju na originalnom loaderu.

| Korak | Minimalne promene | Uslov za ukljucivanje |
| --- | --- | --- |
| 1. Ugovor i legacy-only skeleton | Sidecar/scope/record helper, provider gate, loadChildren route; sve jos koristi legacy. | Wiring/classification, scope i mapper parity testovi; nema novih SDK poziva. |
| 2. Prvi enabled provider, atomicki | Tables listing pre counts; pending join i odvojen SDK ctx; currentRaw/cache lookup; Refresh/stale drill/batched writes; projection raw-only slot/pending handoff; Close i fallback registration. | Cold i sequential P=1/F=0/L=1; cache hit +0; sve cancellation/invalidation/fallback negative kontrole prolaze. |
| 3. Verified provider-i u malim grupama | Modules/UsedBy, full View shape, existing Columns bridge, Logins/security i ostali stvarno provereni mapperi. | Fixture za svaki adapter, originalni labels/flags/filteri i rich Details; nepodrzani tip ne gubi fallback. |

Korak 2 ne deli lifecycle/projection/Reload popravke u kasniju fazu: prva
aktivna cache reuse grana mora vec imati invalidaciju pre acquire-a. Listing
ne ceka aggregates; njihov neuspeh ne uklanja matching currentRaw.
Projection-only toggle zadrzava raw-only cache slot ili prenosi pending lease,
ne ponavlja listing samo radi novog prikaza.
ReloadFolders i dalje vraca bool odmah; tree acquire se dedup-uje i izvrsava
posle svih drop-ova na kraju postojece batch operacije, pre Details refetch-a.

**Manifest po postojecim simbolima.** Najvise jedan novi produkcioni helper
ako je potreban; `ARCHITECTURE.md` dobija njegov package-map row. U App/
ObjectExplorer dodati samo potrebnu aktivnu koordinaciju. Menjati
`loadChildren`, `detailResult`/ShowNodeDetails/cacheIfCurrent, konkretne listing
mapper-e i postPartial publication; `Reload`/batchInvalidations/drillInto/
toggleGroupBySchema i postojece write/Properties callback-e samo na granici
source invalidacije. Ne prepisivati celu dispatch arhitekturu niti sve DTO-je.
Koristiti postojece test fajlove.

**Obavezni testovi.** Cold, sequential, cache hit, same-name schemas, content
filter mismatch, embedded twin lookup, raw-before-counts i aggregate failure;
source cancel uz tree waiter, real producer deadline nasuprot tree deadline;
ready-success cleanup cancel, stale drill/Refresh/mutation, projection tokom
pending read-a, App shutdown tokom fallback-a, late primary i single completion.
Brojati P=started producers, F=legacy fetchChildren calls i listing SDK L
odvojeno. Join ne povecava P. Originalni spori-tree repro ostaje eksplicitni
legacy-fallback test, uz zaseban primary-reuse test.

Nema tvrdnje da review-ovi dokazuju odsustvo svakog buga. Prethodnih pet prolaza
je u 16; dodatnih pet, potvrdene ispravke i povucene tvrdnje su u 17.
Implementacija i novi testovi jos nisu napisani.

Cilj je da tree prikaze childove kada Details vec ima njihova imena, bez cekanja
na drugo nezavisno listanje istih objekata. Razmatramo i names-first pristup:
prvo prikaz childova, zatim eventualni bulk upit za dopunu njihovih podataka.

**Za samo iscrtavanje labele nisu potrebni `CreateDate` ni `IsMemoryOptimized`.**
Prethodno obrazlozenje da su oni potrebni za prikaz bilo je preiroko: potrebni
su postojecim filterima, ne crtanju teksta. Metadata ne mora automatski biti
uslov da nefiltrirana lista imena postane vidljiva.

Predlog da se iskoriste vec dostupna imena je izvodljiv. Usvojeni pocetni smer
deli kompletne typed podatke iz postojeceg rezultata, ne samo prikazani tekst.
Name-only SQL i privremeni node-ovi ostaju razmatrane alternative, ne default.

## 2. Sta trenutno znamo

Selekcija node-a pokrece Details pre nego sto expander pokrene tree loader.
Za Tables postoje dva nezavisna puta:

- Tree: `DatabaseByName`, table-family provera gde je podrzana, `Tables`,
  mapiranje i filtriranje childova, pa UI instalacija.
- Details: `DatabaseByName`, `Tables`, table-family provera gde je podrzana,
  prikaz imena, pa zasebna dopuna row counts i sizes.

Oba puta vec citaju pune Table objekte. SDK listing ukljucuje schema, name,
creation/modify date i table flags. U trenutku kada Details prikazuje imena,
`CreateDate` i `IsMemoryOptimized` su vec stigli sa istim rezultatom.
Details ih trenutno ne kopira u svoje `objs []nodeData`; tree mapper ih kopira.
Za Tables zato drugi upit samo za ove podatke nije neophodan.

Postojeci cold-click test reprodukuje odmah vidljiv Details i tree Loading
kada se samo tree SQL citanje vestacki odlozi tri sekunde. Potvrdjuje dva
nezavisna listanja, ali ne dokazuje uzrok stvarnog Fabric kasnjenja.

## 3. Zasto node cuva vise od prikazanog imena

Tree node nije samo tekst na ekranu: koristi se i za filtriranje, expand,
grouping, Properties, scripting i druge akcije.

| Podatak | Za crtanje imena | Zasto ga node cuva |
| --- | --- | --- |
| Labela | Da | Tekst koji korisnik vidi. |
| Tip node-a | Za izgled i expander | Odredjuje loader, ikonu i dostupne akcije. |
| Schema i odvojeni Name | Za postojecu schema-qualified labelu | Identitet objekta, Schema/Name filteri, grouping i akcije. |
| DBName i konekcija | Ne | Odredjuju gde se objekat cita ili menja. |
| CreateDate | Ne | Creation Date filter. |
| IsMemoryOptimized | Ne | Is Memory Optimized filter. |
| IsSystem | Ne za tekst imena | Sprecava pogresno nudjenje Rename/Delete za sistemske objekte. |

`filterProps` nudi Creation Date za Tables, Views i druge podrzane foldere.
`matchCriterion` koristi `nodeData.CreateDate`; `matchDate` odbija nulti datum.
Ako samo napravimo childove sa imenima i pustimo ih kroz postojeci date filter,
svi takvi objekti mogu nestati iz liste. Nepoznat memory-optimized status
takodje nije isto sto i poznata vrednost `false`.

To je ogranicenje trenutnog filter puta, ne dokaz da datum mora prethoditi
prikazu nefiltriranih imena. Names-first pristup zahteva eksplicitno ponasanje
za aktivne filtere koji zavise od jos nepoznatih podataka.

Ako Details rezultat vec pripada istom filter snapshotu i vec je prosao njegovu
proveru, mozemo deliti i odluku o filtriranju, ne samo imena. Tada nije potrebno
odmah ponovo proveravati date filter nad nepotpunim childovima. Moramo dokazati
da su konekcija, baza, folder, filter i generacija isti; to nije razlog da se
postojeci tree filter globalno ukloni.

Schema je drugaciji slucaj od datuma. Za samu proizvoljnu labelu nije obavezna,
ali jeste deo identiteta SQL objekta. Dve schema mogu imati tabelu `Orders`;
schema i name mogu sadrzati tacke. Ne treba parsirati `dbo.Orders` iz grida
da bismo rekonstruisali identitet. Details vec ima odvojene Schema/Name.

## 4. Opcije za iteraciju

### A. Imena iz Details, pa naknadna dopuna

Odmah napraviti childove iz dostupnih labela i minimalnog identiteta.
Ako metadata zaista nedostaje, naknadno je dopuniti jednim bulk citanjem,
ne upitom po objektu.

Ako imamo zaista samo tekst Name bez schema/identiteta, moguc je privremeni
display-only node. Expand i objektne akcije tada cekaju razresenje identiteta.
Bulk dopuna mora imati pouzdan kljuc, na primer object ID ili odvojene
Schema/Name; samo bare Name nije jednoznacan kada postoje istoimeni objekti.

Ovo je neposredno moguce za nefiltrirane object-list foldere i vec proverene
identicne filter snapshote. Treba resiti:

- Preneti vec dostupni identitet iz Details-a; kada nedostaje, zadrzati
  display-only status dok se ne dopuni.
- Nepoznatu metadata ne predstavljati kao nulti datum ili pouzdano `false`.
- Odrediti da li metadata-zavisni filter ceka dopunu ili ima privremeni prikaz.
- Do dopune ne nuditi akcije koje zavise od nepoznatih flags.
- Dopuniti postojece node-ove na UI gorutini, uz iste pointere/ID-jeve,
  selection i expand stanje; ne zameniti ih novim childovima.
- Zakasnelom rezultatu ne dozvoliti da dopuni penzionisan ili refreshed node.

Slabost za trenutni Tables put: dodali bismo jos jedan upit za podatke koji
su vec stigli u Details. Bolje je prvo proveriti da li ih samo gubimo pri
mapiranju.

### B. Jedan postojeci rezultat za Details i tree

Podeliti originalnu listu objekata, ne tekst nacrtanog grida. Iz jednog
rezultata napraviti Details redove i tree childove. Za Tables vec dostupnu
metadata preneti zajedno sa imenima, bez posebnog enrichment upita.
Counts/sizes nastavljaju nezavisno i ne blokiraju tree.

Ovo uklanja duplirano listanje i ne uvodi nepotpune Tables node-ove.
Koordinacija mora raditi i kada Details rezultat jos nije stigao, ili Details
nije aktivan: expand deli postojeci zahtev, odnosno pokrece jedini potreban
zahtev kada ga nema.

**Usvojeni pocetni smer za kompletan kompatibilan rezultat.** Ne zahteva novi
name-only SDK API, ali zahteva zajednicko vlasnistvo nad zahtevom i rezultatima.

### C. Novi name-only SQL, pa bulk metadata

Prvo citati minimalni identitet, zatim punu metadata. Ovo ima smisla samo ako
merenje pokaze da minimalni SQL stvarno zavrsava znatno ranije.
Manje SELECT kolona samo po sebi ne uklanja login, pool ili SQL lock cekanje.
Ova opcija menja i SDK ugovor i uvodi rizike nepotpunih node-ova iz opcije A.
Nije prvi izbor bez merenja.

## 5. Koliko moze biti genericki

Zajednicko objavljivanje liste moze biti genericki mehanizam za kompatibilne
object-list foldere. Pretvaranje rezultata u childove i dalje mora poznavati
njihov tip i metadata. Sam naziv kolone Name nije dovoljan ugovor.

Ne moze se slepo primeniti na svaki Details prikaz: properties, agregati i
druge liste nisu nuzno direktni childovi izabranog node-a. Treba sacuvati
table-family podfoldere i Group by Schema projekciju; chartovi i Details
counts nisu tree objekti.

Sortiranje grida ne treba da odredjuje tree redosled. Koristiti originalni
listing, ne trenutno sortirane ili formatirane celije.

Zajednicki zahtev ne sme biti otkazan samo zato sto korisnik promeni Details
selekciju dok tree jos ceka rezultat. Refresh, promena filtera i disconnect
moraju invalidirati odgovarajucu generaciju rezultata.

Freshness razlika je eksplicitno prihvacena: danas Details moze koristiti
cache, dok prvi tree expand cita sveze podatke. Novi put koristi kompletan raw
listing iz validnog Details rezultata, ne samo in-flight read. Validnost se
proverava prema source scope-u/generaciji i konekciji, ne proizvoljnom TTL-u.
Spoljne katalog promene bez lokalne invalidacije vide se posle Refresh-a.

## 6. Review predloga: metadata u istom Details rezultatu

Ovo je pocetni metadata predlog, ne poseban implementacioni plan. Nalazi o
vec dostupnim SDK poljima ostaju; SDK prosirenje i enrichment iz pravila 4/5/7
su razmatrane alternative. Izabrani app-only plan iz 1/13/16 ih ne uvodi:
nepotpun/neproveren source koristi originalni fetchChildren fallback.

**Preporuka: usvojiti smer predloga, ali podatke cuvati u tipiziranom result
payload-u, ne u skrivenim string kolonama grida.** Name, Schema, CreateDate i
potrebne flags preuzeti iz vec procitanog objekta; gde ih prvi listing zaista
ne cita, prosiriti taj isti upit ako ih katalog podrzava i trosak je razuman.
Follow-up ostaje izuzetak za dokazano nedostajuce potrebne podatke.

### Nalazi iz pregledanih loadera

| Put | Sta je vec dostupno | Sta treba promeniti u buducoj implementaciji |
| --- | --- | --- |
| Tables | SDK Table vec ima Schema, CreateDate i IsMemoryOptimized. | Dopuniti Details object mapper koji izostavlja datum i memory flag; bez novog SQL-a. |
| Views / Procedures | Created se cak prikazuje u redovima; izvorni objekat ima datum. | Preneti CreateDate i u tipizirane row objekte; sada ga mapper gubi. |
| Functions | Object mapper vec cuva CreateDate, Schema, FuncType i IsSystem. | Deliti postojeci rezultat i sacuvati taj ugovor. |
| Logins | SDK rezultat ima CreateDate, IsDisabled i system status. | Postojeci Details mapper cuva samo Type/Name; dopuniti metadata, ukljucujuci LoginDisabled za dimming i IsSystem za akcije. |
| Users | Created je vec prikazan; Name, IsSystem i konekcija su u row objektima. | Nema potrebe za datumom u trenutnom Name-only tree filteru; datum se moze sacuvati bez novog upita. |
| Genericki fallback | fetchChildObjectsDetail vec poziva tree loader i prenosi c.data. | Deliti vec gotovu listu, ne ponovo pozivati isti loader pri expand-u. |
| Group by Schema | Loader ima raw objekte pre nego sto ih pretvori u schema counts. | Sacuvati raw flat listing odvojeno od agregiranih prikazanih redova. |

Ovaj uzorak pokazuje da je za glavne pregledane foldere problem pre svega
gubitak metadata pri mapiranju i nezavisno pokretanje drugog citanja, ne manjak
SQL kolona. Nije dokaz da su svi ostali NodeType loaderi vec kompletni.
Za navedene primere nije identifikovana potreba za follow-up metadata upitom.

### Pravila preporucene implementacije

1. Sacuvati kompletni tree-relevantni `nodeData` iz istog SDK rezultata.
   Koristiti zajednicko mapiranje gde je prakticno, da se Details i tree ne
   razidju u CreateDate, IsSystem, disabled statusu i drugim potrebnim flags.
   Name/Schema uzeti iz objekta, ne parsirati prikazanu Name celiju.
2. Ne menjati vidljive Details kolone, njihove indekse, sortiranje ili format
   samo zato sto tree treba datum. `nodeData.CreateDate` vec postoji i moze
   nositi podatak koji grid ne prikazuje.
3. Objaviti child-ready flat listing kada su kompletni identitet, potrebna
   metadata i shape, pre counts/sizes. Details moze ranije prikazati imena,
   ali partial rows nisu tree-ready sertifikat. In-flight zahtev se deli od
   prve selekcije/expand-a, ne tek posle popunjavanja cache-a.
4. Kada postojece SDK citanje nema potrebno polje, prvo proveriti mogucnost
   dodavanja podrzane kolone u isti listing i njegov DTO. Ne dodavati skup
   join, per-object query ili univerzalni CreateDate svakoj vrsti objekta.
   Za pregledane Tables/Views/Procedures to nije potrebno: polje vec stize.
5. Follow-up pokrenuti samo kada loader potvrdjuje da nedostaje polje koje
   stvarno treba tom node-u/filteru/akciji i postoji citanje koje ga moze
   dopuniti. Najvise jedan bulk zahtev po odgovarajucoj generaciji, bez
   ponovnog punog listanja samo zato sto je korisnik expandovao folder.
6. Razlikovati polje koje nije procitano od poznatog `false`, SQL NULL ili
   podatka koji katalog uopste nema. Nulta vrednost sama nije razlog za
   follow-up. `sys.types` nema creation date; schema i drugi schemaless
   objekti nemaju isti Schema ugovor kao tabela. Ne izmisljati vrednosti i
   ne ponavljati upit koji ih ne moze vratiti.
7. Nedostajucu metadata dopunjavati na UI gorutini u postojecim node-ovima,
   uz proveru generacije i stabilnog identiteta. Nepoznat IsSystem ili drugi
   sigurnosno znacajan flag ne sme privremeno omoguciti opasnu akciju.
8. Cache freshness odvojiti od metadata completeness. Promena filtera ili
   potreba za svezim listingom moze opravdati novo citanje i kada su sva
   polja dostupna; to nije metadata follow-up.

Prvi implementacioni korak treba da bude genericki ugovor i deljenje listing
zahteva za sve expandabilne tipove. Tables/Views/Logins su primeri za proveru
metadata mapiranja, ne ogranicenje obuhvata. Zadrzati postojece Details prikaze.
Ne uvoditi veliki genericki enrichment framework dok ne postoji konkretan
loader kojem stvarno nedostaje potrebna metadata.

## 7. Genericki mehanizam za svaki expandabilni tip

Dodatni zahtev: pri expand-u bilo kog podrzanog tipa koristiti jedan zajednicki
Details/child-list rezultat za childove trenutno selektovanog node-a.
Ne implementirati poseban reuse samo za Tables i Logins.

**Genericki mora biti mehanizam ucitavanja, objavljivanja i reuse-a; ne
pretpostavka da svaka vidljiva Details tabela sadrzi direktne childove.**
`fetchNodeDetails` vec ima purpose-built `detailLoaders` i genericki
`fetchChildObjectsDetail` fallback. Fallback koristi isti `childLoaders`
registry kao tree, a object Details host vec odvaja summary od svojih foldera.
To je postojeca osnova za zajednicki ugovor.
Na novom main-u purpose-built host folderi mogu biti samo podskup tree
childova. Prisustvo `objs` nije dokaz child-ready completeness-a.

### Jedna ulazna tacka i jedan listing payload

Selekcija i expand treba da traze isti listing za isti node/filter/generaciju:

```text
selekcija ili expand
  -> zajednicki listing zahtev
  -> canonical flat child records: labela + tipizirana metadata
     -> Details projekcija
     -> tree childovi
```

Payload nosi kompletne child records, njihovu labelu, metadata i informaciju
kojem snapshotu pripadaju. Ne zavisi od aktivnog grida, vidljivih kolona ili
sortiranja. UI dodeljuje tree ID/Parent i prikazuje iste zapise kroz postojeci
SetChildren put. Grouping i druga projekcija ne menjaju izvornu listu.

Postojeci purpose-built folder loaderi treba da sacuvaju pune records dok
prave svoje bogate Details redove; fallback vec ima childove i njihovu data.
Za razlicite SDK kolekcije ostaje mapiranje po tipu kroz postojece registry-je.
Ne zahtevamo univerzalni parser string celija niti veliki novi SDK interfejs.

### Ponasanje po vrsti node-a

| Slucaj | Genericki put |
| --- | --- |
| Details prikazuje direktnu object listu | Objaviti child records iz istog rezultata odmah; bez drugog listanja. |
| Details prikazuje properties/summary | Zadrzati taj prikaz; zajednicki payload odvojeno nosi child listu. Property redovi nisu childovi. |
| Details prikazuje schema counts/agregate | Koristiti raw records pre agregacije, ne rekonstruisati objekte iz counts. |
| Tip nema namenski Details list loader | Koristiti postojeci childLoaders fallback jednom i prikazati njegove Name redove. |
| Childovi su staticni folderi | Napraviti zajednicke records bez nepotrebnog SQL-a. |
| Schema grupa vec ima izvedene childove | Redisplay postojece grupe; bez novog SQL-a ili ponovnog listanja parent foldera. |
| Potrebna metadata nedostaje | Originalni fetchChildren fallback; metadata enrichment iz 6 nije deo izabranog plana. |
| View Details host pokazuje Columns/UsedBy podskup | Sacuvati taj UX; child-ready adapter daje pun loadViewChildren shape, ili originalni fallback. |
| Procedure/Function module host | UsedBy folder je kompatibilan sa loadModuleChildren; proveriti ceo shape i parent scope, ne summary. |
| ServerRole i ServerRole* tab leaf tipovi | Nisu expandable; properties/tab rows nisu gateway childovi niti listing P. |
| ServerRoles kolekcijski folder | Purpose-built Details i tree listaju ServerRoles; deliti kompletan typed rezultat tog foldera. |
| UsedBy folder | Postojeci loadUsedByChildren je zajednicki primitive; sacuvati DependencyType i visibility note pre Details-only date backfill-a. |

Jedan listing zahtev nije obecanje jednog SQL statement-a za svaki tip:
database lookup i zaista potrebne katalog provere mogu ostati. Uklanjamo
duplirano ucitavanje iste child-liste; summary/properties i agregati koji
odgovaraju na drugo pitanje ne postaju automatski duplikati.

### Vlasnistvo, cache i trenutno selektovani node

Zajednicki zahtev treba da pripada node listing-u, ne trenutnom Details tabu.
Details i tree su potrosaci: expand prvo koristi odgovarajuci validan zavrseni
payload ili se prikljucuje zahtevu koji selekcija vec pokrenula; ako nema
nijednog, pokrece zahtev jednom. Raw payload ostaje uz validan Details
cache/result owner i moze se koristiti pri kasnijem expand-u i cache hit-u.
Promena selekcije oslobadja aktivnog waiter-a, ne validne cache reference.
Producer context se zavrsava nezavisno od retention-a njegovih podataka.

Prelazak na drugi node ne sme otkazati rezultat koji expanded tree jos ceka.
Rezultat se primenjuje u Details samo ako odgovara njegovoj aktuelnoj selekciji;
tree rezultat ostaje vezan za node koji ga je trazio. Programmatic expand ne
sme preoteti vidljivi Details drugog node-a ili automatski aktivirati njegov tab.

Data Refresh/filter/disconnect invalidiraju source generaciju; promena schema
projekcije menja samo UI/projection token. Kljucevi moraju razlikovati
konekciju i puni node identitet, ne samo Type ili Name. Synthetic embedded
folderi dele rezultat samo kada zaista odgovaraju istoj realnoj child-listi.
Sacuvati restoreFilters za nove child foldere i autoritativno client-side
filtriranje; gotova filtrirana lista se deli samo za identican snapshot.
Ne uvoditi recursive prefetch kao deo ovog zahteva.

Postojeci `tableColumnsLoad` vec pokazuje publisher/waiter pristup za jedan
uzak slucaj. Njegov princip nezavisnog otkazivanja potrosaca je koristan, ali
nije sam po sebi kompletan genericki Details/tree mehanizam.

## 8. Usvojeni ugovori i preostale provere

Ugovori za narednu implementaciju:

1. Za Tables deliti pun postojeci typed rezultat. Nepotpuni node-ovi nisu
   pocetni uspesni put; provereno nedostajuce potrebne podatke pokriva fallback.
2. Za date/memory filtere koristiti kompletnu potrebnu metadata i postojece
   filtere; ne uvoditi privremenu neistinitu vrednost.
3. Na prvom i kasnijem expand-u koristiti validan kompletan raw Details
   payload, ukljucujuci cache hit; bez novog primary/fallback listinga.
4. Genericki obuhvat je zadat: svi podrzani expandabilni tipovi, uz postojece
   registry-je i fallback; konkretne adaptere proveriti prema istom ugovoru.
5. Merenjem razdvojiti pool/login, database lookup, SQL/scan i UI instalaciju.

Kriterijumi buduce implementacije:

- Cold click: tree i Details koriste jedno listanje i prikazuju iste objekte.
- Sequential select pa expand i validan Details cache hit ne ponavljaju listing.
- Tree ne ceka counts/sizes; neuspeh tih agregata ne uklanja childove.
- Date, Schema i memory-optimized filteri ostaju korektni.
- Jednaka imena u razlicitim schema i imena sa tackama ostaju nedvosmislena.
- Dopuna ne gubi selection, expand stanje ili vec ucitane potomke.
- Refresh, promena selekcije/filtera i disconnect ne primenjuju stare rezultate.
- Expand radi i bez aktivnog Details-a.
- Datum koji grid ne prikazuje ipak ostaje u tree metadata bez dodatnog SQL-a.
- Known false, NULL i nepodrzan CreateDate ne pokrecu beskoristan follow-up.
- Dokazano nepotpun podrzan rezultat pokrece samo jedan bulk follow-up.
- Login disabled/system status i raw listing pod Group by Schema ostaju sacuvani.
- Generic put pokriva object-list, properties-host, agregirane i staticne foldere,
  kao i tip koji koristi fallback, bez posebnog Tables/Login reuse grananja.
- Selekcija pa expand, i expand bez prethodnog Details-a, koriste isti ugovor.
- Programmatic expand ne menja trenutno vidljivi Details drugog node-a.
- Vec izvedena schema grupa ne pokrece novo ucitavanje parent liste.

Postojeci reprodukcioni test ocekuje dva citanja jer opisuje sadasnje ponasanje.
Pri implementaciji deljenja treba ga prilagoditi novom ugovoru, ne cuvati dva
citanja kao zahtev.

## 9. Strogi rubber-duck: izvodljivost i obavezni fallback

Verdikt: genericki gateway za sve podrzane expandabilne tipove je izvodljiv.
Garantovati reuse za svaku danasnju Details projekciju nije izvodljivo bez
provere njenih records. Za svaki tip gateway bira validan zajednicki listing
ili postojeci `App.fetchChildren`; nijedan tip ne ostaje bez originalnog puta.

**Full-tree-loader fallback nije metadata enrichment.** Prvi ponavlja
originalni tree put kada Details reuse nije moguc; drugi samo dopunjuje
odredjena polja. Fallback je obavezan. Selektivni enrichment nije preduslov
prve implementacije: ako potrebna metadata nije pouzdana, bezbednije je
upotrebiti originalni loader nego instalirati nepotpune node-ove.

### Nalazi koje dizajn mora da resi

1. **P1: cancellation ownership.** `ShowNodeDetails` supersede-uje Details
   zahtev pri promeni selekcije. Zajednicki producer ne sme naslediti samo
   njegov kontekst. Tree waiter mora preziveti promenu selekcije. Ali kada
   vise nema nijednog potrosaca, producer se otkazuje: ne vratiti bug sa
   nekontrolisanim citanjima pri brzom kretanju kroz node-ove.
2. **P1: invalidacija pre novog load-a.** `ObjectExplorer.Reload` trenutno
   pokrece `tree.Reload` pre `DetailBrowser.Invalidate`. Novi shared state
   mora biti invalidiran pre pokretanja novog zahteva, i samo jednom za isti
   reload. Kasnija Details invalidacija ne sme ubiti novi producer. Proveriti
   i direktni `tree.Reload` u `drillInto`: stale drill koristi vec obavljenu
   data invalidaciju, ne ponavlja je nad novim producer-om.
3. **P1: records nisu grid niti UI node-ovi.** Ne deliti mutable Parent/ID/
   Loaded/Children kroz `[]*explorerNode`. Deliti nepromenljive label/data
   records; worker pravi fresh node-ove, UI ih instalira. Za mapper proveriti datum,
   system/disabled flags, FuncType i parent TableName, ne samo Name/Schema.
4. **P1: normalization i shape.** Shared put mora zadrzati `restoreFilters`,
   autoritativni `filterChildren`, staticne podfoldere i visibility napomene.
   `fetchChildObjectsDetail` danas radi filter, ali ne restoreFilters.
   Nepotpuni records ne smeju dobiti `Loaded=true` kao uspesna puna lista.
5. **P1: fallback bez ciklusa.** Details fallback vec poziva `childLoaders`.
   Tree fallback mora direktno pozvati originalni `fetchChildren`, nikada
   vratiti zahtev kroz generic Details gateway. Izbor fallback-a je terminalan
   za taj tree load token: stari primary rezultat ga posle ne prepisuje.
6. **P2: raw lista i freshness.** Grouped Details redovi nisu kompletna lista.
   Sacuvati raw records; Group by Schema je projekcija, pa validan raw listing
   ne zahteva novi listing SQL samo zbog toggla. `db.cache` nije dokaz
   completeness-a: reuse zahteva potpun raw payload i validan source
   scope/generaciju/konekciju. Takav rezultat se koristi i posle zavrsetka
   listing ciklusa; ne prihvatati proizvoljno stare ili samo formatirane rows.

Provera nalaza agenta prema source-u: System Views/Procedures/Functions jesu
pravi podfolderi drveta (`withSystemFolder`), pa ih ne smemo odbaciti kao
sinteticke viskove. Application Roles visibility napomena vec postoji u oba
loadera. Ne iskljucivati taj tip samo na osnovu tvrdnje da je Details nema;
reuse zavisi od ocuvanja iste napomene i kompletnih records.

Producer mora zavrsiti svoj ticket i na gresci/panic-u i probuditi waitere.
Objava child records ne sme zavisiti od `db.run.Current(seq)` za vidljivi grid:
Details mozda vise ne prikazuje taj node, a tree jos ceka njegovu listu.
UI ne ceka channel; svi waiter-i rade van UI gorutine. Osloboditi consumer
lease na svakoj success/error/cancel/panic grani.

### Precizna fallback politika

Fallback se pokrece najvise jednom po aktuelnom tree load tokenu, uz njegov
preostali timeout i ziv kontekst konekcije. SDK retry unutar jednog poziva
je odvojena stvar; ne uvoditi jos jedan neogranicen app retry.

| Primary/Details stanje | Tree ponasanje |
| --- | --- |
| Kompletni odgovarajuci child records | Reuse; bez fallback-a. |
| Validan kompletan raw Details cache/result sa istim source scope-om | Reuse i za kasniji expand/cache hit; bez novog listinga. |
| Kompletna autoritativna prazna lista | Loaded prazna lista; bez fallback-a. |
| Validna visibility/error napomena kao child, bez fetch greske | Sacuvati napomenu; ne tretirati svaki NodeError kao neuspeh. |
| Tip nema podrzanu primary projekciju | Originalni fetchChildren; bez cekanja na beskoristan producer. |
| Producer ne moze da se pokrene za taj slucaj | Originalni fetchChildren. Samo odsustvo aktivnog Details taba nije zabrana primary-ja. |
| Property/agregatni redovi bez kompletne raw child-liste | Originalni fetchChildren; nikad parsiranje tih redova. |
| Nedostaje potreban identitet, shape ili metadata | Originalni fetchChildren; ne nepotpuno uspesno stablo. |
| Primary SQL greska, ukljucujuci permission gresku | Jedan originalni tree fallback, po zahtevu korisnika. |
| Stvarni primary panic/abort/cancel/deadline pre completion-a; isti source i tree jos zivi | Jedan originalni tree fallback. |
| Data invalidacija otkazuje stari source | Stari waiter ne radi fallback; koordinisano novi source/latest load za zivog owner-a. |
| Cleanup cancellation posle committed uspeha | Koristiti ready uspesan outcome; bez fallback-a. |
| Pogresna konekcija/filter/generacija ili neupotrebljiv stari cache | Odbaciti primary; nov aktuelni primary ili originalni fallback. |
| Greska samo counts/sizes posle objave kompletne liste | Childovi ostaju; bez ponovnog listanja. |
| Tree token superseded, node retired/disconnected ili ukupni deadline istekao | Ne pokretati sekundarni SQL; odbaciti stari rezultat ili zavrsiti aktuelni timeout kao standardnu gresku. |
| Fallback takodje vrati gresku ili panic | Standardni error node i panic repair; bez treceg pokusaja kroz gateway. |
| Loaded schema grupa sa vec izvedenim childovima | Redisplay; nikakav dodatni loader ili SQL. |

Fallback ne dobija vec otkazani Details kontekst. Provera njegovog zivog
tree konteksta prethodi `node.load.Done(seq)`, jer Done sam oslobadja kontekst.
Oba puta koriste isti completion/SetChildren put i cuvaju postojeci seq guard.
Kasna objava primary-ja posle izbora fallback-a ne menja noviju tree listu.

### Code pointeri i mesta promene

| Mesto | Potrebna promena |
| --- | --- |
| Predlozen `internal\tui\explorer_shared_listing.go` (jos ne postoji) | Mali payload/producer/waiter i izbor primary ili legacy fallback; bez univerzalnog grid parsera. |
| `internal\tui\app_explorer_data.go:46` | Jedan gateway u loadChildren za sve tipove; fallback direktno fetchChildren; isti timeout, token, repair i UI instalacija. |
| `internal\tui\explorer_loaders.go:396` | Sacuvati legacy put; izdvojiti zajednicku normalization samo ako time izbegavamo dupliranje restoreFilters/filterChildren. |
| `internal\tui\detail_browser.go:225` | Details postaje potrosac; selekcija otkazuje svog waiter-a i backfill, ne producer koji tree jos koristi. |
| `internal\tui\detail_browser_runs.go:101,290,628` | Uskladiti dispatch/registry/fallback sa payload-om; primitive child loader ne sme zvati gateway nazad. |
| `internal\tui\detail_browser_runs.go:192,228` | Child records objaviti odvojeno od grid/cache guard-a i counts finalizacije. |
| `internal\tui\detail_browser_tables.go:374` | Raw Table metadata i kompletni staticni folderi u primary records pre counts/sizes. |
| `internal\tui\detail_browser_runs.go:530,558,586` | Module mapperi/projekcije zadrzavaju tree datum, labels i System* foldere. |
| `internal\tui\detail_browser_logins.go:13` i ostali namenski folder loaderi | Puna tipizirana metadata; rich Details format ostaje isti. |
| `internal\tui\detail_browser_group_schema.go:90,120` | Raw records pre schema counts; grouping nije izvor identiteta. |
| `internal\tui\detail_browser_object_pane.go:44,68,253` | Properties/embedded folderi imaju odvojen child payload; publisher/waiter princip, bez nekontrolisanog synthetic-node reuse-a. |
| `internal\tui\detail_browser_tabs.go:15` | moduleDetailsFolders View podskup nije child-ready; zadrzati tabove i obezbediti pun tree shape nezavisno. |
| `internal\tui\detail_browser_server_roles.go:17` | Leaf host property/tab reads ne registruju se kao raw child listing. |
| `internal\tui\object_explorer.go:99,364,409,450` | Lifecycle shared state-a; stale flag, invalidacija pre fresh Reload; ID/Parent i grouping ostaju UI-owned. |
| `internal\tui\detail_browser.go:196,414,458,547,581` | Close/Invalidate/Forget/PurgeConn oslobadjaju odgovarajuce potrosace i generacije, ne pogresan novi zahtev. |
| `internal\tui\detail_browser_drill.go:154` | Stale drill reload acquire/join-uje vec invalidiranu aktuelnu source generaciju; ne invalidira ponovo fresh producer. |
| `internal\tui\explorer_filter.go:402,421` | Restore child filtera i promena snapshot/generacije; ne koristiti source drugog filtera. |
| `internal\tui\explorer_group_schema.go:176` | Invalidate Details projekciju bez obaveznog SQL reload-a validne raw liste. |
| `ARCHITECTURE.md` Package map i async/latest odeljci | Ako se pomocni TUI fajl kreira, dodati map row u istoj izmeni; dokumentovati ownership bez SDK API nagadjanja. |

Ovo su planirane promene, ne vec uvedeni API-ji. Generic gateway pokriva sve
tipove; gde provider nije verifikovan, legacy fallback ostaje funkcionalan.
Ne obecavati da su svi danasnji namenski mapperi vec spremni za primary reuse.

## 10. Test specifikacija za primary i fallback scenarije

Brojaci P/F ispod su started primary producer-i i legacy fetchChildren pozivi,
ne svi SQL statement-i. Fallback fixture greske neka budu netransient gde
test ne proverava SDK retry. Timer/channel scenariji koriste synctest.
Posebna ne-deljiva summary/Details citanja nisu P; konkretni test zasebno
proverava SDK listing SQL kada treba potvrditi odsustvo duplog citanja.
Join ne povecava P; cached raw hit ne povecava P/F. Staticni legacy-direct
fetchChildren je F=1 uz L=0 kada nema listing SQL-a. Loaded virtualni node
bez child loadera samo redisplay-uje, P=F=L=0. P/F nisu broj svih SDK statement-a.
P test posmatra primary factory/start, F wrapper na stvarnom gateway legacy
fetchChildren mestu, L call-indexed SDK listing responder. childLoaders wrapper
nije F: i childFolderRows i fetchChildObjectsDetail zovu taj primitive direktno.
Primary ne zove App.fetchChildren; za reused raw nema novog factory/legacy call-a.
SDK odgovori A pa B dokazuju poreklo: validni cache/expand zadrzava A; pravi
Refresh dobija B. Nema B bez refetch-a ni A posle fresh data invalidacije.

| Test scenario | Ocekivanje |
| --- | --- |
| Cold click, native/Fabric, kompletni records | P=1, F=0; Details i tree ista lista; ne cekaju counts. |
| Select, sacekaj final Details, pa expand | Ukupno P=1, F=0; expand ne dodaje listing read. |
| Revisit preko validnog Details cache hit-a, pa expand | Nema novog P/F ni listing SQL-a; isti validni raw source. |
| Data Invalidate/Refresh posle cache hit-a, pa expand | Stari raw nije eligible; ukupno P=2 kroz dva ciklusa, F=0 ako novi primary uspe. |
| Tip bez primary adaptera | P=0, F=1; originalni childovi, bez promene rich Details UX-a. |
| Supported tip, expand bez prethodnog Details-a | Gateway pokrece P=1, F=0; ako primary nije dostupan, F=1. |
| Registrovani primary adapter vrati property/agregatnu projekciju bez complete raw | P=1, F=1; childovi dolaze iz legacy loadera. |
| Partial/mismatched records ili nedostaje potreban datum/flag | F=1; date filter i system/disabled akcije ostaju korektni. |
| Primary SQL greska, permission greska ili panic | P=1, F=1; fallback rezultat vidljiv, Loading nestaje. |
| Stvarni primary abort/cancel/deadline pre completion-a, isti source/tree zivi | F=1 sa zivim tree kontekstom, ne starim Details kontekstom. |
| Primary cancel zbog data invalidacije | Novi source/latest ciklus za zivog owner-a; nema fallback-a iz starog ciklusa. |
| Committed primary success plus cleanup cancel | F=0; ready rezultat ostaje autoritativan. |
| Oba puta neuspesna | F tacno jednom; standardni error node; nema loop-a ni zaglavljenog Loading. |
| Primary validno prazan ili ima legitimnu visibility napomenu | F=0; praznina/napomena ostaje autoritativna. |
| Counts/sizes padnu posle validne primary liste | F=0; tree ostaje potpun i ne ceka backfill. |
| Primary zavrsi kasno posle aktiviranog fallback-a | F rezultat se ne prepisuje starim primary childovima. |
| Refresh/filter promena tokom ucitavanja | Stari rezultat odbacen; novi zahtev nije ubijen drugom invalidacijom. |
| Disconnect/retire/supersede ili ukupan deadline | Nema novog fallback SQL-a za mrtav zahtev; nema kasne instalacije. |
| Promena selekcije uz tree waiter | Producer ostaje ziv; Details drugog node-a nije prepisan. |
| Details A superseded, tree A dobije source, pa reselect bez cache-a | Tree je korektan; stari Details pending se ne ozivljava. Revisit moze imati drugi producer, nije cache hit. |
| Cached raw uz stariji blocked tree load | Hit ima novi originalni token/worker completion; stari rezultat ne prepisuje hit. |
| Promena selekcije bez drugih potrosaca | Stari producer otkazan; postojece cancellation pravilo ostaje. |
| Collapse/re-expand tokom read-a | Bez duplog producer/fallback starta; samo aktuelni token instalira rezultat. |
| Invalidiran/nepotpun cache ili druga konekcija sa istim Name | Ne koristiti kao odgovarajuci raw source; sama starost validnog cache-a nije zabrana. |
| Raw Group by Schema lista + toggle | Isti objekti i System* folderi, stabilni ID/selection; bez dodatnog listing SQL-a samo zbog projekcije. |
| Staticni folder i vec Loaded schema grupa | Originalna forma, bez nepotrebnog SQL-a. |
| View host podskup nasuprot punom tree shape-u | Triggers/Indexes/Statistics/UsedBy ostaju gde ih engine podrzava; Indexes i Statistics cuvaju OnView. |
| Procedure/Function module host | Puni loadModuleChildren paritet; summary/property SQL nije listing P. |
| ServerRole i ServerRole* leaf tabovi | Nema gateway P/F; property read nije child listing. |
| ServerRoles folder Details pa expand | Jedan ServerRoles collection read; originalni child metadata i leaf identitet. |
| Data invalidate, Details refetch, pa stale drill | Jedan novi listing ciklus; drill ne invalidira fresh source drugi put. |
| Sve vrste u childLoaders/nodeKinds registrima | Svaka ima generic route: provereni primary ili legacy fallback; nijedna nije tiho preskocena. |

Paritetni test poredi label, puni tree-relevantni nodeData i shape sa originalnim
loaderom, ne samo `data.key()`: key ne otkriva izgubljeni CreateDate ili flags.
Uzorak mora ukljuciti schema-scoped, schemaless, mixed static/object, grouped,
index/column sa parent TableName i permissions/visibility slucajeve.
Tables fixture eksplicitno proverava System/File/External/Graph folder gating
prema support/TableKindsPresent, samo za pravi Tables folder, kao i tableLabel
node/edge suffix. Group/subfolder ne dobija parent-only staticne foldere.

Mesta za testove:

- `internal\tui\explorer_tables_folders_test.go:23,113`: primary bez drugog
  Tables read-a; postojeca reprodukcija ostaje eksplicitna fallback varijanta.
- `internal\tui\detail_browser_test.go:305,981`: hidden metadata/paritet i
  ocuvanje postojeceg AST dispatch coverage ugovora.
- `internal\tui\detail_browser_cancel_test.go:46,152,179,224`: ownership,
  invalidate, purge i retirement; obavezno proveriti oba consumer slucaja.
- `internal\tui\detail_browser_group_schema_test.go:123`: raw/projection
  invalidacija, bez gubitka foldera ili nepotrebnog listanja.
- `internal\tui\tree_node_wiring_test.go:135`: sve expandable vrste imaju route.
- `internal\tui\gosmotest_bridge_test.go:64,114,197` i
  `internal\tui\detail_browser_cancel_test.go:36`: fixtures, responders i ctx
  inspekcija; registrovani test adapteri se vracaju posle testa.

Pri implementaciji potvrditi da testovi padaju kada se fallback iskljuci,
kada se stale-result guard ukloni ili kada se producer veze samo za Details
kontekst. Ovaj dokument ne predstavlja dokaz da su novi fallback testovi
vec napisani ili da je genericki mehanizam implementiran.

## 11. Drugi strogi review: dodatni implementation rizici

Drugi rubber-duck potvrdjuje izvodljivost, ali trazi sledece preciziranje pre
kodiranja. Ovo su rizici predlozenog novog puta, ne tvrdnja da trenutni legacy
tree ima sve navedene bugove.

### A. Conn i nasledjeni identitet moraju preziveti snapshot

`loadChildren` prvo razresi konekciju zivog node-a, ali `fetchChildren` radi
nad snapshot-om. `snapshot()` odbacuje Parent, a `resolveConn` ga inace prati.
Details Table/View/Procedure records danas mogu imati `conn=nil`. Ako ih samo
pretvorimo u tree node-ove, prvi sledeci expand njihovog snapshot-a moze
prikazati Not connected iako je zivi parent povezan.

Gateway/materializacija mora obezbediti connection provenance. Dodatno,
snapshot za worker treba da prenese konekciju vec razresenu u `loadChildren`.
Ne prepisivati vec poznatu validnu konekciju niti slepo nasledjivati DBName i
Schema za server-scoped/virtualne objekte: njihov ugovor je specifican tipu.

Pointeri: `object_explorer.go:56,741`, `app_explorer_data.go:46`,
`explorer_loaders.go:30,396`, `detail_browser_tables.go:408`.

Test: materializovati primary Table record bez conn, instalirati ga pod
povezanim parent-om i stvarno expandovati njegove foldere. Snapshot mora
zadrzati konekciju. Proveriti i da postojece validno poreklo nije prepisano.

### B. Child metadata nije dovoljna za bogati Details prikaz

`nodeData` nema sva polja koja rich Details kolone prikazuju, na primer Users
Authentication/Login/Default Schema ili Indexes Key/Included Columns.
Payload ne sme zameniti originalni SDK rezultat samo child records listom,
pa izgubiti te informacije ili ih ponovo traziti drugim SQL-om.

Producer mora sacuvati i podatke za postojecu Details projekciju: gotove
kolone/redove iz istog rezultata ili originalni payload koji adapter moze
projektovati. Nije potreban univerzalni SDK DTO. Raw records ostaju nezavisni
od grida. Rows koje Details sortira/backfill-uje moraju biti consumer-local;
ne deliti mutable unutrasnje `[]string` redove izmedju potrosaca.

Pointeri: `detail_browser_security.go:134`, `detail_browser_tables.go:178,426`.
Test: iste rich kolone pre/posle reuse-a, bez dodatnog listanja; backfill/sort
jednog Details potrosaca ne menja raw records ili redove drugog.

### C. Listing i aggregate faza zahtevaju odvojene kontekste

Samo prebacivanje celog `loadTablesFolderDetails` na producer kontekst je
pogresno: listing bi preziveo promenu selekcije, ali bi i bespotrebni aggregates
nastavili da rade. Danas listing, counts i sizes koriste isti ctx.

Producer poseduje iskljucivo zajednicki listing. Details waiter zatim pokrece
counts/sizes pod sopstvenim fetchCtx. Selekcija otkazuje backfill odmah, dok
tree subscriber zadrzava listing. Kada nema subscriber-a, listing se otkazuje.
Za timeout fallback koristi preostali tree budget; ne uvoditi neizmeren prag
koji preventivno pokrece drugi SQL samo zato sto producer vec neko vreme traje.

Pointeri: `detail_browser_tables.go:374,423`, `detail_browser_runs.go:101`,
`detail_browser_cancel_test.go:46,108`.
Test: supersede pre zavrsetka listinga uz tree waiter; listing zavrsi, aggregates
ne pocnu. Supersede tokom aggregates otkazuje samo tu fazu.

UsedBy ima isti fazni problem: `loadUsedByDetails` prvo objavi referentne
childove, pa naknadno ucitava datume objekata. `loadUsedByChildren` ukljucuje
VIEW DEFINITION proveru kada je rezultat prazan. Tu napomenu ne izgubiti i
tree ne vezivati za Details-only date backfill.
Pointeri: `explorer_dependencies.go:13`, `detail_browser_dependencies.go:24,48`.

### D. Zajednicka koordinacija, potpuni scope i predicate invalidatori

Coordinator za aktivni posao mora biti zajednicki glavnom Details-u i embedded
potrosacima istog App-a, na App-u ili singleton ObjectExplorer-u, ne po browser-u.
Embedded child.cache moze biti alias glavnog childCache: to nisu dva storage
owner-a, iako postoje razliciti waiter/rendered owner-i.
`nodeKey` nema conn, Filter ili OnView i sam nije dovoljan broker kljuc.

Zadrzati stvarni owner pointer, connection provenance, query/filter scope,
generaciju i immutable request identitet. Predicate invalidacija mora pokriti
postojece `InvalidateWhere` zavisnosti, ukljucujuci schema virtualne foldere,
ne samo direktni Refresh. Kod rename-a/drop-a stari request identitet ne sme
nestati samo zato sto je live owner vec promenio Name.

Purge se radi i prema sacuvanoj konekciji request-a, ne samo trenutno
razresenoj konekciji mutable owner-a. Forget/retire/Close su idempotentni i
oslobadjaju consumer-e cak kada glavni i embedded browser oba pozovu cleanup.

Pointeri: `object_explorer.go:297,305`, `detail_browser.go:458,547,581`,
`detail_browser_schema.go:46`, `detail_browser_object_pane.go:47`.
Test: dve konekcije sa istim DBName/Name ne dele rezultat; predicate rename/
drop invalidacija i nested schema zavisnosti uklanjaju pravi request.

### E. Schema group i schema virtualni folder nisu isti scope

SchemaGroup prikazuje projekciju liste svog stvarnog listing parent-a.
`schemaGroupFolder` zato vraca tip/filter parent-a. Takav potrosac moze deliti
parent raw rezultat, a narrowing uraditi lokalno; ne kreirati drugi producer
samo zbog group pointer-a.

Nasuprot tome, `isSchemaDetailFolder` oznacava virtualne Details-only foldere.
Isti NodeTables tip tu koristi `TablesBySchema`; Functions moze dodatno spojiti
external functions. Nije bez dokaza ekvivalentan database-level tree listingu.
Razlikovati query scope/kontekst ili odbiti reuse u tom slucaju. Ne oznaciti
ceo NodeTables kao unsupported samo zbog jedne virtualne upotrebe.

Takvi virtualni folderi se ne registruju kao realni tree childovi. Zadrzati
njihov postojeci Details put, a realni tree gateway koristi svoj validni primary
ili originalni fallback. Loaded schema grupa i dalje ne ucitava childove ponovo.

Pointeri: `detail_browser_group_schema.go:33,49`,
`detail_browser_schema.go:41,82,116`.
Test: parent/group dele jednu odgovarajucu listu; synthetic schema selector
ne kontaminira parent scope ili tree. Programmatic reuse ne prepisuje
Details drugog izabranog node-a.

### F. Outcome se ne izvodi iz NodeError ili prazne slice

`fetchChildren` pretvara loader gresku u error child, a Application Roles
uspesno moze vratiti NodeError visibility napomenu. Bez eksplicitnog outcome-a
gateway ne moze primeniti fallback tabelu.

Raw producer treba da sacuva podatak da li je podrzan/kompletan i stvarni err,
uz records. `err=nil` plus complete prazna lista je uspeh; unsupported ili
partial sa praznim records nije isto. Legitiman note child nije fetch err.
Nije potreban veliki status framework; nekoliko eksplicitnih outcome polja
je dovoljno.

Pointeri: `explorer_loaders.go:396`, `explorer_database_security.go:225`,
`detail_browser_security.go:181`. Test: praznina, note, unsupported, partial
i stvarna greska imaju razlicita fallback ocekivanja.

### G. Normalization samo na fresh node-ovima, ne na raw records

`restoreFilters` mutira `data.Filter` childova. Zato se radi na materijalizovanim
node-ovima, ne na zajednickoj raw listi. Posle toga ide autoritativni
filterChildren za taj tree load. Datum/flags ne proveravati preko njihove nulte
vrednosti kao testa prisustva metadata.

`FilterDialog.buildFilter` pravi nov criteria slice; trenutni apply put ne
menja objavljene criteria in-place. Zadrzati taj invariant, a promenu filtera
vezati za novu generaciju. Ne koristiti mutable live filter tokom worker read-a.

Pointeri: `explorer_filter.go:184,402`, `filter_dialog.go:263`.
Test: uzastopne razlicite date/name filter generacije ne mutiraju raw records;
prvi rezultat ne utice na drugi i fallback ne vraca pogresno filtriranu listu.

### H. Hidden metadata i postojeci columns publisher

Paritet mora obuhvatiti parent TableName, OnView, IndexType/IsEnabled/
IsHypothetical, FuncType, HasPrivateKey, DB state i AG/XE/RG scope gde postoje.
Ovo je audit lista, ne tvrdnja da svi trenutni Details mapperi to gube:
`indexesFolderDetail` vec prenosi OnView i index flags.

Existing `tableColumnsLoad` je drugi publisher za poseban Details scenario.
Ne dodavati novi paralelni Columns read niti promeniti njegove parent/filter
semantike bez testa. Bridge sa novim gateway-em mora dokazati isti source scope;
ako nije kompatibilan, zadrzati originalni put umesto nesigurnog spajanja.

Pointeri: `detail_browser_tables.go:191`, `detail_browser_object_pane.go:65,133`,
`detail_browser_table_pane_test.go:2568,2621,2679`.
Test: puni metadata paritet i postojece Azure shared-columns read-count/
refresh/retry pravilo, ne samo key equality.

### I. Quit ne sme zavisiti od naknadnog UI cleanup callback-a

`App.quit` danas zatvara Details i wake/screen. Novi App-wide store nije
automatski deo tog cleanup-a. Posebno tree subscriber moze ostati ziv posle
Details.Close, a queued UI callback vise ne mora biti izvrsen.

Store treba sinhrono oznaciti zatvorenim i otkazati producere pre wake.Close;
worker defers zatvaraju completion i oslobadjaju lease bez potrebe da UI
drain-uje callback. Ne pokretati fallback nakon quit-a, cak ni ako je request
token jos numericki aktuelan. Ne oslanjati se na kasniji Server.Close ili
tridesetosekundni timeout za oslobadjanje ovog novog store-a.

Pointeri: `app.go:550`, `detail_browser.go:196`, `safego.go:52`.
Test: quit sa aktivnim producer-om i tree waiter-om; ctx je otkazan, waiter
zavrsava i nema fallback-a ni kasne UI instalacije bez dodatnog drain-a.

### J. Channel closure, memory ownership i retention

Producer je jedini vlasnik zatvaranja done channel-a, tacno jednom. Store
invalidacija/Close otkazuju ctx, ne zatvaraju isti channel iz UI gorutine.
Worker na panic/error grani ostavlja eksplicitni neuspesni outcome i kroz defer
zavrsava ticket; UI panic repair ne sme biti jedini completion put.

Active-producer mape, subscriber stanje i generation provere ostaju UI-owned.
Worker cita snapshot i sopstveni ticket, ne live owner/filter/Latest polja.
Result se upise pre close(done), a UI proverava generaciju pre instalacije.

App-owned shutdown sinhrono cisti active registry i subscriber stanje. Worker lease
cleanup iz prethodnog odeljka odnosi se na njegov ticket/context, ne direktnu
mutaciju active mape ili waiter accounting-a. Normalni release moze koristiti UI
handoff, ali shutdown ne sme cekati taj queued callback.

Zavrseni payload pripada postojecim cache/rendered referencama i GC ga oslobadja;
nema completed-entry index-a ni manualnog cache refcount-a. Validan Details
cache zadrzava raw i posle promene selekcije. Last-waiter release otkazuje
pending listing rad; raw cache reference ne drze zavrseni SDK ctx zivim.
Producer zavrsen posle App shutdown-a ne reinsertuje entry i ne pokrece fallback.
Waiter shutdown signal mora biti dovoljan za izlazak i kada SDK sporije
odgovara na cancellation; UI ne blokira cekajuci worker.

Pointeri: `ARCHITECTURE.md` Async/latest odeljci, `safego.go:52`,
`detail_browser_object_pane.go:65`, `app.go:550`.
Test: publication/last-release/invalidate/quit race zavrsava tacno jednom,
bez double-close panic-a, store reinsert-a ili preostalog entry-ja.

### Dopuna fallback testova iz drugog review-a

- Record sa nil conn pod validnim parent-om: nested expand radi; primarni
  rezultat ne zavrsi kao Not connected zbog detached snapshot-a.
- Rich Details rows ostaju kompletni i nezavisni od tree metadata; consumer
  backfill/sort ne mutira publisher payload ili druge potrosace.
- Listing zavrsi za tree posle promene selekcije, ali Details-only
  counts/sizes/UsedBy dates se ne pokrecu ili se odmah otkazuju.
- Jednaki nodeKey na dve konekcije ili razlicitim query scope-ovima nisu ista
  lista; rename/drop predicate invalidira i historijski request identitet.
- Parent schema grupa deli odgovarajuci raw listing; schema virtualni folder
  sa istim NodeType ne registruje lazne tree childove i ne deli drugi scope.
- Primary koji vec koristi legacy primitive, pa vrati gresku, i dalje ima
  tacno jedan bounded secondary fallback prema zahtevu korisnika.
- Nil, empty, partial, unsupported, note i error outcome-i nisu pomesani;
  known false i nepodrzani datum nisu dokaz nepotpune liste.
- Sve normalization mutacije ostaju na fresh materializovanim node-ovima;
  old/new filter generacije ne mutiraju zajednicke records.
- Postojeci shared-columns ugovor ostaje zelen; novi gateway ne dodaje
  paralelni isti Columns SQL.
- Quit sa zivim producer/subscriber-om zavrsava bez UI drain zavisnosti,
  novog fallback-a ili zadrzanog store-a.
- Publication i cancellation/Close imaju jednog channel closer-a. Poslednji
  waiter otkazuje pending rad; postojeci cache/current delete uklanja completed
  reference bez nove owner mape. Nema shutdown reinsert-a.

Dodatni postojeci regression pointeri:
`explorer_dependencies_test.go:199,400`,
`detail_browser_table_pane_test.go:307,2568,2621,2679`.
Ovo su jos uvek test zahtevi, ne implementirani novi gateway testovi.

### Preporuke agenta koje nisu usvojene

- Iskljuciti mandatory fallback za legacy-equivalent primary nakon SQL greske:
  to bi promenilo eksplicitni zahtev korisnika. Zadrzati jedan bounded fallback;
  ponovljeni isti SQL je poznat trosak, ne razlog za silent exception.
- Dodati preventivni fallback kada remaining budget padne ispod proizvoljnog
  floor-a: nema merenja za taj prag i povecava konkurenciju. Fallback reaguje
  na stvarni neuspeh/neupotrebljivost, u preostalom tree timeout-u.
- Ograniciti mehanizam samo na pocetnih nekoliko tipova: all-type gateway i
  legacy fallback ostaju zahtev. Sam primary coverage nije neproverena garancija.
- Iskljuciti svaki schema-scoped NodeType ili traziti App-only store:
  scope se proverava po kontekstu; zajednicki ObjectExplorer-owned store je
  takodje App-wide. Realni Tables ne sme biti iskljucen zbog virtualnog selector-a.

## 12. Treci ekstremno strogi review: korigovani nalazi

Treci fresh-context review je proveren dodatnim source follow-up-om. Pocetni
izvestaj je precenio nekoliko rizika; ispod su potvrdene dopune i eksplicitno
povucene tvrdnje. Nema novog potvrdjenog P1 code blocker-a. Retention je tada
ostao otvoren; naknadno je odobren i razresen u odeljku 13.

### A. Sequential expand i Details cache hit: nalaz sada razresen

Cold click u test matrici znaci isti select/expand gesture. Ne pokriva slucaj
kada korisnik prvo saceka Details, pa kasnije expanduje folder. Takodje,
`ShowNodeDetails` na cache hit-u primenjuje sacuvan rezultat i ne pokrece read.
Ako je listing ticket vec oslobodjen, nema producer-a kome tree moze da se
prikljuci. Novi primary tada moze ponoviti listing, bez ikakve fallback greske.

Ovo nije bila kontradikcija sa cold-click P=1, nego nedorecena freshness/
retention politika. Razmatrane opcije, sa sada odobrenom drugom opcijom:

- In-flight only: kasniji expand moze ponoviti listing. To ogranicenje treba
  eksplicitno prihvatiti; ne obecavati jedan read za sequential/cache-hit flow.
- Zadrzavanje uz validan Details rezultat: raw payload ima jasno ogranicen
  owner/lifetime i iste scope/generation/invalidation provere kao taj rezultat.
  Ne praviti nezavisan neograniceni broker cache niti koristiti nepotpun `objs`.
- TTL: zasebna politika koja zahteva dogovor; review ne uvodi proizvoljan prag.

Korisnik je odobrio drugu opciju, ukljucujuci kasniji expand i cache hit.
Razlikovati ziv SDK producer od zadrzanog immutable payload-a:
zavrseni producer ne mora drzati otvoren ctx da bi rezultat ostao upotrebljiv.

Pointeri: `detail_browser.go:225`, `app_explorer_data.go:46,171`.
Dodati testove: select, sacekaj final Details, expand; zatim cache-hit/revisit
pa expand; negativni Invalidate pa expand. Matrica iz 10 sada definise
P/F i listing SQL-read ocekivanja za sve ove slucajeve.

### B. Zadrzati postojeci SQL filter pushdown

Ne uvoditi univerzalni unfiltered producer. Tables/Views/Procedures/Functions
vec koriste isti `serverFilter` na oba puta. Name/schema/memory kriterijumi
mogu ici u SQL; date kriterijumi se proveravaju lokalno. Za druge vrste read
moze biti nefiltriran, pa ga postojece consumer mapiranje suzava.

Primary mora zadrzati isti efektivni query/filter scope i postojecu semantiku.
Razliciti efektivni filteri nisu ista lista. Identitet immutable kriterijuma
treba da opisuje sadrzaj, ne samo adresu pointer-a; ne menjati SQL workload
ili cache coverage kao nuspojavu sharing-a.

Pointeri: `explorer_filter.go:478,531,534`,
`explorer_objects.go:84,400,413,422,435`,
`detail_browser_runs.go:538,567,599`, `detail_browser_tables.go:472`.
Test: isti pushdown ostaje u originalnom SQL-u; promena filtera tokom read-a
ne instalira staru listu. Lokalni date filter ostaje identican na oba puta.

### C. Grouped raw lista je reuse kandidat, final rows nisu

`loadGroupedFolderDetails` prvo dobija `groupedFolderObjects`, zatim objavljuje
schema-count projekciju sa NodeSchemaGroup row objektima. Originalna raw lista
postoji pre te projekcije. Tables grana vec sadrzi i tableSubFolders podatke,
ali njen trenutni `nodeData` mapper gubi deo Table metadata.

Ne tumaciti final `detailResult.objs` kao originalne childove i ne iskljuciti
grouped put automatski. Zadrzati originalni typed source pre projekcije;
Tables mora zadrzati SDK Table podatke ili ekvivalentan potpun record, ne samo
sadasnji grupisani `objs`. Parent-folder scope/filter ostaje autoritativan,
a schema counts i lokalni narrowing su consumer projekcije.

Pointeri: `detail_browser_group_schema.go:33,49,95,120`.
Ovo precizira postojece odeljke 7, 9 i 11E; nije novi razlog za blanket fallback.

### D. childFolderRows nije skriveni treci object-listing SQL

`childFolderRows` ima poseban Server/Database Details put. Server child loader
koristi cached engine info i vraca fiksne foldere bez SQL-a. Database loader
moze traziti DatabaseCapabilities; cache miss radi metadata probe, a paralelni
pozivi vec dele probe. To nije jos jedno Tables/Views object listanje.

Taj folder-only projection ostaje van novog object-listing gateway-a. Ne menjati
`childLoaders` registry u broker wrapper: legacy primitive ostaje nezavisan
i direktno upotrebljiv za postojece Details foldere i bounded fallback.

Pointeri: `detail_browser_drill.go:246`, `detail_browser_server.go:28`,
`detail_browser_databases.go:178`, `explorer_databases.go:23,189`.
Ne brojati capability probe ili staticke foldere kao duplirani object listing.

### E. Generic Details iz istog legacy primitive-a

NodeSecurity i NodeServerObjects nemaju poseban Details loader i kroz default
dispatch stizu do `fetchChildObjectsDetail`. On direktno poziva child loader,
filtrira childove i prenosi `c.data`. Za ovu klasu nije potreban drugi SDK DTO
mapper: primary source vec moze dati originalne typed child records, pre
tree-specific restoreFilters/materializacije.

Primary i legacy fallback ovde mogu biti ista funkcija, ali razliciti bounded
pokusaji. Uspeh ne pokrece retry; stvarni neuspeh i dalje dozvoljava tacno jedan
fallback. Registry ostaje primitive, pa producer ne moze sam sebe da join-uje.

Oba konkretna primera vracaju staticke foldere uz cached engine gating, ne
object-list SQL. Test njima dokazuje generic routing i metadata paritet,
ne SQL ustedu. P/F pokusaje i broj listing/metadata/backfill SQL-a meriti
odvojeno: jedan logical listing moze imati vise potrebnih source upita.

Pointeri: `detail_browser_runs.go:101,289,292,626,627,635,642`,
`explorer_loaders.go:140,148`, `explorer_management.go:18`.
Test: generic rezultat zadrzava conn i originalni child shape; kontrolisano
failing primitive ima jedan primary i najvise jedan fallback pokusaj.

### F. Saved-filter key nije broker request key

`filterKey`/`newFilterKey` vec postoje, ali identifikuju ciji je sacuvani filter.
Ne sadrze criteria i nisu potpuni listing scope. Ne koristiti taj helper kao
gotov broker kljuc niti inventory identitet profila kao dokaz da je ista ziva
server konekcija posle reconnect-a.

Immutable request mora zadrzati efektivne `prop`, `op`, `value` criteria, ne
samo prevedeni ObjectFilter: date kriterijumi mogu imati isti prazan SQL
pushdown, a razlicit lokalni rezultat. Capture criteria sadrzaja ne ukida
connection-instance/generation i type-specific query-scope provere iz 11D.

Pointeri: `explorer_filter.go:184,356,365,478,534`.
Test: isti saved-filter key uz razlicite criteria ne deli listing; razliciti
date kriterijumi uz isti SQL pushdown ne instaliraju tudji filtered rezultat.

### G. Projection invalidacija nije automatski source invalidacija

Postojeci `TestGroupToggleInvalidatesDetails` zahteva invalidaciju Details
projekcije pri group toggle-u. Matrica iz odeljka 10 istovremeno zahteva da
cista schema projekcija ne pokrece SQL samo zbog promene prikaza.

Pri povezivanju novih invalidation hook-ova ne poistovecivati svako uklanjanje
Details rows sa obaveznim odbacivanjem raw listinga. Data Refresh/filter/mutation
zahtevaju invalidaciju odgovarajuceg source-a; cista schema projekcija cuva
validan source i koristi novi UI token. Prenos raw owner-a mora prethoditi
uklanjanju stare projekcije. Definitivni ugovor je u 13.

Pointeri: `detail_browser_group_schema_test.go:123`,
`detail_browser_group_schema.go:95,120`.
Test: toggle invalidira pogresnu projekciju, ne duplicira odgovarajuci listing;
stvarni Refresh/mutation odbacuje stari source.

### H. Uspesna completion nije neuspeh zbog cleanup cancellation-a

Ovo je dodatni rizik buduceg waiter-a, ne potvrdjen bug danasnjeg koda.
Producer moze upisati kompletan uspesan outcome i zatvoriti done, pa otkazati
svoj timeout ctx kroz cleanup. Waiter koji naknadno gleda samo producer.ctx.Err
ili nasumicno bira izmedju dva ready signala mogao bi nepotrebno pokrenuti
fallback i ponoviti SQL uprkos vec objavljenoj kompletnoj listi.

Za zivog consumer-a autoritativan je zavrseni eksplicitni outcome, ne
cleanup stanje producer konteksta. Pravi producer timeout pre completion-a
ostaje fallback razlog. Mrtav consumer/store i dalje ne instalira rezultat
niti pokrece fallback, bez obzira na uspesan producer outcome.

Test: producer je uspesno zavrsen, done zatvoren i njegov ctx otkazan pre
waiter read-a; ziv tree dobija primary rezultat sa F=0. Dodati odvojeni
timeout-before-completion slucaj i dead-consumer slucaj. Ovo konkretizuje
explicit-outcome/one-closer ugovor iz 11F/J.

### I. Povucene ili vec pokrivene tvrdnje

- Nije potvrdjeno da retention onemogucava cold-click P=1. Nedostajao je ugovor
  za sequential/cache-hit slucaj; sada je odobren i dopisan u 10 i 13.
- Grouped Details nije bez raw liste: ona postoji pre schema-count projekcije.
  Blanket fallback bi nepotrebno odbacio validan reuse kandidat.
- Postojeci cancellation testovi nisu suprotan ugovor: nemaju tree subscriber.
  Ostaju zeleni; dodaje se vec trazeni surviving-subscriber scenario.
- Producer timeout/late tree join i preostali fallback budget vec su u
  odeljku 9. Nema razloga za novi proizvoljni budget floor.
- Credentials i Server Roles nisu primeri generic fallback dispatch-a:
  imaju purpose-built Details registry entry-je.
- Originalni cold-click test moze ostati context-marker instrumentovan
  legacy-fallback test. Dodati zaseban primary-reuse test; ne ukloniti
  eksplicitnu proveru sporog secondary puta.
- Lokalni gosmo `database.go:304,337` nije TUI putanja niti pokvaren pointer.

Zakljucak: arhitektura ostaje izvodljiva; retention odluka i sequential/
cache-hit test ocekivanja sada su razreseni. Novi proizvodni gateway i novi
fallback testovi i dalje nisu implementirani.

## 13. Definitivni ugovori posle odluke korisnika

Obim ovog koraka je research i novi strogi review, bez produkcionih izmena.
Usvojeno je ponovno koriscenje kompletnog raw listinga iz validnog Details
rezultata, ukljucujuci sequential expand i cache hit. Ovaj odeljak zamenjuje
ranije otvorene politike iz 8 i istorijske alternative iz 12A.

### A. Validnost, scope i SQL

Payload mora biti kompletan za stvarne childove: identitet, tree-relevantna
metadata, staticni podfolderi i visibility napomene. Bogati Details izvor je
sacuvan odvojeno; formatirane rows ili nepotpun `objs` nisu sertifikat.

Validnost znaci ista ziva connection instanca, source generacija i canonical
query scope. Scope ukljucuje type-specific identitet i pun immutable efektivni
filter: kopirane criteria `prop/op/value`, ne pointer ili samo SQL prevod.
Schema grupa koristi stvarni parent source; virtualni folder se ne spaja
bez dokazane identicnosti. Captured scope ostaje nepromenjen posle rename-a.
Source coverage i consumer projekcija su odvojeni: group sidecar moze biti
parent-folder source samo ako cuva celu unnarrowed parent child-ready listu
pre rowsInSchema, sa punim parent shape-om. Schema-narrowed rows nikada nisu
folder raw, cak ni uz isti Type/filter. Group schema je projection/coverage
qualifier, ne izmisljeni SQL kriterijum za vec parent-wide listing.
Eligibility proverava realnog canonical owner-a/retired ancestor-e, ukljucujuci
Parent synthetic embedded foldera; sam synthetic pointer nije liveness dokaz.
Columns/index/module scope ukljucuje relevantne TableName, OnView i type
qualifier-e; slot lookup i saved filterKey nisu sami dokaz jednakog query-ja.

Zadrzati originalni serverFilter pushdown i lokalne filtere. Ne citati
nefiltrirani superset radi deljenja i ne menjati SQL workload. Sam protok
vremena nije invalidacija validnog Details cache-a; nema TTL-a ni dodatnog
freshness SQL-a. Spoljne promene bez lokalnog signala zahtevaju Refresh.

### B. Retention i cache ownership

Razlikovati listing waiter, trenutno prikazani raw rezultat i cache owner.
Waiter drzi SDK posao dok ceka. Complete payload moze ostati uz prikazani
Details rezultat i posle zavrsetka run konteksta; cache owner ga drzi dok
odgovarajuci validni cache slot postoji, cak i kada drugi node postane selektovan.
Nijedna od tih completed referenci ne drzi producer timeout kontekst zivim.

Izabran je direct scope lookup postojecih main cache, childCache i current raw
podataka. Completed payload nije registrovan u posebnom ready index-u.
Postojeci delete/replace/clear uklanja reference, a GC oslobadja podatke:
nema manualnog acquire/release brojaca za cache slotove. Shared childCache je
jedan storage: zamena embedded browser-a ne sme ga isprazniti za glavnog owner-a.
Lookup prvo koristi matching currentRaw i direktni owner/canonical twin slot.
Tek za ekvivalentnog drugog owner-a pregledati dve postojece mape uz puni scope
check; bez nove indeks mape i bez UI materijalizacije citave liste.

Coordinator pamti samo aktivne producer-e i tree load registration do zavrsetka
svih faza. Pending waiter detach je UI-only, unconditional pre stale-token
return-a i idempotentan. Handle vezuje tacan producer/attach, ne radi novi
scope lookup pri detach-u; stari owner ne sme otpustiti fresh producer.
Ne dodavati worker mutex ili completed-owner mapu.
SDK ctx traje samo dok listing radi i ima potrosaca. Ready rezultat prelazi
u postojece raw/cache reference kroz UI handoff; do usvajanja/odbacivanja
source publication ostaje registrovan. Tek tada se uklanja taj bookkeeping.
Same-turn projection/reselect handoff ne sme prvo spustiti pending waiter count
na nulu i otkazati source. Attach/transfer prethodi detach-u; obican zero-waiter
cancel moze biti UI-deferred i ponovo proveriti count. Data retire/App shutdown se
otkazuju odmah, ne koriste taj handoff grace.

Source-generation stamp je zaseban opaque pointer sa immutable captured scope
i UI-owned retired stanjem, bez SDK ctx. Data invalidacija retire-uje matching
stamp-ove u active producer/publication/tree registracijama i cache/current
referencama. UI proverava isti captured pointer i retired stanje, ne samo
jednak scope. Nema globalne per-scope epoch ili completed owner mape.

Active tree skup na istom App/Explorer coordinator-u nosi node, token, scope,
stamp i fazu wait/materialize/fallback za svaki load, ukljucujuci cached hit
i legacy-direct. Data invalidacija pronalazi i te load-ove bez producer-a.
Callback zahteva prisutnu aktuelnu tree/publication registraciju; absent znaci
discard, ne dozvolu. Posle source handoff-a rich callback koristi postojeci
Details run/token i matching validni raw owner, ne vestacki zivi producer.

Producer join eligibility se proverava na UI: scope/stamp nisu retired, a
pending ctx je ziv i njegov bounded deadline jos nije prosao. Ready committed
success moze se usvojiti i posle cleanup cancel-a, ali samo sa validnim stamp-om.
Zero-waiter cancel/retire sinhrono iskljucuje joinable stanje; draining SDK/UI
entry moze ostati radi cleanup-a, ali nov waiter ga ne join-uje. Nema lazy
brisanja koje bi dozvolilo join na canceled/retired source.

Promena selekcije oslobadja prethodnog waiter-a i currentRaw referencu, ne
validnu cache referencu. Cache hit postavlja matching currentRaw bez read-a.
ShowNodeDetails capture-uje eligible same-node/same-scope currentRaw pre
supersede/release, pa ga rebind-uje na novi run. Different-node/scope ili data
retire ga ne zadrzavaju; same-node reselect tokom aggregates ne ponavlja listing.
Kada raw lista stigne pre counts/sizes, moze odmah imati rendered owner.
Complete raw source se publish-uje pre aggregates i nezavisno od prihvatanja
final rich result-a u cacheIfCurrent. currentRaw ipak zahteva aktuelni Details
scope/token; tree-only uspeh ne menja tudji prikaz ili eligibility cache-a.
Aggregate-only failure ne invalidira taj complete raw dok ga validni owner
drzi; ne pretvarati necacheable grid u neograniceni raw cache. Ako nema cache
slota, posle odlaska sa tog prikaza raw moze biti oslobodjen.

Browser Close/zamena oslobadja njegove waitere/currentRaw/owned cache reference;
ne zatvara App coordinator niti otkazuje druge tree potrosace. Shared childCache
se cisti samo pri zatvaranju njegovog storage owner-a, ne svakog alias browser-a.
Browser Close nije data invalidacija validnog source-a koji tree jos koristi.

App.quit i Run teardown idempotentno gase App coordinator pre wake/screen
shutdown-a; disconnect gasi samo matching conn. Sinhrono uklanjaju pending
publication, activeTrees i queued acquire registracije i otkazuju kontekste.
Kasni callback ne obnavlja stanje, niti cleanup zavisi od UI drain-a.
Worker zavrsava sopstveni ticket bez UI drain-a, ali ne menja UI-owned mape.
Tree load registration ostaje aktivan i kroz fallback, do final completion-a
ili cancellation-a. App shutdown na UI otkazuje/Abandon-uje i te load-ove, ne samo
shared producer: otpustanje primary lease-a ne sme sakriti aktivni fallback.

Pointeri: `detail_browser.go:121,196,225,458,547,581`,
`detail_browser_runs.go:192,228,243,249`.

### C. Acquire redosled i budzet

BeginTimeout za tree ide pre lookup-a/join-a. Za svaki realni expandable tip
prvo traziti eligible completed raw owner;
ako ga nema, join odgovarajuci in-flight producer; ako nema ni njega, pokrenuti
jedan verified primary. Bez adaptera/za legacy-direct route ne pokretati
beskorisni producer. Ne zahtevati aktivni Details tab ili menjati tudju selekciju.
Nepodrzan/nepotpun/neuspesan primary koristi jedan originalni fetchChildren
fallback po zivom tree tokenu. Cached raw reuse ne pokrece primary ni fallback.
Verified primary koristi SDK ili originalni childLoaders primitive, nikada
App.fetchChildren kao primary wrapper: F ostaje broj stvarnih legacy poziva,
ne preimenovani broj samo sekundarnih pokusaja.
Cached raw se materijalizuje u worker-u i koristi isti latest/Done/SetChildren
put: cache hit nije sinhroni UI SetChildren niti preskakanje novog tokena.

Producer ima sopstveni bounded listing context; joining ne produzuje deadline.
Details counts/sizes/date backfill imaju svoj consumer context. Poslednji
waiter otkazuje pending posao; validni completed cache nije pending posao.
Fallback koristi samo preostali tree budget, nikada otkazani Details ctx.

Sequential test ima ukupno P=1/F=0 i jedan listing read. Cache-hit/revisit ne
dodaje P/F/read. Data invalidacija uklanja eligible raw pre novog ciklusa;
uspesan drugi ciklus daje ukupno P=2/F=0. Counts/backfill SQL meri se zasebno.
Ako je Details A superseded dok tree A jos ceka, producer ostaje ziv za tree,
ali stari pending Details slot nije ponovo validan. Takav tree-only rezultat
se ne cache-uje na silu: reselect A bez validnog cache-a moze dati P=2.

### D. Data invalidacija nasuprot schema projekciji

Data Refresh, filter promena i lokalna catalog mutation invalidiraju matching
raw owner-e i pending source pre novog read-a, kroz postojece dependency
predikate i captured identitet. Forget/disconnect/Close uklanjaju pripadajuce
owner-e. Operacija je koordinisana i idempotentna; ne ubija novi producer
naknadnom invalidacijom iz drugog browser-a.

Za pravi Reload koordinisati source/cache drop i stale oznacavanje, zatim
fresh tree acquire, pa odlozeni Details refetch. Postojeci batchInvalidations
moze zadrzati refetch do kraja te transakcije. Expanded tree.Reload poziva
loadChildren sinhrono; collapsed Reload samo postavlja Loaded=false.
OnRetire/Forget starih potomaka uklanja njihove owner reference, ne invalidira
fresh shared source koji drugi validni owner vec koristi.
Extend-ovati tu istu batch operaciju privremenim tree queue-om. ReloadFolders
odmah razresi hitove i vrati originalni bool za reloadDetailSource/after().
Drop i postojece ne-tree side effects rade se odmah; tree.Reload ide u queue.
Dedup je po stvarnom node pointer-u i captured tokenu, ne po nodeKey.

Outermost flush posle svih drop-ova prvo radi already-invalidated tree acquire,
zatim owner endInvalidations, pa child endInvalidations. Ne poziva opet ceo
Reload/Invalidate, da ne retire-uje source koji je prethodni queued load startovao.
Queue spaja eksplicitni Reload i data-restart zahtev; retired node ili token
koji je vec promenjen drugim acquire-om se preskace. Prvi abandon/enqueue se
ne ponavlja za isti jos-nepokrenuti zahtev. Nil-Details put flush-uje odmah.
Flush proverava i App/conn shutdown pre acquire-a; zatvaranje tokom batch-a
odbacuje queue, a closed browser endInvalidations ne pokrece Details refetch.

Cista Group by Schema promena invalidira samo projekciju/UI token. Pre
supersede/delete/retirement stare projekcije preneti raw ili pending-listing
lease na novi projection owner; tek zatim osloboditi prethodni. Source
generacija i efektivni query scope ostaju isti. Nema novog listing SQL-a,
ali postojece odvojene aggregate/properties potrebe nisu zabranjene.
Raw-only slot nije validan rich cache hit: ShowNodeDetails mora obnoviti
projekciju iz typed source-a za aktuelni group mode, ne vratiti stare/nil rows.
Source-valid i projection-valid su razlicite provere, ne dodatni listing cache.
I loadObjectDetails, child-cache rejoin i seedTableColumns/updateEmbeddedFilter
moraju razlikovati rich-valid od raw-only, ne samo ShowNodeDetails. Prazne/nil
rows nisu automatski loaded rich cache hit; raw reuse ne dodaje Columns SQL.
Typed complete tableColumns source ostaje reusable uz raw scope dokaz cak i
kada rich projection nije validna; rich-invalid nije blanket odbacivanje source-a.

Matching pending tree load tokom data invalidacije mora biti otkazan i
koordinisano restartovan sa novim latest tokenom/source generacijom kada
owner ostaje ziv. Ne force-expandovati idle/collapsed node-ove. Stari waiter
ne pokrece fallback za retired source i ne ostavlja aktuelni Loading zaglavljen.
Restart intent se belezi pri retire-u, ali acquire ceka outermost flush; vise
matching invalidacija u batch-u ne startuje pa odmah ubija novi producer.
Active materialization i legacy fallback su takodje obuhvaceni, ne samo
SDK producer wait faza.

Listing/data invalidacija je bezbedni default. Group toggle ima zaseban
projection-only put. Dokazani staleObjectSummary counts/sizes/owner-summary
drop je rich-details-only i ne retire-uje listing; staleMaintenanceDetails
ostaje listing dok njegov mesoviti index/statistics scope nije dokazano rich-only.

Forget vlasnika pre brisanja embeddedFolders oslobadja exact child pending
handle-e i njihove current/cache reference. Ako retirement zatvori child
usred batch-a, njegov endInvalidations je no-op za closed/replaced browser,
ne refetch starog owner-a. Ne menjati validni zajednicki childCache drugih owner-a.

`detailsStale` je legacy signal za potreban tree reload, ne sertifikat source
generacije ni raw owner. `staleDetailFolders` ga postavlja samo za Columns,
ViewColumns, Keys, Indexes, Statistics, Checks, Triggers, QueryInsights i
UsedBy. `loadChildren` i stale `drillInto` ga brisu; UsedBy Refresh ima dodatni
clear zato sto je tree vec zamenio taj snapshot.

Za pravi F5/Reload data invalidacija ide pre fresh load-a; zadrzati ili
izvesti odgovarajuci clear posle tog load-a, da UsedBy ne dobije drugi stale
drill read. Za drill cija je invalidacija vec obavljena ne raditi novi
InvalidateData: join/reuse aktuelni source prema njegovom generation record-u.
Sam boolean ne dokazuje koja je generacija invalidirana. Projection-only
group toggle ne oznacava nijedan od tih devet stale-folder tipova.

Testovi: toggle posle cached raw i toggle tokom pending listinga zadrzavaju
isti source; pravi Refresh/mutation odbacuju stari raw i stare callback-e.
Proveriti main/embedded cache alias i pending tree uz Details-only Refresh.

Pointeri: `explorer_group_schema.go:176`, `detail_browser.go:414,458`,
`object_explorer.go:364,409,442`, `app_explorer_data.go:50`,
`detail_browser_drill.go:154`, `detail_browser_group_schema_test.go:123`.

### E. Completion i cancellation nisu isti signal

Producer upisuje jedan eksplicitni outcome pre close(done), i sam zatvara
done tacno jednom. Waiter ne cita mutable result pre done. Success publication
i cleanup cancellation su razlicite stvari: completed uspeh se ne pretvara
u failure samo zato sto je njegov producer ctx kasnije otkazan.

Waiter prvo proverava svoj/store shutdown signal. Za ziv zahtev preuzima
ready done outcome. Ako producer deadline postane ready, ponovo proverava
done pre izbora fallback-a; complete uspeh ima prednost nad cleanup signalom.
Pravi deadline pre completion-a ostaje neuspeh. Izbor fallback-a je terminalan
za taj tree token, ne upisuje novu gresku u zajednicki publisher result.
SDK responder koji ignorise ctx i vrati success posle stvarnog producer
deadline-a ne pravi eligible raw/cache, ni za Details. Pending expired source
je failure; samo success committed pre cancellation-a dobija ready prioritet.
Sole producer defer i dalje jedini upisuje terminalni outcome/zatvara done;
UI deadline/retire ne dodaju drugog closer-a.

Consumer deadline/supersede/retirement/disconnect/quit ne pokrecu novi SQL niti
instaliraju uspesni payload. Aktuelni istekli tree token ipak zavrsava kroz
standardni error completion da Loading nestane; superseded/quit token nema UI
instalaciju. Source/current-token provera na UI prethodi njegovom Done/cancel.

UI bira fallback tek kada su source, Latest token i captured tree ctx jos
aktuelni/zivi. Fallback koristi taj isti ctx i token pre Done; ne poziva novi
BeginTimeout, ne dobija novi server-derived budget i ne reattach-uje cancel.
Producer deadline nije tree deadline. Ako je istekao bas tree ctx, postoje
samo standardni error completion i release, nikakav fallback SDK poziv.
Current sam ne otkriva quit/store shutdown; UI proverava i taj signal pre
SDK dispatch-a ili instalacije. App-shutdown-during-fallback test potvrduje cancellation
istog captured tree ctx-a bez novog fallback Begin-a ili budzeta.
Worker ponovo proverava sopstveni captured ctx pre SDK poziva; ne cita live
Latest/source mape. UI dispatch guard i worker ctx guard su komplementarni.

Testovi odvojeno pokrivaju ready success plus canceled producer, pravi timeout
pre done, mrtav consumer, late primary nakon fallback-a i single-close race.

Novi proizvodni gateway i novi fallback testovi jos nisu implementirani.

## 14. Strogi review primenljivosti na main 28fa9d64

Review je ponovljen nad novim codebase-om posle fork fast-forward-a.
Naknadni source follow-up je povukao pocetnu oznaku blocking za host coverage
i stale drill: opsti ugovori vec cuvaju completeness/fallback, ali konkretne
putanje su morale biti dopisane. Nije potvrdjen novi shipped bug.

### Novi hostovi i stvarni childovi

View Details sada koristi `moduleDetailsFolders` i prikazuje Columns i UsedBy.
Tree `loadViewChildren` ima Columns, capability-gated Triggers, Indexes i
Statistics, pa UsedBy; Indexes i Statistics imaju OnView. Details podskup ne
sme postati complete raw sertifikat. Sacuvati taj UI i dati child-ready source
iz punog loadera, ili originalni fallback ako adapter nije verifikovan.

Procedure/Function host ima UsedBy-only listu kompatibilnu sa
`loadModuleChildren`; definitions/summary ostaju poseban Details posao.
ServerRole i cetiri ServerRole* tipa su kindLeaf: pet tabova i njihovi property
reads nisu child lista niti P/F. ServerRoles kolekcijski folder je drugaciji
slucaj i ostaje kandidat za jedan zajednicki ServerRoles read.

UsedBy vec cita `loadUsedByChildren`, pa objavljuje referentne objekte pre
date backfill-a. Raw zadrzava DependencyType, VIEW DEFINITION note i conn;
rows/backfill su consumer-local, a tree restoreFilters/filterChildren ostaju
isti kao legacy. Ovo je konkretizacija odeljaka 9 i 11, ne novi fallback izuzetak.

Pointeri: `detail_browser_object_pane.go:34-37`, `detail_browser_tabs.go:15-22`,
`explorer_objects.go:147-157`, `tree_node_kinds.go:153,216-219`,
`detail_browser_runs.go:130,396`, `detail_browser_server_roles.go:17`,
`detail_browser_dependencies.go:24`.

### Potpuna cache hook mapa za raw owner-e

Posle pet dodatnih review-ova ovo je mapa postojecih lifecycle regression
slucajeva, ne zahtev za novi acquire/release framework. Raw je obicno polje
postojecih result-a; delete/replace/clear i GC rade completed-data cleanup.

| Storage put na novom main-u | Raw ownership obaveza |
| --- | --- |
| cacheIfCurrent, `detail_browser_runs.go:243,249` | Raw pripada istom cached result-u; retryable/uncacheable grid nije automatski cached raw. |
| updateEmbeddedFilter, `detail_browser.go:311` | Postojeci delete uklanja stari result/raw; zasebni matching currentRaw takodje mora izgubiti eligibility. |
| invalidateWhere, `detail_browser.go:475,479-481,494` | Matching main/current/child slotovi ucestvuju u jednom data ili projection protokolu. |
| Forget, `detail_browser.go:555,558` | Postojeci delete owner/embedded slotova ostaje; retired owner nije reusable, pending waiter se zasebno detach-uje. |
| PurgeConn, `detail_browser.go:598,601-603` | Ukloniti main/child/current raw i aktivni posao prema captured conn, ne samo mutable owner-u. |
| Close, `detail_browser.go:196,207` | Browser detach/owned raw cleanup; Root clear childCache. App shutdown zasebno gasi coordinator/activeTrees; alias replacement ne gasi tree. |
| prepareObjectPane, `detail_browser_object_pane.go:288` | child.cache = db.childCache je alias istog storage-a, ne dodatni cache owner. |
| seedTableColumns, `detail_browser_object_pane.go:213,227` | Direct write ostaje u istom storage-u; raw samo uz complete/scope dokaz, ne samo seeded rows. |
| Embedded cacheIfCurrent preko istog alias-a | Isti result/raw i isti storage; nema drugog completed refcount-a ili owner index-a. |
| sharedColumns, `detail_browser_object_pane.go:107`, `detail_browser_runs.go:107,110` | Publisher nije cache; postojece reuse/failure/retry i filter scope ostaju, bez paralelnog Columns SDK read-a. |

Clear sharedColumns u Close/Invalidate je na `detail_browser.go:202,493`.
Known columns cache read je na `detail_browser_object_pane.go:95`.
Ova mapa dopunjuje 13B i daje enumerable insert/delete/clear regression slucajeve.

### Stale reload i cancellation

Pravi ObjectExplorer.Reload mora prvo invalidirati stari data source. Stale
drill koji dolazi posle te invalidacije ne radi novu invalidaciju, vec join/
reuse aktuelni source. detailsStale bool nije generation certificate.
UsedBy clear na `object_explorer.go:442` mora preziveti promenu Reload redosleda.
Group toggle predicate ne obuhvata devet stale-folder tipova.

Local tuikit source potvrdjuje ovaj redosled: TreeModel.Reload sinhrono
retire-uje potomke, postavi Loaded=false i pozove Load samo kada je Expanded.
OnRetire radi odmah, OnRelease tek pri Rebuild. Latest.Current poredi samo
token; Done otkazuje ctx bez promene tokena, a Abandon ga supersede-uje.
Zato se procena Current/Done radi na UI, dok worker moze proveravati sopstveni
ctx. Expired current token nije dozvola za novi SQL.

Pointeri u resolved tuikit-u: `controls\treemodel.go:388`,
`loop\latest.go:53,66,72,84,95`. To su verifikovani API-ji, ne novi API predlog.

Cancellation sada ima eksplicitne klase u 9/10/13: genuine producer abort sa
istim zivim source/tree tokenom radi jedan fallback; data invalidacija radi
novu generaciju/restart; committed cleanup koristi uspeh; mrtav request ne
pokrece SQL. Nikakav novi izuzetak ne ukida obavezni fallback.

Povucen je predlog da fallback dobije novi timeout/token posle isteka tree
konteksta: to bi prekrsilo ukupan budget. Fallback preuzima preostali originalni
tree ctx pre Done. Kad je tree deadline istekao, Loading se zavrsava standardnom
greskom. Ne mesati raniji producer timeout sa istekom consumer-a.

### Postojeci guard-i i novi test zahtevi

- `TestEveryNodeTypeIsWired`, `tree_node_wiring_test.go:135`: leaf tip nema
  child loader. Novi gateway koristi isti eligibility, ne poseban nepotpun spisak.
- `TestUsedByExplorerRefreshReusesFreshTree`,
  `explorer_dependencies_test.go:199`: sveza tree lista posle Refresh-a
  ne sme dobiti jos jedan stale drill read.
- `TestUsedByRefreshOpensNewReferenceFromLoadedEmptyFolder`,
  `explorer_dependencies_test.go:126`: validno prazna stara lista nije prepreka
  stvarnom fresh read-u posle invalidacije.
- `TestUsedByDetailsPublishesBeforeMetadataAndCancelsOnSelection`,
  `explorer_dependencies_test.go:400`: publication/backfill lifetime baseline.
- `TestViewIndexesFolderReadsTheView`, `view_indexes_test.go:25`, i
  `TestViewDetailsShowsDefinitionAndReturnedColumns`,
  `detail_browser_table_pane_test.go:3121`: postojeci odvojeni View guard-i.
  Dodati focused full-child parity test; ne proveravati samo Details podskup.
- `TestServerRoleDetailsUsesExistingSQLData`,
  `detail_browser_server_roles_test.go:106`, i Properties invalidacija na 295:
  leaf host SDK reuse i related-view pravila ostaju odvojena od listing P/F.

Verdict: retention, scope/pushdown i completion ugovori su primenljivi;
invalidation je primenljiv uz dopisani stale/drill/UsedBy protokol. All-type
coverage ostaje registry-based sa legacy fallback-om. Ovo nije verifikacija
implementiranog gateway-a ili novih fallback testova: oni jos nisu napisani.

## 15. Source reference

- `internal\tui\app_explorer_data.go:46,171`: tree worker i Details selekcija.
- `internal\tui\explorer_objects.go:26,77`: Tables loader i metadata mapiranje.
- `internal\tui\detail_browser_tables.go:374,397`: imena i originalni Table rezultat.
- `internal\tui\detail_browser_runs.go:530,628`: module metadata i fallback.
- `internal\tui\detail_browser_runs.go:290,350`: postojece Details routing/registry.
- `internal\tui\detail_browser_object_pane.go:28,44,68`:
  object summary/folder host i publisher/waiter primer.
- `internal\tui\detail_browser_logins.go:28,41`: datum/status stizu pre mapiranja.
- `internal\tui\explorer_security.go:24`: tree koristi login datum i disabled/system flags.
- `internal\tui\detail_browser_security.go:134`: Users vec prikazuje creation date.
- `internal\tui\detail_browser_group_schema.go:90,120`: raw listing pre schema counts.
- `internal\tui\detail_browser.go:121,282`: result objekti i Details cache.
- `internal\tui\explorer_filter.go:99,219,262`: filteri i nulti creation date.
- `internal\tui\tree_node.go` (`nodeData`, `key`): identitet i metadata node-a.
- `internal\tui\object_explorer.go:450`: instalacija childova.
- `internal\tui\explorer_object_ops.go:145`: akcija koristi odvojene Schema/Name.
- `internal\tui\explorer_tables_folders_test.go:23`: cold-click reprodukcija.
- `docs\db-rules.md:209`: tree i Details filteri ostaju autoritativni.
- Lokalni gosmo, `database.go:304,337`: Tables listing vec cita punu metadata.

## 16. Pet dodatnih strogih review-ova: objedinjena odluka

Pet nezavisnih fresh-context prolaza proverilo je minimalnost, lifecycle,
data parity, integraciju i implementacionu spremnost. Dodatni source follow-up
na integration prolazu korigovao je kontradiktorne scope/cancellation savete.
Ovo su design review-ovi, ne pet potvrda da buduci kod nema nijedan bug.

| Prolaz | Potvrdjen nalaz i resenje |
| --- | --- |
| 1. Minimalnost | Completed ready index/refcount nisu potrebni. Sidecar + direct cache/current lookup + GC su manji; pending coordination se ipak ne moze izbaciti. |
| 2. Lifecycle | Cached hit koristi originalni token/worker; detach je unconditional pre stale guard-a. Producer deadline i tree deadline su razliciti; raw nije vezan za final rich cache. |
| 3. Data parity | Adapter mora sacuvati SDK-derived label, puni data/shape i conn; Loaded virtualni tipovi su izuzetak. Unverified metadata/query slucaj ostaje legacy, ne obecanje male mapper izmene. |
| 4. Integracija | Invalidation/write/Properties batch i projection handoff idu uz prvi enabled provider. Data invalidacija ne salje stari waiter u fallback; Active tree registration traje kroz fallback. |
| 5. Spremnost | Jedna izabrana arhitektura i atomicke faze su sada u 1. P broji start, ne join; svaki primary ima fixture; testovi nisu zamenjeni opstom coverage tvrdnjom. |

### Precizirani adapteri i granice

Labels se capture-uju iz SDK objekta u source redosledu, koristeci originalne
tree label helpere. Columns/Indexes/Triggers/PlanGuides/UDDT mogu imati
dekoracije kojih nema u Name celiji ili nodeData. Index uniqueness moze biti
potreban label helperu i kada nije nodeData field. Ne rekonstruisati ga iz
grida, sortiranih rows ili ogranicenog DTO-ja.
Konkretni helper pointeri: columnLabel, indexNodeLabel, disabledLabel,
tableLabel i postojece UDDT base/nullability mapiranje u tree loaderima.

Tables/Views/Procedures/Logins imaju vec dokazani metadata-mapper posao iz 6.
Za XMLSchemaCollections/Rules/Defaults/Assemblies/PlanGuides/UDTT i ostale
predlozene porodice source/SDK field i filterProps parity mora biti potvrden
pre registry entry-ja. Nije potvrdjeno da su sve to izmene od 1-4 linije.
Database listing moze traziti dodatna AG-state citanja za originalne labels:
dok provider nema sve source inputs, koristiti originalni loader.

Fresh materializovani node dobija resolved conn. Raw moze nositi captured
scope conn umesto ponavljanja u svakom record-u, ali installed node/snapshot
ne sme ostati nil: snapshot odbacuje Parent. Paritet poredi labels, full
normalizovani data i shape, ne samo key i ne tolerise izgubljeno poreklo.

Columns lookup mora pronaci stvarni embedded twin kroz embeddedFolders i
proveriti puni source scope; pointer/nodeKey sami nisu dovoljni. Existing
tableColumns/sharedColumns put ostaje, bez nove paralelne iste SDK kolekcije.

### Tacna integration mesta za implementaciju

Pored Reload/batchInvalidations/stale drill iz 13-14, source review je identifikovao
write/Properties granice: PropDialog.saved/onSaved, new-object success callback,
delete/rename/Move-to-Schema after callback, index action i reloadDetailSource.
One prvo stale/drop-uju sve matching source-e u istoj batch operaciji.
ReloadFolders hit/bool se razresava odmah; samo tree acquire ceka dedup queue
na kraju batch-a. Ne naknadno invalidirati fresh producer niti menjati after()
bool ugovor iz reloadDetailSource.

Source pointeri: `prop_apply.go` (PropDialog.saved), `prop_dialog.go:158-166`,
`new_object_dialog.go:244`, `explorer_object_actions.go:333,414,551-557`,
`explorer_index_actions.go:179`, `detail_browser_ops.go:130-145`,
`object_explorer.go:245-269,409-443`. Linije su navigacija; simbol je autoritet.
Ovo je usko povezivanje postojecih callback-a, ne prepisivanje njihove SQL logike.

### Saveti koji nisu prihvaceni

- Odloziti cold in-flight join ili prihvatiti dupli listing: krsi osnovni
  scenario i P=1/F=0, nije minimalna implementacija istog zahteva.
- Dozvoliti re-read pri group toggle-u ili gubitak raw zbog aggregate greske:
  retention/projection ugovori ostaju obavezni.
- Izbaciti supported tree-first primary: expand bez Details mora raditi kroz
  isti gateway, ne zahtevati promenu selekcije.
- Source/filter porediti po pointer-u ili installed conn tolerisati kao nil:
  copied criteria i connection instance/stamp ostaju obavezni.
- Skipovati gateway za sve staticne hostove: legacy-direct je dozvoljen
  route unutar gateway-a; Loaded virtualni no-loader tipovi samo redisplay-uju.
- Worker ctx sam tumaciti kao dovoljan quit/source guard: UI proverava
  source/Latest/shutdown, a App shutdown otkazuje tree load i tokom fallback-a.
- Completed index/cache refcounts i dodatni mutex: direct lookup/GC i UI-only
  active bookkeeping zadovoljavaju isti ugovor sa manje promena.

### Zavrsna acceptance pravila

Primarni registry entry zahteva fixture u parity testu; fallback-default
ostaje za svaki realni child loader koji nije verifikovan. Staticni routing
test ne dokazuje SQL ustedu. Full test matrica iz 10/13 ostaje, ukljucujuci
same-schema/name identitet, final cache hit, partial publication, invalidaciju,
permission/cancel failure i fallback na originalnom budget-u.

Negative kontrole moraju oboriti odgovarajuci focused test: iskljucen fallback,
Details ctx umesto tree ctx, drugi BeginTimeout, uklonjen seq/source/shutdown
guard, cache reuse pre data invalidacije, producer vezan samo za Details
selekciju, izgubljen raw pri aggregates ili projection toggle-u.

Plan je minimalno objedinjeno definisan u 1 i detaljno ogranicen u 13.
Code implementation, novo pisanje testova i realni live timing ostaju buduci
koraci. Nema automatskog commita, SDK refactor-a ili dodatne scope ekspanzije.

## 17. Jos pet strogih review-ova: zatvorene plan nedorecenosti

Ovih pet novih fresh-context prolaza proverilo je isti main `28fa9d64`.
Cetiri pocetna izvestaja trazila su plan dopune, jedan nije nasao novi blocker.
Source follow-up razdvojio je stvarne rupe od vec planiranih promena i
nepotvrdjenih tvrdnji. Dopune su unete u 1/10/13/16; nisu produkcione popravke.

| Prolaz | Potvrdjena dopuna plana |
| --- | --- |
| 1. Scope/eligibility | Opaque retired stamp i all-phase activeTrees; full-parent coverage pre schema narrowing; canonical real ancestor liveness. |
| 2. Lifetime | Ready/canceling/retired join eligibility; same-currentRaw capture pre supersede; exact attach handle i UI publication handoff bez ghost result-a. |
| 3. Generic parity | Nema novog potvrdjenog blocker-a. Originalni lazy node-ovi nemaju preloaded Children van derived grouping-a; eksplicitni Tables gating/graph-label fixture. |
| 4. Integracija | ReloadFolders bool ostaje immediate; finite dedup tree queue u postojecem batch-u; svi rich-cache readeri i embedded Forget/closed-child cleanup. |
| 5. Test spremnost | P/F/L observation mesta, A/B source discriminator, kontrolisan materialization/fallback gate i ready-cancel branch test bez slucajnog select ishoda. |

### Najvaznija ispravka integracije

Opaque delete after() koristi reloadDetailSource i njegov ReloadFolders bool.
Zato nije dovoljno reci "premesti ReloadFolders na kraj": hit/bool mora ostati
odmah, samo tree acquire se odlaze. Batch queue nije nova trajna registry mapa:
postoji samo do outermost flush-a. Explicit Reload i retired active-load restart
se spajaju po zivom node/token identitetu; flush ne radi drugi source drop.
Naknadni invalidatori ne mogu ubiti fresh producer jer ga jos nema.

Listing je default invalidacija. Samo dokazani staleObjectSummary je rich-only:
reorganize u `explorer_index_actions.go:195` i `index_props.go:548` osvezava
counts/sizes/owner summary bez retire-a listinga. Mesoviti staleMaintenanceDetails
ostaje konzervativno listing; nije dokazan kao rich-only za sve index/statistics
grane. Group toggle je zasebna projection operacija, ne InvalidateWhere data drop.

### Precizna vlasnicka i completion pravila

Cached materialization/fallback su active tree faze i bez SDK producer-a.
Njihova registracija je autoritet za captured token/stamp; sama scope jednakost
ne dozvoljava staroj generaciji da se instalira. Pending publication ostaje
registrovan do UI handoff-a, a odsutna/retired registracija odbacuje callback.
Novi completed owner index ili epoch mapa nisu potrebni.

Pending source sa vec proslog bounded deadline-a nije joinable, cak i pre
isporuke ctx cancellation-a. Ready committed uspeh ima prioritet samo dok
njegov stamp nije retired. Source done closure je success commit granica;
late SDK success posle stvarnog deadline-a ne postaje eligible raw/cache.
Producer je jedini closer, bez dodatnog sync.Once ili UI close(done).

Main Details panel je u produkciji nonclosable; close/recreate leak nije
potvrdjen produkcioni scenario. Ipak granice moraju biti jasne: Browser.Close
oslobadja njegove reference, ne tree potrosace. App.quit/Run teardown/disconnect
otkazuju odgovarajuce App-owned registracije, i to pre wake shutdown-a.

### Deterministicka acceptance dopuna

Test seam su private provider/legacy/materialize function wrapper-i u istom
helperu ili postojece test injection tacke, ne novi metrics framework.
Legacy wrapper posmatra stvarni App.fetchChildren call site; childLoaders
wrapper ne razlikuje tree i Details primitive. L matcheri su provider-specific
SDK listing tekst, odvojeni od database/catalog/aggregate SQL-a.

| Gate / fixture | Odgovarajuci discriminator |
| --- | --- |
| Cached materialization, pa data invalidate/F5, pa release | Stari stamp nikada ne SetChildren; jedan fresh read. Sa prethodnim A read-om ukupno P=2/L=2, fresh rezultat B. |
| Legacy fallback blocked na captured ctx, pa invalidate | Stari ctx canceled, jedan novi token/acquire, nema old-source fallback/install. |
| Zero-waiter cancel, SDK jos drain-uje, pa novi load | Novi producer; canceled entry nije joinable. Stari late outcome ne pravi raw/cache. |
| Raw-ready, aggregates blocked, same-node reselect | P=1/L=1; currentRaw rebind bez novog listinga. Different-node izbor ne zadrzava stari currentRaw. |
| Preclosed done + canceled producer, direktan post-cancel decision helper | Ready success wins; uklonjena done recheck grana mora oboriti test. Ne oslanjati se na slucajan select izbor. |
| Context-ignoring SDK iza producer deadline-a | Jedan F na zivom tree budget-u; late response ne menja tree/Details/cache. |
| Saved/delete/rename/move sa vise matching invalidacija | Event log: drop-all, jedan fresh Begin/acquire, pa Details join; stale drill dodaje 0 P/L. |
| Full-parent group raw nasuprot narrowed rows | Full sidecar daje obe schema liste bez SDK; narrowed-only slot ne kvalifikuje folder reuse. |
| Raw-only child cache, pa reselect/Columns rejoin | Rich reader ne prikazuje nil/stare rows; eligible typed Columns source i sharedColumns ne dupliraju read. |
| Retire embedded owner usred batch-a | Exact stari handle detached; closed child ne refetch-uje. Fresh twin/producer ostaje ziv. |
| App shutdown tokom publication/fallback | Registracije/queue odmah prazni; ctx canceled; nema kasnog insert-a ili novog SDK dispatch-a. Browser-only Close ne prekida tree. |

Existing slow-tree repro ostaje forced-legacy test. Novi primary test ne koristi
njegov tree-context marker kao dokaz P/F; producer SDK ctx ima drugo vlasnistvo.
Negative kontrole ciljaju stvarnu decision granu, ne samo samostalni helper
koji bi ostao zelen kada njegov produkcioni poziv nestane.

### Source pointeri i povucene tvrdnje

Aktuelne granice su `app_explorer_data.go:46-80`,
`detail_browser_runs.go:243-249,626-650`, `detail_browser_drill.go:242-257`,
`detail_browser.go:508-566`, `detail_browser_object_pane.go:95-107,213-227`,
`object_explorer.go:125-135,431-439`, `detail_browser_group_schema.go:33-44`,
`detail_browser_tables.go:97-154`, `app.go:204,551`,
`app_panel_close.go:72-82` i `app_show_panels.go:28`.

Povuceni su zahtevi za per-scope epoch mapom, zabranom full-parent group sidecar-a
samo zbog owner kind-a i dodatnim sync.Once. Producer panic closure je vec u
11J, ne nov blocker. OnRetire vec odmah poziva Forget; navodni real-tree
retire/Rebuild prozor nije potvrdjen. Mid-batch embedded browser creation je
spekulativan; destruction/Close kroz retirement jeste source-confirmed.

Ostaje ista minimalna arhitektura, sa konkretnije definisanim handoff i batch
granicama. Svaki enabled provider mora proci svoja parity/fallback/lifecycle
pravila; ovi review-ovi ne dokazuju da nenapisani kod vec ispunjava testove.
