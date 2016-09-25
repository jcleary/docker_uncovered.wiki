Chattr is a small app I built to help demonstrate how simple and yet powerful Docker can be. It's a polling app that allows anonymous participants to vote questions. The app requires three services to run:

* *web* - the PHP app running under Apache.
* *db* - A MySQL instance used to record the questions and answers.
* *redis* - The in-memory data structure store which is used for keeping track of votes.

This is the `docker-compose.yml` file:

```yaml
version: '2'

services:
  web:
    build: .
    volumes:
      - .:/app
    links:
      - db
      - redis
    ports:
      - '80:80'

  db:
    image: mysql:5.5
    environment:
      MYSQL_ALLOW_EMPTY_PASSWORD: 'yes'
    ports:
      - '3306:3306'

  redis:
    image: redis:3.0
```

The `build: .` line instructs `docker-compose` to build an image using the Dockerfile found in the current directory. The Dockerfile looks like this:

```yaml
FROM php:5.6.24-apache

RUN requirements="zlib1g-dev libicu-dev git curl" \
    && apt-get update && apt-get install -y $requirements && rm -rf /var/lib/apt/lists/* \
    && docker-php-ext-install pdo_mysql \
    && docker-php-ext-install mysqli \
    && docker-php-ext-install intl \
    && docker-php-ext-install zip \
    && apt-get purge --auto-remove -y

RUN a2enmod rewrite
RUN a2dissite 000-default
ADD docker/apache/vhost.conf /etc/apache2/sites-enabled/default.conf
ADD docker/php/php.ini /usr/local/etc/php/php.ini

# Install composer
RUN curl -sS https://getcomposer.org/installer | php \
    && mv composer.phar /usr/bin/composer

WORKDIR /app
COPY composer.json composer.lock ./

RUN composer install -o

COPY . ./
```

Here is the app running locally:
[![asciicast](https://asciinema.org/a/7e8nv5rd2nhfghq6oc3vi2gqn.png)](https://asciinema.org/a/7e8nv5rd2nhfghq6oc3vi2gqn)