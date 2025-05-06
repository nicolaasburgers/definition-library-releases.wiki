## Overview
DefinitionLibrary is a plug-in for Grasshopper, part of Rhino.  These steps assume you, and anyone you're working with, already has Rhino version 7 or later installed.  

The set-up involves:
- installing the plug-in for everyone you would like to be able to access your content, through the Rhino Package Manager (with "include pre-releases" box ticked)
- a once-only action by the digital leader or IT administrator to configure access to the platform(s) you are choosing to store your content
- a once-only creation of storage location(s) on the chosen platform(s)
- distributing access and storage location details to all colleagues for them to add to their settings - the shareable code (refer to the Concepts and Terminology page for more information) is the easiest way to do this 

Currently-supported platforms are:
- GitHub, either using private accounts or through a GitHub Organization
- SharePoint and OneDrive, which are two aspects to the same underlying platform
- File system, both local file paths and shared folders on the network

## GitHub set-up
These steps which will only need to be carried out once and are only necessary if you or your company wishes to configure their own OAuth App in GitHub, which is analogous to the Registered App in Azure for SharePoint and OneDrive access. These are like doorways into the platforms for a particular app (in this case, the DefinitionLibrary plug-in running on a desktop).

DefinitionLibrary offers a generic OAuth app for GitHub access, marked as "default" in the Add Connection pop-up window (invoked from the Settings window), but this is not suitable for Organizations, which need to create a custom OAuth app. Individuals might also wish to create their own OAuth app.

### Custom GitHub OAuth App
Here's a video that demonstrates these steps in detail:
[Setup](https://github.com/nicolaasburgers/definition-library-releases/assets/3597587/603030b0-8b96-407d-8bbe-cc42b7fad487)

Notes: 
- these steps are the same as displayed in the video, except it doesn't include GitHub account creation and it orders the creation of the OAuth App first
- you only need one Client ID for a whole set of repositories
- if you've set up an organization in GitHub, then after logging in, switch to the organization site within GitHub before commencing the procedure below
- team members can be added in an ad-hoc manner; e.g.: if a team member creates an account after you have performed the procedure below, then they can be added after the fact by navigating to the repository, clicking on "Settings" and then "Collaborators"

This are the actions that individual users of the plug-in (i.e. not part of a company) and the person administering the GitHub platform on behalf of a company would need to take to set up a custom GitHub OAuth App. After setting up a GitHub account and being logged in:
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

### Set up a repository
DefinitionLibrary uses repositories as storage locations in GitHub. To set up a repository:
1.  Click on the GitHub icon in the top left to return to your homepage
2.  Create a repository:
    - Either on your dashboard (if you see a "create repository" mini-form there) or through clicking the "Create repository" button on the left, enter a new repository name
    - Select the type of repository you'd like: private, internal (available to everyone in the GitHub Organization) or public
    - After pressing the "Create repository" button, wait until the page for the repository is loaded
3.  Make a note of the URL of that repository by selecting the address in the browser tab at the top and copying it and pasting it to a note somewhere or directing into the DefinitionLibrary Settings pop-up window
4.  If you are working in a team: press the "Invite Collaborators" button and wait for the relevant page to load
5.  Press the "Add people" button and search for your team mates' GitHub accounts by their name, username or email address; add them one by one until all team mates are listed as collaborators

Once the above steps have been carried out, the URL can be shared with others for them to add to the list of storage locations in the Connections tab of their Settings window.

## SharePoint and OneDrive set-up
This section will be written soon.

## Distributing access and storage details to colleagues
You can make it convenient for your team members to get set up and ready to collaborate with a shared library by pressing the "Copy shareable code to clipboard" button.  This will copy a single encrypted string to the clipboard containing:
-  Connection details such as Client ID
-  Storage location URLs

You can send this to your team members in a chat message or email and upon receiving the shareable code, they can go to their settings and paste it into the Shareable Code input box and press "Incorporate". They can then switch to the "Connections" tab and authenticate with each platform by clicking the "Authenticate" button.