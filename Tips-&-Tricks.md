# Debugging

To debug a flatpak application, these steps might be helpful:

1. install the SDK, for example with `flatpak --user install gnome-nightly org.gnome.Sdk`. This is needed to have debug symbols. Omit the `--user` flag and change the repo if necessary.
2. open a flatpak debug shell, for example with sh: `flatpak run -d --command=sh org.gnome.Gitg`. You might want to choose a different shell or start a different application.
3. in this shell, run `gdb gitg` or replace `gitg` with the application you chose in step 2.
