This page is a design and planning page for a Flatpak store. It is highly experimental and tentative and should not be treated as a definite plan: part of the goal is to explore what would be required.

## Goals

Start small, build things out later.

For application developers:

 * A single application distribution gateway for Linux.

For users:

 * An easy way to access a large number of applications.
 * A trusted source: no malicious apps, expectation that all apps are official and from the application author.
 * Ideally, something that is built into the OS by default, in order to facilitate application discovery. Can initially be something that the user has to manually add/enable.

Non-goals:

 * A way to distribute experimental or development versions of applications.

## Basic functional/practical requirements

 * Infrastructure - hardware and bandwidth for the service.
 * Application author identification - a mechanism for ensuring that whoever submitted a application is its author.
 * Human review of submitted applications - to ensure that they are compliant with legal requirements, to check the identity of the submitter.
 * Application updates - need to be able to distribute updates to applications once they have been included in the store.
 * Application reporting and revocation - if an application misbehaves in a serious way it should be possible to report it and remove it from the store.
 * License compliance - when distributing Free Software, it is necessary to comply with whatever license submitted applications are distributed under.
 * An organization that can legally take responsibility for the store. This will have consequences for what kinds of software can be hosted/distributed.

## Other considerations to think about

## See Also