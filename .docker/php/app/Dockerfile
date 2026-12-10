ARG PHP_VERSION=8.5
FROM php:${PHP_VERSION}-fpm

# ---------------------------------------------------------------------------- #
# 1. Persistent system dependencies                                            #
# ---------------------------------------------------------------------------- #
RUN apt-get update \
 && apt-get install -y --no-install-recommends --no-install-suggests \
    $PHPIZE_DEPS \
    bison \
    libtool \
    # Version control for Composer packages
    git \
    # HTTP client library
    curl \
    # Required for GD extension (image processing)
    libpng-dev \
    # Required for mbstring extension (multibyte strings)
    libonig-dev \
    # Required for ZIP extension
    libzip-dev \
    # Imagick
    libmagickwand-dev \
    libjpeg62-turbo-dev \
    libfreetype-dev \
    # Required for Intl extension
    libicu-dev \
    # Archive utilities for package management
    zip \
    unzip \
    libmemcached-dev \
    libssl-dev \
    zlib1g-dev \
    msmtp \
    bash \
    less \
  # Drop the apt lists in the same layer so they never ship in the image.
  && rm -rf /var/lib/apt/lists/* \
;

# ---------------------------------------------------------------------------- #
# 2. PHP extensions                                                            #
# ---------------------------------------------------------------------------- #

RUN docker-php-ext-configure gd --with-jpeg --with-freetype \
 && docker-php-ext-install -j "$(nproc)" \
    exif \
    gd \
    intl \
    mysqli \
    pdo_mysql \
    zip \
;

# Install Redis extension.
RUN pecl install redis \
    && docker-php-ext-enable redis \
;

# ---------------------------------------------------------------------------- #
# 3. Binaries copied from pinned images                                        #
# ---------------------------------------------------------------------------- #
COPY --from=composer/composer:2.11-bin /composer /usr/bin/composer
COPY --from=ghcr.io/php/pie:bin /pie /usr/bin/pie
# Keep each install explicit so adding one does not rebuild the others.
RUN pie install xdebug/xdebug
RUN pie install imagick/imagick
COPY --from=wordpress:cli-3.0-php8.5 /usr/local/bin/wp /usr/local/bin/wp

# ---------------------------------------------------------------------------- #
# 4. Static PHP ini written inline (stable)
# ---------------------------------------------------------------------------- #
# set recommended PHP.ini settings
# excluding opcache due https://github.com/docker-library/wordpress/issues/407
# https://wordpress.org/support/article/editing-wp-config-php/#configure-error-logging
RUN { \
	# https://www.php.net/manual/en/errorfunc.constants.php
	# https://github.com/docker-library/wordpress/issues/420#issuecomment-517839670
		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; \
		echo 'display_errors = Off'; \
		echo 'display_startup_errors = Off'; \
		echo 'log_errors = On'; \
		echo 'error_log = /dev/stderr'; \
		echo 'log_errors_max_len = 1024'; \
		echo 'ignore_repeated_errors = On'; \
		echo 'ignore_repeated_source = Off'; \
		echo 'html_errors = Off'; \
} > /usr/local/etc/php/conf.d/error-logging.ini

# ---------------------------------------------------------------------------
# 6. Local config files (most frequently edited — kept last)
# ---------------------------------------------------------------------------- #
COPY ./.docker/mailpit/msmtprc /etc/msmtprc
RUN chmod 644 /etc/msmtprc
COPY ./.docker/php/conf.d/*.ini /usr/local/etc/php/conf.d/
