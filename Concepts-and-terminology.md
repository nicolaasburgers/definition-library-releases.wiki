## Overview

This documentation uses some terms and references concepts which might benefit from explicit explanation or not be intuitive - hopefully the list below will help with understanding of the Wiki content in general.

#### Definition
This is the general term for the content of Grasshopper files (`.gh`), snippets (which are also saved as Grasshopper files in the library) and clusters (either present just in the file or exported and referenced as `.ghcluster` files).

#### Document library (SharePoint)
Not to be confused with the concept of the library, which refers to the set of locations storing published definitions and script code, a SharePoint document library is a particular type of resource that can exist inside a SharePoint site.

#### Disconnect
This denotes the 'forgetting' of any connection that a file or cluster has to the library; this involves the deletion of the information contained within that file or cluster which tells the plug-in where to find its published counterpart in the library (namely, the URL of the repository, its published name and version).

#### GitHub OAuth App
An OAuth App is an entity you can create on the GitHub platform which represents the application (in this case, the DefinitionLibrary plug-in in Grasshopper) that is accessing the GitHub platform.  Each OAuth App has a unique Client ID.  Importantly, it does not represent you as a user, or an organisation: it is essentially a "doorway" into the platform that the plug-in uses to authenticate.  OAuth Apps offer the ability for an entire class of "clients" (i.e. a set of DefinitionLibrary instances) to communicate with GitHub to be revoked in one action.
Each GitHub user and organisation can create multiple OAuth Apps, although only one is needed for DefinitionLibrary to communicate with GitHub.  Any user can use the Client ID of any other user's OAuth App (if they've shared it with them) to successfully communicate with GitHub using DefinitionLibrary.  However, in the case of GitHub organizations, they have the unique ability to restrict their repositories from being accessed through OAuth Apps not owned by that organization.

#### GitHub Organization
An entity created to exist on the GitHub platform alongside individual user accounts.  GitHub organizations can own its own repositories and offers planning and tracking features.  GitHub organizations have the ability to create teams of users and there are more ways to control access to repositories. 
One key aspect of GitHub organizations is that they can restrict which OAuth Apps can access its repositories, which is not the case with repositories owned by user accounts.

#### GitHub user
When you create a GitHub account as an individual, you create a user account.  Any repository you created will be owned by you as a private or public repository.  GitHub organizations can be created while logged in as a user.

#### Internal clusters
If a cluster is only stored in its host definition and *not* exported and referenced, then it's called an internal cluster.

#### Internal repository
This type of repository can only be created within GitHub organisations, if enabled in the organisation's settings.  Internal repositories are visiable to all members of an organisation; in contrast, private respositories are only visible to those specifically assigned as having access.

#### Library
The collection of GitHub repositories configured to store your files, meta data and version history of those files.  The URLs of these repositories are saved in the settings.

#### Modified content (*)
When a published file, cluster, snippet, Hops definition or script code differs from the copy in the library at that version, an asterisk (*) will appear. 
However there are some situations where this indication might be shown despite there being no actual modifications:
- if a definition has components which have some dynamically-added components based on input values of other inputs
- if a definition has components which have outputs which change name based on values of inputs
- after a major Rhino version change, such as a switch from Rhino 7 to 8: this will cause all definitions to be displayed as modified until they have a version published using the new Rhino version
- being a snippet: all snippets currently show as modified in all contexts other than the original instance that was used to publish the first version, with no actual changes since it was published from there

#### Nested clusters
A cluster (either as internal or exported & referenced) used inside a definition.  This includes clusters at any level beyond that - i.e. a cluster inside a cluster, inside a cluster, inside a cluster and so on.  When you search for a definition, you can search by nested clusters, which will return all definitions which contain instances of a specific cluster.

#### Private repository
A GitHub repository that is only visible to you or to your team.

#### Public repository
A GitHub repository that is visible to the wider world.  Anyone who has DefinitionLibrary installed and knows the URL of a public repository (which has been populated by someone using DefinitionLibrary) can access the definitions stored on there, without needing to be part of the author's team or be connected to the author in any way.

#### Publish
The act of sending the contents of a definition, or (coming soon) the source code of a C# or Python script component to a storage location (e.g. GitHub) for it to store as a new immutable version in the version history of that definition/code.

#### Registered App (SharePoint & OneDrive)
Similar to the GitHub OAuth App, a Registered App in the context of SharePoint or OneDrive is an entity created in Microsoft Azure which represents the application (in this case, the DefinitionLibrary plug-in in Grasshopper) that is accessing your Microsoft resources.  Each Registered App has a unique Client ID and also in some cases a Tenant ID.  
It is essentially a "doorway" into the Microsoft platform that the plug-in uses to authenticate but importantly, it is restricted to act within your own rights and permissions.

#### Repository
A storage resource in the cloud set up within a GitHub account, used to store files and the version history of these files.  The version history also includes labels, also known as called tags (GitHub tags, not to be confused with tags used in the search function of DefinitionLibrary) and branches.

#### Shared Folder
Both forms of OneDrive (personal and business) enables sharing by folder as the main mechanism of sharing with others. For OneDrive for business, permissions for people can be assigned through group memberships as well as explicit individuals, but for personal OneDrive, they need to be added as individuals.

#### Slug
A slug is a formatted counterpart of the published name, used to avoid technical risks related to special characters, spaces and others, when communicating with storage platforms. To arrive at a slug, all capital letters are made lower case, anything other than letters (a-z), numbers (0-9) and a hyphen are removed, and spaces are replaced with an underscore. For example: the slug of "Rotating-Arm 50.1_ex" would be `rotating-arm_501ex`.

#### Snippet
In the general sense, a snippet is a portion of a Grasshopper file - a subset of all the components/parameters/etc and connections between them. In the context of DefinitionLibrary, it's a portion of a Grasshopper file that's contained within a group that meets certain requirements:
- all components/parameters within the rectangular bounds of the group have been added to the group itself
- all components/parameters in the group aren't members of any other group which aren't also wholly contained in the group; i.e. there can't be partial overlap of any other groups
There is one exception to the previous point, to enable nested snippets: 
- a snippet is recognised as nested by DefinitionLibrary if the nested snippet group itself is a member of the parent snippet but none of its actual components/parameters are members of the parent snippet group.

#### Update
The act of comparing the content of a cluster, Hops definition, snippet (coming soon) or a script component (coming soon) that is saved in the library and either reverting back to the contents saved against that current version or updating to a new version or rolling back to a previous version.