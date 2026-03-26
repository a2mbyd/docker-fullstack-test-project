# -----------------------------
# Development Laravel container
# -----------------------------
FROM php:8.4-fpm@sha256:888e807b1de2fc32ff430ede9ab64755a72a4bd99c80e7962d3b5fa4a84cd1d5

# Set working directory
WORKDIR /var/www

# Install system dependencies (dev tools included)
RUN apt-get update && apt-get install -y \
    git \
    curl \
    zip \
    unzip \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    libzip-dev \
    libpq-dev \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    vim \
    && docker-php-ext-configure gd \
        --with-freetype \
        --with-jpeg \
    && docker-php-ext-install \
        pdo \
        pdo_mysql \
        pdo_pgsql \
        mbstring \
        exif \
        pcntl \
        bcmath \
        gd \
        zip \
        opcache \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install Composer (pinned to 2.7.7)
COPY --from=composer:2.7.7 /usr/bin/composer /usr/bin/composer

# Copy composer files to leverage Docker cache
COPY composer.json composer.lock ./

# Install all dependencies (including dev)
RUN composer install --no-interaction --prefer-dist

# Copy the rest of the application
COPY . .

# Create directories if missing, then fix permissions
RUN mkdir -p storage/logs storage/framework/{sessions,views,cache} bootstrap/cache \
    && chown -R www-data:www-data /var/www \
    && chmod -R 775 storage bootstrap/cache

# Expose PHP-FPM port
EXPOSE 9000

# Start PHP-FPM
CMD ["php-fpm"]