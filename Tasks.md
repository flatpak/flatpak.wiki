Much more remains to be done. Here is an unsorted list of tasks. This list is based on this [mail](https://mail.gnome.org/archives/gnome-os-list/2015-January/msg00014.html), which contains more information about some of these items.

 * Create app bundles for a few 'real' apps: firefox, chromium, libreoffice (in progress)
 * Create one or two alternative runtimes to verify the machinery further (Mate ? KDE ?) (Dan Vratil is working on KDE)
 * Make sure xdg-app works on top of Fedora Atomic Host; need to add gnome-shell, gdm, etc on the host side
 * Investigate how distributions can provide their own build of the 'Gnome' runtime.
 * Speed up the initial download of applications. [In progress](https://bugzilla.gnome.org/show_bug.cgi?id=721799)
 * Documentation
  * Document app bundle format. [In progress](../Filesystem)
  * Document the sandboxing. [In progress](../Sandbox)
  * Document requirements on the host system. [In progress](../Home)
  * Document how to build runtimes.
 * Integrate with gnome-software
  * Install matching locales when the user changes session language.
 * Research a better way to handle dconf.
 * Research accessibility in a sandboxed world.
 * Support libproxy in a better way in the sandbox.
 * Support printing in the sandbox. Needs a D-Bus API.
 * Research color management support.
 * Better sandboxing:
  * Add support for out-of process wayland window parenting (in progress)
  * Switch to using kdbus when available
  * Start creating D-Bus portal APIs, see [[Design/Whiteboards/ApplicationSandboxing]]
     * Open file/uri with system registred app
     * share
     * content chooser
     * geolocation
     * global notifications
  * Make pulseaudio better for isolation
    * use new memfd protocol [In progress](http://lists.freedesktop.org/archives/pulseaudio-discuss/2015-September/024427.html)
    * Land wims work on [In progress](http://lists.freedesktop.org/archives/pulseaudio-discuss/2015-April/023596.html|access-control plugins)
    * Make access-control plugin that uses the flatpak permissions store
 * Document portal:
  * Add file monitoring
 * Content portal:
  * ~~Add a 'Create' api to let the user choose a location to save to~~
 * Get security team to review sandboxing code
 * Missing pieces in the runtime:
  * libsecret - need to figure out how this should work in a sandbox
  * libcanberra - should probably just move into GTK+, long-term
  * gstreamer - need to make sure pulseaudio backend works (In progress)
  * gstreamer - include basic plugins into runtime
  * gstreamer - add some form of extension point for other plugins that are installed host-side
  * gstreamer - enable apps to add their own bundled plugins
 * Investigate automake integration for the build tooling, "make bundle".
 * IDE integration for the build tooling, e.g. gnome-builder.
 * Add test infrastructure and tests to ensure that the sandbox is working.
 * Test on a variety of distributions to ensure that bundles and runtime actually work across distributions.
 * Research signing of applications.
 * Add priorities for remotes, so they don't override each other unexpectedly.
 * Research how well we currently do reproducible builds. I.e. if i do a pure rebuild, do we get (mostly) binary identical files.
 * Make it possible to override/add to the runtime installed CAs. Maybe by using the host ones, or maybe allow adding per-runtime CAs.
 * Find out a way to clean up leftover systemd scopes for apps
 * Add a way for ostree repositories to federate other repos. I.e. have one repo contain a commit, but not the data, just a url where one can get the data. This is useful for e.g. a moderated app repo. [In progress](https://bugzilla.gnome.org/show_bug.cgi?id=747569)
 * Add support for single-file representation of ostree commit, for easy distribution of app. [In progress](https://github.com/GNOME/ostree/pull/136)
 * Figure out how to support users customizing things, such as adding gtk themes