## Overview

This documentation uses some terms and references concepts which might be new to the reader or not intuitive - hopefully the list below will help with understanding of the Wiki content in general.

#### Compare
The act of comparing the content of a particular definition at a particular version with the contents of that definition and version that is saved in the library.

#### Definition
This is the general term for the content of Grasshopper files (`.gh`) and clusters (either present just in the file or exported and referenced as `.ghcluster` files).

#### Internal clusters
If a cluster is only stored in its host definition and *not* exported and referenced, then it's called an internal cluster.

#### Library
The collection of GitHub repositories configured to store your files, meta data and version history of those files.  The URLs of these repositories are saved in the settings.

#### Nested clusters
A cluster (either as internal or exported & referenced) used inside a definition.  This includes clusters at any level beyond that - i.e. a cluster inside a cluster, inside a cluster, inside a cluster and so on.  When you search for a definition, you can search by nested clusters, which will return all definitions which contain instances of a specific cluster.

#### Private repository
A repository that is only visible to you or to your team.

#### Public repository
A repository that is visible to the wider world.  Anyone who has DefinitionLibrary installed and knows the URL of a public repository (which has been populated by someone using DefinitionLibrary) can access the definitions stored on there, without needing to be part of the author's team or be connected to the author in any way.

#### Publish
The act of sending the definition contents to GitHub for it to store as a new definition (version 1) or creation of a new version of an existing definition

#### Repository
A storage resource in the cloud set up within a GitHub account, used to store files and the version history of these files.  The version history also includes labels, also known as called tags (GitHub tags, not to be confused with tags used in the search function of DefinitionLibrary) and branches.