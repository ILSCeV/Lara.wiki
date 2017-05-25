### A list of commands to run after pulling changes from Git

- Install dependencies:
```
composer install
```

- Clear and update cache:
```
composer dump-autoload
php artisan view:clear
php artisan config:cache
```

- JavaScript/TypeScript deployment (requires administrator rights):
```
(Linux) rm -r node_modules 
(Windows) rmdir node_modules /s /q
npm install
npm run dev
```

- Migrate database changes (if it throws an error "base table already exist" - the easiest way is to manually delete the "old" migrations from /database/migrations/, run the artisan command below, and then restore the files):
```
php artisan migrate
```