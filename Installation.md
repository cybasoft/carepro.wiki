**From version 2.1.6, we no longer provide the daycare.sql database file. You will need CLI access to perform installation and upgrades**

* Copy all application files to the desired installation directory
* For upgrades, you can skip overwriting `/system` directory. You can also skip any existing directory inside `/assets/plugins`.
* Create a database
* Open `application/config/production/database.php` and add your database credentials 
* Open `application/config/production/config.php` and update your installation settings
If  you are on development/testing server, create the respective directories and copy the database.php and config.php there.
* Run  `php index.php migration run` to run a new migration copy or just `php index.php migration run <version number>`  to upgrade to the latest migration.
* In production mode, run `php indx.php migration run force` 
* Run  `php index.php migration seed <table (optional)>`
 
> The Table option can be left blank to run all available seeds.  

Available seed options: 

`php index.php migration seed users`- Create admin user 

`php index.php migration seed groups` - Create admin, manager, staff and parent groups 

 
> IMPORTNANT! Remember to set your application to production in index.php when setup is complete! You can also set environment in your .htaccess by adding `SetEnv CI_ENV production`

After seeding, you will have a default admin user to login into your application for the first time.

> Email: admin@app.com 

> Password: password 


> IMPORTANT! Remember to reset the password for the default admin account!

> You can reload migrations by running `php index.php migration refresh`. You must be in development environment. All data will be lost

## Upgrading to 2.1.2

* Backup your config folder and overwrite everything else
* Edit your `application/config/config.php` and `application/config/database.php`
* Set environment to 'development' in index.php
* From command line run `php index.php migration run` (recommended)
* Set environment back to 'production' in index.php
* If not using command line, use the daycare.sql script included. Copy script from comment --version 2.1.1 and run the SQL commands against your database.
* Move all directories inside /assets/uploads/users (pickup, parents, children)  to /assets/uploads/. Delete staff directory.  Your /assets/uploads directory should now have children, content, photos, pickup, users.
* Login as admin and update settings (refer to your config.php that you backed up)
* Re-upload logo and invoice logo

## Upgrading from 2.1.0 to 2.1.1

* Backup your config folder and overwrite everything else.
* Replace your config.php and database.php
* Edit your index.php and set environment to development
* If you have terminal/ssh access, `php index.php migration run`.
* Change environment back to production in your index.php
* If not using terminal/ssh, then use the daycare.sql script included. Scroll down and you will see where version 2.1.1 changes begin. Copy the SQL commands from that point onward and run them against your database.
