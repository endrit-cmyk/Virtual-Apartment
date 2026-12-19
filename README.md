# Virtual Apartment Explorer (WebXR Real Estate ArchViz)

Aplikacion WebXR ku një blerës i mundshëm ec nëpër një banesë në shkallë reale 1:1 dhe e personalizon atë në kohë reale: ngjyra të mureve, dyshemeve, mobiljeve, modele të reja mobiljesh, stile të gatshme dhe ora e ditës. Projekt semestral për lëndën VR/AR.

- **Moduli XR:** Realitet Virtual (WebXR)
- **Pajisja kryesore:** Meta Quest (Meta Browser), me alternativë të plotë në laptop (tastierë dhe mi)
- **Teknologjia:** HTML5, JavaScript, [A-Frame](https://aframe.io) 1.7.0 (mbi three.js)
- **Link i drejtpërdrejtë (HTTPS):** https://endrit-cmyk.github.io/Virtual-Apartment/
- **Autori:** Endrit Asllani 

---

## Si ta hapësh

**Në laptop (mënyra më e thjeshtë):** hap linkun e mësipërm në Chrome ose Edge dhe shtyp "Hyr në banesë".

**Në Meta Quest:** hap të njëjtin link HTTPS në Meta Browser dhe shtyp ikonën VR poshtë djathtas. WebXR kërkon HTTPS, ndaj linku i GitHub Pages punon pa asnjë ndryshim.

**Lokalisht:** hap folderin në VS Code dhe nise me *Live Server* (`index.html` nuk hapet saktë me dy klik, sepse ngarkon skedarë `.glb`).

**Pa syze:** extension-i [Immersive Web Emulator](https://developers.meta.com/horizon/blog/webxr-development-immersive-web-emulator/) simulon kontrollerët dhe duart në shfletues.

### Kontrollet

| Hyrja | Veprimi |
|---|---|
| **Laptop:** W A S D / miu | Lëviz / shiko përreth |
| Klik i majtë | Shtyp butonat (paneli 2D ose menyja 3D) |
| Klik i djathtë mbi mur, dysheme ose objekt | Menyja vetëm për atë sipërfaqe |
| M | Menyja e plotë 3D |
| E | Hap / mbyll derën kryesore (kur je afër) |
| H | Hijet e buta ndezur / fikur |
| R | Kthehu te hyrja |
| P | Statistika (trekëndësha, madhësia e skedarit, FPS, draw calls) |
| **Quest:** thumbstick i majtë | Lëviz |
| Thumbstick i djathtë | Rrotullim me hapa 30° |
| Trigger mbi mur/dysheme/objekt | Hap menynë e tij; mbi buton e shtyp |
| A / X | Menyja e plotë 3D |
| B / Y | Hap / mbyll derën |
| **Duart:** pinch (gishti i madh + treguesi) | Shtyp butonin që shikon; mbi mur/dysheme hap menynë e tij |

### Struktura e projektit

```
├── index.html          # i gjithë kodi (HTML, CSS, JavaScript)
├── models/
│   ├── 2bhk-apartment-3d-model.glb
│   └── furniture/      # sofa-1.glb, table-1.glb, table-2.glb, bed-1.glb, wardrobe-1.glb, ...
├── sounds/             # door-open.ogg, door-close.ogg (ose .mp3/.wav)
├── screenshots/        # pamje ekrani për raportin
└── README.md
```


---

# RAPORTI

## 1. Qëllimi dhe përdoruesit

**Problemi.** Kur blen një banesë, shpesh ende në ndërtim, klienti shikon vetëm plane 2D dhe foto. Është e vështirë të kuptosh madhësinë e dhomave, dritën dhe si do të duket me materiale të tjera. Ndryshimet pas ndërtimit kushtojnë.

**Zgjidhja.** Një vizitë virtuale 1:1, ku përdoruesi ec brenda banesës dhe ndryshon materialet vetë, e sheh rezultatin menjëherë dhe në fund ruan zgjedhjet e tij.

**Përdoruesit.**
- Blerësi i mundshëm, që nuk ka përvojë me VR. Për të, ndërfaqja duhet të jetë e vetëshpjegueshme (ekrani fillestar, etiketa "Hap derën" afër derës, menyja kontekstuale).
- Agjenti i shitjes ose arkitekti, që e përdor si mjet prezantimi, shpesh në laptop në një takim. Prandaj stilet e gatshme (Modern, Skandinav, Klasik) tregojnë tri ambiente me një klik.

**Rrjedha e përvojës (MVP).**
1. **ENTER:** hapet faqja, ngarkohet banesa, shfaqet ekrani fillestar dhe përdoruesi hyn te dera e hyrjes.
2. **INTERACT:** ecën, hap derën, ndryshon ngjyra, modele mobiljesh, stilin dhe orën e ditës. Ndryshimet janë të animuara.
3. **COMPLETE:** shtyp "Konfirmo Dizajnin"; shfaqet përmbledhja "Dizajni juaj u ruajt" dhe zgjedhjet ruhen në shfletues dhe rikthehen herën tjetër.

## 2. Dizajni dhe XR

Si u zbatuan konceptet e kërkuara nga profesori:

**Hapësira dhe shkalla.** Modeli përdoret në shkallë 1:1 (1 njësi = 1 metër). Lartësia e syve është 1.6 m në laptop; në VR e jep vetë pajisja (me një rezervë nëse emulatori jep lartësi afër 0). Shpejtësia e ecjes në laptop është 2.2 m/s. Dyert, tavolinat dhe dhomat janë në përmasat reale të modelit, ndaj përdoruesi e vlerëson hapësirën vërtet.

**Perceptimi.** Drita e ngrohtë e diellit me hije të buta, drita qiellore dhe mjedisi jashtë dritareve (qiell, bar, pemë, ndërtesa larg) i japin thellësi; pa to pamja ishte e rrafshët. Ora e ditës (Ditë/Perëndim) ndërron dritën dhe ngjyrat e qiellit. Tingulli (jo hapësinor, luhet njëlloj kudo): hapja e derës ka tingull "gërvishtës" dhe mbyllja një "bam" kur dera mbyllet plotësisht. Mbyllja e derës bllokon kalimin (kolizion).

**Hyrja dhe ndjekja (input & tracking).** Tri mënyra hyrjeje me të njëjtën logjikë:
- tastierë dhe mi në laptop;
- kontrollerët e Meta Quest (rreze lazer, thumbstick, butonat A/X/B/Y);
- ndjekja e duarve me pinch (gisht i madh + tregues).

Nga këto, **ndjekja e duarve nuk është testuar në pajisje reale**. Është testuar vetëm logjika në emulator e cila ka funksionuar.

**Ndërveprimi dhe UX.** Ideja kryesore: *menyja kontekstuale*. Kur shikon një mur, dysheme ose objekt dhe bën klik të djathtë (ose trigger/pinch në VR), hapet menyja vetëm për atë sipërfaqe, p.sh. "Muret". Kjo e shmang menynë e madhe, që në VR është e lodhshme. Veçoritë e tjera:
- paneli 2D fshihet në VR dhe zëvendësohet me menynë 3D me faqe (4 opsione për faqe);
- etiketa "Hap derën" shfaqet vetëm brenda 2.6 m nga dera;
- një këshillë 10 sekondëshe kur hyn në VR;
- rrotullimi është me hapa 30°, jo i vazhdueshëm, për të ulur rrezikun e të përzierave;
- ekran fillestar me udhëzime dhe buton "Hyr në banesë".

**Aseti dhe performanca.** Modeli i banesës ka 2,472 trekëndësha, 50 mesh dhe 16 materiale, por 16 tekstura 2048×2048 (skedar 11.9 MB). Gjeometria është shumë e lehtë; kostoja kryesore është kujtesa e teksturave. Tekstura nuk u zvogëluan. Për të mbrojtur FPS në Quest:
- hijet fiken automatikisht në VR;
- pemët dhe ndërtesat janë `InstancedMesh` (vetëm disa draw calls);
- animacionet shkojnë përmes ciklit të A-Frame (`requestAnimationFrame` nuk punon në sesion VR).

Pika **P** në laptop shfaq numrat aktualë:

| Matja | Vlera |
|---|---|
| Trekëndësha në model | 2,472 |
| Mesh-e / materiale / tekstura | 50 / 16 / 16 |
| Madhësia e `.glb` | 11.9 MB |
| FPS në laptop, hijet ndezur | SHTO NGA TASTI P |
| FPS në laptop, hijet fikur | SHTO NGA TASTI P |
| Draw calls | SHTO NGA TASTI P |

**Etika dhe konteksti.**
- *Privatësia:* zgjedhjet ruhen vetëm në shfletuesin e përdoruesit (`localStorage`); asnjë e dhënë nuk dërgohet diku.
- *Komoditeti:* rrotullim me hapa, shkallë reale, kolizion me muret që të mos kalohet nëpër to.
- *Qasshmëria:* kushdo pa syze VR mund ta përdorë në laptop.
- *Përfaqësimi:* banesa është një model i përgjithshëm; materialet e ekranit nuk përfaqësojnë saktë ngjyrat e vërteta dhe nuk bëhen premtime për një banesë reale.
- *Licencat:* të gjithë asetet e jashtëm kanë licencë të lirë (CC0 ose MIT), të renditura më poshtë.

## 3. Implementimi

**Arkitektura.** Një skedar `index.html` me A-Frame 1.7.0 (WebXR i integruar, mbi three.js). Logjika ndahet në komponente A-Frame dhe funksione:

| Pjesa | Roli |
|---|---|
| `desktop-controls` | Lëvizja W A S D (pa varësi të jashtme) |
| `wall-collision`, `door-collision` | Rreze horizontale në 1.0 m; rrëshqet përgjatë mureve; dera e mbyllur bllokon |
| `vr-locomotion` | Thumbstick + rrotullim me hapa 30° |
| `ui-loop` | Çdo ~80 ms: etiketa e derës, pika e shikimit, ngjyrosja kur shikon buton |
| `tween-runner` | Animacionet e ngjyrave, derës, ditës/perëndimit |
| `rrect` | Komponent i imi për panele me kënde të rrumbullakëta (`THREE.ShapeGeometry`) |

**Vendimet kryesore teknike.**

1. *Grupet e materialeve nga emrat.* Modeli është një `.glb` i gatshëm, jo i imi. Pasi lexova emrat e vërtetë të mesh-eve dhe materialeve në skedar (me Python/Node), shkruajta shprehje të rregullta (`GROUPS`) që i ndajnë në grupe: mure, parket, pllaka kuzhine, pllaka banjo, tarracë, divan etj. Çdo mesh merr një klon të materialit, ndaj ndryshon vetëm ky mesh. Ngjyra shumëzohet me teksturën (ngjyra origjinale është e bardhë).
2. *Dyert e brendshme janë një mesh i vetëm.* Gjashtë dyert janë bashkuar në një mesh, ndaj ato ngjyrosen së bashku; dera e hyrjes (`Front door leaf`) është mesh i veçantë dhe përdoret për animacion.
3. *Dera me pivot.* Dera rrotullohet rreth menteshës me një pivot të krijuar në kod; tingulli luhet në fillim të hapjes dhe në fund të mbylljes.
4. *Ndërrimi i mobiljeve.* Disa objekte të të njëjtit lloj janë bashkuar në një mesh (2 tavolina, 2 shtretër, 2 dollapë). Funksioni `clusterFurniture` i lidh kulmet (me tolerancë 1 mm), gjen kutitë dhe grupon ato që prekin njëra-tjetrën; kështu ndahen instancat. Pastaj `placeInstance` orienton modelin e ri (me kufi deformimi 1.5×) dhe e vendos në vendin e të vjetrit. Opsioni "Përzierje" vendos modele të ndryshme në instanca të ndryshme.
5. *Stilet.* `STYLES` është një tabelë që thërret `selectChoice` për shumë grupe njëherësh. Kur ndryshon një opsion pas stilit, stili nuk shfaqet më i zgjedhur.
6. *Një listë `OPTIONS` ushqen gjithçka:* panelin 2D, menynë 3D dhe përmbledhjen. Shtimi i një opsioni të ri kërkon vetëm një rresht.
7. *Ndriçimi dhe mjedisi.* Dritë ambient + hemisferë + diell me hije (`pcfsoft`, 2048 px). Toka, qielli me gradient (ngjyra në kulme), mjegulla, pemët dhe ndërtesat krijohen në kod dhe pozicionohen nga kutia kufizuese e modelit.
8. *Menyja moderne 3D.* Komponenti `rrect` bën panele dhe butona-kapsula; butoni mban unazë të bardhë kur është zgjedhur. Rrezja e lazerit lidhet me butonin edhe kur ndeshet me unazën.

**Kontributi im, aseti i jashtëm dhe mjetet.**

| Pjesa | Origjina |
|---|---|
| Modeli 3D i banesës | I jashtëm (Innerscene, CC0) |
| Modelet e mobiljeve | I jashtëm (Kenney Furniture Kit, CC0) |
| Tingujt e derës | I jashtëm (qubodup, OpenGameArt, CC0) |
| A-Frame / three.js | Biblioteka (MIT) |
| Gjithë kodi i aplikacionit: logjika, UI, hyrjet, kolizioni, ndriçimi, mjedisi 
| Zgjedhja e idesë, mënyra e ndërveprimit (menyja kontekstuale), zgjedhja e modeleve, testimi 

**Zbulim i përdorimit të AI.** Kodi është zhvilluar me ndihmën e Claude për shkrim sa më të mirë dhe të strukturuar në mënyr të sa më të mirë kodi.Unë e specifikova idenë dhe kërkesat, zgjodha modelet, testova aplikacionin në shfletues dhe emulator dhe raportova gabimet që u rregulluan po ashtu me pjesën e mënys për ndërrimin e mobiljeve,murve etj.

## 4. Kufizimet

- **Nuk është testuar në Quest real.** Testimi u bë në laptop (Edge, Live Server) dhe në Immersive Web Emulator. Ndjekja e duarve (pinch) nuk është verifikuar në pajisje fizike; FPS në Quest nuk është matur.
- **Drejtimi i menysë kontekstuale vjen nga shikimi i kokës,** jo nga gishti.
- **Kolizioni është përafrues:** një rreze horizontale, jo fizikë e plotë. Objekte të ulëta nuk bllokojnë.
- **Teksturat 2048×2048 (16 skedarë)** nuk u zvogëluan; për pajisje të dobëta kjo është pika e parë për optimizim. Vlerësimi im (jo matje) është se zënë rreth 360 MB në GPU.
- **Modeli është i thjeshtë** (kuti), ndaj mobiljet duken të blloqeta; modelet Kenney janë gjithashtu stilizuar.
- **Mjedisi jashtë është i përgjithshëm,** jo vendi real i banesës. Intensitetet e dritës u rregulluan pa pajisje, dhe mund të kenë nevojë për rregullim në Quest.
- Logjika e derës varet nga emrat e mesh-eve në model; një model tjetër kërkon përshtatje të `GROUPS` dhe `initEntranceDoor`.
- Ndryshimi i ngjyrës ndryshon shumëzimin e teksturës, ndaj ngjyra e shfaqur nuk është saktësisht ngjyra e materialit real.

## 5. Reflektimi

**Çfarë funksionoi mirë.**
- Menyja kontekstuale është më e natyrshme se një menu e madhe, sidomos në VR.
- Një listë e vetme `OPTIONS` e bëri shtimin e opsioneve të shpejtë.
- Leximi i modelit para se të shkruaj kodin (emrat e mesh-eve, gjeometria) shmangu supozime të gabuara. Disa grupe të para ishin të gabuara dhe u zbuluan vetëm kështu (p.sh. parketi ndryshonte edhe dyshemetë e banjës).

**Çfarë më mësoi.**
- Në VR vlen "më pak është më mirë": çdo panel i madh e lodh përdoruesin.
- Asetet e gatshme kursejnë kohë, por kushtojnë: duhet të përshtatësh kodin me strukturën e tyre (mobiljet e bashkuara në një mesh).
- Nuk mund të vërtetosh gjithçka pa pajisje; 

**Çfarë do të bëja më pas.**
- Testim me përdorues dhe me Quest real; matje FPS.
- Zvogëlim i teksturave (KTX2/WebP) dhe ulje e draw calls.
- Zgjedhje e mobiljeve me teleportim dhe vendosje nga përdoruesi.
- Krahasim "para dhe pas" dhe ndarje e dizajnit me link.
- Model më i detajuar i banesës.

---

## Kredite dhe licenca

| Elementi | Burimi | Licenca |
|---|---|---|
| A-Frame 1.7.0 (përfshin three.js) | https://aframe.io | MIT |
| Modeli 3D `2bhk-apartment-3d-model.glb` | Innerscene Corp (innerscene.com), siç thuhet në metadatat e skedarit. Shkarkuar nga: SHTO KËTU FAQEN E SHKARKIMIT | CC0 1.0 |
| Modelet e mobiljeve në `models/furniture/` | Furniture Kit, Kenney (https://kenney.nl/assets/furniture-kit) | CC0 |
| Tingujt e derës në `sounds/` | "Door Open, Door Close Set", qubodup, OpenGameArt (https://opengameart.org) | CC0 |

## Referenca

- A-Frame, dokumentacioni 1.7.0: https://aframe.io/docs/1.7.0/
- three.js, dokumentacioni: https://threejs.org/docs/
- W3C, *WebXR Device API*: https://www.w3.org/TR/webxr/
- Meta, *Immersive Web Emulator*: https://developers.meta.com/horizon/blog/webxr-development-immersive-web-emulator/
- Kenney, *Furniture Kit*: https://kenney.nl/assets/furniture-kit
- Slides e lëndës VR/AR (kërkesat e projektit)