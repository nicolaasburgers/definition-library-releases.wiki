## Overview
DefinitionLibrary needs to maintain a list of GitHub-related information in order for it to communicate with GitHub without needing manual confirmation each time Grasshopper is loaded.  It also aims to add some convenience to you as a user and as a digital leader of a team in getting your teammates on board with the library.  Lastly, it offers the option of tracking your team's actions with definitions published to the library.

If you click on Library in the top-level menu, then Settings, you will see a pop-up window with the following fields/information:
- GitHub Client ID
- New Connection and Saved Connections
- Telemetry ID/string
- Default directory for downloads
- Default directory for logs
- New shareable settings code
- Current shareable settings code

## GitHub-related settings
### Client ID
The Client ID is a field obtained through the GitHub set-up process - refer to the [Set-Up Guide](https://github.com/nicolaasburgers/definition-library-releases/wiki/Set%E2%80%90up-Guide) page in this Wiki for information about this once-off procedure.  It is essentially the identifier for the authentication pathway into the GitHub platform which is individual to you, your team or your organisation.

In addition to this, the plug-in obtains a secret token from GitHub and saves it in an encrypted file in the `%appdata%\DefinitionLibrary` folder on your computer.  The content of this file is essentially the password the plug-in uses to accompany the Client ID when it communicates with GitHub.  This file can only be accessed by the plug-in when Windows is logged in as you; if someone else uses your computer, DefinitionLibrary will not be able to access that file and that other person will need to authenticate again, at which point the plug-in will save that token in that person's own `%appdata%\DefinitionLibrary` directory.

The Settings pop-up window does not mention this file or offer any direct actions that affect this file.  However, if you delete it manually, the Settings window will display a "not authenticated" label and you will need to go through the authentication process again after you next restart Rhino and Grasshopper before the other actions in the plug-in become available again.

### Connections list
Before you can publish, download, import, compare or update any definitions, there needs to be at least one URL of a GitHub repository saved in the connections list.  This is simply the URL of the repository that you can copy from the address field of a browser, as-is, without any prefixes or suffices such as `git`.  To add a connection, paste or type the URL into the New Connection input box and press Add.

Both public and private repositories can be added in this way.  When it comes time to publish, DefinitionLibrary will have tested, for each repository in this list, whether you have permission to publish to it and the selection list of repositories will only include those to which you have permission to publish.

Adding repositories also affects the possible choice of names for any new definition you add to the library, since the name you type will be compared against all the definition names across *all* repositories in this list. 

## Telemetry-related settings
Telemetry is optional and there is no consequence to leaving telemetry-related fields blank.  Currently only Azure Application Insights is supported but more might be added in the future; if that occurs, this part of the Settings pop-up window is likely to change.

Currently the Telemetry ID/string currently only accepts Azure Application Insights connection strings, which you can obtain from the Azure Portal.  It sends logs to your Application Insights resource when any published definition is:
- opened
- solved/calculated
- closed
Note: the plug-in only sends the above information about the top-level definition (`.gh` file), not any clusters or nested clusters.  This should be considered as trial information only at this stage.

## Collaboration-related settings

If working in a team where each teammate needs to be able to access the same set of definitions, each team member needs to have the same repository URLs entered into their connection list and a Client ID which has been configured in GitHub to have access to these repositories.  In most cases, the Client ID is shared among members of a team.

### Shareable settings code
In order to make onboarding team members more convenient, the Settings pop-up window offers a shareable settings code, which is one text string containing containing a Client ID, Telemetry ID/string (if used) and a list of repository URLs.  This one string can be conveniently pasted into an email or a chat message within a team.

The intention of this code is for the digital team leader of a team, after they go through the GitHub setup procedure, to be able to send one single text string in an email or chat message to their teammates and for them, once they receive it, to paste into their "new shareable settings code" input box and have their Client ID, Telemetry ID/string (again, if used) and repository URLs set instantly through the single action of pressing "incorporate shareable settings code".