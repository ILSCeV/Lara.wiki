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

## What comes next:
* **Statistics**: is next on my list, will be ready in June.
* **"Overviews"**: "show me all events of type "Fluten" for next 2 month? Here you go!" Will be ready in June, after statistics.
* **Responsive month view for mobile**: is being worked on by some students as part of a softwareproject at the University, will be ready in July.
* **"Surveys"**: remember those schedules we still use the old xxx.dp.il-sc.de for? Like t-shirt purchases, Clubfahrt and so on? Those "table views" with multiple columns/questions are being built right now by the same softwareproject as responsive month view, will be ready in July.
* **Many other cool features planned**, but not enough programmers to implement them soon. Want to know more? Ask [Maxim](https://github.com/4D44H)!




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

## Was ist sonst geplant:
* **Statistik**: Nummer 1 auf meiner Liste, kommt im Juni.
* **"Übersichten"**: "Lara, kannst du mir alle Dienstpläne vom Typ "Fluten" für zwei kommende Monate zeigen? Hier!" oder "Wie wäre es mit allen Events vom 13.02.2016 bis 06.05.2016 mit dem Wort "Live" im Titel? Na klar!" - kommt im Juni, nach der Dienstestatistik.
* **Mobile Monatsansicht überarbeitet**: wird im Rahmen von einem Softwareprojekt an der Uni gerade entwickelt, kommt spätestens im Juli.
* **"Umfragen"**: erinnert ihr euch an diese Dienstpläne, die wir immer noch im alten DP unter xxx.dp.il-sc.de erstellen? Also Sachen wie T-Shirtbestellungen oder Clubfahrtanmeldungen? Diese Tabellenansicht mit mehreren "Fragen"/Spalten werden auch als Teil von dem Softwareprojekt implementiert - kommen auch im Juli.
* **Viele weitere Features sind geplant**, aber haben gerade noch nicht genug Programmierer dabei. Willst du mehr wissen? Schreibe [Maxim](https://github.com/4D44H) an! ;)