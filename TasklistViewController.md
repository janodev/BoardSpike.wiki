## Drag and Drop

Each delegate is in a separate class, this way you have independents chunks of code with low coupling and high cohesion.

![Drag and Drop delegates](https://github.com/janodev/BoardSpike/raw/master/Wiki/dd-delegates.png)

## Table Data Source

![TableDataSource](https://github.com/janodev/BoardSpike/raw/master/Wiki/TableDataSource.png)

```swift
let tableDataSource = TableDataSource<TaskViewCell>(tableView: tableView, itemProvider: { source.items })
```

Note that
- The cell type is passed as a generic. Data source and cell don’t know each other.
- The data is passed as a closure. Usually we pass the data itself, but using a closure let us read the data from an external object. In this case, the [source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth) is a `TaskList` object held by the controller that owns this table.

## Cell

![Card](https://github.com/janodev/BoardSpike/raw/master/Wiki/TaskViewCell-0.png)

![Card](https://github.com/janodev/BoardSpike/raw/master/Wiki/TaskViewCell-1.png)

This TaskViewCell can be used with the data source we saw before because it implements Configurable. It holds an internal SwiftUI view that is set with values from a Task. Note that Task implements the NSItemProvider* protocols because it will be transferred using [drag and drop](https://github.com/janodev/BoardSpike/wiki/Drag-and-Drop-Api).

## Controller

![TasklistViewController.png](https://github.com/janodev/BoardSpike/raw/master/Wiki/TasklistViewController.png)

All parts above were independent, the controller is specific of this screen. TaskListView is the view of the controller. It is a UIStackView that stacks the “Add” button bar (ButtonBarView) and the table view.

![TasklistView.png](https://github.com/janodev/BoardSpike/raw/master/Wiki/TasklistView.png)

## Whole thing

![TasklistViewController-enchilada](https://github.com/janodev/BoardSpike/raw/master/Wiki/TasklistViewController-enchilada.png)