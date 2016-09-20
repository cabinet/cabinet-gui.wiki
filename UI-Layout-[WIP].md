This article describes the components layout implemented in the Cabinet UI and how each of them interacts with the application's state.

The main structure of the app is:

![layout-documentation](https://github.com/leanbalma/cabinet-ui/blob/master/docs/component-layout.png)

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
The main content of the application is displayed in this container.

## Components

### TagList
This component will receive the list of tag from the `Sidebar` container and displays one `Tag` component for each tag.

Props:
* {array} tagList \[required]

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
This component consists in an input element that the user will use to perform a search action. Every time the user types a key, the component should call the `inputChanged` function, which will be used in the `Search` component as a filter along with the `Tag` elements.
In a future release, this input will also let the user to find and set a specific tag.

Props:
* {function} inputChanged \[required]

### EntryList

### Entry