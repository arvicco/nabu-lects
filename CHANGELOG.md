# Changelog

## Unreleased

(nothing yet)

## v1.8.0 — 2027-01-02

Fifty-six dated waves cut as one release, from the Africa package
(2026-10-13) through Hindi and Urdu with the Hindustani ladder
(2027-01-02): the epigraphic, Aegean, Italic, Iron Age Hebrew and
Palaeohispanic anchors; the Baltic, Finnic, Uralic, Sámi, Turkic,
Nordic, Albanian, Pacific, Mayan, Quechuan and Uto-Aztecan nodes;
the language isolates and small families; reconstruction nodes for
the Wiktionary proto-language dictionaries; the whole-ladder rule
(docs/schema.md) and the rungs it called for; and thirteen scripts.
Census against v1.7.0: anchors 228 → 572 (92 of the new ones
families), stages 125 → 316 (78 of the new ones reconstructed),
varieties 22 → 80, orthographies 2 → 3, scripts 28 → 41, codemap
rows 154 → 436, parent edges 199 → 492. Additive under the v1.0.0
contract: no identifier removed or renamed, no `mode` changed, no
codemap row retargeted; thirty-six parent edges refined onto newly
minted intermediate nodes with every earlier ancestor still in the
chain, and xgn given its first parent. The stage te:cls, minted and
recast as the variety te/cls inside this span, was never in a tagged
release.

- 2027-01-02, Hindi and Urdu with the Hindustani ladder. New
  families inc-cen Central Indo-Aryan (under inc; no Glottocode, the
  trees' scopes differ) and inc-hiw Western Hindi (west2812) with the
  attested stage inc-hiw:old Old Hindi [1200, 1500], the Hindavi of
  the Delhi Sultanate (Wiktionary inc-ohi). New family inc-hnd
  Hindustani (hind1270; Wiktionary inc-hnd) from inc-hiw:old, the
  common lineage whose two written standards are the new anchors hi
  Hindi (hind1269) [1800, open] and ur Urdu (urdu1245) [1700, open]
  — the no → nb/nn shape, not sr/hr, because the premodern record is
  one lineage under shared names. ur gains ur:cls Classical Urdu
  (Rekhta) [1700, 1900]. New anchor dcc Dakhini [1350, open] from
  inc-hnd, the literary language of the Deccan sultanates and the
  living speech of the Deccan. Notes rest on Masica (1991), Rai, A
  House Divided (1984), Faruqi, Early Urdu Literary Culture and
  History (2001), and Shackle and Snell, Hindi and Urdu since 1800
  (1990), and state the Hindi–Urdu division as contested. bra is
  re-parented from inc onto inc-hiw. Minted for Platts's Dictionary
  of Urdū, Classical Hindī, and English (1884), which carried a bare
  urd. Codemap: hin → hi, urd → ur, inc-ohi → inc-hiw:old, hi-mid →
  inc-hnd (Wiktionary modules read 2027-01-02). Not minted: an
  Apabhraṃśa node (Wiktionary inc-apa, inc-asa); Eastern Hindi and
  Old Awadhi (awa keeps its inc edge: Glottolog files Eastern Hindi
  outside its Central zone); stages inside modern Hindi or Urdu;
  Bundeli, Haryanvi and Kanauji. Census: anchors 566 → 572, stages
  314 → 316, codemap rows 432 → 436.

- 2027-01-02, Friulian, Lombard and Ligurian with their medieval
  stages, and the Gallo-Italic family. New family roa-git Gallo-Italic
  (gall1279; Wiktionary roa-git) under roa, the flat Romance edge. New
  anchors lmo Lombard (lomb1257) and lij Ligurian (ligu1248) under
  roa-git, with lmo:old Old Lombard [1200, 1500] (Bonvesin da la Riva;
  Barsegapè's Sermone, 1274; Contini's editions) and lij:old Old
  Ligurian [1190, 1500] (Raimbaut de Vaqueiras's contrasto, before
  1194; the Anonimo Genovese, 1283–84 to after 1311; Toso 1999). New
  anchor fur Friulian (friu1240) under roa with fur:old Old Friulian
  [1150, 1500] (the 13th–15th-c. records of Cividale, Udine and
  Gemona; Piruç myò doç inculurit, c. 1380; Joppi 1878; Vicario's
  Documenti friulani delle origini). Rhaeto-Romance is not minted:
  Ascoli's unity (1873) has been disputed since Battisti, Glottolog
  5.4 files Friulian under Italian Romance, and no held source
  reconstructs the group; the fur note records both readings. Minted
  for Italian Wikisource's medieval pages in the three languages
  (29 Friulian, 14 Lombard, 94 Genoese), which carry bare codes
  today; the etymology desk already holds all three. Codemap:
  Wiktionary's etymology-only fur-old, lmo-old and lij-old onto the
  new stages (Module:etymology_languages/data, read 2027-01-02). Not
  minted: Piedmontese and Emilian-Romagnol (no consumer); a stage of
  Italian after it:old. Census: anchors 562 → 566, stages 311 → 314,
  codemap rows 429 → 432.

- 2027-01-02, the Danish ladder completed. New stage da:early Early
  Modern Danish [1525, 1700], ord 20: ældre nydansk, the written
  Danish of the Reformation and of the Danish–Norwegian union's
  chancery (Christiern Pedersen; the Bible of Christian III, 1550),
  opened at Brøndum-Nielsen's 1525 close of Old Danish so that it
  meets da:old with no gap and closed at the conventional 1700 start
  of yngre nydansk, the bare anchor's open end. Minted for the
  Diplomatarium Norvegicum, whose letters dated wholly after 1525
  (some 4,900 of 19,113) include the Danish letters of Norway, and
  for Kalkar's dictionary of Danish 1300–1700. New stage da:run
  Runic Danish [800, 1100], ord 5: runedansk, Brøndum-Nielsen's
  first sub-period, the sv:run shape — the ladder's missing lowest
  rung, minted ahead of a consumer that tags Danish inscriptions
  apart from non. da gains its Glottocode (dani1285) and an anchor
  note naming the ladder; the da:old band note points to da:run.
  Census: stages 309 → 311.

- 2027-01-01, the Karaim ladder and varieties. New stage kdr:mid
  Middle Karaim [1648, 1917], ord 20: the Hebrew-script Karaim of the
  manuscript age, above all the Bible translations, from the oldest
  known manuscript (JSul.III.02, 1648–1687) to the 1917 close the
  Uppsala Middle Turkic database sets for Middle Turkic under Russian
  control, after Németh, Middle Western Karaim (2020); the upper seam
  is the database's and stays approximate. New varieties kdr/east,
  kdr/nw and kdr/sw (Eastern, North-Western and South-Western
  Karaim), the labels the same database gives each text; no IANA
  variant subtags exist for them, so the tags are the registry's own.
  The kdr anchor note, which held the stage and the varieties back
  until a consumer tagged them, now names both. Minted for the
  database's twelve Karaim Bible texts of 1648–c. 1900. Census:
  stages 308 → 309, varieties 77 → 80.

- 2026-12-30, cher Cherokee added to the scripts table: ISO 15924
  Cher (445), Unicode U+13A0–13FF with the small letters of Unicode
  8.0 (U+AB70–ABBF, U+13F8–13FD). Minted for the Cherokee New
  Testament of 1860, the first text held in the syllabary; the chr
  anchor already names the script.

- 2026-12-28, the Telugu ladder's band overlap mended, Second Temple
  Hebrew, and Law French. Telugu: te:cls Classical Telugu, a stage
  banded [1000, 1850] that overlapped both te:old [575, 1100] and
  te:mid [1100, 1600], becomes the register variety te/cls with no
  band (the egy/trad, akk/lit and zho/lit shape: a literary register
  beside a chronological ladder), so the period stages run
  consecutively on Krishnamurti's grid and a dated kāvya text
  composes both axes as te:mid/cls. BREAKING for consumers that claim
  te:cls: the id is now te/cls. Notes on te, te:old, te:mid and
  te/cls rewritten to match. Hebrew: new stage heb:sec Second Temple
  Hebrew [-539, 135], ord 5 (Ben Sira, the non-biblical Dead Sea
  Scrolls, coin legends, ossuaries and the Judean Desert documents;
  the late biblical books stay on hbo), after Sáenz-Badillos (1993)
  and Qimron (1986); heb gains an anchor note naming the ladder, and
  heb:rab and heb:med gain notes saying why they stay unbanded.
  Anglo-Norman: new stage xno:law Law French [1485, 1733], ord 10,
  the technical language of English law from the printed Year Books
  to the Proceedings in Courts of Justice Act (in force 1733), after
  Baker, Manual of Law French; the xno band widens from [1066, 1500]
  to [1066, 1733] to contain it. Census: stages 307 → 308, varieties
  76 → 77.

- 2026-12-28, codemap ukr → uk: the 639-2/3 spelling of the
  two-letter Ukrainian anchor (the rus → ru shape), for Ukrainian
  translations held under ukr. Census: codemap rows 428 → 429.

- 2026-12-28, reconstruction nodes for thirty Wiktionary proto codes,
  the Wiktionary Occitan dialect codes, Jain Māhārāṣṭrī, the Hittite
  stage bands and the Egyptian ladder's notes. Codes read on
  Wiktionary's Module:families/data, Module:languages/data and
  Module:etymology_languages/data and on Glottolog 5.4 on 2026-12-28;
  each reconstruction note names the source Wiktionary's entries cite.
  Proto stages on existing anchors: sel:pro Proto-Selkup, urj-mdv:pro
  Proto-Mordvinic, chm:pro Proto-Mari, mns:pro Proto-Mansi, ine-ana:pro
  Proto-Anatolian (ine-ana gains anat1257), phi:pro Proto-Philippine,
  cmc:pro Proto-Chamic (cmc gains cham1330 and a note). New families,
  each with its pro stage: hyx Armenian (arme1241; xcl re-parented
  from ine), iir-nur Nuristani (nuri1243), trk-cmn Common Turkic
  (comm1245; otk and trk-kip re-parented from trk) and trk-ogz Oghuz
  (oghu1243; ota re-parented from trk), xsc Scythian, xsc-skw
  Saka-Wakhi (saka1303) and xsc-sak Saka (saka1298; kho and xtq
  re-parented from ira:pro), xsc-sar Sarmatian (os re-parented from
  ira), map-ata Atayalic (atay1246), poz-mcm Malayo-Chamic (mala1554;
  poz-mly and cmc re-parented from poz), poz-msa Malayo-Sumbawan,
  poz-cet Central-Eastern Malayo-Polynesian, bnt-ngu Nguni (ngun1276),
  mkh-ban Bahnaric (bahn1264), mkh-kat Katuic (katu1271), mkh-pal
  Palaungic (pala1352), tbq-kuk Kuki-Chin (kuki1246), iro-nor North
  Iroquoian (nort2947), dra-sdo South Dravidian I (sout3138; ta, ml,
  kn and dra-tkt re-parented from dra-sou), hmx Hmong-Mien (hmon1336,
  a root), alv-yrd Yoruboid (yoru1244), tai-swe Southwestern Tai
  (sout3184; th re-parented from tai); new anchor dru Rukai (ruka1240)
  with dru:pro. Disputed groupings get a node for their reconstruction
  and no member edges: xsc (Saka-Wakhi and Sarmatian parent ira),
  poz-msa (poz-mcm parents poz) and poz-cet (pqe keeps poz). dra-sou is
  read in Krishnamurti's wide sense, SD I and SD II, the scope of its
  own crosswalk dra-sou-pro and of Glottolog sout3133; dra-tel and
  dra-gki re-parented from dra onto it. Variety: pmh/jain Jain
  Māhārāṣṭrī, a register. Bands: hit:old [-1650, -1500], hit:mid
  [-1500, -1350], hit:neo [-1350, -1180] (hit gains hitt1242);
  egy:late closes at -650 to share its seam with egy:dem. Notes: egy
  (egyp1246) and its old, mid, late and dem stages. Codemap: the thirty
  -pro codes onto the new pro stages; oc-pro (Provençal, not a
  reconstruction), oc-gas, oc-lan, oc-auv, oc-lim, oc-viv and oc-ara
  onto the Occitan varieties; pmh-Latn → pmh~latn. Not minted: egy-Egyd
  stays out of the codemap (an artifact-script tag, the standing rule);
  Pazand needs nothing (pal/pazand exists; paz is Pankararú). Census:
  anchors 539 → 562, stages 277 → 307, varieties 75 → 76, codemap rows
  390 → 428.

- 2026-12-27, Classical Mandaic completed, the Neo-Mandaic rung, and
  the Occitan ladder's notes. Codes read on Glottolog (Macro-Mandaic
  mand1468, Occitanic occi1240) on 2026-12-27. Completed: myz Classical
  Mandaic gains its glottocode (clas1253), band [300, null] and a note
  on the lead rolls, incantation bowls, canonical books and the
  manuscripts from 1560 on; pro Old Occitan gains its glottocode
  (oldp1253) and a note on its attestation from the 10th-c. charters to
  the 15th c. (its band unchanged); oc Occitan gains its glottocode
  (occi1239), band [1500, null] and a note recording that the field
  names no middle stage, so the ladder runs pro → oc. New anchor: mid
  Neo-Mandaic (nucl1706) under myz [1650, null], the spoken Mandaic of
  Ahvaz and Khorramshahr (Glottolog sets the two side by side under
  Macro-Mandaic; the edge is the ladder's, stated in the note). Checked
  and left as they stand: the Newar ladder nwc → nwx → new, ca:old Old
  Catalan, ta:old and ta:mid, xcl → axm → hy. No codemap row for
  Mandaic in Latin transliteration: no consumer emits a myz-Latn code.
  Census: anchors 538 → 539, stages 277, codemap rows 390.

- 2026-12-26, nodes for Wiktionary dictionary shelves of ancient and
  medieval languages, two Semitic family nodes, the Phrygian ladder,
  Zhang-Zhung and the Indo-Aryan edge of Sanskrit. Codes read on
  Wiktionary's Module:languages/data/exceptional,
  Module:etymology_languages/data and Module:families/data and on
  Glottolog on 2026-12-26. New anchors: mxi Mozarabic (moza1249) under
  roa [900, 1300]; xld Lydian (lydi1241) under ine-ana [-700, -200];
  cel-gau Gaulish under cel [-300, 500], the common node of xtg
  Transalpine and xcg Cisalpine Gaulish (both re-parented from cel onto
  it; Wiktionary carries them as etymology-only varieties of cel-gau,
  Glottolog keeps no Gaulish node and is recorded); sem-can Canaanite
  (cana1267, kind family) under sem, with phn, hbo and obm re-parented
  from sem onto it; sem-amm Ammonite under sem-can [-850, -550];
  sem-osa Old South Arabian (sayh1236, kind family) under sem, with xsa
  and inm re-parented from sem onto it; xzh Zhang-Zhung (zhan1239)
  under tbq [700, 1000]. Stages: xpg:old Old Phrygian [-800, -330],
  xpg:mid Middle Phrygian [-330, -100] and xpg:neo New Phrygian
  [50, 300], on Obrador-Cursach (2020). san re-parented from iir:pro
  onto inc:pro, the Indo-Aryan common ancestor. Codemap: sem-srb →
  sem-osa (Wiktionary's single Old South Arabian language code does
  not separate its four languages, so it claims the family, not
  Sabaic). Not minted: Qatabanic (xqt) and Hadramitic (xhd), Edomite,
  the Wiktionary intermediate families sem-wes, sem-cen and sem-nwe,
  bands for the Sanskrit stages. Census: anchors 531 → 538, stages
  274 → 277, codemap rows 389 → 390.

- 2026-12-26, reconstruction nodes for twelve Wiktionary proto-language
  dictionaries, and the ladders of Portuguese, Aramaic, Mon, Odia,
  Tagalog, Dhivehi and Cherokee. Codes read on Wiktionary's
  Module:families/data, Module:languages/data and
  Module:etymology_languages/data on 2026-12-26; every node carries its
  classification, its reconstruction basis or attestation and its
  sources. Proto stages on existing families: grk:pro Proto-Hellenic,
  tai:pro Proto-Tai, tup-gua:pro Proto-Tupi-Guarani and kca:pro
  Proto-Khanty (the tup-gua and kca notes that left them unminted are
  rewritten). New families, each with its pro stage: ine-toc Tocharian
  (xto and txb re-parented from ine onto it), sit-bdi Bodish (otb
  re-parented from tbq onto it) and sit-nas Naish, both under tbq with
  Burmo-Qiangic and Naic in prose (the tbq-lob precedent); poz-mly
  Malayic (omy and ms re-parented from poz onto it; Malayo-Chamic and
  Malayo-Sumbawan in prose); bnt-sab Sabaki (sw re-parented from bnt
  onto it); omq-mxt Mixtec under omq; xnd Na-Dene (a root; Dene-Yeniseian
  in prose) with ath Athabaskan under it; nai-mus Muskogean; iro
  Iroquoian with iro:pro and chr Cherokee (cher1273), one rung, the
  written record beginning with Sequoyah's syllabary. gmy Mycenaean
  Greek is re-parented from ine onto grk. Ladders: pt:mid Middle
  Portuguese [1400, 1550] and pt:cls Classical Portuguese [1550, 1800]
  on Cintra's periodization as Castro gives it, the 1400 seam with
  roa-opt kept; arc:late Late Aramaic [200, 700] on Fitzmyer's
  periodization, the period of jpa, sam, syc and tmr (Glottolog's Late
  Palestinian Aramaic is its western half); mnw Mon (monn1252) under
  omx, with mnw:mid Middle Mon [1250, 1600] (omx gains oldm1242); or
  Odia (oriy1255) under inc with or:old Old Odia [900, 1300] and or:mid
  Middle Odia [1300, 1850]; phi Philippine under poz and tl Tagalog
  (taga1270) with tl:old Old Tagalog [900, 1571] and tl:cls Classical
  Tagalog [1571, 1898]; dv:old Old Dhivehi [1100, 1700], the language of
  the lōmāfānu. Codemap: the thirteen Wiktionary -pro codes onto the new
  pro stages; mkh-mmn → mnw:mid, inc-oor → or:old, inc-mor → or:mid,
  tl-old → tl:old, tl-cls → tl:cls, dv-old → dv:old; ory, ori → or and
  tgl → tl. Not minted: Proto-Philippine (phi-pro), the intermediate
  families Wiktionary places above the new ones (Naic, Burmo-Qiangic,
  Malayo-Chamic, Malayo-Sumbawan, Northeast Coast Bantu, Mixtecan, Be-Tai,
  Kra-Dai, Eastern Indo-Aryan), the Early and Late Middle sub-phases of
  Odia, Filipino (fil). Census: anchors 516 → 531, stages 252 → 274,
  codemap rows 367 → 389.

- 2026-12-25, whole ladders for the languages of newly held colonial
  American, Punic, Libyan, Venetian and Burmese texts, and the
  whole-ladder rule. The rule joins docs/schema.md as its editorial
  rules: a language carried at any stage carries its whole historic
  ladder, each rung banded, noted and parented. Codes read on the SIL
  tables, Glottolog and Wiktionary's language, family and etymology
  modules on 2026-12-25. Quechuan: qwe (quec1387) with qwe:pro
  Proto-Quechua; qwc Classical Quechua (clas1251) [1560, 1824], the
  colonial written language of the Third Council norm, for a
  colonial-documents edition's 31 Quechua records (Huarochirí
  manuscript, sermons, vocabularies, independence proclamations); quz
  Cusco Quechua (cusc1236) from qwc, the modern rung on Mannheim's
  (1991) reading of the Cuzco-based norm's descent — Glottolog's flat
  placement is recorded. Mayan: quc K'iche' (kich1262), cak Kaqchikel
  (kaqc1270) and yua Yucatec Maya (yuca1254), each with a colonial
  stage (quc:col [1540, 1821], cak:col [1540, 1821], yua:col [1545,
  1821]) and the modern language as the bare anchor's open end — for
  the Popol Wuj, the Annals of the Kaqchikels and the Maya Chronicles.
  Punic: xpu:cla Classical Punic [-600, -146] and xpu:neo Neo-Punic
  [-146, 450], the Friedrich–Röllig and Jongeling division at the fall
  of Carthage, for Jongeling's Neo-Punic inscriptions and the
  Tripolitanian Neo-Punic textparts; Latino-Punic composes as
  xpu:neo~latn (the existing xpu-Latn row), not a rung; phn and xpu
  gain bands, Glottocodes and notes. Berber: ber (berb1260) with
  ber:pro, and nxm Numidian (numi1241) [-200, 300] under it for the
  Libyan lines of the bilinguals — Glottolog's unclassified and
  Wiktionary's bare-afa readings recorded. Venetian: vec (vene1258)
  with vec:old Old Venetian [1200, 1500] (Stussi; Tomasin), for two
  medieval Venetian manuscripts of a handwritten-text-recognition
  set. Burmese: obr gains its band [1035, 1555]; my gains my:mid
  Middle Burmese [1555, 1752] and my:mod Modern Burmese [1752, open]
  — Herbert & Milner's and Wheatley's three periods, seams on the
  fall of Ava and the founding of Konbaung, the split the Burmese
  Wikisource's period categories follow. Tupi-Guarani: gug Paraguayan
  Guaraní (para1311) from gn:old, the descent gn's notes named; yrl
  Nheengatu (nhen1239) from tpn with yrl:lga Língua Geral Amazônica
  [1616, 1850]; the variety tpn/lgp Língua Geral Paulista. Nahuatl:
  nci's note now states why its ladder is one rung (no single modern
  continuation; Lockhart's stages are contact stages). Codemap:
  qwe-pro, ber-pro, vec-old, tpw-lga, tpw-lgp onto their nodes.
  Not minted: modern Nahuatl languages as nci's continuation; Ayacucho
  Quechua, Achi, Tz'utujil, Lacandon and the other sisters; Phoenician
  period stages (its divisions are dialects); Lockhart's stages;
  separate Old/Classical sub-periods of qwc; qu/que rows (ISO's
  macrolanguage and Wiktionary's merged qu name different things).
  Census: anchors 505 → 516, stages 241 → 252, varieties 74 → 75,
  codemap rows 362 → 367.

- 2026-12-25, nodes held sources need, and two corrections. Each
  node carries its classification, attestation and sources; codes read
  on the SIL tables, Glottolog and Wiktionary on 2026-12-25.
  Kanbun: zho/kanbun, Literary Chinese as written in Japan, kind
  recension (the Church Slavonic shape: a regional written tradition of
  the lit register, which it entails) — for the critical text of the
  Engishiki (927); junkanbun and hentai kanbun fold here, kundoku
  readings and senmyōgaki text are Japanese. Church Slavonic: chu/cze,
  the Czech (Bohemian) recension (ISO 639-2/B spelling, beside cro) —
  for the Prague Glagolitic Fragments; the Kiev Folia stay canonical.
  Old Khmer: okz:pre Pre-Angkorian [611, 802] and okz:ang Angkorian
  [802, 1431], the split of Jenner's two dictionaries (Pacific
  Linguistics 597–598, 2009; 4,420 and 5,011 entries held) and of the
  DHARMA Khmer inscriptions. Gāndhārī: pgd (Glottolog gand1259,
  Wiktionary pgd) under the Prakrit collective, band [-250, 400] — for
  235 Gāndhārī source words in a Late Han transcription dataset; the pra
  note that left it unminted is rewritten. Bavarian: gmh/bair and
  de/bair, the Bavarian-Austrian dialect of Middle High German and of
  Early New High German (continuing goh/bair; composing de:early/bair) —
  for the Bavarian manuscripts of a medieval transcription set; ISO bar
  stays the modern dialect group, no codemap row. Middle Hungarian
  (hu:mid, minted 2026-12-23): its corpus line now names the two
  collections that stage onto it. Codemap: ota-Syrc → ota~syrc and
  tr-Syrc → tr~syrc, Turkish Garshuni before and after the 1928
  alphabet law (the ara-Syrc shape). Corrections: (1) the Old/Middle
  French seam moves from 1400 to 1330 — fro [842, 1330], frm [1330,
  1600] — on the Dictionnaire du Moyen Français's 1330–1500,
  Marchello-Nizia (1979, 1997), Zink (1990) and Guiraud (1972); the
  1400 was the ISO 639-2 reference name's gloss, which no periodization
  of the language uses, so Froissart, Machaut's Prise d'Alexandrie and
  the Perceforest now date into frm; frm gains a note. (2) The Iranian
  anchors ave, peo, xpr, kho, xtq, sog, xbc and xco are re-parented
  from iir:pro to ira:pro: they were wired before the Iranian family
  node existed and skipped its common ancestor; the xpr, xco and ira
  notes are corrected. Not done: Indo-Aryan's san still hangs from
  iir:pro beside the inc node — the same shape, left for a review of
  the Indic edges; Korean hanmun and Vietnamese Hán văn stay on zho/lit
  (no consumer separates them).

