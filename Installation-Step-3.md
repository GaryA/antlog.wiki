There are some steps needed to configure AntLog and the database that it uses before it is ready for use.

## Configure Database Connection ##
If you have installed XAMPP as described in the previous steps and not changed anything from the defaults then you can skip this section as the database configuration file will work as it is.

Open the file `C:\xampp\antlog\config\db.php` in a text editor such as Notepad. `username` and `password` are the username and password required to access mySQL. The file already contains the default XAMPP settings.  
If you have a very different setup you may need to change the database connection (`dsn`). If you have decided to do such a thing I assume you know what you are doing and don't need me to tell you how to set it up!  
Save and close the file.

## Configure PHP Path ##
If you have installed XAMPP as described in the previous steps to `C:\xampp` then you can skip this section as the path is already configured correctly. Note also that the PHP path only has to be set when running AntLog under Windows. Under Linux PHP is able to sort out its path itself.

Open the file `antlog\config\web.php` in a text editor such as Notepad. Set the following line to point to your `php.exe` file:
```
'php' => 'C:\xampp\php\php.exe'
```
Make sure nothing else in the file is disturbed and that the path is enclosed in single quotes. Save and close the file.

## Create the Database ##
First, ensure that your web server is running. Run `C:\xampp\xampp_start.exe` if it's not already running.

Open a web browser and type `http://localhost/phpmyadmin` in the address bar.  
PhpMyAdmin is XAMPP's database management program. To configure AntLog it's necessary to set up the database by importing an SQL file. This is the only time that phpMyAdmin is required for AntLog.  
Click on the `Import` tab at the top of the screen.  
Click on the `Browse...` button, navigate to the directory where AntLog is installed (typically `C:\xampp\antlog`) and select `antlog.sql`.  
Scroll to the bottom of the page and click the `Go` button.  
After a short while a success message should be displayed.

## Run AntLog ##
That's it! Point your browser at `http://localhost/antlog` and you should see AntLog running!

![AntLog Main Screen](images/front-page.png)

Don't forget to stop the web server when you have finished (run `C:\xampp\xampp_stop.exe`).

Don't forget to start the web server before trying to use AntLog - the web server will not start automatically unless you configure it to (not recommended!). 
You can add a desktop shortcut to `xampp_start` and `xampp_stop` if you want.