A service for hosting and distributing Flatpak applications.

## v1 specification

* Git tree containing recipes, or links to recipes
* Review and CI pipeline to build the recipes
* x86 and ARM V7/V8 builders
* Team responsible for maintenance, support and licensing
* PR workflow to make/review changes
* Server hosting a repository, to distribute binaries
* Single GPG key
* Static website with: home page, contact details, disclaimers, download link for the repository .flatpakrepo file
* Only distribute applications that are Free Software or that use "extra data" downloads at install time
* Host application screenshots
* GNOME Foundation to act as incubator: to provide legal organization and infrastructure
* Archive distributed source code for license compliance
* Contributor agreement for uploaders to carry liability for what they upload
* Disclaimer that Flathub has no obligation to distribute anything
* Build status and logs (could be Travis)

## Action items

* GNOME Foundation Board: needs to agree to the plan, resolve legal requirements - Neil/Allan
* Organize a hackfest - Cosimo
* Downstream interface - Matthias
* ~~Create [Github repo](https://github.com/flatpak/flathub) and team - Alex~~
* Setup IRC channel and private mailing list for the review team - Allan
* Recruit review team - Allan
  * Reviewers to sign the key
  * Document review and contribution procedure
* Organize 2-weekly call - Allan

## Development plan

* Pull all the recipes together - happening [here](https://github.com/flatpak/flathub)
* Build scripts (based on existing ones from Alex and Endless) - happening [here](http://flathub.org/builds/#/)
* Local builds
* Stable releases