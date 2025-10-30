# Digitalt Arbejdsstyringsværktøj for EltekAps (fiktiv case)

[cite_start]Dette projekt er et digitalt arbejdsstyringsværktøj udviklet til elektriker-virksomheden ELTEK ApS[cite: 1, 18]. [cite_start]Projektet er udarbejdet som en svendeprøve for EUX-elever (Datatekniker) i 2025[cite: 10, 15, 433].

[cite_start]Formålet med systemet er at digitalisere og effektivisere ELTEK ApS' nuværende manuelle arbejdsgange[cite: 435]. [cite_start]De manuelle processer førte tidligere til fejlregistreringer og ineffektiv tidsstyring[cite: 436]. [cite_start]Denne løsning sikrer bedre dokumentation og giver administrationen et klart overblik over alle arbejdsopgaver[cite: 437].

## Kernefunktioner (MVP)

[cite_start]Systemet er udviklet som et Minimum Viable Product (MVP) [cite: 21, 34] og inkluderer følgende kernefunktioner:

* [cite_start]**Opgavestyring:** Brugere kan oprette og administrere arbejdsopgaver[cite: 36, 512].
* [cite_start]**Dokumentation:** Mulighed for at tilføje noter og uploade billeder til specifikke opgaver[cite: 36, 438, 512].
* [cite_start]**Brugerautentifikation:** Sikker login og registrering håndteret via Firebase Authentication[cite: 37, 484, 1441].
* [cite_start]**Responsivt Design:** Brugergrænsefladen er fuldt responsiv og fungerer på både desktop og mobile enheder[cite: 39, 443, 523].
* [cite_start]**Notifikationer:** Systemet sender e-mail notifikationer (via Power Automate), når der sker ændringer i opgaver[cite: 42, 514, 1384].
* [cite_start]**Admin Dashboard:** Et overblikspanel til administrationen, der viser status, kronologi og eventuelle forsinkelser på opgaver[cite: 43, 442].

## Teknologioverblik

[cite_start]Løsningen er bygget på principperne fra Clean Architecture [cite: 212, 265] [cite_start]og Domain-Driven Design (DDD) [cite: 212] og er opdelt i to separate repositorier:

### Frontend (EltekAps.Frontend)

* [cite_start]**Framework:** Angular (TypeScript-baseret) [cite: 230, 235]
* [cite_start]**State Management:** NgRX (Redux Pattern) til centraliseret state [cite: 351, 1212]
* [cite_start]**UI Bibliotek:** Angular Material [cite: 1203]
* [cite_start]**Autentifikation:** Firebase Authentication [cite: 1443]

### Backend (EltekAps.Backend)

* [cite_start]**Framework:** ASP.NET Core 7 [cite: 211, 1119]
* [cite_start]**Database:** Azure SQL Database [cite: 1027]
* [cite_start]**ORM:** Entity Framework Core (Code-First) [cite: 215, 219, 220]
* [cite_start]**Messaging (Asynkron):** Azure Service Bus [cite: 1456]
* [cite_start]**Fillagring:** Azure Blob Storage (til billeddokumentation) [cite: 1378]
* [cite_start]**Automatisering:** Power Automate (til e-mail notifikationer) [cite: 1384]
* [cite_start]**Test:** NUnit [cite: 222]

## ⚡ Kom i gang

Projektet består af to dele, der skal køres samtidigt.

### Opsætning af Frontend (EltekWebClient)

1.  Klon dette repository:
    ```bash
    git clone [https://github.com/DanielVuust/EltekWebClient.git](https://github.com/DanielVuust/EltekWebClient.git)
    ```
    [cite_start][cite: 572]
2.  Naviger til projektmappen:
    ```bash
    cd EltekWebClient
    ```
3.  Installer alle nødvendige pakker:
    ```bash
    npm install
    ```
    [cite_start][cite: 581]
4.  [cite_start]Opdater filen `config/appsettings.ts` med dine Firebase-nøgler og den korrekte backend-URL[cite: 584, 585].
5.  Start udviklingsserveren:
    ```bash
    ng serve
    ```
    [cite_start][cite: 608]
6.  [cite_start]Applikationen er nu tilgængelig på `http://localhost:4200/`[cite: 609].

### Opsætning af Backend (ELTEKAps)

1.  Klon backend-repository:
    ```bash
    git clone [https://github.com/DanielVuust/ELTEKAps.git](https://github.com/DanielVuust/ELTEKAps.git)
    ```
    [cite_start][cite: 637]
2.  [cite_start]Åbn `.sln` filen i Visual Studio 2022[cite: 629, 641].
3.  [cite_start]Konfigurer dine connection strings i `appsettings.json` for både `Management.Api.Service` og `Management.Worker.Service`[cite: 647, 648]. Dette inkluderer:
    * `SqlDbConnectionString`
    * `ServiceBusConnectionString`
    * `FirebaseCredentials`
    * `PowerAutomateFlowApiKey`
    * `AzureStorageAccountAccessKey`
    [cite_start][cite: 658, 662, 665, 680, 681]
4.  [cite_start]I Visual Studio, højreklik på Solution -> "Configure Startup Projects..."[cite: 685].
5.  [cite_start]Vælg "Multiple Startup Projects" og sæt `Management.Api.Service` og `Management.Worker.Service` til "Start"[cite: 690].
6.  [cite_start]Tryk på F5 eller "Start"-knappen for at køre begge backend-services[cite: 691].

## 🧑‍💻 Teamet

* [cite_start]Daniel Vuust [cite: 5]
* [cite_start]Rasmus Thougaard [cite: 5]
* [cite_start]Benjamin Hoffmeyer [cite: 5]

[cite_start]Vejleder: David Svarrer [cite: 4]
