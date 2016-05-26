The 2.0 version of Lara has a lot of changes in the application architecture, introduces a couple of new features and bugfix. 
With the upgrade the database schema will be partially changed and all existing events converted to the new standard. This change can not be rolled back afterwards.

## A short overview of major changes impacting the users:
* **Week view open for all**: guests can now use the week view too.
* **Internal event placeholders**: internal events are now showing a placeholders for guests - no details are shared, but a person can see, if the event is there and when. Members see further details after logging in.
* **The SAVE button is gone**: Schedule entries are now updated individually and without reloading the page. To save changes just hit Enter when you are finished or use the small green save icon that pops up when you start to type.
* **Server response**: If there was an error sending changes to server, a warning icon will appear near the entry - try again or refresh the page.
* **Autocomplete**: when you start typing a name Lara will suggest known users to match what you type - just click on the name to register this person for the shift. Same for clubs.
* **Comments everywhere**: comments can now be added to any schedule entry, even empty ones and after entering the name. Save with Enter or save icon as well.
* **Management can see logs**: Club management can now access Lara logs and see, who did what changes and when.


---- THIS IS WORK IN PROGRESS, will update later ----


* Converted tasks to events of a certain type, added various types, allowed members to create some of them for internal use. Those can be converted to public events by marketing oder management.
* Members with normal rights may create/edit/delete events/tasks they created, marketing and management - all events
* Added correct event filtering - now events can be shown to multiple clubs (checkboxes). Also added more colours.
* Multiple visual changes, mostly minor ones.