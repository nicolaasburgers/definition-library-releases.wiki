## Overview
The Import/manage window is where you are able to search the library; it acts as a sort of catalogue of definitions (files, clusters and definitions suitable for Hops).  It is also the window from which you can download files or import clusters or Hops definitions from the library onto the canvas.

### Clusterable and Hopable definitions

All definitions published to the repositories in the library are published as `.gh` files - yes, even clusters.  When a cluster is published, the internal Grasshopper document is extracted and saved in GitHub.

The presence of at least one cluster input or output component marks a definition (in its meta data, also saved in GitHub) as being *clusterable*.
The presence of at least one `Get Number`/`Get Integer`/etc input or `RH_OUT` output (which is a group whose name starts with `RH_OUT:` and contains just one parameter) marks a definition that is able to be used by a Hops component, and therefore *hopable*.

It is possible for a definition to be both clusterable and hopable.

In general, any definition can be downloaded and opened as a new document in the Grasshopper window as a `.gh` file - even if they were initially published as a cluster.  When this occurs, the cluster input and output components will be present but otherwise it can be treated as a normal Grasshopper file.  If you remove all of these cluster input/output components and publish this as a new version, DefinitionLibrary will mark that version as non-clusterable, and similarly if you remove the elements stated above as required for the plug-in to see a definition as hopable, the next version will not be marked as hopable.

### Descriptions

The description markdown (`.md`) file is only added if you have created custom content in the file's description field (in its properties), or in the cluster's properties in its right-click menu. If this has ever been set at any point in its publishing history, then the contents of that will be saved into a markdown (`.md`) file in the repository and will be treated as the current content irrespective of version, until it's changed in the future.

The most recent version of this description text will be used in two places:
- in the Import/manage window, when an item in the search results list is selected, the most recent description will be displayed in the bottom left box
- when a cluster with a description is imported onto the canvas, the most recent description - regardless of the selected cluster version - will be set as the value for the Description field in the cluster's properties.

In addition to the Description field, if the cluster ever had a custom value in its NickName field, it will be saved in the meta data for the cluster.  In this case, when a cluster is imported at a particular version, the most recent NickName - up to and including the selected version - is set as the value for the NickName field in the cluster's properties.

### Searching

When the Import window is loaded, the window obtains data from GitHub about the latest versions of all the definitions across all the repositories saved in the connections list in the Settings pop-up and displays them in the list in the left list panel.  Once you select a row in that list, it obtains information from GitHub about the version history of that selected definition and displays that in the right panel.  Once you select a version in the right panel, the buttons below become enabled.

Searching by tags involves typing a tag in the relevant text box; the window will try to auto-complete your tag but you can cancel that by pressing backspace.  When you've completed typing a tag or if the auto-completed tag is correct, pressing Enter will add that to the window to the right of that text box.  Another way of selecting a tag - which could be used in conjunction with typing and auto-completion - is clicking on the arrow down button to select the tag from the drop-down list.

All the search terms, including author, nested clusters, and so on, are *additive*.  There is no way yet to set any other condition (such as a logical 'or' condition) to the search terms.

### Downloading a file
The "Download and open as separate file" button, when enabled and pressed:
1.  Downloads the definition at the selected version from its corresponding GitHub repository and saves it to your default download location (as configured in the Settings pop-up window) as a file with a `.gh` extension
2.  Opens the file in the Grasshopper window

### Importing a cluster
The "Import as cluster" button, when enabled (which will only be true if the selected definition version is clusterable) and pressed:
- Downloads the definition at the selected version from its corresponding GitHub repository and adds it to the definition on the canvas at the position the mouse cursor was at the last left-mouse-button click

DefinitionLibrary will also set values to the following fields in the cluster properties (right click on a cluster and select 'properties') if it finds the necessary information in the repository:
- Name: the published name will be set as the value for the Name field
- NickName: if a cluster had a nickname when it was published at any version previous to the one selected for import, the most recent value up to that version will be set for the NickName field
- Description: if a cluster had a description when it was published at any version at all - even if it was first entered at a later version that the one selected for import - the most recent value will be set for the Description field

Clusters are imported as internalised clusters by default and recommends you use internalised clusters.  If you want an imported cluster to be saved as a file, you can manually right-click the cluster and select "export & reference".

### Importing a Hops definition
The "Import as Hops" button, when enabled (which will only be true if the selected definition version is hopable) and pressed:
- Downloads the definition at the selected version from its corresponding GitHub repository and adds it to the definition on the canvas at the position the mouse cursor was at the last left-mouse-button click

Hops definitions are imported as externalised (saved to an external file) by default.  If you want an imported Hops definition to be run as an internalised component, you can manually right-click the Hops component and select "internalise".  This is currently not recommended due to an intermittend issue where some wires are disconnected when updating its published version.