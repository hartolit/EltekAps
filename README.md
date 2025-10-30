# ELTEK ApS - Digitalt Arbejdsstyringsværktøj (fiktiv case)

Dette projekt er et digitalt arbejdsstyringsværktøj udviklet til elektriker-virksomheden ELTEK ApS. Projektet er udarbejdet som en svendeprøve for EUX-elever (Datatekniker) i 2025.

Formålet med systemet er at digitalisere og effektivisere ELTEK ApS' nuværende manuelle arbejdsgange. De manuelle processer førte tidligere til fejlregistreringer og ineffektiv tidsstyring. Denne løsning sikrer bedre dokumentation og giver administrationen et klart overblik over alle arbejdsopgaver.

## Kernefunktioner (MVP)

Systemet er udviklet som et Minimum Viable Product (MVP) og inkluderer følgende kernefunktioner:

* **Opgavestyring:** Brugere kan oprette og administrere arbejdsopgaver.
* **Dokumentation:** Mulighed for at tilføje noter og uploade billeder til specifikke opgaver.
* **Brugerautentifikation:** Sikker login og registrering håndteret via Firebase Authentication.
* **Responsivt Design:** Brugergrænsefladen er fuldt responsiv og fungerer på både desktop og mobile enheder.
* **Notifikationer:** Systemet sender e-mail notifikationer (via Power Automate), når der sker ændringer i opgaver.
* **Admin Dashboard:** Et overblikspanel til administrationen, der viser status, kronologi og eventuelle forsinkelser på opgaver.

## 🛠️ Teknologioverblik

Løsningen er bygget på principperne fra Clean Architecture og Domain-Driven Design (DDD) og er opdelt i to separate repositorier:

### Frontend (EltekAps.Frontend)

* **Framework:** Angular (TypeScript-baseret)
* **State Management:** NgRX (Redux Pattern) til centraliseret state
* **UI Bibliotek:** Angular Material
* **Autentifikation:** Firebase Authentication

### Backend (EltekAps.Backend)

* **Framework:** ASP.NET Core 7
* **Database:** Azure SQL Database
* **ORM:** Entity Framework Core (Code-First)
* **Messaging (Asynkron):** Azure Service Bus
* **Fillagring:** Azure Blob Storage (til billeddokumentation)
* **Automatisering:** Power Automate (til e-mail notifikationer)
* **Test:** NUnit

## 🧑‍💻 Teamet

* Daniel Vuust
* Rasmus Thougaard
* Benjamin Hoffmeyer

Vejleder: David Svarrer
