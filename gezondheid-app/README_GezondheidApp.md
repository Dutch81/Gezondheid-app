# GezondheidApp 🏥

Een Windows Forms applicatie voor het registreren en analyseren van gezondheidsdata van deelnemers. Gemaakt als schoolproject voor MBO4 Software Developer.

---

## Inhoudsopgave

- [Wat doet de app](#wat-doet-de-app)
- [Functies](#functies)
- [Vereisten](#vereisten)
- [Database instellen](#database-instellen)
- [Project openen](#project-openen)
- [Tabbladen](#tabbladen)
- [Exporteren](#exporteren)

---

## Wat doet de app

De GezondheidApp laat je gezondheidsgegevens van deelnemers bijhouden, bekijken en analyseren. Je kunt deelnemers toevoegen, bewerken en verwijderen. De app berekent live de BMI en toont interactieve grafieken over fruit- en sportgedrag.

---

## Functies

| Functie | Omschrijving |
|--------|--------------|
| Deelnemer toevoegen | Naam, leeftijd, gewicht, lengte, fruit per dag en sport per week invoeren |
| Live BMI-berekening | BMI wordt direct berekend en voorzien van een kleurgecodeerde categorie |
| Zoekfunctie | Filter deelnemers op naam in het overzicht |
| Bewerken | Klik een rij aan en pas de waarden direct aan in het grid |
| Verwijderen | Verwijder een geselecteerde deelnemer met bevestigingsdialoog |
| Grafieken | Taartdiagrammen en een gestapeld kolomdiagram voor fruit en sport |
| Export naar Excel | Exporteer het volledige overzicht als `.xlsx` bestand via ClosedXML |
| Export naar PDF | Exporteer het overzicht inclusief samenvattingstotalen als `.pdf` via iText7 |

---

## BMI-categorieën

| BMI | Categorie | Kleur |
|-----|-----------|-------|
| < 18.5 | Ondergewicht | Blauw |
| 18.5 – 24.9 | Normaal gewicht | Groen |
| 25.0 – 29.9 | Overgewicht | Oranje |
| ≥ 30.0 | Obesitas | Rood |

---

## Vereisten

- Windows 10 of hoger
- .NET 8 SDK of hoger
- SQL Server Express (of een volledige SQL Server instantie)
- Visual Studio 2022 of hoger (aanbevolen)

NuGet-pakketten die automatisch worden hersteld:
- `ClosedXML` — Excel export
- `itext7` — PDF export
- `Microsoft.Data.SqlClient` — SQL Server verbinding
- `System.Windows.Forms.DataVisualization` — grafieken

---

## Database instellen

1. Maak een nieuwe database aan met de naam `GezondheidDB` in SQL Server
2. Maak de tabel `gezondheid` aan met de volgende kolommen:

```sql
CREATE TABLE gezondheid (
    Id       INT IDENTITY(1,1) PRIMARY KEY,
    Naam     NVARCHAR(100) NOT NULL,
    Leeftijd INT NOT NULL,
    Gewicht  FLOAT NOT NULL,
    Lengte   FLOAT NOT NULL
);
```

3. Voer daarna het meegeleverde migratiebestand uit om de extra kolommen toe te voegen:

```sql
-- migrate_gezondheid.sql
ALTER TABLE gezondheid
    ADD aantal_fruit_per_dag  INT NOT NULL DEFAULT 0,
        aantal_sport_per_week INT NOT NULL DEFAULT 0;
```

De verbindingsstring in `Form1.cs` verwacht een lokale SQL Server Express instantie:

```
Data Source=.\SQLEXPRESS;Initial Catalog=GezondheidDB;Trusted_Connection=True;TrustServerCertificate=True
```

Pas dit aan als je een andere instantienaam of server gebruikt.

---

## Project openen

1. Pak `Gezondheid-app-main.zip` uit
2. Open **Visual Studio 2022**
3. Kies **Een project of oplossing openen**
4. Navigeer naar de map `gezondheid-app` en open `WinFormsAppSchool.csproj`
5. Wacht tot Visual Studio de NuGet-pakketten heeft hersteld
6. Druk op **F5** om te bouwen en te starten

---

## Tabbladen

De app is verdeeld in drie tabbladen:

**Invoer**
Voeg nieuwe deelnemers toe. Vul naam, leeftijd, gewicht, lengte, fruit per dag en sport per week in. De BMI wordt live berekend terwijl je gewicht en lengte invoert.

**Overzicht**
Bekijk alle deelnemers in een tabel. Gebruik de zoekbalk om te filteren op naam. Selecteer een rij om te bewerken of verwijderen. Exporteer het overzicht als Excel of PDF via de knoppen onderaan.

**Grafieken**
Toont drie grafieken op basis van de ingevoerde data:
- Taartdiagram fruit per dag
- Taartdiagram sport per week
- Gestapeld kolomdiagram met een vergelijking van fruit en sport ten opzichte van het maximum

Het grafiektabblad is alleen beschikbaar als er minimaal één deelnemer is ingevoerd.

---

## Exporteren

**Excel (`.xlsx`)**
Klik op de knop **Exporteer naar Excel** in het overzichttabblad. Kies een opslaglocatie. Het bestand bevat alle kolommen uit het grid met automatisch aangepaste kolombreedtes.

**PDF (`.pdf`)**
Klik op de knop **Exporteer naar PDF**. Het PDF-bestand bevat een opgemaakte tabel met alle deelnemers, gestreepte rijen voor leesbaarheid, en een samenvatting van de totalen onderaan.

---

## Projectstructuur

```
gezondheid-app/
├── Form1.cs                  ← Alle logica: CRUD, BMI, grafieken, export
├── Form1.Designer.cs         ← Automatisch gegenereerde UI-code (Visual Studio)
├── WinFormsAppSchool.csproj  ← Projectbestand met NuGet-afhankelijkheden
└── migrate_gezondheid.sql    ← Databasemigratie voor fruit- en sportkolommen
```

---

© 2026 Milan Schoteldraaijer
