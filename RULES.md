# Elarion: Kampaň Riverlands – Pravidlá a Setup (v0.2)

Základné pravidlá pre prvý hrateľný prototyp kampane **Boj o GreyKeep** na hexovej mape Riverlands.

---

## 1. Cieľ kampane a víťazstvo
Hrá sa na **6 kôl**. Kampaň zachytáva stret **Aliancie (Draven / Torren / Balysk)** proti **Lojalistom kráľovnej Lyssandry (Vance / Villard)** o kontrolu nad riekou a Kráľovninou cestou.

- **Víťazstvo Aliancie:** Dobyť a udržať **GreyKeep (H5/I5)** na konci ktoréhokoľvek kola, alebo zničiť všetky jednotky Lojalistov.
- **Víťazstvo Lojalistov:** Udržať **GreyKeep** do konca 6. kola, alebo dobyť **The Twins (B4/C4)** či hlavný tábor **Draven/Balysk (B7)**.

---

## 2. Jednotky (Units)
Každý žetón na mape predstavuje jeden prápor (približne 500 bojovníkov).

| Typ jednotky | Útok (ATK) | Obrana (DEF) | Pohyb (MOV) | Životy (HP) | Špeciálna schopnosť |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Pechota (Infantry) | 3 | 4 | 2 | 3 | +1 DEF pri obrane mosta (nesčítava sa s hradom) |
| Jazda (Cavalry) | 4 | 2 | 4 | 2 | +1 ATK pri útoku na rovine (Plains) |
| Strelci (Archers) | 3 | 1 | 2 | 2 | Útok na diaľku (2 hexy) bez protiútoku; ignorujú obranný bonus hradu |

---

## 3. Terén a pohyb
Pohyb a obrana závisia od typu hexu na mape:

| Terén | Cena pohybu | Bojový modifikátor | Pravidlo |
| :--- | :---: | :---: | :--- |
| Rovina (Plains) | 1 | žiadny | Voľný priestor pre jazdu |
| Cesta (Queen's Road) | 0,5 | žiadny | 2 hexy cesty stoja iba 1 bod pohybu |
| Sabotovaná cesta | 2 | žiadny | Zničený úsek cesty (štartuje na L5); dá sa opraviť špeciálnou akciou |
| Les (Greenwoods) | 2 | Obranca +1 DEF | Jazda v lese stráca svoj bonus k útoku |
| Rieka (River) | Nepriechodná | žiadny | Prechod je možný len cez mosty alebo The Twins |
| Most (Stone Bridge) | 1 | Obranca +1 DEF | Strategické hrdlo, na hexe môže stáť len 1 jednotka |
| Hrad (Castle / Keep) | 1 | Obranca +1 DEF | Umožňuje regeneráciu (+1 HP cez špeciálnu akciu) |

Na mape Riverlands sú mosty na hexoch **B5 (The Twins), G5 a I7**.

---

## 4. Priebeh jedného kola (Core Loop)
V každom kole najprv odohrá celý ťah **Aliancia** (útočník) a následne **Lojalisti** (obranca). Každý ťah má 4 kroky:

1. **Fáza posíl (len 4. kolo):** Na východnom okraji Queen's Road (M4/N5) dorazí Lojalistom 1 jednotka kráľovskej jazdy.
2. **Fáza pohybu:** Každá tvoja jednotka sa môže pohnúť až o svoju hodnotu MOV. Cez hex obsadený nepriateľom sa nedá prejsť.
3. **Fáza boja:** Každá jednotka môže zaútočiť raz za ťah (pechota a jazda na susedný hex, strelci do 2 hexov):
   - **Útočník:** hodí 1d6 + ATK + bonusy.
   - **Obkľúčenie (Flanking):** Ak cieľová jednotka susedí s 2 a viacerými nepriateľskými jednotkami, útočník získava +1 ATK.
   - **Obranca:** hodí 1d6 + DEF + bonus za terén (strelci ignorujú bonus za hrad).
   - Ak má útočník **vyšší výsledok**, obranca stráca **1 HP** (ak vyhrá o **3 a viac**, obranca stráca **2 HP**).
   - Ak vyhrá obranca alebo je remíza, útok sa odrazí. Ak obranca vyhrá v boji nablízko o **3 a viac**, útočník stráca **1 HP** z protiútoku.
4. **Špeciálna akcia (1x za ťah na celú armádu):** Vyber si jednu možnosť:
   - **Diplomacia (Rod Valen – dostupná od 2. kola):** Ak máš jednotku na južnom brehu (G7–I8), hoď 1d6. Pri výsledku **5 alebo 6** sa rod Valen pridá na tvoju stranu a získaš jeho pechotu (2 HP).
   - **Preskupenie v hrade:** Jedna jednotka v hrade, ktorá v tomto kole nebojovala, si doplní **+1 HP**.
   - **Sabotáž / Oprava cesty:** Jednotka stojaca na Queen's Road zničí úsek cesty (zmení ho na Sabotovanú cestu) alebo opraví už zničený úsek.

---

## 5. Štartovacie rozmiestnenie (Starting Setup)

### Aliancia (Draven / Torren / Balysk) – 5 jednotiek
- **A1 (Riverlands Pass):** 1x Jazda rodu Torren (prieskumníci)
- **B3 (House Torren):** 1x Pechota rodu Torren
- **B5 (západný most pri The Twins):** 1x Strelci rodu Torren
- **B7 (Tábor Draven/Shad/Balysk):** 1x Pechota rodu Balysk
- **C7 (Tábor Draven/Shad/Balysk):** 1x Jazda rodu Draven

### Lojalisti kráľovnej Lyssandry (Vance / Villard) – 4 jednotky (+1 posila)
- **H5/I5 (GreyKeep):** 1x Pechota rodu Vance
- **H5/I5 (GreyKeep):** 1x Strelci rodu Vance (posádka hradieb)
- **J5 (Východne od GreyKeepu):** 1x Jazda rodu Vance
- **K6 (Castle Villard):** 1x Pechota rodu Villard
- **M4/N5 (Queen's Road – príchod v 4. kole):** 1x Kráľovská jazda

### Neutrálna strana a terénne efekty
- **H7 (House of Valen & Vassals):** 1x Neutrálna pechota (2 HP; neútočí, kým ju niekto nezíska diplomaciou; ak na ňu niekto zaútočí, automaticky sa pridá k nepriateľovi útočníka).
- **L5 (Queen's Road):** Sabotovaný úsek cesty na začiatku kampane.

---

## 6. Changelog
### v0.2 (Balance Update po 1. playteste)
- Znížený obranný bonus hradu z +2 DEF na +1 DEF.
- Schopnosť pechoty (+1 DEF) platí len na mostoch a nesčítava sa s hradom.
- Strelci po novom ignorujú obranný bonus hradu.
- Pridané pravidlo pre Obkľúčenie (+1 ATK pri 2+ susediacich nepriateľoch).
- Diplomacia s rodom Valen je možná až od 2. kola a jednotka Valen má 2 HP.
- Posily Lojalistov presunuté z 3. na 4. kolo a na hex L5 pridaná počiatočná sabotáž cesty.
