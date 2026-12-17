# Layout Virtualization in WinUI Kanban

Improve scrolling and drag-and-drop responsiveness on boards with many cards. With virtualization on, only cards that intersect the visible area of a column, plus a buffer of one viewport height above and below, are measured and arranged. Other cards keep their place in the column but are not laid out until they scroll near the viewport.

## Overview

**Purpose:** Reduce layout work for large columns  
**Member:** `EnableVirtualization`  
**Default:** `false`, so all cards are laid out.

## When to Use

- Columns with hundreds or thousands of cards
- Complex card templates
- Not needed for boards with a few cards

## Enable Virtualization

Set `EnableVirtualization` to `true`. You can change it at runtime. Columns switch between virtualized and regular layout automatically.

### XAML

```xml
<kanban:SfKanban x:Name="kanban"
                 EnableVirtualization="True"
                 ItemsSource="{Binding Cards}"
                 ColumnMappingPath="Category"
                 AutoGenerateColumns="False">
    <kanban:KanbanColumn HeaderText="Open" Categories="Open"/>
    <kanban:KanbanColumn HeaderText="In Progress" Categories="In Progress"/>
    <kanban:KanbanColumn HeaderText="Done" Categories="Done"/>
    <kanban:SfKanban.DataContext>
        <local:ViewModel/>
    </kanban:SfKanban.DataContext>
</kanban:SfKanban>
```

### C#

```csharp
this.kanban.ItemsSource = new ViewModel().Cards;
this.kanban.EnableVirtualization = true;

// Disable layout virtualization.
this.kanban.EnableVirtualization = false;
```

### ViewModel with 200 Cards

```csharp
public class ViewModel
{
    public ViewModel()
    {
        this.Cards = new ObservableCollection<KanbanModel>();

        for (int i = 1; i <= 200; i++)
        {
            this.Cards.Add(new KanbanModel()
            {
                Title = "Task - " + i,
                Description = "Description of task " + i + ".",
                Category = i % 3 == 0 ? "Done" : (i % 2 == 0 ? "In Progress" : "Open")
            });
        }
    }

    public ObservableCollection<KanbanModel> Cards { get; set; }
}
```

## Virtualization Behavior

- **Layout virtualization:** Cards in the viewport plus a one-viewport buffer are measured and arranged. The rest are not.
- **Card order and scrolling:** Unlaid cards stay in the column and visual tree. Scroll extent, scroll bar, card order and card indexes match the non-virtualized board.
- **Drag and drop:** The dragged card and its drop placeholder are always laid out, so drops use the exact position.
- **Data virtualization:** Not supported. All items in `ItemsSource` are still created and kept in memory.

Layout virtualization reduces layout work only. It does not create or release cards on demand.

## Supported Scenarios

Behavior is the same as without virtualization for:

- Card drag and drop between columns and within a column
- Single and multiple card selection
- [Searching](searching.md) and [filtering](filtering.md)
- [Sorting](sorting.md)
- Adding, removing and updating items in `ItemsSource`
- Custom card templates

## Unsupported Scenarios

Virtualization is not applied when:

- [Swimlanes](swimlanes.md) are configured. Cards are laid out as usual even if `EnableVirtualization` is `true`.
- `EnableVirtualization` is `false` (the default).

## Performance Guidelines

- Enable it for large columns only.
- Gains are largest with complex card templates, since fewer cards are measured.
- Layout time, scrolling and drag-and-drop improve. Memory use does not, because cards are still created.
- For very large data sets, load or filter data in the view model, or use [filtering](filtering.md) and [searching](searching.md) to show fewer cards.
- Heights of unlaid cards are estimated. With varied card heights, the scroll thumb size can change slightly while scrolling.

## Events and Methods

The Kanban Board has no virtualization events or public methods.

## Common Gotchas

- **No speed-up with swimlanes:** Virtualization is skipped when swimlanes are configured.
- **Memory unchanged:** Expected. This is layout virtualization, not data virtualization.
- **Scroll thumb resizes:** Expected with varying card heights.

## Related

- [getting-started.md](getting-started.md) - Basic board setup
- [swimlanes.md](swimlanes.md) - Disables virtualization
