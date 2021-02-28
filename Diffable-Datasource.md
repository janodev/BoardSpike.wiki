# Pre iOS 13

In iOS there are two UI views to display lists of items: UITableView and UICollectionView. They both have a dataSource property that reads model objects and creates cells to display them.

![Data Sources before iOS 13](https://github.com/janodev/BoardSpike/raw/master/Wiki/Datasources-pre13.png)

However, these data sources don’t manage data, and don’t synchronize the UI with data changes. There are two ways of updating the view when the model changes:

- Reload everything, which is inefficient and visually abrupt.
- Or animate the changes, which crashes with NSInternalInconsistencyException if you make a mistake.

**To animate the changes**

- Change the data on the model
- Change the rows using the dataSource API (see “Inserting, Deleting, and Moving Rows and Sections” in [UITableView](https://developer.apple.com/documentation/uikit/uitableview))
- Wrap everything in [performBatchUpdates](https://developer.apple.com/documentation/uikit/uitableview/2887515-performbatchupdates).

**Problems with this approach**

- No single source of truth.
- Manual synchronization between models and UI code.
- Crashing on mistakes.

As you see in the example below, the implementation to change the row position of an item within a table requires a lot of code.

```swift
func shiftItem(at fromIndex: IndexPath, to toIndex: IndexPath, of tableView: UITableView)
{
    let item = source.item(at: fromIndex.row)
    let updatedIndexPaths = updatedIndexesAfterShiftingItem(at: fromIndex, to: toIndex)
    tableView.performBatchUpdates({
        source.remove(at: fromIndex.row)
        source.insert(item, at: toIndex.row)
        self.tableView.reloadRows(at: updatedIndexPaths, with: .automatic)
    })
}

// func updatedIndexesAfterShiftingItem...
// ... source.* methods
```

# Snapshots

iOS 13 introduced data sources with automatic diffing in the session [Advances in UI Data Sources](https://developer.apple.com/videos/play/wwdc2019/220/).

Data sources are implemented as Snapshot objects.

- **Snapshots** are the source of truth for an UI state.
- Sections and items have unique identifiers, provided by Hashable.
- Snapshots doesn’t expose IndexPath objects. It uses ItemIdentifierType and SectionIdentifierType.

**To update with snapshots**

- Create a snapshot. It will be initially empty.
- Populate the snapshot with the original data plus changes. The NSDiffableDataSourceSnapshot has methods to add, delete, insert, and move.
- Apply the snapshot. This can be done from a background thread or the main thread, but be consistent: never call both from background and main queue.

Here is a model example:
```swift
// enums are automatically Hashable
enum Section: CaseIterable {
    case main
}

struct Mountain: Hashable { 
    let identifier = UUID()
    // ...
    func hash(into hasher: inout Hasher) {
        hasher.combine(identifier)
    }
    static func == (lhs: Mountain, rhs: Mountain) -> Bool {
        return lhs.identifier == rhs.identifier
    }
    ... 
}
```
and usage:
```swift
let mountains = mountainsController.filteredMountains(with: filter).sorted { $0.name < $1.name }
    
var snapshot = NSDiffableDataSourceSnapshot<Section, MountainsController.Mountain>()
snapshot.appendSections([.main])
snapshot.appendItems(mountains)
dataSource.apply(snapshot, animatingDifferences: true)
```

Note that

- appendItems(mountains) didn’t specify the section. If you don’t specify the section, the items are added to the last section.
- You probably don’t want to animate the initial data, so you would set animatingDifferences: true only for changes.
- _**Do not combine this with diffable datasources**_ because the diffable animation ruins the drag and drop illusion. If you set animatingDifferences to false, surprisingly doesn’t render the new cell at all, so it looks like a duplicated cell. Apple bugs I guess.

## Hierarchy

Diffable data sources use four classes:

- UICollectionViewDiffableDataSource
- UITableViewDiffableDataSource
- NSCollectionViewDiffableDataSource (macOS)
- NSDiffableDataSourceSnapshot (common to iOS and macOS)

![Data Sources in iOS 13](https://github.com/j4n0/Bikini/raw/master/Wiki/Datasources-13.png)

While this is iOS 13 only, you may use a backport of the same API in iOS 10: [DiffableDataSources](https://github.com/ra1028/DiffableDataSources).

## Setup

1. Create a model for sections and rows. They must be Equatable and Hashable.
2. Instantiate the datasource. Unlike non-diffing data sources, the initializer will register itself as dataSource of the collectionView.
3. Use the snapshot API to create the initial data and provide updates.

See these examples:

- [Diffable DS with Table](https://gist.github.com/janodev/d9061cee7ac4d7fb2ee2d461485776b0)
- [Diffable DS with Collection](https://gist.github.com/janodev/ce76cc48d8b6d236258e0d6e4cad7518)

## How to

**To create an empty snapshot**

```swift
let snapshot = NSDiffableDataSourceSnapshot<Section, UUID>()
```

**To copy a snapshot**

```swift
let snapshot = dataSource.snapshot()
```

**To get an item by IndexPath**

```swift
func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) {
    guard let menuItem = dataSource.itemIdentifier(for: indexPath) else { return }
    ...
}
```

**To get an IndexPath by item**

```swift
let indexPath = dataSource.indexPath(for: item)
```

**To update an item** delete, insert, and reload the item.

```swift
@objc func reloadItem() 
{
    var ss = dataSource.snapshot()

    // get the item and update it
    var item = ss.itemIdentifiers[2]
    item.value = Int.random(in: 1...25)

    // delete, insert, reload
    ss.deleteItems([item])
    ss.insertItems([item], beforeItem: ss.itemIdentifiers[2])
    ss.reloadItems([item])

    dataSource.apply(ss, animatingDifferences: true)
}
```

Another way of updating an item is to re-create the snapshot including the new element.

```swift
var snapshot = NSDiffableDataSourceSnapshot<Section, Item>()
snapshot.appendSections(sections)
snapshot.appendItems(firstSectionData, toSection: .first)
dataSource.apply(ss, animatingDifferences: true)
```

**To animate with a custom duration**

```swift
UIView.animate(withDuration: 1) {
    dataSource.apply(snapshot, animatingDifferences: true)
}
```

## Several item types

How do you configure cells when the items have different types?

Use a enum with associated values.
```swift
enum Item: Hashable {
    case string(String)
    case number(Int)
}

dataSource = UICollectionViewDiffableDataSource<Section, Item>(collectionView: collection) {
    (collectionView: UICollectionView, indexPath: IndexPath, item: Item) -> UICollectionViewCell? in

        guard let cell = collectionView.dequeueReusableCell(withReuseIdentifier: TextCell.reuseIdentifier, for: indexPath) as? TextCell else {
            fatalError("Cannot create new cell") 
        }
        
        switch item {
        case .number(let value): cell.configureWith(text: "number: \(value)")
        case .string(let value): cell.configureWith(text: "string: \(value)")
        }
        
        return cell
    }
```
Or use a AnyHashable.
```swift
struct IntItem: Hashable {
    let id = UUID().uuidString
    var value: Int
}

struct StringItem: Hashable {
    let id = UUID().uuidString
    var value: String
}
    
dataSource = UICollectionViewDiffableDataSource<Section, AnyHashable>(collectionView: collection) {
    (collectionView: UICollectionView, indexPath: IndexPath, item: AnyHashable) -> UICollectionViewCell? in
         
        guard let cell = collectionView.dequeueReusableCell(withReuseIdentifier: TextCell.reuseIdentifier, for: indexPath) as? TextCell else {
            fatalError("Cannot create new cell") 
        }
         
        switch item {
        case let item as IntItem: cell.configureWith(text: "IntItem: \(value)")
        case let item as StringItem: cell.configureWith(text: "StringItem: \(item.value)")
        default: break
        }

        return cell
    }
```