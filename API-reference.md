```
import {NgsWorkspaceModule} from 'ngs-workspace';
```

## Services
<hr>

## NgsWorkspace

Service to open NgsWorkspace Tab.
<br/><br/>
### Properties

| Name | Description |
|---|---|
| slide: BehaviorSubject<'in' \| 'out'> | Slide in and out the workspace |
| afterAllClosed: Observable<void> | Stream that emits when all open tabs have finished closing.|
| tabCount: Observable<number> | An Observable that will emit on Tab count changes |
| onTabClosed: Subject<WorkspaceTabRef<any>> | An observable which will emit if a tab is closed |
| afterOpened: Subject<WorkspaceTabRef<any>> | Stream that emits when a tab has been opened. |
| openWorkspaces: WorkspaceTabRef<any>[] | Keeps track of currently-open workspace tabs |
| emitErrors: Subject<WorkspaceErrorModel> | Stream that emits all tab errors |

<br/><br/>
### Methods
| closeAll |
|---|
| Close all of the currently-open tabs |
<br/>

| getWorkspaceById ||
|---|---|
| Finds an open tab by its id ||
| **Parameters** ||
| id<br>*number* | ID to use when looking up the tab|
| <b>Returns</b> ||
| WorkspaceTabRef\<T\> \| undefined ||

<br/>

| open ||
|---|---|
| Opens a workspace tab containing the given component ||
| **Parameters** ||
| component<br>*ComponentType\<T\>* | Type of the component to load into the tab |
| config?<br>*IWorkspaceTabConfig\<D\>* | Extra Configuration Options |
| <b>Returns</b> ||
| WorkspaceTabRef\<T, R\> ||

<br/>

| attachHeader ||
|---|---|
| Attach the given component or Template as the workspace header ||
| **Parameters** ||
| headerRef<br>*TemplateRef\<any\> \| ComponentType\<any\>* | Type of the component or Template to load as the header |
<br/>

## Directives
<hr>

## WorkspaceClose

Button that will close the current workspace tab

Selector: ```[ngsWorkspaceClose]```

<br/>

## WorkspaceHeader

A structural directive which will take it's content and add it to the workspace header.

Selector: ```[ngsWorkspaceHeader]```
<br><br>

## Classes
<hr>

## WorkspaceTabRef

Reference to a tab opened via NgsWorkspace Service.
<br><br>

### Properties

| Name | Description |
|---|---|
| referenceId: number ||
| componentRef: ComponentRef\<T\> | reference to component opened in tab |
<br><br>

### Methods
| close ||
|---|---|
| Close current workspace tab ||
| **Parameters** ||
| data<br>*R* | Data to passes down to parent component |
<br>

| minimize |
|---|
| Minimize the workspace |
<br>

| onTabVisit |
|---|
| Gets an observable that is notified when the tab is been visited |
| <b>Returns</b> |
| Observable\<T\> |
<br>

| onTabLeave |
|---|
| Gets an observable that is notified when the tab is been left |
| <b>Returns</b> |
| Observable\<void\> |
<br>

| onClose |
|---|
| Gets an observable that is notified when the tab is been closed |
| <b>Returns</b> |
| Observable\<R \| undefined\> |
<br>

| onOpen |
|---|
| Gets an observable that is notified when the tab is been opened |
| <b>Returns</b> |
| Observable\<void\> |
<br><br>

## Interfaces
<hr>

## IWorkspaceTabConfig

Configuration for opening a workspace tab with the NgsWorkspace service
<br><br>

### Properties

| Name | Description |
|---|---|
| title?: string | Title of the Workspace tab |
| data?: D \| null | Data being injected into the child component.|
| disableClose?: boolean | Whether the user can click on the tab close button to close the modal |

<br><br>

## WorkspaceErrorModel

Error Model Type the Workspace emits errors
<br><br>

### Properties

| Name | Description |
|---|---|
| ref: WorkspaceTabRef\<any\> | Reference the Workspace tab |
| errorV2: WorkspaceErrorTypesV2 | Error Type enum.|
| message?: string | The Error message for the error, if any. |
| content?: string | The Error content, if any. |

<br><br>

## Type aliases
<hr>

### WorkspaceErrorTypesV2
The enum type of error that is thrown.
```
enum WorkspaceErrorTypesV2 {
  SIMILAR_TAB_ERROR,
  MAX_TAB_COUNT_EXCEEDED_ERROR,
  CONSOLE_ERROR
}
```
<br><br>

## Constants
<hr>

### WORKSPACE_DATA
Injection token that can be used to access the data that was passed in to a tab.

```
const WORKSPACE_DATA: InjectionToken<string>
```