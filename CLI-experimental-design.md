An experimental design for what the flatpak CLI could look like.

## Installing a single app

User enters the install command:

`$ flatpak install flathub org.baedert.corebird█`

Details for the app are shown, along with install progress:

```
$ flatpak install org.baedert.corebird

     ID: org.baedert.corebird     Architecture: x86_64
Version: stable                     Repository: flathub

Installing...  [======================                   ] 60%   5.1 MB/s  00:21

```
When installation is complete, the progress line is replaced by a status message and the command exits:

```
$ flatpak install flathub org.baedert.corebird

     ID: org.baedert.corebird     Architecture: x86_64
Version: stable                     Repository: flathub

org.baedert.corebird successfully installed

$ █
```

## Multiple installs

When installing an app requires other things to be installed at the same time.

User enters the install command:

`$ flatpak install flathub org.baedert.corebird█`

List of things to be installed is presented, along with a confirmation step:

```
$ flatpak install org.baedert.corebird

Name                             Architecture   Version   Repository
================================================================================
org.gnome.Platform               x86_64         3.26      flathub              
org.gtk.Gtk3theme.Ambiance       x86_64         3.22      flathub              
org.gnome.Platform.Locale        x86_64         3.22      flathub              
org.baedert.corebird.Locale      x86_64         stable    flathub
org.baedert.corebird             x86_64         stable    flathub

Proceed with installation? [y/n]: █
```
If y is entered, the confirmation is replaced by a line that shows progress. "Check marks" appear against each item, to indicate which ones have been installed. The box for the item that's being installed has a "spinner" next to it:

```
$ flatpak install org.baedert.corebird

Name                             Architecture   Version   Repository
================================================================================
[+] org.gnome.Platform           x86_64         3.26      flathub              
[+] org.gtk.Gtk3theme.Ambiance   x86_64         3.22      flathub              
[/] org.gnome.Platform.Locale    x86_64         3.22      flathub              
[ ] org.baedert.corebird.Locale  x86_64         stable    flathub
[ ] org.baedert.corebird         x86_64         stable    flathub

Installing 3/5...   [=====                                ] 60%  5.1 MB/s  00:21
```

Once installation is complete, if a remote was specified, the user is asked whether to permanently add it:

```
$ flatpak install org.baedert.corebird

Name                             Architecture   Version   Repository
================================================================================
[+] org.gnome.Platform           x86_64         3.26      flathub              
[+] org.gtk.Gtk3theme.Ambiance   x86_64         3.22      flathub              
[+] org.gnome.Platform.Locale    x86_64         3.22      flathub              
[+] org.baedert.corebird.Locale  x86_64         stable    flathub
[+] org.baedert.corebird         x86_64         stable    flathub

org.baedert.corebird successfully installed

Permanently add remote 'flathub'? [y/n]: █
```
If the answer is y, the confirmation prompt is replaced by a status message and the command exits:

```
$ flatpak install org.baedert.corebird

Name                             Architecture   Version   Repository
================================================================================
[+] org.gnome.Platform           x86_64         3.26      flathub              
[+] org.gtk.Gtk3theme.Ambiance   x86_64         3.22      flathub              
[+] org.gnome.Platform.Locale    x86_64         3.22      flathub              
[+] org.baedert.corebird.Locale  x86_64         stable    flathub
[+] org.baedert.corebird         x86_64         stable    flathub

org.baedert.corebird successfully installed

remote 'flathub' permanently added

$ █
```

An experimental design for what the flatpak CLI could look like.

## Uninstalling a single app

User enters the install command:

`$ flatpak uninstall org.baedert.corebird█`

Spinner is shown next to status message:

```
$ flatpak uninstall org.baedert.corebird

/ Uninstalling org.baedert.corebird/x86_64/stable...
```
When installation is complete, the progress line is replaced by a status message and the command exits:

```
$ flatpak uninstall org.baedert.corebird

org.baedert.corebird successfully uninstalled

$ █
```

## Uninstalling multiple items

User enters the install command:

`$ flatpak uninstall org.baedert.corebird█`

List of items is shown as they are uninstalled, with "check marks" next to them and a spinner for the item that is currently being uninstalled:

```
$ flatpak uninstall org.baedert.corebird

Uninstalling...

[-] org.gnome.Platform/x86_64/3.26
[-] org.gtk.Gtk3theme.Ambiance/x86_64/3.22
[/] org.gnome.Platform.Locale/x86_64/3.22
[ ] org.baedert.corebird.Locale/x86_64/stable
[ ] org.baedert.corebird/x86_64/stable
```

```
$ flatpak uninstall org.baedert.corebird

Uninstall complete

[-] org.gnome.Platform/x86_64/3.26
[-] org.gtk.Gtk3theme.Ambiance/x86_64/3.22
[-] org.gnome.Platform.Locale/x86_64/3.22
[-] org.baedert.corebird.Locale/x86_64/stable
[-] org.baedert.corebird/x86_64/stable

$ █
```