## Requirements
- MySQL Database
- Apache Server
- PHP >= 5.4
 - Mcrypt PHP Extension
 - OpenSSL PHP Extension
 - Mbstring PHP Extension
 - Tokenizer PHP Extension
- Composer

- Laravel 5.0 is already included in this repository.
 

## Installation on XAMPP on Windows##

```"$>" stands for console commands (Start --> run --> cmd)```

1. Install XAMPP - https://www.apachefriends.org/index.html

2. Install Composer - https://getcomposer.org/Composer-Setup.exe

3. Install git - https://windows.github.com/

4. Copy all files from 4D44H/lara-vedst to *C:/xampp/htdocs/lara-vedst*, e.g. using *GitHub For Windows* - clone *4D44H/lara-vedst*

5. Open project directory in the console - ```$> cd c:/xampp/htdocs/lara-vedst``` and update dependencies - ```$> composer update``` 
*(this one can take some time - don't worry, make some tea)*

6. In the Apache Server config (httpd.conf) change ```DocumentRoot "C:/xampp/htdocs``` to ```DocumentRoot "C:/xampp/htdocs/lara-vedst/public"``` to hide "/lara-vedst/public" path.

7. Start both the server and the database, e.g. from XAMPP Control Panel

8. Create a new MySQL database named "lara-vedst" in XAMPP (e.g. by using http://127.0.0.1/phpmyadmin ) and update database schema - ```$> php artisan migrate --seed```

9. Edit environment variables in the file ```.env``` located in ```/var/www/lara-vedst/```:
  - set "APP_ENV=production" _(or e.g. "development" depending on your context)_
  - set "APP_DEBUG=false" 
  - enter new random key to "APP_KEY=" (32 signs)
  - set "DB_HOST", "DB_DATABASE", "DB_USERNAME" and "DB_PASSWORD" to your database credentials

10. For development purposes a workaround is built into the LoginController which assigns a random dummy-user at each login event, ignoring login/password input from user. Change it to the your actual authentification routine.

11. Install Node(https://nodejs.org/en/) then run (in the lara-vedst directory):
  -  ```$> npm install ```
  - ```$> npm install --global gulp```
  -  ```$> gulp ```
  -  This will install typescript and gulp and running gulp will compile the typescript sources to the ```bundle.js``` file in ```/public/bin/```. Note that installing all dependencies may take a while but you can already proceed with the next steps.

12. Run this once:
```$> php artisan config:cache ```

13. Do this on deploying to **PRODUCTION ONLY**:	
 - remove `/logs` route from `/App/Http/routes.php`
 - remove `rap2hpoutre/laravel-log-viewer` from `composer.json` and `config/app.php`
 - update dependencies: ```$> composer update```

14. **ATTENTION:** Do this on deploying to **DEVELOPMENT ONLY** or **ONLY on the very FIRST PRODUCTION DEPLOYMENT**:	
> *******************************************************************************
> IF YOU RUN ANY OF THE FOLLOWING COMMANDS ON A PRODUCTION SERVER YOU WILL DELETE THE WHOLE DATABASE!
> STOP HERE IF YOU ARE IN PRODUCTION. YOU HAVE BEEN WARNED.
> *******************************************************************************

```$> php artisan migrate:refresh --seed ```