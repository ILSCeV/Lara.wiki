# 06.01.2016 - Lara 2.2.2

## Bugfixes:
- When a comment is edited, a "save" icon is now shown, similar to shift edits
- Shift highlighting doesn't disappear when editing a comment to own shifts
- Fixed a bug in the week view filter where it sometimes got stuck on "Wednesday-Tuesday"
- Month view: cells from other months now also have a background color (same as current month, for now)

---

# 24.12.2016 - Lara 2.2.1

_(German version below / Deutsche Version unten)_

## Bugfixes:
- Section filter defaults to "show all"
- Fixed errors on old events without revision history 
- Minor refactoring


---


## Behobene Fehler: 
- Events einzelner Sektionen sind jetzt standardmäßig angezeigt solange nicht anders gewünscht
- Fehler bei älteren Events ohne Änderungshistorie behoben
- Leichte Refaktorierung


---


# 23.12.2016 - Lara 2.2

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


---


# 14.09.2016 - Lara 2.1 

_(German version below / Deutsche Version unten)_

The 2.1 version of Lara was mostly done by the Softwareprojekt SS2016 students at TU Ilmenau, with addition help from Stefan, Francesco and Hassan from bc-Café - thank you!

## New features:
* **Surveys**: remember those schedules we still use the old xxx.dp.il-sc.de for? Like t-shirt purchases, Clubfahrt and so on? Those "table views" with multiple columns/questions are ready and took the form of a table (or a doodle survey) - define a bunch of questions users can answer. 
* **New responsive mobile month view**: the month view was redone, mobile view switched to a list of events instead of a (broken) table. 
* **Localisation**: added English translations for most fields. It's possible to add further translations too - Spanish? Russian? Anyone wanna help translating? ;)
* **Shift highlighting**: logged-in members get their shifts highlighted in month, week and event views.
* **Links in event descriptions**: are now represented as clickable links.


---


Lara 2.1 wurde größtenteils von den Studenten der TU Ilmenau im Rahmen vom Softwareprojekt SS2016 gemacht, mit zusätzlicher Hilfe von Stefan, Francesco und Hassan aus dem bc-Café - vielen Dank!

## Neue Funktionen: 
* **Umfragen**: erinnert ihr euch an diese Dienstpläne, die wir immer noch im alten DP unter xxx.dp.il-sc.de erstellen? Also Sachen wie T-Shirt-Bestellungen oder Clubfahrtanmeldungen? Diese Tabellenansicht mit mehreren "Fragen"/Spalten wurden als Teil von dem Softwareprojekt implementiert.
* **Mobile Monatsansicht überarbeitet**: eine Liste der Events hat die (kaputte) Tabelle auf mobilen Geräten ersetzt.
* **Lokalisierung**: eine englische Übersetzung ist für die meisten Felder in Lara vorhanden. Es besteht die Möglichkeit, weitere Sprachen hinzuzufügen - Spanisch? Russisch? Möchte jemand mit der Übersetzung helfen?
* **Diensthervorhebung**: für eingeloggte Mitglieder werden die Dienste, für die sie sich eingetragen haben, in der Monats-, Wochen- und Eventansicht farblich hervorgehoben.
* **Links in Eventdetails**: sind nun als Links dargestellt und anklickbar.


-----


# 31.08.2016 - Lara 2.0

The 2.0 version of Lara has a lot of changes in the application architecture, introduces a couple of new features and bugfixes. 
With the upgrade the database schema will be partially changed and all existing events converted to the new standard. This change can not be rolled back afterwards.

_(German version below / Deutsche Version unten)_

