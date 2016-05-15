XAMPP openssl may interfere with composer install

https://getcomposer.org/download/

>composer global require "laravel/installer"

Make sure to place the ~/.composer/vendor/bin directory in your PATH so the laravel executable can be located by your system.  
>export PATH="$PATH:~/.composer/vendor/bin"

>sudo mv composer.phar /usr/local/bin/composer

laravel new command will create a fresh Laravel installation in the directory you specify
ex. >laravel new blog

Starting from scratch...with all distribution code
>composer create-project laravel/laravel your-project-name --prefer-dist

Exisiting
install local LAMP http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/

Add websites to /Library/WebServer/Documents/

Apache

The framework ships with a public/.htaccess file that is used to allow URLs without index.php. If you use Apache to serve your Laravel application, be sure to enable the mod_rewrite module.

If the .htaccess file that ships with Laravel does not work with your Apache installation, try this one:

Options +FollowSymLinks
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]

more info at https://laravel.com/docs/5.1#installation
