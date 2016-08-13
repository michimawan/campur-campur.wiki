## setup project with cakephp

1. download app
`composer.phar create-project --prefer-dist cakephp/app <app_name>`

2. setup database

3. configure vhost on LAMPP or do 'bin/cake server'

4. open the browser and let's bake


* creating migration
`bin/cake bake migration <name migration>`

* migrate the migration
`bin/cake migrations migrate`

* create seeder
`bin/cake bake seed <seed name>`

* run seeder
`bin/cake migrations seed`

* change the security salt on 'config/app.php'
generate md5 sum by:
`echo -n <some string> | md5sum`

[optional]
* set the asset timestamp on 'config/app.php'

* bake all MVC
`bin/cake bake all <model>`