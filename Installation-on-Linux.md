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
 

## Installation on a CentOS production server##
```"$>" stands for console commands```

1. Install the server, e.g.: ```$> yum install httpd mariadb-server php php-ldap php-mysql```

2. Install Composer: 
  - open directory: ```$> cd /usr/local/bin/ ```
  - download composer: ```$> php -r "readfile('https://getcomposer.org/installer');" | php``` 
  - add a symbolic link: ```$> ln –s /usr/local/bin/composer.phar /usr/local/bin/composer```.

3. Install git: ```$> yum install git```

4. Copy lara-vedst files with git:
  - open directory: ```$> cd /var/www/```
  - clone repository with git: ```$> git clone https://github.com/4D44H/lara-vedst.git ```

5. Update dependencies: ```$> composer update``` 
*(this one can take some time - don't worry, make some tea)*

6. Change permissions: 
  - ```$> cd /var/www```
  - ```$> chown -R apache:apache lara-vedst/```
  - ```$> chmod -R 755 lara-vedst/```
  - ```$> chmod -R 777 lara-vedst/storage```

7. To hide "/lara-vedst/public" path:
  - open the Apache Server config (*actual filename may vary*): ```$> vi /etc/httpd/conf.d/laravel.conf```
  - type ```i``` to enter editing mode
  - change ```DocumentRoot``` to ```DocumentRoot "var/www/lara-vedst/public"```
  - hit ```<ESC>``` to exit editing mode
  - type ```:x``` and hit ```<Return>``` to exit *vi*

7. Restart the server: ```$> /etc/init.d/httpd restart```

8. Create a MySQL database named "lara-vedst":
  - switch to MySQL: ```$> mysql –u root –p```
  - create new database named "lara-vedst": ```$> create database lara-vedst```
  - update database schema from /lara-vedst folder: ```$> php artisan migrate --seed```

9. Edit environment variables in the file ```.env``` located in ```/var/www/lara-vedst/```:
  - set "APP_ENV=production"
  - set "APP_DEBUG=false" 
  - enter new random key to "APP_KEY=" (32 signs)
  - set "DB_HOST", "DB_DATABASE", "DB_USERNAME" and "DB_PASSWORD" to your database credentials

10. For development purposes a workaround is built into the LoginController which assigns a random dummy-user at each login event, ignoring login/password input from user. Change it to the your actual authentification routine.
