# Reisplanner Mobiel v7.6.0 Pro

Een standalone, mobielvriendelijke web-app voor het plannen van **Stedentrips** en **Cruises**. De app draait volledig in de browser zonder eigen server of database: al je trips, paklijst-vinkjes en instellingen worden lokaal op je apparaat opgeslagen via `localStorage`.

## Belangrijkste functies
* **Stedentrip- & Cruise-modus:** Schakel direct tussen stedentrips en cruises, inclusief aangepaste weergave voor havens, all-aboard tijden en terugkeeralarm.
* **4-Staps Intake-wizard:** Stel gezelschap, reisduur/data (automatisch synchroon), route, interesses en stijl in en genereer direct een onderzoeks- of update-prompt voor een JSON-reisbestand.
* **Top 5 Excursies & Vergelijking:** Vergelijk georganiseerde tours met zelfstandige (DIY) opties, inclusief prijsverschil, routestappen en uitgebreide gidsen.
* **Interactieve kaarten & Offline fallback:** Bekijk dagroutes op een actieve OpenStreetMap/Leaflet-kaart wanneer je online bent, met automatische fallback naar lichte SVG-minikaarten zodra je offline bent.
* **Actueel weer & updates:** Haalt bij een online verbinding het actuele weer op via Open-Meteo (ook handmatig te verversen).
* **Paklijst:** Beheer je inpaklijst per categorie, voeg eigen items toe en bewaar vinkjes lokaal.
* **Patch, Import & Export (JSON):** Werk je actieve reis snel bij met een delta-patch of maak eenvoudig back-ups en wissel trips uit tussen je MacBook en iPhone via JSON.
* **Print / PDF:** Direct vanuit de app printen of opslaan als PDF.

## Installeren op je iPhone (zonder MacBook-verbinding)
1. Publiceer `index.html` via **GitHub Pages** (`Settings` → `Pages` → branch `main`, map `/ (root)`).
2. Open de verkregen `https://<gebruikersnaam>.github.io/<repositorynaam>/`-URL op je iPhone in **Safari**.
3. Tik onderaan op het **Deel-icoon** en kies **Zet op beginscherm**.
4. Open de app voortaan via het icoon op je beginscherm. Je hebt daarna geen lokale verbinding met je MacBook meer nodig.

## Privacy & Gegevensopslag
* Alle persoonlijke reisplannen en geïmporteerde JSON-bestanden worden **lokaal in de browser** (`localStorage`) van je eigen apparaat bewaard.
* Zet geen gevoelige privégegevens (zoals boekingsnummers, paspoortgegevens of persoonlijke adressen) in de openbare `index.html`-code op GitHub; gebruik daarvoor de **Importeer JSON**-functie in de app zelf.

## Updates doorvoeren
Wil je een nieuwere versie van de reisplanner gebruiken? Vervang dan eenvoudig `index.html` in deze repository door het nieuwe bestand. Je opgeslagen trips in `localStorage` blijven op je iPhone behouden.