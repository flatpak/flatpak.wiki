Research into CLI user experience for flatpak.

## Installing an app - relevant art

### flatpak

This is following the commands that are given on flathub.com.

```
$ flatpak install --from https://flathub.org/repo/appstream/org.baedert.corebird.flatpakref
This application depends on runtimes from:
  https://flathub.org/repo/
Configure this as new remote 'flathub' [y/n]: y
Installing: org.baedert.corebird/x86_64/stable
Required runtime for org.baedert.corebird/x86_64/stable (org.gnome.Platform/x86_64/3.26) is not installed, searching...
Found in remote flathub, do you want to install it? [y/n]: y
Installing: org.gnome.Platform/x86_64/3.26 from flathub
10 delta parts, 75 loose fetched; 207706 KiB transferred in 33 seconds
                                                                                                 
Installing: org.gnome.Platform.Locale/x86_64/3.26 from flathub

5 metadata, 1 content objects fetched; 14 KiB transferred in 1 seconds                                                                                                 
Installing: org.baedert.corebird/x86_64/stable from flathub

1 delta parts, 4 loose fetched; 6935 KiB transferred in 19 seconds                                                                                                     
Installing: org.baedert.corebird.Locale/x86_64/stable from flathub

4 metadata, 1 content objects fetched; 4 KiB transferred in 6 seconds
```

### DNF

```
sudo dnf install audacity
[sudo] password for ******: 
Last metadata expiration check: 0:00:00 ago on Fri 15 Dec 2017 10:35:19 GMT.
Dependencies resolved.
================================================================================
 Package                  Arch        Version                 Repository   Size
================================================================================
Installing:
 audacity                 x86_64      2.1.3-5.fc27            fedora      5.3 M
Installing dependencies:
 SDL                      x86_64      1.2.15-29.fc27          fedora      216 k
 compat-wxBase3-gtk2      x86_64      3.0.2-32.fc27           fedora      1.1 M
 compat-wxGTK3-gtk2       x86_64      3.0.2-32.fc27           fedora      5.1 M
 libid3tag                x86_64      0.15.1b-24.fc27         fedora       53 k
 portaudio                x86_64      19-26.fc27              fedora       95 k
 vamp-plugin-sdk          x86_64      2.5-11.fc27             fedora      145 k

Transaction Summary
================================================================================
Install  7 Packages

Total download size: 12 M
Installed size: 45 M
Is this ok [y/N]: y
Downloading Packages:
(1/7): compat-wxBase3-gtk2-3.0.2-32.fc27.x86_64 974 kB/s | 1.1 MB     00:01    
(2/7): libid3tag-0.15.1b-24.fc27.x86_64.rpm     590 kB/s |  53 kB     00:00    
(3/7): portaudio-19-26.fc27.x86_64.rpm          920 kB/s |  95 kB     00:00    
(4/7): vamp-plugin-sdk-2.5-11.fc27.x86_64.rpm   834 kB/s | 145 kB     00:00    
(5/7): SDL-1.2.15-29.fc27.x86_64.rpm            1.1 MB/s | 216 kB     00:00    
(6/7): audacity-2.1.3-5.fc27.x86_64.rpm         1.7 MB/s | 5.3 MB     00:03    
(7/7): compat-wxGTK3-gtk2-3.0.2-32.fc27.x86_64. 1.6 MB/s | 5.1 MB     00:03    
--------------------------------------------------------------------------------
Total                                           3.0 MB/s |  12 MB     00:03     
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                        1/1 
  Installing       : compat-wxBase3-gtk2-3.0.2-32.fc27.x86_64               1/7 
  Running scriptlet: compat-wxBase3-gtk2-3.0.2-32.fc27.x86_64               1/7 
  Installing       : SDL-1.2.15-29.fc27.x86_64                              2/7 
  Running scriptlet: SDL-1.2.15-29.fc27.x86_64                              2/7 
  Installing       : compat-wxGTK3-gtk2-3.0.2-32.fc27.x86_64                3/7 
  Running scriptlet: compat-wxGTK3-gtk2-3.0.2-32.fc27.x86_64                3/7 
  Installing       : vamp-plugin-sdk-2.5-11.fc27.x86_64                     4/7 
  Running scriptlet: vamp-plugin-sdk-2.5-11.fc27.x86_64                     4/7 
  Installing       : portaudio-19-26.fc27.x86_64                            5/7 
  Running scriptlet: portaudio-19-26.fc27.x86_64                            5/7 
  Installing       : libid3tag-0.15.1b-24.fc27.x86_64                       6/7 
  Running scriptlet: libid3tag-0.15.1b-24.fc27.x86_64                       6/7 
  Installing       : audacity-2.1.3-5.fc27.x86_64                           7/7 
  Running scriptlet: audacity-2.1.3-5.fc27.x86_64                           7/7 
  Running scriptlet: audacity-2.1.3-5.fc27.x86_64                                                                                                                                                              
  Verifying        : audacity-2.1.3-5.fc27.x86_64                                                                                                                                                              
  Verifying        : compat-wxBase3-gtk2-3.0.2-32.fc27.x86_64                                                                                                                                                  
  Verifying        : compat-wxGTK3-gtk2-3.0.2-32.fc27.x86_64                                                                                                                                                   
  Verifying        : libid3tag-0.15.1b-24.fc27.x86_64                                                                                                                                                          
  Verifying        : portaudio-19-26.fc27.x86_64                                                                                                                                                               
  Verifying        : vamp-plugin-sdk-2.5-11.fc27.x86_64                                                                                                                                                        
  Verifying        : SDL-1.2.15-29.fc27.x86_64                                                                                                                                                                 

Installed:
  audacity.x86_64 2.1.3-5.fc27        SDL.x86_64 1.2.15-29.fc27  compat-wxBase3-gtk2.x86_64 3.0.2-32.fc27  compat-wxGTK3-gtk2.x86_64 3.0.2-32.fc27  libid3tag.x86_64 0.15.1b-24.fc27  portaudio.x86_64 19-26.fc27 
  vamp-plugin-sdk.x86_64 2.5-11.fc27 

Complete!
```
A progress bar is shown beside each step while it is completed.

### Snappy

```
$ snap install hello
2017-12-14T18:56:26Z INFO Waiting for restart...
hello 2.10 from 'canonical' installed
```
Shows a progress bar which is replaced with the installed message when complete.

## flatpak issues

 * Reverse DNS names for apps are a pain
 * Doesn't confirm installation
 * We're training users to use `--from` and link to a `.flatpakref`, rather than doing `flapak install flathub <app name>`. The `--from` is awkward.
 * No indication of download sizes before confirmation
 * Confirmation steps are given individually rather than grouped together
 * No progress bars
 * It feels very chatty
 * Technical lingo in the progress strings - `delta parts`, `loose fetched`, `metadata` and `content objects`
 * Reports on transfer rate after each step is complete - doesn't seem all that helpful. It's stated in KiB, and is fairly verbose.