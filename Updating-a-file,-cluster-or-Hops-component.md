## Overview
The Update pop-up window enables you to:
- see which clusters or Hops components have newer versions available in the library
- see which clusters or Hops components have been modified since they were downloaded or imported from the library
- update any particular cluster or Hops component to a newer version
- roll back any particular cluster or Hops component to an older version
- revert any particular modified cluster or Hops component back to the published state for that particular version

Some key differences with the Publish window:
- clusters and Hops components are not grouped at all; each one is displayed individually to allow you to update/revert/roll back one at a time, rather than as a group
- there is no enforcement of `.gh` and `.ghcluster` files needing to be saved before the window is loaded
- updates/reversions/rolls-back don't cause any `.gh` or `.ghcluster` files to be saved; so after such an action is made, it is recommended that you consider saving the relevant files

### Navigating the user interface
After the window loads, it has two filtering options: "Updates available" and "Based on latest version", above a main list where each individual cluster or Hops component will be displayed in its own box.  Only published definitions will be displayed, and if a cluster or Hops component is already at the latest version (even if it has since been modified) then it will be displayed when the "based on latest version" is checked.  If a cluster or Hops component has any versions in the library, then it will appear when "updates available" is checked, regardless of whether any modification from a published version has taken place.

If you change the version of a cluster which contains other nested clusters, then this list of clusters could change significantly because that newly-selected version could contain an entirely different set of nested clusters. As a result, the loading process whereby the entire hierarchy of clusters and Hops components is scanned is done anew and the window is updated as part of the update/revert/roll back action.