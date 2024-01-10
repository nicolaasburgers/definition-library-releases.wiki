# Set-up Guide
## Overview
DefinitionLibrary is a plug-in for Grasshopper, part of Rhino.  These steps assume you, and anyone you're working with, already has Rhino version 7 or later installed.  

The plug-in enables individuals to manage their own libraries of Grasshopper definitions (i.e. files and clusters) as well as teams to collaborate on a shared set of definitions.  It also offers the ability to make definitions available to the public and to set up mini-libraries that you can use with specific external parties.

The set-up involves installing the plug-in, performing some steps in GitHub and authenticating with GitHub from Grasshopper.  These steps which will only need to be carried out once.

There are two types of users of this plug-in:
1. Individuals and digital leaders of a team
2. Team members

## Installation in Grasshopper
At the time of writing this documentation, DefinitionLibrary is currently in alpha and not yet published on the Rhino package server or Food4Rhino.  You can find downloadable binary installer files in the Releases section of this repository's site.  There are three available: Yak, MSI and ZIP.

### Installing using the Yak file
This will be easier once the Yak file for this plug-in is uploaded to the main Rhino package server, but until that point in time, you will need to inform Rhino of another location to find Yak files.  This could be the directory currently storing the Yak file, or it could be any other one on your machine.

After ensuring the Yak file is in the chosen directory, in Rhino, go to File -> Options and enter the search term "source".  You will find a string on the right-hand column that you can edit.  Double click on that value to edit it, and in the pop-up, append a semi-colon (;) followed by your chosen directory path onto the end of that string, and press OK.

After closing the pop-up windows, type `PackageManager` as a Rhino command and you'll see a pop-up which displays a list (in alphabetical order) of plug-ins which will be added-to as it obtains information from the Rhino package server.  In order to find the DefinitionLibrary plug-in, ensure the "include pre-releases" checkbox is ticked.  You might need to wait several seconds for it to appear in the list.  Once it appears, select it and more information should appear on the right-hand panel of the pop-up.  Click "install" to install the plug-in then restart Rhino and load Grasshopper after the restart.

### Installing using the MSI file
It is recommended you run the MSI when Rhino/Grasshopper is not running.

The MSI file is unsigned as of the time of writing this documentation.  Therefore, Windows will present a warning pop-up.  If you click "more info" then you should see an option for running the MSI file.  Click on that to start the installation process.  After this is complete, the plug-in is ready to be used next time you start Rhino and Grasshopper.

### Installing using the ZIP file
It is recommended you run the MSI when Rhino/Grasshopper is not running.

The ZIP file contains the binary files of the plug-in and these need to be extracted and placed in a specific directory.  After downloading the ZIP file:
1. Navigate to your `%appdata%\Grasshopper\Libraries` directory
2. Create a directory inside that Libraries directory called `DefinitionLibrary`
3. Open your ZIP file and extract files to that directory

After this is complete, the plug-in is ready to be used next time you start Rhino and Grasshopper.

## GitHub set-up
### For individuals and digital leaders of a team
Getting up and running with DefinitionLibrary requires these high-level steps:
- Set up your environment within the GitHub website:
  - Create a GitHub account (if you don't have one already)
  - Obtain a ClientID by setting up an *OAuth App*
  - Create a repository
  - Add collaborators to the repository (if you're working in a team)

### For team members
If you are part of a team and not the digital leader, you procedure is a bit simpler.  It involves these steps:
1. Obtain the ClientID and repository URL from your digital leader
2. In Grasshopper, go to Library -> Settings to launch the settings pop-up window
3. Enter the ClientID and press the "Authenticate" button
4. Enter the repository URL into the "New Connection" button and press "Add"

Here's a video that demonstrates these steps:
[Setup](https://github.com/nicolaasburgers/definition-library-releases/assets/3597587/603030b0-8b96-407d-8bbe-cc42b7fad487)

# Grasshopper set-up