# Flathub

Long writeup with background and motivation: https://lists.freedesktop.org/archives/xdg-app/2016-August/000378.html

## Initial feature set

*     Register and authenticate as a user.
*     Create and edit projects.
*     Assign members to projects
*     Create OSTree repositories for a user
*     Create OSTree repositories for a project
*     Maintain member permissions for project repos.
*     Create and/or register GPG keys for users/projects/repos.
      These would be used automatically for signing builds in the repos. 
*     Trigger a build in a repository by uploading a json file or a tarball
      with json file + dependent files. 
*     Keep all build inputs around in a git repository or in a branch of the ostree
*     Migrate a commit from one repo/branch to another. For instance, you may
      have a testing repo where you build things. Once tested you can then take the latest build from that and put (+re-sign) in the stable repo that you give to users. (This is the build-commit-from flatpak command.) 
*     A well known Flathub project+repo that contains the curated "Linux upstream app store".
*     API that lets us add a 'push to flathub' button to gnome-builder
*     Commandline utility to upload build inputs and trigger a build 

## Resources

*     How many machines / vms do we need for this ?
*     How much bandwidth do we expect this will need ?
*     Do we need per-user quotas and / or other mechanisms to prevent abuse ?
*     Who do we need to contact for access to machines ? Alex knows the current build machines for flatpak / continuous 
*     What about ongoing monitoring / maintenance ? How does this work for continuous and the current flatpak build infrastructure ? 

## Workflow

1. User uploads a tarball of build inputs (json file, patches, scripts, etc)
1. Flathub imports this into the source branch of the ostree repository
1. Flathub queues a build
1. When the build is done, it sends mail or informs the user in some other way
1. User can test the build
1. Eventually, user signs the build and makes it generally available

## Naming conventions

* Source branches will be named source/APP_ID/BRANCH
* json files should be required to be named APP_ID.json

## Build system considerations

* vms per user ? per build ?
