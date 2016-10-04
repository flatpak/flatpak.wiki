This is a UX design page for Flathub. It details user experience and functional goals for the design, along with possible workflows.

## High-Level Goals

* Easy and obvious for a new user to build and publish an app .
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

Initial notes by Matthias Clasen:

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

## Workflow

Notes by Matthias Clasen:

1. User uploads a tarball of build inputs (json file, patches, scripts, etc)
1. Flathub imports this into the source branch of the ostree repository
1. Flathub queues a build
1. When the build is done, it sends mail or informs the user in some other way
1. User can test the build
1. Eventually, user signs the build and makes it generally available

## Other functional goals

Some other things from Allan Day's notes:

 * Application author identification - a mechanism for ensuring that whoever submitted a application is its author.
 * Human review of submitted applications - to ensure that they are compliant with legal requirements, to check the identity of the submitter.
 * Application updates - need to be able to distribute updates to applications once they have been included in the store.
 * Application reporting and revocation - if an application misbehaves in a serious way it should be possible to report it and remove it from the store.
 * License compliance - when distributing Free Software, it is necessary to comply with whatever license submitted applications are distributed under.