
### Welcome to the nas4free-syncthing Wiki!

Plain Syncthing is included in NAS4Free since release 10.2.0.2.1967 so one can use it out of the box. 
If one 
- needs to **change configuration parameters**  
- wants to have the ability to revert to **backuped/older releases** of Syncthing  
- wants to get always the **most recent release** of Syncthing without waiting for an **update / the need of upgrading** the firmware of NAS4Free   
- wants a **daily scheduling agent**  

than this extensions can be still used.

**DESCRIPTION**

The extension
- allows to set/change configuration parameters
- backups older releases of Syncthing
- let you revert to an older/a specific release of Syncthing
- includes a scheduling agent
- is compatible with all releases (9.1.x - 11.x) of NAS4Free
- runs on x64 and x386 architecture
- works on all platforms (embedded, full)
- does not need jail or pkg_add.
- add pages to NAS4Free Web GUI extensions
- features configuration, application update & backup management, extension maintenance (update & removal) and log view with filter and search capability

**INSTALLATION**

Prior to the installation perform a backup of the NAS4Free configuration via SYSTEM | BACKUP/RESTORE | Download configuration.

This extension can be easily installed with the [OneButtonInstaller](https://www.xigmanas.com/forums/viewtopic.php?f=71&t=11189#p69900).

**TRANSLATIONS**

nas4free-syncthing is now on Launchpad so to create/revise/update/change translations please go to [nas4free-syncthing on Launchpad](https://translations.launchpad.net/nas4free-syncthing-ext) for translation!

**DISCLAIMER**

This extension is provided AS-IS, I'm NOT responsible for any data loss or damage caused by the use of it, use it solely at your own risk.


***

**VERSION HISTORY**

**Version 0.2.3** - 2018.08.09  
N: avoid alarming for Extended GUI service monitoring if Syncthing is stopped due to daily schedule  
N: Czech translation  
N: Kurdish translation  
N: Turkish translation  
C: updated French translation  
C: updated Italian translation  
C: backup of product executable at product update time  
F: GUI translations not working due to name change to XigmaNAS  

**Version 0.2.2** - 2017.03.19  
C: made extension PHP 7.1 aware  
F: for switch System Startup in Maintenance > Daily Schedule  

**Version 0.2.1** - 2017.02.10  
N: switch System Startup in Maintenance > Daily Schedule to prohibit Synthing start on system startup if daily scheduling is activated  
C: set initial Syncthing release to v0.14.23

**Version 0.2** - 2017.01.03  
N: command scripts rc format for NAS4Free 11.x compatibility  
N: use dedicated config file  
N: Spanish translation  
N: Swedish translation  
N: Ukrainian translation  
C: updated German translation  
C: updated Greek translation  
C: updated French translation  
C: updated Italian translation  
C: updated Russian translation  
C: set initial Syncthing release to v0.14.8  
F: upgrade issues for Syncthing v0.14.17 and newer  

**Version 0.1.5** - 2016.06.04  
minor bug fix, set initial Syncthing release to v0.12.25 (the last and only v0.12.xx release, previous releases were removed from Github). To upgrade to v0.13.xx fetch the most recent release inside the extensions under the maintenance tab or upgrade via the Syncthing application.

**Version 0.1.4** - 2015.02.13  
minor bug fixes and GUI enhancements, set most recent Syncthing release

**Version 0.1.3** - 2015.02.13  
F: check for / use root certificate - Syncthing application needs it now for (automatic) upgrade-check/upgrade  
C: repository to Github  
C: default globalAnnounceServer address -> udp4://announce.syncthing.net:22026  
C: updated documentation link  
C: updated Greek translation  
C: updated French translation  
C: updated Russian translation  
C: updated German translation  

**Version 0.1.2** - 2015.02.03  
F: minor bug in product_version  
C: download most recent STG version v0.10.21 on installation  

**Version 0.1.1** - 2014.12.09  
F: renew product_version on auto-upgrade  

**Version 0.1.0** - 2014.12.08  
Initial release  

N: ...  new feature
C: ...  changes
F: ...  bug fix

***

The **Configuration Dialog** - change the behaviour of Syncthing. A one-time checkbox let you delete the username and password for the Syncthing WebGUI in case you forgot it. To use Syncthing just click **Enable** and the button **Save and Restart** to start the application. After a few seconds the state should change to **running**, now you can access the WebGUI by clicking on the displayed URL and start sharing / syncing your folders ...
![Configuration Dialog](https://dl.dropboxusercontent.com/u/36565301/shared/extensions/Syncthing/STG1-configuration.jpg)

The **Maintenance Dialog** - check for and install new versions of Syncthing and - just in case - step back to older versions and/or delete backuped versions as well as set a daily schedule (cron job) to let the hdd's spin down.
![Maintenance Dialog](https://dl.dropboxusercontent.com/u/36565301/shared/extensions/Syncthing/STG2-maintenance.jpg)

The **Extension Maintenance Dialog** - update to new versions of the extension or remove it from the system. There is also the revision history up to the most recent (perhaps not already installed) version. 
![Extension Maintenance Dialog](https://dl.dropboxusercontent.com/u/36565301/shared/extensions/Syncthing/STG3-extension_maintenance.jpg)

The **Log View Dialog** - a fixed filter to hide unneccessary messages and a search for a specific string.
![Maintenance Dialog](https://dl.dropboxusercontent.com/u/36565301/shared/extensions/Syncthing/STG4-log.jpg)



