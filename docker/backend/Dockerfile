FROM php:8.3-apache

RUN apt-get update && apt-get install -y \
    git \
    unzip \
    zip \
    libzip-dev \
    libicu-dev

RUN docker-php-ext-install \
    mysqli \
    pdo \
    pdo_mysql \
    zip \
    intl
    
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

RUN a2enmod rewrite
 
COPY apache.conf /etc/apache2/sites-available/000-default.conf

WORKDIR /var/www/html