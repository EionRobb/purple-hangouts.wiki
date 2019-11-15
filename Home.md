![Logo](https://bitbucket.org/EionRobb/purple-hangouts/avatar)
# Purple-Hangouts
# Hangouts Plugin for libpurple #

This is the Hangouts plugin for libpurple and libpurple-based messengers (Pidgin, Finch, Bitlbee, etc).  It aims to be a complete replacement for XMPP and support all the nice things that a native Hangouts user would expect.  See [Differences with XMPP](Differences_with_XMPP) for more details.

A replacement prpl for Hangouts in Pidgin/libpurple to support the proprietary protocol that Google uses for its Hangouts service.  So far it supports all the fun things that aren't part of the XMPP interface, such as Group Chats, synchronised history between devices and SMS support via Google Voice.

This plugin is written by [Eion Robb](http://eion.robbmob.com/blog/) and [Mike 'Maiku' Ruprecht](https://bitbucket.org/CMaiku/).
Heavily inspired by the [hangups library](https://github.com/tdryer/hangups) by Tom Dryer (et. al.) using code from [Nakul Gulati](https://hg.pidgin.im/soc/2015/nakulgulati/main/) and protobufs from [Darryl Pogue](http://dpogue.ca/)

Please read [the FAQ](https://bitbucket.org/EionRobb/purple-hangouts/wiki/Home) before posting any issues

## Compiling ##
To compile, just do the standard `make && sudo make install` dance.  You'll need development packages for libpurple, libjson-glib, glib and libprotobuf-c to be able to compile.

## Debian/Ubuntu ##
Run the following commands from a terminal

```
#!sh
sudo apt-get install -y libpurple-dev libjson-glib-dev libglib2.0-dev libprotobuf-c-dev protobuf-c-compiler mercurial make;
hg clone https://bitbucket.org/EionRobb/purple-hangouts/ && cd purple-hangouts;
make && sudo make install
```

## Fedora ##
On Fedora you can install [package](https://apps.fedoraproject.org/packages/purple-hangouts) from Fedora's main repository:
```
#!sh
sudo dnf install purple-hangouts pidgin-hangouts
```

## CentOS/RHEL ##
On CentOS/RHEL you can install [package](https://apps.fedoraproject.org/packages/purple-hangouts) from Fedora's [EPEL7](http://fedoraproject.org/wiki/EPEL) repository:
```
#!sh
sudo yum install purple-hangouts pidgin-hangouts
```

## Arch Linux ##
On Arch Linux you can install a [package](https://aur.archlinux.org/packages/purple-hangouts-hg) from the [AUR](https://wiki.archlinux.org/index.php/Arch_User_Repository):
```
#!sh
wget https://aur.archlinux.org/cgit/aur.git/snapshot/purple-hangouts-hg.tar.gz
tar -xvf purple-hangouts-hg.tar.gz
cd purple-hangouts-hg
makepkg -sri
```

## Building RPM package for Fedora/openSUSE/CentOS/RHEL ##
```
#!sh
mkdir -p ~/rpmbuild/{BUILD,BUILDROOT,RPMS,SOURCES,SPECS,SRPMS}
wget https://bitbucket.org/EionRobb/purple-hangouts/raw/440c6734e1540525b2e25797c3856121e12719ee/purple-hangouts.spec -O ~/rpmbuild/SPECS/purple-hangouts.spec
sudo dnf builddep ~/rpmbuild/SPECS/purple-hangouts.spec
spectool --all --get-files ~/rpmbuild/SPECS/purple-hangouts.spec --directory ~/rpmbuild/SOURCES/
rpmbuild -ba  ~/rpmbuild/SPECS/purple-hangouts.spec
```
The result can be found in ``~/rpmbuild/RPMS/`uname -m`/`` directory.

## Windows ##
Use the [Windows installer](http://eion.robbmob.com/purple-hangouts.exe) ( [backup link](https://bitbucket.org/EionRobb/purple-hangouts/downloads/) ) to make life easier, otherwise development builds of Windows dll's live at http://eion.robbmob.com/libhangouts.dll ( [backup link](https://bitbucket.org/EionRobb/purple-hangouts/downloads/) ) (you'll also need libprotobuf-c-1.dll and libjson-glib-1.0.dll in your Pidgin folder, included in the installer)

## Like this plugin? ##
Say "Thanks" by [sending us $1](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=PZMBF2QVF69GA)



## Installation
To install the plugin, follow the instructions on the [overview](../overview)

## Pidgin Instructions
Add a new account in Pidgin (or change your existing XMPP account) to 'Hangouts' in the dropdown box.  The first time you connect your web browser should automatically open and ask you to authenticate with Google.  It will then provide you a code that you need to copy-paste into the popup.

## Bitlbee Instructions
See the [Bitlbee FAQ](Bitlbee_FAQ) for more details


# FAQ

### Why do I get "Please wait a moment" when setting up OAuth?
That means it worked.  Make sure you follow the instructions in [the YouTube video](https://www.youtube.com/watch?v=hlDhp-eNLMU) to get the oauth cookie from the web inspector.

### Why can't my buddies see me online?
Open up https://hangouts.google.com/ and go to the settings screen and turn on "Show when you were last seen online"

### How do I add new buddies to my buddy list?
You'll need to search for them.  From the buddy list, go to Accounts->{Your Hangouts Account}->Search for friends...  then type in their email address or name or whatever

### How can I start a group chat?
Right click the buddy in the buddy list and choose "Initiate Chat".  After that you can invite more people to the group chat with Conversation->Invite...

### How does the buddy list work?
The buddy list is made up of a combination of your most recent conversations and your Google contacts list.  Deleting a buddy from the buddy list should archive the conversation, while deleting a group chat should make you leave it.  You can also leave a group chat with the /leave command

### How does setting status work?
If you set your status to Away, Hangouts won't think you're active so you'll get notified about received messages on other devices.  Setting your status to "Do Not Disturb" is set across all of your devices, so no devices will get notified about any new messages.

### How does other peoples statuses work?
What we get from the server is two flags: Available and Reachable.  ("Available" is the solid green circle you see on the Hangouts webapp.)  We use these two flags to set the status in Pidgin:

* Available and Reachable?  -  Online
* Reachable but not Available?  - Away
* Available but not Reachable?  - Extended Away
* Neither Available nor Reachable?  -  Offline/Invisible


### What does "Un-Googlify URLs" mean?
If someone sends you a webpage link, if they're not on a Google-owned domain, they would normally display as one URL but when you click it would go to a google.com/url webpage instead to be redirected.  If you don't like the URL intercept page you can enable this setting to avoid that behaviour

### Why does the Hangouts prpl show up as an "iOS Device" login?
To connect to the Hangouts api's we need to have 'uberauth' permissions. To get that we have to pretend to be a platform that supports the Hangouts app, which is limited to iOS, Android and Chrome. The Android and Chrome apps both use Google authentication bundled into the platform, which means we can't do an OAuth login, only leaving iOS which can login via the browser.