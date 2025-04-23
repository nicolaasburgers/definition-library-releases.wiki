## Overview
This page is for users with advanced knowledge of git and a high level of general IT knowledge. The workflow described here allows for more powerful access to the content stored in the library so operations described here should be treated with caution. It describes actions you can undertake outside of Grasshopper and therefore not using DefinitionLibrary but which will nevertheless be recognised and work seamlessly with DefinitionLibrary.

>**Important note: currently only operations for GitHub repositories have been tested. It is not recommended to try the equivalent of anything described in this page for Grasshopper for SharePoint, OneDrive or file system storage locations.**

There are situations where contributing content to the library, particularly source code for script components, is most efficiently done outside of Grasshopper itself. One example is source code configured to be tested as part of automated test suites.

There are several operations for contributing and modifying content stored in GitHub repositories. In summary you can:
- add or create new versions of Grasshopper files (`.gh`)
- add or create new versions of source code files (`.cs` and `.py`)
- alter current maintainer of any published content
- remove published content

## Assumptions of GitHub repositories made by DefinitionLibrary
In order to ensure DefinitionLibrary continues to run smoothly for you and your colleagues, as you make changes, it is important to be aware of what the plug-in assumes to be the case in any GitHub repo it communicates with.

### Dedicated branches
Each published Grasshopper or source code content has a slug, which is a git-friendly version of the published name (refer to [Concepts and Terminology](https://github.com/nicolaasburgers/definition-library-releases/wiki/Concepts-and-terminology) for more information on slugs). The slug, and the name, should be unique across the whole library.

DefinitionLibrary assumes, for each individual published content, that there exists a branch with the identical name as its slug. This branch should exist for the life of that definition/script code and removed when the definition/script code is removed from the library. 

### Commits of changes content and meta data files
The plug-in itself always commits changes on the branch and uses pull requests to apply the changes for any new version, which could consist of:
- content files (`.gh`, `.cs` or `.py`)
- metadata files (`.metadata.txt`)
- description markdown (`.md`)
to the `main` branch in one atomic operation.

Strictly speaking, once the branch is created, it will recognise changes to content files committed directly on the `main` branch but it is recommended that the branch be used to commit manual changes, and that it is merged using a pull request to the `main` branch.

### Association between content changes and version numbers
DefinitionLibrary doesn't use commits to associate content and meta data files with each other. It finds the nth commit (on `main`) featuring changes to the content and separately finds the most recent commit (again on `main`) where the meta data file records a version number of n.

### Description markdown files
Unlike content and metadata files, the description markdown files are intended to be independent of versions and the plug-in doesn't ever arrive at any kind of version history for them.  For any published content, only the most recent version is every read and displayed at all times.

Therefore, strictly speaking you can update these on the `main` branch too but it is nevertheless recommended to commit these changes to the branch for that definition/script code.