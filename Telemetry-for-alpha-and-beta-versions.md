## Overview

The DefinitionLibrary plug-in has the capability, in its alpha and beta stages, to transmit basic user and usage information to the developer of the plugin to enable communication with users and support further development.

## Data transmitted
This is a list of the data transmitted back in the current version, for all definitions, including nested clusters:
- Repository URL
- hash of the definition name

Note: sending hashes of definition names converts them to unique IDs where the original name is lost.  This ensures definitions can be counted uniquely without involving or revealing the original name given to them by the author/maintainer.

This is a list of the events when this information is transmitted:
- When a published file is opened, including nested clusters
- When a file or cluster is published
- When a published cluster is updated on the canvas
- When a published file is closed, including nested clusters