## A short overview of major changes impacting the users:
* **Week view open for all**: guests can now use the week view too.
* **Internal event placeholders for guests**: internal events are now shown as blocked areas for guests - no details are shared, but a person can see, if the event is there and when. Members see further details after logging in. Removes the problem "I thought there's nothing on that day, but I wasn't logged in so nothing was shown to me."
* **The SAVE button is gone**: Schedule entries are now updated individually and without reloading the page. To save changes just hit Enter when you are finished or use the small green save icon that pops up when you start typing.
* **Server response**: If there was an error saving changes, a warning icon will appear near the entry - try again or refresh the page.
* **Autocomplete**: when you start typing a name Lara will suggest known users to match what you type (e.g. you type "ma" and Lara shows you "**Ma**xim(V)(bc-Club)", "**Ma**rta(A)(bc-café)" and other, including "Em**ma**nuel(A)(bc-Club)") - just click on the name to register this person for the shift. Same for clubs. We match on nicknames, not first or second name ;)
* **Comments, comments everywhere**: comments can now be added to any schedule entry, no matter if it's empty or occupied. Save with Enter or save icon as well.
* **More event varieties**: old "Tasks" ("Aufgaben") are converted to events of a type "task", which means they also get additional fields like "more info" and alike. New types: Information ("Memo"), Cleaning ("Fluten"), Marketing (Flyer & Co.), Presails ("Vorverkauf") are now a separate type of an event.
* **Everyone can create events/memos**: all logged in members can create events/memos for others to see (restricted to certain types), but only as internal events. Everyone can edit/delete events they created, but not other. Marketing and section management can create events of all types and make events created by other members visible for guests, change event type, or edit/delete it. Announce your birthday party, add a memo about a football match next day, or create events of the next week to help out the marketing team - all is possible now.
* **Management can see more logs**: section management can now access Lara logs and see, who logged in when, did what changes and when, etc. A list of changes for every event (who added/removed someone from the schedule) is still visible to all logged in users.
* **Events can be shown to both sections**: added correct event filtering - now events can be shown to one or both sections (checkboxes by event creation/editing). Useful for cleaning, marketing, info, birthdays and so on.
* **Templates now save all data**: Templates now save not only a list of schedule entries, but also the title, times, filtering, further details and so on.
* **Different defaults in event creation depending on who you are**: if you create an event, event times, section choice and so on have different default value for club and cafe (e.g. beginning at 12:00 or at 22:00). Now defaults are set according to the section you are a member in. (Hello Annika, sorry it took so long! ;) )
* **Some visual enhancements**: events are now color-coded according to their type. Many other small changes and improvements on the design side.
* **Bugfixes, oh so many bugfixes**:
 - one can't overwrite whole weeks with =FREI= if page wasn't fully loaded (this was a big issue)
 - editing an event no longer removes it from templates list
 - guests can't overwrite member entries/comments under certain circumstances
 - built some defences against bot attacks, they shouldn't be able to harass us any longer
 - can now comment on already occupied entries without removing the person first
* **Many other minor changes**


-----


