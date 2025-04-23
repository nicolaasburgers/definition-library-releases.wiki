## Overview
This page is for users with advanced knowledge of git and a high level of general IT knowledge. The operations described here allows for more powerful access to the content stored in the library so they should be treated with caution. 

## Modification of GitHub Repositories
This section describes actions you can undertake outside of Grasshopper and therefore not using DefinitionLibrary but which will nevertheless be recognised and work seamlessly with DefinitionLibrary.

>**Important note: currently only operations for GitHub repositories have been tested. It is not recommended to try the equivalent of anything described in this page for Grasshopper for SharePoint, OneDrive or file system storage locations.**

There are situations where contributing content to the library, particularly source code for script components, is most efficiently done outside of Grasshopper itself. One example is source code configured to be tested as part of automated test suites.

There are several operations for contributing and modifying content stored in GitHub repositories. In summary you can:
- add or create new versions of Grasshopper files (`.gh`)
- add or create new versions of source code files (`.cs` and `.py`)
- alter current maintainer of any published content
- remove published content

### Assumptions of GitHub repositories made by DefinitionLibrary
In order to ensure DefinitionLibrary continues to run smoothly for you and your colleagues, as you make changes, it is important to be aware of what the plug-in assumes to be the case in any GitHub repo it communicates with.

