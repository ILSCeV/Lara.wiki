### A list of commands to run after pulling changes from Git

---

You can call `php artisan lara:update`to run all these commands together.

---

- Install dependencies:
```
composer install
```

- Clear and update cache:
```
php artisan view:clear
php artisan config:cache
```

- JavaScript/TypeScript deployment (requires administrator rights):
```
npm install
npm run dev
```

- Migrate database changes (if it throws an error "base table already exist" - the easiest way is to manually delete the "old" migrations from /database/migrations/, run the artisan command below, and then restore the files):
```
php artisan migrate
```