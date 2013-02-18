### On failure
If snoing fails it will output ``Snoing has failed, please consult the above error messages or the snoing.log file.``. Above this line snoing should output text explaining why it failed and will often give advice on how to solve the error. If this information is not sufficient to solve the problem then email the snoing.log file to the MC group leader.

## Known problems
* On Ubuntu 12 geant4 will not be able to locate the openGL library when installing in graphical mode, you must do so for it. When you have found the location re-run snoing with the verbose ``-v`` [option](Options) and enter the location when prompted.
* Root versions < 5.34 will not install on Mac OS 10.8. 
* XQuartz must be installed on Mac OS 10.8+.
* Root versions > 5.32 requires XCode 4.3+ and the command line tools on Mac OS 10.7.  If you have XCode 4.1/4.2 you will need to get a fresh install from the App Store, the command line tools can then be installed from the XCode->Preferences->Downloads menu.