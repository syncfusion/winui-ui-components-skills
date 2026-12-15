# Tab Groups

Organize panes into tabs for efficient multi-document interfaces.

## Understanding Tab Groups

Tab groups organize multiple panes into containers:
- **Document panes** group as tabs in center area
- **Docked panes** on same edge group as tabs  
- Keyboard/mouse switching supported

## Creating Document Tabs

**XAML:**
```xaml
<docking:SfDockingManager>
  <docking:DockPane Header="File1.cs" DockState="Document"><TextBox Text="Content"/></docking:DockPane>
  <docking:DockPane Header="File2.cs" DockState="Document"><TextBox Text="Content"/></docking:DockPane>
</docking:SfDockingManager>
```

**Programmatically:**
```csharp
var doc = new DockPane { Header = "File.cs", DockState = DockState.Document };
dockingManager.Panes.Add(doc);
```

## Managing Tabs

**Get active:** `var active = dockingManager.Panes.FirstOrDefault(p => p.DockState == DockState.Document && p.IsActive);`

**Activate:** `pane.IsActive = true;`

**Close one:** `dockingManager.Panes.Remove(pane);`

**Close all:** `dockingManager.Panes.RemoveRange(dockingManager.Panes.Where(p => p.DockState == DockState.Document).ToList());`

**Custom header:** Use `DockPane.Header` with StackPanel + TextBlock for icons/styling

## Styling & Navigation

**Color-code tabs:** Assign backgrounds by file extension

**Keyboard:** Ctrl+Tab next, Ctrl+Shift+Tab previous

**Context menu:** Close, Close Others via MenuFlyout

## Tab Grouping Rules

**Same edge = tabs:**
```xaml
<docking:DockPane Header="Toolbox" DockDirection="Left" DockState="Docked"/>
<docking:DockPane Header="Explorer" DockDirection="Left" DockState="Docked"/>
```

**Different edge = separate:** Top, Bottom, Left, Right edges don't group

## Document Tab Groups

By default, all `DockState.Document` panes share a single tab group. Use `SfDockingManager.DocumentGroups`, `SplitDocumentPane`, or `MergeDocumentPane` to split the document area into multiple groups.

### Declare Groups in XAML and C# with DocumentGroups

`SfDockingManager.DocumentGroups` holds the initial document layout. It accepts `DocumentTabGroup` (a group of tabs) and `DocumentSplitContainer` (a split of groups). The manager applies the collection when it loads, and reapplies it if you modify the collection while loaded.

| Type | Property | Description |
|------|----------|-------------|
| `DocumentTabGroup` | `Items` | `DockPane` tabs in display order (content property). |
| `DocumentTabGroup` | `SelectedPane` | Tab selected initially. Falls back to the first pane if null or not in `Items`. |
| `DocumentSplitContainer` | `Orientation` | `Horizontal` (default) places children side by side; `Vertical` stacks them. |
| `DocumentSplitContainer` | `SizeRatio` | Space share for the first child, from 0.0 to 1.0 (default 0.5). Out-of-range values are clamped; `NaN` resets to 0.5. |
| `DocumentSplitContainer` | `Items` | Child `DocumentTabGroup` or nested `DocumentSplitContainer` elements (content property). |

**XAML:**
```xaml
<docking:SfDockingManager x:Name="dockingManager">
  <docking:SfDockingManager.DocumentGroups>
    <docking:DocumentSplitContainer Orientation="Horizontal">
      <docking:DocumentTabGroup>
        <docking:DockPane x:Name="toolBox" Header="Toolbox" DockState="Document" />
        <docking:DockPane x:Name="liveVisualTree" Header="LiveVisualTree" DockState="Document" />
        <docking:DockPane x:Name="serverExplorer" Header="Server Explorer" DockState="Document" />
      </docking:DocumentTabGroup>
      <docking:DocumentSplitContainer Orientation="Vertical">
        <docking:DocumentTabGroup>
          <docking:DockPane x:Name="MainWindow" Header="MainWindow" DockState="Document" />
          <docking:DockPane x:Name="solutionExplorer" Header="Solution Explorer" DockState="Document" />
        </docking:DocumentTabGroup>
        <docking:DocumentTabGroup>
          <docking:DockPane x:Name="Diagnostic" Header="Diagnostic Tools" DockState="Document" />
          <docking:DockPane x:Name="teamExplorer" Header="Team Explorer" DockState="Document" />
        </docking:DocumentTabGroup>
      </docking:DocumentSplitContainer>
    </docking:DocumentSplitContainer>
  </docking:SfDockingManager.DocumentGroups>
</docking:SfDockingManager>
```

