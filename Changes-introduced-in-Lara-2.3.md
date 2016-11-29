_(German version below / Deutsche Version unten)_

## New features and bugfixes:
* **Month view: whole weeks at beginning/end**: previously events were shown starting at the 1st of each month, which meant months beginning on a sunday had no events from monday to saturday shown. Now the whole week is loaded. 
* **Month view: past events mask fixed**: events on previous day are now also correctly shown as past events. 
* **Month and week view: filter state saved again**: fixed a bug preventing the section filter from being saved between page reloads.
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
* **Minor redesign**: reordered buttons in navigation bar and some mobile view fixes.
* **Multiple smaller bugfixes**. 

---


## Neue Funktionen und behobene Fehler: 
* **title**: description. 