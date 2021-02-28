## Table of contents
- [What is drag and drop?](#what-is-drag-and-drop)
- [UIView](#uiview)
- [Data transfer](#data-transfer)
    - [Serializing](#serializing)
    - [Wrapping](#wrapping)
- [UITableView](#uitableview)
    - [Drag](#drag)
    - [Drop](#drop)
- [Preview](#preview)

## What is drag and drop?

**Drag and drop** is the act of dragging a view to another. It involves three steps:

1. Dragging starts when the user long presses a view.<br/>
If this view admits dragging, a preview of the dragged view appears under the user’s finger. At this point we indicate (in code) the data that we will transfer when the view is dropped.

2. The user drags the view around.<br/>
When you hover over another view, an icon appears over the preview indicating the operation performed, which may be cancel, copy, forbidden, or move.

3. The user drops the preview.<br/>
If you release over a view whose dropping action is copy or move, the data transfer is initiated. Otherwise, no action is performed. 

Note that the source and target view may belong to different applications. This is possible because the UIKit code that handles drag and drop is in the system, not the application. By interacting with UIKit we communicate with this system service.

## UIView API

This is the hierarchy that enables drag and drop on a view:

![UIInteraction](https://github.com/janodev/BoardSpike/raw/master/Wiki/UIInteraction.png)

#### To make a view draggable

```swift
class MyDragDelegate: UIDragInteractionDelegate { ... }
let dragInteraction = UIDragInteraction.init(delegate: MyDragDelegate())

let view = UIView()
view.addInteraction(dragInteraction)
```

#### To allow a view to receive drops

```swift
class MyDropDelegate: UIDropInteractionDelegate { ... }
let dropInteraction = UIDropInteraction.init(delegate: MyDropDelegate())

let view = UIView()
view.addInteraction(dropInteraction)
```

The delegates in the examples above are empty, but on real code they control all features of the drag and drop.

### Delegate duties

Features controlled by the drag delegate:

* Insert data. **Required**
* Animate and customize the view being dragged.
* Restrict the type of drag (move, copy, none).
* Animate during the drag.
* Call back on each stage of the session.
* Flocking (adding more views to the view you are already dragging).

Features controlled by the drop delegate:

* Indicate willingness to accept the drop. **Required**
* Track the position of the user finger dragging over the view.
* Provide a placeholder for the drop.
* Perform an animation during the drop.
* Read back the data we provided before. **Required**
* Show the progress of the data transfer.

See how the delegates are structured:
- UIDragInteractionDelegate: [diagram](https://github.com/janodev/BoardSpike/raw/master/Wiki/UIDragInteractionDelegate-expanded.png), [API](https://developer.apple.com/documentation/uikit/uidraginteractiondelegate). 
- UIDropInteractionDelegate: [diagram](https://github.com/janodev/BoardSpike/raw/master/Wiki/UIDropInteractionDelegate-expanded.png), [API](https://developer.apple.com/documentation/uikit/uidropinteractiondelegate).

## Data transfer

### Serializing

Drag and drop can only send objects that conform to NSItemProviderReading and NSItemProviderWriting. These protocols require serialization to/from `Data`. iOS provides a few objects conforming to these protocols: NSString, UIImage, NSURL, MKMapItem, and CNContact. 

The [NSItemProvider*](https://github.com/janodev/BoardSpike/raw/master/Wiki/NSItemProviderReading.png) protocols have methods to
- Indicate an UTI. The UTI is a _text string used on software provided by Apple to uniquely identify a given class or type of item_. See [Apple](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/understanding_utis/understand_utis_intro/understand_utis_intro.html), [Wikipedia](https://en.wikipedia.org/wiki/Uniform_Type_Identifier), for details.
- Serialize the object to data.
- Deserialize the object from data.
- Specify visibility for an UTI. This is for the case where you don’t want a particular item to be visible outside your application. This is optional, so ignore it if you don’t care.

Let’s see an example with a simple object.

```swift
import Foundation

public class Task
{
    public let title: String
    public let tags: [String]
    
    public init(title: String = "", tags: [String] = [])
    {
        self.title = title
        self.tags = tags
    }
}
```

Then conform to the NSItemProvider* protocols:

```swift
public class Task: NSObject
{
    static let taskUTI = "projects.board.task"
    ...
}

extension Task: NSItemProviderWriting
{
    public static var writableTypeIdentifiersForItemProvider = [taskUTI]
    
    public func loadData(
        withTypeIdentifier typeid: String,
        forItemProviderCompletionHandler completion: @escaping (Data?, Error?) -> Void) -> Progress?
    {
        ...
    }
}

extension Task: NSItemProviderReading
{
    public static var readableTypeIdentifiersForItemProvider = [taskUTI]
        
    public static func object(withItemProviderData data: Data, typeIdentifier typeid: String) throws -> Self
    {
        ...
    }
}
```

Now (de)serialize using any method. Apple lists JSON, KeyArchiving, and XML in [Archives and Serialization](https://developer.apple.com/documentation/foundation/archives_and_serialization). See an [XML example](https://github.com/janodev/BoardSpike/blob/master/UI/BikiniUI/Sources/BikiniUI/ItemList/Model/Task.swift).

### Wrapping

#### To write an object
```swift
let provider = NSItemProvider(object: "bananas")
let item = UIDragItem(itemProvider: provider)
/* attach the item to the session */
```

#### To read an object
```swift
let provider = session.items.first
provider.loadObject(ofClass: String.self) { string, error in 
    // do something with string
}
```

The code examples above must be placed in methods of the drag and drop delegates. The code depends on wether we are in a view, table, or collection. See these [table drag](https://github.com/janodev/BoardSpike/blob/master/UI/BikiniUI/Sources/BikiniUI/ItemList/TasklistDragDelegate.swift#L20) and [table drop](https://github.com/janodev/BoardSpike/blob/master/UI/BikiniUI/Sources/BikiniUI/ItemList/TasklistDropDelegate.swift#L27) delegates for a specific example.

In both examples the object hierarchy looks something like this:

![](https://github.com/janodev/BoardSpike/raw/master/Wiki/dd-writeobject.png)

## UITableView API

![UITableView](https://github.com/janodev/BoardSpike/raw/master/Wiki/Tableview-drag.png)

These delegates are similar but more simple than UIDragInteractionDelegate and UIDropInteractionDelegate.

### Drag

```swift
// set the drag delegate
tableView.dragDelegate = self
tableView.dragInteractionEnabled = true

// provide data
func tableView(_ tableView: UITableView, itemsForBeginning session: UIDragSession, at indexPath: IndexPath) -> [UIDragItem] {
    let object = sourceData[indexPath.section].rowData[indexPath.row]
    let ip = NSItemProvider(object: object)
    let di = UIDragItem(itemProvider: ip)
    return [di]
}
```

### Drop

```swift
// Set the drop delegate
tableView.dropDelegate = self

// Indicate willingness to accept the drop.
func tableView(_ tableView: UITableView, dropSessionDidUpdate session: UIDropSession, withDestinationIndexPath ip: IndexPath?) -> UITableViewDropProposal 
{
    return UITableViewDropProposal(operation: .copy, intent: .insertAtDestinationIndexPath)
}

// Transfer the data.
func tableView(_ tableView: UITableView, performDropWith coordinator: UITableViewDropCoordinator) 
{
    if let ip = coordinator.destinationIndexPath 
    {
        coordinator.session.loadObjects(ofClass: Task.self) { tasks in
            for task in (tasks as! [Task]).reversed() 
            {
                tableView.performBatchUpdates({
                    self.sourceData[ip.section].rowData.insert(task, at: ip.row)
                    tableView.insertRows(at: [ip], with: .none)
                })
            }
        }
    }
}
```

## Preview

The standard preview is an enlarged and semi transparent snapshot of the view you are dragging. You can also provide a custom preview view.