# laravel-reverb

Building a Project with Laravel + Reverb + React + Tailwind + Radix UI + Shadcn Admin

PHP 8.4

# Commands

```

-- Create App

laravel new laravel-reverb --react

-- Edit composer.json 

"require": { 
    "ext-pdo_sqlite": "*",
    "ext-sqlite3": "*"
}

composer update
npm run build

-- Run Backend

php artisan serve --port=8080
php artisan serve

-- Run Frontend

npm run dev

-- Run Frontend and Backend

composer run dev

-- Docker

docker build -t laravel-reverb -f Dockerfile .

docker run -itd \
--restart unless-stopped \
--name laravel-reverb \
--hostname laravel-reverb.local \
-p 80:80 \
laravel-reverb

```

# Links