## Kurze Übersicht der größten Änderung
* **Wochenansicht ist für alle offen**: Gäste können jetzt auch die Wochenansicht benutzen.
* **Interne Events für Gäste durch Platzhalter ersetzt**: sie werden nicht eingeloggten Nutzern als ausgegraute Blöcke angezeigt - keine Details sind sichtbar, außer daß an dem Tag um die und die Uhrzeit in der Sektion etwas stattfindet. Mitglieder sehen alles nach dem Einloggen. Damit wird der Fall "Ich dachte an dem Tag ist nichts geplant, weil ich nicht eingeloggt war und mir nichts gezeigt wurde" entfallen.
* **Die Taste "Speichern" ist weg**: Einträge in Dienstplänen werden jetzt einzeln und ohne Aktualisierung der Seite bearbeitet. Um Änderungen zu speichern soll man einfach tippen und danach "Enter" drücken, oder alternativ den kleinen grünen Hacken-Symbol anklicken, der neben dem Eintrag bei Äderungen erscheint.
* **Rückmeldung vom Server**: falls der Speichervorgang aus irgendwelchem Grund nicht geklappt hat, erscheint neben dem Dienstplaneintrag ein Warnsymbol - bitte nochmal verscuchen oder die Seite neu laden.
* **Autocomplete**: beim Eingeben des Namen in einem Dienstplaneintrag wird Lara Vorschläge machen, z.B. bei "ma" wird Lara "**Ma**xim(V)(bc-Club)", "**Ma**rta(A)(bc-café)" und andere vorschlagen, darunter sogar "Em**ma**nuel(A)(bc-Club)" - ein Klick auf den Namen trägt diese Person ein. Das Selbe gilt für Clubs. Wichtig: Lara kennt nur euere Clubnamen, keinen Vor- und Nachnamen - um Silvan zu erreichen, muss man "Ahmed" schreiben ;)
* **Kommentare, Kommentare überall**: sie können jetzt an beliebiger Stelle hinzugefügt werden, egal ob der Dienst leer oder besetzt ist.
* **Neue Veranstaltungstypen**: das alte Konzept von "Aufgaben" wurde überarbeitet - das sind jetzt vollständige Events, mit Anfangs- und Endezeiten, weiteren Infos, usw. Dazu bekommen "Infos", "Fluten", "Marketing" (Flyer drucken usw.) und "Vorverkauf" eigenen Typ.
* **Alle dürfen jetzt Events/Infos erstellen**: alle eingeloggte Nutzer (inkl. Kandidaten/Veteranen/usw.) dürfen Events erstellen (der Auswahl der Veranstaltungstypen ist begrenzt), die nur intern sichtbar sind. Jeder kann selbst erstellte Events auch ändern oder löschen (andere aber nicht). Marketingverantwortlichen und Clubleitung können Events von allen Typen erstellen und diese sowie von anderen Nutzern erstellte Events ändern, löschen, deren Typ anpassen, sie für Externe sichtbar machen. Kündige deine Geburtstagsfeier an, mach einen Hinweis auf ein Fussballspiel morgen oder erstelle das Programm für die kommende Woche, um das Marketingteam und Stellis etwas zu helfen - alles ist jetzt möglich!
* **Clubleitung kann weitere Logdateien einsehen**: wer hat sich wann eingeloggt, was erstellt/geändert und wann. Die Liste der Änderungen bei jeder Veranstaltung bleibt wie früher für alle eingeloggte Mitglieder sichtbar.
* **Events können jetzt beiden Sektionen gleichzeitig gezeigt werden**: die Filterung wurde angepasst - bei Erstellung von einem Event kann man auswählen, ob man nur einer oder beiden Sektionen anzeigen möchte. Nützlich fürs Fluten, sowie Geburtstagsfeier oder allgemeine Infos wie "Ende der Prüfungsanmeldung" usw.
* **Vorlagen kopieren jetzt alle Daten einer Veranstaltung**: es wird nicht nur die Liste der Dienste übertragen, sondern alle Titel, Uhrzeiten, weitere Infos usw.
* **Bei Erstellung werden Standardeinstellungen deiner Sektion angepasst**: Club und Café haben unterschiedliche "Normalwerte" für Veranstaltungen (z.B. Beginn um 12:00 beim Café und um 21:00 beim Club) - die Voreinstellungen werden jetzt bei Erstellung von neuen Events nach der Sektion gesetzt, in der der Nutzer Mitglied ist. Diese kann man jedoch natürlich auch ändern. (Hallo Annika, sorry daß es so lange gedauert hat ^_^ )
* **Designänderungen**: Events sind jetzt entsprechend dem Typ und Sektionzugehörigkeit farbkodiert. Es gibt auch mehrere kleine Interfaceänderungen.
* **Viele, ah so viele Fehlerbehebungen**: die wichtigsten:
 - man kann nicht mehr die ganze Woche mit =FREI= überschreiben, wenn die Seite nicht vollständig geladen wurde (das war ein großes wiederkehrendes Problem).
 - das Ändern von einem Event nimmt ihn nicht mehr von der Liste der Vorlagen weg.
 - Gäste können nicht mehr Einträge und Kommentare von Mitgliedern überschreiben (das war unter Umständen doch möglich).
 - extra Schutz gegen Bots eingebaut, sollte kein Problem mehr werden.
 - man kann Kommentare ändern, ohne davor die Person austragen und neu eintragen zu müssen.
* **Und sehr viele weitere kleine Änderungen.**