#### Dedicated branches
Each published Grasshopper or source code content has a slug, which is a git-friendly version of the published name (refer to [Concepts and Terminology](https://github.com/nicolaasburgers/definition-library-releases/wiki/Concepts-and-terminology) for more information on slugs). The slug, and the name, should be unique across the whole library.

DefinitionLibrary assumes, for each individual published content, that there exists a branch with the identical name as its slug. This branch should exist for the life of that definition/script code and removed when the definition/script code is removed from the library. 

#### Commits of changes content and meta data files
The plug-in itself always commits changes on the branch and uses pull requests to apply the changes for any new version, which could consist of:
- content files (`.gh`, `.cs` or `.py`)
- metadata files (`.metadata.txt`)
- description markdown (`.md`)
to the `main` branch in one atomic operation.

Strictly speaking, once the branch is created, it will recognise changes to content files committed directly on the `main` branch but it is recommended that the branch be used to commit manual changes, and that it is merged using a pull request to the `main` branch.

#### Association between content changes and version numbers
DefinitionLibrary doesn't use commits to associate content and meta data files with each other. It finds the nth commit (on `main`) featuring changes to the content and separately finds the most recent commit (again on `main`) where the meta data file records a version number of n.

#### Description markdown files
Unlike content and metadata files, the description markdown files are intended to be independent of versions and the plug-in doesn't ever arrive at any kind of version history for them.  For any published content, only the most recent version is every read and displayed at all times.

Therefore, strictly speaking you can update these on the `main` branch too but it is nevertheless recommended to commit these changes to the branch for that definition/script code.

#### Folder structure
DefinitionLibrary only recognises files stored in the following folders:
- `cs` - all C# script source code files (`*.cs`)
- `documentation` - all description markdown files (`*.description.md`)
- `gh` - all definitions, regardless of whether they were published as files, clusters, Hops definitions or snippets (`*.gh`)
- `metadata` - all metadata files (`*.metadata.txt`), except on SharePoint and OneDrive for business
- `py2` - all GhPython/IronPython files (`*.py`)
- `py3` - all Python 3 files (`*.py`)

If DefinitionLibrary doesn't find these folders when it publishes to a location for the first time, it will create them.

## File formats
DefinitionLibrary has its own format for meta data files and it assumes specific formats for both C# and Python script code.

> This page just describes operations related to GitHub but a general piece of information about meta data files: SharePoint and OneDrive for business storage locations use the same format but they don't store them as separate files. Instead, they attach the meta data as string as column data attached to the file itself.

### Meta data format
Meta data files are named as their slug followed by `.metadata.txt` and has a bespoke format for DefinitionLibrary, with newlines and commas as delimiters with single letter field names with colons.

The first section has no header names and is parsed with specific rules for the position of essential values. This section must be at the top of the file.

```
< Human-readable published name >,< version >
< Clusterable >,< Hopable >
< Maintainer login name>
```

Below this section, headers are single letters plus a colon on its own line, with the one or more values listed on separate lines below that. All of these are optional.
The order is not strictly enforced by code but it is recommended to follow the order as described here.

```
C:
< nickname >
N:
< nested slug >
L:
< lineage slug >
O:
< original host >
P:
< plug-in name >,< plug-in version >
T:
< tag >
```

**Nickname:** single value, applied to the cluster, Hops component and script component during import

**Nested:** one or more values for definitions only, listing the slugs of any other published definitions or script code contained in the definition

**Lineage:** one or more values describing the sequence of forks preceding the current published definition or script code; for example, if a file was forked from `my_second_variant`, which was in turn forked from `my_original_variant`, then those slugs will be listed here

**Original host:** single value, the slug of the definition containing this one, only was already published when this was added to the library


<blockquote>
For general knowledge: there are some other fields which are recognised when used on other platforms but not used when reading from GitHub:

```
S:
< SHA1 value >
A:
< Author >
```

**SHA1 value:** single value that not used with GitHub because it calculates and automatically associates this value with the content file itself; it is used in determining whether the local copy has been modified compared with the published copy and if this isn't present, the plug-in will download the content in order to calculate it locally as part of the comparison

**Author:** single value that GitHub records itself against the content file, which is the login of the author of the corresponding content file version; it could be different from the maintainer when the current maintainer assigns a new maintainer
</blockquote>

### C# script code format
Both the Rhino 7 and 8 C# source code is converted into this same format to make them maximally interchangeable between Rhino versions, enabling code published from Rhino 8 to be imported into Rhino 7, and vice versa.

The `@GH_Input` and `@GH_Output` comment lines (more information below) correspond to the inputs arguments to the `RunScript` method and the outputs displayed in the component on the canvas and are only present if there is at least one non-default aspect, or an aspect that is not already decipherable from the signature itself, such as the persistent data stored against the input or whether the input or output is flattened, grafted, etc. 

These are added to the published copy stored in the library but removed when injecting into a script component on the canvas. 

Note that the `RunScript` method might be private in the code viewer in Grasshopper, but it is converted to public when published to facilitate being called by other callers as part of another codebase.  Also, the slug is incorporated into the name of the class for similar reasons, to avoid multiple scripts from clashing when integrated into another codebase.  These aspects are removed as needed when code is being injected into script components on the canvas

```
<@GHInput: comment lines>
<@GHOutput: comment lines>

<non-standard usings>

public class Script_Instance_< slug > : GH_ScriptInstance
{
    public void RunScript(
        < input arguments >)
    {
        < main method code >
    }

    < other methods >
}
```
**slug:** the slug is inserted into the class name during publishing and removed during importing

**@GHInput and @GHOutput:** these are added during publishing and removed during importing. There is a maximum one comment line for each input and output starting as `// @GHInput:` or `// @GHOutput`, respectively, with this format:

`// @GHInput: < input name > [Reverse=< value >; Flatten=< value >; Simplify=< value >; Graft=< value>; Default=< value >]`

If this line is included at all, the input name must exist but the rest are option and only appears if the boolean values are true and if the default (persistent) data exists and is of a primitive data type (integer, number, boolean or string).  
An example of this for a C# input is:

`// @GHInput: x [Reverse=true; Default=Branch{0;0}:[1,2]|Branch{0;1}:[3]]`

Unlike for Python, the access value (item, list or tree) is not part of these comments because the plug-in can glean them from the RunScript method signature.

### Python formats
Unlike for C#, for the variants of Python, GhPython (Rhino 7) and IronPython (Rhino 8), the plug-in applies fewer transformations of the code itself, but it nevertheless does add `@GHInput` and `@GHOutput` comment lines when necessary, which is added to the published copy stored in the library but removed when injecting into a script component on the canvas.

For a Python 3 script, if it is in SDK mode, however, those comment lines might be shorter because the SDK mode for Python 3 has more information encoded into its `RunScript` method signature.

**@GHInput and @GHOutput:** these can be absent or as one comment line for each input and output starting as `# @GHInput:` or `# @GHOutput`, respectively, with this format:

`# @GHInput: < input name > (< type >) [Reverse=< value >; Flatten=< value >; Simplify=< value >; Graft=< value>; Default=< value >]`

An example of this for a Python input is:

`# @GHInput: x (float) [Reverse=true; Default=Branch{0;0}:[1.1,2.2]|Branch{0;1}:[3.3]]`

Both GhPython/IronPython and Python 3 scripts are saved as `.py` files but stored in different directories in the cloud storage locations, inside the `py2` and `py3` folder, respectively.