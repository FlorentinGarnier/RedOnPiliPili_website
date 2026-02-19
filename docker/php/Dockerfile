FROM php:8.3-fpm-bookworm

WORKDIR /app

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
      git unzip \
      libpq-dev \
      libicu-dev \
      libpng-dev \
      libjpeg62-turbo-dev \
      libfreetype6-dev \
  && docker-php-ext-configure gd --with-freetype --with-jpeg \
  && docker-php-ext-install \
      pdo_pgsql \
      intl \
      gd \
  && rm -rf /var/lib/apt/lists/*

COPY docker/php/conf.d/php.ini /usr/local/etc/php/conf.d/zz-custom.ini
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

CMD ["php-fpm"]
