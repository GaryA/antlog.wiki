There are some steps needed to configure AntLog and the database that it uses before it is ready for use.

## Configure Database Connection ##
If you have installed XAMPP as described in the previous steps and not changed anything from the defaults then you can skip this section as the database configuration file will work as it is.

Open the file `C:\xampp\htdocs\antlog\config\db.php` in a text editor such as Notepad. `username` and `password` are the username and password required to access mySQL. The file already contains the default XAMPP settings.  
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
Open a web browser and type `http://localhost` in the address bar.  
Select `phpMyAdmin` from the list on the left-hand side.  
Click on the `Import` tab at the top of the screen.  
Click on the `Browse...` button, navigate to the directory where AntLog is installed and select `antlog.sql`.  
Scroll to the bottom of the page and click the `Go` button.  

That's it! Point your browser at `http://localhost/antlog/web` and you should see AntLog running!