## Overview
The word 'publish' is used in the DefinitionLibrary context to mean adding or creating a new version of a Grasshopper definition (file, cluster or Hops definition) to the library, which is defined as the set of GitHub repositories.  When you publish a definition, you are adding a new entry into the version history of that definition stored in one of the repositories that have been saved in the connections list in the Settings pop-up window.

Versions of definitions start at one and increase in whole numbers as each new version is created.  Published versions cannot be changed; any changes are always published as new versions.  Currently you don't need to be already at the latest version of a definition to publish a new version; if the latest version of a cluster is 5, yet you're using version 3 in your current file and have made modifications to it, you can publish that change as version 6.

When you first publish a definition to a particular repository, the version history remains on that repository and cannot be moved to another repository.  However, under certain conditions, you can *fork* a definition.  Forking involves creating an entirely new (version 1) definition with a different name, based on an existing definition.

Unlike for the Update pop-up window, the plug-in will only display the Publish window if the file, and any nested exported & referenced clusters, be fully saved and updated before any can be published.  This is to avoid some possible complexity, particularly relating to exported & referenced clusters.

Any time a cluster is published, the relevant local `.gh` and `.ghcluster` files are saved.

## Navigating the user interface for publishing
### DefinitionLibrary UI
DefinitionLibrary has a Publish pop-up window from which you can do all of your publishing, including both adding new definitions and new versions of existing definitions in the library.  The pop-up is displayed when you click on "Publish ..." or "Publish selected cluster" in the Library menu.

If you have anything other than a single cluster highlighted on your canvas at the time you expand the Library menu by clicking on "Library" in the top menu, the relevant menu item will be displayed as "Publish ..."; if you do have a single cluster highlighted then this item in the menu will be displayed as "Publish selected cluster".

Depending on this, when the Publish pop-up window is displayed, it will either contain information about the current file and *all* the clusters and Hops definitions currently on the canvas, or just the selected cluster or Hops component.

During the loading of the pop-up window, DefinitionLibrary scans the current definition (on the canvas) as well as all the clusters and Hops components inside, and any nested inside those, and so on down throughout the entire hierarchy, irrespective of whether they are internal or external (referenced as an external file).  It makes use of Grasshopper's groups (e.g. "this cluster is used __ times") and compares the entire contents of one copy of each group with its published counterpart.  
Through this process, it is able to ascertain whether the contents, per group of cluster copies, have changed since they were last retrieved or updated from the library.

There are two options at the top of the window; selecting or de-selecting these will affect the contents of the main list underneath them:
- Publishable - the file, cluster(s) and Hops component(s) in this list are all those that have yet to be published to the library and those whose contents have been modified since they were retrieved from the library
- Identical to published version - the file, cluster(s) and Hops component(s) in this list exactly match a version of a published definition

If you have cluster or Hops definition A, which contains cluster or Hops definition B, and you haven't specifically altered A but have altered B, then A will also be displayed as "publishable", since modifications cause all other parent definitions, and the top Grasshopper file, further up the hierarchy to be modified. 

Inside the box of information relating to the definition, the published name and version will be displayed.  If the contents are different to its published counterpart, an asterisk will be displayed next to the version.  All copies of a cluster with the same published name and version, and all Hops components referencing the same external file will be grouped into one entry in this list.  If the cluster or hops component is nested inside others, the full paths through the hierarchy will be displayed when you tick the "More Details" button.

This box will also contain a text field into which you can add a note.  This note will be displayed next to the version number in all version history lists throughout the plug-in's user interface.  Enter text which will help yourself or your teammates decide which version to use for a future particular situation and/or indicate relevant improvements or salient aspects of that particular version.

There is also an icon displayed signifying the kind of publish that would occur when you press the "Publish" button in that box:
- New: this is completely new definition
- Update: this will become a new version of an existing definition
- Fork: this will create a new definition (starting at version 1) based on a version of an existing definition; it will record in its meta data the definition and version it was based on

### Grasshopper UI
In addition to the using the Publish pop-up window provided by DefinitionLibrary, there are some information you can enter into the native Grasshopper pop-up window that appears when you right click on a cluster and select 'properties' which will also be saved in the repositories:
- NickName
- Description

> Important note for these properties: DefinitionLibrary doesn't recognise changes to these fields as a publishable modification of the cluster in their own right.  However, if there are any changes to the contents of the cluster, then any changes to the NickName and Description fields will be saved at their respective locations in the repository.

## Publishing your first definition
At the point of creating any new repository in GitHub, it is completely blank and GitHub suggests that you add your first file.  However, this is not recommended when you use DefinitionLibrary; the plug-in assumes that all changes to the repositories in the connections list in the Settings pop-up window are made by itself, so it's recommended you leave the plug-in to make changes as/when it deems necessary.  

You don't need to manually prepare the repository in any way by adding initial files or branches - DefinitionLibrary will do all of that when you publish the first version of your first definition.

Once you publish, the user interface will display library information:
- if you've published the file, the menu at the top will display "Library: [published name] v[published version]"
- for all clusters you've published, the name and version will appear above the cluster component on the canvas

The displays of the names and versions above clusters are not added to the definition, so you can share the Grasshopper file with others who don't have DefinitionLibrary installed.

## Ownership of definitions
Whoever publishes the first version of any definition becomes the owner, also known as the maintainer.  Only the owner/maintainer can create new versions of a published definition; if anyone else makes a change to a local copy of a published cluster, when they try to publish, DefinitionLibrary will present that as a Fork.

Ownership of any particular published definition can be transferred to another person by:
1.  Loading the Import window
2.  Searching for a particular definition then highlighting it in the left panel of the results lists
3.  Pressing "Change Maintainer"
4.  Selecting the person from the list and pressing "Change"

Note that for public repositories, you could import/download files but you're not able to change maintainer unless you're also a GitHub collaborator for that repository.

## Publishing new versions of definitions
There are slight differences in the how the buttons operate for internal and exported & referenced clusters.

### Internal clusters or Hops components
Internal clusters or Hops components can be published at any level.  For example, if cluster A contains B, which intern contains cluster C, then you can choose to publish at any level: either A, B or C.

### Exported & Referenced clusters
Any time a cluster contains at least one exported & referenced cluster, the "Publish" button for all of its "parents" will be disabled until that exported & referenced cluster is published.  This is to ensure the local `.ghcluster` files remain in an up-to-date, healthy state.
