# Rotterdam Airlines ✈️

Een boekingssysteem voor een fictieve luchtvaartmaatschappij, gebouwd als C#-consoleapplicatie. Reizigers zoeken vluchten, kiezen een stoel op een interactieve stoelkaart en boeken tickets. Admins beheren vluchten, luchthavens, boekingen en accounts.

```
  ____       _   _               _                      _    _      _ _
 |  _ \ ___ | |_| |_ ___ _ __ __| | __ _ _ __ ___      / \  (_)_ __| (_)_ __   ___  ___
 | |_) / _ \| __| __/ _ \ '__/ _` |/ _` | '_ ` _ \    / _ \ | | '__| | | '_ \ / _ \/ __|
 |  _ < (_) | |_| ||  __/ | | (_| | (_| | | | | | |  / ___ \| | |  | | | | | |  __/\__ \
 |_| \_\___/ \__|\__\___|_|  \__,_|\__,_|_| |_| |_| /_/   \_\_|_|  |_|_|_| |_|\___||___/

Welcome to Rotterdam Airlines!

1: View all available flights
2: Login/Register
3: Exit program
```

---

## Functies

**Voor reizigers**
- 🔍 **Vluchten zoeken** op vertrek, bestemming en datum
- 💶 **Dynamische prijzen**: de ticketprijs stijgt naarmate een vlucht voller raakt en de vertrekdatum dichterbij komt. Business class kost €200 extra.
- 💺 **Interactieve stoelkaart**: navigeer met de pijltjestoetsen of WASD en zie per stoel of het een raamplek, nooduitgang of eerste/laatste rij is
- 🧳 **Extra's**: stoel met extra beenruimte (+€15) en een extra koffer van 23 kg (+€25) per passagier
- 👨‍👩‍👧 **Meerdere passagiers per boeking**, met controle op namen en geboortedata
- 📋 **Mijn boekingen**: bekijk je tickets, annuleer een boeking of check online in vanaf 24 uur voor vertrek
- 👤 **Account**: registreren, inloggen (het wachtwoord wordt afgeschermd) en je e-mailadres, telefoonnummer of wachtwoord wijzigen

**Voor admins**
- ✈️ **Vluchtbeheer**: vluchten aanmaken, tijden, status en basisprijs aanpassen, vluchten annuleren (inclusief de gekoppelde boekingen) en een passagierslijst printen
- 🏢 **Luchthavens** bekijken, toevoegen en verwijderen
- 🎫 **Boekingen** van alle klanten inzien en beheren
- 👥 **Accounts** bekijken en zoeken

## Architectuur

Het project gebruikt een **drielagenmodel**:

```
Project/
├── Presentation/    # Consolemenu's en schermen (wat de gebruiker ziet)
├── Logic/           # Businessregels: prijzen, stoelen, boekingen, validatie
├── DataAccess/      # Database-queries met Dapper en het vullen van de database
├── DataModels/      # Modellen: Account, Flight, Booking, Ticket, Seat, ...
└── DataSources/
    └── project.db   # SQLite-database met demodata
UnitTests/           # 136 MSTest-unit tests
```

De presentatielaag praat alleen met de logicalaag, en alleen de logicalaag praat met de database.

## Installeren en starten

Je hebt de **[.NET 10 SDK](https://dotnet.microsoft.com/download)** nodig.

```bash
git clone https://github.com/Fedde-Pons/Rotterdam-Airlines.git
cd Rotterdam-Airlines
```

**macOS / Linux**
```bash
./start.sh
```

**Windows (PowerShell)**
```powershell
.\start.ps1
```

Of handmatig: `cd Project` en daarna `dotnet run`.

### Tests draaien

```bash
dotnet test UnitTests/UnitTests.csproj
```

## Demo-accounts

De database bevat nepdata: 7 luchthavens, 3 vliegtuigtypes (Boeing 737, Airbus A330 en Boeing 787), 80 vluchten en een aantal boekingen.

| Rol | E-mail | Wachtwoord |
| --- | --- | --- |
| Admin | `admin@ra.nl` | `admin` |
| Reiziger | `jan.jansen@example.com` | `password123` |

Alle andere demo-reizigers (`@example.com`) hebben ook het wachtwoord `password123`.

## Gebouwd met

- C# / .NET 10
- SQLite via [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) en [Dapper](https://github.com/DapperLib/Dapper)
- MSTest voor de unit tests

## Team

Gemaakt tijdens het project **Object-Oriented Design & Programming (OODP)** in jaar 1 van de opleiding Informatica aan de Hogeschool Rotterdam, door:

- Fedde Pons ([@Fedde-Pons](https://github.com/Fedde-Pons))
- Wilko ([@wilko-9](https://github.com/wilko-9))
- Serhat ([@srhtnl](https://github.com/srhtnl))
- Martin Matty ([@mb0m](https://github.com/mb0m))
- Somaya Araujo Valdez ([@Valdezzzzzz](https://github.com/Valdezzzzzz))

We werkten met feature-branches, pull requests en een `staging`-branch. De oude feature-branches staan gearchiveerd als tags onder `archive/`.
