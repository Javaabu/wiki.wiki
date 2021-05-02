````
git checkout .
git pull origin master
composer install --no-interaction --prefer-dist --optimize-autoloader
echo "" | sudo -S service php7.1-fpm reload

if [ -f artisan ]
then
    php artisan migrate --force --seed
fi

npm run prod
````

### For WordPress
```
cd /home/tmv/tmv.javaabu.net
git pull origin main
rm -rf ./public/wp-content/themes/tm-theme
rm -rf ./public/wp-content/plugins/tm-plugin
cp -rf ./tm-theme ./public/wp-content/themes
cp -rf ./tm-plugin ./public/wp-content/plugins

( flock -w 10 9 || exit 1
    echo 'Restarting FPM...'; sudo -S service $FORGE_PHP_FPM reload ) 9>/tmp/fpmlock
```
