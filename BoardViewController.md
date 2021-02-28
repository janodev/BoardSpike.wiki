![BoardViewController](https://github.com/janodev/boardspike-wiki/raw/master/png/BoardViewController.png)

BoardViewController is the controller that owns the collection view. Each cell of the collection view is a column that hosts a table (see [TasklistViewController](https://github.com/janodev/boardspike/blob/master/sources/taskList/TaskListViewController.swift)).

# Navigation bar

<img width="300" src="https://github.com/janodev/boardspike-wiki/raw/master/png/navigationbar-480p.gif"/>

The navigation bar has two icons:

- The plus icon adds new columns.
- The trash icon removes cells from the list.

Both icons alternate depending on whether you are dragging a cell or not. Alternating between those icons is coded in the methods hideTrashShowAdd(), showTrashHideAdd() of the BoardNavigationItem class. They are invoked by the drag delegate of the column where we are dragging.

<img src="https://github.com/janodev/boardspike-wiki/raw/master/png/BoardNavigationItem.png"/>

Removing the cell on drop is handled by the drop delegate attached to the trash icon. The trick is that when we start dragging on the column, we put in the drop session a `DraggedCell` object, which contains a reference to the source data for the column. The drop delegate recovers that object and performs the remove operation.

<img src="https://github.com/janodev/boardspike-wiki/raw/master/png/RemoveRowDropDelegate.png"/>

# DiffableDataSource

The datasource is independent of the cell implementation.

![DiffableDataSource](https://github.com/janodev/boardspike-wiki/raw/master/png/DiffableDataSource.png)

# BoardViewCell

![BoardViewCell](https://github.com/janodev/boardspike-wiki/raw/master/png/BoardViewCell.png)

The BoardViewCell is created with a reference to the BoardNavigationItem we saw before.

# BoardView

BoardView is the view of the controller. It has a collection view subview.

![BoardView](https://github.com/janodev/boardspike-wiki/raw/master/png/BoardView.png)