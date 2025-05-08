## Overview
The DefinitionLibrary Settings window has two tabs: Connections and Other Settings. 

The Connections tab is where you'll find everything related to the plug-in's connection to, and authentication (on your behalf) with, platforms like GitHub, SharePoint and OneDrive.

The Other settings tab is where you'll find all the other settings such as default directories the plug-in should use, as well as the button to copy the shareable settings code to the clipboard and a place to insert a shareable settings code you've received from colleagues and incorporate its contained information into your own settings.

## Connections Tab
Configuring the use of a platform is arranged in two levels: authenticating with the platform (for all except the local file system) and storing particular locations inside that platform to store content for your library. The word 'library' in the DefinitionLibrary context, refers to the set of storage locations across one or more platforms.

> SharePoint and OneDrive are treated as one platform by DefinitionLibrary because Microsoft has enabled both to be accessed in the same way by desktop applications like DefinitionLibrary

### Configuring Connections and Storage Locations
The summary of the process is as follows:
1. Click on the "Add new" button to add a new connection
2. In the resulting pop-up window, select the platform and note any new fields that might appear
3. Fill in the values for any required fields (more information below on these fields)
4. Press authenticate (except for File System, which doesn't have an 'authenticate' button) and if a tab is launched in your browser, proceed through that to select your account (or sign up if required) until it indicates you can close that browser tab
5. Switch back to Grasshopper window and press OK on the DefinitionLibrary authentication pop-up
6. Press Add to close the pop-up and add this new platform connection to the list of Connections
7. Press Discover or Add to add a new storage location inside that platform:
  - the Add button displays a pop-up in which you can add a URL of a location such as a GitHub repository, a SharePoint document library inside a site, a OneDrive shared folder or a local or network path; press Check/Test and if DefinitionLibrary's basic test of that URL is successful, the Add button will be enabled and you can press it to have that URL added to the list for that platform
  - the Discover button searches the platform for all storage locations which already feature at least one definition or script code published by DefinitionLibrary, that you have access to (according to the rights management inherent in the platform itself); select one or more to enable the Add button which, when pressed, will add those locations to your list for that platform (without needing a check/test process)

You can create multiple connections to the same platform; this might be useful if you want to authenticate with different GitHub or Microsoft accounts, enabling you to span multiple companies' online resources.

### SharePoint/OneDrive settings
DefinitionLibrary uses a "registered app", created in Azure, to access the Microsoft platforms. Registered Apps are like "doorways" into this platform, which spans both SharePoint, OneDrive for business and OneDrive personal. These "doorways" applies specific rules and limits the information that can be accessed through them. There is a generic one created for DefinitionLibrary but companies that wish to create their own can do so.

#### Default Registered App
If the default box is ticked, then the generic Registered App will be used. If you're part of a company, then this might need to be approved by the IT administrator at your company.

Using the default Registered App does not need you to enter in any information such as a Client ID - the plug-in already knows the Client ID for this registered app.

#### Custom Registered App
Companies and individuals can log into their own Azure Portal and created their own Registered App. Depending on the access type of this, you will need to only enter a Client ID, or both a Client ID or Tenant ID.

This section will be updated further soon.

### GitHub settings
#### Client ID
The Client ID is a field obtained through the GitHub set-up process - refer to the [Set-Up Guide](https://github.com/nicolaasburgers/definition-library-releases/wiki/Set%E2%80%90up-Guide) page in this Wiki for information about this once-off procedure.  It is essentially the identifier for the authentication pathway into the GitHub platform which is individual to you, your team or your organisation.

In addition to this, the plug-in obtains a secret token from GitHub and saves it in an encrypted file in the `%appdata%\DefinitionLibrary` folder on your computer.  The content of this file is essentially the password the plug-in uses to accompany the Client ID when it communicates with GitHub.  This file can only be accessed by the plug-in when Windows is logged in as you; if someone else uses your computer, DefinitionLibrary will not be able to access that file and that other person will need to authenticate again, at which point the plug-in will save that token in that person's own `%appdata%\DefinitionLibrary` directory.

The Settings pop-up window does not mention this file or offer any direct actions that affect this file.  However, if you delete it manually, the Settings window will display a "not authenticated" label and you will need to go through the authentication process again after you next restart Rhino and Grasshopper before the other actions in the plug-in become available again.

#### Locations list
Before you can publish, download, import, compare or update any definitions, there needs to be at least one URL of a GitHub repository saved in the connections list.  This is simply the URL of the repository that you can copy from the address field of a browser, as-is, without any prefixes or suffices such as `git`.  To add a connection, paste or type the URL into the New Connection input box and press Add.

Both public and private repositories can be added in this way.  When it comes time to publish, DefinitionLibrary will have tested, for each repository in this list, whether you have permission to publish to it and the selection list of repositories will only include those to which you have permission to publish.

Adding repositories also affects the possible choice of names for any new definition you add to the library, since the name you type will be compared against all the definition names across *all* repositories in this list. 

## Other settings
### Telemetry-related settings
Telemetry is optional and there is no consequence to leaving telemetry-related fields blank.  Currently only Azure Application Insights is supported but more might be added in the future; if that occurs, this part of the Settings pop-up window is likely to change.

Currently the Telemetry ID/string currently only accepts Azure Application Insights connection strings, which you can obtain from the Azure Portal.  It sends logs to your Application Insights resource when any published definition is:
- opened
- solved/calculated
- closed
Note: the plug-in only sends the above information about the top-level definition (`.gh` file), not any clusters or nested clusters.  This should be considered as trial information only at this stage.

### Collaboration-related settings
For teams collaborating with the same shared content, each team member needs to have the same storage locations configured, although each teammate will need to authenticate themselves as a one-off action for each platform. 

#### Shareable settings code
The use of the shareable settings code can help spread these settings among colleagues by reducing the amount of copy-and-paste of setting information to just one piece of text string to be pasted into one box, plus the press of the Incorporate button. This one piece of text is not a secret or a generated randomised code - it is simply the compressed form of all the storage locations, grouped by platform, joined into one string of text.

The intention of this code is for the digital team leader of a team, after they go through the setup procedure for all platforms, to be able to send one single string of text in an email or chat message to their teammates. Once they receive it, they can copy and paste into the shareable settings code box, press Incorporate and proceed to press Authenticate for each platform that has been inserted into their Connections list by the Incorporate button.