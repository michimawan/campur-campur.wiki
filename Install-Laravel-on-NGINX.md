This document is just a duplicate of [digitalocean.com](https://www.digitalocean.com/community/tutorials/how-to-install-laravel-with-an-nginx-web-server-on-ubuntu-14-04)

## Introduction
Laravel is a modern, open source PHP framework for web developers. It aims to provide an easy, elegant way for developers to get a fully functional web application running quickly.

In this guide, we will discuss how to install Laravel on Ubuntu 14.04. We will be using Nginx as our web server and will be working with the most recent version of Laravel at the time of this writing, version 4.2. (Edited by me, still work on Laravel 5.3)

## Install the Backend Components
The first thing that we need to do to get started with Laravel is install the stack that will support it. We can do this through Ubuntu's default repositories.

First, we need to update our local package index to make sure we have a fresh list of the available packages. Then we can install the necessary components:
```
sudo apt-get update
sudo apt-get install nginx php5-fpm php5-cli php5-mcrypt git
```
This will install Nginx as our web server along with the PHP tools needed to actually run the Laravel code. We also install git because the composer tool, the dependency manager for PHP that we will use to install Laravel, will use it to pull down packages.

## Modify the PHP Configuration
Now that we have our components installed, we can start to configure them. We will start with PHP, which is fairly straight forward.

The first thing that we need to do is open the main PHP configuration file for the PHP-fpm processor that Nginx uses. Open this with sudo privileges in your text editor:
```
sudo nano /etc/php5/fpm/php.ini
```
We only need to modify one value in this file. Search for the `cgi.fix_pathinfo` parameter. This will be commented out and set to "1". We need to uncomment this and set it to "0":
```
cgi.fix_pathinfo=0
```
This tells PHP not to try to execute a similar named script if the requested file name cannot be found. This is very important because allowing this type of behavior could allow an attacker to craft a specially designed request to try to trick PHP into executing code that it should not.

When you are finished, save and close the file.

The last piece of PHP administration that we need to do is explicitly enable the MCrypt extension, which Laravel depends on. We can do this by using the php5enmod command, which lets us easily enable optional modules:
```
sudo php5enmod mcrypt
```
Now, we can restart the php5-fpm service in order to implement the changes that we've made:
```
sudo service php5-fpm restart
```
Our PHP is now completely configured and we can move on.
***

## Configure Nginx and the Web Root
The next item that we should address is the web server. This will actually involve two distinct steps.

The first step is configuring the document root and directory structure that we will use to hold the Laravel files. We are going to place our files in a directory called `/var/www/laravel` (you can change it wherever you want, `e.g.: ~/my_project, ~/Workspace/my_project`

At this time, only the top-level of this path `(/var)` is created. We can create the entire path in one step by passing the `-p` flag to our `mkdir` command. This instructs the utility to create any necessary parent path elements needed to construct a given path:
```
sudo mkdir -p /var/www/laravel
```
Now that we have a location set aside for the Laravel components, we can move on to editing the Nginx server blocks.

Open the default server block configuration file with sudo privileges
```
sudo nano /etc/nginx/sites-available/default
```
Upon installation, this file will have quite a few explanatory comments, but the basic structure will look like this:
```
server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        root /usr/share/nginx/html;
        index index.html index.htm;

        server_name localhost;

        location / {
                try_files $uri $uri/ =404;
        }
}
```
This provides a good basis for the changes that we will be making.

The first thing we need to change is the location of the document root. Laravel will be installed in the `/var/www/laravel` directory that we created.

However, the base files that are used to drive the app are kept in a subdirectory within this called `public`. This is where we will set our document root. In addition, we will tell Nginx to serve any `index.php` files before looking for their HTML counterparts when requesting a directory location:
```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /var/www/laravel/public;
    index index.php index.html index.htm;

    server_name localhost;

    location / {
            try_files $uri $uri/ =404;
    }
}
```
Next, we should set the `server_name` directive to reference the actual domain name of our server. If you do not have a domain name, feel free to use your server's IP address.

We also need to modify the way that Nginx will handle requests. This is done through the `try_files` directive. We want it to try to serve the request as a file first. If it cannot find a file of the correct name, it should attempt to serve the default index file for a directory that matches the request. Failing this, it should pass the request to the `index.php` file as a query parameter.

The changes described above can be implemented like this:
```
server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        root /var/www/laravel/public;
        index index.php index.html index.htm;

        server_name `server_domain_or_IP`;

        location / {
                try_files $uri $uri/ `/index.php?$query_string`;
        }
}
```