### v0.2.0-beta-2

This Include breaking changes

- Updated Customizable classes api to contain Container, Body, TabLabel and TabContainer
- Exposed an external tab close handle
- Exposed tab count observable
### v0.2.0-beta

This Update include breaking changes and new features

- The requirement to add the workspace component to a base component is now removed
- The workspace component is not exposed
- The method to add the workspace header has been altered
- New API exposed from Workspace service to attach header dynamically
- Exposed a Configuration to attach a custom class to workspace container "workspaceContainerClass"

### v0.1.2

This Update include new features

- Added the ability to change the direction of the workspace(RTL or LTR)
- Added new Workspace header which can be added by a directive(ngsWorkspaceHeader)
- Added new Workspace Close directive(ngsWorkspaceClose)
- Added the ability to hide the side button

### v0.1.1

This Update include new feature and APIs

- Added New APIs to service
  - afterAllClosed
  - afterOpen
  - openWorkspaces
  - closeAll method
  - getWorkspaceById method
- Global Error Handling added

### v0.1.0

This update include several bug and performance enhancement.

- Added a Workspace Container CSS Class
- Now the component reference is exposed from WorkspaceTabRef
- Default Error Enum is Deprecated
- New Error Enum added with Better description