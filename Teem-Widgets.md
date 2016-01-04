Teem Widgets brings Teem content to your community's website, allowing your audience to discover what's going on your community and start engaging with your current issues.

# Workspace Widget

The workspace widget shows three tabs: the pad, the need list and the chat

```html
<div class="teem-project"
     data-id="cHJvdG90eXBlLnAycHZhbHVlLmV1L3MrdmFzamZYdEM1TkE">
</div>
```

Example for creating workspaces dynamically, with a local ID:

```html
<div class="teem-project"
     data-title="Fancy proposal"
     data-local-id="23">
</div>
```

## Options
* `data-id`: The Teem ID of the workspace
* `data-title`: The title of the workspace, if it has not already one
* `data-local-id`: Create a new workspace, based on a local id (link this workspace dynamically to a existing local entry). If it is already created, the workspace will be found by its local id.