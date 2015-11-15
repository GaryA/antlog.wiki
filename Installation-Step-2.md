Download AntLog from the latest release folder on GitHub. Go to the [releases](https://github.com/GaryA/antlog/releases) page and download `antlog.zip` or go to [satis.garya.org.uk](http://satis.garya.org.uk/antlog.zip) for the latest release.

Unzip the downloaded file to `C:\xampp` which will create a new folder called `C:\xampp\antlog`.  
Remove the read-only attribute from the following folders (and their sub-folders):  
```
C:\xampp\antlog\runtime
C:\xampp\antlog\vendor\yiisoft\yii2
C:\xampp\antlog\antlog\assets
```
Move folder `C:\xampp\antlog\antlog` to `C:\xampp\htdocs`.  
This will create a new folder called `C:\xampp\htdocs\antlog`.

## Add Some Security
To prevent anyone on the network from accessing the server configuration, we need to secure some parts of Xampp.

Open the file `C:\xampp\apache\conf\extra\httpd-xampp.conf` in a text editor.
Scroll to the bottom and edit the security section to read as follows:
```
#
# New XAMPP security concept
#
<LocationMatch "^/(?i:(?:xampp|security|licenses|phpmyadmin|webalizer|server-status|server-info))">
	Order deny,allow
	Deny from all
#	Allow from ::1 127.0.0.0/8 \
#		fc00::/7 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 \
#		fe80::/10 169.254.0.0/16
	Allow from ::1 127.0.0.0/8

	ErrorDocument 403 /error/XAMPP_FORBIDDEN.html.var
</LocationMatch>
```

Next open `C:\xampp\htdocs\index.php` with a text editor.
Change the line that says:
```
	header('Location: '.$uri.'/xampp/');
```
to:
```
	header('Location: '.$uri.'/antlog/');
```

These changes mean that you can only access the Xampp control pages from the machine that Xampp is running on, and Antlog is the default page rather than the Xampp control panel.
To access the control panel, use `localhost/xampp` as `localhost` on its own will redirect to `localhost/antlog`