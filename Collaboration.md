## Overview

There are three levels of collaboration envisioned:
- with colleagues, within teams
- with specific external parties
- with the general public

This page will explain the steps needed to set up collaboration at each of these levels, for all the currently-supported and soon-to-be-supported platforms: GitHub, SharePoint/OneDrive and the network file system.

Before reading any more on this page, please read the content on the page about [concepts and terminology](https://github.com/nicolaasburgers/definition-library-releases/wiki/Concepts-and-terminology) relating to your chosen platform(s). The remainder of this page explains how to collaborate at each of the above levels, organised by platform.

## GitHub
Particularly relevant concepts are:
- GitHub OAuth Apo
- GitHub user and GitHub organisation
- Private, internal and public repository

Each of the above collaboration types entails slight variations or additions to the GitHub setup procedure and a particular arrangement of repositories across GitHub accounts.

All three can exist simultaneously within the one library; i.e. the list of location URLs in a GitHub connection in the Settings pop-up window can feature repositories that serve each of these collaboration types.  Each single repository can serve just one of these collaboration types.

For all of the explanations below, it is assumed that each person has created a GitHub account representing them on the platform.
  
### Within teams
Collaboration within a team can be achieved simply with a set of GitHub user accounts, or GitHub user accounts in conjunction with a GitHub Organisation.  Companies can create GitHub Organisations to represent them; this is not strictly necessary but doing this will enable more efficient management of access by users.

#### Using a set of user accounts
The digital leader of the team creates an OAuth App and private repositories and assigns their teammates, one by one, as collaborators to those repositories.  The digital leader then shares the Client ID and repository URLs to their teammates, who enter them into their settings and run through the (once-off) authentication process using their installed DefinitionLibrary plug-in.  Once all of this is complete, the team is ready to collaborate.

#### Using a GitHub Organisation
The digital leader of the team creates a GitHub organisation to represent the company.  They add each person's GitHub user account as members of that organisation, and optionally, group them into teams within that organisation on the GitHub platform.  They also create private or internal repositories within that organisation.

For all private repositories: they will need to specifically add the individuals one by one or teams as collaborators.

The digital leader creates an OAuth App inside the organisation and shares the Client ID of this with their teammates, as well as the URLs of the repositories, and the teammates enter them into their respective settings and run through the (once-off) authentication process using their installed DefinitionLibrary plug-in.  Once all of this is complete, the team is ready to collaborate.

### With specific external parties
Once the team has set up their DefinitionLibrary plug-ins and GitHub accounts as outlined above, they can set up collaboration with external parties.  The following procedure ensures the external party only sees the definitions that the team would like to share with the particular external party while keeping their library of definitions secure within the team.

The digital leader of the team creates a private repository that will be specifically used to collaborate with a particular external party.

Note: it is crucial that any such repository is *not* owned by a GitHub Organisation; it should be a private repository owned by a GitHub user.  This user can be that of the digital leader, or a new GitHub user account can be created to act as the owner for this repository.

The digital leader adds the external party's GitHub accounts as collaborators for this repository.  They also add the team members who need to be able to publish or access definitions intended to be shared with the external party to this repository as collaborators.

The URL of this repository is given to the external party and those team members given access.  The external party needs to set up their library in the same way, including communication with GitHub through their own OAuth App.

At this point, those team members who have been added to this repository can publish definitions to this repository and any published definitions and new versions are instantly viewable in the external parties' Load/Import pop-up windows.

### With the general public
The digital leader creates a public repository, either owned by a user account or a GitHub Organisation.  They add all teammates who need to be able to publish new definitions and new versions.  Being a public repository, all teammates can at least access and download definitions from that repository, even if they aren't assigned as collaborators.

As each new definition or new version of a definition is published to this public repository, it becomes instantly viewable in the Load/Import pop-up window of whoever in the world has the URL of that public repository added to their connections list in their settings.

## SharePoint (coming soon)
Particularly relevant concepts are:
- SharePoint sites
- SharePoint document libraries

For SharePoint, DefinitionLibrary only recognises document libraries directly inside a site - i.e. you are not able to add any other kind of SharePoint resource or location other than `<your company's SharePoint base URL>/sites/<site name>/<document library name>`.

### Within teams
Access permissions to particular document libraries in particular sites is carried out by your IT administrator using Microsoft accounts that are members of the company. The URLs to use by colleagues within the team can just be constructed using the above pattern or copied from the browser, or done through the share link on the site in the browser.

Note that currently, the list of possible maintainers in the Import window will, for SharePoint document libraries, only include users that have been specifically added to the site or document library, not through group membership.

### With specific external parties
External users can be added to specific sites and document libraries by your IT administrator.

### With the general public
SharePoint isn't generally recommended as a means of hosting publicly-accessible resources but these can be shared using "anyone with link"-sharing.

## OneDrive (coming soon)
Particularly relevant concepts are:
- OneDrive shared folders
- OneDrive personal vs business
- OneDrive folder sync

For OneDrive, DefinitionLibrary recognises any shared folder, at any point in the folder hierarchy.  All access to shared folders, for both internal and external use, is done through links that are generated within the OneDrive platform, on the page for relevant folder loaded in the browser.

It is recommended that you use folders that are **not** generally sychronised to local copies using the OneDrive folder sync.  Owners of folders being used for DefinitionLibrary and shared to colleagues should apply sync restrictions to avoid them maintaining local copies of the file hierarchy.  Having local synchronised copies creates the possibility that a file or folder is accidentally altered/moved/deleted/added-to in a way that breaks the assumptions that the plug-in makes about the storage locations it uses and therefore could result in some loss of data & access to data through DefinitionLibrary.

### Within teams
Access permissions to particular shared folders are carried out by the owners of those folders and before sharing a OneDrive for business URL to colleagues, for best results with DefinitionLibrary, the owner should ensure the relevant individual users or user groups have been added explicitly to that folder's access list in the share link pop-up.

OneDrive personal is not recommended within a business.

### With specific external parties
External users can be added to specific shared folders in the access list of a link.

### With the general public
Shared folders can be made available for the general public only through "anyone with the link" sharing.

## Network file system
Network shared folders can be used as a location for file storage as part of the library.  They can either be a mapped drive or paths starting with `\\`. Currently DefinitionLibrary has only been tested with for permission configurations which don't result in a pop-up login screen for any users accessing the network location.

Access is only ever intended for colleagues within an organisation and is configured through the IT administrator.  Implementing any solution which opens access to external parties or the general public is not recommended.