### Selecting the install and cache directories
The ``-i`` and ``-c`` [options](Options) allow you to specify where snoing installs to and downloads tarballs to respectively.

### Checking if a package is installed
The ``-q`` option allows you to check if a package is installed without changing anything or installing anything.

### Removing a package
The ``-r`` option will remove a package, if and only if no other packages depend on it.

### Installing dependencies only
Often it is necessary to install all the required rat libraries in a shared location but not rat. The ``-d`` option will allow you to do this. 

### Multiple install directories
Snoing by default will continue to install packages to the same directory in the same [graphical](Common-Tasks) mode. It can easily install to multiple directories with different directories having different graphical modes via the use of the ``-i`` option.

### Token authentication
Snoing provides the option to install using OAuth tokens as authentication (rather than ssh keys or GitHub username/password combinations).  See the [OAuth](https://github.com/pgjones/snoing/wiki/OAuth) page for more.