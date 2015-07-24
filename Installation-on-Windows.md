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

*At this point you should be able to run Lara VedSt without error here: http://127.0.0.1/ or http://localhost/*

*For development purposes a workaround is built into the LoginController which assigns a random dummy-user at each login event, ignoring login/password input from user.*