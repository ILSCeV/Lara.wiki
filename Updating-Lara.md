### A list of commands to run after pulling changes from Git

- Install dependencies:
```
composer install
```

- Clear and update cache:
```
composer dump-autoload
php artisan config:cache
```

- JavaScript/TypeScript deployment (requires administrator rights):
```
(Linux) rm -r node_modules 
(Windows) rmdir node_modules /s /q
npm install
npm run dev
```