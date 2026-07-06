FROM php:8.4-apache


# Install common packages
RUN apt-get update && apt-get install --no-install-recommends -y \
        apt-transport-https \
        bzip2 \
        iputils-ping \
        locate \
        openssh-client \
        vim \
        wget \
        unzip \
        zip \
        rsync \
        git \
        gnupg \
        libjpeg-progs \
        optipng

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- \
        --install-dir=/usr/local/bin --filename=composer

# Install further packages and PHP extensions
RUN apt-get update && apt-get install --no-install-recommends -y \
        libfreetype6-dev \
        libicu-dev \
        libjpeg-dev \
        libmcrypt-dev \
        libpng-dev \
        libxml2-dev \
        libzip-dev \
        locales \
        locales-all \
        mariadb-client \
    && apt-get clean -y

RUN docker-php-ext-configure gd --with-freetype --with-jpeg

RUN docker-php-ext-install \
        bcmath \
        ctype \
        dom \
        exif \
        fileinfo \
        gd \
        gettext \
        iconv \
        intl \
        mysqli \
        opcache \
        session \
        simplexml \
        soap \
        xml \
        zip

RUN pecl install apcu
RUN docker-php-ext-enable apcu || :

RUN \
    docker-php-ext-configure pdo_mysql --with-pdo-mysql=mysqlnd \
    && docker-php-ext-install pdo_mysql \
    && docker-php-ext-enable pdo_mysql \




# Install NodeJS
RUN curl -sL https://deb.nodesource.com/setup_12.x | bash - \
    && apt-get update && apt-get install -y nodejs

# Fix server name warning
RUN echo 'ServerName localhost' \
    | tee /etc/apache2/conf-available/default-host.conf \
    && a2enconf default-host

RUN pecl install xdebug \
    && docker-php-ext-enable xdebug


# Enable Apache2 modules
RUN a2enmod rewrite vhost_alias


#mysql log fix:
RUN mkdir /var/log/mysql && chmod 777 /var/log/mysql
