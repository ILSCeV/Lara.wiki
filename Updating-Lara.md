### A list of commands to run after pulling changes from Git

- composer install
- composer dump-autoload
- php artisan config:cache

- If not done earlier, you will probably want to clean the node_modules and reinstall all
dependencies like this:
```
rm -r node_modules
npm cache clean
npm install
```

- After that you can start the compilation of scss and js/ts files with
```
npm run dev
```