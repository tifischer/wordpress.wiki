XAMPP openssl may interfere with composer install

https://getcomposer.org/download/

>composer global require "laravel/installer"

Make sure to place the ~/.composer/vendor/bin directory in your PATH so the laravel executable can be located by your system.

laravel new command will create a fresh Laravel installation in the directory you specify
ex. >laravel new blog


