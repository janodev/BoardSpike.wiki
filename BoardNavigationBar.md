![Board navigation bar](https://github.com/janodev/BoardSpike/raw/master/Wiki/BoardNavigationBar.png)

### Usage

The BoardViewController uses the BoardNavigationBar to create the navigation bar:
```swift
let boardNavigationBar = BoardNavigationBar.createInstance(parentController: self)
boardNavigationBar.attachBarButtonItems()
```
An instance is retained because when so we can do this when we drag an element:
```swift
boardNavigationBar.isDragging = true
```
This will uncover a trash button while dragging, and dim the other buttons.

The Menu is the data model that defines the bar buttons. The instances that define the button bar are is inside the BoardNavigationBarFactory class –which is a private class inside BoardNavigationBar.swift.

### Full Class Diagram

![Board navigation bar](https://github.com/janodev/BoardSpike/raw/master/Wiki/NavigationBar.png)
