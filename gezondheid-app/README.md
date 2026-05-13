# Wakken, IJsberen en Pinguins 🎲

Een dobbelsteenspel in Java met een Swing-interface, gemaakt als eindopdracht voor MBO4 Software Developer.

---

## Inhoudsopgave

- [Hoe het spel werkt](#hoe-het-spel-werkt)
- [De drie varianten](#de-drie-varianten)
- [Projectstructuur](#projectstructuur)
- [Klassenoverzicht](#klassenoverzicht)
- [Openen in NetBeans](#openen-in-netbeans)
- [Tests uitvoeren](#tests-uitvoeren)
- [Schermoverzicht](#schermoverzicht)

---

## Hoe het spel werkt

Je gooit **3 tot 8 dobbelstenen**. Na elke worp moet je drie dingen tellen en raden:

- **Wakken** — hoeveel dobbelstenen tonen een gat in het ijs (een "wak")
- **IJsberen** — hoeveel ijsberen zitten er rondom die gaten te hengelen
- **Pinguins** — hoeveel pinguins bevinden zich aan de onderkant van die dobbelstenen

### Wakken en IJsberen (Noordpool)

Een **wak** is een opening in het ijs. Op een gewone dobbelsteen hebben oneven getallen (1, 3, 5) een stip in het midden — die middelste stip stelt het wak voor.

De stippen rondom het midden stellen **ijsberen** voor die door het gat aan het hengelen zijn:

| Dobbelsteen | Wak | IJsberen |
|-------------|-----|----------|
| 1           | 1   | 0        |
| 2           | 0   | 0        |
| 3           | 1   | 2        |
| 4           | 0   | 0        |
| 5           | 1   | 4        |
| 6           | 0   | 0        |

Even getallen hebben geen middenstip → geen wak → geen ijsberen.

### Pinguins (Zuidpool)

Pinguins leven aan de andere kant van de dobbelsteen. Bij een gewone dobbelsteen tellen twee tegenovergestelde zijden altijd op tot **7**.

Als een dobbelsteen dus **3** boven toont (met een wak), toont de onderkant **4**. Die onderste waarde bepaalt hoeveel pinguins er bij dat wak zijn. In Variant 1 leveren alleen dobbelstenen *met een wak* pinguins op.

---

## De drie varianten

Het spel heeft drie varianten die de regels voor wakken, ijsberen en pinguins aanpassen:

| Worp | V1 wak | V1 ijsbeer | V1 pinguin | V2 wak | V2 ijsbeer | V2 pinguin | V3 wak | V3 ijsbeer | V3 pinguin |
|------|--------|------------|------------|--------|------------|------------|--------|------------|------------|
| 1    | 1      | 0          | 0          | 0      | 0          | 6          | 0      | 0          | 6          |
| 2    | 0      | 0          | 0          | 0      | 1          | 5          | 1      | 1          | 5          |
| 3    | 1      | 2          | 4          | 0      | 0          | 0          | 1      | 1          | 4          |
| 4    | 0      | 0          | 0          | 1      | 2          | 3          | 1      | 2          | 3          |
| 5    | 1      | 4          | 2          | 1      | 0          | 0          | 1      | 2          | 2          |
| 6    | 0      | 0          | 0          | 1      | 3          | 1          | 1      | 2          | 1          |

**Variant 1** is het originele spel. Een werkende Variant 1 is vereist; Variant 2 en 3 zijn bonus.

---

## Projectstructuur

```
WakkenIjsberenPinguins/
│
├── src/
│   └── wakkenijsberenpinguins/
│       ├── WakkenIjsberenPinguins.java   ← Startpunt (main-methode)
│       ├── Dobbelsteen.java              ← Één dobbelsteen met spellogica
│       ├── Spel.java                     ← Spelmanager (meerdere dobbelstenen)
│       ├── Score.java                    ← Scorebijhouder
│       ├── DobbelsteenPanel.java         ← Aangepast Swing-paneel (tekent een dobbelsteen)
│       └── HoofdVenster.java             ← Hoofdvenster van de GUI
│
├── test/
│   └── wakkenijsberenpinguins/
│       ├── DobbelsteenTest.java          ← JUnit 5 tests voor Dobbelsteen
│       ├── SpelTest.java                 ← JUnit 5 tests voor Spel
│       └── ScoreTest.java                ← JUnit 5 tests voor Score
│
├── nbproject/
│   ├── project.xml                       ← NetBeans projectconfiguratie
│   └── project.properties               ← Buildinstellingen (hoofdklasse, paden)
│
└── manifest.mf                           ← JAR-manifest
```

---

## Klassenoverzicht

### `Dobbelsteen`
Stelt één dobbelsteen voor. Dit is de kern van de spellogica.

- Slaat de geworpen waarde op en berekent wakken, ijsberen en pinguins
- Gebruikt drie interne opzoektabellen (één per variant) — een 6×3 array geïndexeerd op het dobbelsteengetal
- `gooi()` gooit een willekeurige waarde (1–6) en herberekent alles
- `setRolledValue(int)` laat je een waarde handmatig instellen (gebruikt in tests)
- `getOppositeSideValue()` geeft `7 - geworpenWaarde` terug (de Zuidpool-kant)

### `Spel`
Beheert een volledige gamesessie met een lijst van `Dobbelsteen`-objecten.

- Bevat een `ArrayList<Dobbelsteen>` van 3 tot 8 dobbelstenen
- `gooi()` gooit alle dobbelstenen en telt de totale wakken, ijsberen en pinguins op
- `controleerAntwoord(int, int, int)` vergelijkt de gok van de speler met de echte totalen en werkt de `Score` bij
- `setAantalDobbelstenen(int)` begrenst het aantal tussen 3 en 8 en herbouwt de lijst
- `setVariantNumber(int)` schakelt alle dobbelstenen naar een andere variant en herbouwt
- `herstart()` reset de score en dobbelstenen zonder de instellingen te wijzigen

### `Score`
Een eenvoudige tellerklasse zonder afhankelijkheden.

- Bijgehouden: worpen (`registreerWorp`), goede antwoorden, foute antwoorden en het aantal keer dat de oplossing werd gevraagd
- `reset()` zet alles terug op nul

### `DobbelsteenPanel`
Een aangepaste `JPanel`-subklasse die één dobbelsteen visueel tekent.

- Gebruikt een 3×3 boolean-raster (9 posities) om te weten waar stippen getekend moeten worden
- De middelste stip (index 4) wordt in **blauw** getekend — dit stelt het wak voor
- Alle andere stippen worden in donkergrijs getekend — dit stellen de ijsberen voor
- `setHighlightWak(boolean)` legt een gele gloed over het paneel als hint na 5 foute gokken

### `HoofdVenster`
Het hoofdvenster van de Swing-applicatie. Erft van `JFrame` en koppelt alles aan elkaar.

- Maakt een `Spel`-instantie en een lijst van `DobbelsteenPanel`-objecten aan
- `syncDobbelsteenPanels()` herbouwt de visuele dobbelstenenrij telkens als het aantal of de variant verandert
- Knoppen roepen `verwerkWorp()`, `verwerkControleer()` en `verwerkGeefOplossing()` aan
- Scoreweergave wordt na elke actie bijgewerkt via `updateScoreLabels()`
- Na 5 foute gokken markeert `activeerHints()` alle dobbelstenen met een wak geel
- Bevat de volledige menubalk: Programma (start, stop, afsluiten) en Info (licentie, over)

### `WakkenIjsberenPinguins`
Alleen het startpunt. Roept `SwingUtilities.invokeLater()` aan om `HoofdVenster` op de Event Dispatch Thread te starten.

---

## Openen in NetBeans

1. Pak `WakkenIjsberenPinguins.zip` uit
2. Open **NetBeans**
3. Ga naar **Bestand → Project openen**
4. Navigeer naar de uitgepakte map `WakkenIjsberenPinguins` en selecteer deze
5. NetBeans herkent het automatisch als een Java SE-project
6. Druk op **F6** (of de groene Uitvoeren-knop) om te bouwen en te starten

> **Java-versie:** Het project vereist Java 11 of hoger. NetBeans 12 of nieuwer wordt aanbevolen.

---

## Tests uitvoeren

De testklassen gebruiken **JUnit 5**. Voeg dit éénmalig toe aan het project:

1. Rechtsklik op het project in het Projectenpaneel → **Eigenschappen**
2. Ga naar **Bibliotheken → Testbibliotheken**
3. Klik op **Bibliotheek toevoegen** → selecteer **JUnit 5**
4. Klik op OK

Rechtsklik daarna op de map `test` (of een afzonderlijk testbestand) → **Tests uitvoeren**.

De resultaten verschijnen in het paneel Testresultaten onderaan het scherm.

### Wat er getest wordt

**`DobbelsteenTest`** — controleert elke dobbelsteenwaarde voor alle drie de varianten, de regel dat tegenoverliggende zijden optellen tot 7, grensbewaking op `setRolledValue`, en dat `gooi()` altijd een waarde tussen 1 en 6 geeft.

**`SpelTest`** — controleert het begrenzen van het dobbelsteenaantal, wisselen van variant, scoreverwerking na worpen en antwoorden, de `herstart()`-reset, en dat totalen altijd niet-negatief zijn.

**`ScoreTest`** — controleert alle tellers, gemengde reeksen van goede en foute antwoorden, en de volledige reset.

---

## Schermoverzicht

| Onderdeel | Functie |
|-----------|---------|
| Dobbelstenenrij bovenaan | Toont alle geworpen dobbelstenen visueel |
| Blauwe stip op dobbelsteen | Geeft aan dat deze dobbelsteen een wak heeft |
| Gele gloed op dobbelsteen | Hint: deze dobbelsteen heeft een wak (verschijnt na 5 fouten) |
| Velden "Jouw oplossing" | Voer je gok in voor wakken, ijsberen en pinguins |
| Knop "Werp dobbelstenen" | Gooit alle dobbelstenen opnieuw |
| Knop "Controleer oplossing" | Vergelijkt jouw antwoord met de werkelijke waarden |
| Knop "Geef oplossing" | Toont de juiste antwoorden direct |
| Score overzicht | Houdt worpen, goede antwoorden, foute antwoorden en gevraagde oplossingen bij |
| Variant 1 / 2 / 3 | Schakelt tussen de drie spelvarianten |
| Dropdown dobbelstenen | Kies hoeveel dobbelstenen je wilt gooien (3–8) |

---

## Scorebeheer

| Actie | Effect op score |
|-------|----------------|
| Druk op "Werp dobbelstenen" | +1 bij *Aantal keren gegooid* |
| Druk op "Controleer oplossing" (goed) | +1 bij *Aantal keren goed* |
| Druk op "Controleer oplossing" (fout) | +1 bij *Aantal keren fout* |
| Druk op "Geef oplossing" | +1 bij *Oplossing gevraagd* |

Na **5 foute gokken** worden de dobbelstenen met een wak geel gemarkeerd als visuele hint.
