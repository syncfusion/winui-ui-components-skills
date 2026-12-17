# Searching in WinUI Kanban

Find cards by text. Cards that do not match are hidden. Matching cards stay in their original column and swimlane. Searching changes only what is displayed, and it never modifies `ItemsSource`.

## Overview

**Purpose:** Show only the cards that contain a given text  
**Members:** `SearchText`, `SearchFields`, `ClearSearch()`  
**Default:** `SearchText` is `string.Empty`, so all cards are shown. `SearchFields` holds `Title` and `Description`.

## When to Use

- A search box above the board
- Finding cards by assignee or tag
- Narrowing a large board before dragging cards

## Search Members

| Member | Type | Description |
|--------|------|-------------|
| `SearchText` | string | Text to search for. Dependency property, so it can be bound. |
| `SearchFields` | collection of field names | Card fields that take part in the search. Default: `Title`, `Description`. |
| `ClearSearch()` | method | Resets `SearchText` to `string.Empty` and shows all cards. |

## Enable Searching

Assign text to `SearchText`. The cards refresh each time the value changes.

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
    <TextBox x:Name="searchBox"
             Margin="10"
             PlaceholderText="Search cards"
             TextChanged="OnSearchTextChanged"/>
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
private void OnSearchTextChanged(object sender, TextChangedEventArgs e)
{
    this.kanban.SearchText = this.searchBox.Text;
}
```

### ViewModel

```csharp
public class ViewModel
{
    public ViewModel()
    {
        this.Cards = new ObservableCollection<KanbanModel>()
        {
            new KanbanModel() { Title = "Login page crash", Description = "Fix the crash on the login page.", Category = "Open", Assignee = "Nancy", Tags = new List<string> { "Bug", "UI" } },
            new KanbanModel() { Title = "Payment API", Description = "Integrate the payment gateway API.", Category = "In Progress", Assignee = "Andrew", Tags = new List<string> { "Feature", "API" } },
            new KanbanModel() { Title = "Report export", Description = "Export the report to PDF format.", Category = "In Progress", Assignee = "Nancy", Tags = new List<string> { "Feature" } },
            new KanbanModel() { Title = "Slow dashboard", Description = "Analyze the dashboard loading bug.", Category = "Open", Assignee = "Janet", Tags = new List<string> { "Bug", "Performance" } },
            new KanbanModel() { Title = "Release notes", Description = "Prepare the notes for the release.", Category = "Done", Assignee = "Andrew", Tags = new List<string> { "Docs" } },
        };
    }

    public ObservableCollection<KanbanModel> Cards { get; set; }
}
```

## Search Programmatically

```csharp
// Perform a search
this.kanban.SearchText = "bug";

// Update the search: assign a new value
this.kanban.SearchText = "payment";

// Clear the search (same result as assigning string.Empty)
this.kanban.ClearSearch();
```

## Customize Search Fields

To search other fields, such as `Assignee` or `Tags`, assign their names to `SearchFields`. The names must match property names of the data model in `ItemsSource`. This works for `KanbanModel` and for custom models.

```csharp
this.kanban.SearchFields = new List<string> { "Title", "Description", "Assignee", "Tags" };
this.kanban.SearchText = "nancy";
```

A card is shown when any one search field contains the text. If `SearchFields` is empty, no card matches an active search.

## Bind to a View Model

`SearchText` is a dependency property, so it binds to a view model property.

```xml
<kanban:SfKanban x:Name="kanban"
                 SearchText="{Binding SearchKeyword}"
                 ItemsSource="{Binding Cards}"
                 ColumnMappingPath="Category"
                 AutoGenerateColumns="False">
    <kanban:KanbanColumn HeaderText="Open" Categories="Open"/>
    <kanban:KanbanColumn HeaderText="In Progress" Categories="In Progress"/>
    <kanban:KanbanColumn HeaderText="Done" Categories="Done"/>
</kanban:SfKanban>
```

```csharp
public class SearchViewModel : ViewModel, INotifyPropertyChanged
{
    private string searchKeyword = string.Empty;

    public event PropertyChangedEventHandler? PropertyChanged;

    public string SearchKeyword
    {
        get { return this.searchKeyword; }
        set
        {
            this.searchKeyword = value;
            this.PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(SearchKeyword)));
        }
    }
}
```

## Search Behavior

- **Case:** Not case-sensitive. `BUG` matches `bug` and `Bug`.
- **Partial match:** `pay` matches `Payment API`.
- **Columns:** Matching cards stay in their columns. Columns with no match show no cards. Columns, swimlanes and `ItemsSource` do not change.
- **Collection fields:** For a field such as `Tags`, the card matches when any entry contains the text.
- **Missing fields:** Names in `SearchFields` that do not exist in the model are ignored.
- **Drag and drop:** A card moved to another column stays visible while the search is active.
- **Filters:** When a search and [filters](filtering.md) are both active, a card must satisfy both. `ClearSearch()` does not clear filters.

## Events

There is no search event. To react to a change, handle the setter of the view model property bound to `SearchText`, or the `TextChanged` event of the input control.

## Common Gotchas

- **Nothing matches:** `SearchFields` is empty, or the field names do not match model property names.
- **Tags not searched:** `Tags` is not in the default `SearchFields`. Add it.
- **Cards still hidden after clearing filters:** The search is still active. Call `ClearSearch()` as well.

## Related

- [filtering.md](filtering.md) - Conditions on specific fields
- [virtualization.md](virtualization.md) - Searching works with virtualization
- [sorting.md](sorting.md) - Card order within columns
