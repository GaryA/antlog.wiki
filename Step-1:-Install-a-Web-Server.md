# Web Server #
AntLog requires a web server to run. The most common web server is Apache, but AntLog should also run happily on Lighttpd or Nginx. Only the installation and setup of Apache is covered in this guide.

Note that AntLog requires a web server even if it is to be used on a single machine.

## XAMPP ##
The simplest way to install the Apache webserver (plus mySQL and PHP) is to install [XAMPP](https://www.apachefriends.org/download.html). If you don't want to go to the bother of installing XAMPP as such, you can install it as a [Portable App](http://portableapps.com/apps/development/xampp). The portable App is not the latest version of XAMPP but it is recent enough for the needs of AntLog.

XAMPP is available for Windows, OSX and Linux. Most Linux distributions provide Apache, mySQL and PHP packages so you may wish to use those versions instead.

Once XAMPP is installed, you have to start the server. In Windows, run `xampp_start.exe` in the XAMPP installation folder. To check that the server is running, open a web browser and enter `http://localhost` into the address bar. You should see the XAMPP welcome page to confirm that everything is working correctly.

## mySQL ##
mySQL is the database used to store all of AntLog's data. mySQL is automatically installed as part of XAMPP, so there should be nothing to do.

From the XAMPP welcome page, phpMyAdmin can be accessed from the menu on the left-hand side to test and administer the database.

## PHP ##
PHP is also installed as part of XAMPP. Open a command-line window and change to the folder where XAMPP is installed, then to the php folder below it. Run `php --version` and if all is well you will see the PHP version and copyright messages. Note that AntLog requires PHP version 5.4 or later.