## Overview

The DefinitionLibrary plug-in has the capability, in its alpha and beta stages, to transmit basic user and usage information to the developer of the plugin to enable communication with users and support further development.

## Data transmitted
This is a list of the data transmitted back in the current version, for all definitions, including nested clusters:
- Repository URL
- hash of the definition name

This is a list of the events when this information is transmitted:
- When a definition is opened, including from locally-saved files
- When a definition is closed, including locally-saved files

Note: encrypting definition names by hashing them ensures definitions can be identified uniquely without revealing the original name given to them by the author/maintainer.