**C#:**
```csharp
DocumentSplitContainer rightLeftSplitContainer = new DocumentSplitContainer()
{
    Orientation = Orientation.Horizontal
};
DocumentSplitContainer topBottomSplitContainer = new DocumentSplitContainer()
{
    Orientation = Orientation.Vertical
};

DocumentTabGroup documentTabGroup1 = new DocumentTabGroup();
DockPane documentPane1 = new DockPane()
{
    Header = "MainWindow.xaml",
    DockState = DockState.Document,
    Content = new TextBox() { Text = "Main document editor...", AcceptsReturn = true }
};
DockPane documentPane2 = new DockPane()
{
    Header = "MainWindow.xaml.cs",
    DockState = DockState.Document,
    Content = new TextBox() { Text = "Main code-behind editor...", AcceptsReturn = true }
};
documentTabGroup1.Items.Add(documentPane1);
documentTabGroup1.Items.Add(documentPane2);

DocumentTabGroup documentTabGroup2 = new DocumentTabGroup();
DockPane documentPane3 = new DockPane()
{
    Header = "App.xaml",
    DockState = DockState.Document,
    Content = new TextBox() { Text = "Application resources...", AcceptsReturn = true }
};
documentTabGroup2.Items.Add(documentPane3);

DocumentTabGroup documentTabGroup3 = new DocumentTabGroup();
DockPane documentPane4 = new DockPane()
{
    Header = "MainViewModel.cs",
    DockState = DockState.Document,
    Content = new TextBox() { Text = "ViewModel logic...", AcceptsReturn = true }
};
documentTabGroup3.Items.Add(documentPane4);

topBottomSplitContainer.Items.Add(documentTabGroup1);
topBottomSplitContainer.Items.Add(documentTabGroup2);
rightLeftSplitContainer.Items.Add(documentTabGroup3);
rightLeftSplitContainer.Items.Add(topBottomSplitContainer);

dockingManager.DocumentGroups.Add(rightLeftSplitContainer);
```

How `DocumentGroups` is applied:
- Referenced panes not yet added to the manager are added automatically and moved to `DockState.Document`.
- A pane belongs only to the first group that lists it; empty groups are ignored.
- A split with one non-empty child collapses to that child.
- A split with three or more children folds into nested binary splits (the first child receives `1/n` of the space).
- Multiple root elements in `DocumentGroups` fold horizontally.
- Interactive splits and merges change the live layout without writing back to `DocumentGroups`.

### Split and Merge in Code

`SplitDocumentPane(pane, relativeTo, side)` places `pane` into a new group on `side` (`Dock.Left`/`Dock.Right` for a horizontal split, `Dock.Top`/`Dock.Bottom` for a vertical split) of the group containing `relativeTo`.

`MergeDocumentPane(newPane, targetPane)` moves `newPane` as a tab into the group containing `targetPane`.

```csharp
// Split an existing document pane into a new group below AppXAML's group.
dockingManager.SplitDocumentPane(this.MainWindowCS, this.AppXAML, Dock.Bottom);

// Add a new pane, then merge it as a tab into AppXAML's group.
DockPane pane = new DockPane()
{
    Header = "GitChanges",
    DockState = DockState.Docked,
    Content = new TextBox() { Text = "Main document editor...", AcceptsReturn = true }
};
dockingManager.Panes.Add(pane);
dockingManager.MergeDocumentPane(pane, this.AppXAML);
```

`MainWindowCS` and `AppXAML` are `x:Name` values of document panes declared in XAML.

Key behavior:
- If `pane` or `newPane` is not in `DockState.Document`, the manager transitions it to `DockState.Document` automatically.
- Emptied groups collapse automatically.
- Calls made before the manager loads are queued and applied once loaded.
- Both methods raise `DockOperationCompleted` when the layout changes.
- Null arguments throw `ArgumentNullException`, and passing `Dock.Center` to `SplitDocumentPane` throws `ArgumentException` immediately. When loaded (or when queued operations run), an unregistered pane or a `relativeTo`/`targetPane` not in `DockState.Document` throws `ArgumentException`.

### Drag-and-Drop 9-Hint Overlay

Dragging a document tab over another document group displays nine drop hints:

| Hint | Behavior |
|------|----------|
| Center | Merges the pane as a tab of the hovered group (requires `DockAbility.Document` on the target pane). |
| Four inner hints | Creates a new split tab group on that side of the hovered group. |
| Four outer hints | Docks the pane beside the document area. |

See [layout-management.md](layout-management.md#restricting-drop-targets-with-dockability) for how `DockAbility` disables hints.

### Tab Context Menu and Splitters

Right-click a document tab to access group commands:

| Menu Item | Action | Enabled When |
|-----------|--------|--------------|
| New Horizontal Document Group | `SplitDocumentPane(pane, pane, Dock.Bottom)` | Group has more than one tab |
| New Vertical Document Group | `SplitDocumentPane(pane, pane, Dock.Right)` | Group has more than one tab |
| Move to Previous Tab Group | `MergeDocumentPane` into the previous group | A previous group exists |
| Move to Next Tab Group | `MergeDocumentPane` into the next group | A next group exists |

Drag the `DocumentGroupSplitter` between two groups to resize them.

### Persisting Document Groups

`SaveLayout(Stream)` writes the `<document-groups>` XML tree and `LoadLayout(Stream)` restores it. See [advanced-patterns.md](advanced-patterns.md#document-tab-group-xml-persistence).

## Tab Events

**Activation:** `pane.Activated += (s, e) => Debug.WriteLine($"{pane.Header} activated");`

**Close request:** `pane.Closing += (s, e) => Debug.WriteLine($"Closing: {pane.Header}");`

**State changes:** `pane.DockStateChanged += (s, e) => Debug.WriteLine($"New state: {e.NewValue}");`

## Common Patterns

**Open file in new tab (with dedup):**
```csharp
var existing = dockingManager.Panes.FirstOrDefault(p => p.Header == Path.GetFileName(filePath));
if (existing != null) { existing.IsActive = true; return; }
var doc = new DockPane { Header = Path.GetFileName(filePath), DockState = DockState.Document };
dockingManager.Panes.Add(doc);
doc.IsActive = true;
```

**Close inactive tabs:**
```csharp
dockingManager.Panes.RemoveRange(dockingManager.Panes.Where(p => p.DockState == DockState.Document && !p.IsActive).ToList());
```

**Save all:** Iterate documents and save each

