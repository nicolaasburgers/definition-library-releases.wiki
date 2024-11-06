# What is DefinitionLibrary?
DefinitionLibrary is a plug-in for [Rhino 3D](https://www.rhino3d.com/)/[Grasshopper](https://www.rhino3d.com/features/#grasshopper) which provides an external library with version histories and searchable meta-data to which you can publish and retrieve your Grasshopper files, clusters and Hops definitions.  DefinitionLibrary currently uses [GitHub](https://github.com/) repositories to store definitions (files, clusters & Hops definitions) and meta-data and offers all library-related actions inside pop-ups and other visual tools inside the Grasshopper window itself.

# What problems does it solve?
## Searchability for files, clusters and Hops definitions
It is currently difficult for individuals and teams who maintain a set of Grasshopper files and clusters to be able to search their library to find a file, cluster or Hops definition.  DefinitionLibrary enables users to apply tags to them, and search for them using names, tags, author (for teams) and other meta-data.

## Safe & efficient re-use of clusters and Hops definitions
Without DefinitionLibrary:
- re-using clusters would be done by either copying-and-pasting clusters from one context to another, or exporting clusters to file and referencing them. The former requires any improvements to be applied separately for each instance, and the latter doesn't allow you to control which version of the cluster is used for each reference
- re-using Hops definitions would be done by copying-and-pasting Hops components from one file to another or manually copying and setting file paths to newly-added Hops definition
Doing the above doesn't handle versions and in some cases could cause a change to a shared definition to affect other people's files. DefinitionLibrary offers protected version histories and a quicker, smoother way to re-use these in other files; by searching for them from the library and pressing "import".

## Real-time colla

# How does it work?
## Overview
DefinitionLibrary uses one or more GitHub repositories to store:
- files, clusters and Hops definitions in binary format
- meta-data for each definition in text file format
- descriptions of clusters in markdown format
The set of GitHub repository URLs is known as the 'library'.

Currently, you will need to create a GitHub account.  If you're working individually, or if you're the digital leader of your team, you will need to use the GitHub website to create one or more repositories and to obtain an ID to use in authentication by the plug-in.  This only needs to be done once.  Access to the repositories is controlled within the GitHub website by the owner of each repository.

> Important note for more technical readers familiar with git: DefinitionLibrary does *not* create a local clone of any repository.  The word 'publishing' refers to the plug-in using the GitHub API to upload file/cluster content to GitHub's servers.  A 'local copy' is a copy of the file saved on a hard disk or network drive, where the link to the library is saved in Document Properties → Revisions rather than any git mechanism such as a cloned repository.  Essentially, the plug-in uses GitHub (through its API) as a remote storage mechanism rather than the usual pattern involving local cloned repositories pushing to/pulling from remote repositories.

When publishing a definition (file, cluster or Hops definition) to the library, it's converted to a binary `.gh` file (if it's not already) and, together with a meta-data text file and (optionally) a description markdown file, are uploaded and added to one of the GitHub repositories.  Each time a new version is published, a new copy of that those files are updated and added to the library to sit alongside previous versions.  After a version is created, the Grasshopper definition nor its meta-data cannot be modified. The description markdown files are slightly different in that they are independent of versions; there is only one updated copy per definition.

The content of your GitHub repositories are visible outside Grasshopper - they each have a URL that you can browse to using a browser.

The library acts as an external source-of-truth for your definitions.  If you want to run a file from the library, it needs to be downloaded first.  If you want to use a cluster from the library, the content is downloaded and inserted into a new local cluster in your file.  If you want to use a Hops definition from the library, the definition is downloaded as a `.gh` file and set as the `path` value in a new local Hops component in your file.

Each of these maintains a connection with the library through data stored in its own Document → Properties → Revisions list.
If you're using a published file then after publishing a new version of it, you could delete that local copy because there is a copy of that stored in the library that you can always re-download and use at that particular version.

## Visual elements in the Grasshopper window and canvas
The plug-in adds a new Library menu to the top menu bar in the Grasshopper window and offers most of the library actions (downloading/importing, publishing, and so on) inside pop-up windows that it displays when those new menu options are clicked.  It also displays file and version in the menu bar if the current file has been published to the library and displays the name and version above every cluster or Hops component which has been published to the library.

## Communication with the external library
DefinitionLibrary uses the GitHub API to read and write information to the GitHub repositories.  The URLs and authentication data it needs to communicate with the API are stored in a settings file on your hard disk.

For each file, cluster and Hops component, its Document → Properties → Revisions entry tells the plug-in where to look in the library to find its meta-data and information about its published version history.  It is possible to tamper with this and break the connection with the library but this method is the best way to prevent accidental severing of key information.

# Principles guiding its design
These are the values, assumptions and principles that are driving the design and structure of the DefinitionLibrary plug-in:
1.  Avoid locking users into proprietary storage platforms:
    - GitHub is part of the Internet 'furniture', robust and well supported, which makes it very much more preferable than this plug-in requiring the users to lock themselves into a storage solution that the DefinitionLibrary controls
    - Using a non-proprietary platform for storage avoids a lot of extra work that would be necessary for the DefinitionLibrary
2.  As many actions as possible, other than the minimum required to be done on the GitHub website, should be available from within the Grasshopper window itself
3.  The GitHub set-up and authentication should be as easy as possible
4.  The Grasshopper files, clusters and Hops definitions to be as portable as possible:
    - they shouldn't all need to be saved in one particular location (locally or on the network) for the plug-in to use them in relation to the library; i.e. avoid local clones of repositories
    - they should be able to be exchanged with people who *don't* have DefinitionLibrary installed
5.  The plug-in shouldn't try to cover all bases when it comes to communication between (human) teammates 
    - it should display information and guidance in the user interface where it's not onerous to implement and where it would increase efficiency, but not aim to enable a team to completely rely on this information & guidance in place of human interaction and coordination - human interaction within a team is vital!
6.  Good faith is assumed among teammates
    - in terms of restricting access to your definitions at all, it should use GitHub's inherent security mechanisms to control access; however, within a team, just do enough to prevent accidental actions that compromise data integrity rather than promise it can withstand actions in bad faith
7.  Avoid being too "techy" in the way functionality is presented 
    - the assumed audience for this plug-in are those who are skilled in creating Grasshopper definitions rather than professional software developers or administrators, so the language and packaging of functionality should be composed to suit that level of technical skill (and no higher) wherever possible
8.  Making functionality easier to use, for more people, is more important than optimal use of technology - this plug-in doesn't aim to use git and GitHub in the standard software-engineering way (like making local copies of repositories) and it doesn't optimise for minimal storage space; any available effort is prioritised towards creating value for a wider set of users 