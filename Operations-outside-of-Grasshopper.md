## Overview
This page is for users with advanced knowledge of git and a high level of general IT knowledge. The workflow described here allows for more powerful access to the content stored in the library so operations described here should be treated with caution.

There are situations where contributing content to the library, particularly source code for script components, is most efficiently done outside of Grasshopper itself. One example is source code configured to be tested as part of automated test suites.

>**Important note: currently only operations for GitHub repositories have been tested. It is not recommended to try any operations outside of Grasshopper for SharePoint, OneDrive or file system storage locations.**

There are several operations for contributing and modifying content stored in GitHub repositories. In summary you can:
- add or update (i.e. create new version of) Grasshopper files (`.gh`)
- add or update source code files (`.cs` and `.py`)
- alter current maintainer of any published content
- remove published content

## Assumptions of GitHub repositories made by DefinitionLibrary
In order to ensure DefinitionLibrary runs smoothly for you and your colleagues, it is important to be aware that it assumes:

### All changes are made on the dedicated branch
Each published Grasshopper or source code content has a slug, which is a git-friendly version of the published name (refer to the glossary for more information on slugs). The name and, crucially, the slug, should be unique across the whole library.

DefinitionLibrary assumes all changes to either the content files (`.gh`, `.cs` or `.py`), meta data files (`.metadata.txt`) and description markdown files (`.md`) are committed on a branch specific to that content.

### Commits of changes content and meta data files
There is no requirement for the changes to the content files (`.gh`, `.cs` or `.py`) and meta data files (`__metadata.txt`) to be as part of the same commit, only that they are on the same branch.

### Association between content changes and version numbers
The plug-in associates the nth change on the `main` branch of a content (`.gh`, `.cs` or `.py`) with the version numbers in the meta data files (`__metadata.txt`).