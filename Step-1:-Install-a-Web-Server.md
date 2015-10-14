# Web Server #
AntLog requires a web server to run. The most common web server is Apache, but AntLog should also run happily on Lighttpd or Nginx. Only the installation and setup of Apache is covered in this guide.

Note that AntLog requires a web server even if it is to be used on a single machine.

## XAMPP ##
The simplest way to install the Apache webserver (plus mySQL and PHP) is to install [XAMPP](https://www.apachefriends.org/download.html). For running AntLog on Windows, it's easiest to install XAMPP as a  [Portable App](http://portableapps.com/apps/development/xampp). In fact both download routes take you to the SourceForge page where you can choose either version. Select the latest version from the list, then select the xampp-portable executable (currently `xampp-portable-win32-5.6.8-0-VC11-installer.exe`). Download and run the Windows installer and accept the default option to install to `c:\xampp`. 

XAMPP is also available for OSX and Linux. Most Linux distributions provide Apache, mySQL and PHP packages so you may wish to use those versions instead.

Once XAMPP is installed, you have to start the server. If using the Windows portable app, run `C:\xampp\xampp_start.exe`. To check that the server is running, open a web browser and enter `http://localhost` into the address bar. You should see the XAMPP welcome page to confirm that everything is working correctly.

## mySQL ##
mySQL is the database used to store all of AntLog's data. mySQL is automatically installed as part of XAMPP, so there should be nothing to do.

From the XAMPP welcome page, phpMyAdmin can be accessed from the menu on the left-hand side to test and administer the database.

## PHP ##
PHP is also installed as part of XAMPP. Open a command-line window and change to the folder where XAMPP is installed, then to the php folder below it. Run `php --version` and if all is well you will see the PHP version and copyright messages. Note that AntLog requires PHP version 5.4 or later.

### Enable openSSL ###
OpenSSL is only needed to install AntLog via Composer. It's not needed if you are installing by copying the zip file.
OpenSSL must be enabled in order for PHP to access `https://` sites - needed to install Composer and AntLog. 
Open the file `C:\xampp\php\php.ini` in a text editor such as Notepad. Search for the line  
```
;extension=php_openssl.dll
```
(around line 1000 - use the editor's search function!)  
Remove the semi-colon that comments out this line. Save and close the file.