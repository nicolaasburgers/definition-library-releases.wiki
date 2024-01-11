## Overview
DefinitionLibrary is a plug-in for Grasshopper, part of Rhino.  These steps assume you, and anyone you're working with, already has Rhino version 7 or later installed.  

The plug-in enables individuals to manage their own libraries of Grasshopper definitions (i.e. files and clusters) as well as teams to collaborate on a shared set of definitions.  It also offers the ability to make definitions available to the public and to set up mini-libraries that you can use with specific external parties.

The set-up involves installing the plug-in, performing some steps in GitHub and authenticating with GitHub from Grasshopper.  These steps which will only need to be carried out once.

There are two types of users of this plug-in:
1.  Individuals and digital leaders of a team
2.  Team members

## Installation in Grasshopper
At the time of writing this documentation, DefinitionLibrary is currently in alpha and not yet published on the Rhino package server or Food4Rhino.  You can find downloadable binary installer files in the Releases section of this repository's site.  There are three available: Yak, MSI and ZIP.

### Installing using the Yak file
This will be easier once the Yak file for this plug-in is uploaded to the main Rhino package server, but until that point in time, you will need to inform Rhino of another location to find Yak files.  This could be the directory you downloaded the Yak file into, or it could be any other one on your machine.  If it's the latter, the Yak file will need to be moved into that directory.

In Rhino, go to File -> Options and enter the search term "source".  You will find a string on the right-hand column that you can edit.  Double click on that value to edit it, and in the pop-up, append a semi-colon (;) followed by your chosen directory path onto the end of that string, and press OK.

After closing the pop-up windows, type `PackageManager` as a Rhino command and you'll see a pop-up which displays a list (in alphabetical order) of plug-ins which will be added-to as it obtains information from the Rhino package server.  In order to find the DefinitionLibrary plug-in, ensure the "include pre-releases" checkbox is ticked.  You might need to wait several seconds for it to appear in the list.  Once it appears, select it and more information should appear on the right-hand panel of the pop-up.  Click "install" to install the plug-in then restart Rhino and load Grasshopper after the restart.

### Installing using the MSI file
It is recommended you run the MSI when Rhino/Grasshopper is not running.

The MSI file is unsigned as of the time of writing this documentation.  Therefore, Windows will present a warning pop-up.  If you click "more info" then you should see an option for running the MSI file.  Click on that to start the installation process.  After this is complete, the plug-in is ready to be used next time you start Rhino and Grasshopper.

### Installing using the ZIP file
It is recommended you run the MSI when Rhino/Grasshopper is not running.

The ZIP file contains the binary files of the plug-in and these need to be extracted and placed in a specific directory.  After downloading the ZIP file:
1.  Navigate to your `%appdata%\Grasshopper\Libraries` directory
2.  Create a directory inside that Libraries directory called `DefinitionLibrary`
3.  Open your ZIP file and extract files to that directory

After this is complete, the plug-in is ready to be used next time you start Rhino and Grasshopper.

