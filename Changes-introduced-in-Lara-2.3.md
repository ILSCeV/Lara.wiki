_(German version below / Deutsche Version unten)_

## New features and bugfixes:
* **Month view: whole weeks at beginning/end**: previously events were shown starting at the 1st of each month, which meant months beginning on a sunday had no events from monday to saturday shown. Now the whole week is loaded. 
* **Month view: past events mask fixed**: events on previous day are now also correctly shown as past events. 
* **Filter state is saved again**: fixed a bug preventing the section filter from being saved between page reloads.
* **Events: add to own calendar**: click on event icon near event title in month/week/event view now leads to a create new event page in your own google calendar. Support for other calendars (probably in .ical format) is in development. 
* **Week view: new filter - "show only =FREI="**: shows only empty shifts for the week for a better overview of what's missing. 
* **Dropdowns close automatically**: dropdowns ("I'll do it!" & similar) now close when you click somewhere else on the page - can now choose club in surveys.
* **Own shifts highlighting**: highlighting is now applied directly after changes are made, no page reload needed. 
* **Event info allows URLs**: links are now parsed and represented in a clickable format.
* **Event creation: date/time validation**: Lara will warn you about mistakes in dates and times and prevent creating of broken events e.g. with end time before start time. 
* **Event creation: section choice**: can now choose "bc-Club" from the dropdown again.
* **Survey create/edit**: fixed bug not allowing time changes.
* **Framework upgrade**: switched from Laravel 5.2. to 5.3 version. 
* **Database cleanup**: removed incorrect clubs and substituted for right ones, e.g. "-(bc club)" is now "bc-Club". Will be important for correct statistics counting later.
* **Statistics (Beta / CL only)**: this time we roll out statistics for testing by CL only. After a round of reviews and following fixes it will be released to all in the next update.
* **Minor redesign**: reordered buttons in navigation bar and some mobile view fixes, fixed footer, section and feature filters in month/week/event views.
* **Multiple smaller bugfixes**. 

---


## Neue Funktionen und behobene Fehler: 
* **Monatsansicht zeigt ganze Wochen**: früher wurde die Tage vom 1. bis 31. jedes Monats angezeigt, was dazu führte, daß Öffnungen vom letzten/nächsten Monat nicht da waren. Jetzt werden ganze Wochen geladen. 
* **Monatsansicht blendet vergangene Events richtig aus**: und nicht ein Tag später wie bis jetzt.
* **Sektionauswahl speichert den Zustand wieder**: haben den Fehler behoben der die Filterung jedes Mal auf "Alle Sektionen" gesetzt hat.
* **Events kann man zu eigenem Google Kalendar hinzufügen**: ein Klick auf das Eventicon öffnet Erstellung von neuem Termin in eigenem Google Kalendar. Speicherung für andere Kalender (via iCal) sowie das Hinzufügen eigener Dienste im Feed sind in Arbeit.
* **Wochenansicht: neuer Filer "Zeige nur FREIe Dienste an"**: blendet alle eingetragene Dienste aus, um besseren Überblick für AVs und CL darüber zu schaffen, was noch fehlt.
* **Dropdowns werden nun richtig ausgeblendet**: Mitglieder-, Clubauswahl & Co. werden nun ausgeblendet wenn man sie nicht braucht. Vor allem in mobiler Ansicht der Umfragen kann man nun andere Inputs wieder benutzen.
* **Hervorhebung eigener Dienste**: wird nun ohne Seitenaktualisierung angezeigt.
* **Link in INfofeldern der Events**: werden nun erkannt und anklickbar gemacht.
* **Erzeugen neuer Veranstaltungen: Datum/Uhrzeit wird kontrolliert**: Lara wird vor der Speicherung neuer Events über vorhanden Fehler informieren, z.B. wenn die Endzeit vor der Startzeit liegt usw.
* **Erzeugen neuer Veranstaltungen**: "bc-Club" kann wieder aus der Dropdownliste ausgewählt werden.
* **Erzeugen neuer Umfragen**: Änderung der Zeit wieder möglich.
* **Framework upgrade**: Laravel Version von 5.2. auf 5.3 aktualisiert. 
* **Datenbankreinigung**: falsche Datenbankeinträge berichtigt, z.B. "-(bc club)" ist zum "bc-Club" geworden. Wird später für die Statistik wichtig sein.
* **Statistik (Beta / nur für CL)**: erste Version der Statistik für CL rausgebracht. Nach einer Runde an Feedback wird Statisik mit nächstem Update für alle sichtbar gemacht.
* **Kleine Designänderungen**: etwas überarbeitete Navigation und Tasten in mobiler Ansicht, Footer, Filtertasten in der Wochen-/NMonats-/Eventansicht.
* **Mehrere kleinere Fehlerbehebungen**.