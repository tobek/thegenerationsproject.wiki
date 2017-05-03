* [Codebase Overview](#codebase-overview)
* [Initialization](#initialization)
    * [Summary](#summary)
    * [Setting up local Nginx/PHP-FPM server](#setting-up-local-nginxphp-fpm-server)
    * [Set up local MySQL database](##set-up-local-mysql-database)
    * [Set up .env config](#set-up-env-config)
    * [Install PHP dependencies (like WordPress) with Composer](#install-php-dependencies-like-wordpress-with-composer)
    * [Install frontend dependencies](#install-frontend-dependencies)
    * [Copying images from production server](#copying-images-from-production-server)
    * [Run a local development server](#run-a-local-development-server)
* [Maintenance](#maintenance)
    * [Installing/updating plugins](#installingupdating-plugins)
* [Deployment](#deployment)

# Codebase overview

See [Roots Bedrock](https://roots.io/bedrock/) docs for details about the overall stack and architecture.

The bulk of the site is in the TGP theme at `web/app/themes/tgp-theme` - see [Roots Sage](https://roots.io/sage/) docs for an overview of the theme.

# Initialization

### Summary

The site uses the following stack:

- Nginx & PHP-FPM to serve up files
- PHP & WordPress
- Composer for managing PHP dependencies (actual WP installation, plugins, etc)
- Gulp and Bower (Node.js) for frontend asset build
- SASS (Ruby) for CSS pre-processing

Once everything in the stack is installed (use Homebrew on OS X), the basic initialization is:

- Set up local server (nginx+php-fpm)
- Set up local MySQL database (with data cloned from production)
- Set up `.env` file in root of codebase for DB credentials and other constants
- `composer install` in root of codebase
- `npm install` and `bower install` in theme directory (`web/app/themes/tgp-theme`)
- `gulp watch` to run a local development server

The "deployment" procedure, which is really not very good but is ok for now, is (assuming no dependency changes, no new plugins, etc.):

- Commit to Git and push to origin master
- SSH into prod server
- `cd /var/www/thegenerationsproject.info`
- `git pull`
- `cd web/app/themes/tgp-theme && gulp --production`

Now for more details.

### Setting up local Nginx/PHP-FPM server

Install Nginx, PHP, and PHP-FPM.

##### Nginx

Example Nginx server block you can put in `/etc/nginx/nginx.conf` (I think it's `/usr/local/etc/nginx/nginx.conf` on OS X):

    server {
        listen 80;

        server_name local.thegenerationsproject.info;

        access_log   /var/log/nginx/tgp.access.log;
        error_log    /var/log/nginx/tgp.error.log;

        root /home/YOUR_USER/PATH_TO_REPO/thegenerationsproject/web;
        index index.html index.php;

        client_max_body_size 16M;

        location / {
                try_files $uri $uri/ /index.php?$args;
        }

        location ~ \.php$ {
                include fastcgi_params;
                fastcgi_pass   127.0.0.1:9090;
                fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
                try_files $uri =404;
        }
    }

Important things to note:

- Whatever server name you choose (`local.thegenerationsproject.info` above) would have to be directed to to `127.0.0.1` in `/etc/hosts`
- The `root` directory needs to point to the `web` folder inside the codebase
- `fastcgi_pass 127.0.0.1:9090` needs to match your PHP-FPM settings

##### PHP-FPM

IIRC, the only settings I had to change for PHP-FPM was to tell it what user & group to use, and to make sure the `listen` directive was `listen = 127.0.0.1:9090`. If you have issues with this you can change it, just make sure you also change `fastcgi_pass` in Nginx config. Config file is `/etc/php/php-fpm.d/www.conf` on Linux, not sure where on OS X.

##### Test it out

Restart Nginx and PHP-FPM services and go to `local.thegenerationsproject.info` (or whatever server name you chose) and you should hit the `web/index.php` file in the codebase, which will be really broken cause nothing else is set up yet, but the page should load.

### Set up local MySQL database

Install and set up MySQL and log in as root, and do `CREATE DATABASE tgp;`.

(on OS X I ran into this issue: <http://stackoverflow.com/questions/4219970/warning-mysql-connect-2002-no-such-file-or-directory-trying-to-connect-vi>).

##### Getting database dump from production

First, create a dump by logging in to production and using `mysqldump`:

    ssh ubuntu@52.5.137.30 -i ~/.ssh/tgp-ubuntu-1.pem
    mysqldump -u root -p tgp > tgp-dump.sql

(root credentials for MySQL on that machine can be found in `/var/www/thegenerationsproject.info/.env`)

Next, log out, and from your local machine, you can grab the database dump using `scp` for instance:

    scp -i ~/.ssh/tgp-ubuntu-1.pem ubuntu@52.5.137.30:tgp-dump.sql tgp-dump.sql

And you can then load it into your local DB:

    mysql -u root -p tgp < tgp-dump.sql

### Set up `.env` config

Get started by running `cp .env.example .env` in the root of the codebase. Then edit that file to include DB credentials and other constants.

Make sure to set `WP_HOME` to `http://local.thegenerationsproject.info` or whatever your local URL is.

### Install PHP dependencies (like WordPress) with Composer

Composer is to PHP like npm is to Node.js. Checkout the `composer.json` file - in particular the `wpackagist-plugin` dependencies are WordPress plugins.

Install Composer on your machine, and then run `composer install`.

There is one plugin that required extensive modification to one file, so (this is a bit of a hack), make sure to run the following to overwrite the plugin file:

    cp tgp-theme/templates/gss_html-override.php web/app/plugins/gallery-slideshow/gss_html.php

You should now be able to visit a working local copy of the site, although JS and CSS will be broken, and images will be missing.

### Copying images from production server

We can use `scp` again to get media uploads that are referenced by the DB dump we got.

From the root directory of the repo (not `tgp-theme/`) run:

    scp -r -i ~/.ssh/tgp-ubuntu-1.pem ubuntu@52.5.137.30:/var/www/thegenerationsproject.info/web/app/uploads/* web/app/uploads/

It could take 5-10 minutes.

### Install frontend dependencies

Make sure Node.js is installed, and Bower as a global package, then:

    cd tgp-theme # this is actually a symlink to web/app/themes/tgp-theme
    npm install
    bower install

### Run a local development server

Make sure Gulp is installed, and run (from the `tgp-theme` folder): `gulp watch`.

If everything is working and running you should see a fully functioning version of the site. `gulp watch` ensures that whenever you make a change, files are automatically compiled and your browser window refreshes.

# Maintenance

Site update instructions for stuff you can do via the CMS are here: <https://docs.google.com/document/d/1GOxMhFYFOtZqujv7tEDAiI3CbF0ZnWY6SkW4oYFNHqc/edit>

### Installing/updating plugins

1. Find the name and version # of the plugin you want to install (or change version # of an existing plugin)
2. Add `wpackagist-plugin/PLUGIN-NAME` to `composer.json`
3. Run `composer install`
4. Sadly, since this overwrites existing plugins, this hack has to be run again: `cp tgp-theme/templates/gss_html-override.php web/app/plugins/gallery-slideshow/gss_html.php`

Steps #3 and #4 will have to be run on the production server during deployment, after pulling in the latest code.

# Deployment

- Commit to Git and push to origin master
- SSH into prod server
- `cd /var/www/thegenerationsproject.info`
- `git pull`
- (Only if `composer.json` has been updated):
    - `composer install`
    - `cp tgp-theme/templates/gss_html-override.php web/app/plugins/gallery-slideshow/gss_html.php`
- `cd web/app/themes/tgp-theme`
- (Only if any new Gulp plugins used): `npm install`
- (Only if new Bower dependencies added): `bower install`
- `gulp --production` - this compiles and puts built assets into the `dist` directory
