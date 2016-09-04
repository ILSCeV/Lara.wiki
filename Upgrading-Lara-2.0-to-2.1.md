**(Wait for master branch update before doing anything. Contact [Maxim](https://github.com/4D44H) if you are not sure.)**

The 2.1 version of Lara has no major changes in the application architecture and should be simply added to an existing setup.

Nevertheless, to prevent data loss and make the transition as easy as possible, please follow this guide to install a clean new Lara 2.1, update the database to the new standard and then link them together.
All events/task and other data will remain in place and can still be accessed after the upgrade.

1. **Stop the application** to prevent further changes to the DB during the upgrade (run "php artisan down" in the "lara-vedst" folder via the command line)

2. Make a complete **backup of the production application** (folder "lara-vedst" by default)

3. Make a complete **backup of the database** (e.g. via "Data Export" in MySQL Workbench)

4. **Install a new instance of lara-vedst** with files from branch **"master"** following any installation guide from this wiki.
 - Make sure your new installation is in maintenance mode afterwards (run "php artisan down" in the "lara-vedst" folder via the command line)
 - (On Linux) Don't forget to change folder permission and restart the server afterwards.
 - Do not link the production database to the application until you have downloaded dependencies via "composer update"

5. **Run migrations:** 
 - 2016_04_30_043959_create_surveys_table
 - 2016_04_30_044127_create_survey_questions_table
 - 2016_04_30_044140_create_survey_answers_table
 - 2016_05_24_004251_create_survey_answer_cells_table
 - 2016_05_25_231442_create_survey_answer_options_table
 - 2016_06_23_192245_create_revisions
 - 2016_06_23_192255_create_revision_entries
 - 2016_07_04_142611_create_revision_object_relations

6. **Edit the following files manually** according to your production environment:
 - **environment variables in the file ".env"** located in the "lara-vedst" folder for things like application key, debugging on/off and database connection.
 - **"LoginController.php"** in "lara-vedst/app/Http/Controllers" to switch between Authentification workaround and your production auth routines

7. Run this once:
```$> php artisan cache:clear ```
```$> php artisan config:cache ```

8. **Restart the application** (run "php artisan up" in the "lara-vedst" folder via the command line)

This should be it. Keep flying :)