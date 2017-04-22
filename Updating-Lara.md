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

- You will probably want to clean the node_modules and reinstall all
dependencies. You will need administrator rights. Ref.: https://github.com/ILSCeV/Lara/commit/7ec8728dbf9e44fb12c8ff2daadc28a9caf42129
```
(Linux) rm -r node_modules 
(Windows) rmdir node_modules /s
npm cache clean
npm install
```

- After that you can start the compilation of scss and js/ts files with
```
npm run dev
```