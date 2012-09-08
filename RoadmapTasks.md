Roadmap and Taks
================

Open Tasks
----------

### Tough Nuts to Crack

Important tasks that are difficult to solve.

* Linux: Configuration of the network manager via DBus (couldn't figure out how to set 
  the ad hoc mode)
* iOS: Configure wifi (switch wifi on, select network, set ad hoc mode)


### Bugs

* Windows 7: does not change to chat screen after installation
* OSX: Sound


### Tasks

* Ad hoc on Android working [mathjud]
* iOS version
* Code review for stability and security
* GUI, qaullib & device specific : Configurable selection of the wifi interface to use
  (Windows 7, OSX, Linux)
* file sharing: smaller chunk size
* file sharing: validation of the file hash
* GUI: user control of the downloaded installers (they shall be deletable and reviewed 
  towards their file hash and version) 
* Reserve 5 web browser threads


### New Features

* Bridging the network over the web: 
  Create the possibility to link several local networks via  (this is a standard olsrd feature)
* qaul.net ring tone, new message information sound: 
  Play a ring tone when someone calls.
* qaul.net configurable information system
  let the user configure how and when he likes to be informed: vibrating, sound; new incoming
  message, new private message, voice call, download finished...
* Web application extension system:
  Create an web application extension system that gives access to the built in qaul message
  flooding system and the user discovery. Web apps shall be shareable via file sharing
  in qaul.net and automatically install after download. They shall be invoked in the web server.
  The Idea is to have a special zip file (lets say .qap for qaul app) that contains web 
  content (HTML, CSS, JS, images etc.) that can be executed in a web server.
* Message queues:
  Private messages shall be sent via libqaul and not directly from the browser. The 
  messages shall be queued if a user is not reachable, and sent again when he is 
  reachable.
  The user should see in the user discovery how many unread private messages he has from
  which user.
* Trusted users
  Discussion, about how a known friend can be signed (share a private / public key?) in 
  qaul.
* User icons
  Every user can choose a user icon. Those icons will be downloaded via file sharing.


Roadmap
-------

Beta 2 (proposition)

* all known bugs fixed
* successful ad hoc configuration in android


Beta 3

* Full platform: iOS working
* Configurable selection of the wifi device to use


...


Version 1.0 

* full feature
* full platform
* successfully tested with all devices in several larger networks
