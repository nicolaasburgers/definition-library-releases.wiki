## Overview
The Import/manage window is where you are able to search the library; it acts as a sort of catalogue of definitions (files, clusters, Hops definitions and snippets) and script code (C#, IronPython and Python 3).

All definitions can be imported as snippets (coming soon) and if they're clusterable and/or hopable they can be imported as clusters and Hops definitions, respectively.

Script code (coming soon) can be imported as script components.  During the import process, the plug-in creates a script component, injects it with the script code and adds it to the file open in the canvas.

All types of definitions, including clusters and snippets, can be downloaded as files.  When you download a definition, a local Grasshopper file (with extention `.gh`) of the definition is created.  If the chosen definition version was published as a cluster, then you will see cluster input components in the `.gh` file, and similarly you will see the input and output parameters needed for Hops definitions if that was the form it was in when it was published.

At this point you can't download C# or Python script code through the plug-in and can only be imported as script components.

## Content
### Clusterable and Hopable definitions

The presence of at least one cluster input or output component marks a definition (in its meta data, also saved in GitHub) as being *clusterable*.
The presence of at least one `Get Number`/`Get Integer`/etc input or `RH_OUT` output (which is a group whose name starts with `RH_OUT:` and contains just one parameter) marks a definition that is able to be used by a Hops component, and therefore *hopable*.

It is possible for a definition to be both clusterable and hopable.

If you remove all of these cluster input/output components and publish this as a new version, DefinitionLibrary will mark that version as non-clusterable, and similarly if you remove the elements stated above as required for the plug-in to see a definition as hopable, the next version will not be marked as hopable.

### Snippets
Snippets need not have any input or outputs components and as such, any definition can be imported as a snippet.  Snippets can only be published from groups on the canvas; the resulting definition in the library does **not** include this outer group, although it does contain all subgroups.

### Script code
The plug-in recognises these as essentially separate languages:
- C# - saved in the library as `*.cs` files inside the `cs` directory
- IronPython / GHPython - saved in the library as `*.py` files inside the `py2` directory
- Python 3 - saved in the library as `*.py` files inside the `py3` library

DefinitionLibrary automatically recognises the language and creates script components accordingly, so for example: an IronPython script component published to the library will be imported as a GhPython component in Rhino 7, and as an IronPython component in Rhino 8.
Note that Python 3 script code cannot be imported into a file using Rhino 7 Grasshopper as it doesn't support Python 3.

## Descriptions

The description markdown (`.md`) file is only added if you have created custom content in the file's description field (in its properties), or in the cluster's properties in its right-click menu. If this has ever been set at any point in its publishing history, then the contents of that will be saved into a markdown (`.md`) file in the repository and will be treated as the current content irrespective of version, until it's changed in the future.

The most recent version of this description text will be used in two places:
- in the Import/manage window, when an item in the search results list is selected, the most recent description will be displayed in the bottom left box
- when a cluster with a description is imported onto the canvas, the most recent description - regardless of the selected cluster version - will be set as the value for the Description field in the cluster's properties.

In addition to the Description field, if the cluster ever had a custom value in its NickName field, it will be saved in the meta data for the cluster.  In this case, when a cluster is imported at a particular version, the most recent NickName - up to and including the selected version - is set as the value for the NickName field in the cluster's properties.

## Searching

When the Import window is loaded, the window obtains latest version data from all locations within the library and displays them in the list in the left list panel.  Once you select a row in that list, it obtains information from its host location about its version history and displays that in the right panel.  Once you select a version in the right panel, the buttons below become enabled.

Searching by tags involves typing a tag in the relevant text box; the window will try to auto-complete your tag but you can cancel that by pressing backspace.  When you've completed typing a tag or if the auto-completed tag is correct, pressing Enter will add that to the window to the right of that text box.  Another way of selecting a tag - which could be used in conjunction with typing and auto-completion - is clicking on the arrow down button to select the tag from the drop-down list.

All the search terms, including author, nested clusters, and so on, are *additive*.  There is no way yet to set any other condition (such as a logical 'or' condition) to the search terms.

## Actions
### Downloading a file
The "Download and open as separate file" button, when enabled and pressed:
1.  Downloads the definition at the selected version from its corresponding host location and saves it to your default download location (as configured in the Settings pop-up window) as a file with a `.gh` extension
2.  Opens the file in the Grasshopper window

### Importing a cluster
The "Import as cluster" button, when enabled (which will only be true if the selected definition version is clusterable) and pressed:
- Downloads the definition at the selected version from its corresponding host location and adds it to the currently-loaded file in the canvas in the first free space it finds from the middle-left part of the viewing area

DefinitionLibrary will also set values to the following fields in the cluster properties (right click on a cluster and select 'properties') if it finds the necessary information in the storage location:
- Name: the published name will be set as the value for the Name field
- NickName: if a cluster had a nickname when it was published at any version previous to the one selected for import, the most recent value up to that version will be set for the NickName field
- Description: if a cluster had a description when it was published at any version at all - even if it was first entered at a later version that the one selected for import - the most recent value will be set for the Description field

Clusters are imported as internalised clusters by default and recommends you use internalised clusters.  If you want an imported cluster to be saved as a file, you can manually right-click the cluster and select "export & reference".

### Importing a Hops definition
The "Import as Hops" button, when enabled (which will only be true if the selected definition version is hopable) and pressed:
- Downloads the definition at the selected version from its corresponding GitHub repository and adds it to the definition on the canvas at the position the mouse cursor was at the last left-mouse-button click

Hops definitions are imported as externalised (saved to an external file) by default.  If you want an imported Hops definition to be run as an internalised component, you can manually right-click the Hops component and select "internalise".  This is currently not recommended due to an intermittent issue where some wires are disconnected when updating its published version.

### Importing a snippet (coming soon)
The "Import as snippet" button, when enabled and pressed:
- Downloads the definition, creates a new outer group to contain the contents of the definition and adds it all to the currently-loaded file in the canvas in the first free space it finds from the middle-left part of the viewing area

Note that if this outer group is deleted then the snippet's connection to the library is lost.

DefinitionLibrary will also set values to the following fields in the cluster properties (right click on a cluster and select 'properties') if it finds the necessary information in the storage location:
- NickName: if a the definition was in a container (a cluster, Hops component or group) that had a nickname when it was published then the most recent value up to that version will be set for the NickName field

Note that the documentation is currently not added for snippets but this will be addressed in the near future.