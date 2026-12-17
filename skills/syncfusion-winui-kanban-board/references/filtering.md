# Filtering in WinUI Kanban

Show only the cards whose field values meet conditions, for example cards assigned to one person or cards with a given tag. Filtering applies to all columns and swimlanes. It changes only what is displayed, and it never modifies `ItemsSource`.

## Overview

**Purpose:** Show cards that satisfy field conditions  
**Members:** `Filters`, `KanbanFilterCriteria`, `KanbanFilterMatch`, `ClearFilters()`  
**Default:** `Filters` is an empty collection, so all cards are shown.

## When to Use

- "My cards" or per-assignee views
- Showing cards with a given tag
- Combining several conditions on one board

## Filter Members

| Member | Type | Description |
|--------|------|-------------|
| `Filters` | `ObservableCollection<KanbanFilterCriteria>` (read-only property) | Active conditions. |
| `KanbanFilterCriteria.Field` | string | Card field name. Must match a model property, such as `Assignee` or `Tags`. Default `string.Empty`. |
| `KanbanFilterCriteria.Value` | object | Value to compare. Default `null`. |
| `KanbanFilterCriteria.Match` | `KanbanFilterMatch` | Comparison mode. Default `Equals`. |
| `ClearFilters()` | method | Removes all conditions and shows all cards. |

### KanbanFilterMatch Values

- `Equals` - Field value must equal `Value`. Case-sensitive.
- `Contains` - Field value must contain `Value`. Not case-sensitive. For a collection field such as `Tags`, any entry that contains the value matches.

## Apply a Filter

`Filters` is read-only. Add conditions to the existing collection. Do not assign a new collection. The cards refresh on every collection change.

### XAML

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>
    <Grid.DataContext>
        <local:ViewModel/>
    </Grid.DataContext>
    <StackPanel Orientation="Horizontal" Margin="10">
        <Button Content="Nancy's cards" Click="OnFilterByAssignee"/>
        <Button Content="Clear filters" Click="OnClearFilters" Margin="10,0,0,0"/>
    </StackPanel>
    <kanban:SfKanban x:Name="kanban"
                     Grid.Row="1"
                     ItemsSource="{Binding Cards}"
                     ColumnMappingPath="Category"
                     AutoGenerateColumns="False">
        <kanban:KanbanColumn HeaderText="Open" Categories="Open"/>
        <kanban:KanbanColumn HeaderText="In Progress" Categories="In Progress"/>
        <kanban:KanbanColumn HeaderText="Done" Categories="Done"/>
    </kanban:SfKanban>
</Grid>
```

### C#

```csharp
private void OnFilterByAssignee(object sender, RoutedEventArgs e)
{
    this.kanban.Filters.Add(new KanbanFilterCriteria
    {
        Field = "Assignee",
        Value = "Nancy",
        Match = KanbanFilterMatch.Equals
    });
}

private void OnClearFilters(object sender, RoutedEventArgs e)
{
    this.kanban.ClearFilters();
}
```

The view model is the same `ViewModel` of `KanbanModel` cards used in [searching.md](searching.md).

## Multiple Filters

Rules for combining conditions:

- Conditions on the **same field** combine with OR.
- Conditions on **different fields** combine with AND.
- A condition with an empty `Field` or a `null` `Value` never matches.

Cards assigned to Nancy or Andrew:

```csharp
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Andrew" });
```

Cards assigned to Nancy that have a tag containing "Bug":

```csharp
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Tags", Value = "Bug", Match = KanbanFilterMatch.Contains });
```

## Combine with Searching

Filters and search are independent. A card shows only when it matches `SearchText` and satisfies `Filters`.

```csharp
this.kanban.Filters.Add(new KanbanFilterCriteria { Field = "Assignee", Value = "Nancy" });
this.kanban.SearchText = "login";
```

## Clear Filters

`ClearFilters()` removes all conditions. It does not change `SearchText`. To reset both:

```csharp
this.kanban.ClearFilters();
this.kanban.ClearSearch();
```

## Filter Behavior

- Matching cards stay in their original columns and swimlanes.
- `ItemsSource` and card data are not modified.
- A card moved by drag and drop stays visible while the filter is active.
- A field that does not exist in the data model never matches.
- Custom predicates and user-defined expressions are not supported. Use `Field`, `Value` and `Match`.

## Events

There is no filter event. `Filters` is an `ObservableCollection<KanbanFilterCriteria>`, so handle its `CollectionChanged` event:

```csharp
this.kanban.Filters.CollectionChanged += OnFiltersCollectionChanged;

private void OnFiltersCollectionChanged(object sender, NotifyCollectionChangedEventArgs e)
{
    // Update the status of the filters here.
}
```

## Common Gotchas

- **`Equals` finds nothing:** `Equals` is case-sensitive. Use `Contains` for case-insensitive matching.
- **Two assignees return no cards on different fields:** Different fields combine with AND. Use the same field for OR.
- **Cards stay hidden after `ClearFilters()`:** A search is still active. Call `ClearSearch()`.
- **Wrong field name:** The condition never matches. Check the model property name.

## Related

- [searching.md](searching.md) - Text search across card fields
- [virtualization.md](virtualization.md) - Filtering works with virtualization
- [swimlanes.md](swimlanes.md) - Filters apply across swimlanes
