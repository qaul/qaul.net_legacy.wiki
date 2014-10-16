Create Linux Installer
======================

Create .deb installer for Ubuntu
--------------------------------

* Build the executables according to the linux/README.md
* Open the file linux/build_qaul.deb_installer_with_Debrate.dbp and change the absolute 
  file paths to fit your system.
* Open the program Debrate (http://debreate.sourceforge.net).
* Open linux/build_qaul.deb_installer_with_Debrate.dbp in Debrate.
* Build the .deb file with Debrate.

Install Locations
-----------------

* /usr/share/qaul
* links: /usr/bin/qaul -> /usr/share/qaul/qaul , /usr/lib/olsrd_qaul.so.0.1 -> /usr/share/qaul/olsrd_qaul.so.0.1
* ~/.qaul (user related qaullib.db and www folder)

Dependencies
------------
* libwebkitgtk-3.0-0