## Requirements
- MySQL Database
- Apache Server
 - in ```httpd.conf```, uncomment rewrite module: ```LoadModule rewrite_module modules/mod_rewrite.so``` 
 - then uncomment MySQL extensions: ```extension=php_pdo_mysql.so```, ```extension=mysqli.so```
- PHP >= 5.6.4
 - OpenSSL PHP Extension
 - PDO PHP Extension
 - Mbstring PHP Extension
 - Tokenizer PHP Extension
 - XML PHP Extension
- Composer

- Laravel Framework is already included in this repository.
 

## Installation on a CentOS production server
```"$>" stands for console commands```

1. Install the server, e.g.: ```$> yum install httpd mariadb-server php php-ldap php-mysql```

2. Install Composer: 
    - open directory: ```$> cd /usr/local/bin/ ```
    - download composer: ```$> php -r "readfile('https://getcomposer.org/installer');" | php``` 
    - add a symbolic link: ```$> ln –s /usr/local/bin/composer.phar /usr/local/bin/composer```.

3. Install git: ```$> yum install git```

4. Copy Lara files with git:
    - open directory: ```$> cd /var/www/```
    - clone repository with git: ```$> git clone https://github.com/ILSCeV/Lara.git ```

5. Update dependencies: ```$> composer install``` 
*(this one can take some time - don't worry, make some tea)*

6. Change permissions: 
    - ```$> cd /var/www```
    - ```$> chown -R apache:apache Lara/```
    - ```$> chmod -R 755 Lara/```
    - ```$> chmod -R 777 Lara/storage```
    - ```$> chmod -R 777 Lara/bootstrap/cache```

7. To hide "/Lara/public" path:
    - open the Apache Server config (*actual filename may vary*): ```$> vi /etc/httpd/conf.d/httpd.conf```
    - type ```i``` to enter editing mode
    - change ```DocumentRoot``` to ```DocumentRoot "var/www/Lara/public"```
    - hit ```<ESC>``` to exit editing mode
    - type ```:x``` and hit ```<Return>``` to exit *vi*

7. Restart the server: ```$> /etc/init.d/httpd restart```

8. Create a MySQL database named "lara":
    - switch to MySQL: ```$> mysql –u root –p```
    - create new database named "lara": ```$> create database lara```
    - update database schema from /Lara/ folder: ```$> php artisan migrate --seed``` 
    - (**Skip this step if you are using an existing production DB** or you will overwrite the data.)

9. Rename the file ```.env.example``` located in ```/var/www/Lara/``` into ```.env``` and edit environment variables:
    - set "APP_ENV=production" _(or e.g. "development" depending on your context)_
      - For development purposes a workaround is built into the LoginController which assigns a random dummy-user at each login event, ignoring login/password input from user. It's activated if the "APP_ENV"-variable is set to "development".
    - set "APP_DEBUG=false" _(or "true" for development)_
    - set a new application key with ```$> php artisan key:generate```
    - set "DB_HOST", "DB_DATABASE", "DB_USERNAME" and "DB_PASSWORD" to your database credentials

10. For **development** only:
Install Node (https://nodejs.org/en/) then run (in the /Lara/ directory):
    - ```$> npm install ```
    - ```$> npm install --global gulp```
    - ```$> gulp ```
    - This will install typescript and gulp and running gulp will compile the typescript sources to the ```bundle.js``` file in ```/public/bin/```. Note that installing all dependencies may take a while but you can already proceed with the next steps.

12. Run this once:
```$> php artisan config:cache ```