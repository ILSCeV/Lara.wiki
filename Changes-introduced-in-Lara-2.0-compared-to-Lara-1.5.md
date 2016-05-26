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
* **Autocomplete**: beim Eingeben des Namen in einem Dienstplaneintrag wird Lara Vorschläge machen (z.B. bei "ma" and Lara shows you "**Ma**xim(V)(bc-Club)", "**Ma**rta(A)(bc-café)" und andere, darunter sogar "Em**ma**nuel(A)(bc-Club)" - just click on the name to register this person for the shift. Same for clubs. We match on nicknames, not first or second name ;)
* **Comments, comments everywhere**: comments can now be added to any schedule entry, no matter if it's empty or occupied. Save with Enter or save icon as well.
* **More event varieties**: old "Tasks" ("Aufgaben") are converted to events of a type "task", which means they also get additional fields like "more info" and alike. New types: Information ("Memo"), Cleaning ("Fluten"), Marketing (Flyer & Co.), Presails ("Vorverkauf") are now a separate type of an event.
* **Everyone can create events/memos**: all logged in members can create events/memos for others to see (restricted to certain types), but only as internal events. Everyone can edit/delete events they created, but not other. Marketing and section management can create events of all types and make events created by other members visible for guests, change event type, or edit/delete it. Announce your birthday party, add a memo about a football match next day, or create events of the next week to help out the marketing team - all is possible now.
* **Management can see logs**: section management can now access Lara logs and see, who did what changes and when.
* **Events can be shown to both sections**: added correct event filtering - now events can be shown to one or both sections (checkboxes by event creation/editing). Useful for cleaning, marketing, info, birthdays and so on.
* **Templates now save all data**: earlier templates saved only schedule entries. Now the title, times, filtering, further details and so on are also saved to the template.
* **Some visual enhancements**: events are now color-coded according to their type. Many other small changes and improvements on the design side.
* **Bugfixes, oh so many bugfixes**:
 - one can't overwrite whole weeks with =FREI= if page wasn't fully loaded (this was a big issue)
 - editing an event no longer removes it from templates list
 - guests can't overwrite member entries/comments under certain circumstances
 - guards built against bot attacks, shouldn't be an issue anymore
 - can now comment on already occupied entries without removing the person first
* **Many other minor changes**

## What comes next:
* **Statistics**: is next on my list, will be ready in June.
* **"Overviews"**: "show me all events of type "Fluten" for next 2 month? Here you go!" Will be ready in June, after statistics.
* **Responsive month view for mobile**: is being worked on by some students as part of a softwareproject at the University, will be ready in July.
* **"Surveys"**: remember those schedules we still use the old xxx.dp.il-sc.de for? Like t-shirt purchases, Clubfahrt and so on? Those "table views" with multiple columns/questions are being built right now by the same softwareproject as responsive month view, will be ready in July.
* **Many other cool features planned**, but not enough programmers to implement them soon. Want to know more? Ask [Maxim](https://github.com/4D44H)!