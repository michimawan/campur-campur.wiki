Hi, to install laravel we need composer to do all the stuff

## Install Composer
Download composer
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === 'e115a8dc7871f15d853148a7fbac7da27d6c0030b848d9b3dc09e2a0388afed865e6a3d6b3c0fad45c48e2b5fc1196ae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

now, to make composer accessible from global (we can call it everywhere)
```
mv composer.phar /usr/local/bin/composer
```

to verify composer can be accessed globally, you can type
```
composer -v
```
***
## Install Laravel
When you have composer installed, you can choose this two type (copied from laravel documentation)


### Via Laravel Installer

First, download the Laravel installer using Composer:
```
composer global require "laravel/installer"
```
Make sure to place the `~/.composer/vendor/bin` directory (or the equivalent directory for your OS) in your `$PATH` so the `laravel` executable can be located by your system.

Once installed, the `laravel new` command will create a fresh Laravel installation in the directory you specify. For instance, `laravel new blog` will create a directory named `blog` containing a fresh Laravel installation with all of Laravel's dependencies already installed:
```
laravel new blog
```
### Via Composer Create-Project

Alternatively, you may also install Laravel by issuing the Composer `create-project` command in your terminal:
```
composer create-project --prefer-dist laravel/laravel blog
```
### Directory Permissions

After installing Laravel, you may need to configure some permissions. Directories within the `storage` and the `bootstrap/cache` directories should be writable by your web server or Laravel will not run. If you are using the Homestead virtual machine, these permissions should already be set.

