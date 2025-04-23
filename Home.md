# What is DefinitionLibrary?
DefinitionLibrary is a plug-in for [Rhino 3D](https://www.rhino3d.com/)/[Grasshopper](https://www.rhino3d.com/features/#grasshopper) which enables your team to copies of your content in an external, searchable versioned cloud library, to enable efficient discovery, re-use and version management of your team's Grasshopper work.

You can publish content from the canvas and import content from the library onto the canvas, where content can be:
- definitions:
    - whole files
    - clusters
    - Hops definitions
    - snippets - subsets of a Grasshopper file, like an exploded cluster
- source code
    - C#: from inside C# script components (Rhino 7 & 8)
    - IronPython: from inside GhPython script components (Rhino 7) and IronPython components (Rhino 8)
    - Python 3: from inside Python 3 script components (Rhino 8 only)

DefinitionLibrary can connect to and use the following cloud storage types:
- GitHub: private, internal and public repositories under an individual's account or within a GitHub organisation
- Local and network folders
- OneDrive (business and personal): any folder which you share through the creation of a sharing link
- SharePoint: document libraries inside a site
> create a site in your company's SharePoint, go to its home page, select "Add New" -> "Document library" -> blank

In addition to content, it stores:
- meta-data - published name, tags, author, maintainer, date, plug-ins used
- documentation - in plain text or markdown

> Note: DefinitionLibrary is still in beta mode and certain features will be subject to a license fee from the first production version onwards.

# What problems does it solve?
## Searchability for your Grasshopper work
Currently there is no way to record your Grasshopper work with a name, tags and other meta data and a version history. Without DefinitionLibrary, the closest thing is:
- saving your files in a network folder with a file naming convention
- copying useful portions of files (snippets) into new files and saving them, as above
- exporting and referencing clusters as `.ghcluster` files, with a naming convention
- manually extracting code form script components saving them in text format, with a naming convention
Searching for content using file names is limited and prone to human error.

## Safe & efficient re-use of Grasshopper logic
Without DefinitionLibrary:
- re-using clusters, snippets or code scripts could be done by copying and pasting from one file to another, but that makes it difficult to apply improvements across multiple files
- re-using clusters could also be done by importing saved `.ghcluster` files but changing such a cluster referenced in one file affects other files that reference the same cluster, with sometimes undesirable consequences
- re-using Hops definitions could also be done by manually copying and setting file paths to newly-added Hops definition, but that is a bit fiddly to do

Doing the above doesn't handle versions and allow you to both improve the logic and allow you to control the version of it that is used in every instance in every file.
DefinitionLibrary offers protected version histories and a quicker, smoother way to re-use these in other files; by searching for them from the library and pressing "import", all from within Grasshopper.

## Real-time collaboration
Sharing updates to shared logic across multiple people working together is currently difficult; DefinitionLibrary allows your colleagues to see your updates to the shared library instantly and optionally update their version of a published cluster/definition/script to your latest, or leave it until a convenient time.

# How does it work?
## Overview
DefinitionLibrary connects to one or more locations of these types:
- GitHub repositories
- Document libraries within SharePoint sites
- Shared folders in OneDrive for business and personal
- Folders on the local or network drives

The set of these locations is known as the 'library'.

To store in GitHub, you will need to create a GitHub account.  If you're working individually, or if you're the digital leader of your team, you will need to use the GitHub website to create one or more repositories and to obtain an ID to use in authentication by the plug-in.  This only needs to be done once.  Access to the repositories is controlled within the GitHub website by the owner of each repository.

> Important note for more technical readers familiar with git: DefinitionLibrary does *not* create a local clone of any repository.  The word 'publishing' refers to the plug-in using the GitHub API to upload file/cluster content to GitHub's servers.  A 'local copy' is a copy of the file saved on a hard disk or network drive, where the link to the library is saved in Document Properties → Revisions rather than any git mechanism such as a cloned repository.  Essentially, the plug-in uses GitHub (through its API) as a remote storage mechanism rather than the usual pattern involving local cloned repositories pushing to/pulling from remote repositories.

When publishing a definition (file, cluster, Hops definition or snippet) to the library, it's packaged as a binary `.gh` file and a copy of it is added to a chosen location. Similarly, when publishing script code, it's modified slightly to enable easier integration into external codebases and added to a chosen location.
Each time a new version is published, it is added to the version history. After a version is created, it cannot be modified, and its version-specific meta data is immutable. The description markdown files, however, are independent of versions; there is only one updated copy per published definition/script code and only the latest version is ever shown.

The content of your published definitions and code are visible and accessible (within your permission limits configured on the relevant platform) outside Grasshopper.

The library acts as an external source-of-truth for your definitions and script code.  If you want to run anything from the library, it needs to be downloaded first.  If you want to use a cluster from the library, the content is downloaded and inserted into a new local cluster in your file.  If you want to use a Hops definition from the library, the definition is downloaded as a `.gh` file and set as the `path` value in a new local Hops component in your file.  If you want to run script code from the library, the plug-in creates the appropriate script component and injects the source code.

If you're using a published definition or script, you could delete that local copy and re-import it anew, at any particular version, from the library.

## Visual elements in the Grasshopper window and canvas
The plug-in adds a new Library menu to the top menu bar in the Grasshopper window and offers most of the library actions (downloading/importing, publishing, and so on) inside pop-up windows that it displays when those new menu options are clicked.  It also displays file and version in the menu bar if the current file has been published to the library and displays the name and version above every cluster or Hops component which has been published to the library.

## Communication with the external library
DefinitionLibrary uses the GitHub API and the Microsoft Graph API to read and write information to the GitHub repositories and SharePoint/OneDrive locations, respectively.  The URLs and authentication data it needs to communicate with the API are stored in a settings file on your hard disk.

Each instance of a published file, cluster, Hops definition, snippet or script maintains a connection with the library through data stored within itself:
- for files, clusters and Hops definitions: in its own Document → Properties → Revisions list
- for snippets: in the Description field of the group
- for script code: in the Description or the Tooltip of the script component

# Principles guiding its design
These are the values, assumptions and principles that are driving the design and structure of the DefinitionLibrary plug-in:
1.  Avoid locking users into proprietary storage platforms:
    - GitHub, SharePoint and OneDrive are robust, well known and well supported
    - common platforms like the above enable users to easily access their published work without using the plug-in
    - Using a non-proprietary platform for storage avoids a lot of extra work that would be necessary for the DefinitionLibrary
2.  As many actions as possible should be available from within the Grasshopper window itself
3.  The GitHub, SharePoint and OneDrive set-up and authentication should be as easy as possible
4.  The Grasshopper files, clusters and Hops definitions to be as portable as possible:
    - they shouldn't all need to be saved in one particular location (locally or on the network) for the plug-in to use them in relation to the library; i.e. avoid local clones of repositories
    - they should be able to be exchanged with people who *don't* have DefinitionLibrary installed
5.  The plug-in shouldn't try to cover all bases when it comes to communication between (human) teammates 
    - it should display information and guidance in the user interface where it's not onerous to implement and where it would increase efficiency, but not aim to enable a team to completely rely on this information & guidance in place of human interaction and coordination - human interaction within a team is vital!
6.  Good faith is assumed among teammates
    - in terms of restricting access to your definitions at all, it should use GitHub's or SharePoint/OneDrive's inherent security mechanisms to control access; however, within a team, just do enough to prevent accidental actions that compromise data integrity rather than promise it can withstand actions in bad faith
7.  Avoid being too "techy" in the way functionality is presented 
    - the assumed audience for this plug-in are those who are skilled in creating Grasshopper definitions rather than professional software developers or administrators, so the language and packaging of functionality should be composed to suit that level of technical skill (and no higher) wherever possible
8.  Making functionality easier to use, for more people, is more important than optimal use of technology - this plug-in doesn't aim to use git in the software-engineers would typically use for their code (like making local copies of repositories) and it doesn't optimise for minimal storage space; any available effort is prioritised towards creating value for a wider set of users 