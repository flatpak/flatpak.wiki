This is a UX design page for Flathub. It details user experience and functional goals for the design, along with possible workflows.

## High-Level Goals

* Easy and obvious for a application developer new to Flatpak to build and publish an app .
* Site organisation should be clear and as simple as possible
* Reflect and reinforce Flatpak concepts and workflows
* Modern and attractive in appearance/experience

## Users

* Application developers - build, test and publish applications
* Admins - monitor the infrastructure, review published applications
* End users
  * Applications will typically be installed through a local app store app
  * Will likely want to use Flathub as a public/web presence for Flatpak apps
  * Might need information about how to get Flatpak apps, depending on their distribution/desktop environment

## Initial feature set

### Accounts and project admin

* Register and authenticate as a user
* Create and edit projects
 * Should be a way to identify yourself as the author of an app/domain. eg. the official GIMP project
 * Might need to be some statement about licence compliance
* Assign members to projects
* Create OSTree repositories for a user
* Create OSTree repositories for a project
* Maintain member permissions for project repos
* Create and/or register GPG keys for users/projects/repos; these would be used automatically for signing builds in the repos

### Building

* Trigger a build in a repository by uploading a json file or a tarball with json file + dependent files
* See an overview of builds for a project - build history, queued builds, which builds have been migrated where
* Keep all build inputs around in a git repository or in a branch of the ostree
* Migrate a commit from one repo/branch to another. For instance, you may have a testing repo where you build things. Once tested you can then take the latest build from that and put (+re-sign) in the stable repo that you give to users. (This is the build-commit-from flatpak command.) 

### Publishing

* Set up and make nightly builds available to install
* Make alpha/beta builds available to install
* Push stable versions to a public facing repository
 * Human review of new apps, to ensure licence compliance/identity of the submitter?
* Update a published app
* Revert a published app

### Tooling and integration

* 'Push to Flathub' button in GNOME Builder
* Commandline utility to upload build inputs and trigger a build 
* Application reporting and revocation - users need a way to report an application if it misbehaves in a serious way; it should be possible to remove apps from the store and notify users who already have it installed

## Workflow

1. User uploads a tarball of build inputs (json file, patches, scripts, etc)
1. Flathub imports this into the source branch of the ostree repository
1. Flathub queues a build
1. When the build is done, it sends mail or informs the user in some other way
1. User can test the build
1. Eventually, user signs the build and makes it generally available