## GitHub set-up
### For individuals and digital leaders of a team
Getting up and running with DefinitionLibrary requires these high-level steps:
- Set up your environment within the GitHub website:
  - Create a GitHub account (if you don't have one already)
  - Obtain a ClientID by setting up an *OAuth App*
  - Create a repository
  - Add collaborators to the repository (if you're working in a team)

Here's a video that demonstrates these steps in detail:
[Setup](https://github.com/nicolaasburgers/definition-library-releases/assets/3597587/603030b0-8b96-407d-8bbe-cc42b7fad487)

#### Detailed GitHub set-up procedure
Notes: 
- these steps are the same as displayed in the video, except it doesn't include GitHub account creation and it orders the creation of the OAuth App first
- you only need one Client ID for a whole set of repositories
- if you've set up an organisation in GitHub, then after logging in, switch to the organisation site within GitHub before commencing the procedure below
- team members can be added in an ad-hoc manner; e.g.: if a team member creates an account after you have performed the procedure below, then they can be added after the fact by navigating to the repository, clicking on "Settings" and then "Collaborators"

After creating an account and logging into GitHub:
##### Obtain a Client ID:
1.  Click on your user icon in the top right of the site and scroll down until you see "Settings"
2.  Click on "Settings" and wait until the Settings page is loaded (showing tabs like "Public Profile")
3.  Scroll down to the very bottom of the list of tabs on the left until you see "Developer Settings"
4.  Click on "Developer Settings" and wait until the Developer Settings page is loaded (containing "GitHub Apps", "OAuth Apps" and "Personal access tokens" tabs)
5.  Click on "OAuth Apps" and wait until the tab is loaded, with a "Register a new application" button
6.  Press "Register a new application" until you see the "Register a new application" form appear
7.  Enter values for the required fields on this page:
    - Application Name: this is the name that will be shown to users when they authenticate.  It should reference the name you're using in the team to describe the library
    - Homepage URL: this is a required field for the form but not used as part of people's authentication, and it won't be displayed to users; it might appear as part of the information any IT administrator of your company (if there is one) sees
    - Application Description: this is optional
    - Authorization Callback URL: this also a required field for the form but not actually used in the way that DefinitionLibrary authenticates with GitHub (called the "Device Flow"), so any valid URL can be entered in here to enable the button at the bottom of the page to be pressed
    - Enable Device Flow: it is crucial that this box is ticked, as it is the only way currently that the plug-in knows how to authenticate with GitHub
8.  After these fields are entered, press "Register new application" and wait for a new page (corresponding to the OAuth App) to load
9.  Make a note of the Client ID by copying it and pasting it to a note somewhere or directly into the DefinitionLibrary Settings pop-up window; the rest of the information in this page is not functionally important for setting up GitHub to work with the plug-in
##### Set up your first repository:
10.  Click on the GitHub icon in the top left to return to your homepage
11.  Create a private repository:
    - Either on your dashboard (if you see a "create repository" mini-form there) or through clicking the "Create repository" button on the left, enter a new repository name
    - Ensure the "private" option is ticked
    - After pressing the "Create repository" button under the public/private set of checkboxes, wait until the page for the repository to load
12.  Make a note of the URL of that repository by selecting the address in the browser tab at the top and copying it and pasting it to a note somewhere or directing into the DefinitionLibrary Settings pop-up window
13.  If you are working in a team: press the "Invite Collaborators" button and wait for the relevant page to load
14.  Press the "Add people" button and search for your team mates' GitHub accounts by their name, username or email address; add them one by one until all team mates are listed as collaborators 

### For team members
If you are part of a team and not the digital leader, the procedure to set yourself up in GitHub is a bit simpler.  It involves these steps:
- Create a GitHub account (if you don't have one already)
- Inform your digital leader of your GitHub user name so they can add you as a collaborator on the repository (or repositories).

## Grasshopper set-up
The procedure in Grasshopper is basically the same for all users, except for team members you would obtain the ClientID and repository URL(s) from the digital leader of the team rather than obtaining it yourself in GitHub:
1.  Obtain the ClientID and repository URL(s)
2.  In Grasshopper, go to Library -> Settings to launch the settings pop-up window
3.  Enter the ClientID and press the "Authenticate" button
4.  In the pop-up window that appears, copy the 8 letter/digit code to the clipboard
5.  The plug-in will launch a browser tab, switch to that to:
    - log into GitHub (if you aren't already logged in)
    - enter the 8 letter/digit code when prompted by GitHub
    - authorise the OAuth App (which is the identity which owns the ClientID) to access the repositories on your behalf
    - wait for the GitHub page which confirms that the process is complete 
4.  Switch back to Grasshopper and in the Settings pop-up enter each repository URL into the "New Connection" button and press "Add"

The plug-in is able to be used immediately after entering those settings and going through the authentication process.  You don't need to restart Rhino or Grasshopper.

Note: the repository URLs should start with `https://` and there is no need to add a `git` prefix or suffix to any repository URL.

### For individuals and digital leaders of a team
You can make it even more convenient for your team members to get set up and ready to collaborate with a shared library by pressing the "Copy shareable code to clipboard" button.  This will copy a single encrypted string to the clipboard containing:
-  Client ID
-  Repository URLs
-  Tracking ID (if you have set up an Azure Application Insights tracking resource)

You can send this to your team members in a chat message or email to save them entering those fields by hand.  They will still need to authenticate as per the procedure above after that point to start collaborating.

### For team members
If the digital leader in the team has sent you a shareable code, then you can go to the Settings pop-up window, enter that code into the relevant box and press "Incorporate shareable code".  This will populate the fields and enable you to click on "Authenticate" and subsequently start using the plug-in.