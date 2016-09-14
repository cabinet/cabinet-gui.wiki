This article describes the components layout implemented in the Cabinet UI and how each of them interacts with the application's state.

The main structure of the app is:

    App
     |- Sidebar
     |     |- TagList
     |           |- Tag
     |           |- Tag
     |
     |- Content
           |- Search
           |     |- SearchInput
           |     |- Tag
           |
           |- EntryList
                 |- Entry
                 |- Entry

## Containers
### App
It's the global container of the application.

### Sidebar
At this first iteration, it shows a list of tags the user can select in order to filter the entry list in the central pane.

Props:
* {array} tagList \[required] (from state)

### Content

## Components

### TagList

### Tag
This component shows the name of a tag. It has two purposes:
* In the sidebar, we'll use this item with `selectable = true`. Clicking over the item will select the tag as the unique tag used to filter entries (through `primaryTagHandler`). It also has to have a secondary clickable area (`secondaryTagHandler`) that let the user add the tag to a list of selected tags.
* In the search component, we'll use this item with `selectable = false`. Clicking over the item, will remove the tag from the selected tag list (through `primaryTagHandler`).

Props:
* {bool} selectable \[required]
* {object} tag \[required]
* {function} primaryTagHandler \[required]
* {function} secondaryTagHandler

### Search

### SearchInput

### EntryList

### Entry