```bash
#!/bin/bash
cd /path/to/repo
git checkout .
git pull origin master
composer install --no-interaction --prefer-dist --optimize-autoloader
echo "" | sudo -S service php7.2-fpm reload

if [ -f artisan ]
then
    php artisan migrate --force --seed
fi

npm run prod
```