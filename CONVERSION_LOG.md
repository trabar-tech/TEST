# CONVERSION_LOG.md — The Moe Order (AoH2 / Loji Dex)

Anime-submod conversion tracker for the TNO port. Each converted general gets one row.
All 261/261 indexed country folders (`1,664` officers), `_generic/` (`60` regional fallback portraits across `6` pools of `10`), and `AZH/` (`3` portraits) are 100% `300×400` RGB `.jpg` portraits (`1,727` total portraits).

## Conventions (confirmed by Phase 1 audit)

- **Source of truth:** `index.txt` — header `# tag;country;generals`, then `TAG;Country Name;count` (261 tags, 1,664 country officers).
- **`[civtag]/generals.txt`** — header `# id;name;type (G = general, FM = field marshal);skill;attack;defense;planning;logistics;portrait;traits (|)`, then one 10-field `;`-separated line per general. LF line endings, UTF-8, no BOM. `FM` rows first, then `G`. `id` = `TAG_SanitizedName` (diacritics stripped, spaces → `_`; case inconsistent in legacy files). `portrait` = filename only, normally `id.jpg` in the same folder. `traits` = `|`-separated, may be empty (trailing `;`). Stats are integers 1–9 (observed avg ≈ 2.3–2.7).
- **`[civtag]/names.txt`** — 2 lines: line 1 = space-separated first names, line 2 = space-separated last names (random-name pools, not per-general). Anime conversion replaces these pools with anime first/last names.
- **Portraits:** 1,383 `.jpg` total. Two sizes exist: `78×105` (1,206 files, ratio 0.743) and `300×400` (177 files, exact 3:4). **New portraits must be `300×400`, strict 3:4, `.jpg`.** Filename convention: `[civtag]_[sanitized_character_name].jpg`, matching the `portrait` column.
- **Valid traits (84):** Adaptable, Aggressive Assaulter, Air Assault, Ambusher, Amphibious, Anti-Communist, Anti-Fascist, Arg Aramburista, Arg Azul, Arg Colorado, Armor Officer, Bande Leader, Bearer of Artillery, Brilliant Strategist, Camouflage Expert, Career Officer, Cautious, Cavalry Expert, Cavalry Leader, Cavalry Officer, Charismatic, Combined Arms Expert, Commando, Communist Vanguard, Defensive Doctrine, Desert Fox, Engineer, Engineer Officer, Expert Delegator, Fascist Vanguard, Fast Planner, Fortress Buster, Guerilla Fighter, Guerrilla Fighter, Guerrilla Veteran, Harsh Leader, Head of Government, Hidden Sympathies, Hill Fighter, Improvisation Expert, Infantry Expert, Infantry Leader, Infantry Officer, Inflexible Strategist, Invader, Irregulars Officer, Jungle Rat, Logistics Wizard, Long in the Tooth, Media Personality, Mercenary, Military High Command, Mountaineer, Naval Liaison, Offensive Doctrine, Old Guard, Old Man, Organization First, Organizer, Panzer Expert, Panzer Leader, Panzer Officer, Panzer Savant, Partisan Commander, Politically Connected, Politically Shunned, Ranger, Reckless, Retired, Scavenger, Security Minister, Skilled Staffer, Skirmisher, Special Forces Leader, Substance Abuser, Substance Addict, Swamp Fox, Thorough Planner, Trickster, Unyielding Defender, Urban Assault Specialist, Veteran of the Revolution, War Hero, Winter Specialist.
- **Known anomalies:** `OST/generals.txt` mixes `JST_`/`MST_`/`DST_` id prefixes; `SAA` duplicates the `GER` roster under `SAA_` ids; ~50 generals have empty `portrait` (ALG, CHL, CLC, CLD, CLL, COL, DOM, INS, MAN, SLO); `AZH/` has 3 orphan `.jpg` but no `generals.txt`; root `names.txt` is Malay (mismatched with SAB's Russian roster).
- **Already anime (skip — 52 pre-existing folders AAA..GUY):** AAA, AAC, AAG, AAO, ADL, ADY, AGS, ALT, AMR, ANC, ANG, APF, ARG, ARM, AST, AUS, AYR, BKF, BRD, BRY, BSQ, CAF, CAL, CAN, CAO, CFS, CHD, CHI, CHT, CNT, COG, CTL, CUB, CZE, DEN, DRL, DSG, DSH, FAV, FGB, FGR, FHH, FIN, FPG, FSP, FZL, GAB, GAL, GAN, GNB, GUX, GUY.

## Batch plan

| Batch | Tags | Generals | Rationale |
|-------|------|----------|-----------|
| 1 (done) | ALB, SCO, JAP, MAN | 2 + 10 + 14 + 10 = 36 | ALB pilots the pipeline (smallest real-life roster); SCO maps to Fate/Arthurian pool; JAP is the core military-anime nation (GuP/KanColle/Azur Lane/Strike Witches); MAN tests cross-cultural matching (Gate/Youjo Senki/86). |
| 2 (done) | NOR, HOL, KAZ, KYR | 3 + 4 + 5 + 4 = 16 | NOR/HOL (Northern Europe) map to Strike Witches 501st pool; KAZ/KYR (Soviet Central Asia) map to GuP Pravda pool. DEN/CAN skipped (already anime: Vinland Saga / Scott Pilgrim). |
| 3 (done) | TRK, UZB, TAR, MAG | 4 + 2 + 2 + 4 = 12 | Soviet continuation — TRK/UZB/TAR/MAG map to Azur Lane Northern Parliament pool. CUB skipped (already anime: One Piece). |
| 4 (done) | IRE, FRS | 4 + 5 = 9 | Western Europe — IRE maps to Fate Ulster/Fenian Cycle pool; FRS maps to Fate French Servants pool (and fixes legacy `FRA_` id prefix to `FRS_`). BHU skipped (no folder). |
| 5 (done) | FRD, FRV, ALG | 3 + 3 + 4 = 10 | French continuation — FRD (Resistance) maps to Fate Monte Cristo / Paladins; FRV (Revolutionaries) maps to GuP BC Freedom Third Estate + Fate French Revolution; ALG (French Algeria) maps to GuP BC Freedom / Azur Lane Vichya / Fate Paladins and fixes 4 missing portraits. FGR skipped (already GuP Ruka Oshida); Azur Lane Iris Libre saved for FFR (13). |
| 6 (done) | POL, SLO, GGN | 5 + 4 + 5 = 14 | Central Europe — POL (Polish Home Army) maps to GuP Bonple + Arknights Kazimierz Nearl knights; SLO (Slovakia) maps to Schwarzesmarken 666th Squadron and fixes 1 missing portrait; GGN (Generalgouvernement) maps to Azur Lane Iron Blood secondary cruisers/carrier (saving flagship battleships for GER). |
| 7 (done) | FFR | 13 | Free France — completes the French sphere (with FRS, FRD, FRV, ALG, FGR) using Azur Lane Iris Libre & Vichya Dominion capital ships/cruisers/destroyers/submarines. |
| 8 (done) | FSR, SPR | 4 + 6 = 10 | Spain — FSR (Kingdom of Spain) maps to GuP Blue Division + Arknights Kingdom of Iberia; SPR (Spanish Republic) maps to Arknights Iberia operators. BSQ, CNT, GAL skipped (already anime). |
| 9 (done) | TBA, RPP, PPR | 5 + 6 + 6 = 17 | Iberia & Portugal — TBA (Asturian Socialist Republic) maps to One Piece Revolutionary Army (matching One Piece Dressrosa in ADL/GAL); RPP (Portuguese Republic) maps to Azur Lane Tempesta Age-of-Sail fleet led by Portuguese galleon flagship São Martinho; PPR (Portuguese People's Front) maps to Fate Age-of-Sail privateers + Arknights Iberia expatriate operators. |
| 10 (done) | SPS, POR | 7 + 7 = 14 | Iberian Junta & Estado Novo — SPS (Spanish National Junta) maps to Bleach Espada (Spanish-themed Las Noches hierarchy: Starrk, Baraggan, Harribel, Ulquiorra as FMs; Nnoitra, Grimmjow, Nelliel as Gs); POR (Portuguese Republic / Estado Novo) maps to Arknights Stultifera Navis (Saint Carmen as Old Guard FM + Abyssal Hunters & Aegir wardens). CTL and FZL confirmed 100% anime and skipped. |
| 11 (done) | GNS, IBR | 7 + 17 = 24 | Kingdom of Portugal & Iberian Union — GNS maps to remaining Azur Lane Tempesta fleet (Queen Anne's Revenge, Ganj-i-Sawai, Pearl, Portsmouth Adventure, Amity, Royal James, Lyme); IBR maps to Las Noches High Command (Aizen, Gin, Tosen, Szayelaporro), Arknights Iberia/Aegir (Dario, Lucilla, Deepcolor, Rose Salt, Purestream), One Piece Dressrosa (Cavendish, Vergo, Pica, Rosinante, Senor Pink), Fate Iberia (Avicebron of Málaga, Columbus), and GuP Blue Division (Tristana). Completes 100% of all 15 Iberian Peninsula tags. |
| 12 (done) | MOR, GRE | 6 + 9 = 15 | Mediterranean — MOR (Sultanate of Morocco) maps to Arknights Sargon Desert Lords & Wardens (Passenger, Narantuya, Carnelian, Heavyrain, Beeswax, Manticore); GRE (Greece) maps to Fate Greek Heroic Spirits (Iskandar, Odysseus, Chiron, Achilles, Leonidas I, Penthesilea, Atalanta, Jason, Caenis). AYR and CHD confirmed anime and added to skip list. |
| 13 (done) | SYR, TUR, PER | 1 + 7 + 10 = 18 | Eastern Med & Imperial Iran — SYR (Syrian Republic) maps to Fate Queen Zenobia of Palmyra; TUR (Republic of Turkey) maps to Altair: A Record of Battles Türkiye Pashas (Zağanos, Tuğrul Mahmut, Süleyman, Abiriga) + Azur Lane Ottoman/Turkish ships (Selimiye, Riyala Bey) + Fate Hektor of Troy; PER (Imperial State of Iran) maps to The Heroic Legend of Arslan Kingdom of Pars (Narsus, Arslan, Daryun, Gieve, Kishward, Hilmes, Jaswant, Elam) + Fate Persian heroes (Arash, Darius III), saving Fate Hashashin for IRI. |
| 14 (done) | IRI, IRL, IRC, IRB | 5 + 5 + 2 + 1 = 13 | Iranian Sphere completion — IRI (Islamic Republic of Iran) maps to Fate Order of the Hashashin of Alamut, Iran (Hundred Personas, First Hassan, Shining Star, Cursed Arm, Serenity); IRL (Democratic Republic of Iran) maps to Mobile Suit Gundam 00 Republic of Azadistan & Celestial Being (Shirin Bakhtiar, Sumeragi Lee Noriega, Marina Ismail, Lockon Stratos, Setsuna F. Seiei); IRC (Shahdom of Iran) maps to The Heroic Legend of Arslan Royal Pars (Étoile, Queen Tahamine); IRB (Baluchi Liberation Front) maps to Gundam 00 guerrilla commander Ali al-Saachez. Completes 100% of all 5 Iranian Civil War tags. |
| 15 (done) | CAU, FUK | 7 + 10 = 17 | Caucasus & Free Ukraine — CAU (Reichskommissariat Kaukasien) maps to Azur Lane Iron Blood SMS Old-Guard & Alpine Squadron (Emden, Brünhilde, Blücher, Seydlitz, Yorck, Lützow, Elbing — saving KMS capital flagships for GER/BRG); FUK (Ukrainian People's Republic) maps to Arknights Partisan Resistance (Patriot, Talulah, FrostNova, Ines, Hoederer, W, Crownslayer, Mudrock, Faust, Nine — saving Ukrainian SSR ships for UKS). |
| 16 (done) | UKR, UKS | 10 + 6 = 16 | Ukrainian Sphere completion — UKR (Reichskommissariat Ukraine) maps to Girls' Frontline WWII Wehrmacht Eastern Front T-Dolls (Kar98k, StG44, MP40, P08, MG42, G43, FG42, P38, MG34, PzB 39 — keeping KMS capital ships & GuP Kuromorimine reserved for GER/BRG); UKS (Ukrainian Socialist Soviet Republic) maps to Azur Lane Ukrainian SSR & Black Sea Fleet warships built/stationed in Mykolaiv, Sevastopol & Odesa (Sevastopol, Poltava, Kiev, Voroshilov, Soobrazitelny, Ognevoy). Completes 100% of all Ukrainian Civil War tags. |
| 17 (done) | OST, MST, UPO | 17 + 1 + 3 = 21 | Ostland & Baltic Sphere completion — OST (Reichskommissariat Ostland) maps to Azur Lane Iron Blood Baltic Light Carriers, Cruisers & Z-Destroyers (Regensburg, Felix Schultz, Otto von Alvensleben, Weser, Jade, Elbe, Königsberg, Magdeburg, Nürnberg, Duisburg, Alvitr, Karlsruhe, Köln, Z46, Z35, Z24, Z25 — fixing all legacy JST_/MST_/DST_ id prefixes to OST_ and keeping KMS capital flagships reserved for GER/BRG); MST (Vereinigte Ostlandliga) maps to Fullmetal Alchemist's righteous staff officer Maes Hughes; UPO (United Partisan Organization) maps to Girls' Frontline Squad Negev (Negev, Jericho, TAR-21). Completes 100% of all Ostland & Baltic tags. |
| 18 (done) | KHP, KLB, KSS, LHH, OER, OKL, SSF, SSL, SSN, SSW, SRT | 1+1+2+1+1+1+1+1+1+1+3 = 14 | Heydrich Warlord Micro-Tags & Freies Europa — KHP, KLB, KSS, LHH, OER, SSF, SSL, SSN, SSW map to Legend of the Galactic Heroes Galactic Empire Admirals (Reuenthal, Oberstein, Mittermeyer, Wahlen, Kesler, Kempf, Mecklinger, Bittenfeld, Müller, Fahrenheit — matching APF/AUS and fixing all 11 legacy HWL_ id prefixes); OKL (Oberkommando der Luftwaffe) maps to Brave Witches Karlsland JV 44 ace Waltrud Krupinski; SRT (Armeeverband "Freies Europa") maps to Code Geass: Akito the Exiled E.U. W-ZERO Unit (Leila Malcal, Yukiya Naruse, Akito Hyuga). |
| 19 (done) | BRG | 15 | Ordensstaat Burgund — maps to Girls' Frontline Sangvis Ferri Ringleaders & Paradeus High Command (Agent, Elisa, Judge, Executioner, Alchemist, Hunter, Intruder, Scarecrow, Destroyer, Architect, Gager, Dreamer, Ouroboros, Beak, Morridow) on unified pitch-black portraits, keeping Azur Lane KMS capital ships & GuP Kuromorimine reserved for GER. |
| 20 (done) | CRN, WAL, RMN | 4 + 9 + 6 = 19 | British Isles Cluster — CRN (Militärverwaltung der Britischen Inseln) maps to Legend of the Galactic Heroes: Die Neue These Old Guard Imperial Garrison (Merkatz, Lutz, Lennenkamp, Streit — preserving KMS ships for GER); WAL (Wales) maps to Fate/Grand Order Welsh Arthurian Mythos & Avalon le Fae (Morgan, Agravain, Merlin, Tristan, Lancelot, Gareth, Percival, Barghest, Oberon — preserving all Azur Lane HMS warships for ENG/FEN); RMN (LEGIO IX HISPANIA) maps to Fate Imperial Rome (Romulus-Quirinus, Nero Claudius, Gaius Julius Caesar, Constantine XI, Caligula, Lucius Tiberius — preserving Sardegna Empire for ITA). |
| 21 (done) | ENG | 27 | United Kingdom — maps to Azur Lane Royal Navy Crown Court, Illustrious-class Armored Carriers, County/Town Cruisers & Royal Maid Corps (Queen Elizabeth, Warspite, Belfast, Nelson, Hood, Illustrious, Formidable, Victorious, Indomitable, Dido, Sirius, Scylla, Hermione, Charybdis, Valiant, Rodney, Edinburgh, Gloucester, Newcastle, London, Exeter, York, Norfolk, Dorsetshire, Glasgow, Curacoa, Suffolk), reserving KGV-class Knights, Vanguard, Monarch, Ark Royal, Implacable, Hellsing & Princess Principal for FEN (33) and HMNZS ships for NZL (8). |
| 22 (done) | FEN | 33 | Free Britain — completes 100% of all 7 British Isles tags using Azur Lane Knights of the Sea & Vanguard Liberation Fleet (King George V, Prince of Wales, Implacable, Vanguard, Monarch, Duke of York, Howe, Renown, Ajax, Plymouth, Repulse, Sheffield, Cheshire, Swiftsure, Neptune, Aurora, Albion, Ark Royal, Perseus, Centaur, Unicorn, Javelin, Jervis, Janus, Theseus, Fiji, Penelope, Southampton) + Hellsing Ultimate SAS/SOE operatives (Integra Hellsing, Alucard for Christopher Lee, Seras Victoria) + Princess Principal Commonwealth spies (Ange, Dorothy). |
| 23 (done) | ITA | 39 | Kingdom of Italy — completes all 40/40 `ITA` slots (preserving pre-converted `ITA_Anchovy`) using Azur Lane Sardegna Empire Fleet (Vittorio Veneto, Marco Polo, Littorio, Roma, Raffaello, Duca degli Abruzzi, Impero, Conte di Cavour, Aquila, Giulio Cesare, Leonardo da Vinci, Zara, Napoli, Pola, Giuseppe Garibaldi, Andrea Doria, Trieste, Trento, Gorizia, Bolzano, Bartolomeo Colleoni, Pompeo Magno, Maggiore Baracca, Alfredo Oriani, Giosuè Carducci, Carabiniere, Maestrale, Torricelli, Nicoloso da Recco, Emanuele Pessagno, Attilio Regolo, Vincenzo Gioberti, Libeccio) + GuP Anzio armor commander Amaretto + Girls' Frontline Italian firearms T-Dolls (Carcano M1891, Carcano M91/38, Beretta Model 38, S.A.T.8, Px4 Storm), reserving Arknights Siracusa (including Aosta) for `IEA` (16). |
| 24 (done) | GER | 55 | Großgermanisches Reich — completes all 56/56 `GER` slots (preserving pre-converted `GER_Erika_Itsumi`) using the reserved Azur Lane Iron Blood Capital Fleet, Cruisers, Destroyers & Wolfpack Submarines (Bismarck, Friedrich der Grosse, Ulrich von Hutten, Gneisenau, Tirpitz, Agir, Hindenburg, Prinz Eugen, Thuringen, Graf Zeppelin, August von Parseval, Scharnhorst, Fritz Rumey, Prinz Rupprecht, Z23, Admiral Hipper, Deutschland, Admiral Graf Spee, Z52, Prinz Heinrich, Prinz Adalbert, Friedrich Carl, Z1, Z47, Z2, U-96, U-81, U-110, Z16, U-73, U-556, Z43, Z26, U-37, Z19, Z20, U-101, Z28, Z11, Z9, Z21, Z18, U-410) + GuP Kuromorimine Panzer Commander Emma Hida + Karlsland Luftwaffe Aces (Gundula Rall, Heidemarie Schnaufer, Edytha Rossmann) + Girls' Frontline Squad 404 & German Firearms T-Dolls (UMP45, HK416, G36, G36C, WA2000, MG5, UMP9, G11). |
| 25 (done) | IEA, ILG, IME, SNM, TUN, MNT | 16 + 4 + 3 + 1 + 1 + 2 = 27 | Italian Empire & Mediterranean Sphere completion — IEA (Italian East Africa) maps its 10 Italian Viceroyalty slots to reserved Arknights Siracusa operators (Aosta for Duke of Aosta, Vigil, Texas, Penance, Lappland, Vulpisfoglia, Broca, Chiave, Lunacub, Shamare) and its 6 Somali/Eritrean Horn-of-Africa slots to Fate Aksum/Saba & Magi/Arknights Red Sea/Dark Continent commanders (Queen of Sheba, Mu Alexius, Masrur, Sharrkan, Tuye, Sesa); ILG (Italian Governorate of the Gulf) maps to Strike Witches 504th Romagna Desert Aces (Federica N. Doglio, Fernandia Malvezzi, Martina Crespi, Luciana Mazzei); IME (Italian Middle East) maps to Gunslinger Girl Italian Counter-Terror Section 2 (Jean Croce, Triela, Henrietta); SNM (San Marino) maps to Girls' Frontline Italian Beretta Cx4 Storm; TUN (Tunisia) maps to Drifters Carthaginian strategist Hannibal Barca; MNT (Montenegro) maps to Girls' Frontline Balkan/Adriatic T-Dolls (Zastava M21, HS2000). Completes 100% of the Italian & Triumvirate Mediterranean sphere. |
| 26 (done) | SAA | 54 | Reich of Evil (Great Trial Germany counterpart tag) — replaces the 54-slot duplicate `GER` Wehrmacht copy (and fixes legacy broken `SAA_ulrich_de_maizi_re.jpg` typo) with an apocalyptic final-boss roster: 35 Bleach: Thousand-Year Blood War Vandenreich Quincies (Emperor Yhwach, Sternritter Grandmaster Jugram Haschwalth, Crown Prince Uryu Ishida, all 4 Schutzstaffel [Lille Barro, Gerard Valkyrie, Askin Nakk Le Vaar, Pernida Parnkgjas], all 20 remaining A–Z Sternritter, Shaz Domino, Guenael Lee, Lichtreich Elite Guard [Hubert, Nikita Deathlok, Argola], and Vanguard Envoys [Ebern Asguiaro, Luders Friegen]) + all 13 Seats of Dies Irae's Longinus Dreizehn Orden & Claudia Jerusalem (Reinhard Heydrich, Mercurius, Valeria Trifa, Wilhelm Ehrenburg, Kei Sakurai, Tubal Cain, Wolfgang Schreiber, Beatrice von Kircheisen, Eleonore von Wittenburg, Machina, Rusalka Schwägerin, Riza Brenner, Rot Spinne, Claudia Jerusalem) + 5 Hellsing Ultimate Millennium High Officers not used in DRL (Hans Günsche, Walter C. Dornez, The Doctor, Luke Valentine, Jan Valentine). |
| 27 (done) | GNG, YUN, SHX, QIN, XIN, XIK, SIC, GUZ | 6 + 11 + 3 + 2 + 2 + 1 + 1 + 1 = 27 | China & Guangdong Sphere completion — GNG (State of Guangdong) maps to Arknights Lungmen Guard Department & Higashi Joint Directorate (Ch'en, Wei Yenwu, Swire, Lin, Shirayuki, Hoshiguma); YUN (Yunnan Province / National Protection Army) maps to Kingdom Great Generals & Strategists matching CHI/GUX (Ou Sen, Mou Bu, Shou Hei Kun, Ren Pa, Kei Sha, Bajio, Heki, Roku O Mi, Go Hou Mei, Ka Rin, Mou Gou); SHX (Jinshaan Administrative Office) maps to Fate/Grand Order Northern Chinese Heroic Spirits (Taigong Wang, Lanling Wang, Li Shuwen); QIN (NRA 40th Army Group / Ma Clique) maps to Fate/Grand Order Chinese Cavalry Commanders (Huang Feihu, Huyan Zhuo); XIN (Xinjiang Border Defense Administration) maps to Arknights Yan Yumen Western Frontier Grandmaster Chongyue & Censor Zuo Le; XIK (NRA 24th Army / Xikang) maps to Fate/Grand Order Sichuan White-Staff General Qin Liangyu; SIC (Shisen Gunseikan) maps to Golden Kamuy IJA 7th Division Sergeant Hajime Tsukishima (matching Tsurumi & Ogata in GAN); GUZ (Guizhou Province) maps to Fate/Grand Order Elder Strategist Zhang Jue. Completes 100% of all Chinese & Guangdong tags. |
| 28 (done) | INS, IND, MLY, SHO, PAK, SNS | 14 + 9 + 5 + 4 + 2 + 1 = 35 | South & Southeast Asia + Middle East completion — INS (Republic of Indonesia) maps to Arknights Tropical Rainforest & Siesta Volcanic Archipelago Commanders (Schwarz, Ceylon, Gavial, Kestrel, Eunectes, Minimalist, Pepe, Scene, Flint, Poncirus, Bryophyta, Tomimi, Papyrus, Rangers — fixing legacy missing portrait for INS_Sumitro); IND (Republic of India) maps to Fate/Grand Order Indian Heroic Spirits (Karna, Rama, Duryodhana, Arjuna, Lakshmibai, Bhima, Ashwatthama, Vritra, Jinako Carigiri); MLY (Federation of Malaya) maps to Black Lagoon Southeast Asian Maritime & Jungle Commanders (Bai Ji-Shin Chang, Dutch, Revy, Shenhua, Rock); SHO (Shōnan / Singapore) maps to Azur Lane IJN First Southern Expeditionary Fleet heavy cruisers historically stationed at Shōnan/Seletar Naval Base (Chokai, Takao, Myoko, Haguro); PAK (Islamic Republic of Pakistan) maps to The Heroic Legend of Arslan Kingdom of Sindhura Indus Commanders (Rajendra, Gadevi); SNS (Syrian National State) maps to Magi High King Sinbad of Tison/Sindria (matching AYR). Completes 100% of Asia & the Middle East outside Siberia/Central Asia. |
| 29 (done) | USA, NZL, SAF | 14 + 8 + 12 = 34 | OFN Core Powers — USA (United States of America) maps to Azur Lane Eagle Union Flagships & Cruisers (Enterprise, New Jersey, Yorktown, Essex, Baltimore, Helena, Washington, Hornet, Saratoga, Bremerton), GuP Saunders Tank Vice-Commander Naomi, Strike Witches USAAF Mustang Ace Charlotte E. Yeager, and Girls' Frontline Iconic US Rifles (M4A1, Springfield); NZL (New Zealand) maps to reserved Azur Lane Royal New Zealand Navy HMNZS Cruisers (Bellona, Leander, Black Prince) + Arknights Rim Billiton Oceania Tactical Operators (Ray, Leonhardt, Savage, April, Ayerscarpe); SAF (Union of South Africa) maps to Arknights Victorian Commonwealth Tempest & Aslan Commanders (Horn, Saileach, Bagpipe, Siege, Dagda, Stainless) + Girls' Frontline South African Denel/Vektor & SADF Service Firearms T-Dolls (NTW-20, FAL, CR-21, MAG-7, Lee-Enfield, Galil). Completes all core OFN powers. |
| 30 (done) | MEX, PAN, DOM, HAI, URG, STC, PAR, PAC, GUC | 5+4+7+4+5+3+1+1+1 = 31 | Latin America & Caribbean Sweep — MEX (United Mexican States) maps to Fate/Grand Order Mesoamerican/Aztec Pantheon & Nahui Mictlan Heroic Spirits (Quetzalcoatl, Tezcatlipoca, Tenochtitlan, Jaguar Warrior, Kukulkan); PAN (Republic of Panama) maps to Arknights Bolívar & Dossoles Port Commanders (Dobermann, Tequila, La Pluma, Caper — fixing legacy duplicate display name); DOM (Dominican Republic) maps to One Piece Marine HQ, CP0 & Cross Guild Commanders matching CUB/CAL (Sakazuki, Rob Lucci, Borsalino, Sir Crocodile, Trafalgar Law, Smoker, Issho — fixing missing portrait for DOM_Pepe_San_Roman); HAI (Haiti) maps to One Piece New World Commanders (Dracule Mihawk, Shanks, Eustass Kid, Kuzan); URG (Uruguay) maps to 1998 2D Trigun Frontier Cast (Vash the Stampede, Nicholas D. Wolfwood, Meryl Stryfe, Milly Thompson, Legato Bluesummers); STC (Santa Cruz) & PAR (Paraguay) map to Cowboy Bebop Commanders (Jet Black, Spike Spiegel, Vicious, Faye Valentine); PAC (First Paraguayan Corps) maps to El Cazador de la Bruja South American Gunslinger Ricardo (matching ARG and fixing legacy PAR_ prefix to PAC_); GUC (Guiana-Caiena) maps to Michiko & Hatchin Brazilian Syndicate Boss Satoshi Batista (matching GUY). |
| 31 (done) | CHL | 28 | Republic of Chile — maps Ejército de Chile ("Prussians of South America", Andean mountain warfare & Cold War junta officers) to Fullmetal Alchemist: Brotherhood Amestrian State Military Commanders (Olivier Mira Armstrong, Grumman, Miles, Buccaneer, Vato Falman, Heymans Breda, Hakuro, Jean Havoc, King Bradley, Solf J. Kimblee, Roy Mustang, Kain Fuery, Maria Ross, Raven, Alex Louis Armstrong, Denny Brosh, Rebecca Catalina, Basque Grand), maps all 5 Armada de Chile / Infantería de Marina `Invader` slots to Azur Lane Chilean Navy & sister Brooklyn-/Fletcher-class warships (Brooklyn = CL-02 O'Higgins flagship, Radford & Fletcher = Fletcher-class DD-18 Blanco Encalada / DD-19 Cochrane sisters, St. Louis, Honolulu), and maps 5 slots to Girls' Frontline Chilean FAMAE/SIG & Armed Forces service firearms (SIG-556, SIG MCX, G3, MG3, M14). Populates all 8 missing legacy portrait fields. |
| 32 (done) | COL, CLC, CLD | 18 + 12 + 6 = 36 | Colombian Civil War Part 1 — COL (Republic of Colombia, Bogotá government & Lancero commandos) maps to Ghost in the Shell: Stand Alone Complex Section 9 & South American Ranger War Veterans (Motoko Kusanagi, Batou, Daisuke Aramaki, Akira Kubota, Hideo Kuze, Togusa, Ishikawa, Saito, Pazu, Borma, Kazundo Gouda, Azuma) + 6 Girls' Frontline Colombian National Army & Lancero Service Weapons (M16A1, X95, ST AR-15, M4 SOPMOD II, Micro Uzi, M60); CLC (Republic of New Granada, authoritarian security regime) maps to Production I.G. sister cast Psycho-Pass Public Safety Bureau & Defense Ministry Commanders (Tomomi Masaoka, Shinya Kogami, Nobuchika Ginoza, Shusei Kagari, Teppei Sugou, Frederica Hanashiro, Yayoi Kunizuka, Shogo Makishima, Arata Shindo, Kei Mikhail Ignatov, Mika Shimotsuki, Akane Tsunemori — resolving cross-tag duplicate Luis Carlos Camacho Leyva); CLD (Second Patriotic Army, military-naval coup faction) maps its 4 Army commanders to Jormungand PMC/Military Officers (Kasper Hekmatyar, Chiquita, Akihiko Tojo, Valmet) and its 2 `Naval Liaison` commanders (`Ignacio Moreno Guerrero`, `Walther Kölle`) to Azur Lane Allen M. Sumner (= ARC Antioquia / ARC Caldas class lead) and Iron Blood Caribbean submarine U-522. Populates all 24 missing legacy portrait fields across the 3 factions. |
| 33 (done) | CLL, MZB, KTG, ZAM, RMB, LTH, SWZ | 21+1+3+3+2+3+5 = 38 | Americas Finale + Southern/Central Africa Start — CLL (Colombian Revolutionary Union, 21 guerrillas) maps to Mobile Suit Gundam: Iron-Blooded Orphans Tekkadan & Allied Revolutionary Liberation Brigade (Orga Itsuka, Mikazuki Augus, Akihiro Altland, Norba Shino, Eugene Sevenstark, Biscuit Griffon, Nadi Yukinojo Kassapa, Chad Chadan, Dante Mogro, Takaki Uno, McGillis Fareed, Naze Turbine, Amida Arca, Lafter Frankland, Azee Gurumin, Ride Mass, Hush Middy, Aston Altland, Zack Lowe, Dane Uhai, Kudelia Aina Bernstein — populating all 16 missing portraits and completing 100% of the Americas); MZB (OFN Mandate of East Africa, Gen. William Westmoreland) maps to Azur Lane Vietnam/Cold War Eagle Union Fleet Carrier Intrepid (normalizing MZB_USA_ prefix to MZB_); KTG (State of Katanga, Congo Crisis mercenary commandos) maps to the remaining 3 Jormungand HCLI squadmates matching COG (Mao, Renato Socci, Ugo); ZAM (Zambia) & RMB (Nyasaland) map to Arknights Victorian Commonwealth & Sargon Savanna Operators (Indra, Spot, Estelle, Vendela, Ethan); LTH (Mountain Kingdom of Lesotho, "Kingdom in the Sky") maps to Bleach Sky Palace Royal Guard Zero Division (Ichibe Hyosube, Oetsu Nimaiya, Tenjiro Kirinji); SWZ (Royal Kingdom of Swaziland, House of Dlamini) maps to Bleach Royal House of Shihoin & Onmitsukido Commanders (Yoruichi Shihoin, Soi Fon, Kisuke Urahara, Yushiro Shihoin, Tessai Tsukabishi). |
| 34 (done) | MAD, GRO, CDL, HAC, ONG, USC, UGD, TNZ, LUO, RWA | 8+5+3+3+5+1+5+3+3+2 = 38 | Madagascar, Ostafrika, ANC/Haiti/Onega & East African Great Lakes — MAD (Reichskommissariat Madagaskar, 4 Luftwaffe FMs + 4 Anti-Milch Wehrmacht/Exile Mutineers — normalizing MDG_ prefix to MAD_) maps to 4 Strike Witches Imperial Karlsland Luftwaffe Commanders (Adolfine Galland, Heinrike Sayn-Wittgenstein, Helma Lennartz, Raisa Pottgen) + 4 Arknights Leithanien Dissident Noble Officers (Viviana, Ebenholz, Czerny, Lessing); GRO (Hans Hüttig's Burgundian System Ostafrika) maps to 5 Girls' Frontline Paradeus Nyto Commanders matching BRG (Tareus, Narciss, Nimogen, Mercurows, Bramedb); CDL (ANC / Umkhonto we Sizwe: Joe Slovo, Nelson Mandela, Thabo Mbeki) maps to Code Geass Order of the Black Knights High Command matching ANC (Kyoshiro Tohdoh, Lelouch Lamperouge, Kaname Ohgi); HAC (Haitian Communist Anti-Fascist Guerrillas — normalizing HAI_ prefix to HAC_ and resolving Jacques-Stephen Alexis cross-tag duplicate) maps to One Piece Revolutionary Army Commanders matching HAI/TBA (Belo Betty, Bartholomew Kuma, Lindbergh); ONG (Finnish-backed Onega Karelian Volunteer Corps) maps to 5 Girls' Frontline Finnish/Karelian Winter Rifle & LMG T-Dolls (DP28, Suomi, Mosin-Nagant, SVD, SV-98); USC (OFN Mandate of Central Africa — normalizing USC_USA_ prefix and resolving William Westmoreland cross-tag duplicate) maps to Azur Lane Essex-class Fleet Carrier Ticonderoga; UGD (Uganda), TNZ (Tanganyika), LUO (Luoland) & RWA (Rwanda) map to Naruto Shippuden Kumogakure (Hidden Cloud) Commanders (Fourth Raikage A, Killer B, Darui, Cee, Omoi, Dodai, Samui, Karui, Mabui, Atsui, Motoi, Yugito Nii, Toroi). |
| 35 (done) | GHA, DAH, GUI, SIE, YOR, LIB | 9+7+6+6+5+4 = 37 | Coastal West Africa & Gulf of Guinea — GHA (Ghana, Black Star Pan-African Military Council) maps to Attack on Titan Anti-Marleyan Liberation Leader Onyankopon (named after the Akan/Ashanti Creator God of Ghana) + Survey Corps Commanders (Erwin Smith, Levi Ackerman, Hange Zoe, Dot Pixis, Keith Shadis, Armin Arlert, Mikasa Ackerman, Jean Kirstein); DAH (Dahomey, Free France's West African War Ally on the Bight of Benin) maps to 7 Azur Lane Iris Libre & Vichya Dominion Capital Ships & Cruiser Knights matching FFR (Alsace, Bayard, Mogador, Brennus, Strasbourg, Marseillaise, Flandre); GUI (Republic of Guinea, Pan-African Liberation Ally) maps to 6 Magi: The Labyrinth of Magic Heliohapt & Sindria Seven Seas Alliance Generals matching CHD/SNS/AYR/IEA (Armakan Amun-Ra, Drakon, Ja'far, Hinahoho, Spartos, Hakuryuu Ren); SIE (Sierra Leone) maps to 6 Hunter x Hunter Expedition Commanders (Isaac Netero, Morel Mackernasey, Knuckle Bine, Knov, Shoot McMahon, Kite); YOR (Yorubaland) maps to 5 Fire Force Special Fire Force Commanders matching GAB (Akitaru Obi, Charon, Takehisa Hinawa, Leonard Burns, Benimaru Shinmon); LIB (Republic of Liberia, OFN/American-Founded West African Republic) maps to 4 Arknights Columbia Defense & Blacksteel Worldwide Tactical Commanders (Saria, Liskarm, Franka, Jessica). |
| 36 (done) | MAU, SEN, GAY, HAU, KAY, MLI, FTF, SLG, ZAR | 8+6+6+4+4+3+3+3+2 = 39 | Sahel & Africa Finale + Order of Saint George — MAU (Mauritania, Saharan Desert Military Council) maps to Naruto Shippuden Sunagakure (Hidden Sand) Kazekage & Desert Commanders (Gaara, Rasa, Temari, Kankuro, Baki, Chiyo, Pakura, Maki); SEN (Senegal, Dakar Naval Port & Free French West African Bastion) maps to 6 Azur Lane Iris Orthodoxy Cruiser & Carrier Knights matching FFR/DAH (Guichen, Suffren, Painleve, Kersaint, Foch, Dupleix); GAY (Order of Saint George in Gayny, Russian Orthodox Monastic Knighthood — normalizing GAY_ONG_Zosim_Makarov prefix to GAY_) maps to 6 Fate/Grand Order Christian Saints & Russian Orthodox Heroic Spirits headed by Patron Saint Georgios (Georgios, Anastasia, Dobrynya Nikitich, Amakusa Shirou, Martha, Johanna); HAU (Sokoto Caliphate, Sahelian Desert Sultanate) maps to 4 Fate/Grand Order Desert Pharaohs & Dynasts (Ozymandias, Nitocris, Ptolemaios, Cleopatra); KAY (Kayes) & ZAR (Zarmaganda) map to Black Clover Wizard King & Magic Knight Captains (Julius Novachrono, Yami Sukehiro, Fuegoleon Vermillion, Mereoleona Vermillion, Nozel Silva, William Vangeance); MLI (Mali) & FTF (Fuuta Massina) map to JoJo's Bizarre Adventure: Stardust Crusaders Desert Expedition Cast (Muhammad Avdol, Jotaro Kujo, Joseph Joestar, Jean Pierre Polnareff, Noriaki Kakyoin, N'Doul); SLG (Iberian Sahara Foreign Legion Garrison) maps to the remaining 3 Bleach Hueco Mundo Espada completing SPS (Szayelaporro Grantz, Zommari Rureaux, Yammy Llargo). Completes 100% of Africa! |
| 37 (done) | KOM, WRS | 22 + 18 = 40 | West Russia Part 1 — KOM (Republic of Komi, Syktyvkar's volatile multi-faction political & ideological battleground across Democratic Idealists, State Paramilitary Security Ministers, Shadow Syndicates, and Russian Ideological Fanatics) maps to 22 Bungo Stray Dogs Studio Bones TV anime commanders (Yukichi Fukuzawa, Ochi Fukuchi, Ougai Mori, Osamu Dazai, Chuya Nakahara, Ranpo Edogawa, Doppo Kunikida, Tetcho Suehiro, Fyodor Dostoevsky, Nikolai Gogol, Ryunosuke Akutagawa, Teruko Okura, Atsushi Nakajima, Sigma, Saigiku Jouno, Ivan Goncharov, Alexander Pushkin, Ango Sakaguchi, Sakunosuke Oda, Michizo Tachihara, Kouyou Ozaki, Ryuro Hirotsu); WRS (West Russian Revolutionary Front, Arkhangelsk Red Army High Command & Northern Fleet) maps to Azur Lane Northern Parliament Flagships & Cruisers (Sovetsky Soyuz = Marshal Zhukov, Kronshtadt = Marshal Tukhachevsky, Arkhangelsk = WRS Capital, Kursk, Volga, Kuybyshev, Chkalov) + Girls' Frontline New Soviet Union Command, Task Force DEFY & Red Army Service Firearms (Berezovich Kryuger = Old Guard Marshal Yegorov, Angelia = Chuikov, AK-12, AN-94, AK-15, AK-47, RPK-16, OTs-14, AK-74M, AS Val, PKP). |
| 38 (done) | SAM, VYT, GOR, PRM, TML | 12+11+9+6+1 = 39 | West Russia Part 2 (European Russia Core & Polish Liberation Tag) — SAM (Samara / KONR, Vlasov & Bunyachenko's mercenary/defector officer syndicate) maps to 12 Hunter x Hunter (2011 Madhouse TV anime) Phantom Troupe commanders (Chrollo Lucilfer, Hisoka Morow, Feitan Portor, Phinks Magcub, Nobunaga Hazama, Machi Komacine, Uvogin, Shalnark, Franklin Bordeau, Pakunoda, Shizuku Murasaki, Illumi Zoldyck); VYT (Principality of Vyatka, Tsarist Imperial Russian Restoration) maps to 11 Arknights Empire of Ursus Imperial Guard, Aristocracy & Northern Tundra Operators (Hellagur, Zima, Rosa, Tachanka, Pozyomka, Istina, Gummy, Leto, Absinthe, Santalla, Typhon); GOR (Gorky Tank Brigade, Chernyakhovsky's mechanized raiding brigade) maps to 9 Full Metal Panic! Mithril Armored Mecha Brigade Commanders (Sousuke Sagara, Andrei Kalinin, Teletha Testarossa, Melissa Mao, Kurz Weber, Belfangan Clouseau, Richard Mardukas, Leonard Testarossa, Kaname Chidori); PRM (Perm / Aryan Brotherhood, Gutrum Vagner's fanatical Germanophile cult) maps to 6 Overlord Great Tomb of Nazarick Commanders headed by German-uniformed Pandora's Actor (Pandora's Actor, Demiurge, Albedo, Cocytus, Shalltear Bloodfallen, Sebas Tian); TML (Autonomous Soviet Liberation Army, Polish Colonel Ryszard Kukliński) maps to Arknights Kazimierz Pinus Sylvestris Resistance Knight Commander Flametail matching POL. |
| 39 (done) | MPR, VOL, VOR, ORE, URL, ZLT, MGN, OMS | 6+5+3+3+4+4+3+11 = 39 | European Russia Finale + Southern Urals + Omsk Black League — MPR (Murmansk People's Republic, Arctic Kola Naval & Polar Defense Bastion) maps to the 6 remaining Azur Lane Northern Parliament Arctic/Northern Fleet warships matching WRS (Admiral Nakhimov, Gremyashchy, Gromky, Stremitelny, Svirepy, Oleg); VOL (Vologda, Northern Russian winter buffer republic) maps to 5 Valkyria Chronicles 4 Operation Cygnus winter commanders (Claude Wallace, Riley Miller, Kai Schulen, Raz, Minerva Victor); VOR (Vorkuta, Arctic Gulag prison complex) maps to One Piece Impel Down's Freezing Hell prison wardens (Magellan, Shiryu, Hannyabal); ORE (Orenburg, Ural River Commune led by Czechoslovak FM Ludvík Svoboda) maps to 3 86 Eighty-Six Federal Republic of Giad commanders matching CZE (Grethe Wenzel, Ernst Zimmerman, Anju Emma); URL (Ural League, mountain ranger & sniper brotherhood featuring Vasily Zaytsev) maps to 4 Golden Kamuy winter frontier survivalists & Russian sniper Vasily (Saichi Sugimoto, Otonoshin Koito, Toshizou Hijikata, Vasily); ZLT (Zlatoust, Mikhail Kalashnikov's arms-manufacturing merchant republic) maps to 4 Girls' Frontline Kalashnikov & Russian Arms Factory T-Dolls (AKS-74U, Saiga-12, PP-19, KSVK); MGN (Magnitogorsk, Lysenko's mad-science experimental mountain fortress) maps to 3 Made in Abyss subterranean experimenters & cybernetic construct (Bondrewd, Ozen, Reg); OMS (Omsk, Karbyshev & Yazov's Siberian Black League / The Great Trial) maps to 11 Attack on Titan Rumbling & Warrior commanders led by Eren Kruger (= Karbyshev) & Eren Yeager (= Yazov) (Eren Kruger, Eren Yeager, Zeke Yeager, Kenny Ackerman, Reiner Braun, Annie Leonhart, Floch Forster, Porco Galliard, Bertholdt Hoover, Pieck Finger, Sasha Blouse). Completes 100% of Europe & 100% of the Urals! |
| 40 (done) | SVR, TYM, YGR, UTL, TMP, TAJ | 13+9+3+3+2+1 = 31 | West Siberia & Central Asia Finale — SVR (Sverdlovsk / Ural Military District, Rokossovsky & Batov's professional military garrison) maps to 13 Owari no Seraph uniformed Imperial Army officers (Guren Ichinose, Shinya Hiragi, Mito Jujo, Norito Goshi, Sayuri Hanayori, Shigure Yukimi, Kureto Hiragi, Shinoa Hiragi, Yuichiro Hyakuya, Shiho Kimizuki, Yoichi Saotome, Mitsuba Sangu, Makoto Narumi); TYM (Tyumen, Kaganovich & Konev's Stalinist security state) maps to 9 Chainsaw Man Public Safety commanders & Soviet agent Reze led by Kishibe (= Golikov) & Makima (= Konev `Security Minister`) (Kishibe, Makima, Aki Hayakawa, Denji, Himeno, Power, Reze, Hirofumi Yoshida, Quanxi); YGR (Yugra, Ioseliani & Babushkin's Vorovskoy Mir criminal syndicate) maps to 3 Baccano! mafia enforcers (Claire Stanfield, Firo Prochainezo, Ladd Russo); UTL (Turkestan Legion, Central Asian Basmachi commanders) maps to 3 The Heroic Legend of Arslan Turan & frontier commanders (Ilterish, Jimsa, Guiscard); TMP (Kazakh Purification Army) maps to 2 Fate/Grand Order steppe conquerors (Altera, Mandricardo); TAJ (Tajikistan) maps to Magi Supreme Commander Kouen Ren. Completes 100% of West Siberia & 100% of Central Asia! |
| 41 (done) | NOV, TOM, KEM, SBA, KRS, KAL | 11+9+8+7+4+1 = 40 | Central Siberia Finale — NOV (Novosibirsk Federation, Pokryshkin & Shukshin's Siberian megacorporate & aerospace powerhouse) maps to 11 Jujutsu Kaisen MAPPA TV anime Special Grade & Grade 1 commanders led by Satoru Gojo (= Chief Marshal Alexander Novikov) (Satoru Gojo, Kento Nanami, Yuta Okkotsu, Suguru Geto, Kokichi Muta, Aoi Todo, Maki Zenin, Megumi Fushiguro, Choso, Yuji Itadori, Toji Fushiguro); TOM (Tomsk Salon Republic, Siberia's idealist scientific & artistic intelligentsia) maps to 9 Dr. STONE Kingdom of Science & New America Science Colony commanders (Tsukasa Shishio, Senku Ishigami, Gen Asagiri, Ryusui Nanami, Xeno Houston Wingfield, Chrome, Kohaku, Stanley Snyder, Ukyo Saionji); KEM (Principality of Kemerovo, King Rurik II's eccentric Neo-Rurikid Tsar-Varangian people's monarchy) maps to 8 Fate/Grand Order Lostbelt 1 Tsar of Russia & Norse-Varangian Royal Court Servants led by Tsar Ivan the Terrible (= King Rurik II) & Kadoc Zemlupus (= Crown Prince Yuriy Krylov) (Ivan the Terrible, Sigurd, Brynhildr, Beowulf, Kadoc Zemlupus, Scathach-Skadi, Ortlinde, Eric Bloodaxe); SBA (Siberian Black Army, Kansk's defiant anarchist commune) maps to 7 Tengen Toppa Gurren Lagann Team Dai-Gurren commanders led by Kamina (= Stepan Valenteev) (Kamina, Yoko Littner, Viral, Kittan Bachika, Rossiu Adai, Simon, Leeron Littner); KRS (Krasnoyarsk Military Provisional Government, Andreev's besieged garrison) & KAL (Siberian Workers' Federation revolt) map to 5 Kaiju No. 8 Defense Force Commanders (Isao Shinomiya, Mina Ashiro, Soshiro Hoshina, Gen Narumi; Kafka Hibino). Completes 100% of Central Siberia! |
| 42 (done) | IRK, PRC, KMC, YAK (+ `_generic`, `AZH`) | 11+10+2+2 = 25 (+ 20 generic + 3 AZH) | Far East & All-Subdirectory Finale (`219/219` folders 100% `300×400`) — IRK (Irkutsk, Yagoda's NKVD State Security Presidium) maps to 11 Tokyo Ghoul CCG Special Class & First Class Investigators in state-security trenchcoats & suits (Yukinori Shinohara, Kishou Arima, Iwao Kuroiwa, Itsuki Marude, Kureo Mado, Koutarou Amon, Juuzou Suzuya, Haise Sasaki, Kuki Urie, Akira Mado, Koori Ui); PRC (People's Revolutionary Council, Vasilevsky's Red Army & Mongolian Cavalry Exiles) maps to 10 Mobile Suit Gundam Universal Century uniformed commanders led by the Red Comet Char Aznable (= Marshal Vasilevsky) & Bright Noa (Char Aznable, Bright Noa, Amuro Ray, Ramba Ral, Norris Packard, Shiro Amada, Anavel Gato, Dozle Zabi, Haman Karn, Cima Garahau); KMC (Kamchatka Pacific Fleet Flotilla) maps to 2 naval flotilla commanders (Fate/Grand Order Captain Nemo, Space Battleship Yamato 2199 Susumu Kodai); YAK (Yakutia Winter Republic) maps to 2 Honkai: Star Rail Belobog Silvermane winter commanders (Gepard Landau, Bronya Rand). Also converts all 20 `_generic/` regional fallback portraits (`AfricaMiddleEast_generic_1`, `AmericaEurope_generic_1..5`, `Asia_generic_1..5`, `Reich_generic_1..4`, `Russia_generic_1..3`, `latam_generic_1..2`) and all 3 `AZH/` Free India portraits to `300×400` RGB `.jpg`s! Completes 100% of all 219 subdirectories! |
| 43 (done) | SAB | 124 | Gosudarstvo of the Great Trial (All-Russian Final Boss Megatag) — organized loose root `SAB` files into `SAB/` and converted all 124 slots (`17 FM` + `107 G`) across 12 cohesive military/apocalyptic franchises: Genshin Impact Eleven Fatui Harbingers of Snezhnaya (10), Legend of the Galactic Heroes: Die Neue These Free Planets Alliance High Command & Rosen Ritter (12), Neon Genesis Evangelion NERV & WILLE Apocalypse Command (9), Mobile Suit Gundam SEED ZAFT Red-Coat Council & Earth Alliance (11), World Trigger Border Defense Agency HQ & A-Rank Captains (18), Assassination Classroom JSDF Special Officer Karasuma (1), Fire Emblem: Three Houses Officers Academy War Commanders (11), Blue Archive Red Winter Federal Academy Commissariat (9), Bleach: Thousand-Year Blood War Gotei 13 Captains (10), Demon Slayer: Kimetsu no Yaiba Hashira & Corps Command (12), Limbus Company Project Moon Commanders (10), and Honkai: Star Rail Stellaron Hunters, IPC Strategic Investment Department & Astral Express (11). Completes 100% of the entire repository (220/220 folders, 0 legacy `78×105` portraits remaining)! |
| 44–49 (done) | Priority A (`11` restored tags: AZH, BHU, BLR, BUL, EGY, FIN, HUN, IRQ, ROM, SER, SOV) + Priority B (`32` new TNO nations + `USA`/`JAP` `14→22`: AFG, BOL, BRA, BRM, CAM, CHM, CON, COS, CRO, ECU, ETH, GUA, HON, ICE, IVO, KOR, LAO, MEN, MON, NEP, NIC, OMO, PHI, PRU, SAU, SIA, SPH, SWE, SWI, TIB, USR, VEN, VIN, WIF, YEM + USA, JAP) | 68 + 179 = 247 | Restores all 11 orphaned/unindexed folders, localizes all 22 `TAG;TAG` placeholder names in `index.txt`, adds 32 new TNO nations (`OMO` = Divine Mandate of Siberia), and expands `USA` & `JAP` superpowers to 22 officers each → 261 indexed tags & 1,664 country officers! |
| 50 (done) | `_generic/` Regional Generic Generals Expansion | +40 (`20 → 60`) | Expands all 6 regional generic fallback pools (`AfricaMiddleEast_generic_1..10`, `AmericaEurope_generic_1..10`, `Asia_generic_1..10`, `Reich_generic_1..10`, `Russia_generic_1..10`, `latam_generic_1..10`) to 10 `300×400` RGB `.jpg` portraits each using 11 unused *Girls und Panzer* commanders and 29 unused *Girls' Frontline* weapon-personification T-Dolls, with 0 character collisions against all 261 country rosters. |

> **2026-12-06 note:** Carpaccio, Pepperoni, Orange Pekoe, Matheus Weiss, Caesar (GuP Ooarai, History Girls leader), and Leila Rou (GuP Kuromorimine) portraits replaced with user-supplied real anime art (cropped strict 3:4, 300×400 `.jpg`). No generated placeholders remain in Batch 1. `future_leaders/Caesar2.jpg` (toga version) saved for future head-of-state/governor use.

## Conversion table

| Tag | Original General | New Character (Series) | New Filename | Role & Key Traits |
|-----|------------------|------------------------|--------------|-------------------|
| ALB | Arta Krasniqi | Anchovy (Girls und Panzer, Anzio Duce) | ALB_Anchovy.jpg | FM, Politically Connected\|Charismatic\|Media Personality |
| ALB | Carpaccio | Carpaccio (Girls und Panzer, Anzio vice-commander) | ALB_Carpaccio.jpg | G, Career Officer\|Skilled Staffer |
| SCO | Douglas Wimberley | Scathach (Fate/stay night) | SCO_Scathach.jpg | FM, Old Guard\|War Hero |
| SCO | Derek Boileau Lang | Darjeeling (Girls und Panzer, St Gloriana) | SCO_Darjeeling.jpg | G, Organizer\|Armor Officer\|Cautious |
| SCO | Eric Miles | Rosehip (Girls und Panzer, St Gloriana) | SCO_Rosehip.jpg | G, Aggressive Assaulter\|Reckless |
| SCO | Lorne MacLaine Campbell | Assam (Girls und Panzer, St Gloriana) | SCO_Assam.jpg | G, Bearer of Artillery\|Skilled Staffer |
| SCO | Alexander Boswell | Mordred (Fate/Apocrypha) | SCO_Mordred.jpg | G, Reckless\|Aggressive Assaulter\|Charismatic |
| SCO | Bernard Charles Gordon-Lennox | Artoria Pendragon (Fate/stay night) | SCO_Artoria_Pendragon.jpg | G, Brilliant Strategist\|Charismatic\|War Hero |
| SCO | Bernard Fergusson | Orange Pekoe (Girls und Panzer, St Gloriana) | SCO_Orange_Pekoe.jpg | G, Organizer\|Skilled Staffer |
| SCO | Henry Leask | Earl Grey (Girls und Panzer, St Gloriana) | SCO_Earl_Grey.jpg | G, Cavalry Officer\|Cavalry Leader\|Reckless |
| SCO | Ronald Bramwell Davis | Bedivere (Fate/stay night) | SCO_Bedivere.jpg | G, Skilled Staffer\|Old Guard |
| SCO | Bill Speakman | Gawain (Fate/Grand Order) | SCO_Gawain.jpg | G, War Hero\|Infantry Leader |
| JAP | Ayabe Kitsuju | Leila Rou (Girls und Panzer, Kuromorimine) | JAP_Leila_Rou.jpg | FM, War Hero\|Inflexible Strategist\|Unyielding Defender |
| JAP | Muto Akira | Shiho Nishizumi (Girls und Panzer, Kuromorimine headmaster) | JAP_Shiho_Nishizumi.jpg | FM, Old Guard\|Harsh Leader\|Aggressive Assaulter |
| JAP | Anami Korechika | Miho Nishizumi (Girls und Panzer, Ooarai) | JAP_Miho_Nishizumi.jpg | FM, Old Guard\|Career Officer\|Organizer\|Thorough Planner |
| JAP | Homma Masaharu | Erwin Knaus (Girls und Panzer, Ooarai) | JAP_Erwin_Knaus.jpg | G, Organizer\|Adaptable\|Skilled Staffer |
| JAP | Takeda Tsuneyoshi | Hana Isuzu (Girls und Panzer, Ooarai) | JAP_Hana_Isuzu.jpg | G, Media Personality\|Politically Connected |
| JAP | Mori Takeshi | Mako Reizei (Girls und Panzer, Ooarai) | JAP_Mako_Reizei.jpg | G, Cautious\|Adaptable |
| JAP | Nishi Takeichi | Anzu Kadotani (Girls und Panzer, Ooarai) | JAP_Anzu_Kadotani.jpg | G, Media Personality\|Politically Connected\|Charismatic |
| JAP | Tatsui Eiichi | Kay (Girls und Panzer, Ooarai) | JAP_Kay.jpg | G, Trickster\|Charismatic |
| JAP | Yahara Hiromichi | Saori Takebe (Girls und Panzer, Ooarai) | JAP_Saori_Takebe.jpg | G, Cautious\|Skilled Staffer |
| JAP | Arao Okikatsu | Caesar (Girls und Panzer, Ooarai) | JAP_Caesar.jpg | G, Reckless |
| JAP | Tanaka Ryukichi | Momo Kawashima (Girls und Panzer, Ooarai) | JAP_Momo_Kawashima.jpg | G, Politically Connected\|Organizer |
| JAP | Ushijima Mitsuru | Koume Akaboshi (Girls und Panzer, Kuromorimine) | JAP_Koume_Akaboshi.jpg | G, Old Guard\|Skilled Staffer |
| JAP | Cho Isamu | Emi Kojima (Girls und Panzer, Kuromorimine) | JAP_Emi_Kojima.jpg | G, Old Guard\|Reckless\|Harsh Leader\|Infantry Officer |
| JAP | Fujiwara Iwaichi | Anna Iruma (Girls und Panzer, Kuromorimine) | JAP_Anna_Iruma.jpg | G, Panzer Leader\|Armor Officer |
| MAN | Katakura Tadashi | Tanya von Degurechaff (Youjo Senki) | MAN_Tanya_von_Degurechaff.jpg | FM, Brilliant Strategist\|Aggressive Assaulter\|Reckless |
| MAN | Matsumura Tomokatsu | Erich von Rerugen (Youjo Senki) | MAN_Erich_von_Rerugen.jpg | FM, Cautious\|Skilled Staffer\|Organizer |
| MAN | Jengjuurjab | Shinei Nouzen (86 Eighty Six) | MAN_Shinei_Nouzen.jpg | G, War Hero\|Infantry Leader\|Charismatic |
| MAN | Kamata Senichi | Adelheid von Schugel (Youjo Senki) | MAN_Adelheid_von_Schugel.jpg | G, Engineer\|Reckless |
| MAN | Sejima Ryuzo | Viktoriya Serebryakov (Youjo Senki) | MAN_Viktoriya_Serebryakov.jpg | G, Politically Connected\|Skilled Staffer |
| MAN | Akatsuka Toshichi | Matheus Weiss (Youjo Senki) | MAN_Matheus_Weiss.jpg | G, Cautious\|Career Officer |
| MAN | Inomata Jinya | Kurena Kukumila (86 Eighty Six) | MAN_Kurena_Kukumila.jpg | G, Trickster\|Ambusher |
| MAN | Shii Masatsugu | Raiden Shuga (86 Eighty Six) | MAN_Raiden_Shuga.jpg | G, Infantry Leader |
| MAN | Fukasaku Seijiro | Theoto Rikka (86 Eighty Six) | MAN_Theoto_Rikka.jpg | G, Reckless |
| MAN | Tsuchiya Yoshio | Hans von Zettour (Youjo Senki) | MAN_Hans_von_Zettour.jpg | G, Organizer\|Skilled Staffer |
| ITA | Giuseppe Aloia | Anchovy (Girls und Panzer, Anzio Duce) | ITA_Anchovy.jpg | FM, Politically Connected\|Charismatic\|Media Personality |
| GER | Ferdinand Schörner | Erika Itsumi (Girls und Panzer, Kuromorimine) | GER_Erika_Itsumi.jpg | FM, Old Guard\|Harsh Leader\|Aggressive Assaulter |
| AMR | (added 5th general) | Tanya von Degurechaff (Youjo Senki) | AMR_Tanya_von_Degurechaff.jpg | FM, Brilliant Strategist\|Aggressive Assaulter\|Reckless |
| NOR | Eduard Dietl | Minna-Dietlinde Wilcke (Strike Witches, 501st commander) | NOR_Minna_Dietlinde_Wilcke.jpg | FM, Mountaineer\|Organization First\|Politically Connected |
| NOR | Max-Josef Pemsel | Gertrud Barkhorn (Strike Witches, Karlsland) | NOR_Gertrud_Barkhorn.jpg | G, Infantry Leader\|Career Officer |
| NOR | Paul Klatt | Eila Ilmatar Juutilainen (Strike Witches, Suomus) | NOR_Eila_Ilmatar_Juutilainen.jpg | G, Mountaineer\|Infantry Leader |
| HOL | Jürgen Wagner | Erica Hartmann (Strike Witches, Karlsland ultra ace) | HOL_Erica_Hartmann.jpg | FM, Career Officer\|War Hero |
| HOL | Cornelis van Geelkerken | Lynette Bishop (Strike Witches, Britannia) | HOL_Lynette_Bishop.jpg | G, Media Personality\|Urban Assault Specialist |
| HOL | Meinoud Rost van Tonningen | Perrine Clostermann (Strike Witches, Gallia) | HOL_Perrine_Clostermann.jpg | G, Harsh Leader |
| HOL | Henk Feldmeijer | Francesca Lucchini (Strike Witches, Romagna) | HOL_Francesca_Lucchini.jpg | G, Harsh Leader |
| KAZ | Bauryzhan Momyshuly | Katyusha (Girls und Panzer, Pravda commander) | KAZ_Katyusha.jpg | FM, War Hero\|Brilliant Strategist\|Charismatic\|Organizer |
| KAZ | Serikkazy Bekbosunov | Nonna (Girls und Panzer, Pravda vice-commander) | KAZ_Nonna.jpg | G, Reckless\|Trickster |
| KAZ | Mao Anying | Klara (Girls und Panzer, Pravda) | KAZ_Klara.jpg | G, Bearer of Artillery\|Engineer |
| KAZ | Rakhimzhan Qoshqarbaev | Nina (Girls und Panzer, Pravda loader) | KAZ_Nina.jpg | G, Infantry Officer\|Skilled Staffer |
| KAZ | Sagadat Nurmagambetov | Alina (Girls und Panzer, Pravda loader) | KAZ_Alina.jpg | G, Inflexible Strategist\|War Hero\|Organizer |
| KYR | Abdukadyr Urazbekov | Ekaterina (Girls und Panzer, Pravda) | KYR_Ekaterina.jpg | G, Career Officer\|Trickster |
| KYR | Temirlan Alibievich Dzhangildin | Olga (Girls und Panzer, Pravda) | KYR_Olga.jpg | G, Career Officer\|Trickster |
| KYR | Andrei Grebnev | Polina (Girls und Panzer, Pravda) | KYR_Polina.jpg | G, Career Officer\|Trickster |
| KYR | Kaliynur Usenbekov | Natalia (Girls und Panzer, Pravda) | KYR_Natalia.jpg | G, Politically Connected\|Organizer |
| TRK | Anna Kareyev | Chapayev (Azur Lane, Northern Parliament) | TRK_Chapayev.jpg | G, Politically Connected\|Skilled Staffer |
| TRK | Batyr Kurbanovich Sarjaev | Tashkent (Azur Lane, Northern Parliament) | TRK_Tashkent.jpg | G, Politically Connected\|Skilled Staffer |
| TRK | Kurban Durdy | Gangut (Azur Lane, Northern Parliament) | TRK_Gangut.jpg | G, Politically Connected\|Skilled Staffer |
| TRK | Sobir Rakhimovo | Sovetskaya Rossiya (Azur Lane, Northern Parliament) | TRK_Sovetskaya_Rossiya.jpg | G, Politically Connected\|Skilled Staffer |
| UZB | Azim Rakhimov | Sovetskaya Belorussiya (Azur Lane, Northern Parliament) | UZB_Sovetskaya_Belorussiya.jpg | G, Politically Connected\|Infantry Leader |
| UZB | Vildan Saidovich Khabiev | Murmansk (Azur Lane, Northern Parliament) | UZB_Murmansk.jpg | G, Politically Connected\|Infantry Leader |
| TAR | Farakh Kamaldinov | Avrora (Azur Lane, Northern Parliament) | TAR_Avrora.jpg | FM, Inflexible Strategist\|War Hero\|Organizer\|Defensive Doctrine |
| TAR | Mansur Abdullin | Pamiat Merkuria (Azur Lane, Northern Parliament) | TAR_Pamiat_Merkuria.jpg | G, Reckless\|Commando |
| MAG | Alexander Pavlov | Kirov (Azur Lane, Northern Parliament) | MAG_Kirov.jpg | FM, Career Officer\|Mountaineer\|Infantry Leader\|Defensive Doctrine |
| MAG | Andrey Vrastil | Tallinn (Azur Lane, Northern Parliament) | MAG_Tallinn.jpg | G, Reckless\|Hill Fighter |
| MAG | Konstantin Kuznetsov | Grozny (Azur Lane, Northern Parliament) | MAG_Grozny.jpg | G, Inflexible Strategist\|Trickster |
| MAG | Yuri Vitvitsky | Minsk (Azur Lane, Northern Parliament) | MAG_Minsk.jpg | G, Cautious\|Infantry Leader |
| IRE | Seán MacEoin | Medb (Fate/Grand Order, Rider) | IRE_Medb.jpg | FM, Organizer\|Skilled Staffer\|Infantry Officer |
| IRE | Carl O'Sullivan | Cú Chulainn (Fate/stay night, Lancer) | IRE_Cu_Chulainn.jpg | G, War Hero\|Infantry Officer\|Career Officer |
| IRE | Pat Quinlan | Diarmuid Ua Duibhne (Fate/Zero, Lancer) | IRE_Diarmuid_Ua_Duibhne.jpg | G, Commando\|Brilliant Strategist\|Cautious |
| IRE | William O'Callaghan | Fergus mac Róich (Fate/Grand Order, Saber) | IRE_Fergus_mac_Roich.jpg | G, Brilliant Strategist\|Organizer |
| FRS | Charles Huntziger | Jeanne d'Arc (Fate/Apocrypha, Ruler) | FRS_Jeanne_dArc.jpg | FM, Old Guard\|Offensive Doctrine |
| FRS | Marcel Carpentier | Jeanne d'Arc Alter (Fate/Grand Order, Avenger) | FRS_Jeanne_dArc_Alter.jpg | FM, Offensive Doctrine |
| FRS | Raoul Salan | Napoléon (Fate/Grand Order, Archer) | FRS_Napoleon.jpg | FM, Organizer\|Fast Planner\|Charismatic |
| FRS | Paul Ély | Chevalier d'Eon (Fate/Grand Order, Saber) | FRS_Chevalier_dEon.jpg | G, Commando\|Desert Fox |
| FRS | Marcel Alessandri | Gilles de Rais (Fate/Grand Order, Saber) | FRS_Gilles_de_Rais.jpg | G, Old Guard\|Jungle Rat |
| FRD | Henri Curiel | Edmond Dantès (Fate/Grand Order, Avenger) | FRD_Edmond_Dantes.jpg | G, Politically Connected |
| FRD | Francis Jeanson | Charlemagne (Fate/Grand Order, Saber) | FRD_Charlemagne.jpg | G, Organizer |
| FRD | Valéry Giscard d'Estaing | Astolfo (Fate/Apocrypha, Rider) | FRD_Astolfo.jpg | G, (none) |
| FRV | Regis Debray | Rena Andou (Girls und Panzer, BC Freedom) | FRV_Rena_Andou.jpg | FM, Reckless\|Commando\|Guerrilla Fighter |
| FRV | Alain Geismar | Charlotte Corday (Fate/Grand Order, Assassin) | FRV_Charlotte_Corday.jpg | G, (none) |
| FRV | Jacques Sauvageot | Charles-Henri Sanson (Fate/Grand Order, Assassin) | FRV_Charles_Henri_Sanson.jpg | G, (none) |
| ALG | Antoine Argoud | Marie (Girls und Panzer, BC Freedom commander) | ALG_Marie.jpg | G, Old Guard\|Infantry Officer |
| ALG | Jean Gardes | Algérie (Azur Lane, Vichya Dominion) | ALG_Algerie.jpg | G, Old Guard\|Infantry Officer |
| ALG | Joseph Broizat | Bradamante (Fate/Grand Order, Lancer) | ALG_Bradamante.jpg | G, Old Guard\|Infantry Officer |
| ALG | Marcel Bigeard | Roland (Fate/Grand Order, Saber) | ALG_Roland.jpg | G, Old Guard\|Infantry Officer |
| POL | Kazimierz Sosnkowski | Jajka (Girls und Panzer, Bonple commander) | POL_Jajka.jpg | FM, Logistics Wizard\|Thorough Planner |
| POL | Mieczysław Boruta-Spiechowicz | Maiko (Girls und Panzer, Bonple commander) | POL_Maiko.jpg | FM, (none) |
| POL | Kazimierz Iranek-Osmecki | Margaret Nearl (Arknights, Kazimierz Radiant Knight) | POL_Margaret_Nearl.jpg | G, (none) |
| POL | Stanisław Jankowski | Młynar Nearl (Arknights, Kazimierz) | POL_Mlynar_Nearl.jpg | G, (none) |
| POL | Witold Pilecki | Zofia Nearl (Arknights, Kazimierz Whislash) | POL_Zofia_Nearl.jpg | G, (none) |
| SLO | Ferdinand Čatloš | Gretel Jeckeln (Schwarzesmarken, 666th Political Officer) | SLO_Gretel_Jeckeln.jpg | FM, Security Minister |
| SLO | Ján Golian | Irisdina Bernhard (Schwarzesmarken, 666th commander) | SLO_Irisdina_Bernhard.jpg | G, (none) |
| SLO | Ján Nálepka | Theodor Eberbach (Schwarzesmarken, 666th) | SLO_Theodor_Eberbach.jpg | G, (none) |
| SLO | Martin Dzúr | Katia Waldheim (Schwarzesmarken, 666th) | SLO_Katia_Waldheim.jpg | G, (none) |
| GGN | Georg von Küchler | Peter Strasser (Azur Lane, Iron Blood) | GGN_Peter_Strasser.jpg | FM, Bearer of Artillery\|Old Guard\|Long in the Tooth |
| GGN | Leo Geyr von Schweppenburg | Roon (Azur Lane, Iron Blood) | GGN_Roon.jpg | G, Armor Officer\|Panzer Savant\|Panzer Leader\|Panzer Expert |
| GGN | Walter Fries | Mainz (Azur Lane, Iron Blood) | GGN_Mainz.jpg | G, Trickster\|Ranger |
| GGN | Eccard Freiherr von Gablenz | Odin (Azur Lane, Iron Blood) | GGN_Odin.jpg | G, Politically Shunned |
| GGN | Walter Lichel | Leipzig (Azur Lane, Iron Blood) | GGN_Leipzig.jpg | G, Long in the Tooth |
| FFR | Charles de Gaulle | Richelieu (Azur Lane, Iris Libre Cardinal) | FFR_Richelieu.jpg | FM, Old Guard\|Desert Fox\|War Hero\|Panzer Leader |
| FFR | Jean Touzet du Vigier | Jean Bart (Azur Lane, Vichya Dominion flagship) | FFR_Jean_Bart.jpg | FM, Old Guard\|Desert Fox\|Expert Delegator |
| FFR | Philippe Leclerc | Saint Louis (Azur Lane, Iris Libre) | FFR_Saint_Louis.jpg | FM, Old Guard\|Desert Fox\|Organizer\|Logistics Wizard\|Politically Connected |
| FFR | Jacques Massu | Clemenceau (Azur Lane, Tribunal) | FFR_Clemenceau.jpg | FM, Old Guard\|Jungle Rat |
| FFR | Louis Napoléon | Champagne (Azur Lane, Iris Libre) | FFR_Champagne.jpg | FM, Desert Fox\|Politically Connected |
| FFR | Marie-Pierre Kœnig | Gascogne (Azur Lane, Vichya Dominion) | FFR_Gascogne.jpg | FM, Old Guard\|Desert Fox\|Panzer Leader |
| FFR | André Zeller | Dunkerque (Azur Lane, Vichya Dominion) | FFR_Dunkerque.jpg | G, Old Guard\|Desert Fox\|Infantry Officer |
| FFR | Edgard de Larminat | Joffre (Azur Lane, Vichya Dominion) | FFR_Joffre.jpg | G, Old Guard\|Desert Fox\|Bearer of Artillery |
| FFR | Georges Catroux | Brest (Azur Lane, Iris Libre) | FFR_Brest.jpg | G, Old Guard\|Skilled Staffer\|Desert Fox |
| FFR | Joseph de Goislard de Monsabert | Le Triomphant (Azur Lane, Iris Libre) | FFR_Le_Triomphant.jpg | G, Old Guard\|Desert Fox\|Infantry Officer\|Infantry Leader\|Infantry Expert |
| FFR | Maurice Challe | Surcouf (Azur Lane, Iris Libre) | FFR_Surcouf.jpg | G, Old Guard\|Desert Fox\|Trickster |
| FFR | Raoul Magrin-Vernerey | Le Terrible (Azur Lane, Iris Libre) | FFR_Le_Terrible.jpg | G, Old Guard\|Desert Fox\|Infantry Officer |
| FFR | Gaston Palewski | La Galissonnière (Azur Lane, Vichya Dominion) | FFR_La_Galissonniere.jpg | G, Old Guard\|Desert Fox\|Politically Connected |
| FSR | José Arturo Márquez de Prado y Pareja | El (Girls und Panzer, Blue Division commander) | FSR_El.jpg | G, (none) |
| FSR | Miguel Javier Urmeneta | Viridiana (Girls und Panzer, Blue Division) | FSR_Viridiana.jpg | G, (none) |
| FSR | Ricardo Pardo Zancada | Indigo (Arknights, Iberia) | FSR_Indigo.jpg | G, (none) |
| FSR | José Luis Zamanillo | Highmore (Arknights, Iberia) | FSR_Highmore.jpg | G, Politically Connected |
| SPR | José Miguel Vega Rodríguez | Irene (Arknights, Iberia Inquisitor) | SPR_Irene.jpg | FM, Politically Connected\|Special Forces Leader |
| SPR | José María Sáenz de Tejada | Thorns (Arknights, Iberia) | SPR_Thorns.jpg | G, (none) |
| SPR | José Rodrigo Rodrigo | Lumen (Arknights, Iberia) | SPR_Lumen.jpg | G, Infantry Officer |
| SPR | Francisco Sintes Obrador | Weedy (Arknights, Iberia) | SPR_Weedy.jpg | G, Bearer of Artillery |
| SPR | Guillermo Quintana Lacaci | Elysium (Arknights, Iberia) | SPR_Elysium.jpg | G, Infantry Officer |
| SPR | Luis Pinilla Soliveres | Glaucus (Arknights, Iberia) | SPR_Glaucus.jpg | G, Infantry Officer |
| TBA | José Mata Castro | Monkey D. Dragon (One Piece, Revolutionary Army Supreme Commander) | TBA_Monkey_D_Dragon.jpg | FM, Partisan Commander |
| TBA | Felipe Matarranz González | Sabo (One Piece, Revolutionary Army Chief of Staff) | TBA_Sabo.jpg | G, Partisan Commander |
| TBA | José Vitini Flórez | Emporio Ivankov (One Piece, Revolutionary Army Grand Line Commander) | TBA_Emporio_Ivankov.jpg | G, Partisan Commander |
| TBA | Baldomero Fernández Ladreda | Koala (One Piece, Revolutionary Army Assistant Officer) | TBA_Koala.jpg | G, Partisan Commander |
| TBA | Manuel Zapico | Karasu (One Piece, Revolutionary Army North Army Commander) | TBA_Karasu.jpg | G, Partisan Commander |
| RPP | Clodomir Sá Viana de Alvarenga | São Martinho (Azur Lane, Tempesta Portuguese Galleon) | RPP_Sao_Martinho.jpg | FM, (none) |
| RPP | Francisco da Costa Gomes | Royal Fortune (Azur Lane, Tempesta) | RPP_Royal_Fortune.jpg | FM, Career Officer |
| RPP | Altino Pinto de Magalhães | Golden Hind (Azur Lane, Tempesta) | RPP_Golden_Hind.jpg | G, Infantry Officer |
| RPP | António Pires Veloso | Mary Celeste (Azur Lane, Tempesta) | RPP_Mary_Celeste.jpg | G, Organizer\|Harsh Leader |
| RPP | Ernesto Melo Antunes | Fancy (Azur Lane, Tempesta) | RPP_Fancy.jpg | G, Anti-Fascist\|Trickster |
| RPP | João Varela Gomes | Adventure Galley (Azur Lane, Tempesta) | RPP_Adventure_Galley.jpg | G, Reckless |
| PPR | Vasco Gonçalves | Francis Drake (Fate/Grand Order, Rider) | PPR_Francis_Drake.jpg | FM, Politically Connected |
| PPR | Carlos Antunes | Bartholomew Roberts (Fate/Grand Order, Rider) | PPR_Bartholomew_Roberts.jpg | FM, Politically Connected\|Communist Vanguard |
| PPR | António Arnao Metello | Andreana (Arknights, Iberia) | PPR_Andreana.jpg | G, Engineer |
| PPR | António Pedro Ferreira | Whisperain (Arknights, Iberia) | PPR_Whisperain.jpg | G, (none) |
| PPR | Mário Tomé | Blue Poison (Arknights, Iberia) | PPR_Blue_Poison.jpg | G, Anti-Fascist\|Guerrilla Veteran\|Trickster |
| PPR | Rui d'Espiney | Tulip (Arknights, Iberia) | PPR_Tulip.jpg | G, (none) |
| SPS | Carlos Iniesta Cano | Coyote Starrk (Bleach, Primera Espada) | SPS_Coyote_Starrk.jpg | FM, Infantry Officer |
| SPS | Jaime Bofill-Gasset y Amil | Baraggan Louisenbairn (Bleach, Segunda Espada) | SPS_Baraggan_Louisenbairn.jpg | FM, (none) |
| SPS | Jaime Milans del Bosch | Tier Harribel (Bleach, Tercera Espada) | SPS_Tier_Harribel.jpg | FM, Armor Officer |
| SPS | Juan Atarés Peña | Ulquiorra Cifer (Bleach, Cuarta Espada) | SPS_Ulquiorra_Cifer.jpg | FM, Politically Connected |
| SPS | Agustín Aznar | Nnoitra Gilga (Bleach, Quinta Espada) | SPS_Nnoitra_Gilga.jpg | G, (none) |
| SPS | Luis Torres Rojas | Grimmjow Jaegerjaquez (Bleach, Sexta Espada) | SPS_Grimmjow_Jaegerjaquez.jpg | G, (none) |
| SPS | Ángel Ramírez de Cartagena y Marcaida | Nelliel Tu Odelschwanck (Bleach, former Tercera Espada) | SPS_Nelliel_Tu_Odelschwanck.jpg | G, (none) |
| POR | Avelino Barbieri Cardoso | Saint Carmen (Arknights, Saint of Iberia) | POR_Saint_Carmen.jpg | FM, Old Guard |
| POR | Kaúlza de Arriaga | Gladiia (Arknights, Abyssal Hunters Consul) | POR_Gladiia.jpg | G, Logistics Wizard\|Harsh Leader\|Anti-Communist |
| POR | Luís Maria da Câmara Pina | Ulpianus (Arknights, Abyssal Hunters 3rd Squad Captain) | POR_Ulpianus.jpg | G, Old Guard |
| POR | Manuel Gomes de Araújo | Skadi (Arknights, Abyssal Hunters) | POR_Skadi.jpg | G, Politically Connected\|Infantry Officer |
| POR | Aires Fernandes Martins | Underflow (Arknights, Aegir Warden) | POR_Underflow.jpg | G, Engineer |
| POR | Fernando da Silva Pais | Specter (Arknights, Abyssal Hunters) | POR_Specter.jpg | G, Anti-Communist\|Harsh Leader |
| POR | José de Oliveira Vitoriano | Mizuki (Arknights, Caerula Arbor) | POR_Mizuki.jpg | G, Partisan Commander\|Trickster\|Guerrilla Fighter\|Communist Vanguard |
| GNS | Kaúlza de Arriaga | Queen Anne's Revenge (Azur Lane, Tempesta) | GNS_Queen_Annes_Revenge.jpg | FM, Old Guard |
| GNS | João de Almeida Bruno | Ganj-i-Sawai (Azur Lane, Tempesta) | GNS_Ganj_i_Sawai.jpg | FM, (none) |
| GNS | José Manuel Bettencourt Rodrigues | Pearl (Azur Lane, Tempesta) | GNS_Pearl.jpg | G, Politically Connected |
| GNS | Silvino Silvério Marques | Portsmouth Adventure (Azur Lane, Tempesta) | GNS_Portsmouth_Adventure.jpg | G, Politically Connected |
| GNS | Guilherme Almor de Alpoim Calvão | Amity (Azur Lane, Tempesta) | GNS_Amity.jpg | G, Reckless |
| GNS | Jaime Neves | Royal James (Azur Lane, Tempesta) | GNS_Royal_James.jpg | G, (none) |
| GNS | Rafael Ferreira Durão | Lyme (Azur Lane, Tempesta) | GNS_Lyme.jpg | G, (none) |
| IBR | Agustín Muñoz Grandes | Sosuke Aizen (Bleach, Las Noches Supreme Commander) | IBR_Sosuke_Aizen.jpg | FM, Organizer\|Thorough Planner\|Old Guard |
| IBR | Carlos Asensio Cabanillas | Gin Ichimaru (Bleach, Las Noches Army Commander) | IBR_Gin_Ichimaru.jpg | G, Desert Fox\|Old Guard |
| IBR | António de Spínola | Kaname Tosen (Bleach, Las Noches Army Commander) | IBR_Kaname_Tosen.jpg | G, (none) |
| IBR | Camilo Alonso Vega | High Inquisitor Dario (Arknights, Iberia Inquisition) | IBR_Dario.jpg | G, Old Guard |
| IBR | Mohammed ben Mizzian | Cavendish (One Piece, Dressrosa Grand Fleet) | IBR_Cavendish.jpg | G, Old Guard\|Cavalry Officer |
| IBR | Rafael García Valiño | Vergo (One Piece, Donquixote Family) | IBR_Vergo.jpg | G, Old Guard |
| IBR | Santiago Amado Lóriga | Pica (One Piece, Donquixote Family) | IBR_Pica.jpg | G, Old Guard\|Mountaineer |
| IBR | Afonso Almeida Fernandes | Avicebron (Fate/Apocrypha, Caster of Málaga) | IBR_Avicebron.jpg | G, Engineer |
| IBR | Alberto de Andrade e Silva | Tristana (Girls und Panzer, Blue Division) | IBR_Tristana.jpg | G, (none) |
| IBR | Alfonso Armada | Lucilla (Arknights, Aegir Consul) | IBR_Lucilla.jpg | G, Politically Connected |
| IBR | Camilo Menéndez Tolosa | Deepcolor (Arknights, Aegir) | IBR_Deepcolor.jpg | G, (none) |
| IBR | Francisco Coloma Gallegos | Christopher Columbus (Fate/Grand Order, Rider) | IBR_Christopher_Columbus.jpg | G, Desert Fox |
| IBR | Francisco da Costa Gomes | Donquixote Rosinante (One Piece, Corazon) | IBR_Donquixote_Rosinante.jpg | G, Infantry Officer |
| IBR | Juan Castañón de Mena | Rose Salt (Arknights, Iberia) | IBR_Rose_Salt.jpg | G, (none) |
| IBR | Julio Salvador y Díaz-Benjumea | Purestream (Arknights, Aegir) | IBR_Purestream.jpg | G, (none) |
| IBR | Manuel Díez-Alegría Gutiérrez | Szayelaporro Granz (Bleach, Octava Espada) | IBR_Szayelaporro_Granz.jpg | G, Engineer |
| IBR | Ángel González de Mendoza Dorvier | Senor Pink (One Piece, Donquixote Family) | IBR_Senor_Pink.jpg | G, Career Officer |
| MOR | Mohamed Oukfir | Passenger (Arknights, Sargon Desert) | MOR_Passenger.jpg | FM, (none) |
| MOR | Abdeslam Ben Amar | Narantuya (Arknights, Sargon Menat-Ha'mait) | MOR_Narantuya.jpg | G, (none) |
| MOR | Ahmed Dlimi | Carnelian (Arknights, Sargon Desert) | MOR_Carnelian.jpg | G, Harsh Leader\|Politically Connected |
| MOR | Benhammou El Kettani | Heavyrain (Arknights, Sargon) | MOR_Heavyrain.jpg | G, (none) |
| MOR | Driss ben Omar | Beeswax (Arknights, Sargon Desert) | MOR_Beeswax.jpg | G, Politically Connected |
| MOR | Mohamed Bachir El Bouhali | Manticore (Arknights, Sargon Desert) | MOR_Manticore.jpg | G, Desert Fox |
| GRE | Phaedon Gizikis | Iskandar (Fate/Zero, Rider — King of Conquerors) | GRE_Iskandar.jpg | FM, Politically Connected |
| GRE | Georgios Papadopoulos | Odysseus (Fate/Grand Order, Rider) | GRE_Odysseus.jpg | G, (none) |
| GRE | Nikolaos Bourantas | Chiron (Fate/Apocrypha, Archer) | GRE_Chiron.jpg | G, Organizer\|Irregulars Officer |
| GRE | Georgios Poulos | Achilles (Fate/Apocrypha, Rider) | GRE_Achilles.jpg | G, Cavalry Leader\|Reckless\|Harsh Leader\|Irregulars Officer |
| GRE | Panos Katsareas | Leonidas I (Fate/Grand Order: Babylonia, Lancer) | GRE_Leonidas_I.jpg | G, (none) |
| GRE | Antonios Dagoulas | Penthesilea (Fate/Grand Order, Berserker) | GRE_Penthesilea.jpg | G, Harsh Leader\|Bande Leader\|Irregulars Officer |
| GRE | Grigoris Sourlas | Atalanta (Fate/Apocrypha, Archer) | GRE_Atalanta.jpg | G, Hill Fighter\|Harsh Leader\|Bande Leader\|Irregulars Officer |
| GRE | Takis Makedonas | Jason (Fate/Grand Order: Atlantis, Saber) | GRE_Jason.jpg | G, Bande Leader\|Trickster\|Irregulars Officer |
| GRE | Xenofon Giosmas | Caenis (Fate/Grand Order: Olympus, Lancer) | GRE_Caenis.jpg | G, Bande Leader\|Irregulars Officer |
| SYR | Adib al-Shishakli | Zenobia (Fate/Grand Order, Archer — Queen of Palmyra) | SYR_Zenobia.jpg | FM, Defensive Doctrine\|Politically Connected\|War Hero |
| TUR | Cemal Gürsel | Zağanos Pasha (Altair: A Record of Battles, Türkiye Vizier) | TUR_Zaganos.jpg | FM, Security Minister\|Cautious\|Organizer\|Fast Planner |
| TUR | Rüştü Erdelhun | Tuğrul Mahmut (Altair: A Record of Battles, Türkiye Pasha) | TUR_Mahmut.jpg | FM, Organizer\|Logistics Wizard\|War Hero\|Infantry Officer |
| TUR | Cevdet Sunay | Selimiye (Azur Lane, Tempesta Ottoman/Turkish Ship) | TUR_Selimiye.jpg | G, Old Guard\|War Hero\|Panzer Savant\|Offensive Doctrine |
| TUR | Cemal Tural | Hektor (Fate/Grand Order, Lancer of Troy) | TUR_Hektor.jpg | G, Infantry Expert |
| TUR | Kenan Evren | Kara Kanat Süleyman (Altair: A Record of Battles, Black Wings) | TUR_Suleyman.jpg | G, Media Personality\|Guerrilla Fighter |
| TUR | Memduh Tağmaç | Abiriga (Altair: A Record of Battles) | TUR_Abiriga.jpg | G, Panzer Leader |
| TUR | Seyfi Kurtbek | Riyala Bey (Azur Lane, Tempesta Ottoman Flagship) | TUR_Riyala_Bey.jpg | G, (none) |
| PER | Gholam-Ali Oveissi | Narsus (The Heroic Legend of Arslan, Pars Royal Strategist) | PER_Narsus.jpg | G, Brilliant Strategist\|Infantry Leader |
| PER | Abbas Gharabaghi | Arslan (The Heroic Legend of Arslan, Crown Prince of Pars) | PER_Arslan.jpg | G, Skilled Staffer\|Infantry Leader |
| PER | Bahram Aryana | Daryun (The Heroic Legend of Arslan, Marzban of Pars) | PER_Daryun.jpg | G, War Hero\|Media Personality\|Infantry Leader |
| PER | Nematollah Nassiri | Gieve (The Heroic Legend of Arslan, Pars) | PER_Gieve.jpg | G, Politically Connected\|Trickster |
| PER | Abdolali Badrei | Kishward (The Heroic Legend of Arslan, Marzban of Pars) | PER_Kishward.jpg | G, Commando\|Cavalry Leader |
| PER | Ali Neshat | Hilmes (The Heroic Legend of Arslan, Silvermask) | PER_Hilmes.jpg | G, Inflexible Strategist\|Trickster |
| PER | Gholam-Reza Azhari | Jaswant (The Heroic Legend of Arslan) | PER_Jaswant.jpg | G, Cautious |
| PER | Hossein Fardoust | Elam (The Heroic Legend of Arslan) | PER_Elam.jpg | G, Politically Connected\|Urban Assault Specialist |
| PER | Jafar Shafaghat | Arash (Fate/Grand Order, Archer of Mount Damavand) | PER_Arash.jpg | G, Mountaineer |
| PER | Farajollah Rasaei | Darius III (Fate/Grand Order, Berserker — King of Persia) | PER_Darius_III.jpg | G, (none) |
| IRI | Mostafa Chamran | Hassan of the Hundred Personas (Fate/Zero, Hashashin of Alamut) | IRI_Hundred_Personas.jpg | G, Reckless\|Trickster\|Guerrilla Fighter |
| IRI | Qasem-Ali Zahirnejad | First Hassan (Fate/Grand Order, Old Man of the Mountain — Alamut) | IRI_First_Hassan.jpg | G, Inflexible Strategist\|Infantry Leader |
| IRI | Hossein Hassani Sa'di | Hassan of the Shining Star (Fate/Grand Order, Hashashin of Alamut) | IRI_Shining_Star.jpg | G, Brilliant Strategist\|Panzer Leader |
| IRI | Mohsen Rafighdoost | Hassan of the Cursed Arm (Fate/stay night, Hashashin of Alamut) | IRI_Cursed_Arm.jpg | G, Commando\|Engineer |
| IRI | Valiollah Fallahi | Hassan of the Serenity (Fate/Prototype, Hashashin of Alamut) | IRI_Serenity.jpg | G, Infantry Leader\|Hill Fighter |
| IRL | Teymur Bakhtiar | Shirin Bakhtiar (Mobile Suit Gundam 00, Azadistan Reformist Advisor) | IRL_Shirin_Bakhtiar.jpg | FM, Career Officer\|Trickster\|Organizer |
| IRL | Mohammad Salimi | Sumeragi Lee Noriega (Mobile Suit Gundam 00, Celestial Being Tactical Forecaster) | IRL_Sumeragi_Lee_Noriega.jpg | FM, Cautious\|Engineer |
| IRL | Taghi Riahi | Marina Ismail (Mobile Suit Gundam 00, Sovereign of Azadistan) | IRL_Marina_Ismail.jpg | G, Media Personality\|Old Guard\|Trickster |
| IRL | Ali Shahbazi | Lockon Stratos (Mobile Suit Gundam 00, Celestial Being) | IRL_Lockon_Stratos.jpg | G, Infantry Leader |
| IRL | Mohammad-Vali Gharani | Setsuna F. Seiei (Mobile Suit Gundam 00, Krugis/Azadistan) | IRL_Setsuna_F_Seiei.jpg | G, Commando\|Hill Fighter |
| IRC | Fereydoun Djam | Étoile (The Heroic Legend of Arslan, Knight) | IRC_Etoile.jpg | G, Career Officer\|Infantry Leader |
| IRC | Mousa Namjoo | Tahamine (The Heroic Legend of Arslan, Queen of Pars) | IRC_Tahamine.jpg | G, Organizer\|Skilled Staffer |
| IRB | Sher Mohammed Marri | Ali al-Saachez (Mobile Suit Gundam 00, Guerrilla Mercenary) | IRB_Ali_al_Saachez.jpg | G, Trickster\|Guerrilla Fighter |
| CAU | Josias zu Waldeck und Pyrmont | Emden (Azur Lane, Iron Blood SMS Cruiser) | CAU_Emden.jpg | FM, Old Guard\|Politically Connected\|Harsh Leader |
| CAU | Eduard Deisenhofer | Brünhilde (Azur Lane, Iron Blood O-class Battlecruiser) | CAU_Brunhilde.jpg | G, Brilliant Strategist\|Panzer Leader |
| CAU | Heinz Groth | Blücher (Azur Lane, Iron Blood Heavy Cruiser — Alpine) | CAU_Blucher.jpg | G, Winter Specialist\|Mountaineer |
| CAU | Hubert Lanz | Seydlitz (Azur Lane, Iron Blood SMS Battlecruiser) | CAU_Seydlitz.jpg | G, Old Guard\|Career Officer\|Offensive Doctrine |
| CAU | Josef Salminger | Yorck (Azur Lane, Iron Blood SMS Armored Cruiser) | CAU_Yorck.jpg | G, Infantry Leader\|Mountaineer\|Ambusher |
| CAU | Hermann Kreß | Lützow (Azur Lane, Iron Blood SMS Battlecruiser) | CAU_Lutzow.jpg | G, Old Guard\|Mountaineer |
| CAU | Rudolf Konrad | Elbing (Azur Lane, Iron Blood SMS Cruiser) | CAU_Elbing.jpg | G, Old Guard\|Mountaineer |
| FUK | Yuriy Horlis | Patriot (Arknights, Guerrilla Field Marshal) | FUK_Patriot.jpg | FM, War Hero\|Charismatic |
| FUK | Taras Bulba-Borovets | Talulah (Arknights, Partisan Movement Leader) | FUK_Talulah.jpg | FM, Politically Connected\|Charismatic |
| FUK | Adam Volovodovyk | FrostNova (Arknights, Yeti Squadron Partisan Commander) | FUK_FrostNova.jpg | G, Partisan Commander\|Media Personality |
| FUK | Kyrylo Sygolenko | Ines (Arknights, Shadow Reconnaissance Organizer) | FUK_Ines.jpg | G, Partisan Commander\|Trickster\|Organizer |
| FUK | Leonid Scherbatiuk | Hoederer (Arknights, Rebel Mercenary Commander) | FUK_Hoederer.jpg | G, Partisan Commander |
| FUK | Mykhailo Kvasha | W (Arknights, Demolitions Partisan Leader) | FUK_W.jpg | G, Partisan Commander\|Trickster\|Organizer |
| FUK | Mykola Tarhoniy | Crownslayer (Arknights, Guerrilla Infiltrator) | FUK_Crownslayer.jpg | G, Guerrilla Fighter |
| FUK | Petro Solovey | Mudrock (Arknights, Sarkaz Sapper Commander) | FUK_Mudrock.jpg | G, Engineer |
| FUK | Sydir Palamarchuk | Faust (Arknights, Phantom Crossbowmen Officer) | FUK_Faust.jpg | G, Infantry Officer |
| FUK | Halyna Petrenko-Kukharchuk | Nine (Arknights, Neo-Reunion Guerrilla Commander) | FUK_Nine.jpg | G, Guerrilla Fighter |
| UKR | Paul Reichelt | Kar98k (Girls' Frontline, German Rifle T-Doll) | UKR_Kar98k.jpg | FM, Infantry Expert\|Infantry Officer\|Infantry Leader\|War Hero |
| UKR | Theodor Kretschmer | StG44 (Girls' Frontline, German Sturmgewehr T-Doll) | UKR_StG44.jpg | FM, Armor Officer\|Panzer Leader\|Panzer Expert\|Organization First |
| UKR | Albert Brux | MP40 (Girls' Frontline, German Submachine Gun T-Doll) | UKR_MP40.jpg | G, Armor Officer\|Panzer Leader |
| UKR | Albrecht Mertz von Quirnheim | P08 (Girls' Frontline, German Luger Officer Sidearm T-Doll) | UKR_P08.jpg | G, Politically Connected\|Organizer |
| UKR | Gerhard Franz | MG42 (Girls' Frontline, German Machine Gun T-Doll) | UKR_MG42.jpg | G, Trickster\|Harsh Leader |
| UKR | Hermann-Heinrich Behrend | G43 (Girls' Frontline, German Gewehr 43 T-Doll) | UKR_G43.jpg | G, Old Guard\|War Hero\|Infantry Leader |
| UKR | Karl Koetz | FG42 (Girls' Frontline, German Fallschirmjägergewehr T-Doll) | UKR_FG42.jpg | G, Infantry Officer\|Infantry Leader |
| UKR | Alexander Conrady | P38 (Girls' Frontline, German Walther P38 T-Doll) | UKR_P38.jpg | G, Infantry Officer |
| UKR | Hans-Joachim Kahler | MG34 (Girls' Frontline, German Machine Gun T-Doll) | UKR_MG34.jpg | G, Old Guard\|Cautious |
| UKR | Willy Riedel | PzB 39 (Girls' Frontline, German Anti-Tank Rifle T-Doll) | UKR_PzB_39.jpg | G, Armor Officer\|Panzer Leader\|Combined Arms Expert |
| UKS | Zakhar Slyusarenko | Sevastopol (Azur Lane, Black Sea Gangut-class Battleship) | UKS_Sevastopol.jpg | FM, War Hero\|Offensive Doctrine\|Panzer Leader |
| UKS | Oleksiy Roman | Poltava (Azur Lane, Gangut-class Battleship — Poltava) | UKS_Poltava.jpg | G, Armor Officer\|Politically Connected |
| UKS | Mykola Taranushchenko | Kiev (Azur Lane, Mykolaiv-built Project 48 Destroyer Leader) | UKS_Kiev.jpg | G, Partisan Commander |
| UKS | Vasyl Horban | Voroshilov (Azur Lane, Mykolaiv-built Black Sea Cruiser) | UKS_Voroshilov.jpg | G, Armor Officer\|Panzer Leader |
| UKS | Mykola Symonenko | Soobrazitelny (Azur Lane, Mykolaiv-built Black Sea Guards Destroyer) | UKS_Soobrazitelny.jpg | G, Guerrilla Fighter |
| UKS | Oleksiy Fedorov | Ognevoy (Azur Lane, Mykolaiv-built Black Sea Destroyer) | UKS_Ognevoy.jpg | G, Guerrilla Fighter |
| OST | Maximilian von Edelsheim | Regensburg (Azur Lane, Iron Blood Light Cruiser) | OST_Regensburg.jpg | FM, (none) |
| OST | Nikolaus Heilmann | Felix Schultz (Azur Lane, Iron Blood Destroyer Leader) | OST_Felix_Schultz.jpg | FM, (none) |
| OST | Franz Bäke | Otto von Alvensleben (Azur Lane, Iron Blood Scout Cruiser) | OST_Otto_von_Alvensleben.jpg | FM, (none) |
| OST | Friedrich Jeckeln | Weser (Azur Lane, Iron Blood Light Carrier) | OST_Weser.jpg | FM, Skilled Staffer |
| OST | Karl Plagge | Jade (Azur Lane, Iron Blood Light Carrier) | OST_Jade.jpg | FM, Engineer\|Scavenger\|Organization First |
| OST | Otto-Heinrich Drechsler | Elbe (Azur Lane, Iron Blood Light Carrier) | OST_Elbe.jpg | FM, Offensive Doctrine |
| OST | Ernst-Günther Baade | Königsberg (Azur Lane, Iron Blood Baltic Light Cruiser) | OST_Konigsberg.jpg | FM, (none) |
| OST | Adolf Ax | Magdeburg (Azur Lane, Iron Blood Light Cruiser) | OST_Magdeburg.jpg | G, (none) |
| OST | Heinrich Borgmann | Nürnberg (Azur Lane, Iron Blood Light Cruiser) | OST_Nurnberg.jpg | G, (none) |
| OST | Oskar-Hubert Denhardt | Duisburg (Azur Lane, Iron Blood Light Cruiser) | OST_Duisburg.jpg | G, Politically Connected\|Panzer Leader\|Panzer Expert |
| OST | Franz Augsberger | Alvitr (Azur Lane, Iron Blood Battlecruiser) | OST_Alvitr.jpg | G, (none) |
| OST | Günther Pape | Karlsruhe (Azur Lane, Iron Blood Light Cruiser) | OST_Karlsruhe.jpg | G, (none) |
| OST | Heinz Brandt | Köln (Azur Lane, Iron Blood Light Cruiser) | OST_Koln.jpg | G, (none) |
| OST | Max Liedtke | Z46 (Azur Lane, Iron Blood Destroyer) | OST_Z46.jpg | G, Panzer Leader\|Organizer |
| OST | Wolf Hagemann | Z35 (Azur Lane, Iron Blood Destroyer) | OST_Z35.jpg | G, (none) |
| OST | Josef Moll | Z24 (Azur Lane, Iron Blood Destroyer) | OST_Z24.jpg | G, (none) |
| OST | Kārlis Lobe | Z25 (Azur Lane, Iron Blood Destroyer) | OST_Z25.jpg | G, (none) |
| MST | Wilm Hosenfeld | Maes Hughes (Fullmetal Alchemist: Brotherhood) | MST_Maes_Hughes.jpg | G, War Hero\|Cautious\|Skilled Staffer |
| UPO | Abba Kovner | Negev (Girls' Frontline, Squad Negev Leader) | UPO_Negev.jpg | FM, Logistics Wizard |
| UPO | Joseph Harmatz | Jericho (Girls' Frontline, Squad Negev Mentor) | UPO_Jericho.jpg | G, (none) |
| UPO | Vitka Kempner | TAR-21 (Girls' Frontline, Squad Negev) | UPO_TAR_21.jpg | G, (none) |
| KHP | Joachim Peiper | Oskar von Reuenthal (Legend of the Galactic Heroes, Galactic Empire) | KHP_Oskar_von_Reuenthal.jpg | G, Politically Connected\|Media Personality\|Infantry Officer |
| KLB | Klaus Barbie | Paul von Oberstein (Legend of the Galactic Heroes, Chief of Intelligence) | KLB_Paul_von_Oberstein.jpg | G, Career Officer\|Organizer\|Skilled Staffer |
| KSS | Paul Hausser | Wolfgang Mittermeyer (Legend of the Galactic Heroes, The Gale Wolf) | KSS_Wolfgang_Mittermeyer.jpg | G, War Hero\|Aggressive Assaulter\|Panzer Leader\|Commando |
| KSS | Sylvester Stadler | August Samuel Wahlen (Legend of the Galactic Heroes, Galactic Empire) | KSS_August_Samuel_Wahlen.jpg | G, Infantry Leader\|Ranger\|Winter Specialist |
| LHH | Wilhelm Mohnke | Ulrich Kesler (Legend of the Galactic Heroes, Imperial Military Police Chief) | LHH_Ulrich_Kesler.jpg | FM, Harsh Leader\|Inflexible Strategist\|Unyielding Defender |
| OER | Otto Ernst Remer | Karl Gustav Kempf (Legend of the Galactic Heroes, Galactic Empire) | OER_Karl_Gustav_Kempf.jpg | G, Infantry Leader\|Urban Assault Specialist |
| OKL | Johannes Steinhoff | Waltrud Krupinski (Brave Witches, Karlsland Luftwaffe Ace) | OKL_Waltrud_Krupinski.jpg | G, Media Personality\|Commando\|Air Assault |
| SSF | Hermann Fegelein | Ernest Mecklinger (Legend of the Galactic Heroes, Galactic Empire) | SSF_Ernest_Mecklinger.jpg | G, Politically Connected\|Career Officer\|Media Personality |
| SSL | Theodor Eicke | Fritz Josef Bittenfeld (Legend of the Galactic Heroes, Black Lancers) | SSL_Fritz_Josef_Bittenfeld.jpg | FM, Harsh Leader\|Brilliant Strategist\|Aggressive Assaulter\|Winter Specialist |
| SSN | Ernst Kaltenbrunner | Neidhart Müller (Legend of the Galactic Heroes, Iron Shield Müller) | SSN_Neidhart_Muller.jpg | FM, War Hero\|Fast Planner\|Career Officer |
| SSW | Fritz Klingenberg | Adalbert von Fahrenheit (Legend of the Galactic Heroes, Galactic Empire) | SSW_Adalbert_von_Fahrenheit.jpg | FM, Reckless\|Trickster\|Commando |
| SRT | Nadezhda Troyan | Leila Malcal (Code Geass: Akito the Exiled, E.U. W-ZERO Commander) | SRT_Leila_Malcal.jpg | G, Organizer\|Commando |
| SRT | Viacheslav Chornovil | Yukiya Naruse (Code Geass: Akito the Exiled, E.U. W-ZERO) | SRT_Yukiya_Naruse.jpg | G, Skilled Staffer\|Urban Assault Specialist |
| SRT | Karol Wojtyla | Akito Hyuga (Code Geass: Akito the Exiled, E.U. W-ZERO) | SRT_Akito_Hyuga.jpg | G, Infantry Leader |
| BRG | Sepp Dietrich | Agent (Girls' Frontline, Sangvis Ferri Second-in-Command) | BRG_Agent.jpg | FM, War Hero\|Reckless\|Panzer Leader |
| BRG | Léon Degrelle | Elisa (Girls' Frontline, Sangvis Ferri Mastermind) | BRG_Elisa.jpg | FM, Media Personality\|Hidden Sympathies\|Organizer\|Commando |
| BRG | Gustav Krukenberg | Judge (Girls' Frontline, Sangvis Ferri High-Command Enforcer) | BRG_Judge.jpg | FM, Inflexible Strategist\|Infantry Leader\|Urban Assault Specialist |
| BRG | Theodor Eicke | Executioner (Girls' Frontline, Sangvis Ferri Ringleader) | BRG_Executioner.jpg | FM, Harsh Leader\|Brilliant Strategist\|Aggressive Assaulter\|Winter Specialist |
| BRG | Otto Skorzeny | Alchemist (Girls' Frontline, Sangvis Ferri Special Ops Ringleader) | BRG_Alchemist.jpg | G, War Hero\|Reckless\|Commando |
| BRG | Bert Eriksson | Hunter (Girls' Frontline, Sangvis Ferri Pursuit Ringleader) | BRG_Hunter.jpg | G, Career Officer\|Hill Fighter |
| BRG | Edgar Puaud | Intruder (Girls' Frontline, Sangvis Ferri Command Ringleader) | BRG_Intruder.jpg | G, Career Officer\|Desert Fox |
| BRG | Fritz Klingenberg | Scarecrow (Girls' Frontline, Sangvis Ferri Recon Ringleader) | BRG_Scarecrow.jpg | G, Reckless\|Trickster\|Commando |
| BRG | Henri Fenet | Destroyer (Girls' Frontline, Sangvis Ferri Assault Ringleader) | BRG_Destroyer.jpg | G, Career Officer\|Panzer Leader\|Substance Abuser |
| BRG | Josephus François | Architect (Girls' Frontline, Sangvis Ferri Heavy-Firepower Ringleader) | BRG_Architect.jpg | G, Politically Connected\|Panzer Leader |
| BRG | Jean Bassompierre | Gager (Girls' Frontline, Sangvis Ferri Stronghold Ringleader) | BRG_Gager.jpg | G, Engineer\|Mountaineer\|Substance Abuser |
| BRG | Jean de Vaugelas | Dreamer (Girls' Frontline, Sangvis Ferri Long-Range Ringleader) | BRG_Dreamer.jpg | G, (none) |
| BRG | Léon Gaultier | Ouroboros (Girls' Frontline, Sangvis Ferri Tactical Ringleader) | BRG_Ouroboros.jpg | G, Infantry Leader\|Winter Specialist\|Substance Addict |
| BRG | Marc 'Saint-Loup' Augier | Beak (Girls' Frontline, Sangvis Ferri Recon Ringleader) | BRG_Beak.jpg | G, Old Guard\|Politically Connected\|Winter Specialist |
| BRG | Jacques Corrèze | Morridow (Girls' Frontline, Paradeus Political Infiltrator) | BRG_Morridow.jpg | G, Politically Connected |
| CRN | Franz Halder | Willibald Joachim von Merkatz (Legend of the Galactic Heroes, Imperial Fleet Strategist) | CRN_Willibald_Joachim_von_Merkatz.jpg | FM, Skilled Staffer\|Old Guard\|Brilliant Strategist\|Organization First |
| CRN | Eberhard Kinzel | Cornelius Lutz (Legend of the Galactic Heroes, Fortress Garrison Admiral) | CRN_Cornelius_Lutz.jpg | G, Infantry Officer\|Cautious\|Old Guard |
| CRN | Max Sachsenheimer | Helmut Lennenkamp (Legend of the Galactic Heroes, Imperial High Commissioner) | CRN_Helmut_Lennenkamp.jpg | G, Engineer\|Career Officer\|Reckless\|Inflexible Strategist |
| CRN | Rudolf Schmundt | Arthur von Streit (Legend of the Galactic Heroes, Imperial Chief of Staff) | CRN_Arthur_von_Streit.jpg | G, Politically Connected\|Old Guard\|Infantry Officer |
| WAL | Morgan Llewellyn | Morgan (Fate/Grand Order, Queen of Fairy Britain) | WAL_Morgan.jpg | FM, Infantry Officer\|Defensive Doctrine |
| WAL | Meredith Thomas | Agravain (Fate/Grand Order, Seneschal of Camelot) | WAL_Agravain.jpg | FM, Inflexible Strategist\|Defensive Doctrine\|Unyielding Defender |
| WAL | Jock Lewes | Merlin (Fate/Grand Order, Myrddin of Wales) | WAL_Merlin.jpg | G, War Hero\|Trickster\|Hill Fighter\|Commando |
| WAL | Geoffrey Inkin | Tristan (Fate/Grand Order, Bow Knight of the Round Table) | WAL_Tristan.jpg | G, Infantry Leader\|Ranger |
| WAL | George Taylor | Lancelot (Fate/Grand Order, Knight of the Lake) | WAL_Lancelot.jpg | G, Urban Assault Specialist\|Infantry Leader\|Media Personality |
| WAL | John Chaston | Gareth (Fate/Grand Order, Knight of the Round Table) | WAL_Gareth.jpg | G, Infantry Leader\|Reckless |
| WAL | Peter Raymond Leuchars | Percival (Fate/Grand Order, Peredur of the Welsh Mabinogion) | WAL_Percival.jpg | G, Armor Officer\|Panzer Leader |
| WAL | Dennis Coslett | Barghest (Fate/Grand Order, Tam Lin Gawain) | WAL_Barghest.jpg | G, Infantry Leader\|Harsh Leader |
| WAL | Julian Cayo-Evans | Oberon (Fate/Grand Order, Vortigern / Gwrtheyrn of Wales) | WAL_Oberon.jpg | G, Infantry Leader\|Ambusher\|Politically Connected |
| RMN | Legatus Adeodatus Iovita Manlius | Romulus-Quirinus (Fate/Grand Order, Divine Founder of Rome) | RMN_Romulus_Quirinus.jpg | FM, War Hero\|Offensive Doctrine\|Panzer Leader\|Combined Arms Expert |
| RMN | Numerius Trebellius Voteporix | Nero Claudius (Fate/Grand Order, Fifth Roman Emperor) | RMN_Nero_Claudius.jpg | G, Politically Connected\|Commando\|Camouflage Expert |
| RMN | Paullus Pupius Tuticanus | Gaius Julius Caesar (Fate/Grand Order, Roman Dictator & General) | RMN_Gaius_Julius_Caesar.jpg | G, Commando\|Desert Fox |
| RMN | Quintus Nigilius Buccio | Constantine XI (Fate/Grand Order, Last Roman Emperor) | RMN_Constantine_XI.jpg | G, Old Guard\|Infantry Leader\|Winter Specialist |
| RMN | Agrippa Plautius Nigrinus | Caligula (Fate/Grand Order, Third Roman Emperor) | RMN_Caligula.jpg | G, Reckless\|Urban Assault Specialist |
| RMN | Septimus Trebatius Laurentius | Lucius Tiberius (Fate/Prototype, Roman Procurator of Britain Campaign) | RMN_Lucius_Tiberius.jpg | G, Politically Connected\|Trickster |
| ENG | Bernard Montgomery | Queen Elizabeth (Azur Lane, Royal Navy Sovereign Battleship) | ENG_Queen_Elizabeth.jpg | FM, Organizer\|Logistics Wizard\|Media Personality\|Cautious\|Inflexible Strategist |
| ENG | Gerald Templer | Warspite (Azur Lane, Royal Navy Grand Old Lady Battleship) | ENG_Warspite.jpg | FM, Trickster\|Improvisation Expert\|Aggressive Assaulter\|Hill Fighter\|Swamp Fox\|Harsh Leader\|Brilliant Strategist\|Adaptable |
| ENG | Rudolf Wulf | Belfast (Azur Lane, Head Maid of the Royal Navy) | ENG_Belfast.jpg | FM, Organizer\|Thorough Planner\|Organization First\|Trickster |
| ENG | Frank Simpson | Nelson (Azur Lane, Royal Navy Big Seven Battleship) | ENG_Nelson.jpg | FM, Old Guard\|Engineer\|Organization First |
| ENG | Walter Walker | Hood (Azur Lane, Royal Navy Battlecruiser Flagship) | ENG_Hood.jpg | FM, Trickster\|Offensive Doctrine |
| ENG | Michael Carver | Illustrious (Azur Lane, Royal Navy Armored Carrier) | ENG_Illustrious.jpg | G, Organizer\|Skilled Staffer\|Engineer\|Cavalry Leader\|Panzer Leader |
| ENG | Charles Harington | Formidable (Azur Lane, Royal Navy Armored Carrier) | ENG_Formidable.jpg | G, Career Officer\|Commando\|Engineer Officer |
| ENG | Evelyn Hugh Barker | Victorious (Azur Lane, Royal Navy Armored Carrier) | ENG_Victorious.jpg | G, Organizer\|Infantry Leader\|Urban Assault Specialist |
| ENG | Geoffrey Baker | Indomitable (Azur Lane, Royal Navy Armored Carrier) | ENG_Indomitable.jpg | G, Skilled Staffer\|Engineer\|Fortress Buster\|Infantry Leader |
| ENG | James Cassels | Dido (Azur Lane, Lead Ship of the Dido-class Royal Maids) | ENG_Dido.jpg | G, Infantry Leader\|Ranger\|Commando |
| ENG | Orde Wingate | Sirius (Azur Lane, Royal Maid Bodyguard Cruiser) | ENG_Sirius.jpg | G, Trickster\|Desert Fox\|Jungle Rat |
| ENG | Ronald Gibbs | Scylla (Azur Lane, Dido-class Royal Maid Cruiser) | ENG_Scylla.jpg | G, Infantry Leader\|Urban Assault Specialist\|Commando |
| ENG | Antony Read | Hermione (Azur Lane, Dido-class Royal Maid Cruiser) | ENG_Hermione.jpg | G, Ranger\|Hill Fighter\|Adaptable |
| ENG | Charles Frederic Keightley | Charybdis (Azur Lane, Dido-class Royal Maid Cruiser) | ENG_Charybdis.jpg | G, Panzer Leader\|Cavalry Leader |
| ENG | Edmund Bacon | Valiant (Azur Lane, Queen Elizabeth-class Battleship) | ENG_Valiant.jpg | G, Politically Connected\|Bearer of Artillery |
| ENG | Gunther Pape | Rodney (Azur Lane, Royal Navy Big Seven Battleship) | ENG_Rodney.jpg | G, Panzer Expert\|Panzer Leader\|Brilliant Strategist |
| ENG | Hugh Charles Stockwell | Edinburgh (Azur Lane, Town-class Royal Maid Cruiser) | ENG_Edinburgh.jpg | G, Skilled Staffer\|Infantry Leader\|Mountaineer |
| ENG | James Bowes-Lyon | Gloucester (Azur Lane, Town-class Royal Maid Cruiser) | ENG_Gloucester.jpg | G, Urban Assault Specialist\|Cautious |
| ENG | John Cowley | Newcastle (Azur Lane, Former Head Maid Light Cruiser) | ENG_Newcastle.jpg | G, Engineer Officer\|Trickster\|Charismatic |
| ENG | John Nelson | London (Azur Lane, County-class Heavy Cruiser) | ENG_London.jpg | G, Panzer Leader |
| ENG | Max Sachsenheimer | Exeter (Azur Lane, York-class Heavy Cruiser) | ENG_Exeter.jpg | G, Infantry Leader\|Trickster\|Improvisation Expert\|Ranger |
| ENG | Thomas Pearson | York (Azur Lane, York-class Heavy Cruiser) | ENG_York.jpg | G, Old Guard\|Commando |
| ENG | Cecil Blacker | Norfolk (Azur Lane, County-class Heavy Cruiser) | ENG_Norfolk.jpg | G, Career Officer |
| ENG | Ian Robertson | Dorsetshire (Azur Lane, County-class Heavy Cruiser) | ENG_Dorsetshire.jpg | G, Engineer |
| ENG | Roland Gibbs | Glasgow (Azur Lane, Town-class Royal Maid Cruiser) | ENG_Glasgow.jpg | G, Infantry Leader\|Commando |
| ENG | Thomas Haller Cooper | Curacoa (Azur Lane, Ceres-class Senior Royal Maid) | ENG_Curacoa.jpg | G, Organizer\|Infantry Officer |
| ENG | Thomas Mitford | Suffolk (Azur Lane, County-class Heavy Cruiser) | ENG_Suffolk.jpg | G, Politically Connected\|Media Personality\|Reckless |
| FEN | Claude Auchinleck | King George V (Azur Lane, Royal Navy Knight Commander Battleship) | FEN_King_George_V.jpg | FM, Inflexible Strategist\|Cautious\|Logistics Wizard\|War Hero |
| FEN | Bill Alexander | Prince of Wales (Azur Lane, King George V-class Battleship) | FEN_Prince_of_Wales.jpg | FM, Politically Connected\|War Hero\|Old Guard\|Commando |
| FEN | David Stirling | Integra Hellsing (Hellsing Ultimate, Commander of the Hellsing Organization) | FEN_Integra_Hellsing.jpg | FM, Commando\|Trickster\|Special Forces Leader |
| FEN | Gerald Lathbury | Implacable (Azur Lane, Royal Navy Fleet Carrier) | FEN_Implacable.jpg | FM, Commando\|Air Assault\|Charismatic |
| FEN | James Cassels | Vanguard (Azur Lane, Royal Palace Knight Battleship) | FEN_Vanguard.jpg | FM, Infantry Leader\|Ranger\|Commando |
| FEN | Richard Hull | Monarch (Azur Lane, Priority King George V-type Battleship) | FEN_Monarch.jpg | FM, Infantry Officer\|Skilled Staffer\|Armor Officer |
| FEN | Terence Airey | Duke of York (Azur Lane, King George V-class Battleship) | FEN_Duke_of_York.jpg | G, Career Officer\|Brilliant Strategist\|Urban Assault Specialist |
| FEN | Douglas Kendrew | Howe (Azur Lane, King George V-class Battleship) | FEN_Howe.jpg | G, Cautious\|Old Guard\|Infantry Officer\|Commando |
| FEN | Geoffrey Bourne | Renown (Azur Lane, Royal Navy Battlecruiser) | FEN_Renown.jpg | G, Infantry Officer\|Bearer of Artillery |
| FEN | Michael Carver | Ajax (Azur Lane, Leander-class Light Cruiser) | FEN_Ajax.jpg | G, Organizer\|Engineer Officer\|Panzer Leader |
| FEN | Robert Bray | Plymouth (Azur Lane, Edinburgh-design Light Cruiser) | FEN_Plymouth.jpg | G, Career Officer\|Infantry Officer\|Armor Officer |
| FEN | Derek Lang | Repulse (Azur Lane, Renown-class Battlecruiser) | FEN_Repulse.jpg | G, Infantry Officer\|Mountaineer\|Reckless |
| FEN | Fitzroy Maclean | Sheffield (Azur Lane, Royal Navy Secret Agent Maid Cruiser) | FEN_Sheffield.jpg | G, Commando\|Trickster\|Special Forces Leader |
| FEN | Frank Kitson | Cheshire (Azur Lane, Priority Heavy Cruiser) | FEN_Cheshire.jpg | G, Reckless\|Career Officer\|Urban Assault Specialist |
| FEN | George William Symes | Swiftsure (Azur Lane, Minotaur-class Light Cruiser) | FEN_Swiftsure.jpg | G, Infantry Leader\|Infantry Officer\|Inflexible Strategist |
| FEN | Guy Campbell | Neptune (Azur Lane, Priority Light Cruiser) | FEN_Neptune.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader |
| FEN | Jack Jones | Ange (Princess Principal, Commonwealth Underground Spy) | FEN_Ange.jpg | G, Guerrilla Fighter\|Politically Connected\|Urban Assault Specialist |
| FEN | Jack d'Avigdor-Goldsmid | Aurora (Azur Lane, Arethusa-class Light Cruiser) | FEN_Aurora.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader |
| FEN | John Frost | Albion (Azur Lane, Centaur-class Light Carrier) | FEN_Albion.jpg | G, Commando\|Air Assault\|War Hero |
| FEN | John Hackett | Ark Royal (Azur Lane, Veteran Fleet Carrier) | FEN_Ark_Royal.jpg | G, Brilliant Strategist\|Old Guard\|Armor Officer\|Panzer Leader |
| FEN | Reginald Hewetson | Perseus (Azur Lane, Colossus-class Light Carrier) | FEN_Perseus.jpg | G, Career Officer\|Bearer of Artillery |
| FEN | Richard McCreery | Centaur (Azur Lane, Centaur-class Light Carrier) | FEN_Centaur.jpg | G, Brilliant Strategist\|Armor Officer\|Cavalry Officer\|Panzer Leader |
| FEN | Christopher Lee | Alucard (Hellsing Ultimate, Special Operations Trump Card) | FEN_Alucard.jpg | G, Commando\|Special Forces Leader |
| FEN | Edward Heath | Unicorn (Azur Lane, Royal Navy Support Carrier) | FEN_Unicorn.jpg | G, Bearer of Artillery |
| FEN | Eileen Nolan | Seras Victoria (Hellsing Ultimate, Hellsing Operative) | FEN_Seras_Victoria.jpg | G, Career Officer |
| FEN | Frank King | Javelin (Azur Lane, J-class Destroyer) | FEN_Javelin.jpg | G, Infantry Officer\|Skirmisher |
| FEN | George Jellicoe | Jervis (Azur Lane, J-class Flotilla Leader) | FEN_Jervis.jpg | G, Commando\|Politically Connected\|Naval Liaison |
| FEN | Grahame Vivian | Janus (Azur Lane, J-class Destroyer) | FEN_Janus.jpg | G, Reckless\|Adaptable\|War Hero |
| FEN | Ian Gourlay | Theseus (Azur Lane, Colossus-class Light Carrier) | FEN_Theseus.jpg | G, Commando\|Invader |
| FEN | James Klugmann | Dorothy (Princess Principal, Commonwealth Spy) | FEN_Dorothy.jpg | G, Politically Connected |
| FEN | Peter Kerrigan | Fiji (Azur Lane, Crown Colony-class Light Cruiser) | FEN_Fiji.jpg | G, Politically Connected\|Infantry Officer\|Mountaineer |
| FEN | Stephen Spender | Penelope (Azur Lane, Arethusa-class Light Cruiser) | FEN_Penelope.jpg | G, Politically Connected |
| FEN | Will Paynter | Southampton (Azur Lane, Town-class Light Cruiser) | FEN_Southampton.jpg | G, Politically Connected\|Adaptable |
| ITA | Andrea Viglione | Vittorio Veneto (Azur Lane, Sardegna Empire Eternal Flagship) | ITA_Vittorio_Veneto.jpg | FM, War Hero\|Armor Officer\|Skilled Staffer\|Organizer |
| ITA | Enrico Frattini | Marco Polo (Azur Lane, Sardegna Senate Battleship) | ITA_Marco_Polo.jpg | FM, Old Guard\|War Hero\|Organizer\|Thorough Planner |
| ITA | Guido Vedovato | Littorio (Azur Lane, Vittorio Veneto-class Battleship) | ITA_Littorio.jpg | FM, Career Officer\|Infantry Officer\|Organizer\|Fast Planner |
| ITA | Alberto Li Gobbi | Roma (Azur Lane, Vittorio Veneto-class Battleship) | ITA_Roma.jpg | G, Brilliant Strategist\|War Hero\|Old Guard\|Infantry Leader |
| ITA | Giovanni De Lorenzo | Raffaello (Azur Lane, Sardegna Ultra Rare Battleship) | ITA_Raffaello.jpg | G, Old Guard\|Politically Connected\|Trickster\|Organizer |
| ITA | Adriano Guerrieri | Duca degli Abruzzi (Azur Lane, Abruzzi-class Flagship Light Cruiser) | ITA_Duca_degli_Abruzzi.jpg | G, Cautious\|Career Officer\|Skilled Staffer\|Organizer |
| ITA | Aldo Magri | Amaretto (Girls und Panzer, Anzio CV-33 Tankette Commander) | ITA_Amaretto.jpg | G, Armor Officer\|War Hero |
| ITA | Aldo Resega | Impero (Azur Lane, Sardegna Fleet Carrier) | ITA_Impero.jpg | G, Politically Connected\|War Hero |
| ITA | Andrea Cucino | Conte di Cavour (Azur Lane, Cavour-class Dreadnought Battleship) | ITA_Conte_di_Cavour.jpg | G, Old Guard\|Infantry Officer\|Engineer |
| ITA | Antonio Scaramuzza De Marco | Aquila (Azur Lane, Sardegna Fleet Aircraft Carrier) | ITA_Aquila.jpg | G, War Hero\|Brilliant Strategist\|Mountaineer |
| ITA | Arconovaldo Bonacorsi | Giulio Cesare (Azur Lane, Cavour-class Dreadnought Battleship) | ITA_Giulio_Cesare.jpg | G, War Hero\|Reckless |
| ITA | Enrico 'Mauri' Martini | Leonardo da Vinci (Azur Lane, Marconi-class Submarine) | ITA_Leonardo_da_Vinci.jpg | G, War Hero\|Infantry Officer\|Mountaineer\|Trickster\|Guerrilla Fighter |
| ITA | Enzo Marchesi | Zara (Azur Lane, Zara-class Lead Heavy Cruiser) | ITA_Zara.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader\|Organizer |
| ITA | Ermacora Zuliani | Napoli (Azur Lane, Priority Sardegna Large Cruiser) | ITA_Napoli.jpg | G, Media Personality\|War Hero\|Harsh Leader\|Mountaineer |
| ITA | Franco Magnani | Pola (Azur Lane, Zara-class Heavy Cruiser) | ITA_Pola.jpg | G, War Hero\|Infantry Officer |
| ITA | Giuseppe 'Peppino' Palumbo | Giuseppe Garibaldi (Azur Lane, Abruzzi-class Light Cruiser) | ITA_Giuseppe_Garibaldi.jpg | G, Politically Connected\|Reckless\|Mountaineer\|Invader |
| ITA | Giuseppe Izzo | Andrea Doria (Azur Lane, Doria-class Battleship) | ITA_Andrea_Doria.jpg | G, War Hero\|Infantry Officer\|Engineer\|Fortress Buster |
| ITA | Giuseppe Mancinelli | Trieste (Azur Lane, Trento-class Heavy Cruiser) | ITA_Trieste.jpg | G, Career Officer\|Cautious\|Skilled Staffer\|Infantry Leader |
| ITA | Giuseppe Santovito | Trento (Azur Lane, Trento-class Lead Heavy Cruiser) | ITA_Trento.jpg | G, Politically Connected\|Career Officer\|Cavalry Leader\|Combined Arms Expert |
| ITA | Lorenzo Valditara | Gorizia (Azur Lane, Zara-class Heavy Cruiser) | ITA_Gorizia.jpg | G, War Hero\|Infantry Officer |
| ITA | Marco Bianco | Bolzano (Azur Lane, Heavy Cruiser) | ITA_Bolzano.jpg | G, Old Guard\|War Hero\|Cavalry Leader |
| ITA | Piero Parini | Bartolomeo Colleoni (Azur Lane, Condottieri-class Light Cruiser) | ITA_Bartolomeo_Colleoni.jpg | G, Politically Connected\|Reckless\|Mountaineer\|Invader |
| ITA | Pietro Corsini | Pompeo Magno (Azur Lane, Capitani Romani-class Leader) | ITA_Pompeo_Magno.jpg | G, Infantry Officer\|Career Officer\|Infantry Leader\|Cavalry Leader |
| ITA | Raffaele Caccavale | Carcano M1891 (Girls' Frontline, Italian Bolt-Action Rifle T-Doll) | ITA_Carcano_M1891.jpg | G, Infantry Officer\|War Hero\|Infantry Leader |
| ITA | Tito Agosti | Carcano M91/38 (Girls' Frontline, Italian Rifle T-Doll) | ITA_Carcano_M91_38.jpg | G, Old Guard\|War Hero |
| ITA | Alberto Liuzzi | Beretta Model 38 (Girls' Frontline, Italian MAB 38 SMG T-Doll) | ITA_Beretta_Model_38.jpg | G, Old Guard\|War Hero |
| ITA | Aldo Vidussoni | Maggiore Baracca (Azur Lane, Marconi-class Submarine) | ITA_Maggiore_Baracca.jpg | G, War Hero\|Politically Connected\|Mountaineer |
| ITA | Andrea Baroni | Alfredo Oriani (Azur Lane, Oriani-class Journalist Destroyer) | ITA_Alfredo_Oriani.jpg | G, Media Personality\|Trickster\|Skilled Staffer |
| ITA | Carlo Borsani | Giosue Carducci (Azur Lane, Oriani-class Poet Destroyer) | ITA_Giosue_Carducci.jpg | G, War Hero\|Infantry Officer\|Politically Connected\|Media Personality\|Organizer |
| ITA | Carlo Ciglieri | Carabiniere (Azur Lane, Soldati-class Guard Destroyer) | ITA_Carabiniere.jpg | G, Old Guard\|War Hero\|Cautious\|Cavalry Leader |
| ITA | Climente Primieri | S.A.T.8 (Girls' Frontline, Italian Tactical Shotgun T-Doll) | ITA_SAT8.jpg | G, Engineer\|Fortress Buster\|War Hero |
| ITA | Eugenio Rambaldi | Maestrale (Azur Lane, Maestrale-class Lead Destroyer) | ITA_Maestrale.jpg | G, Infantry Officer\|Cautious\|Infantry Leader |
| ITA | Ezio Pistotti | Torricelli (Azur Lane, Brin-class Stealth Submarine) | ITA_Torricelli.jpg | G, Infantry Officer\|Career Officer\|Infantry Leader\|Ambusher |
| ITA | Franco Angioni | Nicoloso da Recco (Azur Lane, Navigatori-class Explorer Destroyer) | ITA_Nicoloso_da_Recco.jpg | G, Career Officer\|Infantry Officer\|Desert Fox |
| ITA | Giovanni Annoni | Emanuele Pessagno (Azur Lane, Navigatori-class Scout Destroyer) | ITA_Emanuele_Pessagno.jpg | G, War Hero\|Cautious |
| ITA | Giuseppe Fabre | Attilio Regolo (Azur Lane, Capitani Romani-class Cruiser) | ITA_Attilio_Regolo.jpg | G, War Hero\|Career Officer\|Adaptable\|Mountaineer |
| ITA | Igino Ghisellini | Vincenzo Gioberti (Azur Lane, Oriani-class Destroyer) | ITA_Vincenzo_Gioberti.jpg | G, Old Guard\|Politically Connected |
| ITA | Marcello Floriani | Libeccio (Azur Lane, Maestrale-class Destroyer) | ITA_Libeccio.jpg | G, Old Guard |
| ITA | Renato Ricci | Px4 Storm (Girls' Frontline, Italian Beretta Tactical Handgun T-Doll) | ITA_Px4_Storm.jpg | G, Politically Connected\|War Hero |
| GER | Eduard Dietl | Bismarck (Azur Lane, Iron Blood Supreme Flagship) | GER_Bismarck.jpg | FM, Mountaineer\|Organization First\|Politically Connected |
| GER | Eduard Wagner | Friedrich der Grosse (Azur Lane, Iron Blood Ultra Rare Battleship) | GER_Friedrich_der_Grosse.jpg | FM, Old Guard\|Organizer\|Logistics Wizard\|Thorough Planner |
| GER | Hans Speidel | Ulrich von Hutten (Azur Lane, Iron Blood Ultra Rare H-class Battleship) | GER_Ulrich_von_Hutten.jpg | FM, Cautious\|Organizer\|Skilled Staffer\|Thorough Planner |
| GER | Henning von Tresckow | Gneisenau (Azur Lane, Scharnhorst-class Strategist Battlecruiser) | GER_Gneisenau.jpg | FM, Old Guard\|Infantry Officer\|Politically Connected\|Organizer\|Thorough Planner |
| GER | Herbert Otto Gille | Tirpitz (Azur Lane, Lone Queen of the North Battleship) | GER_Tirpitz.jpg | FM, War Hero\|Panzer Leader\|Winter Specialist\|Aggressive Assaulter |
| GER | Wilhelm Burgdorf | Agir (Azur Lane, Decisive Iron Blood Large Cruiser) | GER_Agir.jpg | FM, Military High Command\|Old Guard\|Infantry Officer\|Organizer\|Infantry Leader\|Infantry Expert |
| GER | Johann von Kielmansegg | Hindenburg (Azur Lane, Decisive Iron Blood Heavy Cruiser) | GER_Hindenburg.jpg | FM, Career Officer\|Cavalry Officer\|Infantry Leader\|Offensive Doctrine |
| GER | Walther Wenck | Prinz Eugen (Azur Lane, Hipper-class Heavy Cruiser) | GER_Prinz_Eugen.jpg | FM, Brilliant Strategist\|Armor Officer\|Trickster\|Aggressive Assaulter\|Improvisation Expert |
| GER | Karl Hanke | Thuringen (Azur Lane, Helgoland-class Dreadnought Battleship) | GER_Thuringen.jpg | FM, Old Guard\|Panzer Leader\|Defensive Doctrine |
| GER | Robert Ritter von Greim | Graf Zeppelin (Azur Lane, Iron Blood Lead Aircraft Carrier) | GER_Graf_Zeppelin.jpg | FM, War Hero\|Inflexible Strategist |
| GER | Rudolf-Christoph Freiherr von Gersdorff | August von Parseval (Azur Lane, Priority Iron Blood Aircraft Carrier) | GER_August_von_Parseval.jpg | FM, Career Officer\|Cavalry Officer\|Trickster\|Engineer |
| GER | Fritz Bayerlein | Scharnhorst (Azur Lane, Scharnhorst-class Battlecruiser) | GER_Scharnhorst.jpg | G, Panzer Leader\|Desert Fox\|Mountaineer |
| GER | Gerhard von Schwerin | Fritz Rumey (Azur Lane, Iron Blood Ultra Rare Carrier) | GER_Fritz_Rumey.jpg | G, Commando\|Winter Specialist\|Desert Fox |
| GER | Theodor Tolsdorff | Prinz Rupprecht (Azur Lane, Priority Iron Blood Battlecruiser) | GER_Prinz_Rupprecht.jpg | G, Reckless\|Panzer Leader\|Winter Specialist |
| GER | Adolf Heusinger | Z23 (Azur Lane, Type 1936A Instructor Destroyer) | GER_Z23.jpg | G, Career Officer\|Organizer |
| GER | Albert Schnez | UMP45 (Girls' Frontline, Squad 404 Tactical Leader) | GER_UMP45.jpg | G, Reckless\|Trickster\|Guerrilla Fighter |
| GER | Friedrich August Freiherr von der Heydte | Gundula Rall (Brave Witches, Karlsland General & 502nd Commander) | GER_Gundula_Rall.jpg | G, Media Personality\|Commando\|Air Assault |
| GER | Friedrich Foertsch | Admiral Hipper (Azur Lane, Lead Hipper-class Heavy Cruiser) | GER_Admiral_Hipper.jpg | G, Old Guard\|Infantry Officer\|Infantry Leader\|Winter Specialist |
| GER | Friedrich Klausing | HK416 (Girls' Frontline, Squad 404 Elite German Assault Rifle T-Doll) | GER_HK416.jpg | G, Winter Specialist\|Urban Assault Specialist |
| GER | Georg Bochmann | Deutschland (Azur Lane, Lead Deutschland-class Panzerschiff) | GER_Deutschland.jpg | G, Panzer Leader\|Winter Specialist\|Combined Arms Expert |
| GER | Hans Krebs | Admiral Graf Spee (Azur Lane, Deutschland-class Panzerschiff) | GER_Admiral_Graf_Spee.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader |
| GER | Heinrich Trettner | Z52 (Azur Lane, Iron Blood Ultra Rare Type 1944 Destroyer) | GER_Z52.jpg | G, War Hero\|Commando\|Air Assault |
| GER | Hellmuth Stieff | G36 (Girls' Frontline, German Service Rifle T-Doll) | GER_G36.jpg | G, Infantry Officer\|Organizer\|Infantry Leader |
| GER | Hermann Prieß | Prinz Heinrich (Azur Lane, P-class Armored Cruiser) | GER_Prinz_Heinrich.jpg | G, Career Officer\|Trickster\|Panzer Leader |
| GER | Hugo Kraas | Prinz Adalbert (Azur Lane, P-class Armored Cruiser) | GER_Prinz_Adalbert.jpg | G, Commando\|Hill Fighter |
| GER | Karl-Adolf Hollidt | Friedrich Carl (Azur Lane, P-class Heavy Cruiser) | GER_Friedrich_Carl.jpg | G, Old Guard\|Infantry Leader\|Infantry Expert |
| GER | Otto Ernst Remer | G36C (Girls' Frontline, German Compact Urban Assault T-Doll) | GER_G36C.jpg | G, Infantry Leader\|Urban Assault Specialist |
| GER | Otto Hitzfeld | Z1 (Azur Lane, Leberecht Maass Lead Destroyer) | GER_Z1.jpg | G, Infantry Officer\|Infantry Leader\|Infantry Expert |
| GER | Otto Kumm | Z47 (Azur Lane, Type 1936C Destroyer) | GER_Z47.jpg | G, Reckless\|Infantry Leader |
| GER | Sylvester Stadler | WA2000 (Girls' Frontline, German Walther Precision Sniper T-Doll) | GER_WA2000.jpg | G, Infantry Leader\|Winter Specialist\|Ranger |
| GER | Ulrich de Maizière | Z2 (Azur Lane, Georg Thiele Destroyer) | GER_Z2.jpg | G, Inflexible Strategist\|Infantry Leader |
| GER | Werner Mummert | U-96 (Azur Lane, Type VIIC Wolfpack Ace) | GER_U_96.jpg | G, Reckless\|Trickster\|Panzer Leader |
| GER | Wolf Graf von Baudissin | U-81 (Azur Lane, Mediterranean Type VIIC Submarine Ace) | GER_U_81.jpg | G, Armor Officer\|Trickster\|Desert Fox |
| GER | Alexis von Roenne | U-110 (Azur Lane, Enigma Intelligence Type IXB Submarine) | GER_U_110.jpg | G, Politically Connected\|Organizer\|Trickster |
| GER | Alfred Becker | MG5 (Girls' Frontline, German Heavy Machine Gun T-Doll) | GER_MG5.jpg | G, Bearer of Artillery\|Engineer |
| GER | Alfred Zerbel | Z16 (Azur Lane, Friedrich Eckoldt Arctic Destroyer) | GER_Z16.jpg | G, Infantry Officer\|Panzer Leader\|Winter Specialist |
| GER | Axel von dem Bussche | U-73 (Azur Lane, Type VIIB Research Submarine) | GER_U_73.jpg | G, Cautious\|Infantry Officer\|Trickster\|Engineer |
| GER | Bern von Baer | UMP9 (Girls' Frontline, Squad 404 Skirmisher SMG T-Doll) | GER_UMP9.jpg | G, Commando\|Skirmisher |
| GER | Erich Bärenfänger | G11 (Girls' Frontline, Squad 404 Burst Assault Rifle T-Doll) | GER_G11.jpg | G, Reckless\|Infantry Officer\|Urban Assault Specialist |
| GER | Ernst Barkmann | Emma Hida (Girls und Panzer, Kuromorimine Maus Panzer Commander) | GER_Emma_Hida.jpg | G, Brilliant Strategist\|Armor Officer\|Panzer Leader |
| GER | Ewald-Heinrich von Kleist-Schmenzin | U-556 (Azur Lane, Parzival of the Seas Type VIIC Submarine) | GER_U_556.jpg | G, Politically Connected\|Panzer Leader |
| GER | Georg von Boeslager | Z43 (Azur Lane, Type 1936B Destroyer) | GER_Z43.jpg | G, Harsh Leader\|Cavalry Officer\|Urban Assault Specialist |
| GER | Günther Smend | Z26 (Azur Lane, Type 1936A Destroyer) | GER_Z26.jpg | G, Bearer of Artillery\|Infantry Officer\|Hill Fighter |
| GER | Hans Ulrich von Oertzen | U-37 (Azur Lane, Type IXA Raider Submarine) | GER_U_37.jpg | G, Trickster\|Guerrilla Fighter |
| GER | Hans-Joachim 'Hajo' Herrmann | Heidemarie Schnaufer (Strike Witches, Karlsland Night Witch Ace) | GER_Heidemarie_Schnaufer.jpg | G, Infantry Officer\|Politically Connected\|Commando\|Camouflage Expert |
| GER | Harald von Hirschfeld | Z19 (Azur Lane, Hermann Künne Narvik Destroyer) | GER_Z19.jpg | G, Harsh Leader\|Mountaineer |
| GER | Heinz Harmel | Z20 (Azur Lane, Karl Galster Destroyer) | GER_Z20.jpg | G, Inflexible Strategist\|Ranger\|Urban Assault Specialist |
| GER | Heinz-Georg Lemm | U-101 (Azur Lane, Type VIIB Wolfpack Submarine) | GER_U_101.jpg | G, Trickster\|Panzer Leader |
| GER | Joachim Sadrozinski | Z28 (Azur Lane, Type 1936A Flotilla Leader Destroyer) | GER_Z28.jpg | G, Career Officer\|Organizer\|Skilled Staffer |
| GER | Leo Hepp | Z11 (Azur Lane, Bernd von Arnim Destroyer) | GER_Z11.jpg | G, Infantry Officer\|Organizer\|Hill Fighter |
| GER | Philipp von Boeselager | Z9 (Azur Lane, Wolfgang Zenker Destroyer) | GER_Z9.jpg | G, Cautious\|Cavalry Officer\|Ranger |
| GER | Wessel Freytag von Loringhoven | Z21 (Azur Lane, Wilhelm Heidkamp Destroyer) | GER_Z21.jpg | G, Cautious\|Infantry Leader |
| GER | hans ulrich rudel | Edytha Rossmann (Brave Witches, Karlsland Tactical Ground-Attack Ace) | GER_Edytha_Rossmann.jpg | G, War Hero\|Trickster\|Improvisation Expert |
| GER | Carl Szokoll | Z18 (Azur Lane, Hans Lüdemann Destroyer) | GER_Z18.jpg | G, Infantry Leader\|Urban Assault Specialist |
| GER | Erich Naumann | U-410 (Azur Lane, Type VIIC Raider Submarine) | GER_U_410.jpg | G, Organizer\|Trickster |
| IEA | Amadeo di Savoia Aosta | Aosta (Arknights, Siracusa Vanguard) | IEA_Aosta.jpg | FM, War Hero\|Media Personality\|Old Guard |
| IEA | Amedeo Guillet | Vigil (Arknights, Leader of Nuova Volsinii, Siracusa) | IEA_Vigil.jpg | FM, Charismatic\|War Hero\|Adaptable |
| IEA | Domenico Mondelli | Texas (Arknights, Siracusa Omertosa Specialist) | IEA_Texas.jpg | G, (none) |
| IEA | Orlando Lorenzini | Penance (Arknights, Siracusa Judge Lavinia Falcone) | IEA_Penance.jpg | G, Old Guard |
| IEA | Saverio Maraventano | Lappland (Arknights, Siracusa Guard) | IEA_Lappland.jpg | G, (none) |
| IEA | Alfredo Arnera | Vulpisfoglia (Arknights, Siracusa Veteran Vanguard) | IEA_Vulpisfoglia.jpg | G, Old Guard |
| IEA | Angelo Bastiani | Broca (Arknights, Siracusa Guard) | IEA_Broca.jpg | G, (none) |
| IEA | Daud Abdulle Hersi | Mu Alexius (Magi: The Labyrinth of Magic, Fanalis Corps Commander) | IEA_Mu_Alexius.jpg | G, (none) |
| IEA | Elio Antenucci | Chiave (Arknights, Siracusa Vanguard) | IEA_Chiave.jpg | G, (none) |
| IEA | Enrico Anzilotti | Lunacub (Arknights, Siracusa Lupo Sniper) | IEA_Lunacub.jpg | G, (none) |
| IEA | Mohammed Siad Barre | Queen of Sheba (Fate/Grand Order, Sovereign of Saba & Aksum) | IEA_Queen_of_Sheba.jpg | G, Politically Connected\|Inflexible Strategist |
| IEA | Camillo Bechis | Shamare (Arknights, Siracusa Supporter) | IEA_Shamare.jpg | G, Old Guard |
| IEA | Hamid Idris Awate | Sesa (Arknights, Sargon Heavy Firearms Rebel) | IEA_Sesa.jpg | G, (none) |
| IEA | Ibrahim Ali | Masrur (Magi: The Labyrinth of Magic, Fanalis Warrior) | IEA_Masrur.jpg | G, (none) |
| IEA | Ibrahim Mohammed Farag | Tuye (Arknights, Sargon Forte Oasis Officer) | IEA_Tuye.jpg | G, (none) |
| IEA | Mohamed Abshirt Muse | Sharrkan (Magi: The Labyrinth of Magic, Heliohapt Tactician) | IEA_Sharrkan.jpg | G, (none) |
| ILG | Giuseppe Castellano | Federica N. Doglio (Strike Witches, Duchy of Romagna 504th Commander) | ILG_Federica_Doglio.jpg | FM, Desert Fox\|Organization First |
| ILG | Salvatore Castagna | Fernandia Malvezzi (Strike Witches, 504th Red Pants Flight Leader) | ILG_Fernandia_Malvezzi.jpg | G, Career Officer\|Brilliant Strategist |
| ILG | Pierre Guillaume | Martina Crespi (Strike Witches, 504th Romagna Ace) | ILG_Martina_Crespi.jpg | G, Reckless |
| ILG | Fernando Tanucci Nannini | Luciana Mazzei (Strike Witches, 504th Veteran Romagna Ace) | ILG_Luciana_Mazzei.jpg | G, Old Guard\|War Hero |
| IME | Carlo Alberto dalla Chiesa | Jean Croce (Gunslinger Girl, Italian Section 2 Chief Tactician) | IME_Jean_Croce.jpg | FM, Career Officer\|Media Personality\|Organizer\|Charismatic\|Organization First |
| IME | Goffredo Tonini | Triela (Gunslinger Girl, Italian Section 2 Assault Leader) | IME_Triela.jpg | G, Infantry Officer\|War Hero\|Reckless\|Commando\|Air Assault\|Trickster\|Infantry Leader |
| IME | Alberto Fantacone | Henrietta (Gunslinger Girl, Italian Section 2 Operative) | IME_Henrietta.jpg | G, Infantry Officer\|War Hero\|Mountaineer\|Infantry Leader |
| SNM | Ettore Sozzi | Cx4 Storm (Girls' Frontline, Italian Beretta Carbine T-Doll) | SNM_Cx4_Storm.jpg | G, (none) |
| TUN | Mohamed Habib Essoussi | Hannibal Barca (Drifters, Supreme General of Carthage, Tunisia) | TUN_Hannibal_Barca.jpg | G, Career Officer\|Desert Fox |
| MNT | Pavle Djurišić | Zastava M21 (Girls' Frontline, Balkan Zastava Rifle T-Doll) | MNT_Zastava_M21.jpg | G, (none) |
| MNT | Zaharije Ostojic | HS2000 (Girls' Frontline, Adriatic Tactical Handgun T-Doll) | MNT_HS2000.jpg | G, (none) |
| SAA | Eduard Wagner | Jugram Haschwalth (Bleach: Thousand-Year Blood War, Sternritter Grandmaster "B") | SAA_Jugram_Haschwalth.jpg | FM, Old Guard\|Organizer\|Logistics Wizard\|Thorough Planner |
| SAA | Ferdinand Schörner | Yhwach (Bleach: Thousand-Year Blood War, Emperor of the Vandenreich "A") | SAA_Yhwach.jpg | FM, Harsh Leader\|War Hero\|Skilled Staffer\|Mountaineer\|Expert Delegator |
| SAA | Hans Speidel | Mercurius (Dies Irae, Longinus Dreizehn Orden Seat II Cagliostro) | SAA_Mercurius.jpg | FM, Cautious\|Organizer\|Skilled Staffer\|Thorough Planner |
| SAA | Henning von Tresckow | Uryu Ishida (Bleach: Thousand-Year Blood War, Vandenreich Successor "A") | SAA_Uryu_Ishida.jpg | FM, Old Guard\|Infantry Officer\|Politically Connected\|Organizer\|Thorough Planner |
| SAA | Herbert Otto Gille | Reinhard Heydrich (Dies Irae, Longinus Dreizehn Orden Seat I Mephistopheles) | SAA_Reinhard_Heydrich.jpg | FM, War Hero\|Panzer Leader\|Winter Specialist\|Aggressive Assaulter |
| SAA | Wilhelm Burgdorf | Lille Barro (Bleach: Thousand-Year Blood War, Schutzstaffel Leader "X") | SAA_Lille_Barro.jpg | FM, Military High Command\|Old Guard\|Infantry Officer\|Organizer\|Infantry Leader\|Infantry Expert |
| SAA | Johann von Kielmansegg | Gerard Valkyrie (Bleach: Thousand-Year Blood War, Schutzstaffel "M") | SAA_Gerard_Valkyrie.jpg | FM, Career Officer\|Cavalry Officer\|Infantry Leader\|Offensive Doctrine |
| SAA | Walther Wenck | Askin Nakk Le Vaar (Bleach: Thousand-Year Blood War, Schutzstaffel "D") | SAA_Askin_Nakk_Le_Vaar.jpg | FM, Brilliant Strategist\|Armor Officer\|Trickster\|Aggressive Assaulter\|Improvisation Expert |
| SAA | Karl Hanke | Valeria Trifa (Dies Irae, Longinus Dreizehn Orden Seat III Christophorus) | SAA_Valeria_Trifa.jpg | FM, Old Guard\|Panzer Leader\|Defensive Doctrine |
| SAA | Robert Ritter von Greim | Eleonore von Wittenburg (Dies Irae, Longinus Dreizehn Orden Seat IX Samiel) | SAA_Eleonore_von_Wittenburg.jpg | FM, War Hero\|Inflexible Strategist |
| SAA | Rudolf-Christoph Freiherr von Gersdorff | Pernida Parnkgjas (Bleach: Thousand-Year Blood War, Schutzstaffel "C") | SAA_Pernida_Parnkgjas.jpg | FM, Career Officer\|Cavalry Officer\|Trickster\|Engineer |
| SAA | Fritz Bayerlein | Machina (Dies Irae, Longinus Dreizehn Orden Seat X Deus Ex Machina) | SAA_Machina.jpg | G, Panzer Leader\|Desert Fox\|Mountaineer |
| SAA | Gerhard von Schwerin | Beatrice von Kircheisen (Dies Irae, Longinus Dreizehn Orden Seat VIII Valkyrie) | SAA_Beatrice_von_Kircheisen.jpg | G, Commando\|Winter Specialist\|Desert Fox |
| SAA | Theodor Tolsdorff | Wolfgang Schreiber (Dies Irae, Longinus Dreizehn Orden Seat VII Hrozvitnir) | SAA_Wolfgang_Schreiber.jpg | G, Reckless\|Panzer Leader\|Winter Specialist |
| SAA | Adolf Heusinger | Riza Brenner (Dies Irae, Longinus Dreizehn Orden Seat XII Babylon) | SAA_Riza_Brenner.jpg | G, Career Officer\|Organizer |
| SAA | Albert Schnez | Wilhelm Ehrenburg (Dies Irae, Longinus Dreizehn Orden Seat IV Kaziklu Bey) | SAA_Wilhelm_Ehrenburg.jpg | G, Reckless\|Trickster\|Guerrilla Fighter |
| SAA | Friedrich August Freiherr von der Heydte | Bambietta Basterbine (Bleach: Thousand-Year Blood War, Sternritter "E") | SAA_Bambietta_Basterbine.jpg | G, Media Personality\|Commando\|Air Assault |
| SAA | Friedrich Foertsch | Quilge Opie (Bleach: Thousand-Year Blood War, 1st Jagdarmee Captain "J") | SAA_Quilge_Opie.jpg | G, Old Guard\|Infantry Officer\|Infantry Leader\|Winter Specialist |
| SAA | Friedrich Klausing | Äs Nödt (Bleach: Thousand-Year Blood War, Sternritter "F") | SAA_As_Nodt.jpg | G, Winter Specialist\|Urban Assault Specialist |
| SAA | Georg Bochmann | BG9 (Bleach: Thousand-Year Blood War, Sternritter "K") | SAA_BG9.jpg | G, Panzer Leader\|Winter Specialist\|Combined Arms Expert |
| SAA | Hans Krebs | Kei Sakurai (Dies Irae, Longinus Dreizehn Orden Seat V Leonhard) | SAA_Kei_Sakurai.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader |
| SAA | Heinrich Trettner | Robert Accutrone (Bleach: Thousand-Year Blood War, Sternritter "N") | SAA_Robert_Accutrone.jpg | G, War Hero\|Commando\|Air Assault |
| SAA | Hellmuth Stieff | Liltotto Lamperd (Bleach: Thousand-Year Blood War, Sternritter "G") | SAA_Liltotto_Lamperd.jpg | G, Infantry Officer\|Organizer\|Infantry Leader |
| SAA | Hermann Prieß | PePe Waccabrada (Bleach: Thousand-Year Blood War, Sternritter "L") | SAA_PePe_Waccabrada.jpg | G, Career Officer\|Trickster\|Panzer Leader |
| SAA | Hugo Kraas | Royd Lloyd (Bleach: Thousand-Year Blood War, Sternritter "Y") | SAA_Royd_Lloyd.jpg | G, Commando\|Hill Fighter |
| SAA | Karl-Adolf Hollidt | Cang Du (Bleach: Thousand-Year Blood War, Sternritter "I") | SAA_Cang_Du.jpg | G, Old Guard\|Infantry Leader\|Infantry Expert |
| SAA | Otto Ernst Remer | Candice Catnipp (Bleach: Thousand-Year Blood War, Sternritter "T") | SAA_Candice_Catnipp.jpg | G, Infantry Leader\|Urban Assault Specialist |
| SAA | Otto Hitzfeld | Meninas McAllon (Bleach: Thousand-Year Blood War, Sternritter "P") | SAA_Meninas_McAllon.jpg | G, Infantry Officer\|Infantry Leader\|Infantry Expert |
| SAA | Otto Kumm | Bazz-B (Bleach: Thousand-Year Blood War, Sternritter "H") | SAA_Bazz_B.jpg | G, Reckless\|Infantry Leader |
| SAA | Sylvester Stadler | Driscoll Berci (Bleach: Thousand-Year Blood War, Sternritter "O") | SAA_Driscoll_Berci.jpg | G, Infantry Leader\|Winter Specialist\|Ranger |
| SAA | Werner Mummert | Mask De Masculine (Bleach: Thousand-Year Blood War, Sternritter "S") | SAA_Mask_De_Masculine.jpg | G, Reckless\|Trickster\|Panzer Leader |
| SAA | Wolf Graf von Baudissin | Gremmy Thoumeaux (Bleach: Thousand-Year Blood War, Sternritter "V") | SAA_Gremmy_Thoumeaux.jpg | G, Armor Officer\|Trickster\|Desert Fox |
| SAA | Alexis von Roenne | Rusalka Schwägerin (Dies Irae, Longinus Dreizehn Orden Seat XI Malleus Maleficarum) | SAA_Rusalka_Schwagerin.jpg | G, Politically Connected\|Organizer\|Trickster |
| SAA | Alfred Becker | Ebern Asguiaro (Bleach: Thousand-Year Blood War, Vandenreich Vanguard) | SAA_Ebern_Asguiaro.jpg | G, Bearer of Artillery\|Engineer |
| SAA | Alfred Zerbel | Walter C. Dornez (Hellsing Ultimate, Millennium Vampire Angel of Death) | SAA_Walter_C_Dornez.jpg | G, Infantry Officer\|Panzer Leader\|Winter Specialist |
| SAA | Axel von dem Bussche | Berenice Gabrielli (Bleach: Thousand-Year Blood War, Sternritter "Q") | SAA_Berenice_Gabrielli.jpg | G, Cautious\|Infantry Officer\|Trickster\|Engineer |
| SAA | Bern von Baer | Nianzol Weizol (Bleach: Thousand-Year Blood War, Sternritter "W") | SAA_Nianzol_Weizol.jpg | G, Commando\|Skirmisher |
| SAA | Erich Bärenfänger | Giselle Gewelle (Bleach: Thousand-Year Blood War, Sternritter "Z") | SAA_Giselle_Gewelle.jpg | G, Reckless\|Infantry Officer\|Urban Assault Specialist |
| SAA | Ernst Barkmann | Hubert (Bleach: Thousand-Year Blood War, Lichtreich Sternritter Vice-Captain) | SAA_Hubert.jpg | G, Brilliant Strategist\|Armor Officer\|Panzer Leader |
| SAA | Ewald-Heinrich von Kleist-Schmenzin | Luke Valentine (Hellsing Ultimate, Millennium Strike Commander) | SAA_Luke_Valentine.jpg | G, Politically Connected\|Panzer Leader |
| SAA | Georg von Boeslager | Hans Günsche (Hellsing Ultimate, Millennium Werewolf Commando "The Captain") | SAA_Hans_Gunsche.jpg | G, Harsh Leader\|Cavalry Officer\|Urban Assault Specialist |
| SAA | Günther Smend | Nikita Deathlok (Bleach: Thousand-Year Blood War, Lichtreich Sternritter) | SAA_Nikita_Deathlok.jpg | G, Bearer of Artillery\|Infantry Officer\|Hill Fighter |
| SAA | Hans Ulrich von Oertzen | Rot Spinne (Dies Irae, Longinus Dreizehn Orden Seat XIII Arachne) | SAA_Rot_Spinne.jpg | G, Trickster\|Guerrilla Fighter |
| SAA | Hans-Joachim 'Hajo' Herrmann | NaNaNa Najahkoop (Bleach: Thousand-Year Blood War, Sternritter "U") | SAA_NaNaNa_Najahkoop.jpg | G, Infantry Officer\|Politically Connected\|Commando\|Camouflage Expert |
| SAA | Harald von Hirschfeld | Jerome Guizotte (Bleach: Thousand-Year Blood War, Sternritter "R") | SAA_Jerome_Guizotte.jpg | G, Harsh Leader\|Mountaineer |
| SAA | Heinz Harmel | Tubal Cain (Dies Irae, Longinus Dreizehn Orden Seat VI Malleus) | SAA_Tubal_Cain.jpg | G, Inflexible Strategist\|Ranger\|Urban Assault Specialist |
| SAA | Heinz-Georg Lemm | Loyd Lloyd (Bleach: Thousand-Year Blood War, Sternritter "Y") | SAA_Loyd_Lloyd.jpg | G, Trickster\|Panzer Leader |
| SAA | Joachim Sadrozinski | The Doctor (Hellsing Ultimate, Millennium Chief Scientist "Dok") | SAA_The_Doctor.jpg | G, Career Officer\|Organizer\|Skilled Staffer |
| SAA | Leo Hepp | Jan Valentine (Hellsing Ultimate, Millennium Assault Officer) | SAA_Jan_Valentine.jpg | G, Infantry Officer\|Organizer\|Hill Fighter |
| SAA | Philipp von Boeselager | Shaz Domino (Bleach: Thousand-Year Blood War, Sternritter "Σ") | SAA_Shaz_Domino.jpg | G, Cautious\|Cavalry Officer\|Ranger |
| SAA | Ulrich de Maizière | Claudia Jerusalem (Dies Irae: Interview with Kaziklu Bey, German Officer) | SAA_Claudia_Jerusalem.jpg | G, Inflexible Strategist\|Infantry Leader |
| SAA | Wessel Freytag von Loringhoven | Argola (Bleach: Thousand-Year Blood War, Lichtreich Sternritter) | SAA_Argola.jpg | G, Cautious\|Infantry Leader |
| SAA | Carl Szokoll | Guenael Lee (Bleach: Thousand-Year Blood War, Sternritter "V") | SAA_Guenael_Lee.jpg | G, Infantry Leader\|Urban Assault Specialist |
| SAA | Erich Naumann | Luders Friegen (Bleach: Thousand-Year Blood War, Vandenreich Envoy) | SAA_Luders_Friegen.jpg | G, Organizer\|Trickster |
| GNG | Kuribayashi Tadamichi | Ch'en (Arknights, Lungmen Guard Department Special Inspection Unit Chief) | GNG_Chen.jpg | FM, War Hero\|Unyielding Defender\|Inflexible Strategist\|Infantry Leader |
| GNG | Arisue Seizō | Wei Yenwu (Arknights, Chief Executive of Lungmen) | GNG_Wei_Yenwu.jpg | G, Brilliant Strategist\|Infantry Officer |
| GNG | Nagano Shigeto | Swire (Arknights, Lungmen Guard Department Senior Superintendent) | GNG_Swire.jpg | G, Reckless\|Harsh Leader\|Media Personality |
| GNG | Kayanomiya Tsunenoriō | Lin (Arknights, Lungmen Shadow Directorate) | GNG_Lin.jpg | G, Trickster\|Cavalry Leader |
| GNG | Takeda Goro | Shirayuki (Arknights, Higashi Kunoichi Bodyguard in Lungmen) | GNG_Shirayuki.jpg | G, Commando\|Air Assault\|Reckless |
| GNG | Watanabe Keitaro | Hoshiguma (Arknights, Lungmen Guard Department Higashi Oni Inspector) | GNG_Hoshiguma.jpg | G, Organizer\|Career Officer\|Inflexible Strategist |
| YUN | Ye Jianying | Ou Sen (Kingdom, Six Great Generals of Qin Supreme Commander) | YUN_Ou_Sen.jpg | FM, Trickster\|Organizer\|Thorough Planner\|Guerrilla Fighter |
| YUN | Lu Han | Mou Bu (Kingdom, Six Great Generals of Qin Vanguard Marshal) | YUN_Mou_Bu.jpg | FM, Infantry Officer\|Inflexible Strategist |
| YUN | Li Mi | Shou Hei Kun (Kingdom, Chief of Military Affairs) | YUN_Shou_Hei_Kun.jpg | G, Infantry Officer\|Trickster\|Urban Assault Specialist\|Improvisation Expert |
| YUN | Song Xilian | Ren Pa (Kingdom, Three Great Heavens Legendary General) | YUN_Ren_Pa.jpg | G, War Hero\|Infantry Officer\|Brilliant Strategist |
| YUN | Yang Dezhi | Kei Sha (Kingdom, Instinctual Spider-Web General) | YUN_Kei_Sha.jpg | G, Trickster\|Guerrilla Fighter |
| YUN | Yang Chengwu | Bajio (Kingdom, Mountain Tribes Dual-Blade Commander) | YUN_Bajio.jpg | G, Trickster\|Guerrilla Fighter |
| YUN | Zeng Wanzhong | Heki (Kingdom, Orthodox Qin General) | YUN_Heki.jpg | G, Inflexible Strategist |
| YUN | Zeng Zesheng | Roku O Mi (Kingdom, First Army Commander) | YUN_Roku_O_Mi.jpg | G, Career Officer |
| YUN | Zhang Chong | Go Hou Mei (Kingdom, Siege & Chariot Engineer Supreme Commander) | YUN_Go_Hou_Mei.jpg | G, Engineer\|Scavenger\|Trickster\|Hill Fighter\|Improvisation Expert |
| YUN | An Enpu | Ka Rin (Kingdom, Chu Prime Minister & Second Army General) | YUN_Ka_Rin.jpg | G, Infantry Officer |
| YUN | Sun Du | Mou Gou (Kingdom, Veteran White-Haired General) | YUN_Mou_Gou.jpg | G, Old Guard |
| SHX | Fu Zuoyi | Taigong Wang (Fate/Grand Order, Grand Strategist Jiang Ziya) | SHX_Taigong_Wang.jpg | FM, Infantry Officer\|Cavalry Officer\|Career Officer\|War Hero |
| SHX | Dong Qiwu | Lanling Wang (Fate/Grand Order, Northern Qi Cavalry General Gao Changgong) | SHX_Lanling_Wang.jpg | G, Cavalry Officer\|Career Officer |
| SHX | Yang Hucheng | Li Shuwen (Fate/Grand Order, Bajiquan Grandmaster) | SHX_Li_Shuwen.jpg | G, Infantry Officer\|Career Officer |
| QIN | Ma Jiyuan | Huang Feihu (Fate/Grand Order, Martial King Cavalry General) | QIN_Huang_Feihu.jpg | G, Cavalry Leader\|Adaptable |
| QIN | Ma Chengxiang | Huyan Zhuo (Fate/Grand Order, Twin-Whip Cavalry Commander) | QIN_Huyan_Zhuo.jpg | G, Cavalry Leader\|Adaptable |
| XIN | Zhang Zhizhong | Chongyue (Arknights, Yan Yumen Border Fortress Grandmaster) | XIN_Chongyue.jpg | G, Old Guard\|Politically Connected |
| XIN | Zhao Hanqi | Zuo Le (Arknights, Yan Sui Regulator Candleholder) | XIN_Zuo_Le.jpg | G, Infantry Leader |
| XIK | Liu Wenhui | Qin Liangyu (Fate/Grand Order, Sichuan White-Staff General) | XIK_Qin_Liangyu.jpg | G, Old Guard\|Politically Connected |
| SIC | Takashina Takehiko | Hajime Tsukishima (Golden Kamuy, IJA 7th Division Sergeant) | SIC_Hajime_Tsukishima.jpg | G, (no traits) |
| GUZ | He Yingqin | Zhang Jue (Fate/Grand Order, Elder Taiping Strategist) | GUZ_Zhang_Jue.jpg | G, Old Man |
| INS | Abdul Haris Nasution | Schwarz (Arknights, Siesta Island Chief of Security & Tactical Commander) | INS_Schwarz.jpg | FM, Inflexible Strategist\|Career Officer |
| INS | Tahi Bonar Simatupang | Ceylon (Arknights, Siesta Volcanic Island Strategist) | INS_Ceylon.jpg | FM, Cautious\|Career Officer\|Brilliant Strategist |
| INS | Bambang Supeno | Gavial (Arknights, Acahualla Rainforest Great War-Chief) | INS_Gavial.jpg | FM, Politically Connected\|War Hero |
| INS | Alexander Evert Kawilarang | Kestrel (Arknights, Sargon Liberation Vanguard Commander) | INS_Kestrel.jpg | G, Brilliant Strategist\|War Hero\|Cautious |
| INS | Hartono Rekso Dharsono | Eunectes (Arknights, Acahualla Rainforest Chief & Master Engineer) | INS_Eunectes.jpg | G, Engineer Officer\|War Hero |
| INS | Mukijat | Minimalist (Arknights, Acahualla Chief Structural & Combat Engineer) | INS_Minimalist.jpg | G, Engineer Officer\|War Hero |
| INS | Umar Wirahadikusumah | Pepe (Arknights, Sargon Expedition Commander) | INS_Pepe.jpg | G, Politically Connected\|Cautious |
| INS | Zulkifli Lubis | Scene (Arknights, Sargon Reconnaissance & Surveillance Specialist) | INS_Scene.jpg | G, Brilliant Strategist\|Cautious |
| INS | Ahmad Yani | Flint (Arknights, Acahualla Rainforest Champion Warrior) | INS_Flint.jpg | G, Inflexible Strategist\|War Hero |
| INS | Ali Sadikin | Poncirus (Arknights, Siesta Island Civic & Maritime Construction Engineer) | INS_Poncirus.jpg | G, Engineer Officer\|Politically Connected |
| INS | Donald Isaac Pandjaitan | Bryophyta (Arknights, Siesta Island Defense Vanguard) | INS_Bryophyta.jpg | G, Career Officer\|Media Personality |
| INS | Suharto | Tomimi (Arknights, Acahualla Tribal Political Leader) | INS_Tomimi.jpg | G, Politically Connected\|Cautious |
| INS | Sumitro | Papyrus (Arknights, Sargon Field Officer — fixes missing portrait) | INS_Papyrus.jpg | G, Cautious |
| INS | Sungkono | Rangers (Arknights, Sargon Archosauria Veteran Guerrilla War Hero) | INS_Rangers.jpg | G, Old Guard\|War Hero |
| IND | K.M. Cariappa | Karna (Fate/Grand Order, Kaurava Supreme Commander & Hero of Charity) | IND_Karna.jpg | FM, Old Guard\|Brilliant Strategist\|Harsh Leader\|Aggressive Assaulter |
| IND | Pran Nath Thapar | Rama (Fate/Grand Order, King of Kosala) | IND_Rama.jpg | FM, Old Guard |
| IND | Brijmohan Kaul | Duryodhana (Fate/Grand Order, Kaurava Crown Prince of Hastinapura) | IND_Duryodhana.jpg | FM, Old Guard\|Politically Connected |
| IND | Kodandera Subayya Thimayya | Arjuna (Fate/Grand Order, Peerless Pandava Archer & Forest Commando) | IND_Arjuna.jpg | G, War Hero\|Infantry Officer\|Infantry Leader\|Commando\|Jungle Rat |
| IND | Jayanto Nath Chaudhuri | Lakshmibai (Fate/Grand Order, Rani of Jhansi Cavalry Commander) | IND_Lakshmibai.jpg | G, War Hero\|Career Officer\|Cavalry Leader\|Skilled Staffer |
| IND | Sam Manekshaw | Bhima (Fate/Grand Order, Pandava Vanguard General) | IND_Bhima.jpg | G, War Hero\|Infantry Leader |
| IND | Gopal Gurunath Bewoor | Ashwatthama (Fate/Grand Order, Unyielding Maharathi General) | IND_Ashwatthama.jpg | G, Career Officer\|Inflexible Strategist |
| IND | Paramasiva Prabhakar Kumaramangalam | Vritra (Fate/Grand Order, Sky-Piercing Dragon Lancer) | IND_Vritra.jpg | G, Career Officer\|Bearer of Artillery\|Commando\|Air Assault |
| IND | Yahya Khan | Jinako Carigiri (Fate/Grand Order, Yuga Kshetra Strategist) | IND_Jinako_Carigiri.jpg | G, Politically Connected |
| MLY | Chin Peng | Bai Ji-Shin Chang (Black Lagoon, Roanapur Triad Commander) | MLY_Bai_Ji_Shin_Chang.jpg | FM, Politically Connected\|Skilled Staffer |
| MLY | Yeop Mahidin | Dutch (Black Lagoon, Lagoon Company Maritime Commander) | MLY_Dutch.jpg | FM, Politically Connected\|Skilled Staffer |
| MLY | Rashid Maidin | Revy (Black Lagoon, Lagoon Company Chief Gunfighter) | MLY_Revy.jpg | G, (no traits) |
| MLY | Muhammed Indera | Shenhua (Black Lagoon, Southeast Asian Mercenary Operative) | MLY_Shenhua.jpg | G, (no traits) |
| MLY | Tunku Osman | Rock (Black Lagoon, Lagoon Company Negotiator & Tactician) | MLY_Rock.jpg | G, (no traits) |
| SHO | Kinugasa Hayao | Chokai (Azur Lane, IJN First Southern Expeditionary Fleet Flagship at Shōnan) | SHO_Chokai.jpg | FM, Politically Connected\|Skilled Staffer |
| SHO | Yamamoto Moichirō | Takao (Azur Lane, IJN Seletar Naval Base Heavy Cruiser) | SHO_Takao.jpg | G, Politically Connected\|Skilled Staffer |
| SHO | Sugita Ichiji | Myoko (Azur Lane, IJN Seletar Naval Base 5th Sentai Flagship) | SHO_Myoko.jpg | G, (no traits) |
| SHO | Takashina Takehiko | Haguro (Azur Lane, IJN Shōnan & Malacca Strait Heavy Cruiser) | SHO_Haguro.jpg | G, (no traits) |
| PAK | Muhammad Akbar Khan | Rajendra (The Heroic Legend of Arslan, King & Commander of Sindhura) | PAK_Rajendra.jpg | FM, Career Officer |
| PAK | Yahya Khan | Gadevi (The Heroic Legend of Arslan, Prince & Army Commander of Sindhura) | PAK_Gadevi.jpg | G, Infantry Leader |
| SNS | Adib al-Shishakli | Sinbad (Magi: The Labyrinth of Magic, High King of the Seven Seas) | SNS_Sinbad.jpg | FM, Defensive Doctrine\|Politically Connected\|War Hero |
| USA | Creighton Abrams Jr. | Enterprise (Azur Lane, Eagle Union Supreme Flagship CV-6) | USA_Enterprise.jpg | FM, Panzer Leader\|Organizer\|Thorough Planner\|Brilliant Strategist\|Panzer Expert |
| USA | Earle Wheeler | New Jersey (Azur Lane, Eagle Union Battleship BB-62) | USA_New_Jersey.jpg | FM, Offensive Doctrine |
| USA | William Westmoreland | Yorktown (Azur Lane, Eagle Union Carrier Task Force Commander) | USA_Yorktown.jpg | FM, Offensive Doctrine\|Organizer\|Fast Planner\|Aggressive Assaulter |
| USA | Maxwell Taylor | Essex (Azur Lane, Eagle Union Air Assault Carrier Commander) | USA_Essex.jpg | G, Military High Command\|Commando\|Air Assault\|War Hero |
| USA | Berton E. Spivy Jr. | Naomi (Girls und Panzer, Saunders Sherman Firefly Vice-Commander) | USA_Naomi.jpg | G, Armor Officer\|Commando |
| USA | Dwight E. Beach | Baltimore (Azur Lane, Eagle Union Amphibious Support Heavy Cruiser) | USA_Baltimore.jpg | G, Invader\|Amphibious |
| USA | Frank S. Besson Jr. | Helena (Azur Lane, Eagle Union SG-Radar & Fleet Logistics Coordinator) | USA_Helena.jpg | G, Organizer |
| USA | John D. Lavelle | Charlotte E. Yeager (Strike Witches, USAAF P-51D Mustang Ace) | USA_Charlotte_Yeager.jpg | G, Commando\|Air Assault\|Reckless |
| USA | Leonard F. Chapman Jr. | Washington (Azur Lane, Eagle Union Guadalcanal Battleship BB-56) | USA_Washington.jpg | G, Invader\|War Hero |
| USA | Ben Harrell | Hornet (Azur Lane, Eagle Union Doolittle Raid Carrier CV-8) | USA_Hornet.jpg | G, Commando\|Air Assault |
| USA | Charles H. Bonesteel III | M4A1 (Girls' Frontline, AR Team US Carbine Squad Leader) | USA_M4A1.jpg | G, Infantry Leader\|Infantry Expert\|Trickster |
| USA | James K. Woolnough | Saratoga (Azur Lane, Eagle Union Veteran Fleet Organizer) | USA_Saratoga.jpg | G, Organizer |
| USA | Robert W. Porter Jr. | Springfield (Girls' Frontline, US M1903 Rifle T-Doll) | USA_Springfield.jpg | G, Infantry Leader\|Infantry Expert |
| USA | Wallace M. Greene Jr. | Bremerton (Azur Lane, Eagle Union Baltimore-Class Cruiser CA-130) | USA_Bremerton.jpg | G, Invader\|Amphibious |
| NZL | Keith Lindsay Stewart | Bellona (Azur Lane, Royal New Zealand Navy HMNZS Bellona) | NZL_Bellona.jpg | FM, Thorough Planner\|Armor Officer |
| NZL | A.H. Andrews | Leander (Azur Lane, Royal New Zealand Navy Flagship HMNZS Leander) | NZL_Leander.jpg | G, Career Officer\|War Hero |
| NZL | Brian Poananga | Black Prince (Azur Lane, Royal New Zealand Navy HMNZS Black Prince) | NZL_Black_Prince.jpg | G, Media Personality\|Infantry Officer |
| NZL | Richard Bolt | Ray (Arknights, Rim Billiton Heavy-Rifle Security Officer) | NZL_Ray.jpg | G, Career Officer\|Armor Officer |
| NZL | Richard Webb | Leonhardt (Arknights, Rim Billiton Catastrophe Route Planner) | NZL_Leonhardt.jpg | G, Career Officer\|Thorough Planner |
| NZL | T.J. King | Savage (Arknights, Rim Billiton Veteran Vanguard) | NZL_Savage.jpg | G, War Hero\|Desert Fox |
| NZL | Terry Neil Culley | April (Arknights, Rim Billiton Camouflage Commando Sniper) | NZL_April.jpg | G, Career Officer\|Commando |
| NZL | E.J. Torrance | Ayerscarpe (Arknights, Rim Billiton Escort Officer) | NZL_Ayerscarpe.jpg | G, Infantry Leader\|Infantry Officer |
| SAF | Charles 'Pop' Fraser | Horn (Arknights, Victorian 2nd Tempest Platoon Artillery Commander) | SAF_Horn.jpg | FM, Old Guard\|Bearer of Artillery\|Organization First\|Desert Fox |
| SAF | Hendrik Klopper | Saileach (Arknights, Victorian Frontline Standard-Bearer) | SAF_Saileach.jpg | G, Media Personality\|Cautious\|Infantry Leader\|Desert Fox |
| SAF | Constand Viljoen | Bagpipe (Arknights, Victorian Tempest Platoon Assault Vanguard) | SAF_Bagpipe.jpg | G, Reckless\|Commando\|Air Assault |
| SAF | Magnus Malan | Siege (Arknights, Aslan Sovereign & Frontline Commander) | SAF_Siege.jpg | G, Politically Connected\|Media Personality\|Infantry Leader\|Organizer |
| SAF | Nick Bierman | NTW-20 (Girls' Frontline, South African Denel NTW-20 Anti-Materiel T-Doll) | SAF_NTW_20.jpg | G, War Hero\|Desert Fox |
| SAF | Pieter Grobbelaar | FAL (Girls' Frontline, Commonwealth/SADF R1 Battle Rifle Squad Leader) | SAF_FAL.jpg | G, War Hero\|Panzer Leader\|Hill Fighter |
| SAF | Andreas Liebenberg | Dagda (Arknights, Victorian Tower Knight Enforcer) | SAF_Dagda.jpg | G, Harsh Leader\|Infantry Leader |
| SAF | Christiaan du Toit | CR-21 (Girls' Frontline, South African Vektor CR-21 T-Doll) | SAF_CR_21.jpg | G, Career Officer\|Infantry Leader |
| SAF | Georg Meiring | MAG-7 (Girls' Frontline, South African Techno Arms MAG-7 T-Doll) | SAF_MAG_7.jpg | G, Career Officer\|Trickster |
| SAF | Johannes Geldenhuys | Stainless (Arknights, Victorian Frontline Combat Engineer) | SAF_Stainless.jpg | G, Engineer\|Infantry Leader |
| SAF | Sybrand Engelbrecht | Lee-Enfield (Girls' Frontline, Commonwealth Veteran Rifle T-Doll) | SAF_Lee_Enfield.jpg | G, Old Guard\|Inflexible Strategist\|Engineer |
| SAF | Willem Louw | Galil (Girls' Frontline, SADF R4/Galil Desert Service Rifle T-Doll) | SAF_Galil.jpg | G, War Hero\|Panzer Leader\|Desert Fox |
| MEX | José Agustín Olachea Avilés | Quetzalcoatl (Fate/Grand Order, Mesoamerican Feathered Serpent Sovereign) | MEX_Quetzalcoatl.jpg | FM, Retired\|Veteran of the Revolution\|Defensive Doctrine |
| MEX | Marcelino García Barragán | Tezcatlipoca (Fate/Grand Order, Mictlan War God & Tactical Mastermind) | MEX_Tezcatlipoca.jpg | FM, Veteran of the Revolution\|Organizer\|Fast Planner |
| MEX | Hermenegildo Cuenca Díaz | Tenochtitlan (Fate/Grand Order, Mechanized Guardian Spirit of Mexico City) | MEX_Tenochtitlan.jpg | G, Veteran of the Revolution\|Panzer Leader |
| MEX | José Gómez Huerta | Jaguar Warrior (Fate/Grand Order, Aztec Ocelomeh Infantry Champion) | MEX_Jaguar_Warrior.jpg | G, Veteran of the Revolution\|Infantry Leader\|Infantry Expert |
| MEX | Luis Gutiérrez Oropeza | Kukulkan (Fate/Grand Order, Radiant Feathered Serpent of Mictlan) | MEX_Kukulkan.jpg | G, Veteran of the Revolution\|Trickster\|Commando |
| PAN | Boris Martínez | Dobermann (Arknights, Former Bolívarian Military Colonel) | PAN_Dobermann.jpg | FM, Organizer\|Fast Planner\|Infantry Leader\|Infantry Expert\|Brilliant Strategist |
| PAN | Omar Torrijos Herrera | Tequila (Arknights, Dossoles Port Liaison & Tactical Broker) | PAN_Tequila.jpg | FM, Offensive Doctrine\|Trickster\|Media Personality |
| PAN | José Humberto Ramos | La Pluma (Arknights, Bolívarian Vanguard Guard) | PAN_La_Pluma.jpg | G, Organizer\|Old Guard |
| PAN | Rubén Darío Paredes | Caper (Arknights, Bolívarian Tactical Sniper — fixes legacy duplicate name) | PAN_Caper.jpg | G, Organizer\|Old Guard |
| DOM | Rafael Leónidas Trujillo | Sakazuki (One Piece, Marine Headquarters Fleet Admiral Akainu) | DOM_Sakazuki.jpg | FM, Old Guard\|Inflexible Strategist\|Harsh Leader\|Fascist Vanguard |
| DOM | Elías Wessin y Wessin | Rob Lucci (One Piece, CP0 Supreme Field Commander) | DOM_Rob_Lucci.jpg | G, Career Officer\|Infantry Leader\|Camouflage Expert |
| DOM | Héctor Trujillo | Borsalino (One Piece, Marine Headquarters Admiral Kizaru) | DOM_Borsalino.jpg | G, Old Guard\|Politically Connected |
| DOM | José San Román | Sir Crocodile (One Piece, Cross Guild Mercenary Mastermind — fixes missing portrait) | DOM_Sir_Crocodile.jpg | G, Mercenary\|Anti-Communist\|Reckless\|Commando |
| DOM | Antonio Imbert Barrera | Trafalgar Law (One Piece, Heart Pirates Tactician) | DOM_Trafalgar_Law.jpg | G, Trickster\|Reckless |
| DOM | Francisco Caamaño | Smoker (One Piece, Rebellious Marine Vice Admiral) | DOM_Smoker.jpg | G, Reckless\|Hill Fighter |
| DOM | Pedro Bartolomé Benoit | Issho (One Piece, Principled Marine Admiral Fujitora) | DOM_Issho.jpg | G, Cautious\|Infantry Officer |
| HAI | Franck Lavaud | Dracule Mihawk (One Piece, Cross Guild Swordmaster Commander) | HAI_Dracule_Mihawk.jpg | FM, Old Guard\|Anti-Communist |
| HAI | Jacques-Stephen Alexis | Shanks (One Piece, Red Hair Fleet Commander) | HAI_Shanks.jpg | FM, Organization First\|Media Personality\|Anti-Fascist |
| HAI | Léon Cantave | Eustass Kid (One Piece, Reckless New World Captain) | HAI_Eustass_Kid.jpg | G, Anti-Communist\|Reckless |
| HAI | Paul Eugène Magloire | Kuzan (One Piece, Former Marine Admiral Aokiji) | HAI_Kuzan.jpg | G, (no traits) |
| URG | Omar Porciúncula | Vash the Stampede (Trigun, Frontier Pacifist Gunslinger) | URG_Vash_the_Stampede.jpg | FM, Media Personality\|Politically Connected\|Fast Planner |
| URG | Enrique Magnani | Nicholas D. Wolfwood (Trigun, Punisher Cross Marksman) | URG_Nicholas_D_Wolfwood.jpg | G, Old Guard\|Career Officer |
| URG | Gilberto Pereira | Meryl Stryfe (Trigun, Bernardelli Field Investigator) | URG_Meryl_Stryfe.jpg | G, Career Officer\|Infantry Leader |
| URG | Hugo Tiribocchi | Milly Thompson (Trigun, Heavy Stun-Gun Officer) | URG_Milly_Thompson.jpg | G, Cautious\|Infantry Officer |
| URG | Santiago Pomoli | Legato Bluesummers (Trigun, Gung-Ho Guns Coordinator) | URG_Legato_Bluesummers.jpg | G, Politically Connected\|Organizer |
| STC | Julio Prado Montaño | Jet Black (Cowboy Bebop, Veteran Former ISSP Officer) | STC_Jet_Black.jpg | FM, Old Guard\|War Hero\|Unyielding Defender |
| STC | Saúl Pinto Landívar | Spike Spiegel (Cowboy Bebop, Bounty Hunter Ace) | STC_Spike_Spiegel.jpg | G, Politically Connected\|Media Personality\|Reckless |
| STC | Hugo Banzer | Vicious (Cowboy Bebop, Red Dragon Syndicate Commander) | STC_Vicious.jpg | G, Career Officer\|Cavalry Leader\|Politically Connected |
| PAR | Francisco Alcibiades Brítez Borges | Faye Valentine (Cowboy Bebop, Bebop Operative) | PAR_Faye_Valentine.jpg | G, (no traits) |
| PAC | Andrés Rodríguez Pedotti | Ricardo (El Cazador de la Bruja, South American Gunslinger — fixes PAR_ prefix) | PAC_Ricardo.jpg | G, (no traits) |
| GUC | Fernando Belfort Bethlem | Satoshi Batista (Michiko & Hatchin, Diamandra Syndicate Commander) | GUC_Satoshi_Batista.jpg | G, Career Officer\|Infantry Leader |
| CHL | Bernardino Parada Moreno | Olivier Mira Armstrong (Fullmetal Alchemist: Brotherhood, Fort Briggs Mountain Major General) | CHL_Olivier_Mira_Armstrong.jpg | FM, Career Officer\|Thorough Planner\|Inflexible Strategist |
| CHL | Óscar Izurieta Molina | Grumman (Fullmetal Alchemist: Brotherhood, Politically Connected Lieutenant General) | CHL_Grumman.jpg | FM, Organization First\|Career Officer\|Politically Connected |
| CHL | Carlos Hepp | Miles (Fullmetal Alchemist: Brotherhood, Briggs Mountain Infantry Major) | CHL_Miles.jpg | G, Infantry Officer |
| CHL | Carlos Pollarolo | Buccaneer (Fullmetal Alchemist: Brotherhood, Briggs Heavy Infantry Captain) | CHL_Buccaneer.jpg | G, Infantry Officer |
| CHL | Félix Guerrero Salcedo | Vato Falman (Fullmetal Alchemist: Brotherhood, State Military Staff Organizer — fixes missing portrait) | CHL_Vato_Falman.jpg | G, Organizer |
| CHL | Luis Miqueles | Heymans Breda (Fullmetal Alchemist: Brotherhood, Academy Tactician & Staff Officer) | CHL_Heymans_Breda.jpg | G, Career Officer\|Skilled Staffer |
| CHL | René Cabrera Soto | Hakuro (Fullmetal Alchemist: Brotherhood, State Military Major General) | CHL_Hakuro.jpg | G, (no traits) |
| CHL | Alfredo Mahn | Jean Havoc (Fullmetal Alchemist: Brotherhood, State Military Infantry Lieutenant — fixes missing portrait) | CHL_Jean_Havoc.jpg | G, Infantry Officer |
| CHL | Augusto Pinochet | King Bradley (Fullmetal Alchemist: Brotherhood, Supreme Commander of the State Military) | CHL_King_Bradley.jpg | G, Career Officer |
| CHL | Camilo Valenzuela | Solf J. Kimblee (Fullmetal Alchemist: Brotherhood, Reckless Crimson Alchemist Officer) | CHL_Solf_J_Kimblee.jpg | G, Reckless |
| CHL | Carlos Prats | Roy Mustang (Fullmetal Alchemist: Brotherhood, Reformist Flame Alchemist Brigadier General) | CHL_Roy_Mustang.jpg | G, Career Officer |
| CHL | Fernando Bascuñan Arancibia | Brooklyn (Azur Lane, Chilean Navy Flagship CL-02 O'Higgins — fixes missing portrait) | CHL_Brooklyn.jpg | G, Invader |
| CHL | Héctor Martínez Amaro | Kain Fuery (Fullmetal Alchemist: Brotherhood, State Military Signals Officer) | CHL_Kain_Fuery.jpg | G, (no traits) |
| CHL | Juan Emilio Cheyre Toutin | Maria Ross (Fullmetal Alchemist: Brotherhood, Central Command Second Lieutenant) | CHL_Maria_Ross.jpg | G, Cautious |
| CHL | Luis Urzúa Merino | Radford (Azur Lane, Fletcher-class Sister to Chilean Destroyers Blanco Encalada & Cochrane) | CHL_Radford.jpg | G, Invader |
| CHL | Manuel Pinochet | Raven (Fullmetal Alchemist: Brotherhood, Central Command Lieutenant General — fixes missing portrait) | CHL_Raven.jpg | G, Harsh Leader |
| CHL | Manuel Torres de la Cruz | Alex Louis Armstrong (Fullmetal Alchemist: Brotherhood, Strong Arm Alchemist Artillery Major) | CHL_Alex_Louis_Armstrong.jpg | G, Bearer of Artillery |
| CHL | Pablo Wunderlich Piderit | St. Louis (Azur Lane, Brooklyn-class Cruiser Sister — fixes missing portrait) | CHL_St_Louis.jpg | G, Invader\|Harsh Leader |
| CHL | Ramón Valdés Martínez | Denny Brosh (Fullmetal Alchemist: Brotherhood, Central Command Sergeant) | CHL_Denny_Brosh.jpg | G, (no traits) |
| CHL | René Schneider | Rebecca Catalina (Fullmetal Alchemist: Brotherhood, Eastern HQ Career Officer) | CHL_Rebecca_Catalina.jpg | G, Career Officer |
| CHL | Roberto Viaux | SIG-556 (Girls' Frontline, Chilean FAMAE/SIG SG 540-556 Service Rifle T-Doll) | CHL_SIG_556.jpg | G, Career Officer\|Infantry Officer |
| CHL | Sergio Castillo Aránguiz | SIG MCX (Girls' Frontline, SIG Tactical Carbine T-Doll) | CHL_SIG_MCX.jpg | G, Career Officer\|Politically Connected |
| CHL | Sergio Cid Araya | Honolulu (Azur Lane, Brooklyn-class Cruiser Sister — fixes missing portrait) | CHL_Honolulu.jpg | G, Invader\|Inflexible Strategist |
| CHL | Sergio Huidobro Justiniano | Fletcher (Azur Lane, Lead Ship of Chilean Blanco Encalada / Cochrane Destroyer Class) | CHL_Fletcher.jpg | G, Invader |
| CHL | Tomás Opazo Santander | Basque Grand (Fullmetal Alchemist: Brotherhood, Iron Blood Artillery Brigadier General — fixes missing portrait) | CHL_Basque_Grand.jpg | G, Bearer of Artillery |
| CHL | Tulio Marambio | G3 (Girls' Frontline, Chilean FACh & Marine Service Battle Rifle T-Doll) | CHL_G3.jpg | G, Cautious |
| CHL | Lisandro Contreras Tapia | MG3 (Girls' Frontline, Chilean Army Rheinmetall MG3 Machine Gun T-Doll) | CHL_MG3.jpg | G, (no traits) |
| CHL | Roberto Souper Onfray | M14 (Girls' Frontline, Chilean Cold War Battle Rifle T-Doll — fixes missing portrait) | CHL_M14.jpg | G, Armor Officer\|Trickster |
| COL | Gustavo Rojas Pinilla | Motoko Kusanagi (Ghost in the Shell: SAC, Section 9 Major & South American War Ranger) | COL_Motoko_Kusanagi.jpg | FM, Charismatic\|War Hero\|Engineer\|Media Personality |
| COL | Luis Carlos Camacho Leyva | Batou (Ghost in the Shell: SAC, Section 9 Ranger Assault Veteran — fixes missing portrait) | COL_Batou.jpg | FM, Harsh Leader\|Infantry Leader\|Aggressive Assaulter |
| COL | Régulo Gaitán Patiño | Daisuke Aramaki (Ghost in the Shell: SAC, Section 9 Chief & Former Military Intelligence) | COL_Daisuke_Aramaki.jpg | FM, Politically Connected\|Old Guard |
| COL | Alfredo Duarte Blum | Akira Kubota (Ghost in the Shell: SAC, JGSDF Army Intelligence Colonel) | COL_Akira_Kubota.jpg | FM, War Hero\|Unyielding Defender |
| COL | Gabriel París Gordillo | Hideo Kuze (Ghost in the Shell: 2nd GIG, Former PKF Infantry Commander) | COL_Hideo_Kuze.jpg | FM, War Hero\|Politically Connected\|Offensive Doctrine |
| COL | Alberto Ruiz Novoa | Togusa (Ghost in the Shell: SAC, Section 9 Tactical Investigator — fixes missing portrait) | COL_Togusa.jpg | G, Brilliant Strategist\|War Hero\|Infantry Officer\|Organizer |
| COL | Deogracias Fonseca Espinosa | Ishikawa (Ghost in the Shell: SAC, Intelligence & Urban Ops Veteran — fixes missing portrait) | COL_Ishikawa.jpg | G, Politically Connected\|Career Officer\|Urban Assault Specialist |
| COL | Álvaro Valencia Tovar | Saito (Ghost in the Shell: SAC, South American War Commando Sniper — fixes missing portrait) | COL_Saito.jpg | G, War Hero\|Cautious\|Commando |
| COL | Abraham Varón | Pazu (Ghost in the Shell: SAC, Former Military Police & Undercover Commando — fixes missing portrait) | COL_Pazu.jpg | G, Commando\|Career Officer |
| COL | Fernando Landazábal Reyes | Borma (Ghost in the Shell: SAC, Demolitions & Heavy Ordnance Specialist — fixes missing portrait) | COL_Borma.jpg | G, Career Officer\|Bearer of Artillery |
| COL | Gerardo Ayerbe Chaux | Kazundo Gouda (Ghost in the Shell: 2nd GIG, Cabinet Intelligence Strategist — fixes missing portrait) | COL_Kazundo_Gouda.jpg | G, Old Guard |
| COL | Gustavo Berrío Muñoz | Azuma (Ghost in the Shell: SAC, Section 9 Tactical Officer — fixes missing portrait) | COL_Azuma.jpg | G, Politically Connected\|Panzer Officer |
| COL | Hernán Hurtado Vallejo | M16A1 (Girls' Frontline, Veteran Jungle Warfare AR Team Commander — fixes missing portrait) | COL_M16A1.jpg | G, War Hero\|Brilliant Strategist\|Jungle Rat\|Infantry Officer |
| COL | Iván Berrío Jaramillo | X95 (Girls' Frontline, Colombian Presidential Guard & Lancero Rifle T-Doll — fixes missing portrait) | COL_X95.jpg | G, Politically Connected |
| COL | Jaime Fajardo Pinzón | ST AR-15 (Girls' Frontline, AR Team Infantry Tactician — fixes missing portrait) | COL_ST_AR_15.jpg | G, Infantry Leader |
| COL | José Joaquín Matallana | M4 SOPMOD II (Girls' Frontline, AR Team Offensive Assault Specialist) | COL_M4_SOPMOD_II.jpg | G, War Hero\|Brilliant Strategist\|Offensive Doctrine |
| COL | Ramón Arturo Rincón Quiñones | Micro Uzi (Girls' Frontline, Colombian Mobile Security SMG T-Doll — fixes missing portrait) | COL_Micro_Uzi.jpg | G, Cavalry Officer\|Brilliant Strategist |
| COL | Álvaro Herrera Calderón | M60 (Girls' Frontline, Colombian Jungle Counter-Insurgency MG T-Doll — fixes missing portrait) | COL_M60.jpg | G, Career Officer\|Commando\|War Hero |
| CLC | César Augusto Cuellar Velandia | Tomomi Masaoka (Psycho-Pass, Veteran Old Guard Field Commander) | CLC_Tomomi_Masaoka.jpg | FM, Old Guard\|War Hero\|Infantry Leader\|Mountaineer |
| CLC | Luis Carlos Camacho Leyva | Shinya Kogami (Psycho-Pass, SAD Tactical Assault Enforcer — fixes missing portrait & cross-tag duplicate) | CLC_Shinya_Kogami.jpg | FM, Harsh Leader\|Infantry Leader\|Aggressive Assaulter |
| CLC | Alberto Gómez Arenas | Nobuchika Ginoza (Psycho-Pass, Division 1 Inspector & SAD Officer — fixes missing portrait) | CLC_Nobuchika_Ginoza.jpg | G, Infantry Officer\|Politically Connected |
| CLC | Efraín González | Shusei Kagari (Psycho-Pass, Division 1 Irregular Enforcer — fixes missing portrait) | CLC_Shusei_Kagari.jpg | G, Guerilla Fighter\|Cavalry Officer |
| CLC | Harold Bedoya Pizarro | Teppei Sugou (Psycho-Pass, Ministry of Defense Colonel — fixes missing portrait) | CLC_Teppei_Sugou.jpg | G, Infantry Officer\|Politically Connected |
| CLC | Hernando Currea Cubides | Frederica Hanashiro (Psycho-Pass, Foreign Affairs SAD Director) | CLC_Frederica_Hanashiro.jpg | G, Old Guard\|Politically Connected\|Harsh Leader |
| CLC | Hernando Forero Gómez | Yayoi Kunizuka (Psycho-Pass, Division 1 Tactical Enforcer) | CLC_Yayoi_Kunizuka.jpg | G, (no traits) |
| CLC | Jair Giraldo | Shogo Makishima (Psycho-Pass, Insurgent Mastermind — fixes missing portrait) | CLC_Shogo_Makishima.jpg | G, Guerilla Fighter\|Cavalry Officer |
| CLC | Jesus Maria Oviedo | Arata Shindo (Psycho-Pass, Division 1 Inspector) | CLC_Arata_Shindo.jpg | G, (no traits) |
| CLC | José Gonzalo Forero Delgadillo | Kei Mikhail Ignatov (Psycho-Pass, Former Military Combat Veteran & Inspector — fixes missing portrait) | CLC_Kei_Mikhail_Ignatov.jpg | G, Infantry Leader\|Career Officer\|Mountaineer |
| CLC | Manuel Jaime Guerrero Paz | Mika Shimotsuki (Psycho-Pass, Hardline Chief Inspector — fixes missing portrait) | CLC_Mika_Shimotsuki.jpg | G, Infantry Officer\|Politically Connected\|Harsh Leader |
| CLC | Miguel Francisco Vega Uribe | Akane Tsunemori (Psycho-Pass, Public Safety Bureau Chief Inspector — fixes missing portrait) | CLC_Akane_Tsunemori.jpg | G, Harsh Leader\|Old Guard\|Politically Connected |
| CLD | Diógenes Gil | Kasper Hekmatyar (Jormungand, HCLI Arms Division Commander) | CLD_Kasper_Hekmatyar.jpg | FM, (no traits) |
| CLD | Eduardo Bónitto | Chiquita (Jormungand, Veteran Security & Infantry Commander) | CLD_Chiquita.jpg | G, Old Guard\|Infantry Officer |
| CLD | Gabriel Puyana | Akihiko Tojo (Jormungand, Former Defense Ministry SR Officer — fixes missing portrait) | CLD_Akihiko_Tojo.jpg | G, Infantry Officer |
| CLD | Ignacio Augusto Moreno Guerrero | Allen M. Sumner (Azur Lane, Lead Ship of Colombian Destroyers ARC Antioquia & ARC Caldas — fixes missing portrait) | CLD_Allen_M_Sumner.jpg | G, War Hero\|Naval Liaison |
| CLD | Jorge E. Villamizar | Valmet (Jormungand, Former Rapid Deployment Force Major — fixes missing portrait) | CLD_Valmet.jpg | G, War Hero\|Brilliant Strategist\|Harsh Leader |
| CLD | Walther Kölle | U-522 (Azur Lane, Iron Blood Type IXC Caribbean/Atlantic Submarine) | CLD_U_522.jpg | G, War Hero\|Naval Liaison |
| CLL | Guadalupe Salcedo Unda | Orga Itsuka (Gundam: Iron-Blooded Orphans, Commander of Tekkadan Revolutionary Brigade) | CLL_Orga_Itsuka.jpg | FM, War Hero |
| CLL | Rafael Navas Pardo | Mikazuki Augus (Gundam: Iron-Blooded Orphans, Tekkadan Vanguard Ace) | CLL_Mikazuki_Augus.jpg | G, War Hero\|Infantry Leader |
| CLL | Dumar Aljure "El Valiente" | Akihiro Altland (Gundam: Iron-Blooded Orphans, Tekkadan Heavy Assault Commander — fixes missing portrait) | CLL_Akihiro_Altland.jpg | G, Guerilla Fighter\|War Hero |
| CLL | Eduardo Franco Isaza | Norba Shino (Gundam: Iron-Blooded Orphans, Tekkadan Ryusei-Go Raider — fixes missing portrait) | CLL_Norba_Shino.jpg | G, Guerilla Fighter |
| CLL | Fabio Vásquez Castaño | Eugene Sevenstark (Gundam: Iron-Blooded Orphans, Tekkadan Deputy Commander — fixes missing portrait) | CLL_Eugene_Sevenstark.jpg | G, Guerilla Fighter\|War Hero\|Infantry Officer\|Politically Connected |
| CLL | Isauro Yosa | Biscuit Griffon (Gundam: Iron-Blooded Orphans, Tekkadan Staff & Logistics Officer) | CLL_Biscuit_Griffon.jpg | G, (no traits) |
| CLL | José William Aranguren "Desquite" | Nadi Yukinojo Kassapa (Gundam: Iron-Blooded Orphans, Tekkadan Chief Field Mechanic — fixes missing portrait) | CLL_Nadi_Yukinojo_Kassapa.jpg | G, Guerilla Fighter |
| CLL | Juan de la Cruz Varela | Chad Chadan (Gundam: Iron-Blooded Orphans, Tekkadan Earth Branch Officer — fixes missing portrait) | CLL_Chad_Chadan.jpg | G, War Hero\|Guerilla Fighter |
| CLL | Libardo Mora Toro | Dante Mogro (Gundam: Iron-Blooded Orphans, Tekkadan Combat Pilot — fixes missing portrait) | CLL_Dante_Mogro.jpg | G, Guerilla Fighter\|War Hero\|Politically Connected |
| CLL | Manuel Vásquez Castaño | Takaki Uno (Gundam: Iron-Blooded Orphans, Tekkadan Earth Branch Commander — fixes missing portrait) | CLL_Takaki_Uno.jpg | G, Guerilla Fighter\|War Hero\|Infantry Officer\|Politically Connected |
| CLL | Pedro Antonio Marín "Tirofijo" | McGillis Fareed (Gundam: Iron-Blooded Orphans, Revolutionary Reformist Strategist — fixes missing portrait) | CLL_McGillis_Fareed.jpg | G, War Hero\|Politically Connected\|Infantry Officer\|Guerilla Fighter |
| CLL | Pedro León Arboleda | Naze Turbine (Gundam: Iron-Blooded Orphans, Turbines Allied Commander — fixes missing portrait) | CLL_Naze_Turbine.jpg | G, Politically Connected\|Guerilla Fighter\|War Hero |
| CLL | Pedro Vásquez Rendón | Amida Arca (Gundam: Iron-Blooded Orphans, Turbines Chief Combat Ace — fixes missing portrait) | CLL_Amida_Arca.jpg | G, Politically Connected\|Guerilla Fighter\|War Hero |
| CLL | Ricardo Lara Parada | Lafter Frankland (Gundam: Iron-Blooded Orphans, Turbines Vanguard Pilot — fixes missing portrait) | CLL_Lafter_Frankland.jpg | G, War Hero\|Infantry Officer |
| CLL | Saúl Fajardo | Azee Gurumin (Gundam: Iron-Blooded Orphans, Turbines Tactical Wing Leader — fixes missing portrait) | CLL_Azee_Gurumin.jpg | G, Guerilla Fighter |
| CLL | Ciro Trujillo Castaño | Ride Mass (Gundam: Iron-Blooded Orphans, Tekkadan Guerrilla Fighter — fixes missing portrait) | CLL_Ride_Mass.jpg | G, Guerilla Fighter\|Infantry Officer |
| CLL | Hernando González Acosta | Hush Middy (Gundam: Iron-Blooded Orphans, Tekkadan Mobile Suit Trooper — fixes missing portrait) | CLL_Hush_Middy.jpg | G, Politically Connected\|War Hero\|Guerilla Fighter |
| CLL | Jacinto Cruz Usma | Aston Altland (Gundam: Iron-Blooded Orphans, Tekkadan Earth Defense Pilot) | CLL_Aston_Altland.jpg | G, (no traits) |
| CLL | Plinio Murillo "Capitán Veneno" | Zack Lowe (Gundam: Iron-Blooded Orphans, Tekkadan Field Technician — fixes missing portrait) | CLL_Zack_Lowe.jpg | G, Trickster\|War Hero\|Guerilla Fighter |
| CLL | Rafael Rangel Gómez | Dane Uhai (Gundam: Iron-Blooded Orphans, Tekkadan Heavy Support Trooper — fixes missing portrait) | CLL_Dane_Uhai.jpg | G, War Hero\|Guerilla Fighter |
| CLL | Teófilo Rojas Varón | Kudelia Aina Bernstein (Gundam: Iron-Blooded Orphans, Maiden of the Martian Revolution) | CLL_Kudelia_Aina_Bernstein.jpg | G, (no traits) |
| MZB | William Westmoreland | Intrepid (Azur Lane, Cold War Eagle Union Fleet Carrier — normalizes MZB_USA_ prefix) | MZB_Intrepid.jpg | FM, Offensive Doctrine\|Organizer\|Fast Planner\|Aggressive Assaulter |
| KTG | Jean Schramme | Mao (Jormungand, Former Artillery Officer & HCLI Mercenary Commander) | KTG_Mao.jpg | FM, (no traits) |
| KTG | Alistair Wicks | Renato Socci (Jormungand, Former Bersaglieri Intelligence & Commando Officer) | KTG_Renato_Socci.jpg | G, (no traits) |
| KTG | Guy Weber | Ugo (Jormungand, HCLI Tactical Security Specialist) | KTG_Ugo.jpg | G, (no traits) |
| ZAM | Casimir Michael Grigg | Indra (Arknights, Victorian Commonwealth Glasgow Vanguard Commander) | ZAM_Indra.jpg | FM, (no traits) |
| ZAM | Kingsley Chinkuli | Spot (Arknights, Sargon Savanna Defender) | ZAM_Spot.jpg | G, (no traits) |
| ZAM | Reuben Kamanga | Estelle (Arknights, Sargon Assault Guard) | ZAM_Estelle.jpg | G, (no traits) |
| RMB | Hastings Kamuzu Banda | Vendela (Arknights, Victorian Commonwealth Medic Officer) | RMB_Vendela.jpg | FM, (no traits) |
| RMB | Flax Katoba Musopole | Ethan (Arknights, Insurgent Infiltrator & Ambusher Specialist) | RMB_Ethan.jpg | G, (no traits) |
| LTH | Moshoeshoe II | Ichibe Hyosube (Bleach, Leader of the Sky Palace Royal Guard Zero Division) | LTH_Ichibe_Hyosube.jpg | FM, (no traits) |
| LTH | Elias Phisoana Ramaema | Oetsu Nimaiya (Bleach, Zero Division Royal Guard General) | LTH_Oetsu_Nimaiya.jpg | G, (no traits) |
| LTH | Justin Lekhanya | Tenjiro Kirinji (Bleach, Zero Division First Officer) | LTH_Tenjiro_Kirinji.jpg | G, (no traits) |
| SWZ | Sobhuza II | Yoruichi Shihoin (Bleach, 22nd Sovereign Head of the Royal House of Shihoin) | SWZ_Yoruichi_Shihoin.jpg | FM, (no traits) |
| SWZ | J. M. B. Sukati | Soi Fon (Bleach, Commander-in-Chief of the Royal Onmitsukido) | SWZ_Soi_Fon.jpg | G, (no traits) |
| SWZ | Makhosini Dlamini | Kisuke Urahara (Bleach, Royal Shihoin Retainer & Former 12th Division Captain) | SWZ_Kisuke_Urahara.jpg | G, (no traits) |
| SWZ | Maphevu Dlamini | Yushiro Shihoin (Bleach, 23rd Noble Head of the Royal House of Shihoin) | SWZ_Yushiro_Shihoin.jpg | G, (no traits) |
| SWZ | Bhekimpi Dlamini | Tessai Tsukabishi (Bleach, Grand Kido Commander of House Shihoin) | SWZ_Tessai_Tsukabishi.jpg | G, (no traits) |
| MAD | Erhard Milch | Adolfine Galland (Strike Witches, General der Jagdflieger of Imperial Karlsland — normalizes MDG_ prefix) | MAD_Adolfine_Galland.jpg | FM, Old Guard\|Engineer\|Scavenger |
| MAD | Alexander Löhr | Heinrike Sayn-Wittgenstein (Strike Witches, Imperial Karlsland Night-Fighter Commander — normalizes MDG_ prefix) | MAD_Heinrike_Sayn_Wittgenstein.jpg | FM, War Hero\|Trickster |
| MAD | Horst von Oppenfeld | Helma Lennartz (Strike Witches, Imperial Karlsland Jet Test Squadron Ace — normalizes MDG_ prefix) | MAD_Helma_Lennartz.jpg | FM, War Hero\|Trickster |
| MAD | Hans-Joachim Marseille | Raisa Pottgen (Strike Witches, 504th Tropical Squadron Karlsland Ace — normalizes MDG_ prefix) | MAD_Raisa_Pottgen.jpg | FM, War Hero\|Brilliant Strategist |
| MAD | Werner Goldberg | Viviana (Arknights, Leithanian Candle Knight & Dissident Noble Officer — normalizes MDG_ prefix) | MAD_Viviana.jpg | G, Media Personality\|Cautious\|Trickster |
| MAD | Paul-Ludwig Hirschfeld | Ebenholz (Arknights, Leithanian Dissident Noble — normalizes MDG_ prefix) | MAD_Ebenholz.jpg | G, (no traits) |
| MAD | Walter Hollaender | Czerny (Arknights, Leithanian Resistance Officer — normalizes MDG_ prefix) | MAD_Czerny.jpg | G, Infantry Leader |
| MAD | Willi Stoph | Lessing (Arknights, Leithanian Vanguard Officer — normalizes MDG_ prefix) | MAD_Lessing.jpg | G, Politically Connected\|Infantry Leader\|Jungle Rat |
| GRO | Hans Hüttig | Tareus (Girls' Frontline, Supreme Military Commander of Paradeus) | GRO_Tareus.jpg | FM, Harsh Leader\|Politically Connected\|Organizer\|Thorough Planner |
| GRO | Otto Förschner | Narciss (Girls' Frontline, Paradeus Heavy Assault Vanguard Nyto) | GRO_Narciss.jpg | FM, War Hero\|Panzer Leader\|Desert Fox |
| GRO | Arthur Liebehenschel | Nimogen (Girls' Frontline, Paradeus Tactical Command Nyto) | GRO_Nimogen.jpg | G, Cautious\|Infantry Leader |
| GRO | Karl Chmielewski | Mercurows (Girls' Frontline, Paradeus Twin Enforcer Nyto) | GRO_Mercurows.jpg | G, Harsh Leader\|Engineer |
| GRO | Richard Baer | Bramedb (Girls' Frontline, Paradeus Cyber-Intelligence & Trickster Nyto) | GRO_Bramedb.jpg | G, Organizer\|Trickster |
| CDL | Joe Slovo | Kyoshiro Tohdoh (Code Geass, Chief of Military Operations of the Black Knights) | CDL_Kyoshiro_Tohdoh.jpg | FM, (no traits) |
| CDL | Nelson Mandela | Lelouch Lamperouge (Code Geass, Zero, Leader of the Order of the Black Knights) | CDL_Lelouch_Lamperouge.jpg | G, (no traits) |
| CDL | Thabo Mbeki | Kaname Ohgi (Code Geass, Deputy Commander & Prime Minister of the Black Knights) | CDL_Kaname_Ohgi.jpg | G, (no traits) |
| HAC | Jacques-Stephen Alexis | Belo Betty (One Piece, East Army Commander of the Revolutionary Army — resolves HAI duplicate) | HAC_Belo_Betty.jpg | FM, Organization First\|Media Personality\|Anti-Fascist |
| HAC | Fred Baptiste | Bartholomew Kuma (One Piece, Founding Revolutionary Army Commander — normalizes HAI_ prefix) | HAC_Bartholomew_Kuma.jpg | G, Media Personality\|Commando\|Reckless\|Anti-Fascist |
| HAC | Gérald Brisson | Lindbergh (One Piece, South Army Commander of the Revolutionary Army — normalizes HAI_ prefix) | HAC_Lindbergh.jpg | G, Cautious\|Anti-Fascist |
| ONG | Nikolai Omelin | DP28 (Girls' Frontline, Karelian/Northern Front LMG Commander) | ONG_DP28.jpg | FM, Defensive Doctrine\|Infantry Officer\|War Hero |
| ONG | Vladimir Kirpichnikov | Suomi (Girls' Frontline, Finnish KP/-31 SMG Tactical Commander) | ONG_Suomi.jpg | FM, Infantry Officer\|Politically Connected |
| ONG | Alexei Fofanov | Mosin-Nagant (Girls' Frontline, Karelian Winter Rifle T-Doll) | ONG_Mosin_Nagant.jpg | G, Winter Specialist\|Infantry Officer |
| ONG | Alexei Afanasyev | SVD (Girls' Frontline, Precision Rifle Officer) | ONG_SVD.jpg | G, Career Officer\|Cavalry Officer |
| ONG | Vladimir Pchelintsev | SV-98 (Girls' Frontline, Karelian Winter Sniper T-Doll) | ONG_SV_98.jpg | G, Winter Specialist\|Infantry Officer |
| USC | William Westmoreland | Ticonderoga (Azur Lane, Cold War Eagle Union Fleet Carrier — normalizes USC_USA_ prefix & resolves MZB duplicate) | USC_Ticonderoga.jpg | FM, Offensive Doctrine\|Organizer\|Fast Planner\|Aggressive Assaulter |
| UGD | Idi Amin Dada | Fourth Raikage A (Naruto Shippuden, Supreme Commander of Kumogakure) | UGD_Fourth_Raikage_A.jpg | FM, (no traits) |
| UGD | Isaac Maliyamungu | Killer B (Naruto Shippuden, Kumogakure Eight-Tails Vanguard Champion) | UGD_Killer_B.jpg | G, (no traits) |
| UGD | Juma Butabika | Darui (Naruto Shippuden, Kumogakure First Division General) | UGD_Darui.jpg | G, (no traits) |
| UGD | Juma Oris | Cee (Naruto Shippuden, Kumogakure Sensory & Medical Officer) | UGD_Cee.jpg | G, (no traits) |
| UGD | Mustafa Adrisi | Omoi (Naruto Shippuden, Kumogakure Cloud Swordsman) | UGD_Omoi.jpg | G, (no traits) |
| TNZ | David Musuguri | Dodai (Naruto Shippuden, Veteran Kumogakure Strategist & Tactician) | TNZ_Dodai.jpg | FM, (no traits) |
| TNZ | Abdallah Twalipo | Samui (Naruto Shippuden, Kumogakure Elite Jonin Squad Captain) | TNZ_Samui.jpg | G, (no traits) |
| TNZ | M. S. H. Sarakikya | Karui (Naruto Shippuden, Kumogakure Frontline Assault Shinobi) | TNZ_Karui.jpg | G, (no traits) |
| LUO | Jaramogi Oginga Odinga | Mabui (Naruto Shippuden, Chief of Staff to the Raikage) | LUO_Mabui.jpg | FM, (no traits) |
| LUO | Hezekiah Ochuka | Atsui (Naruto Shippuden, Kumogakure Vanguard Shinobi) | LUO_Atsui.jpg | G, (no traits) |
| LUO | Elijah Masinde | Motoi (Naruto Shippuden, Kumogakure Veteran Jonin) | LUO_Motoi.jpg | G, (no traits) |
| RWA | Juvénal Habyarimana | Yugito Nii (Naruto Shippuden, Kumogakure Two-Tails Guardian Commander) | RWA_Yugito_Nii.jpg | FM, (no traits) |
| RWA | Aloys Simba | Toroi (Naruto Shippuden, Kumogakure Elite Magnet Release Jonin) | RWA_Toroi.jpg | G, (no traits) |
| GHA | Ignatius Kutu Acheampong | Onyankopon (Attack on Titan, Anti-Marleyan Liberation Leader — named after Akan/Ashanti Creator God of Ghana) | GHA_Onyankopon.jpg | FM, Organization First\|Fast Planner |
| GHA | Emmanuel Bodjollé | Erwin Smith (Attack on Titan, 13th Commander of the Survey Corps) | GHA_Erwin_Smith.jpg | FM, Offensive Doctrine |
| GHA | Fred Akuffo | Levi Ackerman (Attack on Titan, Captain of the Survey Corps Special Operations Squad) | GHA_Levi_Ackerman.jpg | G, War Hero\|Reckless |
| GHA | Kléber Dadjo | Hange Zoe (Attack on Titan, 14th Commander of the Survey Corps) | GHA_Hange_Zoe.jpg | G, Infantry Officer\|Infantry Leader |
| GHA | Akwasi Afrifa | Dot Pixis (Attack on Titan, Commander-in-Chief of the Southern Garrison) | GHA_Dot_Pixis.jpg | G, (no traits) |
| GHA | Gnassingbé Eyadema | Keith Shadis (Attack on Titan, 12th Survey Corps Commander & Commandant) | GHA_Keith_Shadis.jpg | G, Harsh Leader |
| GHA | Joseph Arthur Ankrah | Armin Arlert (Attack on Titan, 15th Commander of the Survey Corps) | GHA_Armin_Arlert.jpg | G, (no traits) |
| GHA | Albert Kwesi Ocran | Mikasa Ackerman (Attack on Titan, Survey Corps Vanguard Ace) | GHA_Mikasa_Ackerman.jpg | G, (no traits) |
| GHA | Emmanuel Kwasi Kotoka | Jean Kirstein (Attack on Titan, Survey Corps Commanding Officer) | GHA_Jean_Kirstein.jpg | G, (no traits) |
| DAH | Christophe Soglo | Alsace (Azur Lane, Iris Orthodoxy Capital Ship) | DAH_Alsace.jpg | FM, (no traits) |
| DAH | Ibrahim Babangida | Bayard (Azur Lane, Iris Libre Light Cruiser Knight) | DAH_Bayard.jpg | FM, (no traits) |
| DAH | Alphonse Alley | Mogador (Azur Lane, Vichya Dominion Large Destroyer) | DAH_Mogador.jpg | G, (no traits) |
| DAH | Iropa Maurice Kouandété | Brennus (Azur Lane, Iris Orthodoxy Heavy Cruiser) | DAH_Brennus.jpg | G, (no traits) |
| DAH | Mathieu Kérékou | Strasbourg (Azur Lane, Vichya Dominion Battlecruiser) | DAH_Strasbourg.jpg | G, (no traits) |
| DAH | Paul-Émile de Souza | Marseillaise (Azur Lane, Iris Orthodoxy Fighting Angel Light Cruiser) | DAH_Marseillaise.jpg | G, (no traits) |
| DAH | Phillipe Akpo | Flandre (Azur Lane, Vichya Dominion Battleship) | DAH_Flandre.jpg | G, (no traits) |
| GUI | Noumandian Keita | Armakan Amun-Ra (Magi: The Labyrinth of Magic, Sovereign General of Heliohapt) | GUI_Armakan_Amun_Ra.jpg | FM, Thorough Planner\|Charismatic |
| GUI | Sidy Mahmoud Keita | Drakon (Magi: The Labyrinth of Magic, First General of Sindria) | GUI_Drakon.jpg | FM, (no traits) |
| GUI | Amílcar Cabral | Ja'far (Magi: The Labyrinth of Magic, Chief Tactical Strategist of Sindria) | GUI_Jafar.jpg | G, Trickster |
| GUI | Lansana Diané | Hinahoho (Magi: The Labyrinth of Magic, Veteran General of Sindria) | GUI_Hinahoho.jpg | G, (no traits) |
| GUI | Siaka Touré | Spartos (Magi: The Labyrinth of Magic, Lance General of Sindria) | GUI_Spartos.jpg | G, (no traits) |
| GUI | Thierno Ibrahima Diallo | Hakuryuu Ren (Magi: The Labyrinth of Magic, Revolutionary Prince-General) | GUI_Hakuryuu_Ren.jpg | G, (no traits) |
| SIE | David Lansana | Isaac Netero (Hunter x Hunter, 12th Chairman of the Hunter Association) | SIE_Isaac_Netero.jpg | FM, Offensive Doctrine\|Politically Connected |
| SIE | Andrew Juxon-Smith | Morel Mackernasey (Hunter x Hunter, Veteran Expedition Commander) | SIE_Morel_Mackernasey.jpg | G, Reckless\|Harsh Leader |
| SIE | John Amadu Bangura | Knuckle Bine (Hunter x Hunter, Frontline Vanguard Hunter) | SIE_Knuckle_Bine.jpg | G, Infantry Officer\|Bearer of Artillery |
| SIE | Joseph Saidu Momoh | Knov (Hunter x Hunter, Tactical Infiltration & Logistics Strategist) | SIE_Knov.jpg | G, Inflexible Strategist\|Cautious |
| SIE | Foday Sankoh | Shoot McMahon (Hunter x Hunter, Ambush & Trickster Hunter) | SIE_Shoot_McMahon.jpg | G, Trickster |
| SIE | Samuel Hinga Norman | Kite (Hunter x Hunter, Elite Expedition Survey Leader) | SIE_Kite.jpg | G, Organizer\|Skilled Staffer |
| YOR | Ládòkè Akintola | Akitaru Obi (Fire Force, Captain of Special Fire Force Company 8) | YOR_Akitaru_Obi.jpg | FM, Defensive Doctrine\|Charismatic\|Cavalry Leader |
| YOR | Mobolaji Johnson | Charon (Fire Force, Frontline Guardian Commander) | YOR_Charon.jpg | G, Adaptable\|Jungle Rat |
| YOR | Akintunde Akinsehinwa | Takehisa Hinawa (Fire Force, Lieutenant of Special Fire Force Company 8) | YOR_Takehisa_Hinawa.jpg | G, Infantry Leader |
| YOR | Benjamin Adekunle | Leonard Burns (Fire Force, Captain of Special Fire Force Company 1) | YOR_Leonard_Burns.jpg | G, Organizer |
| YOR | Olusegun Obasanjo | Benimaru Shinmon (Fire Force, Captain of Special Fire Force Company 7) | YOR_Benimaru_Shinmon.jpg | G, Trickster |
| LIB | Alford Russ | Saria (Arknights, Columbia Rhine Lab Defense Director) | LIB_Saria.jpg | FM, Organization First\|Inflexible Strategist\|Unyielding Defender |
| LIB | George T. Washington | Liskarm (Arknights, Columbia Blacksteel Worldwide Tactical Squad Leader) | LIB_Liskarm.jpg | G, Urban Assault Specialist\|Infantry Leader\|Ambusher |
| LIB | Jenkins Yancey | Franka (Arknights, Columbia Blacksteel Worldwide Vanguard Duelist) | LIB_Franka.jpg | G, Trickster\|Guerrilla Fighter |
| LIB | David Nimley | Jessica (Arknights, Columbia Blacksteel Worldwide Liberated Defender) | LIB_Jessica.jpg | G, Ranger |
| MAU | Ahmed Ould Bouceif | Gaara (Naruto Shippuden, Fifth Kazekage & Commander-in-Chief of Sunagakure) | MAU_Gaara.jpg | FM, (no traits) |
| MAU | Athié Hamath | Rasa (Naruto Shippuden, Fourth Kazekage of Sunagakure) | MAU_Rasa.jpg | FM, (no traits) |
| MAU | Ahmed Salim Ould Sidi | Temari (Naruto Shippuden, Sunagakure Wind Division Strategist) | MAU_Temari.jpg | G, (no traits) |
| MAU | Cimper Gabriel | Kankuro (Naruto Shippuden, Sunagakure Surprise Attack Division Captain) | MAU_Kankuro.jpg | G, (no traits) |
| MAU | Maaouya Ould Sid'Ahmed Taya | Baki (Naruto Shippuden, Sunagakure Advisory Council Senior Jōnin) | MAU_Baki.jpg | G, (no traits) |
| MAU | Mohamed Khouna Ould Haidalla | Chiyo (Naruto Shippuden, Veteran Elder Commander of Sunagakure) | MAU_Chiyo.jpg | G, (no traits) |
| MAU | Mohamed Mahmoud Ould Ahmed Louly | Pakura (Naruto Shippuden, Scorch Style Heroine of Sunagakure) | MAU_Pakura.jpg | G, (no traits) |
| MAU | Moustapha Ould Mohamed Saleck | Maki (Naruto Shippuden, Sunagakure Sealing Corps Commander) | MAU_Maki.jpg | G, (no traits) |
| SEN | Jean Alfred Diallo | Guichen (Azur Lane, Iris Libre Light Cruiser Knight) | SEN_Guichen.jpg | FM, Organization First\|Inflexible Strategist\|Infantry Officer |
| SEN | Amadou Abdoulaye Dieng | Suffren (Azur Lane, Iris Libre Heavy Cruiser Chevalier) | SEN_Suffren.jpg | G, Cavalry Officer\|Reckless |
| SEN | Daouda Niang | Painleve (Azur Lane, Iris Libre Fleet Carrier) | SEN_Painleve.jpg | G, Harsh Leader\|Brilliant Strategist |
| SEN | Idrissa Fall | Kersaint (Azur Lane, Vichya Dominion / Iris Orthodoxy Large Destroyer) | SEN_Kersaint.jpg | G, Cautious\|Inflexible Strategist |
| SEN | Joseph Louis Tavarez de Souza | Foch (Azur Lane, Vichya Dominion / Iris Orthodoxy Heavy Cruiser) | SEN_Foch.jpg | G, Urban Assault Specialist |
| SEN | Mamadou Niang | Dupleix (Azur Lane, Vichya Dominion / Iris Orthodoxy Heavy Cruiser) | SEN_Dupleix.jpg | G, Bearer of Artillery |
| GAY | Mikhail Antipin | Georgios (Fate/Grand Order, Patron Saint George of the Order) | GAY_Georgios.jpg | FM, Unyielding Defender\|Engineer\|Inflexible Strategist |
| GAY | Cyril Pavlov | Anastasia (Fate/Grand Order, Russian Grand Duchess & Winter Caster) | GAY_Anastasia.jpg | G, War Hero\|Winter Specialist |
| GAY | Frol Vaskin | Dobrynya Nikitich (Fate/Grand Order, Russian Bogatyr Knight) | GAY_Dobrynya_Nikitich.jpg | G, Infantry Leader\|Harsh Leader |
| GAY | Ilya Limonov | Amakusa Shirou (Fate/Grand Order, Ruler-Class Christian Commander) | GAY_Amakusa_Shirou.jpg | G, Organizer\|Career Officer |
| GAY | Ivan Kalinin | Martha (Fate/Grand Order, Dragon-Taming Saint Rider) | GAY_Martha.jpg | G, Ranger\|Hill Fighter\|Adaptable\|Infantry Officer |
| GAY | Zosim Makarov | Johanna (Fate/Grand Order, Ruler-Class Pontiff — normalized GAY_ONG_ prefix) | GAY_Johanna.jpg | G, Career Officer\|Infantry Leader |
| HAU | Siddiq Abubakar III | Ozymandias (Fate/Grand Order, Sun King Pharaoh of the Desert) | HAU_Ozymandias.jpg | FM, (no traits) |
| HAU | Ahmadu Bello | Nitocris (Fate/Grand Order, Sky-Horus Pharaoh Caster) | HAU_Nitocris.jpg | G, (no traits) |
| HAU | Mamadou Tandja | Ptolemaios (Fate/Grand Order, Warrior-Scholar Pharaoh of Alexandria) | HAU_Ptolemaios.jpg | G, (no traits) |
| HAU | Shehu Shagari | Cleopatra (Fate/Grand Order, Last Pharaoh Strategist) | HAU_Cleopatra.jpg | G, (no traits) |
| KAY | Abdoulaye Soumaré | Julius Novachrono (Black Clover, 28th Wizard King of the Clover Kingdom) | KAY_Julius_Novachrono.jpg | G, (no traits) |
| KAY | Moussa Traoré | Yami Sukehiro (Black Clover, Captain of the Black Bulls) | KAY_Yami_Sukehiro.jpg | G, (no traits) |
| KAY | Tiécoro Bagayoko | Fuegoleon Vermillion (Black Clover, Captain of the Crimson Lion Kings) | KAY_Fuegoleon_Vermillion.jpg | G, (no traits) |
| KAY | Yoro Diakité | Mereoleona Vermillion (Black Clover, Uncrowned Lioness Commander) | KAY_Mereoleona_Vermillion.jpg | G, (no traits) |
| MLI | Amadou Baba Diarra | Muhammad Avdol (JoJo's Bizarre Adventure: Stardust Crusaders, Magician's Red) | MLI_Muhammad_Avdol.jpg | FM, (no traits) |
| MLI | Guediouma Samake | Jotaro Kujo (JoJo's Bizarre Adventure: Stardust Crusaders, Star Platinum) | MLI_Jotaro_Kujo.jpg | G, (no traits) |
| MLI | Mamadou Madeira Keita | Joseph Joestar (JoJo's Bizarre Adventure: Stardust Crusaders, Veteran Expedition Leader) | MLI_Joseph_Joestar.jpg | G, (no traits) |
| FTF | Murtala Mohammed | Jean Pierre Polnareff (JoJo's Bizarre Adventure: Stardust Crusaders, Silver Chariot) | FTF_Jean_Pierre_Polnareff.jpg | FM, (no traits) |
| FTF | Muhammed Buhari | Noriaki Kakyoin (JoJo's Bizarre Adventure: Stardust Crusaders, Hierophant Green) | FTF_Noriaki_Kakyoin.jpg | G, (no traits) |
| FTF | Tunde Idiagbon | N'Doul (JoJo's Bizarre Adventure: Stardust Crusaders, Desert Sentinel of Geb) | FTF_N_Doul.jpg | G, (no traits) |
| SLG | Federico Gómez de Salazar | Szayelaporro Grantz (Bleach, Octava Espada of Hueco Mundo) | SLG_Szayelaporro_Grantz.jpg | FM, Organizer\|Thorough Planner |
| SLG | Jean Souètre | Zommari Rureaux (Bleach, Séptima Espada of Hueco Mundo) | SLG_Zommari_Rureaux.jpg | G, Mercenary\|Desert Fox |
| SLG | Kaúlza de Arriaga | Yammy Llargo (Bleach, Cero/Décima Espada of Hueco Mundo) | SLG_Yammy_Llargo.jpg | G, Harsh Leader\|Infantry Officer |
| ZAR | Seyni Kountché | Nozel Silva (Black Clover, Captain of the Silver Eagles) | ZAR_Nozel_Silva.jpg | FM, (no traits) |
| ZAR | Ali Saibou | William Vangeance (Black Clover, Captain of the Golden Dawn) | ZAR_William_Vangeance.jpg | G, (no traits) |
| KOM | Petro Grigorenko | Yukichi Fukuzawa (Bungo Stray Dogs, President of the Armed Detective Agency) | KOM_Yukichi_Fukuzawa.jpg | FM, Security Minister\|Infantry Leader\|Career Officer\|Skilled Staffer\|Expert Delegator |
| KOM | Valentin Varennikov | Ochi Fukuchi (Bungo Stray Dogs, Field Marshal of the Hunting Dogs) | KOM_Ochi_Fukuchi.jpg | FM, Charismatic\|Offensive Doctrine |
| KOM | Viktor Larionov | Ougai Mori (Bungo Stray Dogs, Boss & Strategic Architect of the Port Mafia) | KOM_Ougai_Mori.jpg | FM, Security Minister\|Infantry Officer\|Skilled Staffer\|Expert Delegator\|Urban Assault Specialist |
| KOM | Ivan Korolkov | Osamu Dazai (Bungo Stray Dogs, Master Tactician & Former Executive) | KOM_Osamu_Dazai.jpg | G, War Hero\|Media Personality\|Commando |
| KOM | Ivan Melkikh | Chuya Nakahara (Bungo Stray Dogs, Port Mafia Frontline Executive) | KOM_Chuya_Nakahara.jpg | G, Harsh Leader |
| KOM | Nikolay Gabov | Ranpo Edogawa (Bungo Stray Dogs, Ultra-Deduction Master Strategist) | KOM_Ranpo_Edogawa.jpg | G, Engineer\|Fortress Buster\|Trickster |
| KOM | Nikolay Oplesnin | Doppo Kunikida (Bungo Stray Dogs, Idealist Operations Deputy) | KOM_Doppo_Kunikida.jpg | G, Skilled Staffer\|Urban Assault Specialist |
| KOM | Yakov Pokus | Tetcho Suehiro (Bungo Stray Dogs, Hunting Dogs Vanguard Swordsman) | KOM_Tetcho_Suehiro.jpg | G, Career Officer\|Winter Specialist |
| KOM | Aleksandr Korotkov | Fyodor Dostoevsky (Bungo Stray Dogs, Leader of the Rats in the House of the Dead) | KOM_Fyodor_Dostoevsky.jpg | G, Politically Connected\|Organizer |
| KOM | Alexander Prokhanov | Nikolai Gogol (Bungo Stray Dogs, Decay of the Angel Enforcer) | KOM_Nikolai_Gogol.jpg | G, Politically Connected\|Harsh Leader\|Urban Assault Specialist |
| KOM | Gleb Sluchenkov | Ryunosuke Akutagawa (Bungo Stray Dogs, Port Mafia Strike Commander) | KOM_Ryunosuke_Akutagawa.jpg | G, Infantry Leader\|Harsh Leader |
| KOM | Nikolay Gorokhov | Teruko Okura (Bungo Stray Dogs, Vice-Commander of the Hunting Dogs) | KOM_Teruko_Okura.jpg | G, Harsh Leader |
| KOM | Viktor Lobanov | Atsushi Nakajima (Bungo Stray Dogs, Armed Detective Agency Vanguard) | KOM_Atsushi_Nakajima.jpg | G, Engineer\|Cautious |
| KOM | Vladimir Poremsky | Sigma (Bungo Stray Dogs, Sky Casino Manager & Decay of the Angel Operative) | KOM_Sigma.jpg | G, Politically Connected\|Engineer\|Urban Assault Specialist |
| KOM | Yuri Evtukovich | Saigiku Jouno (Bungo Stray Dogs, Hunting Dogs Interrogation Officer) | KOM_Saigiku_Jouno.jpg | G, Harsh Leader |
| KOM | Alexander Baluashvili | Ivan Goncharov (Bungo Stray Dogs, Rats in the House of the Dead Lieutenant) | KOM_Ivan_Goncharov.jpg | G, Politically Connected |
| KOM | Avgustin Vernikovsky | Alexander Pushkin (Bungo Stray Dogs, Rats in the House of the Dead Operative) | KOM_Alexander_Pushkin.jpg | G, Politically Connected |
| KOM | Dmitry Panin | Ango Sakaguchi (Bungo Stray Dogs, Special Division for Unusual Powers Councilor) | KOM_Ango_Sakaguchi.jpg | G, Politically Connected |
| KOM | Felix Serebrov | Sakunosuke Oda (Bungo Stray Dogs, Veteran Operative) | KOM_Sakunosuke_Oda.jpg | G, Politically Connected |
| KOM | Fritz Schmenkel | Michizo Tachihara (Bungo Stray Dogs, Hunting Dogs / Black Lizard Infiltrator) | KOM_Michizo_Tachihara.jpg | G, Politically Connected\|Winter Specialist |
| KOM | Mikhail Titov | Kouyou Ozaki (Bungo Stray Dogs, Port Mafia Executive) | KOM_Kouyou_Ozaki.jpg | G, Politically Connected\|Urban Assault Specialist |
| KOM | Vladimir Bushin | Ryuro Hirotsu (Bungo Stray Dogs, Commander of the Black Lizard) | KOM_Ryuro_Hirotsu.jpg | G, Politically Connected\|Urban Assault Specialist |
| WRS | Georgy Zhukov | Sovetsky Soyuz (Azur Lane, Supreme Flagship of the Northern Parliament) | WRS_Sovetsky_Soyuz.jpg | FM, Offensive Doctrine\|Armor Officer\|Media Personality\|War Hero |
| WRS | Mikhail Tukhachevsky | Kronshtadt (Azur Lane, Northern Parliament Battlecruiser Assault Commander) | WRS_Kronshtadt.jpg | FM, Offensive Doctrine\|Career Officer\|Panzer Leader\|Reckless\|Aggressive Assaulter |
| WRS | Alexander Yegorov | Berezovich Kryuger (Girls' Frontline, Veteran Soviet Red Army / MVD Commander) | WRS_Berezovich_Kryuger.jpg | FM, Old Guard\|Charismatic\|Career Officer\|Winter Specialist |
| WRS | Alexander Altunin | Arkhangelsk (Azur Lane, Northern Parliament Battleship of the WRS Capital) | WRS_Arkhangelsk.jpg | G, Inflexible Strategist\|Career Officer\|Winter Specialist |
| WRS | Andrey Grechko | AK-12 (Girls' Frontline, Task Force DEFY Tactical Squad Leader) | WRS_AK_12.jpg | G, Brilliant Strategist\|Career Officer\|Reckless |
| WRS | Sergey Akhromeyev | AN-94 (Girls' Frontline, Task Force DEFY Elite Assault Rifle) | WRS_AN_94.jpg | G, Infantry Officer\|Cautious\|Career Officer\|Infantry Leader\|Ambusher |
| WRS | Iona Yakir | Kursk (Azur Lane, Northern Parliament Armored Heavy Cruiser) | WRS_Kursk.jpg | G, Brilliant Strategist\|Cavalry Leader\|Combined Arms Expert\|Armor Officer |
| WRS | Ivan Yakubovsky | AK-15 (Girls' Frontline, Task Force DEFY Heavy Assault Specialist) | WRS_AK_15.jpg | G, War Hero\|Panzer Leader\|Career Officer\|Panzer Expert\|Armor Officer |
| WRS | Nikolay Ogarkov | AK-47 (Girls' Frontline, Red Army Kalashnikov Vanguard) | WRS_AK_47.jpg | G, Reckless\|Harsh Leader\|Brilliant Strategist |
| WRS | Sergey Sokolov | Volga (Azur Lane, Northern Parliament Fleet Carrier) | WRS_Volga.jpg | G, Media Personality\|Infantry Leader\|Career Officer |
| WRS | Vasily Chuikov | Angelia (Girls' Frontline, New Soviet Union Field Commander of Task Force DEFY) | WRS_Angelia.jpg | G, Panzer Leader\|Career Officer\|Brilliant Strategist\|Trickster\|Improvisation Expert\|Ranger |
| WRS | Viktor Kulikov | Kuybyshev (Azur Lane, Northern Parliament Light Cruiser) | WRS_Kuybyshev.jpg | G, Infantry Leader\|Cautious |
| WRS | Alexey Yepishev | RPK-16 (Girls' Frontline, Task Force DEFY Support Gunner & Trickster) | WRS_RPK_16.jpg | G, Politically Connected\|Trickster |
| WRS | Dmitry Ustinov | Chkalov (Azur Lane, Northern Parliament Aviation & Armaments Engineer) | WRS_Chkalov.jpg | G, Politically Connected\|Skilled Staffer\|Expert Delegator\|Logistics Wizard\|Organizer |
| WRS | Ieronim Uborevich | OTs-14 (Girls' Frontline, Soviet Spetsnaz Night-Queen Commander Groza) | WRS_OTs_14.jpg | G, Cautious\|Bearer of Artillery |
| WRS | Konstantin Telegin | AK-74M (Girls' Frontline, Soviet Guards Assault Rifle) | WRS_AK_74M.jpg | G, Politically Connected\|Harsh Leader |
| WRS | Nikolay Vatutin | AS Val (Girls' Frontline, Soviet Spetsnaz Suppressed Assault Rifle) | WRS_AS_Val.jpg | G, Reckless\|Trickster |
| WRS | Yan Gamarnik | PKP (Girls' Frontline, Russian Pecheneg Heavy Machine Gun) | WRS_PKP.jpg | G, Politically Connected\|Inflexible Strategist\|Organizer |
| SAM | Sergey Bunyachenko | Chrollo Lucilfer (Hunter x Hunter, Phantom Troupe Leader & Master Tactician) | SAM_Chrollo_Lucilfer.jpg | FM, Offensive Doctrine\|Brilliant Strategist\|Aggressive Assaulter |
| SAM | Andrey Vlasov | Hisoka Morow (Hunter x Hunter, Opportunistic Phantom Troupe Defector) | SAM_Hisoka_Morow.jpg | FM, Offensive Doctrine\|Inflexible Strategist\|Politically Connected |
| SAM | Mikhail Meandrov | Feitan Portor (Hunter x Hunter, Phantom Troupe Acting Commander) | SAM_Feitan_Portor.jpg | G, Politically Connected\|Cautious\|Winter Specialist |
| SAM | Fyodor Trukhin | Phinks Magcub (Hunter x Hunter, Phantom Troupe Vanguard Assault Commander) | SAM_Phinks_Magcub.jpg | G, Politically Connected\|Career Officer\|Infantry Leader |
| SAM | Konstantin Kromiadi | Nobunaga Hazama (Hunter x Hunter, Phantom Troupe First-Squad Veteran Swordsman) | SAM_Nobunaga_Hazama.jpg | G, Old Guard\|Reckless\|Trickster |
| SAM | Pavel Butkov | Machi Komacine (Hunter x Hunter, Phantom Troupe Founding Tactician) | SAM_Machi_Komacine.jpg | G, Cautious\|Infantry Leader |
| SAM | Vasily Malyshkin | Uvogin (Hunter x Hunter, Phantom Troupe Shock Vanguard) | SAM_Uvogin.jpg | G, War Hero\|Reckless\|Trickster |
| SAM | Viktor Maltsev | Shalnark (Hunter x Hunter, Phantom Troupe Intelligence & Aerial Operations Officer) | SAM_Shalnark.jpg | G, Commando\|Air Assault |
| SAM | Vladimir Bayersky | Franklin Bordeau (Hunter x Hunter, Phantom Troupe Heavy Firepower Specialist) | SAM_Franklin_Bordeau.jpg | G, War Hero\|Politically Connected\|Engineer |
| SAM | Alexander Scheglov | Pakunoda (Hunter x Hunter, Phantom Troupe Founding Intelligence Organizer) | SAM_Pakunoda.jpg | G, Old Guard\|Organizer |
| SAM | Georgy Zhilenkov | Shizuku Murasaki (Hunter x Hunter, Phantom Troupe Cleanup & Support Officer) | SAM_Shizuku_Murasaki.jpg | G, Infantry Leader\|Hill Fighter |
| SAM | Nikolay Tarasov | Illumi Zoldyck (Hunter x Hunter, Ruthless Assassin Enforcer) | SAM_Illumi_Zoldyck.jpg | G, Harsh Leader\|Infantry Leader |
| VYT | Boris Smyslovsky | Hellagur (Arknights, Veteran General of the Imperial Ursus Army) | VYT_Hellagur.jpg | FM, Old Guard\|Career Officer\|Organizer\|Skilled Staffer\|Logistics Wizard |
| VYT | Nikolay Fyodorov | Zima (Arknights, General Zima — Ursus Student Self-Governing Group Leader) | VYT_Zima.jpg | FM, Inflexible Strategist\|Media Personality\|Organizer\|Offensive Doctrine |
| VYT | Adrian Lyubishchev | Rosa (Arknights, Natalya Rostova — Aristocratic Ursus Noble Officer) | VYT_Rosa.jpg | G, Media Personality\|Armor Officer |
| VYT | Boris Lyubishchev | Tachanka (Arknights, Russian Spetsnaz Heavy Weapons Specialist Alexsandr Senaviev) | VYT_Tachanka.jpg | G, Bearer of Artillery\|Reckless |
| VYT | Igor Sakharov | Pozyomka (Arknights, Avdotya — Exiled Ursus Noblewoman & Crossbow Marksman) | VYT_Pozyomka.jpg | G, Reckless\|Trickster |
| VYT | Mikhail Levitov | Istina (Arknights, Anna Morozova — Ursus Tactical Strategist) | VYT_Istina.jpg | G, Old Guard\|Politically Connected\|War Hero\|Winter Specialist |
| VYT | Vladimir Granitov | Gummy (Arknights, Rada — Ursus Defender Vanguard) | VYT_Gummy.jpg | G, Inflexible Strategist\|Infantry Leader |
| VYT | Grigory Lamsdorf | Leto (Arknights, Rosalind — Ursus Guard Operator) | VYT_Leto.jpg | G, Cautious\|Commando |
| VYT | Konstantin Cherkasov | Absinthe (Arknights, Zoya — Ursus Chernobog Police Officer) | VYT_Absinthe.jpg | G, Cavalry Officer\|Hill Fighter |
| VYT | Nikolay Rutchenko | Santalla (Arknights, Simone — Northern Tundra Frost Caster) | VYT_Santalla.jpg | G, Infantry Officer\|Engineer |
| VYT | Vladimir Vygran | Typhon (Arknights, Northern Icefield Heavy Siege Huntress) | VYT_Typhon.jpg | G, Old Guard\|Cautious\|Infantry Officer |
| GOR | Ivan Chernyakhovsky | Sousuke Sagara (Full Metal Panic!, Mithril SRT Armored Mecha Ace Urzu-7) | GOR_Sousuke_Sagara.jpg | FM, Charismatic\|Trickster\|Armor Officer\|Panzer Leader\|Panzer Expert |
| GOR | Mikhail Katukov | Andrei Kalinin (Full Metal Panic!, Former Soviet Spetsnaz Major & Mithril Operations Commander) | GOR_Andrei_Kalinin.jpg | G, Panzer Leader\|Armor Officer |
| GOR | Nikolai Averin | Teletha Testarossa (Full Metal Panic!, Mithril Captain & TDD-1 Commanding Officer) | GOR_Teletha_Testarossa.jpg | G, Panzer Leader\|Bearer of Artillery\|Trickster |
| GOR | Pyotr Lashchenko | Melissa Mao (Full Metal Panic!, Mithril SRT Commander Urzu-2) | GOR_Melissa_Mao.jpg | G, Panzer Leader\|Cautious\|Armor Officer |
| GOR | Semyon Krivoshein | Kurz Weber (Full Metal Panic!, Mithril SRT Armored Sniper Urzu-6) | GOR_Kurz_Weber.jpg | G, Panzer Leader |
| GOR | Boris Golovchiner | Belfangan Clouseau (Full Metal Panic!, Mithril SRT Commander Urzu-1) | GOR_Belfangan_Clouseau.jpg | G, Engineer\|Armor Officer |
| GOR | Mikhail Shalin | Richard Mardukas (Full Metal Panic!, Mithril Executive Officer "Duke") | GOR_Richard_Mardukas.jpg | G, Harsh Leader\|Armor Officer |
| GOR | Pyotr Norytsyin | Leonard Testarossa (Full Metal Panic!, Amalgam Armored Commander) | GOR_Leonard_Testarossa.jpg | G, Cautious\|Harsh Leader |
| GOR | Sergey Bystrov | Kaname Chidori (Full Metal Panic!, Whispered Black-Technology Engineer) | GOR_Kaname_Chidori.jpg | G, Engineer |
| PRM | Gutrum Vagner | Pandora's Actor (Overlord, Fanatical German-Uniformed Area Guardian of Nazarick) | PRM_Pandoras_Actor.jpg | FM, Reckless\|Harsh Leader\|Charismatic\|Trickster |
| PRM | Baldur Goltz | Demiurge (Overlord, Strategic Commander of Nazarick's Defensive & Invasion Forces) | PRM_Demiurge.jpg | G, Armor Officer\|Panzer Leader |
| PRM | Feliks Shnayder | Albedo (Overlord, Overseer of the Floor Guardians of Nazarick) | PRM_Albedo.jpg | G, Media Personality\|Harsh Leader\|Urban Assault Specialist |
| PRM | Filip Leman | Cocytus (Overlord, Warrior General of the Frozen 5th Floor) | PRM_Cocytus.jpg | G, Inflexible Strategist\|Trickster |
| PRM | Gabriel Shvarzenbakh | Shalltear Bloodfallen (Overlord, Vanguard Floor Guardian of Nazarick) | PRM_Shalltear_Bloodfallen.jpg | G, Reckless\|Commando |
| PRM | Tristan Shmit | Sebas Tian (Overlord, Commander of the Pleiades Combat Maids) | PRM_Sebas_Tian.jpg | G, Infantry Officer\|Winter Specialist |
| TML | Ryszard Kukliński | Flametail (Arknights, Sona — Kazimierz Pinus Sylvestris Resistance Knight Commander) | TML_Flametail.jpg | G, Cautious |
| MPR | Maxim Starostin | Admiral Nakhimov (Azur Lane, Northern Parliament PR7 Polar Fleet Carrier Flagship) | MPR_Admiral_Nakhimov.jpg | FM, War Hero\|Politically Connected\|Logistics Wizard\|Defensive Doctrine\|Winter Specialist |
| MPR | Alexey Ruchkin | Gremyashchy (Azur Lane, Soviet Northern Fleet Guards Destroyer at Murmansk/Polyarny) | MPR_Gremyashchy.jpg | G, Harsh Leader\|Trickster\|Guerrilla Fighter\|Winter Specialist |
| MPR | Ivan Zaitsev | Gromky (Azur Lane, Soviet Northern Fleet Gnevny-Class Polar Destroyer at Murmansk) | MPR_Gromky.jpg | G, War Hero\|Infantry Officer\|Skirmisher\|Winter Specialist |
| MPR | Lev A. Shestakov | Stremitelny (Azur Lane, Soviet Northern Fleet Gnevny-Class Destroyer at Murmansk) | MPR_Stremitelny.jpg | G, War Hero\|Trickster\|Improvisation Expert |
| MPR | Boris Zaitsev | Svirepy (Azur Lane, Northern Parliament Storozhevoy-Class Arctic Destroyer) | MPR_Svirepy.jpg | G, Bearer of Artillery\|Winter Specialist |
| MPR | Sergey Burmistrov | Oleg (Azur Lane, Northern Parliament Bogatyr-Class Protected Cruiser) | MPR_Oleg.jpg | G, Organizer\|Winter Specialist |
| VOL | Vasily Ivanov | Claude Wallace (Valkyria Chronicles 4, Squad E Commanding Officer in Operation Cygnus) | VOL_Claude_Wallace.jpg | FM, War Hero\|Cautious\|Defensive Doctrine |
| VOL | Mikhail Vlasov | Riley Miller (Valkyria Chronicles 4, Squad E Artillery & Ragnite Engineering Officer) | VOL_Riley_Miller.jpg | G, Bearer of Artillery\|Panzer Leader\|Winter Specialist |
| VOL | Pavel Belyayev | Kai Schulen (Valkyria Chronicles 4, "One-Shot Killer" Winter Sharpshooter Sergeant) | VOL_Kai_Schulen.jpg | G, Infantry Officer\|Engineer |
| VOL | Peter Kapustin | Raz (Valkyria Chronicles 4, Squad E Shocktrooper Sergeant) | VOL_Raz.jpg | G, Old Guard\|Trickster\|Improvisation Expert |
| VOL | Valentin Bakhlakov | Minerva Victor (Valkyria Chronicles 4, Squad F Commanding Officer & Winter Tactician) | VOL_Minerva_Victor.jpg | G, Engineer\|Winter Specialist |
| VOR | Boris Trofimov | Magellan (One Piece, Chief Warden of Impel Down's Freezing Prison Fortress) | VOR_Magellan.jpg | G, Infantry Officer\|Organizer |
| VOR | Pyotr Gladkov | Shiryu (One Piece, Head Jailer "Shiryu of the Rain" of Impel Down) | VOR_Shiryu.jpg | G, Harsh Leader\|Winter Specialist |
| VOR | Stepan Garanin | Hannyabal (One Piece, Vice Warden of Impel Down's Freezing Hell) | VOR_Hannyabal.jpg | G, Career Officer\|Engineer |
| ORE | Ludvig Svoboda | Grethe Wenzel (86 Eighty-Six, Lt. Colonel & Nordlicht Squadron Commander in Giad) | ORE_Grethe_Wenzel.jpg | FM, Brilliant Strategist\|Politically Connected\|Trickster |
| ORE | Alexander Rodimtsev | Ernst Zimmerman (86 Eighty-Six, Supreme Commander & President of the Federal Republic of Giad) | ORE_Ernst_Zimmerman.jpg | G, War Hero\|Infantry Leader |
| ORE | Musa Cälil | Anju Emma (86 Eighty-Six, "Snow Witch" Mobile Rocket-Artillery Guerrilla Marksman) | ORE_Anju_Emma.jpg | G, Trickster\|Guerrilla Fighter |
| URL | Hadji-Umar Mamsurov | Saichi Sugimoto (Golden Kamuy, "Immortal Sugimoto" Winter Mountain War Hero) | URL_Saichi_Sugimoto.jpg | G, War Hero\|Mountaineer |
| URL | Ivan Banov | Otonoshin Koito (Golden Kamuy, Reckless 7th Division Winter Vanguard Officer) | URL_Otonoshin_Koito.jpg | G, Reckless\|Winter Specialist |
| URL | Mikhail Maltsev | Toshizou Hijikata (Golden Kamuy, Veteran Shinsengumi Vice-Commander & Guerrilla Tactician) | URL_Toshizou_Hijikata.jpg | G, Trickster\|Improvisation Expert |
| URL | Vasily Zaytsev | Vasily (Golden Kamuy, Legendary Russian Frontier Master Sniper) | URL_Vasily.jpg | G, War Hero\|Trickster\|Improvisation Expert |
| ZLT | Mikhail Kalashnikov | AKS-74U (Girls' Frontline, Mikhail Kalashnikov's Iconic Compact Assault Carbine) | ZLT_AKS_74U.jpg | FM, Politically Connected\|Media Personality\|Organization First\|Engineer |
| ZLT | Pavel Shiryaev | Saiga-12 (Girls' Frontline, Kalashnikov Izhmash Tactical Combat Shotgun) | ZLT_Saiga_12.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader |
| ZLT | Lev Gitman | PP-19 (Girls' Frontline, Viktor Kalashnikov's Helical-Magazine Bizon SMG) | ZLT_PP_19.jpg | G, Reckless\|Trickster |
| ZLT | Vasily Boyarshinov | KSVK (Girls' Frontline, Degtyaryov 12.7mm Mountain Anti-Materiel Sniper Rifle) | ZLT_KSVK.jpg | G, Cautious\|Mountaineer\|Hill Fighter\|Adaptable |
| MGN | Stepan Bunkov | Bondrewd (Made in Abyss, "Sovereign of Dawn" — Subterranean Fortress Chief Researcher) | MGN_Bondrewd.jpg | FM, Cautious\|Engineer |
| MGN | Andrey Golovko | Ozen (Made in Abyss, "Ozen the Immovable" — Veteran Seeker Camp Garrison Commander) | MGN_Ozen.jpg | G, Head of Government\|Old Guard\|Organization First\|Panzer Leader\|Combined Arms Expert |
| MGN | Nikolay Vasilyev | Reg (Made in Abyss, Cybernetic Relic Combat Construct of the Abyss) | MGN_Reg.jpg | G, Trickster\|Guerrilla Fighter |
| OMS | Dmitry Karbyshev | Eren Kruger (Attack on Titan, "The Owl" — Martyred Underground Founder Who Passed the Torch) | OMS_Eren_Kruger.jpg | FM, Organization First\|War Hero\|Engineer |
| OMS | Dmitry Yazov | Eren Yeager (Attack on Titan, Supreme Architect of The Rumbling / The Great Trial) | OMS_Eren_Yeager.jpg | G, Politically Connected\|Winter Specialist\|Trickster |
| OMS | Aleksandr Sakharovsky | Zeke Yeager (Attack on Titan, War Chief & Master Shadow Strategist) | OMS_Zeke_Yeager.jpg | G, Cautious\|Urban Assault Specialist |
| OMS | Boris Steklyar | Kenny Ackerman (Attack on Titan, Captain of the Anti-Personnel Urban Control Squad) | OMS_Kenny_Ackerman.jpg | G, Career Officer\|Urban Assault Specialist\|Trickster |
| OMS | Evgeny Savintsev | Reiner Braun (Attack on Titan, Armored Titan Vice-Chief & Vanguard Commando) | OMS_Reiner_Braun.jpg | G, Brilliant Strategist\|Commando |
| OMS | Yuriy Drozdov | Annie Leonhart (Attack on Titan, Infiltration & Close-Combat Special Operations Commando) | OMS_Annie_Leonhart.jpg | G, Inflexible Strategist\|Commando\|Organizer |
| OMS | Alexander Lazarenko | Floch Forster (Attack on Titan, Fanatical Black-Coated Yeagerist Commander) | OMS_Floch_Forster.jpg | G, Infantry Officer\|Trickster |
| OMS | Dmitry Tokarev | Porco Galliard (Attack on Titan, Reckless Jaw Titan Shock Vanguard) | OMS_Porco_Galliard.jpg | G, Reckless |
| OMS | Grigory Boyarinov | Bertholdt Hoover (Attack on Titan, Colossal Titan Strategic Shock Stormer) | OMS_Bertholdt_Hoover.jpg | G, Reckless\|Infantry Leader |
| OMS | Konstantin Pastanogov | Pieck Finger (Attack on Titan, Cart Titan Panzer Unit Terrain Gunner) | OMS_Pieck_Finger.jpg | G, Harsh Leader\|Hill Fighter |
| OMS | Nikolay Dushin | Sasha Blouse (Attack on Titan, Patient Veteran Marksman & Recon Scout) | OMS_Sasha_Blouse.jpg | G, Cautious |
| SVR | Konstantin Rokossovsky | Guren Ichinose (Owari no Seraph, Lt. Colonel & Moon Demon Company Field Commander) | SVR_Guren_Ichinose.jpg | FM, Cautious\|Armor Officer\|Organizer\|Brilliant Strategist\|Charismatic |
| SVR | Aleksey Zhadov | Shinya Hiragi (Owari no Seraph, Major General & Long-Range Recon Marksman) | SVR_Shinya_Hiragi.jpg | G, Cavalry Officer\|Cavalry Leader |
| SVR | Alexey Proshlyakov | Mito Jujo (Owari no Seraph, Colonel & Frontline Assault Tactician) | SVR_Mito_Jujo.jpg | G, Cautious\|Engineer |
| SVR | Hamazasp Babadzhanian | Norito Goshi (Owari no Seraph, Colonel & Combined-Arms Illusion Specialist) | SVR_Norito_Goshi.jpg | G, Armor Officer\|Panzer Leader\|Combined Arms Expert |
| SVR | Ivan Bagramyan | Sayuri Hanayori (Owari no Seraph, Second Lieutenant & Staff Operations Officer) | SVR_Sayuri_Hanayori.jpg | G, War Hero\|Career Officer\|Skilled Staffer |
| SVR | Kuzma Galitsky | Shigure Yukimi (Owari no Seraph, Second Lieutenant & Recon Infantry Specialist) | SVR_Shigure_Yukimi.jpg | G, Infantry Officer\|Infantry Leader |
| SVR | Pavel Batov | Kureto Hiragi (Owari no Seraph, Lt. General & Supreme Commander of the Imperial Army) | SVR_Kureto_Hiragi.jpg | G, Cautious\|Infantry Officer\|Brilliant Strategist |
| SVR | Yakov Kreizer | Shinoa Hiragi (Owari no Seraph, Moon Demon Squad Commander) | SVR_Shinoa_Hiragi.jpg | G, Cautious\|Infantry Officer\|Inflexible Strategist |
| SVR | Alexander Yegorovsky | Yuichiro Hyakuya (Owari no Seraph, Moon Demon Vanguard Officer) | SVR_Yuichiro_Hyakuya.jpg | G, Armor Officer |
| SVR | Alexei Radzievsky | Shiho Kimizuki (Owari no Seraph, Tactical Vanguard & Squad Organizer) | SVR_Shiho_Kimizuki.jpg | G, Armor Officer\|Organizer |
| SVR | Dmitry Lelyushenko | Yoichi Saotome (Owari no Seraph, Long-Range Support Marksman) | SVR_Yoichi_Saotome.jpg | G, Media Personality\|Armor Officer |
| SVR | Pavel Rotmistrov | Mitsuba Sangu (Owari no Seraph, Veteran Heavy-Halberd Vanguard Officer) | SVR_Mitsuba_Sangu.jpg | G, Armor Officer\|Panzer Leader |
| SVR | Vasily Kazakov | Makoto Narumi (Owari no Seraph, Sergeant & Squad Commander) | SVR_Makoto_Narumi.jpg | G, Bearer of Artillery |
| TYM | Filipp Golikov | Kishibe (Chainsaw Man, Veteran Captain of Public Safety Special Division) | TYM_Kishibe.jpg | FM, Logistics Wizard\|Organizer\|Inflexible Strategist\|Career Officer |
| TYM | Ivan Konev | Makima (Chainsaw Man, Control Devil & Chief Security Minister of Special Division 4) | TYM_Makima.jpg | FM, Security Minister\|Brilliant Strategist\|Aggressive Assaulter\|Career Officer\|Panzer Leader |
| TYM | Artyom Sergeyev | Aki Hayakawa (Chainsaw Man, Senior Public Safety Devil Hunter & Staff Officer) | TYM_Aki_Hayakawa.jpg | G, Infantry Leader\|Career Officer\|Skilled Staffer\|Mountaineer |
| TYM | Ivan Fedyuninsky | Denji (Chainsaw Man, Special Division 4 Urban Shock Vanguard) | TYM_Denji.jpg | G, Infantry Leader\|Career Officer\|War Hero\|Urban Assault Specialist |
| TYM | Oleg Losik | Himeno (Chainsaw Man, Veteran Public Safety Partner & Squad Organizer) | TYM_Himeno.jpg | G, Organizer\|Armor Officer\|Panzer Leader |
| TYM | Vasily Kuznetsov | Power (Chainsaw Man, Blood Fiend Vanguard of Special Division 4) | TYM_Power.jpg | G, Media Personality\|Infantry Leader\|Career Officer |
| TYM | Alexander Logunov | Reze (Chainsaw Man, Soviet Bomb-Devil Sleeper Operative) | TYM_Reze.jpg | G, Infantry Officer\|Winter Specialist |
| TYM | Pyotr Lushev | Hirofumi Yoshida (Chainsaw Man, Elite Private & Public Safety Operative) | TYM_Hirofumi_Yoshida.jpg | G, Old Guard\|Career Officer\|Skilled Staffer |
| TYM | Sergey Shtemenko | Quanxi (Chainsaw Man, "The First Devil Hunter" — Veteran Crossbow Commander) | TYM_Quanxi.jpg | G, Career Officer\|Bearer of Artillery |
| YGR | Jaba Ioseliani | Claire Stanfield (Baccano!, "Vino" — Unstoppable Underworld Syndicate Enforcer) | YGR_Claire_Stanfield.jpg | FM, Reckless\|Organizer\|Fast Planner |
| YGR | Anatoly Cherkasov | Firo Prochainezo (Baccano!, Camorrista Executive of the Martillo Family) | YGR_Firo_Prochainezo.jpg | G, Inflexible Strategist\|Engineer\|Scavenger |
| YGR | Vasily Babushkin | Ladd Russo (Baccano!, Ruthless Russo Mafia Hitman) | YGR_Ladd_Russo.jpg | G, Harsh Leader\|Reckless\|Trickster |
| UTL | Nureddin Namangani | Ilterish (The Heroic Legend of Arslan, Supreme Warlord General of the Kingdom of Turan) | UTL_Ilterish.jpg | FM, Offensive Doctrine\|Harsh Leader\|Infantry Leader |
| UTL | Abduraşitov Münevver Kara | Jimsa (The Heroic Legend of Arslan, Agile General of the Kingdom of Turan) | UTL_Jimsa.jpg | G, Reckless\|Trickster |
| UTL | Sher Muhammad Korşirmat | Guiscard (The Heroic Legend of Arslan, Royal Regent & Supreme Expedition Organizer) | UTL_Guiscard.jpg | G, Politically Connected\|Organizer |
| TMP | Safa Gaziz | Altera (Fate/Grand Order, Attila the Hun — Scourge of the Eurasian Steppe) | TMP_Altera.jpg | FM, Harsh Leader\|Politically Connected\|Charismatic\|Infantry Leader |
| TMP | Viktor Bulavsky | Mandricardo (Fate/Grand Order, Cavalry King of Tartary) | TMP_Mandricardo.jpg | G, Cavalry Officer |
| TAJ | Nusratullo Abdulkhakov | Kouen Ren (Magi: The Labyrinth of Magic, Supreme Commander of the Western Frontier) | TAJ_Kouen_Ren.jpg | G, Career Officer\|Organizer |
| NOV | Alexander Novikov | Satoru Gojo (Jujutsu Kaisen, Strongest Special Grade Sorcerer & Supreme Commander) | NOV_Satoru_Gojo.jpg | FM, War Hero\|Brilliant Strategist\|Organization First\|Skilled Staffer |
| NOV | Mikhail Evseev | Kento Nanami (Jujutsu Kaisen, Professional Grade 1 Sorcerer & Tactical Officer) | NOV_Kento_Nanami.jpg | G, Career Officer\|Infantry Leader\|Ambusher |
| NOV | Nestor Kozin | Yuta Okkotsu (Jujutsu Kaisen, Special Grade Vanguard Prodigy) | NOV_Yuta_Okkotsu.jpg | G, War Hero\|Infantry Leader\|Infantry Expert |
| NOV | Dmitry Glinka | Suguru Geto (Jujutsu Kaisen, Special Grade Curse Manipulator & Syndicate Strategist) | NOV_Suguru_Geto.jpg | G, Politically Connected\|Engineer\|Scavenger |
| NOV | Georgy Langemak | Kokichi Muta (Jujutsu Kaisen, Ultimate Mechamaru Remote Artillery & Siege Engineer) | NOV_Kokichi_Muta.jpg | G, Politically Connected\|Engineer\|Fortress Buster |
| NOV | Ivan Tarasov | Aoi Todo (Jujutsu Kaisen, Charismatic Kyoto Vanguard Brawler) | NOV_Aoi_Todo.jpg | G, Media Personality\|Urban Assault Specialist |
| NOV | Matvei Batrakov | Maki Zenin (Jujutsu Kaisen, Heavenly Restricted Weapons Master) | NOV_Maki_Zenin.jpg | G, Infantry Officer\|Hill Fighter\|Mountaineer\|Adaptable |
| NOV | Mikhail Baganov | Megumi Fushiguro (Jujutsu Kaisen, Cautious Ten Shadows Tactician) | NOV_Megumi_Fushiguro.jpg | G, Cautious\|Infantry Officer\|Winter Specialist |
| NOV | Nikolay Skomorokhov | Choso (Jujutsu Kaisen, Eldest Death Painting Blood-Artillery Specialist) | NOV_Choso.jpg | G, Politically Connected\|Infantry Leader\|Ambusher |
| NOV | Valery Polunovsky | Yuji Itadori (Jujutsu Kaisen, Fearless Close-Combat Shock Trooper) | NOV_Yuji_Itadori.jpg | G, War Hero\|Engineer\|Reckless |
| NOV | Vasily Margelov | Toji Fushiguro (Jujutsu Kaisen, Legendary Sorcerer Killer Commando) | NOV_Toji_Fushiguro.jpg | G, War Hero\|Trickster\|Commando |
| TOM | Matvey Shaposhnikov | Tsukasa Shishio (Dr. STONE, Strongest Primate Supreme Military Guardian) | TOM_Tsukasa_Shishio.jpg | FM, War Hero\|Inflexible Strategist\|Armor Officer\|Unyielding Defender\|Panzer Leader |
| TOM | Alexey Nestrenko | Senku Ishigami (Dr. STONE, Chief Scientist & Artillery/Industrial Organizer of the Kingdom of Science) | TOM_Senku_Ishigami.jpg | G, Career Officer\|Bearer of Artillery\|Organizer |
| TOM | Mikhail Prudnikov | Gen Asagiri (Dr. STONE, Master Mentalist & Psychological Trickster) | TOM_Gen_Asagiri.jpg | G, Career Officer\|Trickster\|Ranger\|Improvisation Expert |
| TOM | Nikolai Batyuk | Ryusui Nanami (Dr. STONE, Bold Fleet & Airship Captain of the Five Wise Generals) | TOM_Ryusui_Nanami.jpg | G, War Hero\|Urban Assault Specialist\|Winter Specialist |
| TOM | Pavel Kuleshov | Xeno Houston Wingfield (Dr. STONE, Former NASA Rocket Scientist & Heavy Ordnance Architect) | TOM_Xeno_Houston_Wingfield.jpg | G, Organizer\|Bearer of Artillery |
| TOM | Viktor Kharchenko | Chrome (Dr. STONE, Self-Taught Field Explorer & Chief Resource Engineer) | TOM_Chrome.jpg | G, War Hero\|Engineer |
| TOM | Nikolai Masalov | Kohaku (Dr. STONE, Fearless Agile Vanguard Warrior of Ishigami Village) | TOM_Kohaku.jpg | G, Reckless\|Infantry Officer\|Trickster |
| TOM | Pyotr Gavrilov | Stanley Snyder (Dr. STONE, Elite Mechanized & Special Forces Commander) | TOM_Stanley_Snyder.jpg | G, Armor Officer\|Engineer\|Fortress Buster |
| TOM | Pyotr Kruglov | Ukyo Saionji (Dr. STONE, Cautious Sonar Specialist & Precision Archer) | TOM_Ukyo_Saionji.jpg | G, Cautious\|Bearer of Artillery\|Infantry Leader |
| KEM | Rurik II | Ivan the Terrible (Fate/Grand Order, Thunderous Crowned Tsar of Lostbelt Russia) | KEM_Ivan_the_Terrible.jpg | FM, War Hero\|Brilliant Strategist\|Charismatic\|Trickster |
| KEM | Boris Krylov | Sigurd (Fate/Grand Order, Norse King of Warriors & Dragon-Slayer) | KEM_Sigurd.jpg | G, Armor Officer\|Panzer Leader |
| KEM | Ivan Yakovlev | Brynhildr (Fate/Grand Order, Norse Valkyrie Shieldmaiden of the Frozen North) | KEM_Brynhildr.jpg | G, Bearer of Artillery\|Winter Specialist\|Hill Fighter\|Adaptable |
| KEM | Nikolay Nikitin | Beowulf (Fate/Grand Order, Fearless Northern King of the Geats) | KEM_Beowulf.jpg | G, Reckless\|Commando\|Trickster\|Winter Specialist\|Improvisation Expert |
| KEM | Yuriy Krylov | Kadoc Zemlupus (Fate/Grand Order, Crypter Prince-Regent of Lostbelt Russia) | KEM_Kadoc_Zemlupus.jpg | G, Politically Connected\|Career Officer\|Winter Specialist\|Engineer |
| KEM | Alexander Kazartsev | Scathach-Skadi (Fate/Grand Order, Norse Winter Queen of the Lostbelt) | KEM_Scathach_Skadi.jpg | G, Old Guard\|Cavalry Officer\|Cavalry Leader |
| KEM | Alexander Shevtsov | Ortlinde (Fate/Grand Order, Norse Valkyrie Winged Shieldmaiden) | KEM_Ortlinde.jpg | G, Old Guard\|Cautious\|Skilled Staffer |
| KEM | Yakov Bronin-Liechtenstein | Eric Bloodaxe (Fate/Grand Order, Viking Warrior-King of Norway) | KEM_Eric_Bloodaxe.jpg | G, Harsh Leader\|Infantry Officer\|Organizer |
| SBA | Stepan Valenteev | Kamina (Tengen Toppa Gurren Lagann, Founder & Revolutionary Leader of Team Dai-Gurren) | SBA_Kamina.jpg | FM, Security Minister\|Fast Planner\|War Hero\|Offensive Doctrine\|Organizer |
| SBA | Alexey Kublitsky | Yoko Littner (Tengen Toppa Gurren Lagann, Littner Resistance Marksman & Guerrilla Commander) | SBA_Yoko_Littner.jpg | G, Cautious\|Trickster\|Guerrilla Fighter |
| SBA | Androniy Mishurenko | Viral (Tengen Toppa Gurren Lagann, Fierce Frontline Beastman Commander of Team Dai-Gurren) | SBA_Viral.jpg | G, Infantry Officer\|Organizer\|Harsh Leader |
| SBA | Filipp Klimenko | Kittan Bachika (Tengen Toppa Gurren Lagann, Reckless Black Siblings Shock-Assault Leader) | SBA_Kittan_Bachika.jpg | G, Reckless\|Trickster\|Cavalry Officer\|Cavalry Leader |
| SBA | Ivan Stepanov | Rossiu Adai (Tengen Toppa Gurren Lagann, Strict Supreme Administrative & Military Commander) | SBA_Rossiu_Adai.jpg | G, Inflexible Strategist\|Infantry Officer\|Infantry Leader |
| SBA | Mikhail Kilchichakov | Simon (Tengen Toppa Gurren Lagann, Unyielding Drill Commander of Team Dai-Gurren) | SBA_Simon.jpg | G, Organizer\|Winter Specialist\|Commando |
| SBA | Nikolay Chapayev | Leeron Littner (Tengen Toppa Gurren Lagann, Chief Mechanic, Scavenger & Field Engineer) | SBA_Leeron_Littner.jpg | G, Career Officer\|Ranger\|Engineer\|Scavenger |
| KRS | Nikolai Andreev | Isao Shinomiya (Kaiju No. 8, Director General of the Japan Defense Force) | KRS_Isao_Shinomiya.jpg | FM, Cautious\|Infantry Leader\|Winter Specialist |
| KRS | Aleksandra Samusenko | Mina Ashiro (Kaiju No. 8, Iconic 3rd Division Captain & Heavy-Cannon Commander) | KRS_Mina_Ashiro.jpg | G, Media Personality\|Panzer Leader\|Winter Specialist |
| KRS | Nikolai Lyashchenko | Soshiro Hoshina (Kaiju No. 8, Dual-Blade 3rd Division Vice-Captain Commando) | KRS_Soshiro_Hoshina.jpg | G, Commando\|Ranger |
| KRS | Alexey Pesterev | Gen Narumi (Kaiju No. 8, 1st Division Captain & Tactical Prodigy) | KRS_Gen_Narumi.jpg | G, Brilliant Strategist\|Engineer |
| KAL | Ivan Nemkov | Kafka Hibino (Kaiju No. 8, Veteran Defense Force Officer & Workers' Vanguard) | KAL_Kafka_Hibino.jpg | G, Cautious\|Infantry Leader |
| IRK | Ivan Maslennikov | Yukinori Shinohara (Tokyo Ghoul, Unyielding Armored CCG Special Class Investigator) | IRK_Yukinori_Shinohara.jpg | FM, Inflexible Strategist\|Defensive Doctrine\|Infantry Officer |
| IRK | Rodion Malinovsky | Kishou Arima (Tokyo Ghoul, Undefeated CCG Supreme Tactical Commander) | IRK_Kishou_Arima.jpg | FM, Brilliant Strategist\|Offensive Doctrine\|Organizer |
| IRK | Alexander Tevchenkov | Iwao Kuroiwa (Tokyo Ghoul, Heavy-Armored CCG Special Class Investigator) | IRK_Iwao_Kuroiwa.jpg | G, Panzer Leader\|Armor Officer\|Inflexible Strategist |
| IRK | Arkady Apollonov | Itsuki Marude (Tokyo Ghoul, CCG Countermeasures Operations Division Chief) | IRK_Itsuki_Marude.jpg | G, Bearer of Artillery\|Engineer\|Cautious |
| IRK | Genrikh Lyushkov | Kureo Mado (Tokyo Ghoul, Ruthless Veteran CCG First Class Investigator) | IRK_Kureo_Mado.jpg | G, Politically Connected\|Harsh Leader |
| IRK | Izrail Levin | Koutarou Amon (Tokyo Ghoul, Disciplined Frontline CCG First Class Investigator) | IRK_Koutarou_Amon.jpg | G, Infantry Leader\|Career Officer\|Infantry Officer |
| IRK | Alexander Scherbakov | Juuzou Suzuya (Tokyo Ghoul, Unpredictable CCG Special Class Prodigy) | IRK_Juuzou_Suzuya.jpg | G, Trickster\|Career Officer |
| IRK | Andrey Belov | Haise Sasaki (Tokyo Ghoul:re, Quinx Squad Urban Countermeasures Commander) | IRK_Haise_Sasaki.jpg | G, Infantry Leader\|Urban Assault Specialist |
| IRK | Gurgen Aseryants | Kuki Urie (Tokyo Ghoul:re, Quinx Squad Field Commander & Associate Special Class) | IRK_Kuki_Urie.jpg | G, Infantry Leader\|Winter Specialist |
| IRK | Pavel Poluboyarov | Akira Mado (Tokyo Ghoul, Top-Ranked CCG Staff Officer & Associate Special Class) | IRK_Akira_Mado.jpg | G, Infantry Leader\|Career Officer\|Skilled Staffer\|Winter Specialist |
| IRK | Vasily Petrov | Koori Ui (Tokyo Ghoul:re, Arima Squad Vice-Commander & Special Class Investigator) | IRK_Koori_Ui.jpg | G, Career Officer\|Winter Specialist |
| PRC | Aleksandr Vasilevsky | Char Aznable (Mobile Suit Gundam, The Red Comet — Supreme Revolutionary Marshal) | PRC_Char_Aznable.jpg | FM, War Hero\|Brilliant Strategist\|Charismatic\|Organizer |
| PRC | Batyn Dorzh | Bright Noa (Mobile Suit Gundam, Veteran Londo Bell Fleet & Mobile Force Commander) | PRC_Bright_Noa.jpg | G, Cavalry Officer\|Cavalry Leader |
| PRC | Issa Pliev | Amuro Ray (Mobile Suit Gundam: Char's Counterattack, Legendary Londo Bell Ace Commander) | PRC_Amuro_Ray.jpg | G, Cavalry Officer\|Career Officer\|Cavalry Leader |
| PRC | Jamiyangiin Lkhagvasuren | Ramba Ral (Mobile Suit Gundam, The Blue Giant — Veteran Mobile Guerilla & Cavalry Captain) | PRC_Ramba_Ral.jpg | G, Security Minister\|Career Officer\|Cavalry Leader |
| PRC | Pavel Batitsky | Norris Packard (Mobile Suit Gundam: The 08th MS Team, Elite Combined-Arms Ace Colonel) | PRC_Norris_Packard.jpg | G, Career Officer\|Cavalry Leader\|Combined Arms Expert |
| PRC | Alexander Oskin | Shiro Amada (Mobile Suit Gundam: The 08th MS Team, Frontline Armored Platoon Commander) | PRC_Shiro_Amada.jpg | G, Armor Officer |
| PRC | Butochiyn Tsog | Anavel Gato (Mobile Suit Gundam 0083, Nightmare of Solomon — Devoted Fleet Organizer) | PRC_Anavel_Gato.jpg | G, Career Officer\|Organizer |
| PRC | Grigory Shtern | Dozle Zabi (Mobile Suit Gundam, Old-Guard Space Attack Force Vice Admiral) | PRC_Dozle_Zabi.jpg | G, Old Guard\|Infantry Leader |
| PRC | Leonid Brezhnev | Haman Karn (Mobile Suit Zeta Gundam, Politically Connected Regent & Armored Commander of Axis) | PRC_Haman_Karn.jpg | G, Politically Connected\|Panzer Leader |
| PRC | Lodongiin Dandar | Cima Garahau (Mobile Suit Gundam 0083, Cunning Marine Amphibious Assault Commander) | PRC_Cima_Garahau.jpg | G, Infantry Officer\|Trickster |
| KMC | Nikolay Smirnov | Captain Nemo (Fate/Grand Order, Cautious Submarine Commander of the Nautilus) | KMC_Captain_Nemo.jpg | G, Cautious\|Commando |
| KMC | Viktor Medvedev | Susumu Kodai (Space Battleship Yamato 2199, Daring Tactical Combat & Fleet Raider Officer) | KMC_Susumu_Kodai.jpg | G, Reckless\|Invader |
| YAK | Fyodor Okhlopov | Gepard Landau (Honkai: Star Rail, Unyielding Winter Captain of Belobog's Silvermane Guards) | YAK_Gepard_Landau.jpg | G, Winter Specialist\|Mountaineer\|Adaptable |
| YAK | Ivan Fyodorov | Bronya Rand (Honkai: Star Rail, Supreme Guardian & Silvermane Commander of Frozen Belobog) | YAK_Bronya_Rand.jpg | G, Cautious\|Infantry Leader |
| SAB | Georgy Zhukov | Il Capitano (Genshin Impact, First of the Fatui Harbingers — Supreme Commander of Snezhnaya) | SAB_Il_Capitano.jpg | FM, Offensive Doctrine\|Armor Officer\|Media Personality\|War Hero |
| SAB | Mikhail Tukhachevsky | Il Dottore (Genshin Impact, Second of the Fatui Harbingers — Ruthless Chief Experimental Strategist) | SAB_Il_Dottore.jpg | FM, Offensive Doctrine\|Career Officer\|Panzer Leader\|Reckless\|Aggressive Assaulter |
| SAB | Aleksandr Vasilevsky | Pierro (Genshin Impact, The Jester — Director & Founding Marshal of the Snezhnayan Fatui) | SAB_Pierro.jpg | FM, War Hero\|Brilliant Strategist\|Charismatic\|Organizer |
| SAB | Alexander Novikov | Yang Wen-li (Legend of the Galactic Heroes: Die Neue These, Miracle Yang — Fleet Admiral of the Iserlohn Republic) | SAB_Yang_Wen_li.jpg | FM, War Hero\|Brilliant Strategist\|Organization First\|Skilled Staffer |
| SAB | Ivan Chernyakhovsky | Tartaglia (Genshin Impact, Eleventh of the Fatui Harbingers — Vanguard Shock-Assault Commander) | SAB_Tartaglia.jpg | FM, Charismatic\|Trickster\|Armor Officer\|Panzer Leader\|Panzer Expert |
| SAB | Ivan Konev | Arlecchino (Genshin Impact, Fourth of the Fatui Harbingers — Father of the House of the Hearth) | SAB_Arlecchino.jpg | FM, Security Minister\|Brilliant Strategist\|Aggressive Assaulter\|Career Officer\|Panzer Leader |
| SAB | Konstantin Rokossovsky | Misato Katsuragi (Neon Genesis Evangelion, Tactical Operations Commander of NERV & Captain of WILLE) | SAB_Misato_Katsuragi.jpg | FM, Cautious\|Armor Officer\|Organizer\|Brilliant Strategist\|Charismatic |
| SAB | Sergey Bunyachenko | Scaramouche (Genshin Impact, Sixth of the Fatui Harbingers —The Balladeer) | SAB_Scaramouche.jpg | FM, Offensive Doctrine\|Brilliant Strategist\|Aggressive Assaulter |
| SAB | Alexander Yegorov | Pulcinella (Genshin Impact, Fifth of the Fatui Harbingers — The Rooster, Mayor & State Mobilization Marshal) | SAB_Pulcinella.jpg | FM, Old Guard\|Charismatic\|Career Officer\|Winter Specialist |
| SAB | Andrey Vlasov | Sidney Sithole (Legend of the Galactic Heroes: Die Neue These, Chief of the Joint Operational Headquarters) | SAB_Sidney_Sithole.jpg | FM, Offensive Doctrine\|Inflexible Strategist\|Politically Connected |
| SAB | Ilya Baldinov | Columbina (Genshin Impact, Third of the Fatui Harbingers — Damselette of Snezhnaya) | SAB_Columbina.jpg | FM, Career Officer\|War Hero\|Infantry Leader\|Charismatic |
| SAB | Ivan Maslennikov | Kozo Fuyutsuki (Neon Genesis Evangelion, Deputy Supreme Commander of NERV) | SAB_Kozo_Fuyutsuki.jpg | FM, Inflexible Strategist\|Defensive Doctrine\|Infantry Officer |
| SAB | Matvey Shaposhnikov | Alexandre Bewcock (Legend of the Galactic Heroes: Die Neue These, Commander-in-Chief of the Free Planets Space Fleet) | SAB_Alexandre_Bewcock.jpg | FM, War Hero\|Inflexible Strategist\|Armor Officer\|Unyielding Defender\|Panzer Leader |
| SAB | Rodion Malinovsky | Walter von Schenkopp (Legend of the Galactic Heroes: Die Neue These, Commander of the Rosen Ritter Assault Regiment) | SAB_Walter_von_Schenkopp.jpg | FM, Brilliant Strategist\|Offensive Doctrine\|Organizer |
| SAB | Valentin Varennikov | La Signora (Genshin Impact, Eighth of the Fatui Harbingers — Crimson Witch of Embers) | SAB_La_Signora.jpg | FM, Charismatic\|Offensive Doctrine |
| SAB | Mikhail Kalashnikov | Pantalone (Genshin Impact, Ninth of the Fatui Harbingers — Regrator of Snezhnayan War Logistics) | SAB_Pantalone.jpg | FM, Politically Connected\|Media Personality\|Organization First\|Engineer |
| SAB | Nikolai Andreev | Ritsuko Akagi (Neon Genesis Evangelion, Chief Scientist & MAGI Strategic Systems Director of NERV) | SAB_Ritsuko_Akagi.jpg | FM, Cautious\|Infantry Leader\|Winter Specialist |
| SAB | Alexander Altunin | Alex Cazerne (Legend of the Galactic Heroes: Die Neue These, Rear-Echelon Master of Logistics at Iserlohn Fortress) | SAB_Alex_Cazerne.jpg | G, Inflexible Strategist\|Career Officer\|Winter Specialist |
| SAB | Dmitry Yazov | Gendo Ikari (Neon Genesis Evangelion, Supreme Commander of Special Agency NERV) | SAB_Gendo_Ikari.jpg | G, Politically Connected\|Winter Specialist\|Trickster |
| SAB | Hadji-Umar Mamsurov | Julian Mintz (Legend of the Galactic Heroes: Die Neue These, Successor Commander of the Iserlohn Revolutionary Fleet) | SAB_Julian_Mintz.jpg | G, War Hero\|Mountaineer |
| SAB | Sergey Akhromeyev | Dusty Attemborough (Legend of the Galactic Heroes: Die Neue These, Revolutionary Squadron Tactical Vice Admiral) | SAB_Dusty_Attemborough.jpg | G, Infantry Officer\|Cautious\|Career Officer\|Infantry Leader\|Ambusher |
| SAB | Aleksandr Sakharovsky | Ryoji Kaji (Neon Genesis Evangelion, Special Inspectorate Counter-Intelligence Operative) | SAB_Ryoji_Kaji.jpg | G, Cautious\|Urban Assault Specialist |
| SAB | Aleksandra Samusenko | Asuka Langley Soryu (Neon Genesis Evangelion, Evangelion Unit-02 Vanguard Ace Captain) | SAB_Asuka_Langley_Soryu.jpg | G, Media Personality\|Panzer Leader\|Winter Specialist |
| SAB | Aleksey Zhadov | Olivier Poplan (Legend of the Galactic Heroes: Die Neue These, First Air Group Spartanian Fighter Ace Commander) | SAB_Olivier_Poplan.jpg | G, Cavalry Officer\|Cavalry Leader |
| SAB | Alexander Tevchenkov | Edwin Fischer (Legend of the Galactic Heroes: Die Neue These, Master Fleet Navigation & Maneuver Vice Admiral) | SAB_Edwin_Fischer.jpg | G, Panzer Leader\|Armor Officer\|Inflexible Strategist |
| SAB | Alexey Nestrenko | Frederica Greenhill (Legend of the Galactic Heroes: Die Neue These, Chief Adjutant & Political Leader of Iserlohn) | SAB_Frederica_Greenhill.jpg | G, Career Officer\|Bearer of Artillery\|Organizer |
| SAB | Alexey Proshlyakov | Sandrone (Genshin Impact, Seventh of the Fatui Harbingers — Marionette & Automaton Ordnance Engineer) | SAB_Sandrone.jpg | G, Cautious\|Engineer |
| SAB | Arkady Apollonov | Murrue Ramius (Mobile Suit Gundam SEED, Commanding Captain of Assault Carrier Archangel) | SAB_Murrue_Ramius.jpg | G, Bearer of Artillery\|Engineer\|Cautious |
| SAB | Artyom Sergeyev | Fyodor Patrichev (Legend of the Galactic Heroes: Die Neue These, Stalwart Rear-Guard Colonel of Command Staff) | SAB_Fyodor_Patrichev.jpg | G, Infantry Leader\|Career Officer\|Skilled Staffer\|Mountaineer |
| SAB | Boris Krylov | Athrun Zala (Mobile Suit Gundam SEED, Elite ZAFT FAITH Special Forces Ace Commander) | SAB_Athrun_Zala.jpg | G, Armor Officer\|Panzer Leader |
| SAB | Boris Steklyar | Rau Le Creuset (Mobile Suit Gundam SEED, Masked ZAFT Squadron Commander of the Final Trial) | SAB_Rau_Le_Creuset.jpg | G, Career Officer\|Urban Assault Specialist\|Trickster |
| SAB | Evgeny Savintsev | Mu La Flaga (Mobile Suit Gundam SEED, The Hawk of Endymion — Veteran Mobile Armor Ace Officer) | SAB_Mu_La_Flaga.jpg | G, Brilliant Strategist\|Commando |
| SAB | Genrikh Lyushkov | Patrick Zala (Mobile Suit Gundam SEED, Chairman of the PLANT Supreme Council & Supreme Commander of ZAFT) | SAB_Patrick_Zala.jpg | G, Politically Connected\|Harsh Leader |
| SAB | Iona Yakir | Andrew Waltfeld (Mobile Suit Gundam SEED, The Desert Tiger — ZAFT North African Ground Campaign Commander) | SAB_Andrew_Waltfeld.jpg | G, Brilliant Strategist\|Cavalry Leader\|Combined Arms Expert\|Armor Officer |
| SAB | Ivan Bagramyan | Kira Yamato (Mobile Suit Gundam SEED, Strike Freedom Vanguard Commander) | SAB_Kira_Yamato.jpg | G, War Hero\|Career Officer\|Skilled Staffer |
| SAB | Ivan Banov | Yzak Joule (Mobile Suit Gundam SEED, ZAFT White-Coat Joule Team Duel Assault Commander) | SAB_Yzak_Joule.jpg | G, Reckless\|Winter Specialist |
| SAB | Ivan Fedyuninsky | Shinji Ikari (Neon Genesis Evangelion, Evangelion Unit-01 Frontline Pilot) | SAB_Shinji_Ikari.jpg | G, Infantry Leader\|Career Officer\|War Hero\|Urban Assault Specialist |
| SAB | Ivan Korolkov | Mari Makinami (Rebuild of Evangelion, WILLE Special Operations Evangelion Unit-08 Ace) | SAB_Mari_Makinami.jpg | G, War Hero\|Media Personality\|Commando |
| SAB | Ivan Yakovlev | Dearka Elsman (Mobile Suit Gundam SEED, Heavy Artillery Buster Gundam Fire-Support Officer) | SAB_Dearka_Elsman.jpg | G, Bearer of Artillery\|Winter Specialist\|Hill Fighter\|Adaptable |
| SAB | Ivan Yakubovsky | Rei Ayanami (Neon Genesis Evangelion, Evangelion Unit-00 First Child) | SAB_Rei_Ayanami.jpg | G, War Hero\|Panzer Leader\|Career Officer\|Panzer Expert\|Armor Officer |
| SAB | Izrail Levin | Natarle Badgiruel (Mobile Suit Gundam SEED, Disciplined Commanding Captain of Assault Ship Dominion) | SAB_Natarle_Badgiruel.jpg | G, Infantry Leader\|Career Officer\|Infantry Officer |
| SAB | Kuzma Galitsky | Kaworu Nagisa (Neon Genesis Evangelion, Tabris — SEELE Envoy & Evangelion Mark.06 Commander) | SAB_Kaworu_Nagisa.jpg | G, Infantry Officer\|Infantry Leader |
| SAB | Ludvig Svoboda | Takumi Rindo (World Trigger, Tamakoma Branch Chief & Border Tactical Field Director) | SAB_Takumi_Rindo.jpg | G, Brilliant Strategist\|Politically Connected\|Trickster |
| SAB | Mikhail Evseev | Souya Kazama (World Trigger, A-Rank #3 Kazama Squad Stealth & Urban Commando Captain) | SAB_Souya_Kazama.jpg | G, Career Officer\|Infantry Leader\|Ambusher |
| SAB | Mikhail Markheev | Reiji Kizaki (World Trigger, Tamakoma First Heavy All-Rounder & Arms Specialist Captain) | SAB_Reiji_Kizaki.jpg | G, Career Officer\|Armor Officer\|Engineer\|Panzer Leader |
| SAB | Mikhail Prudnikov | Yuichi Jin (World Trigger, S-Rank Foresight Strategist of Tamakoma Branch) | SAB_Yuichi_Jin.jpg | G, Career Officer\|Trickster\|Ranger\|Improvisation Expert |
| SAB | Nestor Kozin | Kei Tachikawa (World Trigger, A-Rank #1 Tachikawa Squad Supreme Assault Captain) | SAB_Kei_Tachikawa.jpg | G, War Hero\|Infantry Leader\|Infantry Expert |
| SAB | Nikolai Averin | Masataka Ninomiya (World Trigger, Border #1 Shooter & Ninomiya Squad Tactical Commander) | SAB_Masataka_Ninomiya.jpg | G, Panzer Leader\|Bearer of Artillery\|Trickster |
| SAB | Nikolai Batyuk | Kirie Konami (World Trigger, Veteran Tamakoma First Dual-Blade Shock Attacker) | SAB_Kirie_Konami.jpg | G, War Hero\|Urban Assault Specialist\|Winter Specialist |
| SAB | Nikolay Gabov | Chika Amatori (World Trigger, Tamakoma-2 Heavy Strategic Artillery & Cannon Specialist) | SAB_Chika_Amatori.jpg | G, Engineer\|Fortress Buster\|Trickster |
| SAB | Nikolay Nikitin | Shuji Miwa (World Trigger, A-Rank #7 Miwa Squad Anti-Neighbor Strike Captain) | SAB_Shuji_Miwa.jpg | G, Reckless\|Commando\|Trickster\|Winter Specialist\|Improvisation Expert |
| SAB | Nikolay Ogarkov | Masamune Kido (World Trigger, Hardline Commander-in-Chief of Border Defense Agency HQ) | SAB_Masamune_Kido.jpg | G, Reckless\|Harsh Leader\|Brilliant Strategist |
| SAB | Nikolay Oplesnin | Kyosuke Karasuma (Assassination Classroom, Ministry of Defense Elite Special Operations Instructor) | SAB_Kyosuke_Karasuma.jpg | G, Skilled Staffer\|Urban Assault Specialist |
| SAB | Oleg Losik | Edelgard von Hresvelg (Fire Emblem: Three Houses, Adrestian Emperor & Black Eagle Strike Force Commander) | SAB_Edelgard_von_Hresvelg.jpg | G, Organizer\|Armor Officer\|Panzer Leader |
| SAB | Pavel Batov | Haruaki Azuma (World Trigger, First-Generation Border Sniper Mentor & Azuma Squad Captain) | SAB_Haruaki_Azuma.jpg | G, Cautious\|Infantry Officer\|Brilliant Strategist |
| SAB | Pavel Kuleshov | Kohei Izumi (World Trigger, Tachikawa Squad Composite-Bullet Firepower Tactician) | SAB_Kohei_Izumi.jpg | G, Organizer\|Bearer of Artillery |
| SAB | Pavel Shiryaev | Takuma Yuba (World Trigger, Yuba Squad Close-Range Gunfighter Captain) | SAB_Takuma_Yuba.jpg | G, Career Officer\|Infantry Officer\|Infantry Leader |
| SAB | Pyotr Lashchenko | Dimitri Alexandre Blaiddyd (Fire Emblem: Three Houses, High King of Faerghus & Blue Lions Vanguard Leader) | SAB_Dimitri_Alexandre_Blaiddyd.jpg | G, Panzer Leader\|Cautious\|Armor Officer |
| SAB | Sergey Sokolov | Jun Arashiyama (World Trigger, A-Rank #5 Arashiyama Squad Public Face & All-Rounder Captain) | SAB_Jun_Arashiyama.jpg | G, Media Personality\|Infantry Leader\|Career Officer |
| SAB | Vasily Chuikov | Masafumi Shinoda (World Trigger, Border HQ Defense Director & General Staff Chief) | SAB_Masafumi_Shinoda.jpg | G, Panzer Leader\|Career Officer\|Brilliant Strategist\|Trickster\|Improvisation Expert\|Ranger |
| SAB | Vasily Kuznetsov | Tatsuhito Ikoma (World Trigger, Ikoma Squad Whirlwind Iai-Strike Captain) | SAB_Tatsuhito_Ikoma.jpg | G, Media Personality\|Infantry Leader\|Career Officer |
| SAB | Viktor Kharchenko | Catherine Rubens (Legend of the Galactic Heroes: Die Neue These, Iserlohn Fortress Defense Command Officer) | SAB_Catherine_Rubens.jpg | G, War Hero\|Engineer |
| SAB | Viktor Kulikov | Osamu Mikumo (World Trigger, Tamakoma-2 Wire-Zone Tactical Squad Captain) | SAB_Osamu_Mikumo.jpg | G, Infantry Leader\|Cautious |
| SAB | Yakov Kreizer | Byleth Eisner (Fire Emblem: Three Houses, Ashen Demon — Mercenary Tactician & Officers Academy Commander) | SAB_Byleth_Eisner.jpg | G, Cautious\|Infantry Officer\|Inflexible Strategist |
| SAB | Yakov Pokus | Shamir Nevrand (Fire Emblem: Three Houses, Knights of Seiros Veteran Marksman & Recon Specialist) | SAB_Shamir_Nevrand.jpg | G, Career Officer\|Winter Specialist |
| SAB | Yuriy Drozdov | Hyuse (World Trigger, Aftokrator Veteran Officer & Tamakoma-2 Vanguard Tactician) | SAB_Hyuse.jpg | G, Inflexible Strategist\|Commando\|Organizer |
| SAB | Yuriy Krylov | Hubert von Vestra (Fire Emblem: Three Houses, Minister of the Imperial Household & Shadow Intelligence Chief) | SAB_Hubert_von_Vestra.jpg | G, Politically Connected\|Career Officer\|Winter Specialist\|Engineer |
| SAB | Alexander Kazartsev | Sylvain Jose Gautier (Fire Emblem: Three Houses, Northern Frontier Margrave & Lance Cavalry Officer) | SAB_Sylvain_Jose_Gautier.jpg | G, Old Guard\|Cavalry Officer\|Cavalry Leader |
| SAB | Alexander Lazarenko | Yuma Kuga (World Trigger, Battle-Hardened Black Trigger Vanguard Ace of Tamakoma-2) | SAB_Yuma_Kuga.jpg | G, Infantry Officer\|Trickster |
| SAB | Alexander Prokhanov | Masato Kageura (World Trigger, Kageura Squad Close-Quarters Mantis Attacker Captain) | SAB_Masato_Kageura.jpg | G, Politically Connected\|Harsh Leader\|Urban Assault Specialist |
| SAB | Alexander Rodimtsev | Felix Hugo Fraldarius (Fire Emblem: Three Houses, Duke Fraldarius & Relentless Swordmaster Vanguard) | SAB_Felix_Hugo_Fraldarius.jpg | G, War Hero\|Infantry Leader |
| SAB | Alexander Scherbakov | Amami Nodoka (Blue Archive, Red Winter Spec Ops No. 227 Polar Observation & Recon Spotter) | SAB_Amami_Nodoka.jpg | G, Trickster\|Career Officer |
| SAB | Alexander Shevtsov | Sashiro Tomoe (Blue Archive, Red Winter Secretariat Chief Propaganda & Staff Officer) | SAB_Sashiro_Tomoe.jpg | G, Old Guard\|Cautious\|Skilled Staffer |
| SAB | Alexander Yegorovsky | Ferdinand von Aegir (Fire Emblem: Three Houses, Prime Minister Duke Aegir & Heavy Lance Cavalry Noble) | SAB_Ferdinand_von_Aegir.jpg | G, Armor Officer |
| SAB | Alexei Radzievsky | Himeki Meru (Blue Archive, Red Winter Knowledge Liberation Front Reconnaissance Illustrator) | SAB_Himeki_Meru.jpg | G, Armor Officer\|Organizer |
| SAB | Alexey Pesterev | Mayoi Shigure (Blue Archive, Red Winter Spec Ops No. 227 Winter Field Quartermaster) | SAB_Mayoi_Shigure.jpg | G, Brilliant Strategist\|Engineer |
| SAB | Andrey Belov | Akiizumi Momiji (Blue Archive, Red Winter Knowledge Liberation Front Heavy Rocket Launcher Specialist) | SAB_Akiizumi_Momiji.jpg | G, Infantry Leader\|Urban Assault Specialist |
| SAB | Badma Zhabon | Ikekura Marina (Blue Archive, Red Winter Security Committee Chairwoman & Reckless Shock Commander) | SAB_Ikekura_Marina.jpg | G, Career Officer\|Cautious\|Winter Specialist |
| SAB | Boris Slutsky | Claude von Riegan (Fire Emblem: Three Houses, Master Tactician of the Leicester Alliance) | SAB_Claude_von_Riegan.jpg | G, Inflexible Strategist\|Reckless\|Trickster |
| SAB | Dmitry Glinka | Yasumori Minori (Blue Archive, Red Winter Labor Party Strike Brigade Commander) | SAB_Yasumori_Minori.jpg | G, Politically Connected\|Engineer\|Scavenger |
| SAB | Dmitry Lelyushenko | Renkawa Cherino (Blue Archive, Mustachioed Student Council Chairman of Red Winter Federal Academy) | SAB_Renkawa_Cherino.jpg | G, Media Personality\|Armor Officer |
| SAB | Dmitry Tokarev | Jeritza von Hrym (Fire Emblem: Three Houses, The Death Knight — Imperial Heavy Shock Cavalry General) | SAB_Jeritza_von_Hrym.jpg | G, Reckless |
| SAB | Dmitry Ustinov | Seteth (Fire Emblem: Three Houses, Chief Advisor of Garreg Mach & Wyvern Rider Commander) | SAB_Seteth.jpg | G, Politically Connected\|Skilled Staffer\|Expert Delegator\|Logistics Wizard\|Organizer |
| SAB | Evgeny Gurevich | Shunsui Kyoraku (Bleach: Thousand-Year Blood War, Captain-Commander of the Gotei 13) | SAB_Shunsui_Kyoraku.jpg | G, Reckless\|Politically Connected\|Organizer |
| SAB | Georgy Langemak | Mayuri Kurotsuchi (Bleach: Thousand-Year Blood War, 12th Division Captain & Head of Research Institute) | SAB_Mayuri_Kurotsuchi.jpg | G, Politically Connected\|Engineer\|Fortress Buster |
| SAB | Grigory Boyarinov | Kenpachi Zaraki (Bleach: Thousand-Year Blood War, 11th Division Captain — Unstoppable Vanguard Berserker) | SAB_Kenpachi_Zaraki.jpg | G, Reckless\|Infantry Leader |
| SAB | Grigory Shtern | Genryusai Yamamoto (Bleach: Thousand-Year Blood War, Old-Guard Founding Captain-Commander of the Gotei 13) | SAB_Genryusai_Yamamoto.jpg | G, Old Guard\|Infantry Leader |
| SAB | Gurgen Aseryants | Toshiro Hitsugaya (Bleach: Thousand-Year Blood War, 10th Division Ice-Dragon Prodigy Captain) | SAB_Toshiro_Hitsugaya.jpg | G, Infantry Leader\|Winter Specialist |
| SAB | Gurzhap Ochirov | Giyu Tomioka (Demon Slayer: Kimetsu no Yaiba, Stoic Water Hashira Defensive Master) | SAB_Giyu_Tomioka.jpg | G, War Hero\|Winter Specialist |
| SAB | Ivan Tarasov | Tengen Uzui (Demon Slayer: Kimetsu no Yaiba, Sound Hashira & Shinobi Demolition Commando) | SAB_Tengen_Uzui.jpg | G, Media Personality\|Urban Assault Specialist |
| SAB | Konstantin Pastanogov | Sanemi Shinazugawa (Demon Slayer: Kimetsu no Yaiba, Relentless Wind Hashira Shock Assaulter) | SAB_Sanemi_Shinazugawa.jpg | G, Harsh Leader\|Hill Fighter |
| SAB | Lazar Semyonov | Kyojuro Rengoku (Demon Slayer: Kimetsu no Yaiba, Blazing Flame Hashira Frontline Vanguard) | SAB_Kyojuro_Rengoku.jpg | G, War Hero\|Infantry Leader |
| SAB | Lev Gitman | Shinji Hirako (Bleach: Thousand-Year Blood War, 5th Division Captain & Visored Leader) | SAB_Shinji_Hirako.jpg | G, Reckless\|Trickster |
| SAB | Matvei Batrakov | Gyomei Himejima (Demon Slayer: Kimetsu no Yaiba, Stalwart Stone Hashira & Senior Corps Pillar) | SAB_Gyomei_Himejima.jpg | G, Infantry Officer\|Hill Fighter\|Mountaineer\|Adaptable |
| SAB | Mikhail Baganov | Muichiro Tokito (Demon Slayer: Kimetsu no Yaiba, Mist Hashira Tactical Ambusher) | SAB_Muichiro_Tokito.jpg | G, Cautious\|Infantry Officer\|Winter Specialist |
| SAB | Mikhail Maltsev | Shinobu Kocho (Demon Slayer: Kimetsu no Yaiba, Insect Hashira & Butterfly Mansion Medical Strategist) | SAB_Shinobu_Kocho.jpg | G, Trickster\|Improvisation Expert |
| SAB | Musa Cälil | Obanai Iguro (Demon Slayer: Kimetsu no Yaiba, Serpent Hashira Precision Strike Commander) | SAB_Obanai_Iguro.jpg | G, Trickster\|Guerrilla Fighter |
| SAB | Namsaray Badmazhabe | Outis (Limbus Company, Veteran Odyssey War Officer & Executive Tactical Adjutant) | SAB_Outis.jpg | G, Career Officer\|Commando |
| SAB | Nikolai Masalov | Heathcliff (Limbus Company, Relentless Frontline Shock Brawler of LCB) | SAB_Heathcliff.jpg | G, Reckless\|Infantry Officer\|Trickster |
| SAB | Nikolay Dushin | Meursault (Limbus Company, Unyielding Armored Enforcer & Former N Corp Officer) | SAB_Meursault.jpg | G, Cautious |
| SAB | Nikolay Skomorokhov | Byakuya Kuchiki (Bleach: Thousand-Year Blood War, 6th Division Noble Captain) | SAB_Byakuya_Kuchiki.jpg | G, Politically Connected\|Infantry Leader\|Ambusher |
| SAB | Nikolay Vatutin | Ryoshu (Limbus Company, Ruthless Syndicate Blade Specialist of LCB) | SAB_Ryoshu.jpg | G, Reckless\|Trickster |
| SAB | Pavel Poluboyarov | Vergilius (Limbus Company, The Red Gaze — Color Fixer Field Guide & Disciplinarian) | SAB_Vergilius.jpg | G, Infantry Leader\|Career Officer\|Skilled Staffer\|Winter Specialist |
| SAB | Pavel Rotmistrov | Sajin Komamura (Bleach: Thousand-Year Blood War, 7th Division Armored Giant Captain) | SAB_Sajin_Komamura.jpg | G, Armor Officer\|Panzer Leader |
| SAB | Pyotr Gavrilov | Firefly (Honkai: Star Rail, Stellaron Hunter SAM — Molten-Armor Shock Trooper) | SAB_Firefly.jpg | G, Armor Officer\|Engineer\|Fortress Buster |
| SAB | Pyotr Kruglov | Gregor (Limbus Company, Old G Corp Smoke War Veteran Officer) | SAB_Gregor.jpg | G, Cautious\|Bearer of Artillery\|Infantry Leader |
| SAB | Temirey Kazakov | Yi Sang (Limbus Company, Former League of Nine Tactician & First Sinner of LCB) | SAB_Yi_Sang.jpg | G, Cautious\|Organizer |
| SAB | Valery Polunovsky | Boothill (Honkai: Star Rail, Galaxy Ranger Cyborg Gunslinger & Frontier Raider) | SAB_Boothill.jpg | G, War Hero\|Engineer\|Reckless |
| SAB | Vasily Boyarshinov | Tanjiro Kamado (Demon Slayer: Kimetsu no Yaiba, Sun-Breathing Vanguard Corps Swordsman) | SAB_Tanjiro_Kamado.jpg | G, Cautious\|Mountaineer\|Hill Fighter\|Adaptable |
| SAB | Vasily Kazakov | Ishmael (Limbus Company, Disciplined Maritime Veteran & Shield-Bearer of LCB) | SAB_Ishmael.jpg | G, Bearer of Artillery |
| SAB | Vasily Margelov | Acheron (Honkai: Star Rail, Emanator of Nihility & Lone Galaxy Ranger) | SAB_Acheron.jpg | G, War Hero\|Trickster\|Commando |
| SAB | Vasily Petrov | Kanao Tsuyuri (Demon Slayer: Kimetsu no Yaiba, Tsuguko Flower-Breathing Combat Officer) | SAB_Kanao_Tsuyuri.jpg | G, Career Officer\|Winter Specialist |
| SAB | Vasily Zaytsev | Silver Wolf (Honkai: Star Rail, Stellaron Hunter Master Cyber-Warfare Strategist) | SAB_Silver_Wolf.jpg | G, War Hero\|Trickster\|Improvisation Expert |
| SAB | Viktor Lobanov | Jushiro Ukitake (Bleach: Thousand-Year Blood War, Senior 13th Division Captain) | SAB_Jushiro_Ukitake.jpg | G, Engineer\|Cautious |
| SAB | Viktor Medvedev | Blade (Honkai: Star Rail, Immortal Stellaron Hunter Swordsman) | SAB_Blade.jpg | G, Reckless\|Invader |
| SAB | Vladilen Furman | Mitsuri Kanroji (Demon Slayer: Kimetsu no Yaiba, Agile Love Hashira Whip-Blade Specialist) | SAB_Mitsuri_Kanroji.jpg | G, Reckless\|Media Personality\|Winter Specialist\|Hill Fighter\|Adaptable |
| SAB | Yakov Bronin-Liechtenstein | Retsu Unohana (Bleach: Thousand-Year Blood War, First Kenpachi & 4th Division Captain) | SAB_Retsu_Unohana.jpg | G, Harsh Leader\|Infantry Officer\|Organizer |
| SAB | Alexander Baluashvili | Kagaya Ubuyashiki (Demon Slayer: Kimetsu no Yaiba, 97th Supreme Master & Organizer of the Demon Slayer Corps) | SAB_Kagaya_Ubuyashiki.jpg | G, Politically Connected |
| SAB | Avgustin Vernikovsky | Aventurine (Honkai: Star Rail, Senior Manager of the IPC Strategic Investment Department) | SAB_Aventurine.jpg | G, Politically Connected |
| SAB | Dmitry Panin | Topaz (Honkai: Star Rail, Senior Manager & Special Debts Picket Team Leader of the IPC) | SAB_Topaz.jpg | G, Politically Connected |
| SAB | Felix Serebrov | Veritas Ratio (Honkai: Star Rail, Intelligentsia Guild Strategist & Tactical Advisor) | SAB_Veritas_Ratio.jpg | G, Politically Connected |
| SAB | Fritz Schmenkel | Welt Yang (Honkai: Star Rail, Former Anti-Entropy Sovereign & Senior Astral Express Strategist) | SAB_Welt_Yang.jpg | G, Politically Connected\|Winter Specialist |
| SAB | Mikhail Titov | Sunday (Honkai: Star Rail, Oak Family Head & Penacony Grand Harmonious Choir Conductor) | SAB_Sunday.jpg | G, Politically Connected\|Urban Assault Specialist |
| SAB | Vladimir Bushin | Hong Lu (Limbus Company, Poised Aristocratic Scion & Polearm Fighter of LCB) | SAB_Hong_Lu.jpg | G, Politically Connected\|Urban Assault Specialist |
| BRA | Restored Roster Slot 1 | Koichiro Marito (Aldnoah.Zero, Veteran United Forces of Earth Captain) | BRA_Koichiro_Marito.jpg | FM, War Hero\|Infantry Leader\|Career Officer |
| BRA | Restored Roster Slot 2 | Darzana Magbaredge (Aldnoah.Zero, Commanding Colonel of UFE Assault Carrier Deucalion) | BRA_Darzana_Magbaredge.jpg | FM, Organizer\|Skilled Staffer\|Naval Liaison |
| BRA | Restored Roster Slot 3 | Holland Novak (Eureka Seven, Commander of Gekkostate & Former SOF Ace) | BRA_Holland_Novak.jpg | FM, Charismatic\|Aggressive Assaulter\|Air Assault |
| BRA | Restored Roster Slot 4 | Dewey Novak (Eureka Seven, Lieutenant Colonel & Supreme Military Council Strategist) | BRA_Dewey_Novak.jpg | FM, Brilliant Strategist\|Politically Connected\|Harsh Leader |
| BRA | Restored Roster Slot 5 | Inaho Kaizuka (Aldnoah.Zero, Sleipnir Tactical Prodigy of UFE) | BRA_Inaho_Kaizuka.jpg | G, Brilliant Strategist\|Improvisation Expert\|Combined Arms Expert |
| BRA | Restored Roster Slot 6 | Yuki Kaizuka (Aldnoah.Zero, UFE Warrant Officer & Drill Instructor) | BRA_Yuki_Kaizuka.jpg | G, Career Officer\|Skilled Staffer |
| BRA | Restored Roster Slot 7 | Inko Amifumi (Aldnoah.Zero, UFE Mustang Squad Leader) | BRA_Inko_Amifumi.jpg | G, Armor Officer\|Career Officer |
| BRA | Restored Roster Slot 8 | Rayet Areash (Aldnoah.Zero, UFE Frontline Combat Pilot) | BRA_Rayet_Areash.jpg | G, Commando\|Ambusher |
| BRA | Restored Roster Slot 9 | Calm Craftman (Aldnoah.Zero, UFE Mecha Maintenance & Support Specialist) | BRA_Calm_Craftman.jpg | G, Engineer\|Logistics Wizard |
| BRA | Restored Roster Slot 10 | Kisaki Matsuribi (Aldnoah.Zero, UFE Veteran Frontline Lieutenant) | BRA_Kisaki_Matsuribi.jpg | G, Infantry Officer\|Defensive Doctrine |
| BRA | Restored Roster Slot 11 | Slaine Troyard (Aldnoah.Zero, Tharsis Orbital Strike Commander) | BRA_Slaine_Troyard.jpg | G, Reckless\|Aggressive Assaulter\|Panzer Leader |
| BRA | Restored Roster Slot 12 | Cruhteo (Aldnoah.Zero, Veteran Orbital Landing Castle Commander) | BRA_Cruhteo.jpg | G, Old Guard\|Cavalry Leader\|Inflexible Strategist |
| BRA | Restored Roster Slot 13 | Harklight (Aldnoah.Zero, Loyal Adjutant & Strike Squadron Leader) | BRA_Harklight.jpg | G, Career Officer\|Cavalry Officer |
| BRA | Restored Roster Slot 14 | Saazbaum (Aldnoah.Zero, Veteran Dioscuria Heavy Assault Commander) | BRA_Saazbaum.jpg | G, Thorough Planner\|Armor Officer\|Politically Connected |
| BRA | Restored Roster Slot 15 | Talho Yuki (Eureka Seven, Chief Helmswoman & Tactical Captain of the Gekko) | BRA_Talho_Yuki.jpg | G, Organizer\|Air Assault\|Adaptable |
| BRA | Restored Roster Slot 16 | Dominic Sorel (Eureka Seven, Second Lieutenant & Special Intelligence Aide) | BRA_Dominic_Sorel.jpg | G, Career Officer\|Skilled Staffer\|Cautious |
| BRA | Restored Roster Slot 17 | Renton Thurston (Eureka Seven, Nirvash Vanguard Pilot) | BRA_Renton_Thurston.jpg | G, Adaptable\|Improvisation Expert |
| BRA | Restored Roster Slot 18 | Charles Beams (Eureka Seven, Former SOF Mercenary Assault Captain) | BRA_Charles_Beams.jpg | G, Special Forces Leader\|Commando\|Jungle Rat |
| BRA | Restored Roster Slot 19 | Ray Beams (Eureka Seven, Swanring Tactical Strike Partner) | BRA_Ray_Beams.jpg | G, Commando\|Skirmisher |
| BRA | Restored Roster Slot 20 | Hiroshi Morenos (Michiko & Hatchin, Diamandra Brazilian Frontier Outlaw) | BRA_Hiroshi_Morenos.jpg | G, Jungle Rat\|Trickster |
| BRA | Restored Roster Slot 21 | Boise (Azur Lane, South Atlantic Brooklyn-Class Light Cruiser Sister) | BRA_Boise.jpg | G, Naval Liaison\|Amphibious\|Cautious |
| BRA | Restored Roster Slot 22 | Phoenix (Azur Lane, South Atlantic Brooklyn-Class Light Cruiser Sister) | BRA_Phoenix.jpg | G, Naval Liaison\|Invader\|Aggressive Assaulter |
| BRA | Restored Roster Slot 23 | Nicholas (Azur Lane, Fletcher-Class Destroyer Sister of Brazil Para-Class) | BRA_Nicholas.jpg | G, Naval Liaison\|Amphibious |
| BRA | Restored Roster Slot 24 | Bache (Azur Lane, Fletcher-Class Destroyer Transferred to Marinha do Brasil) | BRA_Bache.jpg | G, Naval Liaison\|Reckless |
| BRA | Restored Roster Slot 25 | Kimberly (Azur Lane, Fletcher-Class Destroyer Sister of South Atlantic Escorts) | BRA_Kimberly.jpg | G, Naval Liaison\|Adaptable |
| BOV | Restored Roster Slot 1 | Cornelia li Britannia (Code Geass, Supreme Field Commander & Frontline Armored General) | BOV_Cornelia_li_Britannia.jpg | FM, Aggressive Assaulter\|Panzer Leader\|Charismatic |
| BOV | Restored Roster Slot 2 | Schneizel el Britannia (Code Geass, Grand Strategist & Prime Minister) | BOV_Schneizel_el_Britannia.jpg | FM, Brilliant Strategist\|Politically Connected\|Thorough Planner |
| BOV | Restored Roster Slot 3 | Suzaku Kururugi (Code Geass, Knight of Zero — Lancelot Vanguard Ace) | BOV_Suzaku_Kururugi.jpg | G, War Hero\|Combined Arms Expert\|Panzer Expert |
| BOV | Restored Roster Slot 4 | Li Xingke (Code Geass, Supreme Commander of the Black Knights) | BOV_Li_Xingke.jpg | G, Brilliant Strategist\|War Hero\|Offensive Doctrine |
| BOV | Restored Roster Slot 5 | Jeremiah Gottwald (Code Geass, Loyal Vanguard Storm Commander) | BOV_Jeremiah_Gottwald.jpg | G, Unyielding Defender\|Aggressive Assaulter\|Armor Officer |
| BOV | Restored Roster Slot 6 | Gilbert Guilford (Code Geass, Spearhead of the Empire — Glaston Knights Commander) | BOV_Gilbert_Guilford.jpg | G, Career Officer\|Cavalry Leader\|Armor Officer |
| BOV | Restored Roster Slot 7 | Gino Weinberg (Code Geass, Knight of Three Heavy Assault Ace) | BOV_Gino_Weinberg.jpg | G, Cavalry Leader\|Air Assault\|Reckless |
| BOV | Restored Roster Slot 8 | Anya Alstreim (Code Geass, Knight of Six Heavy Fortress-Siege Pilot) | BOV_Anya_Alstreim.jpg | G, Bearer of Artillery\|Panzer Leader |
| BOV | Restored Roster Slot 9 | Nagisa Chiba (Code Geass, Sole Surviving Officer of the Four Holy Swords) | BOV_Nagisa_Chiba.jpg | G, Partisan Commander\|Infantry Leader\|Career Officer |
| BOV | Restored Roster Slot 10 | Shogo Asahina (Code Geass, Four Holy Swords First Squad Captain) | BOV_Shogo_Asahina.jpg | G, Partisan Commander\|Skirmisher |
| BOV | Restored Roster Slot 11 | Villetta Nu (Code Geass, Office of Secret Intelligence Combat Officer) | BOV_Villetta_Nu.jpg | G, Security Minister\|Career Officer\|Trickster |
| BOV | Restored Roster Slot 12 | Diethard Reid (Code Geass, Chief of Intelligence & Media Operations) | BOV_Diethard_Reid.jpg | G, Media Personality\|Skilled Staffer\|Politically Connected |
| BOV | Restored Roster Slot 13 | Cecile Croomy (Code Geass, Special Technical Corps Engineer & Pilot) | BOV_Cecile_Croomy.jpg | G, Engineer Officer\|Logistics Wizard\|Skilled Staffer |
| BOL | Restored Roster Slot 1 | Ling Yao (Fullmetal Alchemist: Brotherhood, Twelfth Prince & Martial Commander of Xing) | BOL_Ling_Yao.jpg | FM, Charismatic\|Adaptable\|Mountaineer |
| BOL | Restored Roster Slot 2 | Scar (Fullmetal Alchemist: Brotherhood, Relentless Ishvalan Highland Warrior) | BOL_Scar.jpg | G, Mountaineer\|Guerrilla Veteran\|Unyielding Defender |
| BOL | Restored Roster Slot 3 | Izumi Curtis (Fullmetal Alchemist: Brotherhood, Briggs Mountain Survival Master) | BOL_Izumi_Curtis.jpg | G, Mountaineer\|Hill Fighter\|Winter Specialist |
| BOL | Restored Roster Slot 4 | Lan Fan (Fullmetal Alchemist: Brotherhood, Royal Xingese Shadow Bodyguard) | BOL_Lan_Fan.jpg | G, Commando\|Ambusher\|Camouflage Expert |
| BOL | Restored Roster Slot 5 | Master Fu (Fullmetal Alchemist: Brotherhood, Veteran Xingese Royal Guard Captain) | BOL_Master_Fu.jpg | G, Old Guard\|Commando\|Mountaineer |
| `AZH` | Azad Hind Officer Slot 1 | Durga | Fate/Grand Order, Supreme Ten-Armed Warrior Goddess of Victory | `AZH/AZH_Durga.jpg` |
| `AZH` | Azad Hind Officer Slot 2 | Shiva | Record of Ragnarok, Peak of Svarga — Supreme Indian War God | `AZH/AZH_Shiva.jpg` |
| `AZH` | Azad Hind Officer Slot 3 | Kali | Fate/Grand Order, Fierce Aspect of Battlefield Annihilation | `AZH/AZH_Kali.jpg` |
| `AZH` | Azad Hind Officer Slot 4 | Parvati | Fate/Grand Order, Trident-Bearing Divine Protector | `AZH/AZH_Parvati.jpg` |
| `AZH` | Azad Hind Officer Slot 5 | Sita | Fate/Grand Order, Royal Archer Princess of Kosala | `AZH/AZH_Sita.jpg` |
| `AZH` | Azad Hind Officer Slot 6 | Buddha | Record of Ragnarok, Eight-Consciousness Foresight Vanguard | `AZH/AZH_Buddha.jpg` |
| `AZH` | Azad Hind Officer Slot 7 | Rudra | Record of Ragnarok, Storm God & Sworn Brother of Svarga | `AZH/AZH_Rudra.jpg` |
| `AZH` | Azad Hind Officer Slot 8 | Scandinavia Peperoncino | Fate/Grand Order, Crypter Commander of the Indian Lostbelt | `AZH/AZH_Scandinavia_Peperoncino.jpg` |
| `AZH` | Azad Hind Officer Slot 9 | Rani VIII | Fate/EXTRA, Atlas Institute Tactical Alchemist | `AZH/AZH_Rani_VIII.jpg` |
| `AZW` | Azawad Officer Slot 1 | Aladdin | Magi: The Labyrinth of Magic, Magi of Wisdom & Desert Expedition Leader | `AZW/AZW_Aladdin.jpg` |
| `AZW` | Azawad Officer Slot 2 | Judar | Magi: The Labyrinth of Magic, Black Ruhk Oracle & Storm Striker | `AZW/AZW_Judar.jpg` |
| `AZW` | Azawad Officer Slot 3 | Hakuei Ren | Magi: The Labyrinth of Magic, Western Frontier Steppe & Desert General | `AZW/AZW_Hakuei_Ren.jpg` |
| `AZW` | Azawad Officer Slot 4 | Kougyoku Ren | Magi: The Labyrinth of Magic, Eighth Princess Metal-Vessel General | `AZW/AZW_Kougyoku_Ren.jpg` |
| `AZW` | Azawad Officer Slot 5 | Kouha Ren | Magi: The Labyrinth of Magic, Western Campaign Shock Army Commander | `AZW/AZW_Kouha_Ren.jpg` |
| `BLR` | Belarus Officer Slot 1 | PPSh-41 | Girls' Frontline, Iconic Eastern Front Submachine Gun Commander | `BLR/BLR_PPSh_41.jpg` |
| `BLR` | Belarus Officer Slot 2 | PPS-43 | Girls' Frontline, Compact Partisan Assault Submachine Gun | `BLR/BLR_PPS_43.jpg` |
| `BLR` | Belarus Officer Slot 3 | PTRD | Girls' Frontline, Heavy Anti-Tank Partisan Rifle Specialist | `BLR/BLR_PTRD.jpg` |
| `BLR` | Belarus Officer Slot 4 | SKS | Girls' Frontline, Simonov Self-Loading Forest Carbine | `BLR/BLR_SKS.jpg` |
| `BHU` | Bhutan Officer Slot 1 | Yona | Yona of the Dawn, Crimson Dragon Sovereign of the Mountain Realm | `BHU/BHU_Yona.jpg` |
| `BHU` | Bhutan Officer Slot 2 | Son Hak | Yona of the Dawn, Thunder Beast — Supreme Highland General | `BHU/BHU_Son_Hak.jpg` |
| `BHU` | Bhutan Officer Slot 3 | Shin-Ah | Yona of the Dawn, Seiryuu Sentinel of the Mountain Passes | `BHU/BHU_Shin_Ah.jpg` |
| `BOR` | Afrikaner Volkstaat Officer Slot 1 | Colt Grice | Attack on Titan, Disciplined Warrior Artillery & Trench Officer | `BOR/BOR_Colt_Grice.jpg` |
| `BFR` | Biafra Officer Slot 1 | Silva Zoldyck | Hunter x Hunter, Patriarch & Master Strike Commander | `BFR/BFR_Silva_Zoldyck.jpg` |
| `BKR` | Bashkortostan Officer Slot 1 | Tatsuma Ushiyama | Golden Kamuy, Undefeated Frontier Close-Combat Powerhouse | `BKR/BKR_Tatsuma_Ushiyama.jpg` |
| `ISS` | Schlesischer Industriebund Officer Slot 1 | Karl Robert Steinmetz | Legend of the Galactic Heroes, Fleet Admiral & Garrison Chief of Staff | `ISS/ISS_Karl_Robert_Steinmetz.jpg` |
| `OMO` | Divine Mandate of Siberia Officer Slot 1 | Shiro Fujimoto | Blue Exorcist, Paladin Father & Shepherd of the Faithful | `OMO/OMO_Shiro_Fujimoto.jpg` |
| `OMO` | Divine Mandate of Siberia Officer Slot 2 | Rin Okumura | Blue Exorcist, Blue-Flame Vanguard Protector | `OMO/OMO_Rin_Okumura.jpg` |
| `OMO` | Divine Mandate of Siberia Officer Slot 3 | Yukio Okumura | Blue Exorcist, Youngest Meister Tactician & Dragoon Marksman | `OMO/OMO_Yukio_Okumura.jpg` |
| `OMO` | Divine Mandate of Siberia Officer Slot 4 | Shura Kirigakure | Blue Exorcist, Upper First Class Inspector & Blade Specialist | `OMO/OMO_Shura_Kirigakure.jpg` |
| `MCW` | Moskowien Officer Slot 1 | Reinhard von Lohengramm | Legend of the Galactic Heroes: Die Neue These, Supreme Imperial Commander | `MCW/MCW_Reinhard_von_Lohengramm.jpg` |
| `MCW` | Moskowien Officer Slot 2 | Siegfried Kircheis | Legend of the Galactic Heroes: Die Neue These, High Admiral & Deputy Supreme Commander | `MCW/MCW_Siegfried_Kircheis.jpg` |
| `MCW` | Moskowien Officer Slot 3 | Gregor von Muckenberger | Legend of the Galactic Heroes, Fleet Admiral of the Imperial Space Fleet | `MCW/MCW_Gregor_von_Muckenberger.jpg` |
| `MCW` | Moskowien Officer Slot 4 | Ernest Eisenach | Legend of the Galactic Heroes: Die Neue These, The Silent Admiral | `MCW/MCW_Ernest_Eisenach.jpg` |
| `MCW` | Moskowien Officer Slot 5 | Anton Ferner | Legend of the Galactic Heroes, Chief of Reconnaissance & Staff Operations | `MCW/MCW_Anton_Ferner.jpg` |
| `MCW` | Moskowien Officer Slot 6 | Klaus von Lichtenlade | Legend of the Galactic Heroes: Die Neue These, Imperial Minister of State | `MCW/MCW_Klaus_von_Lichtenlade.jpg` |
| `MCW` | Moskowien Officer Slot 7 | Otho von Braunschweig | Legend of the Galactic Heroes, High Aristocratic Commander of the Lippstadt League | `MCW/MCW_Otho_von_Braunschweig.jpg` |
| `MCW` | Moskowien Officer Slot 8 | Wilhelm von Littenheim | Legend of the Galactic Heroes, Marquis & Aristocratic Garrison Commander | `MCW/MCW_Wilhelm_von_Littenheim.jpg` |
| `MCW` | Moskowien Officer Slot 9 | Hans Eduard Bergengrun | Legend of the Galactic Heroes: Die Neue These, Veteran Imperial General | `MCW/MCW_Hans_Eduard_Bergengrun.jpg` |
| `MCW` | Moskowien Officer Slot 10 | Bruno von Silverberch | Legend of the Galactic Heroes, Imperial Secretary of Strategic Engineering | `MCW/MCW_Bruno_von_Silverberch.jpg` |
| `MCW` | Moskowien Officer Slot 11 | Alfred Grillparzer | Legend of the Galactic Heroes, Explorer-Admiral of the Imperial Fleet | `MCW/MCW_Alfred_Grillparzer.jpg` |
| `MCW` | Moskowien Officer Slot 12 | Ansbach | Legend of the Galactic Heroes: Die Neue These, Senior Retainer Commodore | `MCW/MCW_Ansbach.jpg` |
| `ROM` | Romania Officer Slot 1 | Vlad III | Fate/Apocrypha, Sovereign Voivode of Wallachia & Lancer of Black | `ROM/ROM_Vlad_III.jpg` |
| `ROM` | Romania Officer Slot 2 | Darnic Prestone Yggdmillennia | Fate/Apocrypha, Patriarch of Fortress Trifas in Transylvania | `ROM/ROM_Darnic_Prestone_Yggdmillennia.jpg` |
| `ROM` | Romania Officer Slot 3 | Fiore Forvedge Yggdmillennia | Fate/Apocrypha, Heir & Tactical Magus Commander of Yggdmillennia | `ROM/ROM_Fiore_Forvedge_Yggdmillennia.jpg` |
| `ROM` | Romania Officer Slot 4 | Caules Forvedge Yggdmillennia | Fate/Apocrypha, Transylvanian Field Magus Officer | `ROM/ROM_Caules_Forvedge_Yggdmillennia.jpg` |
| `ROM` | Romania Officer Slot 5 | Gordes Musik Yggdmillennia | Fate/Apocrypha, Alchemical Heavy Corps Commander of Trifas | `ROM/ROM_Gordes_Musik_Yggdmillennia.jpg` |
| `ROM` | Romania Officer Slot 6 | Trevor Belmont | Castlevania, Patriarch & Vanguard Monster-Hunter of Wallachia | `ROM/ROM_Trevor_Belmont.jpg` |
| `ROM` | Romania Officer Slot 7 | Sypha Belnades | Castlevania, Elemental Battle Tactician of the Carpathians | `ROM/ROM_Sypha_Belnades.jpg` |
| `ROM` | Romania Officer Slot 8 | Adrian Tepes | Castlevania, Dhampir Swordmaster of Wallachia | `ROM/ROM_Adrian_Tepes.jpg` |
| `HUN` | Hungary Officer Slot 1 | Kriemhild | Fate/Grand Order, Queen of Etzel's Court in Pannonia | `HUN/HUN_Kriemhild.jpg` |
| `HUN` | Hungary Officer Slot 2 | Elizabeth Bathory | Fate/Grand Order, Noble Lancer Countess of Royal Hungary | `HUN/HUN_Elizabeth_Bathory.jpg` |
| `HUN` | Hungary Officer Slot 3 | Carmilla | Fate/Grand Order, Iron Maiden Mistress of the Hungarian Highlands | `HUN/HUN_Carmilla.jpg` |
| `HUN` | Hungary Officer Slot 4 | Gyula Kadar | Trinity Blood, Marquis of Hungary & Commander of Budapest | `HUN/HUN_Gyula_Kadar.jpg` |
| `HUN` | Hungary Officer Slot 5 | Ion Fortuna | Trinity Blood, Imperial Envoy & Danubian Noble Officer | `HUN/HUN_Ion_Fortuna.jpg` |
| `HUN` | Hungary Officer Slot 6 | Mirka Fortuna | Trinity Blood, Matriarch & Strategist of the Danubian Court | `HUN/HUN_Mirka_Fortuna.jpg` |
| `HUN` | Hungary Officer Slot 7 | Elizaveta Hedervary | Hetalia: Axis Powers, Hussar Shieldmaiden of Hungary | `HUN/HUN_Elizaveta_Hedervary.jpg` |
| `BUL` | Bulgaria Officer Slot 1 | Spartacus | Fate/Apocrypha, Legendary Thracian Gladiator-General | `BUL/BUL_Spartacus.jpg` |
| `BUL` | Bulgaria Officer Slot 2 | Tigrevurmud Vorn | Lord Marksman and Vanadis, Master Archer-Commander | `BUL/BUL_Tigrevurmud_Vorn.jpg` |
| `BUL` | Bulgaria Officer Slot 3 | Eleonora Viltaria | Lord Marksman and Vanadis, Silver-Wind War Maiden | `BUL/BUL_Eleonora_Viltaria.jpg` |
| `BUL` | Bulgaria Officer Slot 4 | Ludmila Lourie | Lord Marksman and Vanadis, Snow-Fortress Mountain Vanadis | `BUL/BUL_Ludmila_Lourie.jpg` |
| `BUL` | Bulgaria Officer Slot 5 | Sofya Obertas | Lord Marksman and Vanadis, Brilliant Staff & Liaison Vanadis | `BUL/BUL_Sofya_Obertas.jpg` |
| `BUL` | Bulgaria Officer Slot 6 | Elizaveta Fomina | Lord Marksman and Vanadis, Thunder-Whip Shock Vanadis | `BUL/BUL_Elizaveta_Fomina.jpg` |
| `SER` | Serbia Officer Slot 1 | Nikola Tesla | Fate/Grand Order, Master of Lightning & Serbian Genius Commander | `SER/SER_Nikola_Tesla.jpg` |
| `SER` | Serbia Officer Slot 2 | Dragan Nikolaevich | Jormungand, Commander of the Serbian Balkan Dragon Militia | `SER/SER_Dragan_Nikolaevich.jpg` |
| `SER` | Serbia Officer Slot 3 | Welkin Gunther | Valkyria Chronicles, Squad 7 Tank & Militia Tactician | `SER/SER_Welkin_Gunther.jpg` |
| `SER` | Serbia Officer Slot 4 | Alicia Melchiott | Valkyria Chronicles, Elite Scout Sergeant & Battlefield Heroine | `SER/SER_Alicia_Melchiott.jpg` |
| `SER` | Serbia Officer Slot 5 | Kurt Irving | Valkyria Chronicles III, Nameless Squad Tactical Commander | `SER/SER_Kurt_Irving.jpg` |
| `CRO` | Croatia Officer Slot 1 | Maximilian | Valkyria Chronicles, Imperial Commander-in-Chief of the Western Front | `CRO/CRO_Maximilian.jpg` |
| `CRO` | Croatia Officer Slot 2 | Selvaria Bles | Valkyria Chronicles, Brigadier General & Valkyria Spearhead | `CRO/CRO_Selvaria_Bles.jpg` |
| `CRO` | Croatia Officer Slot 3 | Radi Jaeger | Valkyria Chronicles, Chivalrous Armored Division General | `CRO/CRO_Radi_Jaeger.jpg` |
| `CRO` | Croatia Officer Slot 4 | Berthold Gregor | Valkyria Chronicles, Iron-Fisted Line-Breaking Major General | `CRO/CRO_Berthold_Gregor.jpg` |
| `CRO` | Croatia Officer Slot 5 | VHS | Girls' Frontline, Croatian HS Produkt VHS Bullpup Rifle | `CRO/CRO_VHS.jpg` |
| `SWE` | Sweden Officer Slot 1 | Thor | Record of Ragnarok, Supreme Thunder Berserker of the North | `SWE/SWE_Thor.jpg` |
| `SWE` | Sweden Officer Slot 2 | Thors | Vinland Saga, The Troll of Jom — Legendary Nordic Commander | `SWE/SWE_Thors.jpg` |
| `SWE` | Sweden Officer Slot 3 | Thorfinn | Vinland Saga, Veteran Nordic Vanguard & Explorer | `SWE/SWE_Thorfinn.jpg` |
| `SWE` | Sweden Officer Slot 4 | Berwald Oxenstierna | Hetalia: Axis Powers, Stoic Commander of the Kingdom of Sweden | `SWE/SWE_Berwald_Oxenstierna.jpg` |
| `SWE` | Sweden Officer Slot 5 | Ak 5 | Girls' Frontline, Bofors Carl Gustaf Ak 5 Swedish Assault Rifle | `SWE/SWE_Ak_5.jpg` |
| `SWE` | Sweden Officer Slot 6 | CBJ-MS | Girls' Frontline, Swedish CBJ-MS Personal Defense Weapon | `SWE/SWE_CBJ_MS.jpg` |
| `SWI` | Switzerland Officer Slot 1 | William Tell | Fate/Grand Order, Legendary Swiss Alpine Marksman & National Hero | `SWI/SWI_William_Tell.jpg` |
| `SWI` | Switzerland Officer Slot 2 | Paracelsus von Hohenheim | Fate/Grand Order, Swiss-Born Master Alchemist of Einsiedeln | `SWI/SWI_Paracelsus_von_Hohenheim.jpg` |
| `SWI` | Switzerland Officer Slot 3 | Vash Zwingli | Hetalia: Axis Powers, Armed-Neutrality Alpine Redoubt Commander | `SWI/SWI_Vash_Zwingli.jpg` |
| `SWI` | Switzerland Officer Slot 4 | Lili Zwingli | Hetalia: Axis Powers, Alpine Valley Defense Liaison | `SWI/SWI_Lili_Zwingli.jpg` |
| `SWI` | Switzerland Officer Slot 5 | K31 | Girls' Frontline, Swiss Karabiner 31 Straight-Pull Service Rifle | `SWI/SWI_K31.jpg` |
| `EGY` | Egypt Officer Slot 1 | Atem | Yu-Gi-Oh! Duel Monsters, Pharaoh of Egypt & Supreme Tactical Commander | `EGY/EGY_Atem.jpg` |
| `EGY` | Egypt Officer Slot 2 | Tutankhamun | Fate/Grand Order, Boy-Pharaoh Archer of the Eighteenth Dynasty | `EGY/EGY_Tutankhamun.jpg` |
| `EGY` | Egypt Officer Slot 3 | Seto Kaiba | Yu-Gi-Oh! Duel Monsters, Heir of High Priest Seto & Master Tactician | `EGY/EGY_Seto_Kaiba.jpg` |
| `EGY` | Egypt Officer Slot 4 | Mahad | Yu-Gi-Oh! Duel Monsters, Chief Magician-General of the Pharaoh's Guard | `EGY/EGY_Mahad.jpg` |
| `EGY` | Egypt Officer Slot 5 | Mana | Yu-Gi-Oh! Duel Monsters, Sorceress Vanguard of the Egyptian Royal Court | `EGY/EGY_Mana.jpg` |
| `EGY` | Egypt Officer Slot 6 | Ishizu Ishtar | Yu-Gi-Oh! Duel Monsters, Egyptian Tombkeeper Oracle & Foresight Strategist | `EGY/EGY_Ishizu_Ishtar.jpg` |
| `EGY` | Egypt Officer Slot 7 | Marik Ishtar | Yu-Gi-Oh! Duel Monsters, Egyptian Tombkeeper Strike Commander | `EGY/EGY_Marik_Ishtar.jpg` |
| `EGY` | Egypt Officer Slot 8 | Odion | Yu-Gi-Oh! Duel Monsters, Senior Lieutenant & Trap-Warfare Specialist | `EGY/EGY_Odion.jpg` |
| `IRQ` | Iraq Officer Slot 1 | Gilgamesh | Fate/Grand Order: Babylonia, Wise King of Uruk & Sovereign of Mesopotamia | `IRQ/IRQ_Gilgamesh.jpg` |
| `IRQ` | Iraq Officer Slot 2 | Enkidu | Fate/Grand Order: Babylonia, Chains of Heaven — Vanguard of Mesopotamia | `IRQ/IRQ_Enkidu.jpg` |
| `IRQ` | Iraq Officer Slot 3 | Ishtar | Fate/Grand Order: Babylonia, Sky-Ruling War Goddess of Babylon | `IRQ/IRQ_Ishtar.jpg` |
| `IRQ` | Iraq Officer Slot 4 | Ereshkigal | Fate/Grand Order: Babylonia, Sovereign Guardian of Kur | `IRQ/IRQ_Ereshkigal.jpg` |
| `IRQ` | Iraq Officer Slot 5 | Semiramis | Fate/Apocrypha, Wise Assyrian Empress of the Hanging Gardens | `IRQ/IRQ_Semiramis.jpg` |
| `IRQ` | Iraq Officer Slot 6 | Tiamat | Fate/Grand Order, Primordial Mother of the Mesopotamian Sea | `IRQ/IRQ_Tiamat.jpg` |
| `SAU` | Saudi Arabia Officer Slot 1 | Saki Vashtar | Area 88, Royal Commander of Desert Air Base Area 88 | `SAU/SAU_Saki_Vashtar.jpg` |
| `SAU` | Saudi Arabia Officer Slot 2 | Rashid | Street Fighter, Nobleman of the Turbulent Arabian Wind | `SAU/SAU_Rashid.jpg` |
| `SAU` | Saudi Arabia Officer Slot 3 | Shaheen | Tekken, Elite Saudi Military Protection Specialist | `SAU/SAU_Shaheen.jpg` |
| `SAU` | Saudi Arabia Officer Slot 4 | Pullum Purna | Street Fighter EX, Arabian Noblewoman & Agile Striker | `SAU/SAU_Pullum_Purna.jpg` |
| `SAU` | Saudi Arabia Officer Slot 5 | Shin Kazama | Area 88, Ace Mercenary Squadron Leader of the Desert Front | `SAU/SAU_Shin_Kazama.jpg` |
| `YEM` | Yemen Officer Slot 1 | Shamna | Code Geass: Lelouch of the Re;surrection, Grand Priestess-Strategist of Zilkhstan | `YEM/YEM_Shamna.jpg` |
| `YEM` | Yemen Officer Slot 2 | Shalio | Code Geass: Lelouch of the Re;surrection, Warrior-King of the Mountain Desert | `YEM/YEM_Shalio.jpg` |
| `YEM` | Yemen Officer Slot 3 | Shesthaal Forgnar | Code Geass: Lelouch of the Re;surrection, Royal Guard Commander of Zilkhstan | `YEM/YEM_Shesthaal_Forgnar.jpg` |
| `YEM` | Yemen Officer Slot 4 | Zafina | Tekken, Ancient Astrological Guardian of the Desert Tombs | `YEM/YEM_Zafina.jpg` |
| `OMA` | Oman Officer Slot 1 | Canaan | Canaan, Legendary Middle Eastern Synesthesia Commando | `OMA/OMA_Canaan.jpg` |
| `OMA` | Oman Officer Slot 2 | Alphard Al Sheya | Canaan, Commander of the Insurgent Tactical Network | `OMA/OMA_Alphard_Al_Sheya.jpg` |
| `OMA` | Oman Officer Slot 3 | Siam | Canaan, Veteran Desert Mercenary Commander & Mentor | `OMA/OMA_Siam.jpg` |
| `OMA` | Oman Officer Slot 4 | Mystras Leoxses | Magi: Adventure of Sinbad, Maritime Expedition & Spearhead Knight | `OMA/OMA_Mystras_Leoxses.jpg` |
| `SUD` | Sudan Officer Slot 1 | Sphintus Carmen | Magi: The Labyrinth of Magic, Noble Magician-Officer of Heliohapt | `SUD/SUD_Sphintus_Carmen.jpg` |
| `SUD` | Sudan Officer Slot 2 | Hol Horse | JoJo's Bizarre Adventure: Stardust Crusaders, Upper Nile Mercenary Gunslinger | `SUD/SUD_Hol_Horse.jpg` |
| `SUD` | Sudan Officer Slot 3 | Mariah | JoJo's Bizarre Adventure: Stardust Crusaders, Nile Corridor Ambush Specialist | `SUD/SUD_Mariah.jpg` |
| `SUD` | Sudan Officer Slot 4 | Chaka | JoJo's Bizarre Adventure: Stardust Crusaders, Upper Nile Blade Vanguard | `SUD/SUD_Chaka.jpg` |
| `AFG` | Afghanistan Officer Slot 1 | Gauron | Full Metal Panic!, Veteran Guerrilla Warlord of the Helmajistan Mountains | `AFG/AFG_Gauron.jpg` |
| `AFG` | Afghanistan Officer Slot 2 | Zaied | Full Metal Panic!, Elite Helmajistan Mountain Armslave Commander | `AFG/AFG_Zaied.jpg` |
| `AFG` | Afghanistan Officer Slot 3 | Massoud Rachmadi | Mobile Suit Gundam 00, Revered Highland Leader & Unifier | `AFG/AFG_Massoud_Rachmadi.jpg` |
| `AFG` | Afghanistan Officer Slot 4 | Azel Halgal | A Bride's Story, Central Asian Horse-Archer Clan Commander | `AFG/AFG_Azel_Halgal.jpg` |
| `AFG` | Afghanistan Officer Slot 5 | Karluk Eihon | A Bride's Story, Young Chieftain-in-Training of the Silk Road Hills | `AFG/AFG_Karluk_Eihon.jpg` |
| `SIA` | Thailand Officer Slot 1 | Sagat | Street Fighter, Emperor of Muay Thai & Supreme Martial Commander | `SIA/SIA_Sagat.jpg` |
| `SIA` | Thailand Officer Slot 2 | Apachai Hopachai | Kenichi: The Mightiest Disciple, Death God of the Muay Thai World | `SIA/SIA_Apachai_Hopachai.jpg` |
| `SIA` | Thailand Officer Slot 3 | Gaolang Wongsawat | Kengan Ashura, The Thai God of War & Royal Bodyguard | `SIA/SIA_Gaolang_Wongsawat.jpg` |
| `SIA` | Thailand Officer Slot 4 | Rama XIII | Kengan Ashura, Sovereign Tactician of the Kingdom of Thailand | `SIA/SIA_Rama_XIII.jpg` |
| `SIA` | Thailand Officer Slot 5 | Fahkumram | Tekken, Giant Muay Thai Champion of the Royal Thai Command | `SIA/SIA_Fahkumram.jpg` |
| `SIA` | Thailand Officer Slot 6 | Adon | Street Fighter, Jaguar-Tooth Muay Thai Strike Vanguard | `SIA/SIA_Adon.jpg` |
| `SIA` | Thailand Officer Slot 7 | Agaard Jum Sai | Kenichi: The Mightiest Disciple, Demon Emperor of Muay Thai | `SIA/SIA_Agaard_Jum_Sai.jpg` |
| `VIN` | Vietnam Officer Slot 1 | Trung Trac | Fate/Grand Order, Elder Trung Sister — National Heroine-General of Vietnam | `VIN/VIN_Trung_Trac.jpg` |
| `VIN` | Vietnam Officer Slot 2 | Trung Nhi | Fate/Grand Order, Younger Trung Sister — Vanguard Co-Commander of Vietnam | `VIN/VIN_Trung_Nhi.jpg` |
| `VIN` | Vietnam Officer Slot 3 | Saya Otonashi | Blood+, Swordmaster Vanguard of the Vietnam Campaign | `VIN/VIN_Saya_Otonashi.jpg` |
| `VIN` | Vietnam Officer Slot 4 | Haji | Blood+, Immortal Chevalier & Indochina Escort Specialist | `VIN/VIN_Haji.jpg` |
| `VIN` | Vietnam Officer Slot 5 | David | Blood+, Red Shield Field Operations Commander in Vietnam | `VIN/VIN_David.jpg` |
| `VIN` | Vietnam Officer Slot 6 | Solomon Goldsmith | Blood+, Noble Strategist & Chevalier Liaison | `VIN/VIN_Solomon_Goldsmith.jpg` |
| `BRM` | Burma Officer Slot 1 | Saw Paing Yoroizuka | Kengan Ashura, Burmese Lethwei Champion of the Village of Dawn | `BRM/BRM_Saw_Paing_Yoroizuka.jpg` |
| `BRM` | Burma Officer Slot 2 | Karen Joshua | Mobile Suit Gundam: The 08th MS Team, Veteran Warrant Officer of the Southeast Asian Front | `BRM/BRM_Karen_Joshua.jpg` |
| `BRM` | Burma Officer Slot 3 | Terry Sanders Jr. | Mobile Suit Gundam: The 08th MS Team, Heavy-Support Sergeant of the Jungle Theater | `BRM/BRM_Terry_Sanders_Jr.jpg` |
| `BRM` | Burma Officer Slot 4 | Eledore Massis | Mobile Suit Gundam: The 08th MS Team, Recon & Logistics Specialist of the Jungle Squad | `BRM/BRM_Eledore_Massis.jpg` |
| `BRM` | Burma Officer Slot 5 | Michel Ninorich | Mobile Suit Gundam: The 08th MS Team, Forward Liaison & Support Officer | `BRM/BRM_Michel_Ninorich.jpg` |
| `LAO` | Laos Officer Slot 1 | Ginias Sahalin | Mobile Suit Gundam: The 08th MS Team, Rear Admiral of the Southeast Asian Mountain Base | `LAO/LAO_Ginias_Sahalin.jpg` |
| `LAO` | Laos Officer Slot 2 | Aina Sahalin | Mobile Suit Gundam: The 08th MS Team, Ace Test Pilot of the Highland Front | `LAO/LAO_Aina_Sahalin.jpg` |
| `LAO` | Laos Officer Slot 3 | Kiki Rosita | Mobile Suit Gundam: The 08th MS Team, Southeast Asian Highland Guerrilla | `LAO/LAO_Kiki_Rosita.jpg` |
| `CAM` | Cambodia Officer Slot 1 | Meltryllis | Fate/Grand Order, High-Servant Alter Ego & Swift Strike Tactician | `CAM/CAM_Meltryllis.jpg` |
| `CAM` | Cambodia Officer Slot 2 | Passionlip | Fate/Grand Order, Heavy Siege Alter Ego Vanguard | `CAM/CAM_Passionlip.jpg` |
| `CAM` | Cambodia Officer Slot 3 | Kingprotea | Fate/Grand Order, Colossal Guardian Alter Ego | `CAM/CAM_Kingprotea.jpg` |
| `SPH` | Second Philippine Republic Officer Slot 1 | Lolong Donaire | Kengan Omega, The Monster of Manila — Filipino Military Combat Instructor | `SPH/SPH_Lolong_Donaire.jpg` |
| `SPH` | Second Philippine Republic Officer Slot 2 | Talim | Soulcalibur, Wind Priestess of the Philippine Visayan Archipelago | `SPH/SPH_Talim.jpg` |
| `SPH` | Second Philippine Republic Officer Slot 3 | Josie Rizal | Tekken, Filipina Eskrima & Kickboxing Vanguard | `SPH/SPH_Josie_Rizal.jpg` |
| `SPH` | Second Philippine Republic Officer Slot 4 | Kiritsugu Emiya | Fate/Zero, Magus Killer Raised on Alimango Island in the Philippines | `SPH/SPH_Kiritsugu_Emiya.jpg` |
| `SPH` | Second Philippine Republic Officer Slot 5 | Natalia Kaminski | Fate/Zero, Veteran Freelance Hunter of the Alimango Island Arc | `SPH/SPH_Natalia_Kaminski.jpg` |
| `USR` | All-Russian Supreme Administration Officer Slot 1 | Yuliy Jirov | Sirius the Jaeger, Royal Sirius Vanguard from Sakhalin in the Russian Far East | `USR/USR_Yuliy_Jirov.jpg` |
| `USR` | All-Russian Supreme Administration Officer Slot 2 | Mikhail Jirov | Sirius the Jaeger, Elder Sirius Recon Commander of the Far East | `USR/USR_Mikhail_Jirov.jpg` |
| `USR` | All-Russian Supreme Administration Officer Slot 3 | Willard | Sirius the Jaeger, Tactical Commander of the Jaeger Operations Unit | `USR/USR_Willard.jpg` |
| `USR` | All-Russian Supreme Administration Officer Slot 4 | Fallon | Sirius the Jaeger, Heavy-Tracker & Close-Combat Jaeger Specialist | `USR/USR_Fallon.jpg` |
| `MEN` | Mengjiang Officer Slot 1 | Liu Fuheng | Angolmois: Record of Mongol Invasion, Supreme Yuan-Mongol Expeditionary General | `MEN/MEN_Liu_Fuheng.jpg` |
| `MEN` | Mengjiang Officer Slot 2 | Uriyangqadai | Angolmois: Record of Mongol Invasion, Veteran Mongol Corps General | `MEN/MEN_Uriyangqadai.jpg` |
| `MEN` | Mengjiang Officer Slot 3 | Naidan Monkhbat | Kengan Omega, The Hawk of Ordos — Inner Mongolian Bokh Champion | `MEN/MEN_Naidan_Monkhbat.jpg` |
| `MEN` | Mengjiang Officer Slot 4 | Yurul | Shut Hell, Mongol Prince & Steppe Preservation Strategist | `MEN/MEN_Yurul.jpg` |
| `TIB` | Tibet Officer Slot 1 | Aries Shion | Saint Seiya, Grand Pope & Master of Jamir on the Tibetan Plateau | `TIB/TIB_Aries_Shion.jpg` |
| `TIB` | Tibet Officer Slot 2 | Aries Mu | Saint Seiya, Tibetan Gold Saint & Guardian of Jamir | `TIB/TIB_Aries_Mu.jpg` |
| `TIB` | Tibet Officer Slot 3 | Aries Kiki | Saint Seiya Omega, Successor Tibetan Gold Saint of Aries | `TIB/TIB_Aries_Kiki.jpg` |
| `NEP` | Nepal Officer Slot 1 | Virgo Shaka | Saint Seiya, Enlightened Gold Saint of the Himalayan Foothills | `NEP/NEP_Virgo_Shaka.jpg` |
| `NEP` | Nepal Officer Slot 2 | Virgo Asmita | Saint Seiya: The Lost Canvas, Blind Sage-Strategist of Virgo | `NEP/NEP_Virgo_Asmita.jpg` |
| `NEP` | Nepal Officer Slot 3 | Haruo Kono | Kengan Ashura, Greatest Warrior of the Himalayan Gurkhas of Nepal | `NEP/NEP_Haruo_Kono.jpg` |
| `PRU` | Peru Officer Slot 1 | Azucena Ortiz | Tekken 8, Peruvian MMA Champion of the Andean Highlands | `PRU/PRU_Azucena_Ortiz.jpg` |
| `PRU` | Peru Officer Slot 2 | Rex Goodwin | Yu-Gi-Oh! 5D's, Director & Condor Nazca Geoglyph Commander | `PRU/PRU_Rex_Goodwin.jpg` |
| `PRU` | Peru Officer Slot 3 | Roman Goodwin | Yu-Gi-Oh! 5D's, Chief Dark Signer of the Spider Nazca Geoglyph | `PRU/PRU_Roman_Goodwin.jpg` |
| `PRU` | Peru Officer Slot 4 | Kalin Kessler | Yu-Gi-Oh! 5D's, Vanguard Commander of the Ccapac Apu Nazca Geoglyph | `PRU/PRU_Kalin_Kessler.jpg` |
| `PRU` | Peru Officer Slot 5 | Misty Tredwell | Yu-Gi-Oh! 5D's, Recon Specialist of the Ccarayhua Nazca Geoglyph | `PRU/PRU_Misty_Tredwell.jpg` |
| `PRU` | Peru Officer Slot 6 | Carly Carmine | Yu-Gi-Oh! 5D's, Aerial Scout of the Aslla Piscu Nazca Geoglyph | `PRU/PRU_Carly_Carmine.jpg` |
| `VEN` | Venezuela Officer Slot 1 | Hayato Kobayashi | Mobile Suit Zeta Gundam, Supreme Field Commander of Karaba South American Operations | `VEN/VEN_Hayato_Kobayashi.jpg` |
| `VEN` | Venezuela Officer Slot 2 | Henken Bekkener | Mobile Suit Zeta Gundam, AEUG Assault Ship Captain Supporting the South American Campaign | `VEN/VEN_Henken_Bekkener.jpg` |
| `VEN` | Venezuela Officer Slot 3 | Beltorchika Irma | Mobile Suit Zeta Gundam, Karaba Aerial Operations & Intelligence Liaison | `VEN/VEN_Beltorchika_Irma.jpg` |
| `VEN` | Venezuela Officer Slot 4 | Apolly Bay | Mobile Suit Zeta Gundam, South American Resistance Veteran & AEUG Lieutenant | `VEN/VEN_Apolly_Bay.jpg` |
| `VEN` | Venezuela Officer Slot 5 | Roberto | Mobile Suit Zeta Gundam, Veteran South American Front Mobile Suit Lieutenant | `VEN/VEN_Roberto.jpg` |
| `ECU` | Ecuador Officer Slot 1 | Mavuika | Genshin Impact, Supreme Sun-Archon & War Commander | `ECU/ECU_Mavuika.jpg` |
| `ECU` | Ecuador Officer Slot 2 | Chasca | Genshin Impact, Andean-Named Condor Skyborne Peacekeeper | `ECU/ECU_Chasca.jpg` |
| `ECU` | Ecuador Officer Slot 3 | Xilonen | Genshin Impact, Master Highland Forger & Combat Engineer | `ECU/ECU_Xilonen.jpg` |
| `ECU` | Ecuador Officer Slot 4 | Mualani | Genshin Impact, Pacific-Equatorial Navigator & Coastal Scout | `ECU/ECU_Mualani.jpg` |
| `GUA` | Guatemala Officer Slot 1 | Camazotz | Fate/Grand Order, Immortal Maya Bat God-King of the Guatemalan Popol Vuh | `GUA/GUA_Camazotz.jpg` |
| `GUA` | Guatemala Officer Slot 2 | Xbalanque | Genshin Impact, Hero Named After Xbalanque of the Maya Popol Vuh | `GUA/GUA_Xbalanque.jpg` |
| `GUA` | Guatemala Officer Slot 3 | Kinich | Genshin Impact, Canopy Hunter Named After Maya Sun Deity Kinich Ahau | `GUA/GUA_Kinich.jpg` |
| `WIF` | West Indies Federation Officer Slot 1 | Dee Jay | Street Fighter, Jamaican Kickboxing Champion of the West Indies | `WIF/WIF_Dee_Jay.jpg` |
| `WIF` | West Indies Federation Officer Slot 2 | Edward Teach | Fate/Grand Order, Notorious Caribbean Fleet Admiral Blackbeard | `WIF/WIF_Edward_Teach.jpg` |
| `WIF` | West Indies Federation Officer Slot 3 | Lisa Hamilton | Dead or Alive, La Mariposa — Tropical Aerial Ring Tactician | `WIF/WIF_Lisa_Hamilton.jpg` |
| `IVO` | Cote d'Ivoire Officer Slot 1 | Nagoriyuki | Guilty Gear -Strive-, West African Nightless Samurai Grandmaster | `IVO/IVO_Nagoriyuki.jpg` |
| `IVO` | Cote d'Ivoire Officer Slot 2 | Kilik Rung | Soul Eater, African Pots of Fire & Thunder Vanguard Meister | `IVO/IVO_Kilik_Rung.jpg` |
| `IVO` | Cote d'Ivoire Officer Slot 3 | Elena | Street Fighter, Princess-Warrior of the African Savanna | `IVO/IVO_Elena.jpg` |
| `IVO` | Cote d'Ivoire Officer Slot 4 | Canary | Hunter x Hunter, Elite Estate Guard & Staff Perimeter Commander | `IVO/IVO_Canary.jpg` |
| `IVO` | Cote d'Ivoire Officer Slot 5 | Master Raven | Tekken 7, Senior UN Intelligence Commando Officer | `IVO/IVO_Master_Raven.jpg` |
| `USA` | USA Superpower Expansion Slot 15 | Bunker Hill | Azur Lane, Eagle Union Essex-Class Task Force Flagship | `USA/USA_Bunker_Hill.jpg` |
| `USA` | USA Superpower Expansion Slot 16 | Lexington | Azur Lane, Eagle Union Carrier Pioneer Lady Lex | `USA/USA_Lexington.jpg` |
| `USA` | USA Superpower Expansion Slot 17 | North Carolina | Azur Lane, Eagle Union Fast Battleship Showboat | `USA/USA_North_Carolina.jpg` |
| `USA` | USA Superpower Expansion Slot 18 | South Dakota | Azur Lane, Eagle Union Shield Battleship Vanguard | `USA/USA_South_Dakota.jpg` |
| `USA` | USA Superpower Expansion Slot 19 | Massachusetts | Azur Lane, Eagle Union Heavy Firepower Dreadnought | `USA/USA_Massachusetts.jpg` |
| `USA` | USA Superpower Expansion Slot 20 | Cleveland | Azur Lane, Eagle Union Knight of the Sea Cruiser Leader | `USA/USA_Cleveland.jpg` |
| `USA` | USA Superpower Expansion Slot 21 | Constellation | Azur Lane, Eagle Union Battlecruiser Strategist | `USA/USA_Constellation.jpg` |
| `USA` | USA Superpower Expansion Slot 22 | Thompson | Girls' Frontline, Veteran American Submachine-Gun Assault Leader | `USA/USA_Thompson.jpg` |
| `JAP` | Japan Superpower Expansion Slot 15 | Nagato | Azur Lane, Combined Fleet Flagship of the Sakura Empire | `JAP/JAP_Nagato.jpg` |
| `JAP` | Japan Superpower Expansion Slot 16 | Mikasa | Azur Lane, Revered Elder Flagship of the Sakura Empire | `JAP/JAP_Mikasa.jpg` |
| `JAP` | Japan Superpower Expansion Slot 17 | Musashi | Azur Lane, Super-Dreadnought Guardian of the Sakura Empire | `JAP/JAP_Musashi.jpg` |
| `JAP` | Japan Superpower Expansion Slot 18 | Shinano | Azur Lane, Armored Carrier & Dreamwalker Strategist of the Sakura Empire | `JAP/JAP_Shinano.jpg` |
| `JAP` | Japan Superpower Expansion Slot 19 | Akagi | Azur Lane, First Carrier Division Strike Commander | `JAP/JAP_Akagi.jpg` |
| `JAP` | Japan Superpower Expansion Slot 20 | Kaga | Azur Lane, First Carrier Division Heavy Fleet Commander | `JAP/JAP_Kaga.jpg` |
| `JAP` | Japan Superpower Expansion Slot 21 | Zuikaku | Azur Lane, Fifth Carrier Division Vanguard Blade | `JAP/JAP_Zuikaku.jpg` |
| `JAP` | Japan Superpower Expansion Slot 22 | Kinuyo Nishi | Girls und Panzer, Commander of Chi-Ha-Tan Academy | `JAP/JAP_Kinuyo_Nishi.jpg` |
| `_generic` | Africa & Middle East Generic Slot 2 | Rukuriri | Girls und Panzer, St. Gloriana Matilda II North African Desert Tank Commander | `_generic/AfricaMiddleEast_generic_2.jpg` |
| `_generic` | Africa & Middle East Generic Slot 3 | Nilgiri | Girls und Panzer, St. Gloriana Cruiser Tank Commander | `_generic/AfricaMiddleEast_generic_3.jpg` |
| `_generic` | Africa & Middle East Generic Slot 4 | AK-Alfa | Girls' Frontline, Israeli-Russian CAA AK-Alfa Assault Rifle T-Doll | `_generic/AfricaMiddleEast_generic_4.jpg` |
| `_generic` | Africa & Middle East Generic Slot 5 | Desert Eagle | Girls' Frontline, Israeli IMI Desert Eagle Heavy Sidearm T-Doll | `_generic/AfricaMiddleEast_generic_5.jpg` |
| `_generic` | Africa & Middle East Generic Slot 6 | Magal | Girls' Frontline, Israeli IMI Magal Tactical Carbine T-Doll | `_generic/AfricaMiddleEast_generic_6.jpg` |
| `_generic` | Africa & Middle East Generic Slot 7 | FN-49 | Girls' Frontline, Egyptian & Congolese Contract Battle Rifle T-Doll | `_generic/AfricaMiddleEast_generic_7.jpg` |
| `_generic` | Africa & Middle East Generic Slot 8 | MAS-38 | Girls' Frontline, North & West African Theater Submachine Gun T-Doll | `_generic/AfricaMiddleEast_generic_8.jpg` |
| `_generic` | Africa & Middle East Generic Slot 9 | MAT-49 | Girls' Frontline, Maghreb & Sahel Service Submachine Gun T-Doll | `_generic/AfricaMiddleEast_generic_9.jpg` |
| `_generic` | Africa & Middle East Generic Slot 10 | Browning Hi-Power | Girls' Frontline, Commonwealth & Middle Eastern Officer Sidearm T-Doll | `_generic/AfricaMiddleEast_generic_10.jpg` |
| `_generic` | America & Europe Generic Slot 6 | Alisa | Girls und Panzer, Saunders University High School Sherman Vice-Commander | `_generic/AmericaEurope_generic_6.jpg` |
| `_generic` | America & Europe Generic Slot 7 | Alice Shimada | Girls und Panzer, All-Stars University Centurion Tank Commander | `_generic/AmericaEurope_generic_7.jpg` |
| `_generic` | America & Europe Generic Slot 8 | Eclair | Girls und Panzer, Maginot Girls' Academy SOMUA S35 Commander | `_generic/AmericaEurope_generic_8.jpg` |
| `_generic` | America & Europe Generic Slot 9 | M1 Garand | Girls' Frontline, Iconic American Semi-Automatic Service Rifle T-Doll | `_generic/AmericaEurope_generic_9.jpg` |
| `_generic` | America & Europe Generic Slot 10 | P90 | Girls' Frontline, Belgian FN Herstal Personal Defense Weapon T-Doll | `_generic/AmericaEurope_generic_10.jpg` |
| `_generic` | Asia Generic Slot 6 | Yukari Akiyama | Girls und Panzer, Ooarai Anglerfish Team Recon & Armor Specialist | `_generic/Asia_generic_6.jpg` |
| `_generic` | Asia Generic Slot 7 | Haru Fukuda | Girls und Panzer, Chi-Ha-Tan Academy Type 95 Light Tank Tactician | `_generic/Asia_generic_7.jpg` |
| `_generic` | Asia Generic Slot 8 | Tamaki Tamada | Girls und Panzer, Chi-Ha-Tan Academy Tank Platoon Commander | `_generic/Asia_generic_8.jpg` |
| `_generic` | Asia Generic Slot 9 | Type 100 | Girls' Frontline, Japanese Type 100 Submachine Gun T-Doll | `_generic/Asia_generic_9.jpg` |
| `_generic` | Asia Generic Slot 10 | Type 95 | Girls' Frontline, Chinese QBZ-95 Assault Rifle T-Doll | `_generic/Asia_generic_10.jpg` |
| `_generic` | Reich Generic Slot 5 | MG4 | Girls' Frontline, German Heckler & Koch MG4 Light Machine Gun T-Doll | `_generic/Reich_generic_5.jpg` |
| `_generic` | Reich Generic Slot 6 | Megumi | Girls und Panzer, All-Stars University Bermuda Trio Tank Commander | `_generic/Reich_generic_6.jpg` |
| `_generic` | Reich Generic Slot 7 | C96 | Girls' Frontline, German Mauser C96 Officer Sidearm T-Doll | `_generic/Reich_generic_7.jpg` |
| `_generic` | Reich Generic Slot 8 | UMP40 | Girls' Frontline, German Heckler & Koch UMP40 Submachine Gun T-Doll | `_generic/Reich_generic_8.jpg` |
| `_generic` | Reich Generic Slot 9 | MP5 | Girls' Frontline, German Heckler & Koch MP5 Submachine Gun T-Doll | `_generic/Reich_generic_9.jpg` |
| `_generic` | Reich Generic Slot 10 | DSR-50 | Girls' Frontline, German DSR-Precision Anti-Materiel Rifle T-Doll | `_generic/Reich_generic_10.jpg` |
| `_generic` | Russia Generic Slot 4 | OTs-12 | Girls' Frontline, Russian Tula TsKIB SOO Tis Assault Carbine T-Doll | `_generic/Russia_generic_4.jpg` |
| `_generic` | Russia Generic Slot 5 | RPK-203 | Girls' Frontline, Russian Kalashnikov Squad Automatic Weapon T-Doll | `_generic/Russia_generic_5.jpg` |
| `_generic` | Russia Generic Slot 6 | VSK-94 | Girls' Frontline, Russian KBP Suppressed Marksman Rifle T-Doll | `_generic/Russia_generic_6.jpg` |
| `_generic` | Russia Generic Slot 7 | 9A-91 | Girls' Frontline, Russian KBP Compact Assault Rifle T-Doll | `_generic/Russia_generic_7.jpg` |
| `_generic` | Russia Generic Slot 8 | Makarov | Girls' Frontline, Soviet PM Makarov Officer Pistol T-Doll | `_generic/Russia_generic_8.jpg` |
| `_generic` | Russia Generic Slot 9 | PK | Girls' Frontline, Soviet Kalashnikov General-Purpose Machine Gun T-Doll | `_generic/Russia_generic_9.jpg` |
| `_generic` | Russia Generic Slot 10 | SR-3MP | Girls' Frontline, Russian TsNIITochMash Vikhr Compact Carbine T-Doll | `_generic/Russia_generic_10.jpg` |
| `_generic` | Latin America Generic Slot 3 | Azumi | Girls und Panzer, Blue Division High School Alumni & All-Stars Commander | `_generic/latam_generic_3.jpg` |
| `_generic` | Latin America Generic Slot 4 | Rumi | Girls und Panzer, All-Stars University Bermuda Trio Tank Commander | `_generic/latam_generic_4.jpg` |
| `_generic` | Latin America Generic Slot 5 | MT-9 | Girls' Frontline, Brazilian Taurus MT-9 Submachine Gun T-Doll | `_generic/latam_generic_5.jpg` |
| `_generic` | Latin America Generic Slot 6 | SAF | Girls' Frontline, Chilean FAMAE SAF Submachine Gun T-Doll | `_generic/latam_generic_6.jpg` |
| `_generic` | Latin America Generic Slot 7 | FX-05 | Girls' Frontline, Mexican FX-05 Xiuhcoatl Service Rifle T-Doll | `_generic/latam_generic_7.jpg` |
| `_generic` | Latin America Generic Slot 8 | Mondragon M1908 | Girls' Frontline, Mexican Mondragon Self-Loading Rifle T-Doll | `_generic/latam_generic_8.jpg` |
| `_generic` | Latin America Generic Slot 9 | FNC | Girls' Frontline, FN FNC Latin American Service Assault Rifle T-Doll | `_generic/latam_generic_9.jpg` |
| `_generic` | Latin America Generic Slot 10 | Ameli | Girls' Frontline, Spanish CETME Ameli Light Machine Gun T-Doll | `_generic/latam_generic_10.jpg` |

## Batch 51 — Repo-Wide Close-Up Framing Pass (Head + Upper Torso)

- Audited all `1,724` `300×400` RGB `.jpg` portraits (`1,664` country officers across `261` indexed tags + `60` `_generic/` portraits) with YOLOv8n anime-face + YuNet face detection and visual contact sheets to ensure readability in Age of History II's small bottom-bar general UI.
- Re-cropped/updated **`892`** zoomed-out portraits (`851` country officers + `41` `_generic/` portraits) into tight **Head + Upper Torso** close-ups (`300×400` RGB `.jpg`, `quality=93, subsampling=0`, generous headroom preserving caps, helmets, crowns, and ears while trimming lower torso/waist/hips), leaving **`832`** already tight close-ups untouched at native resolution.
- Rebuilt **`9`** pre-existing clipped/headless portraits (`BRD/BRD_Komana_Mwiinga.jpg`, `BRD/BRD_Temwe.jpg`, `BRD/BRD_Zee.jpg`, `BRY/BRY_Kiroranke.jpg`, `CHT/CHT_Sofia_Golden_Hand.jpg`, `CHT/CHT_Yuri_Plisetsky.jpg`, `COG/COG_Koko_Hekmatyar.jpg`, `CTL/CTL_Antonio_Fernandez_Carriedo.jpg`, `FIN/FIN_Mika.jpg`) and **`2`** wide-rigging shipgirl portraits (`DAH/DAH_Alsace.jpg`, `MPR/MPR_Admiral_Nakhimov.jpg`) from full uncropped high-resolution character artwork.

---

## Complete `_BraveNewWorldFiles` Overhaul Summary (UI, Decisions, Advisors, Events & Country Leaders)

All remaining assets from `origin/main` (`_BraveNewWorldFiles/`) have been converted and synchronized with the general portrait cast:

| Subsystem | Directory / Files | Total Files | Details |
|---|---|---:|---|
| **Loading Screens & Templates** | `_BraveNewWorldFiles/UI/bg/`, `UI/event_templates/`, `UI/gfx/politics/leader_unknown.png` | `34` | `16` full-HD TNO Cold-War CRT anime loading screens (`bg0.png..bg15.png`), `17` event UI frames/JSONs, and neon-cyan anime `leader_unknown.png`. |
| **Decisions & Category Art** | `_BraveNewWorldFiles/UI/gfx/decisions/`, `game/languages/decisions/Bundle.properties` | `1,490` | All `179` decision category pictures/tiles (`75` historical human/troop scenes converted to TNO CRT anime; `104` pure map/emblem/architecture graphics preserved) + `1,310` category/decision icons & `decisions.json`. |
| **Political Advisors & Localization** | `_BraveNewWorldFiles/UI/gfx/politics/advisors/`, `advisors.json`, `game/languages/{advisors,chiefs}/Bundle.properties`, `game/tno/advisors.json`, `startup_advisors.json` | `1,655` | `1,645` human advisor portraits rendered in tilted `65×67` TNO Polaroid + dossier-slip frames (`5` non-human vacant/council icons preserved), `1,775` `advisors.json` entries & `3,870`-line `Bundle.properties` synchronized with regional anime names & bios, plus `CHARACTER_REGISTRY.json` (`1,636` historical identities). |
| **Super Events, News Banners, Focus Medallions & `theneworder_E` Scenario Binary** | `_BraveNewWorldFiles/UI/events/`, `map/TeL/scenarios/theneworder/{preview.png,events/theneworder_E}` | `1,015` | `627` unique TNO CRT anime Super Event & News Banner CGs (preserving crisp original Super Event historical quotes & letterbox masks), `107` anime statesman focus-wreath medallions, `13` dossier Polaroids, `266` non-human emblem/map icons, AND lossless Java `ObjectOutputStream` (`0xACED 0x0005`) conversion of `theneworder_E` (`2,939` scenario events: all `1,184` human `Event_Outcome_Leader` mid-game leader spawns matched to their `leadersIMG` anime portraits & `CHARACTER_REGISTRY.json`, `250` event headers, `397` choice titles, and `10` literal narrative popups, while preserving all `395` localization keys & Super Event quotes). |
| **Country Leader Portraits** | `_BraveNewWorldFiles/game/leadersIMG/`, `game/tno/politics.json` | `2,436` | All `2,435` leader portraits unified in `156×210` TNO studio style (`1,000` *Moe Order* anime portraits preserved, `169` multi-stage/2WRW/WW2 sibling variants matched so leaders never change identity across stages, `126` general-continuity matches, `1,067` studio-backdrop anime conversions, `10` `312×210` dual portraits, and `65` non-human council/chair/anarchy cards — including `afton.png`, `councils.png`, and the top-right Polaroid of `umpplc.png`). |
| **Pictureless Ministers, Decisions Text & Random-Recruit Name Pools** | `advisors.json`, `advisors/Bundle.properties`, `decisions/Bundle.properties`, `CHARACTER_REGISTRY.json`, `[A-Z][A-Z][A-Z]/names.txt` | `256` | Final forensic audit pass converting all `485` remaining pictureless / `idea_generic_position_vacant.png` human ministers in `advisors.json` (`0` historical human ministers remaining; `2,074` total identities in `CHARACTER_REGISTRY.json`), `801` pictureless-minister localization entries + `94` cross-referenced leader biography lines in `advisors/Bundle.properties`, all historical statesman references in `decisions/Bundle.properties`, and all `252` remaining historical `*/names.txt` random-recruit general pools across all `261` country tags. |
| **Overhaul Pack v2: `Leader_GameData` Binaries, Civilizations, Event Localization & National Spirits** | `_BraveNewWorldFiles/game/leaders/`, `game/languages/civilizations/Bundle*.properties`, `game/languages/Bundle.properties`, `UI/gfx/spirits/`, `game/languages/spirits/Bundle.properties`, `CHARACTER_REGISTRY.json` | `2,337` | Lossless Java `ObjectOutputStream` (`0xACED 0x0005`) conversion of all `2,292` `Leader_GameData` files (`2,198` historical human leaders converted to synchronized anime characters preserving trailing stage disambiguators `.` / `,` / `'` and `sImage`/`sTag`/`sCivs` handles; `94` collective councils/anarchies/interregnums and `3` 0-byte placeholders + `Age_of_Civilizations` index preserved), `636` person-named factions updated in `civilizations/Bundle.properties` (`5,302` lines; `30` vanilla `Bundle_<lang>.properties` preserved), `477` TNO event localization strings converted in `game/languages/Bundle.properties` (`L1..L1626` + `L1691`, preserving Super Event quotes & vanilla AoH2 UI keys), `8` symbolic spirit icons + `spirits/Bundle.properties` audited clean, expanding `CHARACTER_REGISTRY.json` to `3,588` globally synchronized character mappings. |



## Post-v1.1 LeadersIMG Restoration Audit

- Restored **91** visually verified original `leadersIMG` PNGs byte-for-byte from `e5be4c9b` (`LeadersIMG added`): **67** warm/muted anime classifier false negatives, **11** general/advisor or sibling-stage continuity overrides, and **13** non-human emblems or cartoon/meme Easter eggs.
- Examples include `becker.png`, `inada.png`, `hoxha.png`, `pokryshkin.png`, `muller.png` / `muller2.png`, `thatcher2.png`, `bird.png`, `khural.png`, `cnt.png`, `marcel.png`, `kirby.png`, and `true.png`.
- Historical-photo conversions and blank silhouette placeholders remain unchanged. This correction is limited to leader image files; general/advisor assets and `CHARACTER_REGISTRY.json` assignments were not altered.
- Verified each restored file against the original Git blob from `e5be4c9b` after copying.
