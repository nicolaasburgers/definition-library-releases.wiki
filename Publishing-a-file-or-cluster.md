## Overview
The word 'publish' is used in the DefinitionLibrary context to mean adding or creating a new version of a Grasshopper definition (file or cluster) to the library, which is defined as the set of GitHub repositories.  When you publish a file or cluster, you are adding a new entry into the version history of a definition stored in one of the repositories that have been saved in the connections list in the Settings pop-up window.

Versions of definitions start at one and increase in whole numbers as each new version is created.  Published versions cannot be changed; any changes are always published as new versions.  Currently you don't need to be already at the latest version of a definition to publish a new version; if the latest version of a cluster is 5, yet you're using version 3 in your current file and have made modifications to it, you can publish that change as version 6.

When you first publish a definition to a particular repository, the version history remains on that repository and cannot be moved to another repository.  However, under certain conditions, you can *fork* a definition.  Forking involves creating an entirely new (version 1) definition with a different name, based on an existing definition.

## Navigating the user interface for publishing
DefinitionLibrary has a Publish pop-up window from which you can do all of your publishing, including both adding new definitions and new versions of existing definitions in the library.  The pop-up is displayed when you click on "Publish ..." or "Publish selected cluster" in the Library menu.

If you have anything other than a single cluster highlighted on your canvas at the time you expand the Library menu by clicking on "Library" in the top menu, the relevant menu item will be displayed as "Publish ..."; if you do have a single cluster highlighted then this item in the menu will be displayed as "Publish selected cluster".

Depending on this, when the Publish pop-up window is displayed, it will either contain information about the current file and *all* the clusters currently on the canvas, or just the selected cluster.  

During the loading of the pop-up window, DefinitionLibrary compares the entire contents of each with its published counterpart (including the particular version) so it is able to ascertain whether the contents have changed since that file or cluster was last retrieved or updated from the library

There are two options at the top of the window; selecting or de-selecting these will affect the contents of the main list underneath them:
- Publishable - the file and cluster(s) in this list are all those that have yet to be published to the library and those whose contents have been modified since they were retrieved from the library
- Identical to published version - the file and cluster(s) in this list exactly match a version of a published definition

Inside the box of information relating to the file or a cluster, the published name and version will be displayed.  If the contents of the file or cluster are different to its published counterpart, an asterisk will be displayed next to the version.

This box will also contain a text field into which you can add a note.  This note will be displayed next to the version number in all version history lists throughout the plug-in's user interface.  Enter text which will help yourself or your teammates decide which version to use for a future particular situation and/or indicate relevant improvements or salient aspects of that particular version.

There is also an icon displayed signifying the kind of publish that would occur when you press the "Publish" button in that box:
- New: this is completely new definition
- Update: this will become a new version of an existing definition
- Fork: this will create a new definition (starting at version 1) based on a version of an existing definition; it will record in its meta data the definition and version it was based on

## Publishing your first definition
At the point of creating any new repository in GitHub, it is completely blank and GitHub suggests that you add your first file.  However, this is not recommended when you use DefinitionLibrary; the plug-in assumes that all changes to the repositories in the connections list in the Settings pop-up window are made by itself, so it's recommended you leave the plug-in to make changes as/when it deems necessary.  

You don't need to manually prepare the repository in any way by adding initial files or branches - DefinitionLibrary will do all of that when you publish the first version of your first definition.

Once you publish, the user interface will display library information:
- if you've published the file, the menu at the top will display "Library: <published name> v<published version>"
- for all clusters you've published, the name and version will appear above the cluster component on the canvas

In the case of clusters, the display of the name and version are not added to the definition, so you can share the Grasshopper file with others who don't have DefinitionLibrary installed.