- 2026-12-24, held codes without nodes: Late Cornish, Turkish, the
  Lechitic remnants, Koryak, the Nivkh dialects, four proto-languages,
  Algic, Warao, and the small families and isolates of northern Peru.
  Each node is needed by text, wordlists or etymology lines held or
  queued today; the counts are the consumers' own census of that day.
  ISO 639-3 codes read on the SIL tables, Glottolog classifications on
  glottolog.org and Wiktionary codes on Module:languages,
  Module:families and Module:etymology_languages, all 2026-12-24.
  Cornish: kw:late Late Cornish [1575, 1800] (George 1993; Wmffre
  1998), for the Late Cornish pieces of a Cornish Wikisource cone
  (Lhuyd, John of Chyannor, Bodinar, Pryce); oco, cnx and kw, bare
  until now, gain bands, Glottocodes (oldc1252, midd1380, corn1251)
  and notes on their records. Turkish: tr (parent ota, Glottolog
  nucl1301), the language after the 1928 alphabet law — 21,715
  Wiktionary etymology lines and the Turkish and Turkish Garshuni
  items of a Syriac manuscript catalogue, Ottoman-period Garshuni
  staying ota with the script on the ~ axis. Lechitic: pox Polabian
  (pola1255) and the Wiktionary family zlw-pom Pomeranian with csb
  Kashubian (kash1274) and zlw-slv Slovincian (slov1270, which ISO
  folds into csb and Glottolog files as a Kashubian dialect) — two
  queued Wiktionary shelves and 6,185 reflex lines; the zlw-lch note
  that left Pomeranian unminted is rewritten. Chukotkan: kpy Koryak
  (kory1246) under qfa-chk, 1,414 reflexes in the Chukchee-Koryak
  base. Nivkh: the varieties niv/amur Amur (amur1242), niv/sakh East
  Sakhalin (east2373) and niv/schm Schmidt, the North Sakhalin dialect
  (nort2750), the three dialects a glossed Nivkh corpus names (Amur
  21 texts, Sakhalin 11, Schmidt 2); South Sakhalin stays prose.
  Proto stages: afa:pro Proto-Afroasiatic, sem:pro Proto-Semitic and
  aav:pro Proto-Austroasiatic, with notes and Glottocodes on the three
  family nodes (afro1255, semi1276, aust1305) — 1,064 Proto-Semitic,
  483 Proto-Austroasiatic and Proto-Mon-Khmer and 65
  Proto-Afroasiatic etymology lines. Algic: aql Algic (algi1248) and
  alg Algonquian (algo1257) with alg:pro Proto-Algonquian. wba Warao
  (wara1303), an isolate, for 67 descendant lines of its Dutch loans.
  Northern Peru (a comparative wordlist of 34 doculects, Ugarte et
  al.): the families awd Arawakan (with awd:pro) and, on Wiktionary's
  family codes, sai-bor Boran (with sai-bor:pro, Seifart and
  Echeverri's Proto Bora-Muinane), sai-cah Cahuapanan, sai-jiv
  Chicham, sai-wit Huitotoan, sai-pey Peba-Yaguan, sai-tyu Ticuna-Yuri
  and sai-zap Zaparoan; their members ame, rgr, boa, bmr, jeb, cbt,
  acu, hub, jiv, agr, oca, hto, huu, hux, sai-coe, sai-and, yad, yme,
  sai-peb, tca, sai-yri, anb, zro, iqu, arl; and the isolates ura
  Urarina, omu Omurano, ash Aewa (Tequiraca), caz Canichana, auc
  Waorani, cbu Candoshi-Shapra, myr Muniche, trr Taushiro and hib
  Hibito, every proposed wider link prose. Purépecha: the tsz anchor
  is re-read as the whole language (ISO's tsz and pua, Wiktionary's
  pua), its crosswalk re-pointed from pure1242 to Tarascan tara1323.
  Codemap: tur → tr; se → sme; pua → tsz; de-ear → de:early; afa-pro,
  sem-pro, aav-pro, alg-pro, awd-pro, sai-bor-pro onto their stages,
  and mkh-pro → aav:pro (Mon-Khmer is not a clade; Wiktionary is
  merging the two codes). Not minted, no consumer: Zuni, Natchez,
  Cholón, Alutor, South Sakhalin Nivkh, the Oghuz family node, a
  Western Highland Purépecha variety, Proto-Algic, a Proto-West-Semitic
  node and ISO 639-5 sai, which is a geographic collection, not a
  clade. Not minted on the evidence: a Quranic Arabic node — the held
  Quran texts are the canonical readings, whose vocalization is the
  Classical Arabic of the reading traditions (van Putten 2022), so
  ara:cla is their lect.

- 2026-12-23, Baltic German. Five German newspapers of Riga and Libau
  (1802–1939; 56,999 issues, about 1.2 million passages, all coded
  de) are the German of the Baltic provinces, not German at large,
  and need a node that tells them apart. Variety: de/balt Baltic
  German (Baltendeutsch), kind dialect — the High German of the
  German-speaking population of Estland, Livland and Kurland from
  the 16th–17th-c. shift off Middle Low German to the resettlement
  of 1939–41, with its Latvian, Estonian, Swedish, Polish and Russian
  contact vocabulary; Kiparsky's reading (1936) of a regional
  colloquial High German rather than a dialect is recorded in the
  note, as are the Low German substrate (prose, the single-parent
  rule) and the reference works (Hupel, Gutzeit, Mitzka, Kiparsky,
  Masing). It composes with the stages (de:new/balt). No Glottocode
  and no ISO 639 code exist; Wiktionary's etymology-only de-bal
  (parent de) is the crosswalk, read on 2026-12-23. Codemap: de-bal →
  de/balt.

- 2026-12-23, the missing rungs of staged ladders. A held language that
  the registry stages now carries its whole historic ladder, each rung
  with its band, its periodization and its crosswalks, ahead of any
  consumer; an audit of the ladders against Glottolog's period nodes
  and the registry's own notes named the gaps. Codes and Glottocodes
  read on iso639-3.sil.org, glottolog.org and Wiktionary's language
  modules on 2026-12-23. Stages: egy:arc Archaic Egyptian [-3200,
  -2600] (Allen 2013; Glottolog arch1248); cop:old Old Coptic [100,
  400] (Orlandi 1986; Glottolog oldc1247, wikt cop-old), struck from
  the cop note's unminted list; ban:old Old Balinese [882, 1050], the
  inscriptions of Goris's Prasasti Bali; te:mid Middle Telugu [1100,
  1600] (Krishnamurti); sga:arch Archaic Irish [600, 700] (McCone
  1996, Stifter 2006; Glottolog arch1247), with a note on sga naming
  Glottolog's Early Irish ladder; mr:mid Middle Marathi [1350, 1800];
  ca:old Old Catalan [1080, 1500] (wikt roa-oca, Glottolog oldc1251);
  os:old Old Ossetic (Alanic) [100, 1300], iso oos, Glottolog
  oldo1234 — Glottolog's Ossetic holds exactly Old and Modern
  Ossetic, so the period is a stage of os, not an anchor; zho:lhan
  Late Han Chinese [25, 220] (Coblin 1983, Schuessler 2009; Glottolog
  late1251); ota:mid Middle Ottoman [1500, 1839] and ota:new New
  Ottoman [1839, 1928] (Kerslake; the Tanzimat seam). Anchor: fia
  Nobiin (nobi1240) from onw, the descent Old Nubian's note and
  Wiktionary state; Glottolog's sister reading is recorded in the
  note. The notes of ban, te, mr, ca, os, ota and onw that called
  these rungs deliberately unminted are rewritten. Codemap: oos, xln,
  oos-ear, oos-lat → os:old; cop-old → cop:old; roa-oca → ca:old.
  Already minted the same day: ghc Classical Gaelic, nwx Middle Newar,
  fi:emod Early Modern Finnish. Not minted, as not periods of the
  language: Old East and Old West Norse (dialect divisions of non),
  Runiform Old Turkic (Glottolog's node for what otk already is),
  Ancient Gaulish (Glottolog's split of xtg from a modern revival),
  Early Goidelic (the unattested pre-ogham reach of Goidelic) and Old
  Sabellic (Glottolog's group of Sabine, South Picene and
  Pre-Samnite, sisters of Oscan and Umbrian; its qhr is a local-use
  code, not an ISO 639-3 language).

- 2026-12-23, the Uralic family at branch grain, and the historic
  ladders of Finnish, Estonian and Hungarian. Text, dictionary and
  treebank collections for some thirty Uralic languages with no node
  (folk poetry, field-recording corpora, the 1821 Erzya New Testament,
  the Old Permic records, the Old Hungarian letters and Middle
  Hungarian Bibles) need codes before they are loaded. Every ISO 639-3
  code and Glottocode was read on iso639-3.sil.org and glottolog.org
  on 2026-12-23. Finnic: olo Livvi, lud Ludian, vep Veps, izh Ingrian,
  vot Votic, liv Livonian (all from urj-fin, the flat reading), fit
  Meänkieli and fkv Kven (from fi — Wiktionary's ancestor, Glottolog's
  Nuclear Finnish), and South Estonian as the variety et/vro (iso vro;
  ISO's est macrolanguage = ekk + vro; the shape et's note had fixed —
  Glottolog's primary-branch reading is recorded in the note). Sámi:
  smn Inari, sms Skolt, sjd Kildin, sje Pite, sju Ume, sia Akkala, sjk
  Kemi, sjt Ter, each from smi (Glottolog's West/East grouping as
  prose). Mordvin: the family urj-mdv (mord1256) with myv Erzya and mdf
  Moksha. Mari: chm, ISO's macrolanguage, as the anchor over mhr Meadow
  and mrj Hill Mari (the no/nb/nn shape). Permic: the family urj-prm
  (perm1256) with the stage urj-prm:pro Proto-Permic (wikt
  urj-prm-pro); udm Udmurt; kv Komi (639-2/3 kom aliases here) over kpv
  Komi-Zyrian and koi Komi-Permyak, with the stage kv:old Old Permic
  (Old Komi), band [1372, 1700] from Stephen of Perm's alphabet, wikt
  urj-koo. Ob-Ugric: kca Khanty and mns Mansi from urj directly like
  hu, each the ISO language for its whole cluster with Wiktionary's
  members as varieties (kca/nor, kca/eas, kca/sou; mns/nor, mns/cen,
  mns/sou) and the cluster Glottocode (khan1279, mans1269). Samoyedic:
  the family syd (ISO 639-5, samo1298) with syd:pro Proto-Samoyedic
  (wikt syd-pro); yrk Nenets with the varieties yrk/tun Tundra and
  yrk/for Forest Nenets (Glottolog fore1274; no ISO code); the family
  syd-ene Enets with enf Forest and enh Tundra Enets; nio Nganasan; sel
  Selkup with sel/nor, sel/cen, sel/sou; xas Kamas; mtm Mator. Stages:
  fi:early Early Finnish (varhaissuomi, before 1540) and fi:emod Early
  Modern Finnish [1810, 1880]; et:early Old Estonian, the pre-literary
  13th-c. record [1200, 1520]; hu:mid Middle Hungarian [1526, 1772] and
  hu:new New Hungarian [1772, 1920]; hu:old gains iso ohu. Codemap: kom
  → kv, vro → et/vro, urj-koo → kv:old, fiu → urj, the ten Wiktionary
  member codes onto their varieties, urj-prm-pro and syd-pro onto their
  stages. Left unminted, each named in its note: the Proto-Mordvinic,
  Proto-Mari, Proto-Khanty and Proto-Mansi rungs, Komi-Yazva, Yurats,
  and any Finno-Ugric, Ugric or Northern/Southern Samoyedic node.

- 2026-12-23, language isolates and small families, the Ryukyuan,
  Khitan and Jurchen nodes, and the historical ladders of Gaelic,
  Newar, Croatian and Manchu. Codes verified that day on the SIL code
  tables, glottolog.org and Wiktionary's language and family modules.
  Isolates and small families (an isolate is a parentless anchor):
  Yeniseian members ket Ket, yug Yugh, zko Kott (now with Assan),
  xrn Arin, xpm Pumpokol under qfa-yen; the family qfa-yuk Yukaghir
  (yuka1259) with yux Kolyma and ykg Tundra Yukaghir; niv Nivkh
  (crosswalk nivk1234, the node over ISO niv's whole scope); ain Ainu
  (ainu1252) with the variety ain/sak Sakhalin Ainu; ckt Chukchi under
  qfa-chk; bsk Burushaski; kgg Kusunda; tjm Timucua; tsz Purépecha;
  the family sai-ara Araucanian with arn Mapudungun; hai Haida (the
  macrolanguage, the gn shape) with hdn Northern and hax Southern
  Haida; kut Ktunaxa (Kutenai; ISO's reference name since 2026-04-15);
  aqp Atakapa; tun Tunica; ctm Chitimacha. Yugh's code stays yug, as
  the Yeniseian note already wrote it: ISO 639-3 retired yuu into yug
  in 2014. Ryukyuan: the families jpx-ryu Ryukyuan (with jpx-ryu:pro
  Proto-Ryukyuan) and jpx-nry Northern Ryukyuan, and ryu Okinawan
  with the stage ryu:old Old Okinawan [1500, 1700], the language of
  the Omoro Sōshi. Khitan: zkt [920, 1200] under the new family
  qfa-xgs Serbi-Mongolic (Glottolog's Mongolic-Khitan), which also
  takes xgn Mongolic, a root until now. Jurchen: juc [1119, 1526] under
  the new family tuw-jrc Jurchenic (Manchu-Jurchen); mnc Manchu moves
  from tuw to tuw-jrc, gains its Glottocode (manc1252) and the stages
  mnc:old Old Manchu [1599, 1632] (the undotted script) and mnc:cls
  Classical Manchu [1632, 1912]; its band opens at 1599. Gaelic: ghc
  Classical Gaelic (Early Modern Irish; ISO's Hiberno-Scottish Gaelic)
  [1200, 1700] between mga and the modern languages; ga and gd are
  re-wired from mga to ghc, gv stays on mga. Newar: nwx Middle Newar
  [1500, 1769] between nwc and new, the ISO and Wiktionary chain; nwc
  narrows to [1100, 1500] (Old or Early Classical Newar), new is
  re-wired to nwx and gains its Glottocode (newa1246). Croatian: the
  stage hr:old Old Croatian (no band) and the variety hr/kaj, the
  Kajkavian literary language (ISO kjv). Middle Persian: the variety
  pal/pazand, Pazand, Middle Persian in Avestan letters (spelled out
  because paz is ISO's Pankararú; no codemap row). Bantu: bnt:pro
  Proto-Bantu. Codemap: kjv → hr/kaj, yuu → yug, xss → zko, ain-sak →
  ain/sak, bnt-pro → bnt:pro, jpx-ryu-pro → jpx-ryu:pro. Proto-Semitic,
  Proto-Afroasiatic, Proto-Austroasiatic and an Algonquian family node
  are left for a consumer that holds their data. Consumers: the held
  Gaelic books (three Scottish prints of 1631–1659 and Bedell's Irish
  Bible, 43,410 passages on gla and iri, which a consumer reassigns to
  ghc by date); the Diachronic Annotated Corpus of Newar (four texts of
  the 12th–19th c., 977 passages on nwc, assigned to nwc and nwx by
  their dates); the Pazand blocks of the CAB Linguistic Corpus (held
  on pal); the Khitan small-script texts and the Omoro Sōshi on
  multilingual Wikisource; the Jurchen glossary of the Huayi yiyu;
  two transcriptions of the Old Manchu archives; glossed texts of
  Kolyma Yukaghir and Nivkh; Lexibank sets for Ainu and Kusunda;
  Wiktionary shelves for Ket, Tundra Yukaghir, Ainu, Mapudungun, Nivkh
  and Proto-Bantu and Proto-Ryukyuan; and the first records of these
  languages in public-domain scans (Castrén's Ket and Kott, Jochelson's
  Yukaghir, Batchelor's and Dobrotvorsky's Ainu, Leitner's
  Burushaski, Pareja's Timucua, Gilberti's Purépecha, Valdivia's
  Mapudungun, Swanton's Haida and Gulf texts, Boas's Kutenai).

- 2026-12-21, ties from ISO 639-3 historical codes to held nodes, Old
  Serbian, and Malay's Glottocode. A consumer measuring its holdings
  against ISO 639-3's 215 historical languages read several of them as
  absent although their text is held under a broader code. Hittite:
  the stages hit:old Old Hittite (iso oht), hit:mid Middle Hittite
  (htx) and hit:neo New Hittite (nei — ISO's 'Neo-Hittite', the
  Hittitological stage, not the Iron Age Luwian states), minted
  without bands because the handbooks draw the seams differently and
  no held source dates its texts by stage; the anchor note's
  'deliberately stage-less' clause is retired. Aramaic: arc:old Old
  Aramaic (oar), band [null, -700] from ISO's reference name, the start
  left open; Deir ʿAlla stays unclaimed. Middle Persian: the variety
  pal/man Manichaean Middle Persian (xmn, kind sociolect — one
  language, a community's own script and spelling). Codemap: oht →
  hit:old, htx → hit:mid, nei → hit:neo, oar → arc:old, xmn → pal/man,
  and omn → lab (ISO's Minoan onto the Linear A anchor, which already
  names the language and carries Glottolog's Minoan). Consumers: 462,661
  held Hittite passages (TLHdig, the Hittite glossed corpus, CDLI); the
  Old Aramaic royal inscriptions and weights in Oracc and the Corpus
  Inscriptionum Semiticarum, held on bare arc; TITUS's edition of
  Boyce's Manichaean Reader (209 Middle Persian texts, 1,425 passages,
  held on bare pal); the Linear A corpus SigLA (787 inscriptions).
  Serbian: sr:old Old Serbian, the vernacular-based language of the
  medieval charters beside Serbian-recension Church Slavonic, minted
  without a band; consumer: the Universal Dependencies Old Serbian
  treebank (the eight oldest charters, late 12th to early 13th c.).
  Malay: the ms Glottocode corrected from mala1479, which Glottolog
  now names Central Malay (zlm), to stan1306 Standard Malay (zsm).

- 2026-12-20, Tigrinya, Tigre, and Standard Malay's code. tir
  Tigrinya (Glottolog tigr1271) and tig Tigre (tigr1270), both parent
  sem beside gez and amh: North Ethio-Semitic carries no ISO 639-5
  code and is not a Glottolog node, so it stays prose, and neither
  language descends from Geʿez. No bands and no stages. Codemap: zsm →
  ms (ISO 639-3 Standard Malay onto the macrolanguage anchor, the swh
  shape) and ti → tir (the 639-1 spelling). Consumers: the Beta
  maṣāḥǝft manuscript catalogue, whose records quote additions and
  notes in Tigrinya and Tigre (116 quoted units, skipped until now for
  want of a node), and 511 cognate-reflex lines coded zsm.

- 2026-12-18, the Palaeohispanic languages, Burmese, and a wave of
  code aliases. Palaeohispanic: xib Iberian (Glottolog iber1250) and
  txr Tartessian (tart1237), both unclassified and parentless; xce
  Celtiberian (celt1247; parent cel, beside the Gaulish anchors); xls
  Lusitanian (lusi1235; parent ine — Indo-European of disputed
  branch); xaq Aquitanian under the new family euq Vasconic (ISO
  639-5), which carries euq:pro Proto-Basque; eu Basque, parentless
  until now, takes the edge euq:pro. Aquitanian is an early form of
  Basque or a sister of its ancestor, so the family node carries the
  relation and no edge runs between the two. Continental Celtic (a
  geographical term) and Hispano-Celtic (cel-his, one member with
  text) stay prose. Consumers: the LatinNow release holds 137
  Iberian, 101 Celtiberian, 7 Tartessian and 4 Lusitanian
  inscriptions in transliteration; nothing is held under xaq, which
  is minted ahead of its material. Burmese: my (nucl1310; parent
  obr), with the families tbq-lob Lolo-Burmese (lolo1265; parent tbq;
  stage tbq-lob:pro) and tbq-brm Burmish (burm1266; parent tbq-lob);
  obr Old Burmese is re-wired from tbq to tbq-brm and gains its
  Glottocode (oldb1235). Burmo-Qiangic is contested and stays prose.
  Consumers: 989 etymology lines under my and 371 under mya; no
  Burmese text is held. Codemap aliases: swh → sw; per → fa; mao →
  mi; may → ms; bo, tib → bod; chi → zho; mya, bur → my; and the
  reconstruction rows tbq-lob-pro and euq-pro. Script-suffix rows,
  each byte-checked against the held text: jav-Java → jv~java,
  lat-Grek → lat~grek, mal-Latn → ml~latn, sin-Latn → si~latn,
  fra-Latn → fr~latn. grc-Cprt is left out — the text held under it
  is a transliteration, not Cypriot-syllabary characters — and so are
  the und- tags. The orv/novg note now records that a consumer rule
  assigns the variety by findspot.

- 2026-12-12, nodes for a wave of Wiktionary-derived dictionaries.
  Uto-Aztecan: the family azc (Glottolog utoa1244) with azc:pro
  Proto-Uto-Aztecan; the Nahuan family azc-nah (azte1234; parent azc)
  with azc-nah:pro Proto-Nahuan; nci Classical Nahuatl [1521, 1700]
  (clas1250; parent azc-nah). Southern Uto-Aztecan, Corachol-Aztecan
  and Central Nahuatl carry no ISO 639-5 or Wiktionary code and stay
  prose (the myn shape). Brythonic: the family cel-bry (bryt1239;
  parent cel) with cel-bry:pro Proto-Brythonic; owl, oco and obt
  re-wired from cel:pro to cel-bry:pro. Insular Celtic (cel-ins) is
  contested against Gallo-Brittonic and the Goidelic line already
  hangs on cel:pro, so it stays prose; Western and Southwestern
  Brythonic likewise. Slovak: sk (slov1269; parent zlw) with the
  stage sk:old Old Slovak [1000, 1787]. Sanskrit: the register
  san/bhs Buddhist Hybrid Sanskrit. Codemap: zlw-osk → sk:old;
  zle-ort, zle-mbe, zle-muk → orv:ruth; slk, slo → sk; vsn, sa-rig,
  sa-bra → san:ved; sa-epi → san:epi; cls → san:cla; sa-bhs →
  san/bhs; nah → azc-nah; and the reconstruction rows cel-bry-pro,
  urj-fin-pro, smi-pro, azc-pro, azc-nah-pro, plus myn-pro and
  sqj-pro, whose stages were minted without them. Consumers: the
  Wiktionary dictionaries of Classical Nahuatl, Proto-Brythonic, Old
  Slovak, Old Ruthenian, Proto-Finnic and Proto-Samic, and Edgerton's
  Buddhist Hybrid Sanskrit dictionary.

- 2026-12-11, the first Mayan nodes and Manx, for three consumers.
  Mayan: the family myn (Glottolog maya1287) with the reconstructed
  stage myn:pro Proto-Mayan; emy Epigraphic Mayan [-300, 1600]
  (epig1241; parent myn); myn-chl Ch'olti' [1600, 1700] (chol1283;
  the Wiktionary code, parent emy — the stage after the inscriptions'
  language); kek Q'eqchi' (kekc1242; parent myn). No Mayan branch
  (Huastecan, Yucatecan, Cholan-Tzeltalan, Kanjobalan-Chujean,
  Quichean-Mamean) has an ISO 639-5 or Wiktionary code, so none is
  minted — the classification is the prose of the myn note, the
  Oto-Manguean shape — and the other modern languages stay unminted
  until a consumer holds their text. Consumers: Kaufman's Preliminary
  Mayan Etymological Dictionary (3,034 cognate sets, 609 headed by a
  proto-Mayan reconstruction) and the WOLD Q'eqchi' vocabulary, whose
  kek was bare. Manx: gv (manx1243; parent mga beside ga and gd; no
  stages), codemap glv → gv; consumer: the Manx texts collection
  (some 440 works before 1930).

- 2026-12-11, for the birchbark letters: orv/novg Old Novgorodian, a
  dialect variety of Old East Slavic (Zaliznyak's древненовгородский
  диалект; no Glottolog languoid below oldr1238; no rule assigns it
  yet), and krl Karelian (kare1335; parent urj-fin), whose first
  witness is birchbark letter 292, the oldest written Finnic.

- 2026-12-10, the two Norwegian written standards, for the first
  consumers holding Norwegian text later than the Reformation: nb
  Norwegian Bokmål [1814, open] (Glottolog norw1259) with the stages
  nb:dano Dano-Norwegian [1814, 1907] and nb:riks Riksmål [1907, 1938],
  and nn Norwegian Nynorsk [1853, open] (norw1262) with nn:land
  Landsmål [1853, 1929]. Both are child anchors of the Norwegian
  macro-anchor; the bands are the dated public acts of each standard
  (the separation of 1814, the reforms of 1907 and 1938; Aasen's
  specimens of 1853, the renaming of 1929). Bokmål's descent from the
  Danish written norm stays prose in the notes, never an edge. Codemap:
  nob → nb, nno → nn, and da-no → nb:dano (the tag Henrik Ibsens
  skrifter gives Ibsen's language). Consumers: Henrik Ibsens skrifter
  and the Bokselskap editions. The no note drops its "unminted until a
  consumer" clause. The alternative considered — Dano-Norwegian as a
  variety of Danish (da/no) — was not taken: it would file Ibsen under
  Danish and leave the Riksmål and Bokmål texts that continue the same
  written tradition on a different anchor.

- 2026-12-08, the Nordic wave for three new consumers: fao Faroese
  [1298, open] (parent non, Glottolog faro1244; no stages — the
  medieval fragments and the modern standard do not make one ladder;
  codemap fo → fao, the is → isl shape; consumer: the Faroese Parsed
  Historical Corpus); no:mid Middle Norwegian [1350, 1525]
  (mellomnorsk, the Black Death to the Reformation, adjacent to
  no:old; consumer: the Norwegian charters of the Swedish register
  SDHK); and sv:late Late Modern Swedish [1732, 1900] (yngre
  nysvenska, Dalin's Argus to the turn of the century, adjacent to
  sv:early; consumer: Språkbanken's 18th-century texts). The no:old
  and sv:early notes drop their "unminted until a consumer" clauses.

- 2026-11-30, the Coptic dialects, for the Kyprianos ritual-texts
  database and Coptic SCRIPTORIUM, whose documents name their dialect
  but had only Sahidic and Bohairic to land on: cop/akh Akhmimic (A,
  akhm1237), cop/lyc Lycopolitan (L, formerly A2 / Subakhmimic,
  lyco1237), cop/oxy Mesokemic (M, Middle Egyptian / Oxyrhynchite,
  oxyr1237) and cop/fay Fayyumic (F, fayy1237; minted at the group's
  grain, V and W included). The classification follows Kasser's six
  dialect groups and the Coptic Encyclopedia's dialect articles
  (Kasser, Nagel, Schenke, 1991). Each note names its region, period
  and principal witnesses: the Akhmimic Minor Prophets and Proverbs;
  the Medinet Madi Manichaica, the London John and Nag Hammadi
  I/X/XI; Codices Scheide and Glazier and the Mudil Psalter; F4/F5.
  The cop anchor gains its glottocode (copt1239) and a note on the
  classification. The thin cop/sah and cop/boh notes are rewritten to
  the same standard (Shisha-Halevy's articles) with their glottocodes.
  The varieties carry Wiktionary's etymology-only codes (cop-sah …
  cop-oxy), mapped in codemap.yml the grc-att way. The minor idioms
  (H, P, i, G, K, Old Coptic), the subdialect sigla and mixed-feature
  texts stay bare cop.

- 2026-11-29, the oldest West Germanic stages and dialects, for the
  Referenzkorpus Altdeutsch and the York-Toronto-Helsinki Parsed
  Corpus of Old English Prose, whose texts sat on bare goh and ang
  though each names its dialect and period. **Old High German:**
  goh:late Late Old High German [950, 1070] (Spätalthochdeutsch,
  Roelcke 1995; Notker Labeo to the Early Middle High German turn —
  early and 'normal' OHG stay the bare anchor) and six dialect
  varieties after Braune–Heidermanns and Sonderegger: goh/alem
  Alemannic, goh/bair Bavarian, goh/ofrk East Franconian,
  goh/rhfrk Rhine Franconian, goh/srhfrk South Rhine Franconian,
  goh/mfrk Middle Franconian, each note naming its monuments (Tatian,
  Otfrid, Isidor, Notker, Muspilli …); the Upper / Middle German
  grouping stays prose. **Old English:** ang:o1 [450, 850], ang:o2
  [850, 950], ang:o3 [950, 1050] and ang:o4 [1050, 1150] — the
  Helsinki Corpus sub-periods, composition date as the claim, the
  enm:m1–m4 shape — and the dialect varieties ang/wsax West Saxon,
  ang/kent Kentish, ang/angl Anglian, ang/merc Mercian and ang/nhum
  Northumbrian (Campbell 1959, Hogg 1992; the Helsinki codes WS, K,
  A, AM, AN). Glottocodes and researched notes on goh, osx and odt;
  the odt note now carries the Wachtendonck Psalms and their
  classification as Old Low Franconian over a Middle Franconian
  layer (van Helten 1902, Cowan 1957, Quak 1981). docs/schema.md
  states the shared-seam convention for stage bands: a claim dated
  exactly on a seam year lies in both closed bands and is decided by
  neither. No codemap rows: the corpora's dialect and period labels
  are collection vocabulary, not standard codes.

- 2026-11-27, the Turkic wave for the Middle Turkic manuscript and
  Cuman sources: the Kipchak family node trk-kip (Wiktionary code,
  Glottolog kipc1239; parent trk, the Common Turkic intermediate kept
  as prose) and its Ponto-Caspian subgroup trk-kcu Kipchak-Cuman
  (west1472); qwm Cuman (Kipchak) [1245, 1700] (parent trk-kip — the
  code's scope reaches Mamluk and Armeno-Kipchak beyond trk-kcu; the
  Codex Cumanicus, Kuun 1880, its consuming edition); kdr Karaim
  [1648, open] (parent trk-kcu; the Middle/Modern Karaim divide kept
  as prose, its close drawn differently across the literature, so no
  stage); zkh Khwarezmian Turkic [1250, 1400] (parent xqa, the
  Karakhanid→Chagatai transitional norm — chg's edge refined from xqa
  to zkh, the walk unchanged above it); and ota:old Old Anatolian
  Turkish [1200, 1500] with the codemap row trk-oat → ota:old (the
  ohu → hu:old shape; the ota anchor band opens at 1200 to cover it).
  The otk and oui notes now carry their attestation: the dated Orkhon
  stelae (Tonyukuk c. 716–726, Kül Tigin 732, Bilge Kagan 735), the
  Yenisei epitaphs, the Uppsala runiform database, and the Frankfurt
  VATEC corpus.

- 2026-11-27, three nodes for the historical treebanks of Universal
  Dependencies 2.19: pra:aso Ashokan Prakrit [-268, -232] (the
  edicts as a dated stage of the Prakrit collective — several
  regional dialects, so no member code fits); sv:early Early Modern
  Swedish [1526, 1732] (äldre nysvenska, the 1526 New Testament to
  Dalin's Argus, adjacent to sv:old); and the uk orthography
  zhelekh (Zhelekhivka, the Galician phonetic spelling of
  1886-1920s). Each treebank sat on its bare anchor.

- 2026-11-26, the Middle English stages: enm:m1 [1150, 1250], enm:m2
  [1250, 1350], enm:m3 [1350, 1420] and enm:m4 [1420, 1500] — the
  Helsinki Corpus sub-periodization (Rissanen; Kytö's Manual 1991/96)
  that the Penn-Helsinki Parsed Corpus of Middle English adopted and
  the Parsed Corpus of Middle English Poetry carries (halving M1/M2
  into a/b bands, kept as consumer metadata). Minted for PCMEP, whose
  57 poems (c. 1150–1420) sat on bare enm though every file names its
  band. Composition date is the stage claim (the M23/M34 codes' first
  digit); 1100–1150 stays bare enm. Dialect varieties deliberately
  not minted (stated on the anchor).

- 2026-11-21, roro Rongorongo added to the scripts table: ISO 15924
  Roro (620), unencoded in Unicode, the undeciphered Easter Island
  glyph system (~26 inscribed objects, Barthel sigla). Minted for
  the artifact-script field of the CEIPP transliteration corpus
  (Barthel numeric codes, surface ~latn), whose codes-only ingest
  was granted 2026-11-18; the rap anchor's existing note already
  carries the language-attribution caveat.

- 2026-11-16, the Hebrew-wave anchors: jrb Judeo-Arabic (parent ara;
  the ISO 639-3 macrolanguage, deliberately unsplit across its
  regional varieties; Blau 1999, Hary 1992) for the Princeton Geniza
  documentary corpus (4,068 of 7,669 edition documents tagged
  Judaeo-Arabic, censused at adoption), and smp Samaritan Hebrew
  (parent hbo, glottocode sama1313; Ben-Hayyim 2000, Tal & Florentin
  2010/2024, Schorch editio maior) for the CACCHT Samaritan
  Pentateuch Text-Fabric edition (5 books / 114,891 words). Bare
  anchors, no stages; ISO smp is Samaritan HEBREW — sam (Samaritan
  Aramaic) stays an unminted candidate.

- 2026-11-14, the jav-Java row repaired out of the universal map: the
  post-rebuild byte guard measured the consuming collection's jv~java
  claim 100% Latin (the held Javanese-Wikisource pages are
  transliterations), so the row violated the script-suffix suite's
  surface-honest rule — it joins egy-Egyd in the deviant
  artifact-claim class, handled per-collection on the consumer side.
  sun-Java stays: its claim was not contradicted by the same guard.

- 2026-11-13, the big registry sitting: the full accrued lect-scope
  agenda plus a library-wide census of unanchored codes (document,
  dictionary-shelf and reflex grain, each volume dated in its node's
  note). **Ancient epigraphic anchors:** xrr Raetic (parentless
  beside ett, the Tyrsenian prose discipline; 112 TIR documents),
  cms Messapic (parent ine, its own branch; 591 ceipom documents),
  xmr Meroitic (parentless, Rilly's NES case as prose; 13
  elephantine documents), xcr Carian + xlc Lycian (ine-ana, the
  Luwic company). **amh** Amharic (parent sem beside gez — not a
  gez descendant; 365 held manuscripts). **hu** Hungarian (parent
  urj; stages hu:anc ősmagyar [–, 896] reconstructed and hu:old
  ómagyar [896, 1526] wikt ohu, after Kiss & Pusztai). **ota**
  Ottoman Turkish [1299, 1928] (parent trk, Oghuz — deliberately
  NOT under otk; the largest unanchored historical code in the etym
  layer, 8,556 reflex lines). **Historical Romance/Germanic/
  Iranian:** xno Anglo-Norman, pcd Picard, nrf Norman (all parent
  fro), dlm Dalmatian [1300, 1898], srd Sardinian (both parent
  roa), frk Frankish (parent gmw:pro beside odt), nrn Norn
  [850, 1850] (parent non), xco Chorasmian [-100, 1400] (parent
  iir:pro beside sog/kho/xbc). **The comparative-dictionary
  protos:** map:pro Proto-Austronesian and poz:pro
  Proto-Malayo-Polynesian (Blust's ACD levels; the subgroup-proto
  depth RULING recorded on poz:pro — upstream's internal skeleton,
  PWMP/PCEMP-grade, stays display-only), sio Siouan family +
  sio:pro Proto-Siouan (Rankin et al. 2015; the registry's first
  American family node). **The Micronesian daughters** the
  mcd/tlopo shelves lean on: chk, woe, puw, cal, gil, mah
  (poz-mic), yap (poz-oce, placement disputed), pau (poz,
  non-Oceanic), niu (poz-pol, Tongic); the dialect-chain long tail
  stays bare by the modern-variety design. **Re-band:** dum Middle
  Dutch [1050, 1350] → [1050, 1500] (the handbook convention; 14 of
  15 held dum titles sat outside the ISO band — a containment
  defect). **Note refreshes:** et/et:old (vakk live since
  2026-10-21). **Codemap:** the 639-1 mirror wave (la, sa, cu, zh,
  pi, he, km — tens of thousands of wiktextract reflex lines),
  hun → hu, ohu → hu:old, fry → fy, ell → el, the proto rows
  urj-pro/map-pro/poz-pro/sio-pro, and twelve byte-censused
  script-suffix rows (ara-Syrc Garshuni, kaw-Bali/ban-Bali/
  sas-Bali, jav-Java/sun-Java, ecy-Latn, hbo-Grek …); the deviant
  artifact-claim tags (egy-Egyd, -Ital-x-) stay per-collection per
  the standing rule. Author sigla (PIE, WOT, EAH, LAH) ruled
  collection knowledge — consumer-side overrides, never universal
  rows.

- 2026-11-13, the Dutch early-modern stage, minted by the lect-scope
  review after two Dutch print masses landed bare: **nl:early** Early
  Modern Dutch (Vroegnieuwnederlands), band [1500, 1700] by the
  handbook periodization (van der Wal & van Bree) — from the Middle
  Dutch ceiling to the post-Statenbijbel consolidation; carried with
  a line note on the nl anchor recording the odt → dum → nl descent
  and the ca.-1700 modern divide. First consumers: the 17th-century
  newspaper press (6,664 issues from 1618) and the early slice of the
  Dutch literature library (3,614 works), both staged by date-band
  inference on the consuming side.

- 2026-11-12, the Albanian package, pre-minted ahead of the TITUS Old
  Albanian intake (the proactive-review discipline): **sqj** Albanoid
  family node (parent ine; the branch name after Hyllested & Joseph
  2022 — the Illyrian hypothesis recorded as prose, never an edge)
  with the sqj-pro reconstruction rung; **sq** Albanian anchor
  (glottocode alba1267, band open from the 1462 baptismal formula;
  aln/als deliberately unmapped — the Gheg/Tosk claim rides the
  variety axis when content needs it); **sq:old** Old Albanian
  [1462, 1800] (the altalbanisch span of Schumacher & Matzinger;
  Buzuku 1555, Budi, Bardhi 1635, Bogdani 1685, Matrënga 1592).
  **Codemap:** sqi → sq (macrolanguage /T) and alb → sq (639-2/B
  bibliographic twin), joining the alias suite.

- 2026-11-08, the registry-scope review's Latin and Persian package.
  **fa:cls** widened to [1200, 1906]: the Constitutional Revolution
  (1324 AH) is the standard watershed of modern Persian literature
  (Kamshad; Balaÿ & Cuypers; Karimi-Hakkak) and verse held the classical
  norm through the Bazgasht-e adabi; the earlier Qajar prose reform is
  stated in the band_note. 9,517 held poems of 22 nineteenth-century
  poets and six 1854–1871 works fall inside. **lat**: the six stages'
  bands are unchanged; each now carries its philology and band
  justification (Palmer, Löfstedt, Norberg, Stotz, Mantello & Rigg,
  IJsewijn & Sacré), the med/ren seam stated as a period band over a
  15th-c. diglossia of styles, the Carolingian split recorded as the
  candidate seam. `wikt: la-cla` on lat:cla. **Codemap:** la-cla →
  lat:cla (84 held reflex rows), la-eme → lat:med (252), the
  Early Medieval label folding into its containing stage.

- 2026-11-08, the Sámi package and the MARC bibliographic aliases,
  aggregated onto the review PR (the one-mint-PR rule). **smi** Sámi
  family under urj (flat membership, West/East split in prose, the
  contested-intermediates discipline) with Proto-Samic (smi-pro);
  anchors **sme** North Sámi (the three orthographic eras — Leem,
  Rask–Stockfleth–Friis, the 1979 common orthography — in the note,
  no stages until a consumer needs them), **sma** South Sámi,
  **smj** Lule Sámi, each with its attestation line and census.
  **Codemap:** dut → nl, ice → isl, gre → el — the 639-2/B
  bibliographic spellings on the wel/fre/ger precedent; gre's row
  states the legacy-MARC caveat (ancient editions coded gre read grc
  at parse time where the consumer knows the era). Consumer: the
  Norwegian national library adapter (147 Sámi items censused
  2026-11-08; its catalogue codes Dutch, Icelandic and Greek in the
  bibliographic spellings).

- 2026-11-04, two stages from the recurring registry-scope review's
  held-content audit. de:new New High German [1650, 1900] (Scherer's
  Frühneuhochdeutsch ceiling at 1650 as carried by Besch/Wolf; capped
  at 1900 on the en:late precedent) — the held German text archive's
  4,916 dated post-1650 prints carried no stage at all; sv:run Runic
  Swedish [800, 1225] (runsvenska, Wessén's periodization; the Younger
  Futhark span, adjacent to sv:old) — 3,183 dated Viking-age Swedish
  rune inscriptions sat bare between gmq:run's 800 ceiling and
  fornsvenska's 1225 floor; taken as sv's earliest attested stage, the
  anchor note's east/west fork deliberately still unminted. Modern
  German and Swedish stay the bare anchors' open ends; no codemap rows
  needed. **Codemap:** jpn-Latn → jpn~latn (the Jesuit mission press
  prints — Feiqe no monogatari 1592, Esopo 1593, Contemptus Mundi 1596
  — whose printed surface is the Portuguese-based romanization itself;
  ~22.1k passages byte-censused at the consuming adapter's full parse).

- 2026-11-03, two pre-minted stages for the early-modern printing
  intake. en:late Late Modern English [1700, 1900] (the conventional
  tripartite cut — Görlach, Beal; the Cambridge History's 1776
  alternative stated) ahead of the early American and 18th-c. TCP
  collections whose imprints outrun en:early's 1700 ceiling; fr:cls
  Classical French [1600, 1789] (préclassique/classique conventions
  stated; frm's ISO ceiling makes 1600 the seam) onto the held French
  drama corpus — 1,267 of 1,939 plays stage by date-band inference —
  and the queued 1648–53 pamphlet corpus. Modern English and French
  stay the bare anchors' open ends; no codemap rows needed.

- 2026-11-02, the registry-scope review package (a census of the held
  catalog and the planned intake against the registry). **Stages:**
  fa:early Early New Persian [800, 1200] and fa:cls Classical Persian
  [1200, 1850] onto the 2.8M-passage Persian holding (Lazard/Paul
  banding, conventions stated; Wiktionary fa-cls mapped); ka:mid
  Middle Georgian [1100, 1800] ahead of its first calendared treebank;
  sco:old Older Scots [1375, 1700] on the DOST scope. **Anchors:**
  xeb Eblaite (ebla1238, the East Semitic branch question stated),
  sco Scots (scot1243), gd Scottish Gaelic (scot1245), lad Ladino
  (ladi1251, on its pre-expulsion Old Spanish parent), pt Portuguese
  (port1283, under Old Galician-Portuguese beside Galician).
  **Codemap:** the bibliographic/retired spellings wel, iri, gla,
  fre, por, ae; cmn onto the Sinitic anchor's open end; nine
  byte-censused script surfaces (tam/kan/tel/mar/awa/pka/bra-Latn,
  ron-Cyrl, msa-Arab). The Balinese-script label failed its byte
  census and stays per-collection; egy-Egyd stays out by the standing
  artifact-claim rule.

- 2026-11-02, Romanian. ro Romanian (roma1327) under roa, with the
  ro:old Old Romanian stage [1521, 1780] (Neacșu's letter to the
  Elementa linguae daco-romanae; the Cyrillic church-print literary
  language — Coresi, the Palia de la Orăștie, the Bălgrad New
  Testament, the 1688 Bucharest Bible, Dosoftei). Codemap ron and rum
  onto ro. The Eastern Romance siblings (rup, ruq, ruo) stay prose
  until a consumer holds one. Consumer: the 1688 Bucharest Bible
  (79 books / 36,312 verses, Romanian Cyrillic).

- 2026-11-02, the Pacific, Vietnamese–Tai, Mongolic, Tangut and
  Yiddish package. **Pacific:** twelve leaves — mi Māori (maor1246),
  haw Hawaiian (hawa1245), ty Tahitian (tahi1242), rar Rarotongan
  (raro1241), rap Rapa Nui (rapa1244) under poz-pep; sm Samoan
  (samo1305) under poz-pnp; to Tongan (tong1325) under poz-pol (Tongic
  in prose); fj Fijian (fiji1243) and rtm Rotuman (rotu1241) under
  poz-pcc; kos Kosraean (kosr1238) and pon Pohnpeian (pohn1238) under
  poz-mic; ch Chamorro (cham1312) directly under poz, the non-Oceanic
  primary branch. The spine they need, each with its proto stage: pqe
  Eastern Malayo-Polynesian (east2712; ISO 639-5, Blust 1978; CEMP
  contested, prose) > poz-oce Oceanic (ocea1241) > poz-pcc Central
  Pacific (cent2060, a linkage) > poz-pol Polynesian (poly1242) >
  poz-pnp Nuclear Polynesian (nucl1485) > poz-pep East Polynesian
  (east2449), and poz-mic Micronesian (micr1243) under Oceanic — the
  Wiktionary family codes, since ISO 639-5 stops at pqe; Central-Eastern
  Oceanic, Tokalau Fijian, Samoic-Outlier, Tahitic and Marquesic stay
  prose. **Vietnamese–Tai:** vi Vietnamese (viet1252) under the new
  mkh-vie Vietic family (viet1250, with Proto-Vietic; parented to aav,
  Mon-Khmer not being a clade), staged by date across the Nôm era —
  vi:old Old Vietnamese [1000, 1500] and vi:mid Middle Vietnamese
  [1500, 1850] (Maspero 1912; Nguyễn Tài Cẩn 1995), Modern the bare
  anchor's open end, Vietnamese-authored Literary Sinitic staying
  zho/lit; za Zhuang (the macrolanguage, crossing Northern and Central
  Tai; no glottocode stated) and tyz Tày (tayy1238), both under tai with
  the subgrouping in prose. **Mongolic:** cmg Classical Mongolian
  [1600, 1946] and xwo Written Oirat [1648, open], both under xng (Written
  Oirat follows the spoken Oirat lineage; its Classical model stays
  prose); xng gains its glottocode (midd1351). **Tangut:** txg
  (tang1334) under tbq, band [1036, 1502], the Qiangic vs West Gyalrongic
  question (Lai, Gong, Gates & Jacques 2020) carried in the note.
  **Yiddish:** yi under gmh, stages yi:old [1250, 1500], yi:mid
  [1500, 1700] and yi:mod [1700, open] (Weinreich), varieties yi/west and
  yi/east; the origin debate (Rhineland, Danube, East Middle German,
  Wexler's relexification) carried unsettled. Scripts: hani (the generic
  Han code, for Nôm and Sawndip), mong Mongolian, tang Tangut. Codemap:
  mri/smo/ton/tah/fij/cha → mi/sm/to/ty/fj/ch, vie → vi, zha → za,
  mkh-mvi → vi:mid, yid → yi, ydd → yi/east, yih → yi/west, and the
  eight new proto codes (pqe-pro … poz-mic-pro, mkh-vie-pro).
  Consumers: eBible's PD Pacific Bibles (haw1868 31,102 verses, cha1908,
  kos1928, pon1922) and the archive.org Pacific mission-press shelf
  (Grey 1853, the Māori, Samoan, Tongan, Fijian, Tahitian and
  Rarotongan Bibles); the kaikki Vietnamese (11,850 Han/Nôm character
  senses), Zhuang (815 entries with Sawndip forms) and Tày (150 character
  senses) extracts with Unihan's kZhuang; the DILA Pentaglot (1,071
  entries) and the PD Mongolic scan shelf; UD Tangut-MiCA and the
  Digital Wenhai (3,085 records); the Penn Parsed Corpus of Historical
  Yiddish (63 texts, 1478–1959). rap and rtm are minted ahead of an open
  text (censused 2026-11-02).

- 2026-10-30, the Italic minor-languages package. Eleven anchors for
  the lexicon-itant consumer's lexicons. xfa Faliscan (fali1291) under
  itc, Latino-Faliscan in prose, the autonomous-language vs
  Latin-dialect question carried (Bakkum 2009), band [−700, −150].
  xve Venetic (vene1257) under ine: its Italic membership is the
  majority view (Marinetti 2020; Glottolog) but contested (Hamp 1954;
  Meiser 2017's Italo-Venetic; Schrijver 2016), so the edge states
  only the uncontested level — the qda/xna discipline — band
  [−600, −50]. The Sabellic members under itc, on the osc/xum/sbv
  shape (no Sabellic node; the minor-dialect grouping stays prose):
  spx South Picene (sout2618, [−600, −300], Marinetti 1985), pgn
  Paelignian (pael1234, [−200, −1]), umc Marrucinian (marr1267,
  [−300, −100]), ims Marsian (mars1253, [−300, −150]), xvs Vestinian
  (vest1239, [−250, −100]), xvo Volscian (vols1237, [−300, −250], a
  single-monument language whose Umbrian reading is noted), xhr
  Hernican (hemi1234, no band — too thin). Local-use codes for the two
  varieties ISO leaves uncoded: qps Pre-Samnite (pres1240,
  [−600, −400]) and qcp Capenate (no glottocode, no band). The
  consumer's own tags for them (snt, xca) are unassigned ISO 639-3
  codes and are deliberately not adopted. No codemap rows: the nine
  ISO anchors resolve by identity. Consumer: Lexicon ItAnt (xve 85 ·
  xfa 75 · pgn 31 · spx 23 · umc 17 · xvo 10 · ims 9 · xvs 8 · snt 2 ·
  xhr 1 · xca 1 entries, censused 2026-10-29).
- 2026-10-29, the Deir ʿAlla anchor: qda, a local-use code (no ISO
  code; Glottolog's deir1238 retired with no forwarding languoid) for
  the Balaam plaster inscription's language, band [−850, −750] on the
  archaeological horizon. Parent states only the uncontested Semitic
  level; the Aramaic-vs-Canaanite-vs-own-branch dispute is carried in
  the note (Hoftijzer & van der Kooij 1976; Hackett 1984; Huehnergard;
  Beyer), deliberately unsettled — the xna/dmn discipline.
- 2026-10-27, the South Asian stages, Greek dialects and Catalan
  package. Stages: ta:old Old Tamil [−300, 700] (iso oty) and ta:mid
  Middle Tamil [700, 1600] (wikt ta-mid), the conventional grid of
  Zvelebil and Lehmann 1998, Modern Tamil left as the bare anchor's
  open end; te:old Old Telugu [575, 1100], Krishnamurti's epigraphic
  period before the te:cls kāvya register; mr:old Old Marathi
  [1000, 1350] (iso omr; Tulpule 1979, Master 1964). Prakrit members
  under pra: pmh Māhārāṣṭrī (maha1305) and psu Śaurasenī (saur1252)
  beside pka (Pischel 1900, Woolner 1928, Ollett 2017); Gāndhārī (pgd)
  stays unminted, no held text. grc varieties att / ion / dor / aeo —
  the literary dialect groups (Buck 1955), regional and orthogonal to
  the time-grid, the cyp precedent. ca Catalan (stan1289) under roa.
  Script: sinh Sinhala. Backfill: ofs Old Frisian gains its
  glottocode (oldf1241), band [1200, 1550] and a philology note
  (Anglo-Frisian in prose, the East/West manuscript split; Bremmer
  2009). Codemap: oty → ta:old, ta-mid → ta:mid, omr → mr:old,
  pra-mah → pmh, pra-sau → psu, pra-ard → pka, grc-att/ion/dor/aeo →
  the grc varieties, cat → ca. Consumers: tamilex and Project
  Madurai's classical Tamil, the dated Tamil and Telugu epigraphy
  (dharma-tamil, sii-clean), GRETIL's Jñāneśvarī, the prakrit-texts
  kāvya and the Wiktionary Prakrit/Indic descent rows (omr 930,
  pra-sau 99, pra-mah 72, pra-ard 20), the GLAUx treebank's dialect
  field (1,176 marked texts), CTILC (967 printed Catalan works), the
  Sinhala-script Pāli of tipitaka.lk, and an incoming lemmatized Old
  Frisian corpus (177 documents).

- 2026-10-22, the Iron Age Hebrew package. obm Moabite (moab1234)
  under sem — the Mesha Stele's language, closest to Hebrew within
  Canaanite (Garr 1985), a single-monument corpus. hbo gains its first
  stage: epi Epigraphic Hebrew (−1000 to −586, Gogel 1998), the Iron
  Age II inscriptional register (Arad, Lachish, Kuntillet Ajrud,
  Siloam, Ketef Hinnom, Mesad Hashavyahu) beside the bare biblical/
  Qumran literary default. Both censused from the ETCBC extrabiblical
  corpus (13 books / 1,800 verses; the Mesha book is obm's 39 lines).

- 2026-10-22, the Aegean package. lab Linear A (mino1236), the
  undeciphered language of palatial Crete, a parentless anchor on the
  ecy/xht no-classification discipline, with the sigla corpus censused
  (787 inscriptions). Scripts: lina Linear A, and the two sibling
  syllabic traditions its consumers already hold — linb Linear B (the
  gmy corpus) and cprt the Cypriot syllabary (the IG Cyprus fascicle) —
  so artifact-script claims across the Aegean family stop riding bare.

- 2026-10-21, the South Asian, Javanese–Sundanese, Welsh–Breton–Telugu
  and Caucasus package. South Asia: ml Malayalam (mala1464) under
  dra-sou beside ta and kn, and dv Dhivehi (dhiv1236) under inc beside
  si (the Insular node stays prose), both bare anchors. Nusantara: jv
  Javanese (java1254) under kaw and su Sundanese (sund1252) under osn,
  stage-less (Middle Javanese a named candidate). Stages on standing
  anchors: te:cls Classical Telugu [1000, 1850] — a register stage for
  the kāvya language from Nannaya to the 18th-c. prabandha, deliberately
  not te:old (Old Telugu is the pre-Nannaya epigraphic language, left
  for an epigraphic consumer) — and cy:emod Early Modern Welsh
  [1500, 1800] (wlm is its own node, so the period slices cy, the
  lt:old precedent). The Caucasus: the ccs-gzn Georgian-Zan family
  (geor1252, under ccs; stage pro, Wiktionary ccs-gzn-pro) with oge Old
  Georgian (oldg1234, band [430, 1100]) and ka Georgian (nucl1302) as
  SIBLINGS under it — separate ISO codes, the prg/chu shape, descent in
  prose both ways; no Middle Georgian stage (no consumer); os Ossetian
  (osse1243) directly under ira, Alanic (xln) left in prose with no
  node. Backfills: notes, bands and glottocodes for the bare Armenian
  ladder — xcl Classical Armenian (clas1249, [405, 1100]), axm Middle
  Armenian ([1100, 1700]), hy Armenian (nucl1235) — with the
  Proto-Armenian (hyx) re-parenting of xcl deferred and recorded in
  prose; a philology note and glottocode (bret1244) for br; glottocode
  kart1248 for ccs. Codemap: mal → ml, div → dv, jav → jv, sun → su,
  bre → br, kat/geo → ka, hye/arm → hy, oss → os (the alias suite),
  ccs-gzn-pro → ccs-gzn:pro. Scripts: java (Java), sund (Sund), bali
  (Bali), rjng (Rjng). Consumers: the Wiktionary Malayalam and Dhivehi
  dictionary shelves (11,505 and 2,047 entries) and GRETIL's
  Maṇipravāḷam Jyotsnikā (mal-Latn, quarantined without the node); the
  te-, cy-, jv-, su- and br-wikisource cones (classical Telugu prints
  1891–1930 → te:cls; Welsh original-orthography prints 1547–1800 →
  cy:emod; Javanese, Sundanese and Breton prints to 1900, measured
  jav-Java / sun-Java per page); UD Old Georgian GLC (151 sentences →
  oge) and UD Middle Armenian ArmTDP (27 sentences → axm); the kaikki
  Old Armenian, Middle Armenian, Old Georgian and Ossetian extracts
  (8,541 · 478 · 728 · 913 records); iip's 14 kat-coded Georgian
  inscriptions; the Balinese- and Rejang-script pages of the ban- and
  ms-wikisource shelves (the bali/rjng rows); and the Wiktionary
  descendant trees (hy 6,385 · ml 2,899 · ka 1,195 · axm 481 · oge 199
  · os 59 · dv 29 reflex rows) plus the kaikki etymon edges
  (ccs-gzn-pro 185 · ka 27 · oge 10), bare until now.

- 2026-10-21, the Baltic–Finnic–Basque package: the Baltic anchors
  under bat — lt Lithuanian (lith1251) with lt:old Old Lithuanian
  [1547, 1800] (Wiktionary olt), lv Latvian (latv1249) with lv:old Old
  Latvian [1500, 1800], and prg Old Prussian (prus1238, stage-less,
  band [1350, 1700]); the Uralic spine — the urj Uralic family
  (ural1272, parentless; stage pro) and the urj-fin Finnic family
  (finn1317, under urj per Glottolog's flat Uralic; stage pro) — with
  fi Finnish (finn1318) and fi:old Old Literary Finnish [1540, 1810]
  (Kotus' vanha kirjasuomi), et Estonian (esto1258) and et:old Old
  Written Estonian [1520, 1739]; and eu Basque (basq1248, parentless —
  the isolate; Aquitanian in prose) with eu:arch Archaic [1400, 1599],
  eu:old Old [1600, 1744] and eu:emod Early Modern Basque [1745, 1900]
  after the BIM/SAHCOBA periodization. Codemap: lit → lt, lav/lvs → lv,
  fin → fi, est/ekk → et, eus/baq → eu (the alias suite), olt → lt:old.
  Consumers: SENIE, the Corpus of Early Written Latvian (183 documents,
  1507–1800 → lv:old); VKS, the Corpus of Old Literary Finnish (134
  texts, 4.13M tokens, 1543–1810 → fi:old); BIM/SAHCOBA, the historical
  Basque corpus (15 works, 669k tokens, 1545–1782 → eu:arch/old/emod);
  and the Wiktionary descendant trees (lt 3,757 · lv 2,727 · fi 1,620 ·
  prg 1,152 · et 1,139 · olt 188 · eu 13 reflex rows, bare until now).
  Riding the same package: mr Marathi (mara1378) and si Sinhala
  (sinh1246) as bare anchors under inc, with mar → mr and sin → si
  aliases — the South Indian Inscriptions widening carries romanized
  Marathi and Sinhala records that quarantine without the nodes.

- 2026-10-20, chu:ncs — New Church Slavonic (Synodal) as a second
  stage under the Church Slavonic anchor (ord 20, band [1650, 2100]
  open at the modern end): the post-Nikonian liturgical standard,
  Russian-recension in origin but supra-regional by construction, so
  it rides the stage slot bare rather than a recension variety.
  Consumers: the SCAT hagiography corpus (18th-c. Northern Russian
  saints' lives, CC BY-SA 4.0) and the DIACU period scheme (Cassese
  et al. 2025), both of which label this period distinctly from
  post-canonical Church Slavonic. No codemap change (cu/chu already
  route to the anchor).

- 2026-10-19, the Korean ladder (after Lee & Ramsey, *A History of
  the Korean Language*, 2011): the oko Old Korean anchor under
  qfa-kor (Silla-centred, character-mediated attestation, band
  [300, 935]), the okm Middle Korean anchor under oko (midd1372)
  with stages okm:emk Early Middle Korean [918, 1391] and okm:lmk
  Late Middle Korean [1392, 1599], and the ko Korean anchor under
  okm (kore1280) with stages ko:emod Early Modern Korean
  [1600, 1893] and ko:mod Modern Korean [1894, open]; qfa-kor gains
  its verified Glottocode kore1284. Codemap: kor → ko (the 639-3
  alias suite). Consumers: the Open Korean Historical Corpus
  (58,366 Korean-language records; the 28,635 year-carrying ones
  fall 2,306 / 26,329 into emod / mod, matching the corpus's own
  Early Modern / Modern labels record for record) and the
  Korean Wikisource Yongbi ŏch'ŏn'ga (1447, okm:lmk).

- 2026-10-18, the epigraphic-belt package: the xpg Phrygian anchor
  (ine's child, the Graeco-Phrygian hypothesis stated per Glottolog
  grae1234; deliberately stage-less, the hit precedent), the ecy
  Eteocypriot anchor (unclassifiable, parentless per the Hattic
  discipline), the xna Ancient North Arabian anchor under sem (the
  classification dispute stated, not ruled) with four documentary
  varieties saf/his/dad/tay (Safaitic, Hismaic, Dadanitic,
  Taymanitic — parallel regional traditions, hence varieties), and
  the grc/cyp Arcadocypriot dialect variety (outside the hom/cla/koi
  time-grid). Consumers: the IG Cypriot syllabary fascicle (593
  records: grc/cyp + ecy), OCIANA (37,955 records: xna + varieties),
  UD_Phrygian-KUL (203 sentences: xpg). Widened same day with the
  OCIANA minor-script census: xsa Sabaic and inm Minaic as bare
  Sayhadic anchors under sem (no family code exists — the
  Aramaic-fan discipline).

- 2026-10-14, the Old Nubian package: the nub Nubian family node
  (deliberately parentless — the Nilo-Saharan/Eastern Sudanic
  placement stays a stated hypothesis, the dmn shape) and the onw
  Old Nubian anchor with its philology (medieval Nobadia/Makuria,
  ~8th–15th c. CE, Coptic-derived alphabet with three Meroitic
  signs, the Qasr Ibrim corpus; ancestor of Nobiin, unminted).
  Consumers: the Old Nubian UD treebank (CC BY-NC-SA 4.0 grant,
  124 sentences) and africa-pd object-language metadata.

- 2026-10-13, the Africa package (the Ajami wave): six family
  nodes — nic Niger–Congo (glottocode declined, the dispute
  stated), alv Atlantic–Congo, alv-fwo Fula–Wolof, bnt Bantu, cdc
  Chadic, dmn Mande (deliberately parentless: the Niger–Congo
  inclusion dispute stays stated, not ruled) — and five anchors
  with their Ajami philology: ha Hausa, wo Wolof, fuf Pular (the
  macrolanguage unminted until a consumer spells it), mnk
  Mandinka, sw Swahili. Codemap: hau → ha, wol → wo, swa → sw.
  Consumers: the bu-ajami manuscripts (80 items, four languages)
  and the africa-pd reference shelf.

## v1.7.0 — 2026-10-13: the autumn arc

Eleven waves cut as one release — the registry's largest growth
span, from the comparative-etymology wing (2026-09-26) through the
Tumshuqese anchor (2026-10-13): the Slavic, americas, Indic,
Southeast Asia + Gujarat and Punjabi packages, the dictionary-group
and StarLing branch-base wings, the Japanese classical ladder, the
Indo-Iranian comparative wing. Headings below keep each wave's own
record.

- 2026-10-13, Tumshuqese: the `xtq` anchor under iir:pro, band
  [600, 800] — Khotanese's northern Saka sibling, ~70 known pieces
  (Maue's provisional handlist). The standing no-consumer hold
  lifted: the consuming library's Tocharian B chain carries IOL
  Toch 162 (the Tumshuqese Araṇemijātaka) and IOL Toch 185 as its
  first xtq documents.
- 2026-10-12, the Punjabi package (the Gurmukhī scripture wave):
  `pa` Punjabi (panj1256) under inc with `pa:old` Old Punjabi
  (granthic) [1450, 1708] — the Sant Bhāṣā scriptural canon from
  Gurū Nānak's bāṇī to the canon's closure; the `guru` script row
  (Gurmukhi, ISO 15924 Guru). Codemap: pan → pa, plus the
  script-qualified bra-Guru → bra~guru and fas-Guru → fa~guru for
  the Braj and Persian layers held in Gurmukhī transcription.
  Consumer: the shabados line database (141,264 primary scripture
  lines; 127 section documents).
- 2026-10-12, the Southeast Asia + Gujarat package (the lontar and
  cone wave): `ban` Balinese (bali1278) and `sas` Sasak (sasa1249)
  under poz (Bali–Sasak–Sumbawa stays prose — no ISO branch code,
  the kaw precedent); `ms` Malay (mala1479) under poz with
  `ms:cls` Classical Malay [1300, 1900] for the Jawi manuscript
  tradition; `gu` Gujarati (guja1252) under inc; the `tai` family
  (ISO 639-5) minted with `th` Thai (thai1261). Codemap: the 639-3
  aliases guj → gu, msa → ms, tha → th; ban/sas ride the identity
  default. Consumers: the ban-wikisource lontar corpus (1,252
  manuscripts) and the gu/ms/th cones.

- 2026-10-11, the Indic package (the South Asia opening): `te` Telugu
  (telu1262, parent dra-tel) and `kn` Kannada (kann1255, parent
  dra-sou) minted with researched notes — Telugu attested from the
  Renati Chola grant (~575 CE), Kannada from Halmidi (~450) with
  `kn:old` [450, 1200] and `kn:mid` [1200, 1800] stages for the campū
  and dāsa corpora; `ta` re-parented dra → dra-sou (the family node
  arrived with the StarLing sdret mint) and its note grown to the
  DHARMA Tamil-country estate; `pka` Ardhamāgadhī minted under `pra`
  (the first member a consumer distinguishes — the Śvētāmbara canon's
  language; pmh/psu/pgd stay unminted). Codemap: the 639-3 aliases
  tam → ta, tel → te, kan → kn.

- 2026-10-11, the americas package: the registry's first American
  nodes. Families on standard codes only — `omq` Oto-Manguean (ISO
  639-5; otom1299) > `omq-zap` Zapotecan (Wiktionary; zapo1436), and
  `tup` Tupian (ISO 639-5; tupi1275) > `tup-gua` Tupi-Guarani
  (Wiktionary; tupi1276), both Wiktionary codes verified against
  Module:families 2026-10-11. The Glottolog-only intermediates
  (Eastern Otomanguean east2557, Popoloca-Zapotecan popo1292; Eastern
  Tupian, Maweti-Guarani, Aweti-Guarani, the Tupi-Guarani subgroups)
  carry no standard code and stay prose with their glottocodes. New
  anchors: `zap` Zapotec (the 639-2/3 macrolanguage, under omq-zap;
  zapo1437) with `zap:col` Colonial Valley Zapotec [1550, 1850];
  `tpn` Tupinambá (extinct, under tup-gua; tupi1273), anchor-banded
  [1549, 1760]; `gn` Guarani (the 639-1/2/3 macrolanguage, under
  tup-gua) with `gn:old` Old (Classical) Guaraní [1600, 1800]
  (Wiktionary gn-cls), whose note keeps Glottolog's descent nuance
  (oldp1258 is a dialect under Paraguayan Guaraní para1311 — the
  ancestor of the gug lineage, not of Mbyá or the Bolivian members).
  Codemap: grn → gn (macrolanguage alias), gn-cls → gn:old, and
  tpw → tpn (ISO retired tpw 'Tupí' as a duplicate of tpn, CR 2022-012,
  effective 2023-01-20; Wiktionary still spells the language tpw 'Old
  Tupi'). Use case: the consuming library's americas wave — the Ticha
  corpus of colonial Valley Zapotec (93 documents: Córdova's Arte and
  Vocabulario 1578, Agüero 1666, Levanto 1766, the Valley notarial
  manuscripts 1633–1832) and the two colonial UD treebanks,
  Tupinambá-TuDeT (Anchieta, Araújo, Figueira, the 1645 Camarão
  letters, Bettendorf; 581 sentences) and Guarani-OldTuDeT (Montoya
  1639–40, Restivo 1722–24; 59 sentences), whose lect claims had no
  registry nodes. Deliberately NOT minted or mapped:
  - `xzp` Ancient Zapotec gets no codemap row: an active individual
    historical code (CR 2006-065, adopted 2007-07-18; outside the zap
    macrolanguage; no Glottolog languoid) defined by its request as the
    language of the pre-Hispanic glyphic script, not the colonial
    alphabetic stage. A collection spelling 16th-c. Zapotec xzp (Ticha's
    Córdova header) folds it onto zap:col in its own override.
  - `gug` Paraguayan Guaraní: no anchor and no alias — one member of
    the macrolanguage; identity keeps it bare until a modern-Guarani
    consumer exists (it would then take gn:old as parent).
  - `qwc` Classical Quechua: ready for the next package, not minted
    without a consumer lane (the consuming library's Guaman Poma
    edition tags no language for its Quechua runs). Facts on file: ISO
    639-3 qwc is an active individual HISTORICAL code, a member of the
    que macrolanguage; Glottolog clas1251, directly under Quechuan
    quec1387; Wiktionary qwc under the family qwe (ISO 639-5 qwe
    Quechuan) — the family anchor would be minted with it.
  - The Língua Geral varieties (Paulista; Amazônica → Nheengatu yrl,
    Wiktionary tpw-lgp/tpw-lga) and the pro stages of omq, omq-zap,
    tup and tup-gua: no consumer and no held reconstruction corpus.

- 2026-10-10, the Slavic package: the West and South Slavic branch
  families `zlw` (West Slavic, under sla), `zlw-lch` (Lechitic, under
  zlw) and `zls` (South Slavic, under sla), with the existing `chu`
  (from sla:pro), `sl` and `bul` (from sla) re-wired onto `zls` by the
  most-specific-ancestor rule. New anchors: `pl` Polish (under
  zlw-lch) with `pl:old` [1136, 1500] and `pl:mid` [1500, 1780]
  (Klemensiewicz's staropolski/średniopolski); `cs` Czech (under zlw)
  with `cs:old` [1100, 1500] and `cs:mid` [1500, 1775]
  (Lamprecht/Šlosar/Bauer's staročeština/střední čeština); `sr`
  Serbian, `hr` Croatian and `mk` Macedonian (under zls). The
  Serbo-Croatian pair takes the pluricentric shape read off the `no`
  precedent from the other side: the standards are anchored, `hbs`/`sh`
  deliberately unminted. `chu` gains the `bul` recension (Middle
  Bulgarian, Wiktionary cu-bgm) and a documented recension convention:
  recensions ride the variety slot, combined with the post-canonical
  stage (`chu:csl/<recension>`); schema.md states it. Codemap: the
  alias suite pol/ces/cze/srp/hrv/mkd/mac, the Wiktionary stage codes
  zlw-opl/zlw-mpl/zlw-ocs/cs-ear (verified 2026-10-10), and
  cu-bgm → chu:csl/bul. Use case: the consuming library's Slavic
  wave — the KorBa Baroque corpus (850 Middle Polish texts,
  1601–1775), the Prague Bible (1488, Old Czech HTR ground truth), and
  the pl/cs/sr/hr/mk/bg Wikisource premodern cones, whose lect claims
  had no registry nodes; the bg-wikisource charters (Rila 1378, Zograf,
  …) carry a Serbian/Bulgarian recension grouping now addressable as
  chu:csl/srp and chu:csl/bul.

- 2026-10-07, the StarLing branch-base wing: pro stages on the
  existing trk/xgn/tuw anchors; six Northeast-Caucasian branch
  families + cau-nec itself (parent ccn with the NCED caveat) and
  cau-nwc; qfa-kor (Koreanic, deliberately parentless — the Altaic
  affiliation stays a data-layer claim) and sit-kir (Kiranti) with
  their singles (lbe, kjj, dus, kle, lif, ybi); and the Dravidian
  subtree (dra-sou/tkt/tel/cen/nor/gki/gon on Wiktionary codes,
  verified against Module:families 2026-10-07; dra-kki as structural
  parent; dra-kui + dra-pem COINED with Konda-Kui subgrouping per
  Krishnamurti 2003), plus anchors kfc and brh. Use case: the 28
  StarLing branch etymology bases (42,247 entries / 91,041 reflex
  rows) shelved by the consuming project's current phase.

- 2026-10-01, the Indo-Iranian comparative wing: `ira` (Iranian) and
  `inc-dar` (Dardic) family anchors under `iir`/`inc`, with `pro`
  stages on `ira`, `inc` and `inc-dar` (codemap: ira-pro, inc-pro,
  inc-dar-pro — Wiktionary-consistent). Use case: the StarLing IE
  package's LEXSTAT shelves — the iranet/indet/dardet etymology
  tables key proto-entries to these codes, and the iran/ind/dard
  wordlist shelves claim the branch codes. The Dardic node carries a
  deliberate caveat: an areal grouping per modern scholarship
  (Strand, Bashir), minted to record the StarLing claim, not to
  endorse the clade.

- 2026-09-29, the Japanese classical ladder: `jpn` grows the full
  historical staging — `emj` (Early Middle/Classical, Heian 794-1185:
  Kokinshū, Genji), `lmj` (Late Middle, 1185-1600), `emod` (Early
  Modern/Edo, 1600-1868), and `mod` gains its band (Meiji onward).
  Use case: the japonic text wave — the 校異源氏物語 TEI (c. 1008) and
  嘉禄二年本古今和歌集 (905 text) claim `jpn:emj`; the honkoku
  crowd-transcription mass is largely `jpn:emod`; ONCOJ's Nara corpus
  stays on the existing `ojp` anchor (own-anchor precedent). Bands
  follow the conventional periodization; notes carry the philology.
 — 2026-09-28: the Central Asia wave (sixteen anchors)

Forced by the consuming library's Central Asia opener phase — four
Middle Iranian document corpora, the Turki manuscript shelf, the Old
Uyghur dictionary, the Middle Mongol Secret History and six
dictionary extracts arrive together, across a belt the registry had
never covered. All identity anchors (no codemap rows needed):

- **Middle Iranian**: `xpr` Parthian · `kho` Khotanese · `sog`
  Sogdian · `xbc` Bactrian — parented to iir:pro on the standing
  peo/ave pattern (no Proto-Iranian node; NW/SW and Eastern
  groupings stay notes) · `jpr` Judeo-Persian (parent fa, the
  jpa/tmr script-community precedent).
- **Tocharian**: `xto` A + `txb` B directly under ine — the branch
  carries no ISO 639-5 code, the hlu/xlu sibling discipline.
- **The Turkic ladder**: `trk` family (639-5) + the literary
  continuum `otk` Old Turkic → `oui` Old Uyghur ∥ `xqa` Karakhanid
  → `chg` Chagatai (the consuming Turki manuscripts sit at chg's
  late edge, honest-coarse).
- **Mongolic/Tungusic**: `xgn` + `xng` Middle Mongol; `tuw` + `mnc`
  Manchu. Classical Mongolian (cmg) deliberately unminted — no open
  corpus exists.

### 2026-09-27: the dictionary-group wave (six anchors, one stage, three varieties, fourteen codemap rows)

Forced by the consuming library's per-lect dictionary grouping: its
464 dictionary shelves resolved through the codemap left 61 codes
node-less, and the ancient-language tail of that census is real
registry material (the modern loanword-database recipient codes stay
deliberately unresolved on the consumer's side).

- **The ORACC Akkadian dialect suite**: eleven `akk-x-*` codemap rows
  onto the standing akk grid — nine to existing stages (`ltebab`
  folds into `nb` per that band's own recorded decision), plus the
  new **`akk:ear` Early Akkadian stage** (pre-Sargonic, ORACC's own
  gloss) and the new **`akk/peri` Peripheral Akkadian variety**
  (`akk-x-mbperi` → `akk:mb/peri`, the Amarna/Nuzi/Emar/Ugarit/
  Ḫattuša scribal Akkadian).
- **`sux/es` Emesal** (variety, sociolect) — the cult-lament register;
  `sux-x-emesal` → `sux/es`.
- **`qca` Canaano-Akkadian** — the Amarna letters' mixed scribal
  language (Akkadian lexicon on Canaanite grammar), parent sem with
  the mixed nature a note; a q- local-use code on the qpc precedent.
- **`uga` Ugaritic** (parent sem, band [-1350, -1190]) and **`ett`
  Etruscan** (bare anchor — Tyrsenian has no code; glottocode
  etru1241, band [-700, 50]).
- **`xlp` Lepontic** (parent cel — the earliest attested Celtic) and
  **`sbv` Sabine** (parent itc — the consumer that distinguishes a
  minor Sabellic dialect arrived, per xum's standing note).
- **`ojp` Old Japanese** (parent jpx, band [700, 800]) on the
  ang/enm/non own-anchor precedent, **re-reading jpn's descent
  through it** (jpn: parent jpx → parent ojp).
- Codemap also gains `rus` → `ru` (the №11 alias-suite shape).

### 2026-09-26: the comparative-etymology wing (eight anchors, eleven codemap rows)

Forced by the StarLing etymological shelves (the Tower of Babel
databases; six further packages joining the consuming library under
the standing 2026-07-15 grant). Every contested macro-family claim is
a note, never a parent edge:

- **`tut` Altaic** (hypothesis node, filing place for the AED 2003
  corpus) · **`ccn` North Caucasian** (NCED 1994) · **`qfa-cka`
  Chukotko-Kamchatkan** with **`qfa-chk` Chukotkan** (code coined,
  qfa- style) and **`itl` Itelmen** · **`qfa-yen` Yeniseian** — each
  with a reconstructed `pro` stage naming its published corpus.
- **`jpx`/`sit`/`dra` gain `pro` stages** (Proto-Japonic,
  Proto-Sino-Tibetan, Proto-Dravidian) on their existing family
  anchors.
- **Backfill: `ccs` Kartvelian and `bat` Baltic anchors** — their
  bat-pro/ccs-pro codes shipped in consuming collections before the
  registry discipline; the anchors land with this wave.
- Codemap: eleven `-pro` rows (tut/jpx/ccn/ccs/bat/sit/dra/qfa-cka/
  qfa-chk/itl/qfa-yen), all mapping to `<anchor>:pro` — mode stays
  the registry's machine truth.

## v1.6.2 — 2026-09-25: the Elamite anchor (elx)

The last recorded tail of the consuming library's cuneiform wing:

- **`elx` Elamite** — language isolate (no parent; the Elamo-Dravidian
  hypothesis noted as unproven), glottocode elam1244, with the
  four-stage ladder the CDLI period vocabulary materializes (Old /
  Middle / Neo / Achaemenid Elamite; 2,723 documents censused
  2026-09-25: Achaemenid 2,139 · Neo 300 · Middle 277 · Old 1).
  Proto-Elamite and Linear Elamite stay out as script traditions.

## v1.6.1 — 2026-09-02: the SEA first-sync census (four anchors, seven codemap rows)

What the consuming library's first syncs measured beyond the v1.6.0
wing (every claim from the per-file census, 2026-09-01/02):

- **`xhm` Middle Khmer** (parent okz) and **`khm` Khmer** (parent
  xhm) — the okz → xhm → khm descent chain completed: the DHARMA
  Khmer corpus carries 3 Middle and 23 Modern Khmer editions among
  its K-numbers.
- **`omx` Old Mon** (parent aav, Monic) — the Myazedi world's fourth
  leg. No dedicated digital corpus exists anywhere; the DHARMA Pyu
  corpus carries two Old Mon inscriptions (79 lines) — the consuming
  library's first omx text.
- **`pli` Pali** (parent san, the pra sibling shape) — long attested
  in the consuming library (SuttaCentral, 7,288 documents) but never
  anchored; the Bagan Pali inscriptions (10 editions) forced the
  question.
- Codemap: six `-Latn` rows (xhm/khm/omx/obr/pli/pra — the romanized
  SEA editions' surfaces) joining v1.6.0's six.

`bin/validate`: 142 anchors, 82 mappings, acyclic (127 edges).


## v1.6.0 — 2026-09-01: the Southeast Asian wing (seven languages, six family nodes)

The largest single mint since v1.0: the consuming library opens a
Southeast Asia desk on the DHARMA epigraphic corpora (EFEO/ERC,
github.com/erc-dharma) and the Old Burmese inscriptions of Bagan
(Zenodo 4321314). Every language code is a measured claim — read from
the editions' own per-file `xml:lang` declarations (the DHARMA five)
or the corpus's stated language (OBI), never inferred — and every
anchor is wired into its family spine, minted with it (ISO 639-5):

- **`aav` Austroasiatic** ← **`okz` Old Khmer** (the Cœdès K-numbers,
  1,187 editions; ancestor of khm)
- **`map` Austronesian** ← **`poz` Malayo-Polynesian** ← **`cmc`
  Chamic** ← **`ocm` Old Cham** (~121 editions; Đông Yên Châu is the
  oldest attested Austronesian text); `poz` also carries **`kaw` Old
  Javanese** (the kakawin editions), **`omy` Old Malay** (Srivijaya to
  the Laguna copperplate) and **`osn` Old Sundanese** (Kawali,
  Batutulis)
- **`sit` Sino-Tibetan** ← **`tbq` Tibeto-Burman** ← **`obr` Old
  Burmese** (Bagan, 1,121 files; ancestor of mya); `pyx` **Pyu**
  attaches at the family root, its lower position debated

Notes state philology — classification, descent line, attestation
range, corpus — never registry bookkeeping. Housekeeping riders under
the same rule: `dra` (Dravidian) minted with `ta` wired to it; `inc`
(Indo-Aryan, parent `iir`) minted with `bra`/`awa` wired to it; the
three notes rewritten from bare family names to real content.

**The catalog audit (same wave, owner-commissioned):** a full sweep
of every anchor against the same standard (researched notes, parent
edges wired recursively) found and fixed the wider rot the SEA mint's
review exposed:

- Family spines minted and wired: **`afa` Afro-Asiatic ← `sem`
  Semitic** (now carrying akk, arc, hbo, ara, gez, and the new **`phn`
  Phoenician ← `xpu` Punic** chain), **`grk` Hellenic** (← grc),
  **`zhx` Sinitic** (← zho, under sit), **`jpx` Japonic** (← jpn);
  `egy` → afa, `otb` → tbq, `nwc` → sit, `sl`/`bul` → sla.
- Every "deliberately unminted / no consumer needs the edge" note
  rewritten to state the real fact: xhu/xur (the Hurro-Urartian
  family carries no code — anchors require one), hlu/xlu (no
  established Luwic code below ine-ana), xht and sux marked the
  language isolates they are, xpi/xly/scx notes now state the actual
  classification debates.
- Anchors that legitimately stay parentless: root families, the two
  isolates, the codeless Hurro-Urartian pair, the three debated
  fragmentary languages, and qpc (its non-mapping to sux is a
  recorded scholarly position, kept).

Codemap: six `-Latn` rows (`okz-Latn` → `okz~latn` …, the `san-Latn`
shape) for the romanized DHARMA editions. Scripts table: `mymr`
(Myanmar) added for the OBI surface.

## v1.5.0 — 2026-08-31: `xum` (Umbrian)

One anchor, completing the Sabellic pair beside `osc`:

- **`xum` (Umbrian)** — parent `itc` (Italic, the existing family
  node). Use case: the consuming library ingests the TITUS
  Osco-Umbrian corpus (the complete Iguvine Tables + the Oscan and
  minor-dialect inscriptions, ~390 pages), whose Umbrian-lane
  documents claim `xum`; its Oscan lane resolves on the existing
  `osc` anchor. The claim stays deliberately coarse at the edition's
  own two-lane split — minor Sabellic dialects (Paelignian, Marsian,
  …) ride their nearest lane and stay unminted until a consumer
  distinguishes them. No band minted (the corpus spans the whole
  epigraphic record); no codemap rows needed — the consumer tags the
  bare ISO 639-3 code.

## v1.4.0 — 2026-08-29: the P88 anchor batch (Geʿez · Prakrit · Newar · Old Mandarin)

Four node-less constituencies of the consuming library, minted in one
aggregated package (the №R-53 ruling batch; the concurrent-mints rule):

- **`gez` (Geʿez)** — bare anchor, the Aramaic-fan discipline (no
  Semitic family node minted). Use case: the Geʿez shelf family was the
  largest node-less language left after the P81-r1 Anatolian mint —
  Beta maṣāḥǝft 3,774 docs + TraCES 15 + the Dillmann dictionary
  (13,727 entries). Band deliberately absent (Aksumite inscriptions to
  19th-century manuscripts; liturgically alive).
- **`pra` (Prakrit)** — collective ISO 639-2 anchor, parent `san`
  (the lineage edge: Middle Indo-Aryan continues from Old Indo-Aryan).
  DELIBERATELY coarse: the consuming corpus (SuttaCentral, 22 docs)
  claims no finer identity; pka/pmh/psu/pgd stay unminted until a
  consumer distinguishes them.
- **`nwc` (Classical Newari) + `new` (Newar, parent: nwc)** — the
  xct/bod two-anchor mold. Use case: the DACON gold-POS corpus
  (P88-A4, 4 docs / 977 passages), whose lect posture pends on exactly
  this node. Band [1100, 1900] from the attested span. No Sino-Tibetan
  family node (the Aramaic-fan discipline).
- **`zho:oman` (Old Mandarin)** — a third stage on the Chinese ladder
  (band [1200, 1455], after `mid`): the Yuan-era spoken standard the
  rhyme books attest. Use case: unblocks the menggu-ziyun shelf (the
  Menggu Ziyun, 1308, 'Phags-pa) and the parked zhongyuan-data
  question (Zhongyuan Yinyun, 1324) — no ISO code exists for Old
  Mandarin, so consumers tag those shelves honest-coarse `zho` and the
  `zho:oman` lect row refines.

Deliberately unminted, recorded: the Anatolian flank (already served,
P81-r1); finer Prakrit member codes; a Semitic or Sino-Tibetan family
node; Hittite stages (unchanged from the P81-r1 note).

## v1.3.0 — 2026-08-28: six scripts for the held-corpus surfaces (Nabu char-desk use case)

- Six rows join the global `scripts:` table — `tibt` (Tibetan), `ethi`
  (Ethiopic/Geʿez), `hang` (Hangul), `avst` (Avestan), `ugar`
  (Ugaritic), `xpeo` (Old Persian cuneiform). Naming rows only, no
  schema change: the registry stays the naming authority; mechanical
  codepoint→script facts live in the consumer's Unicode data (UCD
  Scripts.txt), joined on the lowercased ISO 15924 code.
- First consumers, per row (Nabu's held collections, censused
  2026-08-28): tibt — the Tibetan shelf family (84000, OTDO, SOAS,
  Derge); ethi — Beta maṣāḥǝft + Dillmann; hang — ONCOJ-adjacent
  Korean shelves and the Unihan kHangul stratum; avst — the TITUS
  Avestan corpus; ugar — the Copenhagen Ugaritic Corpus and RSTI's
  Unicode cuneiform editions; xpeo — Achemenet. Ruling: №R-49(c)
  (owner, 2026-08-28, "as recommended").
- Unblocked downstream: `~script` lect ids on these six (previously
  resolved nil), artifact-script records for Tibetan/Avestan/Old-
  Persian texts held in Latin transliteration (previously rejected as
  unregistered tags), and script-naming for the consumer's char desk.
- Deliberately unminted: any further scripts without a consuming
  collection (the table grows by measured need, per its own header).

## v1.2.0 — 2026-08-26: the Early Modern English stage (EEBO use case)

- `en:early` (Early Modern English, band [1500, 1700]) under the
  existing `en` anchor (parent `enm` — the descent chain en ← enm ←
  ang is untouched). First consumer: Nabu's eebo-tcp source
  (EEBO-TCP wave 1 = Phase I, 25,368 texts, №R-43 ruled
  2026-08-26): the corpus census puts ~130 of 60k texts before
  1500 — the collection is squarely early-modern, and imprint-year
  date-band inference stages it against this band (the no:old/
  Menota precedent). Ruling: №R-43 + the owner's explicit "en:early
  stage mint ok". Deliberately unminted: any internal EModE split
  (Elizabethan/Jacobean etc. — no consumer distinguishes one).

## v1.1.0 — 2026-08-24: the Norwegian and Danish descent ladders (Menota use case)

- `no` anchor (parent `non`, the isl/sv precedent) with stage `old`
  (Old Norwegian / gammelnorsk, band [1050, 1350]); `da` anchor
  (parent `non`) with stage `old` (Old Danish / gammeldansk, band
  [1100, 1525], wikt `gmq-oda`). Codemap: `nor: no`, `dan: da` (the
  №11 alias suite — macrolanguage rows claiming nothing historical),
  `gmq-oda: da:old` (the gmq-osw sibling). First consumer: Nabu's
  menota source (91 Medieval Nordic mss; nor 27 · dan 2 — the Menota
  Handbook's own modern-code + manuscript-dating doctrine, staged by
  date-band inference plus one facet rule). The `no` anchor note
  documents the macrolanguage status and the Bokmål/Nynorsk descent
  trap (prose, never edges); `nb`/`nn`, `no:mid` (band pre-named in
  the old stage's note), a Danish mid split, and any Scanian variety
  stay deliberately unminted. Ruling №R-42 (2026-08-24), survey on
  file in the consuming collection.

## v1.0.0 — 2026-08-23

The first tagged release. The registry ships **110 anchors, 68
stages, 19 varieties, 2 orthographies, 20 scripts; codemap.yml 67
mappings** — validator-checked (`bin/validate`, CI-wired), with one
live consumer (Nabu: 148 rule/override/codemap targets resolving,
zero drift). From this tag the README's Stability contract is
ACTIVE: renaming/removing a lect id or changing a `mode` is a major
version; new anchors/stages/varieties/orthographies and new codemap
rows are minor; bands, notes, and crosswalks are patch. An existing
codemap row never changes target within a major version.

Everything below is this release — the two pre-tag accumulation
sections folded (2026-08-09 rulings batch inline at the end).

- **GRAMMAR WIDENING (pre-v1.0.0 window item — №R-41, owner-ruled
  2026-08-21):** variety tags widen from 2–5 to 2–8 lowercase
  alphanumerics, mirroring the ortho slot, so IANA variant subtag
  names ride verbatim (`oc/lengadoc`, `oc/vivaraup`). Additive: every
  existing identifier stays valid; only consumers with the old grammar
  compiled into a regex need the one-character update — which is
  exactly why this lands before the first tag (№R-40's sequencing).
  Touches `docs/schema.md` (the stated grammar), `bin/validate`
  (LECT_RE + the variety-tag check), and the README variety bullet
  (which now also states the reuse-IANA-names doctrine the ortho axis
  always had — shared).

- **The `oc` dialect varieties** (№R-41 / Nabu P81-r2, Option A of the
  dialect-placement design): seven `kind: dialect` varieties under
  `oc`, tags IANA-verbatim per the 2018 Occitan registration —
  `gascon`, `lengadoc`, `provenc`, `auvern`, `lemosin`, `vivaraup`
  (Bec's six-dialect classification = the first consuming corpus's own
  division) plus `aranes` (the Val d'Aran variety of Gascon; the
  gascon ⊃ aranes nesting carried in prose — the flat variety set is
  deliberate). First consumers: lo-congres (6 oc docs / 5,152 aligned
  pairs, upstream's `dialect` facet carries exactly these six names
  letter-for-letter) and aranese (~420k pairs, definitionally
  `oc/aranes`); the Nabu-side facet rule and override ride the
  standing queue until this merges. Deliberately unminted:
  `nicard`/`cisaup`/`creiss` (IANA-registered, no holdings), the
  Occitan orthography variants (`grclass`/`grital`/`grmistr` — no
  source distinguishes orthography), CTILC's Catalan variants (no `ca`
  anchor; a later mint) and glaux's Greek dialect labels
  (metadata-only, their own future ruling). The `oci: oc` codemap
  alias (this PR's alias package) does double duty as this package's
  code-level rung.

- **The alias-suite completion** (Nabu P81-r1, closing the 2026-08-21
  maturity-review gap — 50.4k documents re-laddered): the №11
  639-3 ↔ 639-1 suite applied to every remaining same-language pair in
  the first consuming collection, each corpus code sample-verified
  against its held documents before earning its row. Toward the
  registry's two-letter anchors: `eng: en` (36,970 docs — the
  translation layers of oracc/rundata/elephantine/suttacentral…),
  `ger: de` (12,988 — the AES German translation layer; the 639-2/B
  bibliographic twin of the already-mapped `deu`), `fas: fa` (351,
  openiti Persian), `fra: fr` (80, RIIG French translations),
  `oci: oc` (7, Lo Congrès/Aranese), `gle: ga` (2, ogham — upstream
  distinguishes gle from its pgl/sga rows deliberately), `cym: cy` and
  `cor: kw` (1 each, local-library grammars). Mirrored where the
  registry anchored the 639-2/3 code: `ar: ara` (12, ddbdp Arabic
  papyri — bismillah openings verified) and `is: isl` (3, UD
  IcePaHC). Plus `syr: syc` (2, elephantine — Syriac-script Christian
  ostracon verified): 639-2 Syriac read in its pre-2007 classical
  scope, the gkm precedent; modern Neo-Aramaic collections override
  per-collection.

- **The Anatolian flank** (Nabu P81-r1 use case — the owner's
  2026-08-21 review request retired the standing deliberately-unminted
  note): `ine-ana` family anchor (Anatolian, parent `ine`) carrying
  `hit` (Hittite, band [-1650, -1180], 35,899 docs: tlhdig 21,209 +
  cdli 14,671), `xlu` (Cuneiform Luwian, 209), `hlu` (Hieroglyphic
  Luwian, 2) and `plq` (Palaic, 30); plus the Boğazköy-archive
  neighbors as parentless bare anchors per the Aramaic-fan discipline —
  `xht` (Hattic, isolate, 326), `xhu` (Hurrian, 832) and `xur`
  (Urartian, 703; Hurro-Urartian has no family node and no consumer
  needing one). `hit` is DELIBERATELY stage-less: the census showed no
  consuming source carries per-document stage data — CDLI's period
  facet is a single blanket ("Middle Hittite (ca. 1500-1100 BC)",
  14,653 of 14,671) and TLHdig carries only CTH numbers and project
  sigla — so the conventional Old/Middle/New grid waits for a consumer
  that can materialize it.

- **The `de:early` stage** (Nabu P80-5 use case): Early New High
  German under the existing `de` anchor (parent `gmh`), band
  [1350, 1650] per conventional Germanistik — ENHG has no ISO code
  and `gmh`'s band stops ~1500, so ReF (Referenzkorpus
  Frühneuhochdeutsch, 190 texts / 3.1M tokens, the third rung of
  the Bochum reference-corpus ladder after ReM/ReN) would otherwise
  ride bare anachronistic `de`. First consumer: Nabu's `ref` source,
  whose whole-source facet rule waits on this mint (the sv:old
  add-then-retire shape). Deliberately coarse: no internal
  ENHG-period split — nothing held distinguishes one.

- **The `sv` and `it` ladders** (one aggregated mint — Nabu P77-6 /
  №R-32 and P77-3 use cases): `sv` anchor (parent `non`, the isl
  precedent) with stage `old` (Old Swedish / fornsvenska, band
  [1225, 1526], wikt `gmq-osw`) — first consumer Fornsvenska
  textbanken, whose whole-source `sv:old` facet rule waits on this
  mint; `it` anchor (parent `roa`) with stage `old` (Old Italian,
  band [960, 1400], wikt `roa-oit`) — first consumer UD_Italian-Old
  (the Commedia under UD's one-tag `it`). Codemap: `swe: sv` and
  `ita: it` (the №11 alias suite), `gmq-osw: sv:old`,
  `roa-oit: it:old`.

- **The Ibero-Romance medieval flank** (Nabu P77-r6 / OSTA use case):
  `ast` anchor (Asturleonese, parent `roa`) with stage `old` (Old
  Leonese, band [1150, 1500]); `an` anchor (Aragonese, parent `roa`)
  with stage `old` (Navarro-Aragonese, band [1100, 1500] — one stage
  for the medieval complex, a /nav variety split deferred to a source
  that needs it); codemap row `arg: an` (the №11 alias suite). First
  consumer: OSTA's works-table lengua census (2,204 work rows —
  leonés, aragonés, navarro-aragonés, navarro among castellano/
  gallego/latín), riding as a raw facet until stage rules land.

- **The script-suffix codemap suite** (counts now 94 anchors,
  `codemap.yml` 48 mappings): 27 universal rows for BCP-47-style tags
  whose script subtag describes the content per the standard's own
  semantics (`san-Latn → san~latn`, the ogham family, the Sicilian
  epigraphic pairs, `xtg-Grek`…) — every row byte-verified
  surface-honest in the first consuming collection before earning its
  line; deviant artifact-claiming uses (egy-Egyd, -Ital-x-) stay
  per-collection by the standing rule. Ten new BARE anchors carry the
  targets (xtg/xcg under cel, osc under itc; xpi/xly/scx/xpu/ta/bra/awa
  parentless with honest classification notes — the Aramaic-fan
  discipline). Validator: `CODE_RE` admits Titlecase script subtags
  (keys are codes verbatim as the standards write them), and the P61
  gap is closed — a `~script` target on a missing anchor no longer
  slips the nil-entry branch.

Additions since the initial registry (counts now 41 anchors, 59
stages, 8 varieties, 2 orthographies; `codemap.yml` 20 mappings):

- **The script axis** (a DOCTRINE REVERSAL, pre-1.0 grammar change):
  `lect-id = anchor [":" stage] ["/" variety] ["~" script] ["@" ortho]`.
  The earlier README argued script should stay in BCP 47 subtags —
  measurement in the first consuming collection overturned that: the
  suffix convention in real catalogs carries two different claims with
  no way to say which (`san-Latn` a surface fact about a romanized
  edition; `egy-Egyd` an artifact fact riding Latin-transliteration
  text). The `~` axis is therefore defined to claim exactly one thing:
  **the script of the text as held**, machine-checkable against the
  bytes; the artifact's differing original script stays a
  consumer-side field, never folded into the lect id. Sigil `~`
  chosen over `&` deliberately: shell-safe mid-word and URL-unreserved
  where `&` backgrounds unquoted commands and separates query strings.
  Ships as: a **global `scripts:` table** (20 rows seeded from the
  consuming collection's measured need, surface and artifact both —
  keys are ISO 15924 lowercased, rows carry the canonical spelling;
  deliberately not per-anchor, since digraphia is open-ended and
  attestation is a collection fact); ortho rows gain a machine
  `script:` scope (`bohoric: latn`, `kyu: jpan` — previously prose
  notes); validator rules (grammar, table shape, referential integrity
  of `~` tags and ortho scopes); README/schema/site rewritten,
  including the retired "Why orthography but not script?" argument
  replaced by "Why a script axis?".

- Sumerian: the `sux` anchor with five stages (archaic ED I–II through
  post-Sumerian), and a separate `qpc` proto-cuneiform anchor whose
  note records the language-identity debate (no codemap row — its
  Sumerian identity is a separately ratifiable claim).
- Akkadian: the Assyrian axis (`old`/`oa`/`ma`) beside the Babylonian
  stages, and the `nb` band widened to fold the Late Babylonian
  through Parthian record.
- Egyptian: the `nk` (New Kingdom) stage, band [-1550, -1070],
  deliberately overlapping `mid` and `late` — the honest coarser claim
  for corpora dated at period grain across the Middle→Late transition.
- Grammar: stage/variety tags admit trailing digits (`sux:ur3`).
- **The ISO-parentage wave** (counts now 84 anchors, 60 stages): anchors
  mirroring ISO 639's Historical-type stage chains within the
  collection's focus axes — the Germanic ladders (Gothic; Old/Middle
  High German → German; Old Saxon → Middle Low German → Low German;
  Old/Middle Dutch → Dutch; Old/Western Frisian), all four Celtic
  ladders under a new `cel` family (Primitive Irish → Old → Middle →
  Irish; the Welsh, Breton and Cornish chains), Old Occitan → Occitan
  (the ISO code is literally `pro` — noted, no relation to the `:pro`
  stage convention), Old Spanish → Spanish, Mycenaean and Modern Greek
  beside `grc`, Avestan and the Persian chain (Old → Middle → Persian),
  the Armenian chain, the East Slavic moderns under `orv`, and
  Classical Syriac under `arc`. Modern chain-ends use ISO 639-1 (the
  `en`/`fr` precedent). Every row is an ISO/MARC fact — names,
  reference-date bands where MARC states them, parent edges from
  textbook philology; no new stages, no mode judgments. DELIBERATELY
  unminted, each needing its own ruling: the Aramaic dialect fan
  (jpa/tmr/sam/myz — overlaps the arc stage model), the Anatolian
  family, the Prakrits, Geez (no ISO chain exists). A 639-3 alias
  suite for modern ends (deu/nld/spa → de/nl/es) is deferred.

Initial registry:

- Project site (GitHub Pages from `docs/`): the case, the identifier
  grammar, and an integration guide for external tools.
- `lects.yml` — 39 anchors, 50 stages, 8 varieties, 2 orthographies:
  the Indo-European family spine with its reconstructed proto stages;
  the full Latin stage ladder with the Vulgar and Ecclesiastical
  registers; Greek (Homeric through Byzantine); Chinese (two stages and
  the Literary register); the English, French, Galician-Portuguese, and
  Tibetan descent ladders; Aramaic, Hebrew, Egyptian (with Coptic),
  Akkadian (the dialect × period grid with Standard Babylonian),
  Sanskrit, Church Slavonic (with recensions), Old East Slavic,
  Slovene, Bulgarian, Icelandic, Japanese, and Arabic.
- `codemap.yml` — 20 universal non-identity mappings (the Greek and
  Chinese stage codes, the Latin etymology-code suite, the
  reconstructed `-pro` family).
- `bin/validate` — standard-library Ruby validator: grammar,
  referential integrity, `ord` uniqueness, band sanity, Glottocode
  shape, parent-graph acyclicity; wired as the CI gate.
- Documentation: README (identifier grammar, genealogy model,
  stability policy), `docs/schema.md` (field semantics),
  `docs/prior-art.md` (the problem, the prior art, and why none of it
  suffices).

Pre-1.0: identifiers may change without notice until the first tagged
release. (That window closed with this tag — the one doctrine
reversal it existed for, the `~script` axis, is above.)

### 2026-08-09 — the №1-№10 rulings batch (P64-6)

- Minted: ave:old/yng stages (contested-chronology bands noted) · cop/sah +
  cop/boh dialects · chu/cro (Croatian recension) · egy/trad (égyptien de
  tradition — a register, deliberately not a dating stage) · sl stage bands
  (old 950-1550, emod 1550-1850) + sl:mod · the Aramaic fan jpa/tmr/sam/myz
  as bare anchors parent arc (the standing deliberately-unminted note
  retired; sefaria arc:mid/jud rows stand — a different axis).
