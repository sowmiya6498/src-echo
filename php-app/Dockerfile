# Base image with Apache + PHP
FROM php:8.1-apache

# Install PHP extensions needed for MySQL
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Enable Apache mod_rewrite (useful for PHP apps)
RUN a2enmod rewrite

# Copy application code into Apache document root
COPY src/ /var/www/html/

# Set proper permissions
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html

# Expose Apache port
EXPOSE 80

# Start Apache
CMD ["apache2-foreground"]


# Ensure a harmless fallback index and correct permissions so Apache never 403s
RUN if [ ! -f /var/www/html/index.php ] && [ ! -f /var/www/html/index.html ]; then \
      cat > /var/www/html/index.php <<'PHP'; \
<?php echo "OK"; ?> \
PHP \
    ; fi \
 && chown -R www-data:www-data /var/www/html \
 && chmod -R 755 /var/www/html
