````
eval $(ssh-agent -s)
ssh-add ~/.ssh/github_key
git pull origin master
composer install --no-interaction --prefer-dist --optimize-autoloader
php artisan migrate --force --seed
````