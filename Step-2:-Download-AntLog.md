Download AntLog from the latest release folder on GitHub. Go to the [releases](https://github.com/GaryA/antlog/releases) page and download `antlog.zip` or go to [antlog.garya.org.uk](http://antlog.garya.org.uk/antlog.zip) for the latest release.

Unzip the downloaded file to `C:\xampp` which will create a new folder called `C:\xampp\antlog`.  
Remove the read-only attribute from the following folders (and their sub-folders):  
```
C:\xampp\antlog\runtime
C:\xampp\antlog\vendor\yiisoft\yii2
C:\xampp\antlog\antlog\assets
```
Move folder `C:\xampp\antlog\antlog` to `C:\xampp\htdocs`.  
This will create a new folder called `C:\xampp\htdocs\antlog`.
