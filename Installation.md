* Copy all application files to the desired installation directory 
* Create a database
* Open application/config/production/database.php and add your database credentials 
* Open application/config/production/config.php and update your installation settings
If  you are on development/testing server, create the respective directories and copy the database.php and config.php there.
* Set your config option maintenance_mode to TRUE then run  `php index.php migration run` to run a new migration copy or just `php index.php migration run <version number>`  to upgrade to the latest migration.
* If you do not have command line access, run the daycare.sql script in your database 
* If you have CLI access, run  `php index.php migration seed <table (optional)>`
 
> The Table option can be left blank to run all available seeds.  

Available seed options: 

`php index.php migration seed users`- Create admin user 

`php index.php migration seed groups` - Create admin, manager, staff and parent groups 

 
> IMPORTNANT! Remember to set your application to production in index.php when setup is complete! You can also set environment in your .htaccess by adding SetEnv CI_ENV production 

You will have a default admin user to login into your application for the first time. 

Email: admin@app.com 

Password: password 

> IMPORTANT! Remember to reset the password for the default admin account!

## Upgrading from 2.1.0 to 2.1.1

* Backup your config folder and overwrite everything else.
* Replace your config.php and database.php
* edit your index.php and set environment to development
* If you have terminal/ssh access, `php index.php migration run`.
* If not using terminal/ssh, then use the daycare.sql script included. Scroll down and you will see where version 2.1.1 changes begin. Copy the SQL commands from that point onward and run them against your database.
