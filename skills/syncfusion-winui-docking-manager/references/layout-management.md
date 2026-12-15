# Layout Management

Place, arrange, and manage pane layouts with XAML, code, and drag-and-drop.

## Declarative XAML Layout

**Two-Column:** Left sidebar + center document
```xaml
<docking:DockPane Header="Tools" DockDirection="Left" DockState="Docked" Width="200"/>
<docking:DockPane Header="Doc" DockState="Document"/>
```

**Three-Column (IDE):** Left/Right panels + center documents
```xaml
<docking:DockPane Header="Explorer" DockDirection="Left" Width="200"/>
<docking:DockPane Header="Props" DockDirection="Right" Width="250"/>
<docking:DockPane Header="Doc" DockState="Document"/>
```

**Full Layout:** Ribbon + L/R/B panels + center documents

## Programmatic Arrangement

Build layouts from configuration or create layout profiles:

```csharp
// Add panes from config
foreach(var cfg in configs)
    dockingManager.Panes.Add(new DockPane { Header = cfg.Header, DockDirection = cfg.Direction });

// Apply layout profiles
dockingManager.Panes.Clear();
dockingManager.Panes.Add(new DockPane { Header = "Tools", DockDirection = DockDirection.Left });
```

## Drag-and-Drop

Panes are draggable by default:
```csharp
pane.DragCompleted += (s, e) => Debug.WriteLine($"Dropped: {pane.Header}");
pane.PreviewDockChanged += (s, e) => Debug.WriteLine($"Will dock to: {e.PreviewDockDirection}");
```

**Restrict drop targets:** `pane.DockAbility = DockAbility.Left | DockAbility.Right;`

**Show dock indicators:** `<docking:SfDockingManager ShowDockIndicators="True"/>`

## Restricting Drop Targets with DockAbility

Set `DockPane.DockAbility` to control which drag-and-drop hints accept a drop on a pane. `DockAbility` is a `[Flags]` enum and defaults to `DockAbility.All`.

| Flag | Value | Allows |
|------|-------|--------|
| `None` | 0 | No drops on this pane during drag-and-drop. |
| `Left` | 1 | Docking to the left of this pane. |
| `Top` | 2 | Docking above this pane. |
| `Right` | 4 | Docking to the right of this pane. |
| `Bottom` | 8 | Docking below this pane. |
| `Document` | 16 | Dropping at the center of a document area or document tab group. |
| `Tabbed` | 32 | Dropping at the center of a docked pane group or floating window to form tabs. |
| `All` | 63 | All directions, document drops, and tabbed drops (default). |

### How target resolution works

The **hovered target pane's** `DockAbility` controls which drop hints are enabled during a drag:

- When hovering a single pane, that pane's `DockAbility` applies.
- When hovering a docked tab group, a document group, or the document area, the selected pane's `DockAbility` applies (excluding the pane being dragged).
- Disallowed hint buttons stay visible in the overlay, appear dimmed, and ignore pointer hits. Dropping over them does nothing.
- Center-drop rules differ by target:
  - Over `DocumentArea` or a document tab group, center drop requires `DockAbility.Document`.
  - Over a docked pane or floating window, center drop requires `DockAbility.Tabbed`.
- Global window-edge hints (the outer screen-edge indicators) are not filtered by a target pane's `DockAbility`.
- Programmatic calls (`SetPaneState`, `AddPane`, `SplitDocumentPane`, `MergeDocumentPane`) ignore `DockAbility` and always succeed.

### XAML and C# example

```xaml
<docking:SfDockingManager x:Name="dockingManager">
  <!-- Accepts drops only on its left edge -->
  <docking:DockPane Header="Left Only" DockDirection="Left" DockAbility="Left" Width="200">
    <TextBlock Text="Only left-edge drops are enabled when hovering here." Margin="12"/>
  </docking:DockPane>

  <!-- Accepts horizontal splits only -->
  <docking:DockPane Header="Horizontal Only" DockDirection="Right" DockAbility="Left, Right" Width="200">
    <TextBlock Text="Left and right drops are enabled; top, bottom, and tabbing are dimmed." Margin="12"/>
  </docking:DockPane>

  <!-- Document pane that allows document drops and bottom splits -->
  <docking:DockPane Header="Editor.cs" DockState="Document" DockAbility="Document, Bottom">
    <TextBox AcceptsReturn="True"/>
  </docking:DockPane>

  <!-- Accepts no drag-and-drop targets at all -->
  <docking:DockPane Header="Locked Target" DockDirection="Bottom" DockAbility="None" Height="160">
    <TextBlock Text="All target hints over this pane are dimmed." Margin="12"/>
  </docking:DockPane>
</docking:SfDockingManager>
```

```csharp
pane.DockAbility = DockAbility.Left | DockAbility.Right | DockAbility.Tabbed;
```

## Resizable Layouts

Set `MinWidth/MaxWidth/MinHeight/MaxHeight` to constrain resize. Handle size changes:

```csharp
pane.SizeChanged += (s, e) => Debug.WriteLine($"Size: {e.NewSize}");
```

## Dynamic Layout Changes

**Show/Hide:** `pane.Visibility = Visibility.Collapsed/Visible`

**Move:** `pane.DockDirection = DockDirection.Right;` then adjust width/height

**Remove:** `dockingManager.Panes.Remove(pane);`

**Add:** `dockingManager.Panes.Add(new DockPane { Header = "New" });`

**Query:** Find panes with `LINQ` queries:
```csharp
var toolsPane = dockingManager.Panes.FirstOrDefault(p => p.Header == "Tools");
var docCount = dockingManager.Panes.Count(p => p.DockState == DockState.Document);
```

    var leftPanes = dockingManager.Panes
        .Where(p => p.DockDirection == DockDirection.Left)
        .ToList();

    Debug.WriteLine($"Left edge: {leftPanes.Count} panes");
    var leftWidth = leftPanes.Sum(p => p.Width);
    Debug.WriteLine($"Total left width: {leftWidth}");

    var rightPanes = dockingManager.Panes
        .Where(p => p.DockDirection == DockDirection.Right)
        .ToList();

    Debug.WriteLine($"Right edge: {rightPanes.Count} panes");
    
    var documents = dockingManager.Panes
        .Where(p => p.DockState == DockState.Document)
        .ToList();

    Debug.WriteLine($"Documents: {documents.Count}");
    foreach (var doc in documents)
    {
        Debug.WriteLine($"  - {doc.Header} (Active: {doc.IsActive})");
    }
}
```

### Export Layout Information

```csharp
private string ExportLayoutInfo()
{
    var sb = new StringBuilder();

    foreach (var pane in dockingManager.Panes)
    {
        sb.AppendLine($"Header: {pane.Header}");
        sb.AppendLine($"  State: {pane.DockState}");
        sb.AppendLine($"  Direction: {pane.DockDirection}");
        sb.AppendLine($"  Size: {pane.Width}x{pane.Height}");
        sb.AppendLine();
    }

    return sb.ToString();
}
```

## Best Practices

1. **Save layout state** - Persist user's layout preferences (see advanced-patterns.md)
2. **Use reasonable constraints** - Set MinWidth/MaxWidth to prevent crushing panes
3. **Test all resolutions** - Ensure layouts look good at different screen sizes
4. **Provide layout presets** - Let users switch between predefined layouts
5. **Handle dynamic content** - Plan for panes that open/close at runtime
6. **Monitor performance** - Be careful with drag operations on complex UIs

